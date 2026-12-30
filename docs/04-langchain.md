# 04 · LangChain 的四种调用方式

点一桌菜时，你可以要求全部做好再上，也可以做好一道上一道。等待期间，你还可以选择站着等或去做别的事。选择调用方式时，先分别回答“结果怎么交付”和“调用方怎么等”。

| 等待方式 | 一次返回完整结果 | 分块读取 |
| --- | --- | --- |
| 同步 | `result = chain.invoke(x)` | `for chunk in chain.stream(x)` |
| 异步 | `result = await chain.ainvoke(x)` | `async for chunk in chain.astream(x)` |

同步流在获取下一块时可能阻塞线程。异步整包调用允许当前任务挂起，但要等全部结果生成才能使用。流式输出可以缩短用户看到首段文字的等待时间，整体生成时间未必缩短。

## 用固定回答测试四种接口

```python
import asyncio
from langchain_core.language_models.fake_chat_models import FakeListChatModel

model = FakeListChatModel(responses=["先检索，再回答。"])
question = "怎样给出带引用的回答？"
full = model.invoke(question).content
parts = []
for chunk in model.stream(question):
    parts.append(chunk.content)
    print(chunk.content, end="", flush=True)
print()
assert "".join(parts) == full

async def main():
    message = await model.ainvoke(question)
    pieces = []
    async for chunk in model.astream(question):
        pieces.append(chunk.content)
    assert message.content == "".join(pieces) == full
    print(message.content)

asyncio.run(main())
```

应看到两行相同的回答。这个模拟模型按字符输出。真实模型的块可能包含多个词、空文本、工具调用或内容列表。上例的字符串拼接仅用于纯文本。保留元数据时应按对应消息块的规则合并。

## 从 Python 生成器理解流

普通生成器执行到 `yield` 时交出一块并保留位置，下一次迭代从那里继续。异步生成器还能在产出下一块前等待 I/O，所以用 `async for` 消费。`end=""` 取消每块后的换行，`flush=True` 让输出缓冲区及时刷新。

**工程选型**

- 聊天界面逐段展示可选 `astream`。记录首块延迟、总耗时，并在客户端断开时处理取消。
- 保存结构化报告可选 `ainvoke`。流中的半段 JSON 可能还缺少括号或必填字段，应在完整数据到达后做最终校验。
- 一组独立输入可用 `batch` 或 `abatch`，按需设置 `config={"max_concurrency": 5}`。这约束本次调用的并发度，不能当作服务全局配额。

**面试题**　接口名带 `a` 就说明底层用的是异步网络库吗？部分 Runnable 可以通过线程执行同步实现。未提供增量实现的组件也可能只输出一整块。要核对实际集成和整条链的首块时间。

[返回目录](../README.md)
