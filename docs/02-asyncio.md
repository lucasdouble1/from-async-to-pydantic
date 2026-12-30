# 02 · 等待期间，谁来执行下一步？

餐厅里，厨师把饭放进电饭锅，趁煮饭时切菜。理解异步的关键是分清两件事：一道菜还没做好，厨师是否也必须停下？

| 概念 | 在程序里负责什么 |
| --- | --- |
| 程序与进程 | 文件中的指令运行起来形成进程，进程有自己的地址空间等资源 |
| 线程 | 操作系统调度的执行单元。同一进程内的线程通常共享内存 |
| 协程 | 能暂停和恢复的计算过程，暂停时保留局部变量和执行位置 |
| 事件循环 | 运行就绪回调，跟踪计时器和 I/O 事件，驱动任务前进 |

同步接口常常要等到调用返回才能执行下一句。阻塞描述线程是否被等待占住。异步接口允许挂起当前任务，让同一线程继续处理别的任务。即使在 `async def` 内，普通的阻塞调用仍会占住线程。

## 跟踪一次暂停

```python
import asyncio

async def cook(ready):
    print("开始煮饭")
    await ready.wait()
    print("米饭完成")
    return "米饭"

async def main():
    ready = asyncio.Event()
    coro = cook(ready)
    print("已创建协程")
    task = asyncio.create_task(coro)
    await asyncio.sleep(0)
    print("切菜")
    ready.set()
    assert await task == "米饭"

asyncio.run(main())
```

默认调度下，输出依次是“已创建协程 → 开始煮饭 → 切菜 → 米饭完成”。`cook(ready)` 只创建协程对象。`create_task` 登记任务，`sleep(0)` 主动让出一次执行机会。`Event` 初始未设置，等待者在 `set()` 后才可继续。

- **Awaitable** 是能放在 `await` 后面的对象。协程、Future 和 Task 都属于这一类。
- **Future** 表示稍后得到的结果或异常。**Task** 驱动协程，也是能被等待的 Future。直接 `await coro` 不会自动创建独立任务。
- **底层过程**　在常见的 Unix 事件循环中，选择器通过 epoll、kqueue 等机制等待套接字就绪。循环处理 I/O，完成相应 Future，再将等待它的任务安排到就绪队列。计时器到期也能唤醒任务。不同平台的实现可以不同。

**面试题**　每遇到一次 `await` 都会切换任务吗？如果结果已经就绪，执行可以直接继续。若把长时间的 `time.sleep()` 放入协程，整个循环线程都得等。异步延时用 `await asyncio.sleep()`，只能同步调用的阻塞 I/O 可考虑 `await asyncio.to_thread(func, arg)`。

[返回目录](../README.md)
