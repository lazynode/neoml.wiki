# hello world

let's start at a simplest example

```xml
<lazy xmlns="Assembly">
    <literal type="string" val="Hello, world!" />
</lazy>
```

note neoml must be written in xml form and the root node must be `lazy` with namespace `Assembly`

`literal` node pushes a literal value into the stack

type the code above into `helloworld.xml` and execute `cat helloworld.xml | neoml` to see the hex encoded script output

> to get other forms of the script, try `cat helloworld.xml | OUTPUT=BIN neoml > helloworld.bin`, `cat helloworld.xml | OUTPUT=BASE64 neoml` or explictly `cat helloworld.xml | OUTPUT=HEX neoml`
> 
> run the generated script through `invokescript` rpc method of neo nodes.

# literal

also you can use `literal` to push other literal values into the stack

```xml
<lazy xmlns="Assembly">
    <literal type="int" val="123456" />
</lazy>
```

# push instruction

fundamentally you can also use the native push opcodes directly while it's not recommended by us.

```xml
<lazy xmlns="Assembly">
    <instruction opcode="push7" />
</lazy>
```