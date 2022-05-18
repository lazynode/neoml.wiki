# hello world

```xml
<lazy xmlns="Assembly">
    <literal type="string" val="Hello, world!" />
</lazy>
```

- type the code above into `helloworld.xml` and execute `cat helloworld.xml | neoml` to see the hex encoded script output
- to get other forms of the script, try `cat helloworld.xml | OUTPUT=BIN neoml > helloworld.bin`, `cat helloworld.xml | OUTPUT=BASE64 neoml` or explictly `cat helloworld.xml | OUTPUT=HEX neoml`
- run the generated script through `invokescript` rpc method of neo nodes.

# literal

```xml
<lazy xmlns="Assembly">
    <literal type="int" val="123456" />
</lazy>
```

# push instruction

```xml
<lazy xmlns="Assembly">
    <instruction opcode="push7" />
</lazy>
```