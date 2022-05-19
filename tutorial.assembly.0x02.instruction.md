# arithmetic

learn all the instructions of neo-vm in [opcodes](https://github.com/neo-project/neo-vm/blob/master/src/neo-vm/OpCode.cs)

here arithmetic instructions is introduced first

opcode name should be written in **lowercase**

```xml
<lazy xmlns="Assembly">
    <int val="2"/>
    <instruction opcode="inc" />
    <int val="8"/>
    <instruction opcode="add" />
</lazy>
```

# string and bytes

string and bytes editing instructions are provided, too

**note** some instructions like `convert` require an operand and it can be written in the attribute area of the xml node **encoded in hex form**

```xml
<lazy xmlns="Assembly">
    <string val="Hello, world!"/>
    <int val="7"/>
    <instruction opcode="left" />
    <string val="neoml!"/>
    <instruction opcode="cat" />
    <instruction opcode="convert" operand="28" />
</lazy>
```

you can also rewrite the helloworld purely using instructions, `pushdata1` contains n+1 bytes in its oprand where the n is told by the first byte of the oprand

```xml
<lazy xmlns="Assembly">
    <instruction opcode="pushdata1" oprand="0d48656c6c6f2c20776f726c6421" />
</lazy>
```

# stack

an example of stack instructions

```xml
<lazy xmlns="Assembly">
    <int val="3"/>
    <int val="2"/>
    <instruction opcode="swap" />
    <instruction opcode="sub" />
</lazy>
```