# tsconfig.nodenext.json - Documentation

## File Metadata
- **Path**: `ecosystem-tests/node-ts-cjs/tsconfig.nodenext.json`
- **Size**: 1330 bytes
- **Lines**: 56
- **Extension**: `.json`
- **Last Modified**: 2025-11-18T22:38:18.477456

## Original Source

```json
{
  "include": ["tests/*.ts"],
  "exclude": ["tests/*-shim-errors.ts"],

  "compilerOptions": {
    /* Visit https://aka.ms/tsconfig.json to read more about this file */
    /* Projects */
    "incremental": true,

    /* Language and Environment */
    "target": "ES2015",
    "lib": ["ES2015", "DOM.AsyncIterable"],
    "jsx": "react",

    /* Modules */
    "module": "NodeNext",
    "rootDir": "./",
    "moduleResolution": "NodeNext",
    "baseUrl": "./",
    "paths": {
      "~/*": ["*"]
    },
    "resolveJsonModule": true,
    "composite": true,

    /* Emit */
    "outDir": "node_modules",
    "noEmit": true,

    /* Interop Constraints */
    "isolatedModules": true,
    "allowSyntheticDefaultImports": true,
    /* "esModuleInterop": true, */
    "forceConsistentCasingInFileNames": true,
    "allowJs": true,
    "checkJs": true,

    /* Experimental Features */
    "experimentalDecorators": true,

    /* Type Checking */
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "skipLibCheck": false
  }
}

```

## High-Level Overview

This is a JSON configuration file.

## Detailed Walkthrough

No major structural elements detected in this file.

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
