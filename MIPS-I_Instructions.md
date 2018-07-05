# Formats

|Type|Format|
|:-:|:-:|
|R|opcode(6):rs(5):rt(5):rd(5):shamt(5):funct(6)|
|I|opcode(6):rs(5):rt(5):imm(16)|
|J|opcode(6):addr(26)|

# Unprivileged

## Load and store

|Name|Mnemonic|Format|opcode|Exception|
|:-:|:-:|:-:|:-:|:-:|
|Load byte|LB|I|100000|TLB Refill, TLB Invalid, Address Error, Watch|
|Load halfword|LH|I|100001|TLB Refill, TLB Invalid, Address Error, Watch|
|Load word left|LHL|I|100010|TLB Refill, TLB Invalid, Address Error, Watch|
|Load word|LW|I|100011|TLB Refill, TLB Invalid, Address Error, Watch|
|Load byte unsigned|LBU|I|100100|TLB Refill, TLB Invalid, Address Error, Watch|
|Load halfword unsigned|LHU|I|100101|TLB Refill, TLB Invalid, Address Error, Watch|
|Load word right|LHR|I|100110|TLB Refill, TLB Invalid, Address Error, Watch|
|Store byte|SB|I|101000|TLB Refill, TLB Invalid, TLB Modified, Bus Error, Address Error, Watch|
|Store halfword|SH|I|101001|TLB Refill, TLB Invalid, TLB Modified, Bus Error, Address Error, Watch|
|Store word left|SWL|I|101010|TLB Refill, TLB Invalid, TLB Modified, Bus Error, Address Error, Watch|
|Store word|SW|I|101011|TLB Refill, TLB Invalid, TLB Modified, Bus Error, Address Error, Watch|
|Store word right|SWR|I|101110|TLB Refill, TLB Invalid, TLB Modified, Bus Error, Address Error, Watch|

## ALU

### R

|Name|Mnemonic|Format|opcode|shmat|funct|Exception|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Add|ADD|R|000000|00000|100000|Integer Overflow|
|Add unsigned|ADDU|R|000000|00000|100001|-|
|Substract|SUB|R|000000|00000|100010|Integer Overflow|
|Substract unsigned|SUBU|R|000000|00000|100011|-|
|And|AND|R|000000|00000|100100|-|
|Or|OR|R|000000|00000|100101|-|
|Exclusive or|XOR|R|000000|00000|100110|-|
|Nor|NOR|R|000000|00000|100111|-|
|Set on less than|SLT|R|000000|00000|101010|-|
|Set on less than unsigned|SLTU|R|000000|00000|101011|-|

### I
|Name|Mnemonic|Format|opcode|Exception|
|:-:|:-:|:-:|:-:|:-:|
|Add immediate|ADDI|I|001000|Integer Overflow|
|Add immediate unsigned|ADDIU|I|001001|-|
|Set on less than immediate|SLTI|I|001010|-|
|Set on less than immediate unsigned|SLTIU|I|001011|-|
|And immediate|ANDI|I|001100|-|
|Or immediate|ORI|I|001101|-|
|Exclusive or immediate|XORI|I|001110|-|
|Load upper immediate|LUI|I|001111|-|

## Shift
|Name|Mnemonic|Format|opcode|shamt|funct|
|:-:|:-:|:-:|:-:|:-:|:-:|
|Shift left logical|SLL|R|000000|ra|000000|
|Shift right logical|SRL|R|000000|sa|000010|
|Shift right arithmetic|SRA|R|000000|sa|000011|
|Shift left logic variable|SLLV|R|000000|00000|000100|
|Shift right logic variable|SRLV|R|000000|00000|000110|
|Shift right arithmetic variable|SRAV|R|000000|00000|000111|

## Mul/Div

|Name|Mnemonic|Format|opcode|shmat|funct|
|:-:|:-:|:-:|:-:|:-:|:-:|
|Move from HI|MFHI|R|000000|00000|010000|
|Move to HI|MTHI|R|000000|00000|010001|
|Move from LO|MFLO|R|000000|00000|010010|
|Move to LO|MTLO|R|000000|00000|010011|
|Multiply|MULT|R|000000|00000|011000|
|Multiply unsigned|MULTU|R|000000|00000|011001|
|Divide|DIV|R|000000|00000|011010|
|Divide unsigned|DIVU|R|000000|00000|011011|

## Jump/Branch

### Jump reg

|Name|Mnemonic|Format|opcode|shmat|funct|
|:-:|:-:|:-:|:-:|:-:|:-:|
|Jump register|JR|R|000000|00000|001000|
|Jump and link register|JALR|R|000000|00000|001001|

### Jump absolute

|Name|Mnemonic|Format|opcode|
|:-:|:-:|:-:|:-:|
|Jump|J|J|000010|
|Jump and link|JAL|J|000011|

### Branch

|Name|Mnemonic|Format|opcode|rt|
|:-:|:-:|:-:|:-:|:-:|
|Branch on less than zero|BLTZ|I|000001|00000|
|Branch on greater than or equal to zero|BGEZ|I|000001|00001|
|Branch on less than zero and link|BLTZAL|I|000001|10000|
|Branch on greater than or equal to zero and link|BGEZAL|I|000001|10001|
|Branch on equal|BEQ|I|000100|rt|
|Branch on not equal|BNE|I|000101|rt|
|Branch on less than or equal to zero|BLEZ|I|000110|00000|
|Branch on greater than zero|BGTZ|I|000111|00000|

## Exception

|Name|Mnemonic|Encoding|Exception|
|:-:|:-:|:-:|:-:|
|System call|SYSCALL|000000xxxxxxxxxxxxxxxxxxxx001100|System Call|
|Breakpoint|BREAK|000000xxxxxxxxxxxxxxxxxxxx001101|Breakpoint|

# Privileged

## Move from/to CP0

|Name|Mnemonic|Format|opcode|rs|shmat|funct|Exception|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Move from copressor 0|MFC0|R|010000|00000|00000|000000|Coprocessor Unusable|
|Move to copressor 0|MTC0|R|010000|00100|00000|000000|Coprocessor Unusable|

## CP0

CP0 instruction format:

01000010000000000000000000funct

|Name|Mnemonic|funct|Exception|
|:-:|:-:|:-:|:-:|:-:|
|Restore from exception|RFE|010000|Coprocessor Unusable|
|TLB probe|TLBP|001000|Coprocessor Unusable|
|Read indexed TLB entry|TLBR|000001|Coprocessor Unusable|
|Write indexed TLB entry|TLBWI|000010|Coprocessor Unusable|
|Write random TLB entry|TLBWR|000110|Coprocessor Unusable|
