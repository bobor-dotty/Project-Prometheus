# 踩坑记录：`scanf` 等键盘输入，没有接收命令行参数

## 0. 元信息

- 编号：BUG-002
- 日期：2026-12-15
- 关联任务卡：03（R 型 C 译码器）
- 关联概念：`main(int argc, char *argv[])`、命令行参数 vs 标准输入、`strtoul`、未初始化变量
- 当前状态：已解决（最终改用 `argc/argv + strtoul` 四道校验）

## 1. 现象

- 我当时在做什么：前两轮提交的 `labs/w02/rv_decode_r.c` 入口是：

```c
int main(){
    uint32_t instruction;
    scanf("0x%x",&instruction);
    ...
}
```

- 我原本预期会发生什么：终端 `/tmp/rv_decode_r 00f707b3` 能把后面的 `00f707b3` 当作输入。
- 实际发生了什么：
  - 程序根本没有用后面的参数；它调用 `scanf` 去读**标准输入**。没有管道/重定向时，它就在终端等待键盘输入，看起来像“卡住”。
  - 教练复核带参数但 `</dev/null`：打印 `NO R-type!` 且退出码 0（`scanf` 失败，`instruction` 未初始化后又被使用，属未定义行为）。
  - 反过来用管道喂 `printf '0x00f707b3\n' | /tmp/rv_decode_r` 时能打印 ADD/字段，看起来“能工作”，但**调用方式仍是错的**：题目要求参数经 `argv` 传入。
  - 用户随后连续问：“main 仍然没有接收命令行参数是什么意思？”“再和我讲一讲命令行参数的相关语法和细节”“对于我的程序，怎么改”“检查部分怎么写，我毫无头绪，和我讲讲逻辑”。

## 2. 最小复现

- 初版相关代码（节选）：

```c
int main(){
    uint32_t instruction;
    scanf("0x%x",&instruction);
    uint32_t opcode = instruction & 0x0000007f;
    ...
}
```

- 复现命令和结果（教练复核）：

```bash
# 按任务卡用命令行参数：参数被忽略，程序读不到 stdin，instruction 未初始化
/tmp/rv_decode_r 00f707b3 </dev/null
# 实际：NO R-type!  退出码 0（未初始化即 UB，结果不可靠）

# 用管道喂 stdin 反而出结果：这说明旧程序只走 stdin
printf '0x00f707b3\n' | /tmp/rv_decode_r
# 实际：opcode:33 ... ADD!（但不符合 argv 契约）

# 最终代码必须这样：
gcc ... labs/w02/rv_decode_r.c -o /tmp/rv_decode_r
/tmp/rv_decode_r 00f707b3   # 输出 opcode:33 … ADD!，退出码 0
/tmp/rv_decode_r            # 无参数 → Wrong!，退出码 1
```

- 期望结果：只从 `argv[1]` 读取字符串；无/多参数先拒绝；解析失败不使用未初始化值。
- 实际结果（初版）：入口与任务契约不符，另外有未初始化变量风险。

## 3. 我最初的猜测

- 用户不只是报错，而是明确表示“main 仍然没有接收命令行参数是什么意思？”“毫无头绪”——说明当时不清楚入口语法与输入通道（这是有原话依据的困惑）。
- 未记录的猜测不补写；下面按教练实际讲解定位。

## 4. 排除与定位过程

| 我怀疑什么 | 我做了什么/讲解 | 看到的结果或结论 | 支持 / 排除 |
|---|---|---|---|
| 是程序算错位了吗？ | 用管道 stdin 喂 `0x00f707b3` | 初版能打印 `opcode:33…ADD!`，位段代码基本正确 | 排除根本问题在掩码/移位 |
| 是用户运行时写错命令？ | 直接看 `main` 签名，`argv` 完全没声明 | `int main()` 未声明接收参数，函数体内没有 argv 可访问，`scanf` 只读 fd0 | 支持：入口层缺失 |
| 只把 `scanf` 改成读一行就行？ | 任务卡 03 明说从命令行接一个字，例 `/tmp/rv_decode_r 00f707b3`；没有 argv 就取不到那个字符串 | 必须用标准 `main(int argc, char *argv[])` 并解析 `argv[1]` | 排除 stdin 方案 |
| 是否只要解析出数就行？ | 讨论 `strtoul` 的 `end/errno/UINT32_MAX` 检查、返回码约定 | 还有缺参/非法/尾垃圾/越界问题；最终用四道守卫解决 | 说明入口 + 校验是一组 |

