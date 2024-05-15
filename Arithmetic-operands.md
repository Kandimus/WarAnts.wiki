## ADD

The add instruction adds together its two operands, storing the result in its first operand.

#### Syntax

**add** _destination_, _value_

The destination could be a position register.

#### Flags

set _rf.zf_ to 1, if the result of operation is 0

set _rf.of_ to 1, if the result of the operation resulted in an overflow

set _rf.sf_ to 1, if the sign bit have been changed

## AND

These instructions perform the logical bitwise and on their operands, placing the result in the first operand location.

#### Syntax

**and** _destination_, _value_

The destination could not be a position register.

#### Flags

set _rf.zf_ to 1, if the result of operation is 0

set _rf.of_ to 1, if the result of the operation resulted in an overflow

set _rf.sf_ to 1, if the sign bit have been changed

https://www.cs.virginia.edu/~evans/cs216/guides/x86.html