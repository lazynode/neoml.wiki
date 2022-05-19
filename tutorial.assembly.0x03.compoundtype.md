# array

`compound` can be used to push compound literals in neoml

although you are allowed to use native instructions like `<instruction opcode="pack" />`, `<instruction opcode="newarray0" />` or `<instruction opcode="append" />` to construct compound values, they are not recommended nor introduced here.

```xml
<lazy xmlns="Assembly">
    <compound>
        <string val="hahahaha"/>
        <int val="12345"/>
        <bytes val="5f6f7f"/>
        <bool val="true"/>
    </compound>
</lazy>
```

# struct

you can explicitly specify the type of compound value like `array`, `struct` and `map` (default is `array`)

you can explicitly specify the size (if not it will be inferred from the count of its inner nodes), but **remember never input a wrong size**.

```xml
<lazy xmlns="Assembly">
    <compound type="struct" size="4">
        <string val="hahahaha"/>
        <int val="12345"/>
        <bytes val="5f6f7f"/>
        <bool val="true"/>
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
            <int val="12345"/>
            <string val="odd"/>
        </lazy>
        <lazy>
            <int val="67890"/>
            <string val="even"/>
        </lazy>
        <lazy>
            <tag name="zero" />
            <int val="0"/>
            <string val="even"/>
        </lazy>
    </compound>
</lazy>
```