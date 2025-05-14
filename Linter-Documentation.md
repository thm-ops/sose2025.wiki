# Documentarian for Linter and Prettier
This Project uses ESLint and Prettier to enforce a consistent code structure and good programming standards.

## Prettier
The configuration for Prettier can be found in **_packages/web/.prettierrc_**

The current prettier configuration looks like this

```json
{
    "printWidth": 140,
    "tabWidth": 4,
    "singleQuote": false,
    "trailingComma": "all",
    "bracketSpacing": true,
    "semi": true,
    "useTabs": false,
    "bracketSameLine": true,
    "jsxSingleQuote": false,
    "arrowParens": "always"
}
```

### Explanation of Prettier Rules

- **`printWidth: 140`**  
  Sets the maximum line length to 140 characters. Lines longer than this will wrap.

- **`tabWidth: 4`**  
  Sets the number of spaces per indentation level to 4.

- **`singleQuote: false`**  
  Enforces the use of double quotes (`"`) for strings instead of single quotes (`'`).

- **`trailingComma: "all"`**  
  Adds trailing commas wherever possible (e.g., in arrays, objects, and function parameters).

- **`bracketSpacing: true`**  
  Adds spaces inside object literals. Example: `{ "key": "value" }`.

- **`semi: true`**  
  Enforces the use of semicolons at the end of statements.

- **`useTabs: false`**  
  Disables the use of tabs for indentation and enforces spaces instead.

- **`bracketSameLine: true`**  
  Places the closing bracket of JSX elements on the same line as the last prop. Example:  
  ```jsx
  <Component
      prop1="value"
      prop2="value" />
- **`jsxSingleQuote: false`**
  Enforces the use of double quotes (") in JSX attributes instead of single quotes (').
- **`arrowParens: "always"`**
  Always includes parentheses around arrow function parameters, even if there is only one parameter. Example:
  ```Typescript
  (param) => { ... }
  ```

