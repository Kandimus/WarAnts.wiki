## ADD

The add instruction adds together its two operands, storing the result in its first operand.

#### Syntax

**add** _destination_, _value_

The destination could be a position register.

#### Flags

set _rf.zf_ to 1, if desination is 0

set _rF.of_ to 1, if the result of the operation resulted in an overflow
