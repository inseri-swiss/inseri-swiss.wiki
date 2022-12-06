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

In the dropdown it is displayed:
- option 1
- option 2
- option 3