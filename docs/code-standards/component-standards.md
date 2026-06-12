# Component Standards

- **One component per `.tsx` file**: Each `.tsx` file must export exactly one React component. Do not define multiple exported components in the same `.tsx` file. Unexported helper sub-components used solely within that file are allowed, but any component intended for reuse must have its own dedicated `.tsx` file.

  **Exception**: `src/main.tsx` is the application entry point and is exempt from this rule. It does not need to export a React component.

- **Prefer TailwindCSS over inline styles**: Avoid using the `style` prop for styling. Use TailwindCSS utility classes instead. Inline styles are only acceptable for dynamic values that cannot be expressed as Tailwind classes (e.g., computed widths, CSS variables).

- **CSS Modules for custom classes**: When TailwindCSS is insufficient and a custom class is required, the stylesheet file must follow the naming convention `<name>.module.css` or `<name>.module.scss`. Plain `.css` / `.scss` files with global class names must not be used for component-scoped styling.

- **Never call API functions directly in components**: Components must not import or call functions from `src/apis/` directly. All data fetching and mutations must go through a dedicated hook (see Hook Standards). This keeps components decoupled from data-fetching logic and ensures consistent caching, loading, and error handling via react-query.

  ```tsx
  // ✅
  import useUser from '@/hooks/useUser'
  function UserCard({ id }: { id: string }) {
    const { data, isPending } = useUser(id)
    ...
  }

  // ❌
  import { getUser } from '@/apis/user.api'
  function UserCard({ id }: { id: string }) {
    const [user, setUser] = useState(null)
    useEffect(() => { getUser(id).then(setUser) }, [id])
    ...
  }
  ```

- **Use `classcat` for conditional class joining**: When combining multiple class names or applying conditional classes, use `classcat` (`cc`). Do not use template literals or manual string concatenation for class names.

  ```tsx
  // ✅
  import cc from 'classcat'
  <div className={cc(['btn', { 'btn--active': isActive, 'btn--disabled': disabled }])} />

  // ❌
  <div className={`btn ${isActive ? 'btn--active' : ''}`} />
  <div className={'btn' + (isActive ? ' btn--active' : '')} />
  ```
