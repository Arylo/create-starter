# Path Standards

- **Shared components go in `src/components/`**: Any component intended for use across multiple pages or features must be placed under `src/components/`.

  ```
  src/components/Button/Button.tsx       ✅
  src/components/Modal/Modal.tsx         ✅
  src/pages/Home/HomeButton.tsx          ❌ (reusable component outside components/)
  ```

- **Page components go in `src/pages/`**: Components that represent a routable page must be placed under `src/pages/`. Page components must not be imported by other components directly — only the router may reference them.

  ```
  src/pages/Home/Home.tsx                ✅
  src/pages/Settings/Settings.tsx        ✅
  src/components/Home.tsx                ❌ (page component inside components/)
  import Home from '../pages/Home/Home'  ❌ (page imported by a non-router file)
  ```

- **Component-scoped hooks use `<ComponentName>.hook.ts`**: A custom hook used only by a single component must be co-located with that component and named `<ComponentName>.hook.ts`. Only move it to `src/hooks/` when it is shared across multiple components.

  ```
  src/components/UserCard/UserCard.hook.ts   ✅ (used only by UserCard)
  src/hooks/useUserCard.ts                   ❌ (component-specific hook in shared hooks/)
  ```

- **Shared hooks go in `src/hooks/`**: A custom hook used by more than one component must be placed under `src/hooks/` and named `use<Name>.ts` (camelCase with `use` prefix).

  ```
  src/hooks/useAuth.ts                       ✅
  src/hooks/useWindowSize.ts                 ✅
  src/hooks/auth.ts                          ❌ (missing use prefix)
  src/hooks/UseAuth.ts                       ❌ (uppercase U)
  src/components/UserCard/UserCard.hook.ts   ❌ (shared hook co-located with a component)
  ```

- **Component-scoped utils use `<ComponentName>.utils.ts`**: Utility functions used only by a single component must be co-located with that component and named `<ComponentName>.utils.ts`. Only move them to `src/utils/` when shared across multiple components.

  ```
  src/components/UserCard/UserCard.utils.ts  ✅ (used only by UserCard)
  src/utils/userCard.ts                      ❌ (component-specific utils in shared utils/)
  ```

- **Shared utils go in `src/utils/`**: Utility functions used by more than one component or page must be placed under `src/utils/` and named `<name>.ts` (camelCase, matching the default export function name).

  ```
  src/utils/formatDate.ts                    ✅
  src/utils/parseDate.ts                     ✅
  src/utils/userCard.ts                      ❌ (component-specific util in shared utils/)
  src/components/UserCard/UserCard.utils.ts  ❌ (shared util co-located with a component)
  ```
