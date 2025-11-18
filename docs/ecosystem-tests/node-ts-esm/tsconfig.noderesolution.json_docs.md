# tsconfig.noderesolution.json - Documentation

## File Metadata
- **Path**: `ecosystem-tests/node-ts-esm/tsconfig.noderesolution.json`
- **Size**: 1297 bytes
- **Lines**: 56
- **Extension**: `.json`
- **Last Modified**: 2025-11-18T22:38:18.487457

## Original Source

```json
{
  "include": ["tests/*.ts"],
  "exclude": ["tests/*-esnext.ts"],

  "compilerOptions": {
    /* Visit https://aka.ms/tsconfig.json to read more about this file */
    /* Projects */
    "incremental": true,

    /* Language and Environment */
    "target": "ES2022",
    "lib": ["ES2022"],
    "jsx": "react",

    /* Modules */
    "module": "ESNext",
    "rootDir": "./",
    "moduleResolution": "node",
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
    "skipLibCheck": true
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
