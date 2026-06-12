# Constant Standards

- **Component-scoped constants use `<ComponentName>.constant.ts`**: Constants used only by a single component must be co-located with that component and named `<ComponentName>.constant.ts`.

  ```
  src/components/UserCard/UserCard.constant.ts   ✅ (used only by UserCard)
  src/constants/userCard.ts                      ❌ (component-specific constant in global constants/)
  ```

- **Feature-scoped constants use `constant.ts`**: Constants shared among multiple components within the same feature or page folder must be placed as `constant.ts` in that folder.

  ```
  src/pages/Home/constant.ts                     ✅ (used by multiple components under Home/)
  src/components/UserCard/constant.ts            ✅ (used by multiple sub-components under UserCard/)
  src/constants/home.ts                          ❌ (feature-scoped constant in global constants/)
  ```

- **Global constants go in `src/constants/`**: Constants used across multiple features or pages must be placed under `src/constants/` and named `<domain>.ts`.

  ```
  src/constants/route.ts                         ✅
  src/constants/theme.ts                         ✅
  src/pages/Home/constant.ts                     ❌ (global constant inside a feature folder)
  ```
