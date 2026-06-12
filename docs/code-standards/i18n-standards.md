# i18n Standards

- **Language files go in `src/i18n/<lang>/`**: All translation files must be placed under `src/i18n/<lang>/` and split by module, named `<module>.json`.

  ```
  src/i18n/en/user.json                  ✅
  src/i18n/zh/user.json                  ✅
  src/i18n/en/order.json                 ✅
  src/i18n/en.json                       ❌ (not split by module)
  src/locales/en/user.json               ❌ (wrong directory)
  src/components/UserCard/en.json        ❌ (translation file co-located with a component)
  ```

- **No hardcoded user-visible strings**: All user-visible text must use `t()` from `react-i18next`. Do not hardcode strings directly in JSX or component logic.

  ```tsx
  // ✅
  const { t } = useTranslation()
  return <p>{t('user.greeting')}</p>

  // ❌
  return <p>Hello, world</p>
  ```

- **Translation keys use dot-notation namespacing**: Keys must be scoped by feature or domain within each module file to avoid collisions.

  ```json
  // ✅ src/i18n/en/user.json
  {
    "greeting": "Hello",
    "logout": "Log out"
  }

  // ✅ src/i18n/en/order.json
  {
    "status": "Order status"
  }

  // ❌ mixing domains in one file
  {
    "user": { "greeting": "Hello" },
    "order": { "status": "Order status" }
  }
  ```
