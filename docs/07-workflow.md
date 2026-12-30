# 07 · 把检索、汇合、校验连起来

学习助手收到问题后，同时查网页和知识库。两路结果齐备后，生成带引用的回答。这个流程叫检索增强生成（RAG）。下面用本地数据模拟检索，用固定模板代替模型生成，重点观察数据怎样流动。

## LCEL 与 LangGraph 如何分工

LangChain 表达式语言（LCEL）用 `a | b` 将 a 的输出交给 b，`RunnableParallel` 把同一输入分给多个分支，再按键汇集结果。适合结构固定的组合。

LangGraph 用 State 记录当前数据，Node 读取状态并返回局部更新，Edge 决定接下来可运行的节点。下例先用 LCEL 验证双路检索，再用 StateGraph 表达同样的分叉和汇合，并在最后一步校验结果。

```python
import asyncio
from typing import TypedDict
from langchain_core.runnables import RunnableLambda, RunnableParallel
from langgraph.graph import START, END, StateGraph
from pydantic import BaseModel, Field, HttpUrl

class Reference(BaseModel):
    title: str
    url: HttpUrl

class AnswerInfo(BaseModel):
    answer: str = Field(min_length=1)
    reference: list[Reference] = Field(min_length=1)

class ResearchState(TypedDict, total=False):
    question: str
    web_result: dict
    db_result: dict
    answer: dict

def web(question):
    return {"title": "Python 协程与任务",
            "url": "https://docs.python.org/zh-cn/3/library/asyncio-task.html"}

def db(question):
    return {"title": "Python 同步原语",
            "url": "https://docs.python.org/zh-cn/3/library/asyncio-sync.html"}

def compose(state):
    report = AnswerInfo(
        answer=f"关于{state['question']}，建议先学任务调度，再学锁。",
        reference=[state["web_result"], state["db_result"]],
    )
    return {"answer": report.model_dump(mode="json")}

lookup = RunnableParallel(web_result=RunnableLambda(web),
                          db_result=RunnableLambda(db))
titles = lookup | RunnableLambda(lambda r: [v["title"] for v in r.values()])

builder = StateGraph(ResearchState)
builder.add_node("web", lambda s: {"web_result": web(s["question"])})
builder.add_node("db", lambda s: {"db_result": db(s["question"])})
builder.add_node("compose", compose)
builder.add_edge(START, "web")
builder.add_edge(START, "db")
builder.add_edge(["web", "db"], "compose")
builder.add_edge("compose", END)
app = builder.compile()

async def main():
    question = "异步编程"
    expected = await titles.ainvoke(question)
    state = await app.ainvoke({"question": question})
    result = AnswerInfo.model_validate(state["answer"])
    assert [r.title for r in result.reference] == expected
    print(result.answer, expected)

asyncio.run(main())
```

应看到一条学习建议和两个标题。`add_edge(["web", "db"], "compose")` 明确要求等待两路完成。`TypedDict` 提供静态结构提示，运行时的字段检查由 `AnswerInfo` 完成。

## 两个节点都更新同一字段怎么办？

上例分别写 `web_result` 和 `db_result`。如果同一步都写 `documents`，默认的单值字段可能产生更新冲突。可用 `Annotated[list[str], operator.add]` 声明列表拼接规则，并让每个节点只返回新增项。Reducer 定义如何合并更新。它不会给外部数据库加锁，也不会自动去重。

**LangGraph 一定是 DAG 吗？** 图可以包含循环。例如生成回答后检查证据，不足则补查，充足则结束。状态中要记录尝试次数，达到上限时返回证据不足或转人工。固定 DAG 不能表达无限回边，有限状态机则关注当前状态、触发条件与下一状态。

## 设计练习：100 位学生同时上传文档

沿用[第 6 章](06-dag.md)的流程，假设全站最多允许 10 个模型请求同时执行。先想一想，如果每个任务都创建自己的 `Semaphore(10)`，会发生什么？

| 风险 | 可落地的处理 |
| --- | --- |
| 各自限流导致总量失控 | 单事件循环共享同一信号量，多进程或多实例通过统一队列和受控数目的消费者，或分布式配额协调 |
| 模型超时、短暂不可用 | 为单次请求和整份任务设时限。仅对可重试错误做有限次数的退避重试，等待重试时释放名额 |
| 同一文档重复生成摘要 | 用文档内容摘要、模型版本、提示词版本和访问范围作为缓存键。合并相同的进行中请求 |
| 写入成功后重试造成重复订单或记录 | 使用幂等键与数据库唯一约束，让重复操作只产生一次业务效果 |
| 汇总失败导致整份重算 | 在安全边界保存检查点，恢复时复用已完成节点。外部写入仍需幂等保护 |

**验收题**　服务在摘要完成后崩溃，重启后怎样证明没有重复计算？给文档任务分配稳定标识，记录节点状态、模型调用次数、缓存命中和恢复位置。模拟中断后检查已保存的摘要是否被复用，并验证最终只有一份有效结果。上面的内存示例没有配置持久化，不能直接保证重启恢复。

[下一章 · 有限状态机与状态图](08-fsm.md) · [返回目录](../README.md)
