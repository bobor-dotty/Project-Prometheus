# 概念卡：命令行参数（`argc/argv`）、标准输入与 `strtoul` 校验

> 复习目标：能解释并手写一个从 `argv[1]` 取字符串、转成 32 位无符号数、拒绝错误输入的宿主 C 程序入口。2026-12-15 任务卡 03 的讲解整理。

## 1. 两种完全不同的输入通道

```text
命令：/tmp/rv_decode_r 00f707b3
      └── argv[0] ──┘ └argv[1]┘
```

| 通道 | 从哪里来 | 谁负责读 | 本卡的用途 |
|---|---|---|---|
| 命令行参数 | shell 解析命令行，操作系统交给 `main` 的 `argv` 数组 | `main(int argc, char *argv[])`，程序直接看 `argv[1]` | **本卡要求** |
| 标准输入 stdin | 键盘、`printf ... \| 程序`、`< file` 重定向；文件描述符 0 | `scanf`、`fgets`、`getchar` 等 | 初版误用；不是本卡输入方式 |

- 旧程序 `int main()` + `scanf("0x%x", &instruction);` 运行时，后面跟的 `00f707b3` 根本不在它的变量里。没有管道/重定向时它会等待键盘输入；`</dev/null` 时 `scanf` 失败，若仍用未初始化变量就是未定义行为。
- 管道 `printf '0x00f707b3\n' | /tmp/rv_decode_r` 确实能喂给 `scanf`，也会打印出 ADD，但**程序仍不满足命令行契约**：调用者按任务卡给参数时它不读。输出看起来对不代表入口对。

## 2. shell 怎样把一行变成 `argv`

| 终端里的命令 | `argc` | `argv[1]` 等 |
|---|---:|---|
| `/tmp/rv_decode_r` | 1 | 只有 `argv[0]`，没有 `argv[1]` |
| `/tmp/rv_decode_r 00f707b3` | 2 | `argv[1]` = `"00f707b3"` |
| `/tmp/rv_decode_r 0x40f707b3` | 2 | `argv[1]` = `"0x40f707b3"` |
| `/tmp/rv_decode_r 00f707b3 extra` | 3 | `argv[2]`=`"extra"`，应拒绝 |
| `/tmp/rv_decode_r "hello world"` | 2 | 含空格的一个参数，最终解析失败 |
| `/tmp/rv_decode_r < input.txt` | 1 | `<` 是 shell 重定向，不是参数 |

- 普通空格/Tab 分词；成对的单引号、双引号或反斜杠可把字符留在同一个参数里。
- `>`、`>>`、`<`、`|`、`&&`、`&` 等是 shell 语法，不是 `argv` 的内容；`$VAR`、`*` 等未加引号时 shell 可能先展开。
- shell 工作在 Linux 文件系统的当前目录：仓库是 `/home/bobor/Project-Prometheus`；`/tmp` 是另一个系统目录。

## 3. `main` 的语法

```c
int main(void)                       /* 不需要参数 */
int main(int argc, char *argv[])     /* 标准可接收命令行参数的形式 */
int main(int argc, char **argv)      /* 与上一行参数等价：char *argv[] 退化成 char ** */
```

- `argc`：参数个数（`argument count`），包含程序名；类型 `int`。
- `argv`：字符串指针数组；`argv[i]` 的类型是 `char *`，指向以 `'\0'` 结尾的字符串；`argv[i][j]` 才是其中一个字符。
- 标准保证 `argv[argc]` 是空指针 `NULL`。但**必须先用 `argc` 判断**再访问 `argv[1]`；`argc==1` 时读 `argv[1]` 越界。
- `argv[0]` 通常带调用时的程序名/路径，但不要依赖它做业务判断。
- `argv[1]` 是文本，不是数字：`"40"` 是字符 `'4'`、`'0'`，不能直接 `&`/`>>`。需要 `strtoul` 等转换。
- 函数参数中的 `char *argv[]` 与 `char **argv` 同义；`argv[i]` 等价于 `*(argv+i)`。

