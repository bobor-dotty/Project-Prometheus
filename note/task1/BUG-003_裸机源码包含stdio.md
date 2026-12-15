# 踩坑记录：裸机源码还包含 `stdio.h`、`printf` 和 `main`

> 复盘记录：由教练根据真实终端截图与源码检查整理；第 3 节为按实际尝试反推的复盘推断（非逐字自述）。

## 0. 元信息

- 编号：BUG-003
- 日期：2026-12-15
- 关联任务卡：[任务卡 01](01_任务卡学习记录.md)
- 关联概念：freestanding / hosted C、交叉工具链、裸机环境
- 当前状态：已解决

## 1. 现象

- 我当时在做什么：把编译选项改对后，用交叉编译器编译 `labs/w01/test1.c`。
- 我执行的命令（当时截图内容）：

```sh
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im labs/w01/test1.c -o labs/w01/test1.o
```

- 实际报错（原文）：

```text
labs/w01/test1.c:1:9: fatal error: stdio.h: No such file or directory
compilation terminated.
```

- 当时的源码仍是带操作系统的宿主（hosted）写法：开头有 `#include<stdio.h>`，里面有 `main` 和 `printf`。
- 我是在哪一步发现它不对的：编译器在预处理阶段就停下，没有产生 `.o`。

## 2. 最小复现

- 最小复现条件：保留 `#include<stdio.h>`（以及依赖 libc 的 `printf`），再用 `riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im` 编译。
- 期望结果：只编译 `add` 这个不依赖任何库的纯计算函数。
- 实际结果：预处理阶段报找不到 `stdio.h`。

## 3. 我最初猜测（复盘推断）

- 我可能以为交叉编译器安装坏了或缺了某个包，应该去装 `libc` 开发包。
- 另一层可能是：我知道要改源码，但还没把 `main`/`printf` 一起删掉。

## 4. 排除与定位过程

| 我怀疑什么 | 我做了什么实验/查了什么资料 | 看到什么结果 | 支持 / 排除 |
|---|---|---|---|
| 交叉编译器本身坏了 | 查看版本与可用选项；用同一编译器在源码清理后再次编译 | 版本 10.2.0 正常；清理后能生成 ELF32 RISC‑V 目标文件 | 排除工具坏 |
| 缺的“库文件”要不要装 | 理解 `riscv64-unknown-elf-*` 是裸机交叉工具链；本任务要求 freestanding、只需要纯计算的 `add` | 不提供宿主 Linux libc 的 `stdio.h`；任务也不使用任何库 | 不需要装宿主 libc，排除错误方向 |
| 是否源码还依赖 C 库 | 回看源码：含 `#include<stdio.h>`、`printf`、`main` 和先前声明 | 这些都是宿主程序写法 | 证实 |

## 5. 根因

- 属于哪一层：宿主/裸机环境混淆，C 库依赖。
- 因果链：`stdio.h` 和 `printf` 依赖宿主 C 库及其底层系统调用，而我们的目标只是裸机 RV32IM，没有 libc；所以交叉工具链找不到该头文件。任务要求本来就是只写一个 `add` 函数，不需要任何输入/输出。

## 6. 修复与验证

- 最小修改：删除 `#include<stdio.h>`、`printf`、`main` 及无关声明，只保留 `add` 函数。
- 为什么这样改有效：不依赖任何标准库；只需把数据放进寄存器/栈，并由 ABI 通过 `a0` 返回。
- 修完后的验证：同一交叉编译器成功输出目标文件；后来读回 `file` 为 ELF32 little-endian REL RISC‑V soft-float ABI，`nm` 只剩 `add`（最终版）。
- 一开始无效/不采用的思路：为了消掉 `stdio.h` 报错而去装 libc 或混用 `/usr/include`。这会把宿主依赖带入裸机目标，不是正确方向，未采用。

## 7. 防止再犯

- 一句话教训：**编译器说“没有某个头文件”，先问：这个平台到底有没有、需不需要这个库？不要马上去安装。**
- 以后应该做的检查：编译前明确目标是 freestanding 还是 hosted；guest 源码不得依赖宿主 libc；需要标准库时也在自己的 runtime 里实现并验证。
- 这类问题还可能藏在哪里：在 RV32IM guest 或 `rt/` 无意引入 `<stdio.h>`、`malloc`、`math.h`、`printf` 或依赖 OS 的接口。

## 8. 归档

- 相关概念卡：暂无
- 相关实验记录：无
- 原始日志：关键命令行和编译器报错已在第 1 节按截图原文摘录
