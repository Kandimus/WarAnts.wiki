## BSF — Bit Scan Forward

Searches the source operand (second operand) for the least significant set bit (1 bit). If a least significant 1 bit is found, its bit index is stored in the destination operand (first operand).

#### Syntax

**bsf** _destination_, _value_

The destination could not be a position register.

#### Flags

set _rf.zf_ to 1, if the source is null

## BSR — Bit Scan Reverse

Searches the source operand (second operand) for the most significant set bit (1 bit). If a most significant 1 bit is found, its bit index is stored in the destination operand (first operand).

#### Syntax

**bsr** _destination_, _value_

The destination could not be a position register.

#### Flags

set _rf.zf_ to 1, if the source is null