### 观察用的小程序（可选动手）

```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    printf("argc=%d\n", argc);
    for (int i = 0; i < argc; ++i)
        printf("argv[%d]=%s\n", i, argv[i]);
    return 0;
}
```

分别无参数、一个参数、两个参数、带引号含空格运行，观察 `argc` 和 `argv` 的变化。这是学习用实验，不是本任务卡的最终程序。

## 4. `strtoul` 的语法和行为

```c
#include <stdlib.h>
unsigned long strtoul(const char *nptr, char **endptr, int base);
```

任务卡中的实际调用（最终源码第 15 行附近）：

```c
errno = 0;
char *end;
unsigned long v = strtoul(argv[1], &end, 16);
```

- 传入 `argv[1]`：要解析的字符串；传 `&end`：函数要通过它写回一个 `char *`，所以需要 `char **`，不能只写 `end`。

| 输入 | `v` | `*end` / `end` | 说明 |
|---|---:|---|---|
| `"00f707b3"` | `0x00f707b3` | `'\0'`，读到结尾 | 十六进制允许前导 0；没歧义，因为 base 指定 16 |
| `"0x40f707b3"` | `0x40f707b3` | `'\0'` | base=16 自动接受可选 `0x`/`0X` |
| `"zz"` | 0 | `end == argv[1]` | 一个数位都没消费；必须另查 endptr |
| `"00f707b3zz"` | `0x00f707b3` | `*end == 'z'` | 有尾部垃圾；**返回值是对的也不能算整体合法** |
| `""`、`"0x"` | 0 | 空串时 `end==argv[1]`；`"0x"` 时有残留字符 | 分别被第一、第二道检查拒 |
| `"0x100000000"` | 4294967296 | `'\0'` | 在 64 位 `unsigned long` 里没溢出，但已超 32 位，要比较 `UINT32_MAX` |
| 32 个 `f` | `ULONG_MAX`，并设 `errno=ERANGE` | `'\0'` | 超 `unsigned long` 表示范围 |
| `" 00f707b3"`、`"+00f707b3"` | 合法数值 | `'\0'` | `strtoul` 会跳过前导空白、接受正号；若要严格语法需自己预检 |
| `"-1"` | `ULONG_MAX` 回绕大数 | `'\0'` | 函数接受负号；本程序的 `v > UINT32_MAX` 把它拒掉，但不是“语法拒绝” |

- **`base=16`，不是 0。** 若 `base=0`，以 `0` 开头的字符串会被当作八进制，`"00f707b3"` 读到 `f` 就停，得到错误结果。`base=16` 只按十六进制规则（并识别可选 `0x` 前缀）。
- `strtoul` 允许字母大小写（`a-f`/`A-F`）；它比任务卡的语法更宽容，见 §6。
- 返回类型是 **`unsigned long`**；在 WSL x86-64 宿主这是 64 位（8 字节），不是 `uint32_t`。所以要在 `(uint32_t)` 强制转换**之前**确认数值在 0–`UINT32_MAX`。`(uint32_t)v` 只是截断/转换，不会替你报错。
- `errno` 是一个库错误状态；`strtoul` 发生范围错误时设为 `ERANGE`。调用前要 `errno = 0;`，调用后立刻检查（避免别的函数改动它）。

## 5. 四道检查的逻辑（本卡核心）

```c
if (argc != 2) { ... return 1; }          /* ① 恰好一个参数字符串 */

errno = 0; char *end;
unsigned long v = strtoul(argv[1], &end, 16);

if (end == argv[1]) { ... return 1; }     /* ② 没读到数字 */
if (*end != '\0') { ... return 1; }       /* ③ 读到一半停了，尾部还有字符 */
if (errno == ERANGE || v > UINT32_MAX) { ... return 1; } /* ④ 超范围 */
uint32_t instruction = (uint32_t)v;       /* 四关全过才使用 */
```

