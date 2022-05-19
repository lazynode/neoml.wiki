# arithmetic

learn all the instructions of neo-vm in [opcodes](https://github.com/neo-project/neo-vm/blob/master/src/neo-vm/OpCode.cs)

here arithmetic instructions is introduced first

opcode name should be written in **lowercase**

```xml
<lazy xmlns="Assembly">
    <literal type="int" val="2" />
    <instruction opcode="inc" />
    <literal type="int" val="8" />
    <instruction opcode="add" />
</lazy>
```

# string and bytes

string and bytes editing instructions are provided, too

note some instructions like `convert` require a operand and it can be written in the attribute area of the xml node **encoded in hex form**

```xml
<lazy xmlns="Assembly">
    <literal type="string" val="Hello, world!" />
    <literal type="int" val="7" />
    <instruction opcode="left" />
    <literal type="string" val="neoml!" />
    <instruction opcode="cat" />
    <instruction opcode="convert" operand="28" />
</lazy>
```

# stack

an example of stack instructions

```xml
<lazy xmlns="Assembly">
    <literal type="int" val="3" />
    <literal type="int" val="2" />
    <instruction opcode="swap" />
    <instruction opcode="sub" />
</lazy>
```