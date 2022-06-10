## Type declarations

ref. [Basic Types · TypeScript](https://www.typescriptlang.org/docs/handbook/basic-types.html)

### Load declaration file

```ts
///<reference path="./decl/foo.d.ts" />
```

### Array

```ts
const a: Array<number> = [1, 2, 3]
const b: number[] = [4, 5, 6]
```

### Function

```ts
const f: (arg: number) => boolean
  = (arg) => { return arg !== 0 }
```

### Object, arbitrary keys, specified value type

```ts
const x: {[key: string]: number}
  = {y: 123}
```

`Record` を使用するとよいかも： [Record<Keys, Type> \| TypeScript入門『サバイバルTypeScript』](https://typescriptbook.jp/reference/type-reuse/utility-types/record)

```ts
const x: Record<string, number>
  = {y: 123}
```

### Module

```ts
declare module 'foo_module' {
  interface Bar {
    ...
  }

  declare const bar: Bar
}
```

.
