# API Standards

- **API functions go in `src/apis/`**: All functions that make HTTP requests (via axios or fetch) must be placed under `src/apis/` and named `<resource>.api.ts` (camelCase).

  ```
  src/apis/user.api.ts                   ✅
  src/apis/order.api.ts                  ✅
  src/utils/fetchUser.ts                 ❌ (API function inside utils/)
  src/components/UserCard/UserCard.api.ts ❌ (API function co-located with a component)
  ```

- **One resource domain per file**: Each `*.api.ts` file covers a single resource domain. Do not mix unrelated endpoints in one file.

  ```ts
  // src/apis/user.api.ts
  export const getUser = (id: string) => axios.get(`/users/${id}`)
  export const updateUser = (id: string, data: UserPayload) => axios.put(`/users/${id}`, data)
  ```

- **No raw HTTP calls outside `src/apis/`**: Components, hooks, and utils must not call `axios` or `fetch` directly. All HTTP requests must go through a function defined in `src/apis/`.
