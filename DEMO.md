# Live Test Flow

Use this flow to verify `@steel-dev/convex` in a fresh or existing Convex app.

- Package: [`@steel-dev/convex`](https://www.npmjs.com/package/@steel-dev/convex)
- Repo: [`steel-dev/steel-convex`](https://github.com/steel-dev/steel-convex)

## 1. Install

```bash
npm i @steel-dev/convex
```

## 2. Mount the component

```ts
import { defineApp } from "convex/server";
import steel from "@steel-dev/convex/convex.config";

const app = defineApp();
app.use(steel);
export default app;
```

## 3. Add a smoke action

```ts
// convex/steelSmoke.ts
import { action } from "./_generated/server";
import { v } from "convex/values";
import { components } from "./_generated/api";
import { SteelComponent } from "@steel-dev/convex";

const steel = new SteelComponent(components.steel, {
  STEEL_API_KEY: process.env.STEEL_API_KEY,
});

export const run = action({
  args: { ownerId: v.string() },
  handler: async (ctx, args) => {
    const created = await steel.sessions.create(
      ctx,
      { sessionArgs: { timeout: 120000 } },
      { ownerId: args.ownerId },
    );
    const refreshed = await steel.sessions.refresh(
      ctx,
      { externalId: created.externalId },
      { ownerId: args.ownerId },
    );
    const released = await steel.sessions.release(
      ctx,
      { externalId: created.externalId },
      { ownerId: args.ownerId },
    );
    return { created, refreshed, released };
  },
});
```

## 4. Set env and run

```bash
npx convex dev
npx convex env set STEEL_API_KEY <your_steel_key>
npx convex run steelSmoke:run '{"ownerId":"tenant-live-1"}'
```

## 5. Verify repeat calls

```bash
npx convex run steelSmoke:run '{"ownerId":"tenant-live-1"}'
# or call your own query using steel.sessions.list/getByExternalId
```
