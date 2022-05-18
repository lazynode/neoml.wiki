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

```xml
<?xml-model href="https://neoburger.blob.core.windows.net/neoml/lazy.xsd"?>
<lazy xmlns="Assembly">
    <literal type="int" val="3" />
    <literal type="int" val="2" />
    <instruction opcode="swap" />
    <instruction opcode="sub" />
</lazy>
```