![](https://user-images.githubusercontent.com/2205472/204811782-b41dfc94-28c3-4b50-ae3b-a506452b5dce.svg)

# Daffodil Schema Authoring using DFDL Code Completion

## Set the editor to "dfdl" mode

Since DFDL Schema files end with `.xsd` (XML Schema Definition or XSD), we need to inform the editor specifically that DFDL mode is desired over the more general XML mode.

![](https://user-images.githubusercontent.com/98881959/152995118-e2da5835-027e-4ff7-90f9-baf36a7e04bb.gif)

## DFDL Schema Authoring Features

Auto suggest is triggered using control space or typing the beginning characters of an item.

📝 **NOTE:** Intellisense is *context aware*, so there is no need to begin a block with `<`, just start typing the tag name and code completion will automatically handle it for you.

![](https://user-images.githubusercontent.com/98881959/152995218-65d5b5b6-b610-495d-af31-69dd81be58c1.gif)

Typing one or more unique characters will further limit the results.

![](https://user-images.githubusercontent.com/98881959/152995254-1de6d39e-a482-4cb5-b7f3-7444932d056f.gif)

Add the schema block.

![](https://user-images.githubusercontent.com/98881959/152995294-7d70b7c6-186b-41e1-8a48-81ebfc3e04bc.gif)

Completing a DFDL Format Block.

![](https://user-images.githubusercontent.com/98881959/152995321-ef0b2d45-32e6-4e3a-b5aa-859aa937cc3a.gif)

The `>` or `/` characters are used to close and XML tag. Typing the initial characters and one or more unique characters will further limit the results. Use `tab` to select an item from the drop down and to exit double quotes.

![](https://user-images.githubusercontent.com/98881959/152995446-77a33620-7277-4d9a-8dd7-f88349299ec9.gif)

Creating self-defined `dfdl:complextypes` and `dfdl:simpleTypes`.

![](https://user-images.githubusercontent.com/98881959/152995652-e56bc55d-78ba-46f6-a26c-6d7bd4440e96.gif)

The `tab` key can be used to complete an auto-complete item within an XML tag. After auto-complete is triggered, typing the initial character or characters will limit the suggestion results. Inside an XML tag a `space` or `carriage return` will trigger a list of context sensitive attribute suggestions.

![](https://user-images.githubusercontent.com/98881959/152995682-466be4bb-7f3f-4dcc-84bc-09792bc26adc.gif)

Using self-defined types.

![](https://user-images.githubusercontent.com/98881959/152995737-2f31e4e8-525d-4cb5-a5d7-a0413a087a54.gif)

Using `xs:choice` and `dfdl:Discriminator`.

![](https://user-images.githubusercontent.com/98881959/152995769-b6afda2b-dd77-4f7a-ad18-b3e1f28087f6.gif)

Using hidden references and `dfdl:inputValueCalc`.

![](https://user-images.githubusercontent.com/98881959/153010643-9d1c8361-b55d-45e4-a7a4-907ec876de76.gif)

Using `dfdl:OutputValueCalc`.

![](https://user-images.githubusercontent.com/98881959/153051326-2b9d03ce-3e3a-420a-abba-408b25a2c3d2.gif)

More examples of using user-defined types.

![](https://user-images.githubusercontent.com/98881959/153051453-e76250e2-96f6-4f07-8e9a-0a77f9ece5fe.gif)

Using the `dfdl:Length` attribute with XPath values.

![](https://user-images.githubusercontent.com/98881959/153051544-78372145-98aa-4b56-84f4-8b3a3bca4d9f.gif)

Using `dfdl:assert` blocks.

![](https://user-images.githubusercontent.com/98881959/153051732-fb948f86-3485-4606-9e92-8325f1d5052d.gif)

Other miscellaneous examples.

![](https://user-images.githubusercontent.com/98881959/153051821-abc47704-878f-4c01-8a29-c0d3911940d0.gif)

## Extension Settings

Currently there are no settings.

## Known Issues

The extension uses a clunky method to auto complete curly braces within quotes. Hopefully this can be
better addressed in the future. The auto complete method blocks auto completion suggestions while typing between the beginning qoute, opening curly brace and the closing curly brace, ending quote.
