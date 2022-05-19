# goto

let's see how to use `tag` and `goto`

the `cond` can be null or one of `if`/`ifnot`/`gt`/`ge`/`lt`/`le`/`eq`/`ne` and **remember to prepare enough operands on the stack if you use `cond`**

```xml
<lazy xmlns="Assembly">
    <literal type="int" val="0" />
    <literal type="bool" val="true" />
    <goto target="flag" />
    <literal type="int" val="2" />
    <tag name="flag" />
    <goto cond="if" target="end" />
    <literal type="int" val="3" />
    <tag name="end" />
</lazy>
```

# if and unless

`skip` is provided to skip a code block

`cond` attribute is provided in `skip` node like how it works in `goto`

`if` is equivalent to `skip(cond=ifnot)` and `unless` is equivalent to `skip(cond=if)`

```xml
<lazy xmlns="Assembly">
    <literal type="int" val="0" />
    <literal type="bool" val="true" />
    <skip>
        <literal type="int" val="1" />
    </skip>
    <if>
        <literal type="int" val="2" />
        <literal type="int" val="0" />
    </if>
    <unless>
        <literal type="int" val="3" />
    </unless>
</lazy>
```

# loop

only `dowhile` is provided in assembly language pack

```xml
<lazy xmlns="Assembly">
    <literal type="int" val="5" />
    <dowhile>
        <literal type="string" val="hello" />
        <instruction opcode="swap" />
        <instruction opcode="dec" />
        <instruction opcode="dup" />
    </dowhile>
    <instruction opcode="drop" />
</lazy>
```