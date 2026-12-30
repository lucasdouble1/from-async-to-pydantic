# 从 asyncio 到 Pydantic：搭建并验证 Python 云环境

假设异步接口返回了商品数量 `"3"`，程序需要整数才能计算总价。如果接口返回 `"bad"`，程序又该在哪里发现问题？本练习用一个不依赖外部服务的小例子，演示如何等待数据、校验输入，并验证两条执行路径。

## 1. 确认起点

首次配置时，仓库没有提交、依赖清单或测试。可以在仓库根目录用以下命令区分本地状态和远端状态。

```bash
git status -sb
git ls-remote origin
```

当时第一条显示 `No commits yet on work`，第二条成功执行但没有输出。前者说明本地分支还没有提交，后者说明远端没有列出可见引用，包括预期的 `main`。如果第二条报错，应先排查网络或访问权限。

因此，本次按仓库名选择了 Python 3.12.14、uv 0.13.9 和 Pydantic 2.14.4 作为练习环境。后续如果项目提供版本要求和锁文件，应优先遵循项目说明。

## 2. 创建或复用虚拟环境

在本云环境的 Bash 中依次执行下面的代码块。虚拟环境和下载缓存都放在仓库外，避免把依赖文件提交到 Git。

```bash
cd /workspace/from-async-to-pydantic
export UV_CACHE_DIR=/workspace/.cache/uv
venv=/workspace/.venvs/from-async-to-pydantic
if [ ! -x "$venv/bin/python" ]; then
  uv venv --python 3.12 "$venv"
fi
uv pip install --python "$venv/bin/python" 'pydantic==2.14.4'
uv pip check --python "$venv/bin/python"
```

- `uv venv` 创建独立的 Python 环境。重复运行时，条件判断会保留已有解释器。
- `--python` 指定安装目标，即使还没激活环境，也能把包装到正确的位置。
- `==2.14.4` 固定 Pydantic 的版本。间接依赖仍可能变化，完整复现所有版本需要锁文件。
- `uv pip check` 检查已安装包的依赖关系。下一步再实际运行代码，确认数据处理行为。

每次打开新终端，执行以下命令激活已创建的环境。

```bash
source /workspace/.venvs/from-async-to-pydantic/bin/activate
python -c 'import sys, pydantic; print(sys.executable, pydantic.__version__)'
```

确认解释器路径位于 `/workspace/.venvs/from-async-to-pydantic/` 下，并且版本为 `2.14.4`。

## 3. 等待数据并校验数量

在刚才的终端直接运行以下示例。它用 `asyncio.sleep(0)` 模拟一次让出执行权的过程，无需联网。

```bash
python - <<'PY'
import asyncio
from pydantic import BaseModel, ValidationError


class Item(BaseModel):
    count: int


async def fetch_item(value: str) -> dict[str, str]:
    await asyncio.sleep(0)
    return {"count": value}


async def main():
    data = await fetch_item("3")
    item = Item.model_validate(data)
    assert item.count == 3 and isinstance(item.count, int)
    print("数量翻倍后为", item.count * 2)

    invalid = await fetch_item("bad")
    try:
        Item.model_validate(invalid)
    except ValidationError as exc:
        error = exc.errors()[0]
        assert error["loc"] == ("count",)
        print("校验失败的字段为", error["loc"][0])
    else:
        raise AssertionError("无效数量被意外接受")


asyncio.run(main())
PY
```

预期输出如下。

```text
数量翻倍后为 6
校验失败的字段为 count
```

### 为什么结果是 6？

1. 调用 `fetch_item("3")` 会创建协程对象。`await` 等待协程完成，得到字典 `{"count": "3"}`。`asyncio.run` 负责启动事件循环并运行主协程。
2. 原始值是字符串，直接执行 `"3" * 2` 会得到 `"33"`。Pydantic 默认允许将符合整数格式的字符串转换为整数。模型校验后，`item.count * 2` 执行整数乘法。
3. `"bad"` 无法转换为整数，Pydantic 抛出 `ValidationError`。检查 `loc` 可以确认问题出在数量字段。若错误输入意外通过，`else` 会让示例明确失败。

**动手练习**　在第一次调用时改用 `Item.model_validate(data, strict=True)`。预测哪一行会失败，再运行验证。严格模式要求这里的输入已经是整数，因此字符串 `"3"` 也会触发校验错误。把输入字典换成 `{"count": 3}` 即可通过。

## 4. 排查配置问题

| 现象 | 检查与处理 |
| --- | --- |
| uv 报 `Could not acquire lock` | 继续看底层错误。本次出现 `Read-only file system`，默认缓存目录不可写。设置第 2 节的 `UV_CACHE_DIR` 后重试即可。 |
| uv 提示无法创建硬链接 | 缓存与虚拟环境可能位于不同文件系统。若已自动改为复制且安装成功，可继续验证。 |
| Python 提示找不到 Pydantic | 用 `python -c 'import sys; print(sys.executable)'` 检查解释器路径，再激活目标环境。 |

## 5. 区分当前验证与后续复用

本次配置重复执行了安装步骤，5 个包通过依赖兼容性检查。示例验证了异步执行、整数转换和错误处理。初始仓库没有应用或测试套件，因此尚无项目级测试结果。

云环境草稿中的 `install_script` 保存安装步骤，`start_skill` 保存进入目录、激活环境和检查依赖的说明。保存草稿后还需在环境设置中审核、保存并发布，后续任务才能复用该版本。新终端仍需激活虚拟环境。本练习无需启动常驻服务。
