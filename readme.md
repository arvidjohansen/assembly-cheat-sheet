


# Assembly-cheat-sheet

x86-64
https://www.youtube.com/watch?v=w0sz5WbS5AM

Compiler Explorer: https://godbolt.org

## Registers
![](x86-registers.png)

## 20 most common instructions

### Data transfer

Move data between registers, memory and **without performing calculations**
* mov
* movzx
* movsxd
* lea


### Call, return and jump from function
* call (go into a function)
* ret (come back out of a function)
* jmp (move around inside a function)


### Manipulate the stack
* push 
* pop

### Comparisons, tests, conditional jumps
* cmp (Compare)
* test
* je
* jne

### Arithmetic and logic 

* and
* xor
* add
* sub
* shl
* shr
* sar


## Operands
* register 
  * rax, rbx, ecx....
* constant
  * 1234
* \<size> ptr [register]
  * DWORD PTR [rax]
* \<size> ptr [register + offset]
  * BYTE PTR [rcd + rsi]
* \<size> ptr [register + offset + register2 * (1,2,4,8)]
  * 

## Registers
64 bit general purpose registers
* rax (return value)
* rdi (1st param)
* rsi (2nd param)
* rdx (3rd param)
* rbx rcx rbp r8-r15 rsp
* xmm0-15 (ymm0-15 zmm0-31 ... k0-7)



![](registers.png)

*"If you write to eax, it's as if you set the top bits to zero"*



## Performance
You can't just always compare the number of lines and see which one is fastest

* Google Benchmark
* Hayai
* Nonius
* Quick Bunch

3000 lines of assembly code vs mov eax , 12 return
Probably latest will be faster....

```c++
int sub(int x, int y){
    return x - y;
}
```

```x86asm
"sub(int, int)":
        push    rbp
        mov     rbp, rsp
        mov     DWORD PTR [rbp-4], edi
        mov     DWORD PTR [rbp-8], esi
        mov     eax, DWORD PTR [rbp-4]
        sub     eax, DWORD PTR [rbp-8]
        pop     rbp
        ret
```

```x86asm
sub(int, int):
  mov eax, edi
  sub eax, esi
  ret
  ```

First we copy one of the input operands into the result register (line2)

Result register -= y


### What if we cahnge it to a +?

```c++
int sub(int x, int y){
    return x - y;
}
int mul(int x, int y){
    return x * y;
}
int mul2(int x){
    return x * 2;
}
int mul3(int x){
    return x * 3;
}
int mul4(int x){
    return x * 4;
}
int mul8(int x){
    return x * 8;
}
int mul16(int x){
    return x * 16;
}
int mul4096(int x){
    return x * 4096;
}
int mul4097(int x){
    return x * 4097;
}
int mul4197(int x){
    return x * 4197;
}

int add(int x, int y){
    return x + y;
}

int div(int x, int y){
    return x / y;
}
```

```x86asm
"sub(int, int)":
        mov     eax, edi
        sub     eax, esi
        ret
"mul(int, int)":
        mov     eax, edi
        imul    eax, esi
        ret
"mul2(int)":
        lea     eax, [rdi+rdi]
        ret
"mul3(int)":
        lea     eax, [rdi+rdi*2]
        ret
"mul4(int)":
        lea     eax, [0+rdi*4]
        ret
"mul8(int)":
        lea     eax, [0+rdi*8]
        ret
"mul16(int)":
        mov     eax, edi
        sal     eax, 4
        ret
"mul4096(int)":
        mov     eax, edi
        sal     eax, 12
        ret
"mul4097(int)":
        mov     eax, edi
        sal     eax, 12
        add     eax, edi
        ret
"mul4197(int)":
        imul    eax, edi, 4197
        ret
"add(int, int)":
        lea     eax, [rdi+rsi]
        ret
"div(int, int)":
        mov     eax, edi
        cdq
        idiv    esi
        ret
```



