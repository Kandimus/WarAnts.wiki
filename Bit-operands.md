## BSF

Searches the source operand (second operand) for the least significant set bit (1 bit). If a least significant 1 bit is found, its bit index is stored in the destination operand (first operand).

#### Syntax

**bsf** _destination_, _value_

The destination could not be a position register.

#### Flags

set _rf.zf_ to 1, if the no one bit is found

