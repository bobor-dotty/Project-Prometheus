#include<stdio.h>
#include<stdint.h>
#include <stdlib.h>   /* strtoul */
#include <errno.h>    /* errno, ERANGE */

int main(int argc, char *argv[]){
    if (argc != 2) {
        printf("Wrong!");
        return 1;
    /* 打印用法错误，然后 return 1; */
}

    errno = 0;
    char *end;
    unsigned long v = strtoul(argv[1], &end, 16);
    if (end == argv[1]){printf("Wrong!");  return 1;}
    if (*end != '\0') {printf("Wrong!"); return 1; }
    if (errno == ERANGE || v > UINT32_MAX) {printf("Wrong!"); return 1; }
/* 在这里检查 strtoul 的结果：
   - 一个十六进制数字都没读到 → 错误
   - end 没有指向字符串结尾 → 有尾部垃圾，错误
   - errno == ERANGE 或 v 超过 UINT32_MAX → 越界，错误
   - 如果需要严格拒绝空格、正负号等，也要在这里先判断
   出错时打印原因并 return 1;
*/

    uint32_t instruction = (uint32_t)v;

/* 这一行之后，原来的 mask、字段提取和 switch 原样接上 */
    
    uint32_t mask_opcode = 0x0000007f;
    uint32_t mask_rd = 0x00000f80;
    uint32_t mask_funct3 = 0x00007000;
    uint32_t mask_rs1 = 0x000f8000;
    uint32_t mask_rs2 = 0x01f00000;
    uint32_t mask_funct7 = 0xfe000000;

    uint32_t opcode = instruction & mask_opcode;
    uint32_t rd = (instruction & mask_rd)>>7;
    uint32_t funct3 = (instruction & mask_funct3)>>12;
    uint32_t rs1 = (instruction & mask_rs1)>>15;
    uint32_t rs2 = (instruction & mask_rs2)>>20;
    uint32_t funct7 = (instruction & mask_funct7)>>25;
    switch(opcode){
        case 0x33: 
        printf("opcode:%x\n",opcode);
        printf("funct7:%x  funct3:%x\n",funct7,funct3);
        printf("rd=x%d  rs1=x%d  rs2=x%d\n",rd,rs1,rs2);
        switch(funct3){
            case 0x00:
            switch(funct7){
                case 0x00:
                printf("ADD!\n");
                break;
                case 0x20:
                printf("SUB!\n");
                break;
                default:
                printf("Unknown!\n");
                break;
            }
            break;
            default:
            printf("Unknown!\n");
            break;
        }
        break;
        default:
        printf("NO R-type!\n");
        return 1;
        break;

    }
    
    return 0;
}