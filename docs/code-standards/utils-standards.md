# Utils Standards

- **Unit tests required**: Every file under `utils/` or matching the pattern `*.utils.ts` must have a corresponding unit test file. The test file must be co-located and named `<filename>.test.ts` (e.g., `utils/format.ts` → `utils/format.test.ts`).

- **One util function per file, exported as default**: Each util file must contain exactly one utility function and export it as `export default`. Named exports for util functions are not allowed.

  ```ts
  // ✅
  export default function formatDate(date: Date): string { ... }

  // ❌ named export
  export function formatDate(date: Date): string { ... }

  // ❌ multiple functions exported
  export default function formatDate() { ... }
  export function parseDate() { ... }
  ```

- **Before creating a new util, check for reuse opportunities**:
  1. First check `src/utils/` for an existing shared util that covers the need.
  2. If none exists, search for a similar `<ComponentName>.utils.ts` across the codebase.
  3. If a similar component-scoped util is found, promote it to `src/utils/` before writing a new one.
