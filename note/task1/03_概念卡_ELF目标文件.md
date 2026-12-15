# 概念卡：ELF 可重定位目标文件（Relocatable Object，`.o`）

> 复盘记录：教练根据任务卡 01 的真实工具输出整理，供复习用。掌握程度栏留给你每次复习时自评。

## 0. 元信息

- 别名 / 英文全称：ELF relocatable file / relocatable object；链接器（linker）的输入。
- 首次遇到：2026-12-15，任务卡 01，`labs/w01/test1.o`。
- 复习自评（按真实感觉勾，档案不替你打分）：
  - [ ] 见过，能认出来
  - [ ] 能用自己的话解释
  - [ ] 能手算 / 推导最小例子
  - [ ] 能在代码或工程里应用
  - [ ] 能教别人并回答边界问题

## 1. 一句话定义（合上资料写）

目标文件是编译器/汇编器生成的一种 ELF 文件：里面有**机器码、数据、符号表和重定位信息**，但还没有和其他模块链接成最终可执行程序。在 ELF 头里它的类型是 `REL`（Relocatable file）。

## 2. 为什么 Prometheus 需要它

我们的 RV32IM 模拟器（VM）最后要读入 guest 程序；可执行文件通常由链接器把多个 `.o` 合并、分配地址并解析符号后生成。看懂 `.o` 里的架构、符号和机器码，是读懂 ELF 装载、重定位与指令编码的前一步。任务卡 01 用最小的 `add` 函数先确认：交叉编译器真的产出了我们目标平台的机器码。

## 3. 精确机制（把模糊词全部消掉）

- **ELF 头**（`readelf -h` 看）：
  - `Class: ELF32` 表示 32 位 ELF；`Data: little endian` 表示小端；
  - `Type: REL (Relocatable file)` 表示可重定位目标文件，不是可执行文件；
  - `Machine: RISC-V` 表示目标架构是 RISC‑V；
  - `Number of program headers: 0`：本文件没有用于加载执行的程序头表（分段是链接后的可执行文件才关心的东西）。
- **RISC‑V 属性**（`readelf -A` 看）：`Tag_RISCV_arch: "rv32i2p0_m2p0"` 表明目标是 RV32I（基础整数指令集 2.0 版）+ M 扩展（乘除法扩展 2.0 版）；`soft-float ABI` 表示使用 `ilp32` 的 soft-float 调用约定。没有 F/D/C 等扩展。
- **节（section）**：`.text` 放可执行机器码；`.data` 放已初始化数据；`.bss` 放未初始化数据（我们的 `add` 只用到 `.text`，数据段是空的）；`.symtab`/`.strtab` 是符号表/字符串表；`.riscv.attributes` 保存属性；有外部调用时还会有 `.rela.*` 重定位项。
- **如何读它**：
  - `file`：快速看轮廓（ELF32/64、LSB、relocatable、RISC‑V、soft-float ABI）；
  - `readelf -h` / `-A`：看 ELF 头与 RISC‑V 属性；
  - `nm`：看**符号表**；大写 `T` 表示位于 `.text` 段的全局文本符号；
  - `objdump -d`：把 `.text` 的字节解码成汇编指令；
  - 三者作用不同，任何一个都不能单独证明“任务通过”。
- **单位/位宽**：目标是指令长固定 32 位的 RV32IM（`e_machine` 只给 RISC‑V 大类，具体子集要看属性里的 `rv32i2p0_m2p0`）。

## 4. 最小手算例子（用你真实的文件）

```text
文件大小：732 字节
file：ELF 32-bit LSB relocatable, UCB RISC-V, soft-float ABI, version 1 (SYSV), not stripped
readelf -h：Class ELF32 / Data little endian / Type REL / Machine RISC-V
readelf -A：Tag_RISCV_arch: "rv32i2p0_m2p0"；Tag_RISCV_stack_align: 16-bytes
nm：00000000 T add
objdump：0x1c: 00f707b3  add a5,a4,a5
```

`objdump` 里显示的 `mv a0,a5` 和 `ret` 是反汇编器列出的伪指令助记符，它们仍由真实机器码编码；读机器码时要以字节/规范为准，不要只记助记符。完整原始输出在 [最终复检](evidence/2026-12-15_最终目标文件复检.txt)。

## 5. 边界、易混点与常见坑

- **`.o` 后缀不等于目标文件正确**：你之前用主机 `gcc` 得到的 x86‑64 `DYN` 可执行文件就是反例；必须看 `readelf`。
- **REL 不是可直接运行的程序**：它还没有经过链接、没有最终运行地址，也没有操作系统加载它；要等后续链接/装载或我们自己的 VM。
- **`main` 不会自动消失**：只要源码里还定义一个 `main`，哪怕函数体空着，`nm` 也会列出 `T main`；任务只要求 `add`。[BUG-004](BUG-004_main没删干净.md)
- **符号不代表实现一定正确**：`nm` 只能证明名字/类型/地址存在；还要看 `objdump` 的实际指令，之后还要写输入输出测试。
- **宿主与裸机是两套世界**：`stdio.h`、`printf` 属于宿主 libc，不在裸机交叉编译目标里。[BUG-003](BUG-003_裸机源码包含stdio.md)
- 不适用范围：本卡只讲 32 位小端 RV32 可重定位目标文件；可执行文件、共享库、压缩指令、硬件浮点的 ELF 属性这里没有展开。

## 6. 闭卷自测三问（先盖住答案）

1. **如果没有 `.o` 这种中间形式，链接器会遇到什么问题？**
   参考答案：只有源代码不能直接组合链接；每个 `.c` 需要先编译成含机器码与符号定义/引用的目标文件，链接器才能把多个目标模块放到一起、解析引用并分配地址。
2. **给你当前 732 字节文件的几个字段，你怎么一步步确认它是给 RV32IM 的目标文件而不是宿主程序？**
   参考答案：先 `file`/`readelf -h` 确认 ELF32、little endian、REL、RISC‑V；再 `readelf -A` 看 `rv32i2p0_m2p0`；`nm` 只应出现 `add`；`objdump -d` 的指令应为 RISC‑V 并且 `0x1c` 是加法。
3. **改一个条件会怎样？举一个你实测的例子。**
   参考答案：把编译命令换成 WSL 的主机 `gcc`，输出就变成 ELF64 x86‑64 DYN 可执行文件；如果保留空壳 `main`，`nm` 会多出 `T main`。这两点都在 BUG 卡里有原始字段。

## 7. 依据与出处

- 工具/标准：GCC 交叉工具链自带帮助；ELF 与 RISC‑V ELF 属性；`readelf`/`nm`/`objdump` 的真实输出。
- 实测证据：[最终目标文件复检](evidence/2026-12-15_最终目标文件复检.txt)（sha256：`8645a117…132d020` 对应 732 B 的 `test1.o`）。
- 相关任务卡：[任务卡 01](01_任务卡学习记录.md)；相关坑：[BUG-001](BUG-001_用主机gcc编译成x86程序.md)、[BUG-004](BUG-004_main没删干净.md)。

## 8. 与已有知识的连接

- 依赖的概念：C 编译流程（预处理→编译→汇编）、二进制、小端。
- 被谁使用：后续的 ELF 装载、指令译码、链接（以及写 VM 时读入 guest 程序）。
- 接进 Project Prometheus 的哪一部分：属于 P1 VM 核心的“程序装载与执行”前置知识；我们最终要自己读 ELF、自己解码 `00f707b3` 这样的指令。