- 最终问题缩小到：**把 C 的 `main` 参数语法与标准输入混淆，且把命令行字符串误当作可直接用的整数。**

## 5. 根因

- 属于：C 语言基础概念（main 签名、指针/字符串、scanf）+ 程序接口规范。
- 因果链：
  - 写 `int main()` 时没有声明 `argc/argv`，所以 shell 传入的命令行单词没有可访问的变量；
  - `scanf` 只读标准输入（文件描述符 0）；命令行参数在另一条通道 `argv` 里，两者不会自动连通；
  - `argv[1]` 是 `char *` 字符串，不是 `uint32_t` 数值，需要 `strtoul` 转换并检查；
  - `scanf` 失败时不检查返回值，`instruction` 未初始化，之后拿它做位运算属于未定义行为。

## 6. 修复与验证

- 最小修改：
  1. `int main(){` → `int main(int argc, char *argv[])`；删掉 `scanf("0x%x",&instruction);`。
  2. `if (argc != 2)` → 打印错误并 `return 1;`（保证访问 `argv[1]` 前有参数）。
  3. `errno=0; char *end; unsigned long v = strtoul(argv[1], &end, 16);`
  4. 四道检查：`end == argv[1]`、`*end != '\0'`、`errno == ERANGE || v > UINT32_MAX` → 任一成立 `return 1;`。
  5. 全部通过才 `uint32_t instruction = (uint32_t)v;`，然后才进入原来的掩码/switch。
- 最终实测：`00f707b3` → 字段 + ADD! exit0；`40f707b3` → 字段 + SUB! exit0；无参数/多参数/空串/zz/00f707b3zz/0x/0x100000000/32个f → `Wrong!` exit1。详情见 [最终验收证据](evidence/2026-12-15_最终验收_编译测试输出.txt)。
- 为什么有效：入口只接受恰好一个用户参数；`strtoul` 的 endptr 指出消费停点，三个条件分别拒无数字/尾部垃圾/越范围；未通过校验绝不使用 `v` 或 `instruction`。
- 一开始无效的尝试：只把 `__uint32_t` 改 `uint32_t`、将 `scanf` 格式里的字段打印修好但不改 `main`，当然仍不能吃命令行参数；直到采用 `argv` 后，之前的管道输出才不再成为“假通过”。

## 7. 防止再犯

- 一句话教训：**题目说“从命令行接收一个参数字”时，入口必须声明 `argc/argv`；测试时要只给 argv、不喂 stdin。**
- 以后复测：

```bash
/tmp/rv_decode_r 00f707b3 </dev/null   # 仍必须正确，证明不依赖 stdin
/tmp/rv_decode_r </dev/null            # 无参数 → Wrong!，exit 1
echo $?                               # 看退出码，不只看 printf
```

- `printf` 有输出不等于成功；错误路径要 return 非零；`scanf` 的返回值在保留时也必须检查，初版还用了未初始化变量（UB）。
- 相关概念卡：[03 命令行参数与 strtoul 校验](03_概念卡_命令行参数与strtoul校验.md)；同类问题可能藏在未来任何工具：命令行选项/文件名/数值一律从 `argv` 读，不偷看键盘。

## 8. 归档

- 相关概念卡：[03 命令行参数与 strtoul 校验](03_概念卡_命令行参数与strtoul校验.md)
- 相关任务记录：[01 任务卡学习记录](01_任务卡学习记录.md) §3.1、§3.5、§5
- 原始日志：教练初版 stdin/argv 对比沿用当次复核记录（摘要见上）；最终 argv 六向量和错误输入完整输出在 [最终验收证据](evidence/2026-12-15_最终验收_编译测试输出.txt)。用户逐字提问见 [教学对话关键原文](evidence/2026-12-15_教学对话关键原文.txt)。


## 9. 完整错误程序原文

- 第一次提交 v1：[evidence/2026-12-15_错误版本v1_原始程序.c.txt](evidence/2026-12-15_错误版本v1_原始程序.c.txt)（第 3～5 行的 `int main()`、`scanf`）。
- 第二次提交 v2：[evidence/2026-12-15_错误版本v2_原始程序.c.txt](evidence/2026-12-15_错误版本v2_原始程序.c.txt)（第 4～6 行仍 `int main()` + `scanf`；第 50 行仍 `return 0;`）。
- 两版逐行对照与当天 argv/stdin 实测见 [02 错误版本对照](02_错误版本对照_三轮程序与原因.md) 与 [复核摘录](evidence/2026-12-15_错误版本复核摘录.txt)。
