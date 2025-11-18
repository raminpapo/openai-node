# eslint.config.mjs - Documentation

## File Metadata
- **Path**: `eslint.config.mjs`
- **Size**: 1062 bytes
- **Lines**: 43
- **Extension**: `.mjs`
- **Last Modified**: 2025-11-18T22:38:18.500457

## Original Source

```
// @ts-check
import tseslint from 'typescript-eslint';
import unusedImports from 'eslint-plugin-unused-imports';
import prettier from 'eslint-plugin-prettier';

export default tseslint.config(
  {
    languageOptions: {
      parser: tseslint.parser,
      parserOptions: { sourceType: 'module' },
    },
    files: ['**/*.ts', '**/*.mts', '**/*.cts', '**/*.js', '**/*.mjs', '**/*.cjs'],
    ignores: ['dist/'],
    plugins: {
      '@typescript-eslint': tseslint.plugin,
      'unused-imports': unusedImports,
      prettier,
    },
    rules: {
      'no-unused-vars': 'off',
      'prettier/prettier': 'error',
      'unused-imports/no-unused-imports': 'error',
      'no-restricted-imports': [
        'error',
        {
          patterns: [
            {
              regex: '^openai(/.*)?',
              message: 'Use a relative import, not a package import.',
            },
          ],
        },
      ],
    },
  },
  {
    files: ['tests/**', 'examples/**', 'ecosystem-tests/**'],
    rules: {
      'no-restricted-imports': 'off',
    },
  },
);

```

## High-Level Overview

// @ts-check

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

- `typescript-eslint`
- `eslint-plugin-unused-imports`
- `eslint-plugin-prettier`

## Notes

No specific performance or security notes detected.
