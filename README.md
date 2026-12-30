# 从异步调用到结构化回答

假设你在做一个学习助手。学生提出问题后，程序要查网页、查知识库、逐段显示回答，最后保存带引用的结果。哪些步骤可以一起做？等待模型时怎样接待下一位同学？如何判断返回值能不能入库？

这组笔记把《讲解 Pydantic 与 Field》分享对话中的七次提问按学习顺序重排，并在第 8 章延伸到 Agent 决策。每章都可以单独运行，先猜结果，再用代码验证。

| 章节 | 要解决的问题 | 动手实验 |
| --- | --- | --- |
| [01 · Pydantic 与 Field](docs/01-pydantic.md) | 类型标注、字段约束、嵌套模型各管什么？ | 定位第二条引用里的错误 |
| [02 · 协程与事件循环](docs/02-asyncio.md) | 进程、线程和协程由谁调度？ | 观察等待与恢复 |
| [03 · 并发与并行](docs/03-concurrency.md) | 3、2、4 秒的任务会同时开始吗？ | 对照启动、完成和返回顺序 |
| [04 · LangChain 调用方式](docs/04-langchain.md) | 流式输出一定不会阻塞吗？ | 用同一个对象试四种调用 |
| [05 · 锁与并发控制](docs/05-locks.md) | 单线程为什么也会超卖？ | 复现并修正竞态条件 |
| [06 · DAG 与异步调度](docs/06-dag.md) | 如何决定下一个可以执行的任务？ | 编写 PDF 分析调度器 |
| [07 · LCEL 与 LangGraph](docs/07-workflow.md) | 如何让两路检索汇合，再校验答案？ | 搭建一个离线问答工作流 |
| [08 · 有限状态机与状态图](docs/08-fsm.md) | 查不到答案时，该换工具还是结束？ | 跟踪三条决策路径，验证循环上限 |

## 运行方法

使用 Python 3.12。第 2、3、5、6 章只用标准库。其余章节可在仓库根目录用 uv 建立临时学习环境，以下为验证时使用的版本。

```bash
export UV_CACHE_DIR=/tmp/async-notes-cache
lesson_dir=$(mktemp -d)
uv venv --python 3.12 "$lesson_dir/venv"
source "$lesson_dir/venv/bin/activate"
uv pip install 'pydantic==2.14.4' 'langchain-core==1.9.8' 'langgraph==1.3.6'
```

将任一章完整的 Python 代码块保存成 `lesson.py`，执行 `python lesson.py`。安装后，所有示例都可离线运行，不需要模型密钥。模拟延时用来观察执行顺序，不能用来估算真实服务性能。

**整理说明**　分享页中关于锁的整条回复未能正常显示，第 5 章依照原问题和上下文补写。各章代码为教学重写，流程图和执行时间线替代了原对话中的交互演示。

**延伸阅读**　[Pydantic 字段](https://docs.pydantic.dev/latest/concepts/fields/) · [asyncio 任务](https://docs.python.org/zh-cn/3/library/asyncio-task.html) · [同步原语](https://docs.python.org/zh-cn/3/library/asyncio-sync.html) · [拓扑排序](https://docs.python.org/zh-cn/3/library/graphlib.html) · [LangChain 模型](https://docs.langchain.com/oss/python/langchain/models) · [LangGraph 图接口](https://docs.langchain.com/oss/python/langgraph/graph-api)
