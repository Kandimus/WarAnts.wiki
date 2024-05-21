## MOV — Move

Store the value of the source operand (second operand) to distination operand (first operand).

```asm
move register, value
move [address], value
move position, value
move position, position
move <address>, value
move <address>, position
````

**Flags**

Set `rf.zf` to 1, if the source is null

## LEN — Length

Calculate length from the source position operand (second operand) to the destination position operand (first operand). The result will be stored in the general purpose register `r3`.

```asm
len position, position
len position, <address>
len <address>, position
len <address>, <address>
```

**Flags**

Set `rf.zf` to 1, if the length is null

## DIST — Distination

Calculate length from the current ant position to the destination position operand. The result will be stored in the general purpose register `r3`.

```asm
dist position
dist <address>
```

**Flags**

Set `rf.zf` to 1, if the length is null.

## RET — Return from procedure

Transfers program control to a return address located on the top of the stack. The address is usually placed on the stack by a `CALL` instruction, and the return is made to the instruction that follows the `CALL` instruction.

```asm
ret
````
