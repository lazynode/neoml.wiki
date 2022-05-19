# contract

let's see how to build a contract from source

there is a full Nep-17 contract in [testcase](https://github.com/lazynode/neoml/blob/test/examples/9.function.simplenep17.xml) for reference

## meta

to build a contract, one `meta` element should be put at the begining of the root element, three attribute can be set and a json value must be set

* name attribute: contract name
* src attribute: where to find your source code, could be empty
* compiler attribute: the script compiler, default to `neoml`
* Value: a json string which is any extra info you want to show

```xml
<lazy xmlns="Assembly">
    <meta name="NeoML" src="https://github.com/lazynode/neoml/blob/test/examples/9.function.simplenep17.xml">
        { "email": "lazynode@github.io", "author": "lazynode", "description": "A Simple Nep-17 Contract" }
    </meta>
    <!-- ... -->
</lazy>
```

## std

one or more std can be introduced to let other developer know what standard the contract support

```xml
<lazy xmlns="Assembly">
    <!-- meta -->
    <std std="NEP-17" />
    <!-- ... -->
</lazy>
```

## event

one or more event can be introduced to let other developer know what event the contract can notify

```xml
<lazy xmlns="Assembly">
    <!-- meta and std -->
    <event name="Transfer">
        <arg name="from" type="hash160" />
        <arg name="to" type="hash160" />
        <arg name="amount" type="int" />
    </event>
    <!-- ... -->
</lazy>
```

## func

func are public callable methods, below is a `balanceOf` function from our nep-17 contract testcase

* every func should end with a ret instruction
* it should leave exactly one value on the stack if its return type is not void, otherwise the stack should be empty before return
* `_deploy` can be called automatically after being deployed or updated
* `_initialize` can be called automatically before others call any method in this contract
* methods start with `_` can not be called directly from others, it's safe

some attributes and children are important for generating the manifest file

* name attribute: function name
* safe attribute: will it effect the contract state
* return attribute: specify the return value's type, could be void
* arg child element: should at the begining, the order matters

```xml
<lazy xmlns="Assembly">
    <!-- meta and std as well as event -->
    <func name="balanceOf" safe="true" return="int">
        <arg name="owner" type="hash160" />

        <tag name="balanceOf" />
        <syscall name="System.Storage.GetContext" />
        <syscall name="System.Storage.Get" />

        <instruction opcode="dup" />
        <instruction opcode="isnull" />
        <if>
            <instruction opcode="drop" />
            <int val="0" />
            <instruction opcode="ret" />
        </if>

        <instruction opcode="ret" />
    </func>
    <!-- ... -->
</lazy>
```