1. **`argc != 2`**：本程序恰需 1 个用户参数（argv[0] + argv[1]）。无参/多参都在访问 `argv[1]` 前 return 1。
2. **`end == argv[1]`**：比较两个 `char *` 指针（是否指向同一个起点）。相等意味着函数没消费任何字符，例如 `"zz"`、空串。`end` 是“第一个没被读取的字符的地址”。
3. **`*end != '\0'`**：解引用 `end` 得到停下的那个字符，检查它是不是字符串终止符。不是终止符说明有尾部垃圾（`00f707b3zz`、`0x` 的 `x` 残留等）。
4. **`errno == ERANGE || v > UINT32_MAX`**：逻辑或 `||` 短路；任一成立就拒绝。`ERANGE` 处理超 `unsigned long`；`v > UINT32_MAX`（`0xffffffff`）处理“能装进 unsigned long 但装不进 uint32_t”的值。

**关键区分：**`0xffffffff` 通过四道关（合法 32 位字），其后取低 7 位得 `opcode=0x7f`，不等于 `0x33` → 由 `switch` 打印 NO R-type 并返回 1；这是**第二层“不是 R-type”**，不是格式错误。`0x100000000` 则在第四关被拦为格式/范围错误。两层不要混淆。

## 6. 返回码和更严格的格式边界

- 错误路径 `return 1;` 立即退出；只有合法的 R-type 回到末尾 `return 0;`。shell 用 `echo $?` 看退出码：0 表示成功，非零表示失败。`printf` 打印了 “Wrong!” 不代表进程失败，必须返回值非零；自动脚本只认退出码。
- 任务卡列举的非法情况已通过；但 `strtoul` 还会接受前导空白和 `+`。要按“可选 `0x`/`0X` 后跟一个以上十六进制数字”的严格接口，应在调用前自己扫字符串：
  1. 若前两字符为 `0x`/`0X`，指针前进 2；
  2. 此后必须至少一个字符；
  3. 每个字符必须是 `0-9`、`a-f`、`A-F`；
  4. 不允许空格、`+`、`-` 或其它；
  5. 完成后再调用 `strtoul` 并仍检查范围。
- 这是后续的鲁棒性加固，不是本次代码通过的阻断项；但“以严谨底层工程师标准”值得补。

## 7. 与本卡最终源码的对应

- 第 3–4 行 `#include <stdlib.h>`、`#include <errno.h>`；第 2 行 `<stdint.h>` 提供 `uint32_t/UINT32_MAX`。
- 第 6 行 `int main(int argc, char *argv[])`；
- 第 7–11 行 `argc != 2` → printf `Wrong!` → return 1；
- 第 13–18 行 `errno=0; char *end; strtoul(...,16);` 与三个 if（四道守卫里 ②③④）；
- 第 27 行 `uint32_t instruction = (uint32_t)v;`；之后才是掩码和 `switch`。
- 最终退出码测试：`fd010113`/`0xffffffff` 是 `NO R-type!` exit1；`0x100000000` 等是 `Wrong!` exit1。

## 8. 闭卷检查

- `argc/argv` 谁分配？包括程序名吗？`argv[argc]` 是什么？`argv[1]` 什么类型？`argc==1` 能否访问 `argv[1]`？
- 不写 `if (argc != 2)` 而直接 `strtoul(argv[1], ...)` 在无参数时发生什么？为何要先检查？
- `end` 的类型、初始化和含义是什么？`end == argv[1]` 与 `*end == '\0'` 分别检查什么？
- 为什么 `errno=0` 要在调用前？`ERANGE` 和 `UINT32_MAX` 两项各拦截哪类数？
- 输入 `+00f707b3` 现在为什么会被接受？若按严格任务接口应该在哪一步拒绝？
- 用 `echo $?` 设计一条能证明“非 R-type 返回 1”的测试；只截 stdout 够不够？
