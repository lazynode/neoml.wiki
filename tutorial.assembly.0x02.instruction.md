```xml
<lazy xmlns="Assembly">
    <literal type="int" val="2" />
    <instruction opcode="inc" />
    <literal type="int" val="8" />
    <instruction opcode="add" />
</lazy>
```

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