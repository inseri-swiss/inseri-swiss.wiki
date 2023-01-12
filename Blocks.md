## Dropdown

namespace: `inseri-core/dropdown`

input examples:

```ts
let input: Array<string>;
input = ["option 1", "option 2", "option 3"];

//or
let input: Array<{ label: string; value: any }>;
input = [
    { label: "option 1", value: { foo: 3, bar: 11 } },
    { label: "option 2", value: 42 },
    { label: "option 3", value: "Foo bar" },
];
```

Using json the first case is a

```json
["option 1", "option 2", "option 3"]
```

and the dropdown corresponds to its elements which are also the block outputs

-   option 1
-   option 2
-   option 3

For the second case the we have

```json
[
    { "label": "option 1", "value": { "bar": 11, "foo": 3 } },
    { "label": "option 2", "value": 42 },
    { "label": "option 3", "value": "Foo bar" }
]
```

In the dropdown the `"label"` are displayed:

-   option 1
-   option 2
-   option 3

while the `"value"` are the block output

-   `{"bar":11,"foo":3}` for option 1
-   `42` for option 2
-   `"Foo bar"` for option 3

## Text Editor

namespace: `inseri-core/text-editor`

It is either a viewer or a editor. If it is a viewer, it accepts an input. Otherwise it emits an output.

Only the following contentType are considered as viewer's input:

-   application/json
-   application/xml
-   text/plain
-   text/html
-   text/csv
-   text/markdown
-   image/svg+xml
-   text/x-python
-   text/x-r
-   application/javascript
-   application/typescript
-   application/sql
-   application/x-yaml
-   text/\*

Editor's output will be user-entered content.

## Web API

namespace: `inseri-core/web-api`

User has to choose one base web API which was previously defined in admin area.

Each part of web API can be further customized by choosing a block input:

-   Method and Url's expected input:

```ts
let input = "http://www.inseri.swiss";

//or
let input = { method: "POST", url: "http://www.inseri.swiss" };
```

-   Query Params's expected input:

```ts
let input = {
    page: 10,
    author: "foobar",
};
```

-   Headers's expected input:

```ts
let input = {
    authorizaton: "secret",
    accept: "application/json",
};
```

-   Body's expected input:

```ts
// only string is excepted
let input = "<xml></xml>";
```

WebAPI's output will be web api call's data. Please double check that after customizations, the correct contentType is still chosen.

## Media Library

namespace: `inseri-core/media-library`

User can select multiple files from media library. Upon selection of a single file, the block will load the file and emit its content as an output.
