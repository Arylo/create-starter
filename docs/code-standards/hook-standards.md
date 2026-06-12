# Hook Standards

- **Before creating a new hook, check for reuse opportunities**:
  1. First check `src/hooks/` for an existing shared hook that covers the need.
  2. If none exists, search for a similar `<ComponentName>.hook.ts` across the codebase.
  3. If a similar component-scoped hook is found, promote it to `src/hooks/` before writing a new one.

- **Wrap API calls with react-query**: Any hook that calls a function from `src/apis/` must use `useQuery` (for reads) or `useMutation` (for writes) from `@tanstack/react-query`. Raw `useEffect` + `useState` data-fetching patterns are not allowed.

  ```ts
  // ✅ read
  import { useQuery } from '@tanstack/react-query'
  import { getUser } from '@/apis/user.api'

  export default function useUser(id: string) {
    return useQuery({ queryKey: ['user', id], queryFn: () => getUser(id) })
  }

  // ✅ write
  import { useMutation } from '@tanstack/react-query'
  import { updateUser } from '@/apis/user.api'

  export default function useUpdateUser() {
    return useMutation({ mutationFn: updateUser })
  }

  // ❌
  export default function useUser(id: string) {
    const [user, setUser] = useState(null)
    useEffect(() => {
      getUser(id).then(setUser)
    }, [id])
    return user
  }
  ```

- **One hook per file, exported as default**: Each hook file must contain exactly one hook and export it as `export default`. Named exports for hooks are not allowed.

  ```ts
  // ✅
  export default function useAuth() { ... }

  // ❌ named export
  export function useAuth() { ... }

  // ❌ multiple hooks in one file
  export default function useAuth() { ... }
  export function useUser() { ... }
  ```
