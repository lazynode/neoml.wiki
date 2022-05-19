# hello world

let's start at a simplest example

```xml
<lazy xmlns="Assembly">
    <string val="Hello, world!"/>
</lazy>
```

note neoml must be written in xml form and the root node must be `lazy` with namespace `Assembly`

`string` node pushes a string literal value into the stack

type the code above into `helloworld.xml` and execute `cat helloworld.xml | neoml` to see the hex encoded script output

> to get other forms of the script, try `cat helloworld.xml | OUTPUT=BIN neoml > helloworld.bin`, `cat helloworld.xml | OUTPUT=BASE64 neoml` or explictly `cat helloworld.xml | OUTPUT=HEX neoml`
> 
> run the generated script through `invokescript` rpc method of neo nodes.

# literals

you can also use other literal elements to push specific typed values into the stack

```xml
<lazy xmlns="Assembly">
    <int val="123456"/>
</lazy>
```

try these different literals

- int
- bool
- string
- bytes
- null
- hash160
- hash256

# push instruction

fundamentally you can also use the native push opcodes directly while it's not recommended by us.

```xml
<lazy xmlns="Assembly">
    <instruction opcode="push7" />
</lazy>
```