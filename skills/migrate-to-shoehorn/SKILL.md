---
name: migrate-to-shoehorn
description: 将测试文件从 `as` 类型断言迁移到 @total-typescript/shoehorn。当用户提到 shoehorn,想替换测试中的 `as`,或需要 partial test data(部分测试数据)时使用。
---

# 迁移到 Shoehorn

## 为什么用 shoehorn?

`shoehorn` 让你在 tests 中传入 partial data(部分数据),同时让 TypeScript 保持满意。它用 type-safe(类型安全)的替代方案替换 `as` 断言。

**只用于 test code(测试代码)。** 永远不要在生产代码中使用 shoehorn。

tests 中 `as` 的问题:

- 开发者被训练成不使用它
- 必须手动指定目标类型
- 对于故意写错的数据,需要 double-as(`as unknown as Type`)

## 安装

```bash
npm i @total-typescript/shoehorn
```

## 迁移模式

### 只需要少数属性的大对象

Before:

```ts
type Request = {
  body: { id: string };
  headers: Record<string, string>;
  cookies: Record<string, string>;
  // ...20 more properties
};

it("gets user by id", () => {
  // Only care about body.id but must fake entire Request
  getUser({
    body: { id: "123" },
    headers: {},
    cookies: {},
    // ...fake all 20 properties
  });
});
```

After:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

it("gets user by id", () => {
  getUser(
    fromPartial({
      body: { id: "123" },
    }),
  );
});
```

### `as Type` → `fromPartial()`

Before:

```ts
getUser({ body: { id: "123" } } as Request);
```

After:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

getUser(fromPartial({ body: { id: "123" } }));
```

### `as unknown as Type` → `fromAny()`

Before:

```ts
getUser({ body: { id: 123 } } as unknown as Request); // wrong type on purpose
```

After:

```ts
import { fromAny } from "@total-typescript/shoehorn";

getUser(fromAny({ body: { id: 123 } }));
```

## 何时用哪个

| Function        | Use case                                           |
| --------------- | -------------------------------------------------- |
| `fromPartial()` | 传入仍能通过 type-check 的 partial data            |
| `fromAny()`     | 传入故意错误的数据(保留 autocomplete)             |
| `fromExact()`   | 强制要求完整对象(之后可换成 fromPartial)          |

## 工作流

1. **收集需求** - 询问用户:
   - 哪些 test files 里的 `as` 断言造成了问题?
   - 是否在处理大对象,而只有少数 properties 是重要的?
   - 是否需要传入故意错误的数据来测试错误路径?

2. **安装并迁移**:
   - [ ] 安装:`npm i @total-typescript/shoehorn`
   - [ ] 找出带 `as` 断言的 test files:`grep -r " as [A-Z]" --include="*.test.ts" --include="*.spec.ts"`
   - [ ] 用 `fromPartial()` 替换 `as Type`
   - [ ] 用 `fromAny()` 替换 `as unknown as Type`
   - [ ] 添加来自 `@total-typescript/shoehorn` 的 imports
   - [ ] 运行 type check 验证
