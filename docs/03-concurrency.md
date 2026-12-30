# 03 · A 等 3 秒、B 等 2 秒、C 等 4 秒

**三个任务通常先后启动，但等待时间可以重叠。** 假设它们相互独立，启动开销很小，而且耗时几乎全是等待网络。事件循环在一个线程里依次执行 A、B、C 的开头，各自发起请求后挂起。观察秒级时间线，它们看起来几乎同时出发。

```text
时刻（秒）  0    1    2    3    4
A          |====|====|====✓
B          |====|====✓
C          |====|====|====|====✓
```

串行约需 9 秒。并发时最慢的 C 决定整体耗时，理想情况下约 4 秒。若 B 必须等 A 返回后才能开始，而 C 独立，总时间就变成 `max(3+2, 4) = 5` 秒。

## 实验：完成顺序和结果顺序

将一秒缩短为 0.1 秒，观察输出。

```python
import asyncio
from time import perf_counter

async def work(name, delay, start):
    print(name, "开始", round(perf_counter() - start, 3))
    await asyncio.sleep(delay / 10)
    print(name, "完成", round(perf_counter() - start, 3))
    return name

async def main():
    start = perf_counter()
    jobs = [work(k, t, start) for k, t in [("A", 3), ("B", 2), ("C", 4)]]
    results = await asyncio.gather(*jobs)
    print("返回", results)
    assert results == ["A", "B", "C"]

asyncio.run(main())
```

通常先看到 B 完成，然后是 A、C。`gather` 会调度传入的协程，按输入顺序收集结果。想先处理最快返回的一份，可在 Python 3.12 中用 `for job in asyncio.as_completed(jobs)` 再 `await job`。比较两种写法时要重新创建协程对象。

**练习**　把 `results = await asyncio.gather(*jobs)` 换成 `results = [await job for job in jobs]`。总耗时接近 0.9 秒，因为每次都要等上一个协程返回才会开始下一个。若列表里预先存放的是已经调度的 Task，逐个等待仍可能有重叠。

## 并发、并行与 GIL

并发关心多个任务在同一时段内都有进展，并行关心它们能否在同一时刻执行。操作系统可以抢占线程，单线程事件循环中的协程则依靠协作式让出。

| 任务 | 优先考虑 | 原因 |
| --- | --- | --- |
| 大量异步 HTTP 请求 | asyncio | 网络等待可重叠 |
| 遗留同步网络 SDK | 有界线程池 | 避免阻塞事件循环，注意 SDK 的线程安全 |
| 大量纯 Python 计算 | 进程池 | 常规启用 GIL 的 CPython 中，同一解释器通常一次只有一个线程执行 Python 字节码 |

**面试题**　把三个纯计算函数改成 `async def` 能缩短到 4 秒吗？如果函数一直占用循环线程，其他任务就无法前进。多进程还需考虑启动、序列化和通信成本。释放 GIL 的原生扩展可能从多线程中获益。

[返回目录](../README.md)
