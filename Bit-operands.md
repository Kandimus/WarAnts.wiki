## BSF — Bit Scan Forward

Searches the source operand (second operand) for the least significant set bit (1 bit). If a least significant 1 bit is found, its bit index is stored in the destination operand (first operand).

```asm
bsf register, value
bsf [address], value
````

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` to 1, if the source is null

## BSR — Bit Scan Reverse

Searches the source operand (second operand) for the most significant set bit (1 bit). If a most significant 1 bit is found, its bit index is stored in the destination operand (first operand).

```asm
bsr register, value
bsr [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` to 1, if the source is null

## BT — Bit Test

Selects the bit in a bit string (specified with the first operand, called the bit base) at the bit-position designated by the bit offset (specified by the second operand) and stores the value of the bit in the ZF flag. The bit-position value is taken modulo 16.

```asm
bt   register, value
bt   [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` as bit value of specified position.

## BTR — Bit Test And Reset

Selects the bit in a bit string (specified with the first operand, called the bit base) at the bit-position designated by the bit offset (specified by the second operand) and stores the value of the bit in the ZF flag, and clears the selected bit in the bit string to 0. The bit-position value is taken modulo 16.

```asm
btr  register, value
btr  [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` as bit value of specified position.

## BTS — Bit Test And Set

Selects the bit in a bit string (specified with the first operand, called the bit base) at the bit-position designated by the bit offset (specified by the second operand) and stores the value of the bit in the ZF flag, and sets the selected bit in the bit string to 1. The bit-position value is taken modulo 16.

```asm
bts  register, value
bts  [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` as bit value of specified position.

## BTC — Bit Test And Complement

Selects the bit in a bit string (specified with the first operand, called the bit base) at the bit-position designated by the bit offset (specified by the second operand) and stores the value of the bit in the ZF flag, and complements the selected bit in the bit string. The bit-position value is taken modulo 16.

```asm
btc  register, value
btc  [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` as bit value of specified position.

## BSF — Bit Scan Forward

Searches the source operand (second operand) for the least significant set bit (1 bit). If a least significant 1 bit is found, its bit index is stored in the destination operand (first operand).

```asm
bsf register, value
bsf [address], value
````

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` to 1, if the source is null

## BSR — Bit Scan Reverse

Searches the source operand (second operand) for the most significant set bit (1 bit). If a most significant 1 bit is found, its bit index is stored in the destination operand (first operand).

```asm
bsr register, value
bsr [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` to 1, if the source is null

## BT — Bit Test

Selects the bit in a bit string (specified with the first operand, called the bit base) at the bit-position designated by the bit offset (specified by the second operand) and stores the value of the bit in the ZF flag. The bit-position value is taken modulo 16.

```asm
bt   register, value
bt   [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` as bit value of specified position.

## BTR — Bit Test And Reset

Selects the bit in a bit string (specified with the first operand, called the bit base) at the bit-position designated by the bit offset (specified by the second operand) and stores the value of the bit in the ZF flag, and clears the selected bit in the bit string to 0. The bit-position value is taken modulo 16.

```asm
btr  register, value
btr  [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` as bit value of specified position.

## BTS — Bit Test And Set

Selects the bit in a bit string (specified with the first operand, called the bit base) at the bit-position designated by the bit offset (specified by the second operand) and stores the value of the bit in the ZF flag, and sets the selected bit in the bit string to 1. The bit-position value is taken modulo 16.

```asm
bts  register, value
bts  [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` as bit value of specified position.

## SHL — Shift to Left

Shifts the bits in the first operand (destination operand) to the left by the number of bits specified in the second operand (count operand). Bits shifted beyond the destination operand boundary are first shifted into the ZF flag, then discarded. At the end of the shift operation, the ZF flag contains the last bit shifted out of the destination operand.

```asm
shl  register, value
shl  [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` as the bit value contains the last bit shifted out.

## SHR — Shift to Right

Shifts the bits in the first operand (destination operand) to the right by the number of bits specified in the second operand (count operand). Bits shifted beyond the destination operand boundary are first shifted into the ZF flag, then discarded. At the end of the shift operation, the ZF flag contains the last bit shifted out of the destination operand.

```asm
shr  register, value
shr  [address], value
```

The first and the second operators could not be the register or address of position.

**Flags**

Set `rf.zf` as the bit value contains the last bit shifted out.
