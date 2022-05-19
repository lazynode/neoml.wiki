# array

`compound` can be used to push compound literals in neoml

although you are allowed to use native instructions like `<instruction opcode="pack" />`, `<instruction opcode="newarray0" />` or `<instruction opcode="append" />` to construct compound values, they are not recommended nor introduced here.

```xml
<lazy xmlns="Assembly">
    <compound>
        <literal type="string" val="hahahaha" />
        <literal type="int" val="12345" />
        <literal type="bytes" val="5f6f7f" />
        <literal type="bool" val="true" />
    </compound>
</lazy>
```

# struct

you can explicitly specify the type of compound value like `array`, `struct` and `map` (default is `array`)

you can explicitly specify the size (if not it will be inferred from the count of its inner nodes), but **remember never input a wrong size**.

```xml
<lazy xmlns="Assembly">
    <compound type="struct" size="4">
        <literal type="string" val="hahahaha" />
        <literal type="int" val="12345" />
        <literal type="bytes" val="5f6f7f" />
        <literal type="bool" val="true" />
    </compound>
</lazy>
```

# map

wrap each key value pair inside a `lazy` node because the size will be inferred from the count of the inner nodes

also remember wrap the non-value node like `tag` inside the `lazy` node to correct the size inference.

```xml
<lazy xmlns="Assembly">
    <compound type="map">
        <lazy>
            <literal type="int" val="12345" />
            <literal type="string" val="odd" />
        </lazy>
        <lazy>
            <literal type="int" val="67890" />
            <literal type="string" val="even" />
        </lazy>
        <lazy>
            <tag name="zero" />
            <literal type="int" val="0" />
            <literal type="string" val="even" />
        </lazy>
    </compound>
</lazy>
```