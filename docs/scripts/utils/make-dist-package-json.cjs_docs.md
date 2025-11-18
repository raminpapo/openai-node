# make-dist-package-json.cjs - Documentation

## File Metadata
- **Path**: `scripts/utils/make-dist-package-json.cjs`
- **Size**: 654 bytes
- **Lines**: 22
- **Extension**: `.cjs`
- **Last Modified**: 2025-11-18T22:38:18.514457

## Original Source

```
const pkgJson = require(process.env['PKG_JSON_PATH'] || '../../package.json');

function processExportMap(m) {
  for (const key in m) {
    const value = m[key];
    if (typeof value === 'string') m[key] = value.replace(/^\.\/dist\//, './');
    else processExportMap(value);
  }
}
processExportMap(pkgJson.exports);

for (const key of ['types', 'main', 'module']) {
  if (typeof pkgJson[key] === 'string') pkgJson[key] = pkgJson[key].replace(/^(\.\/)?dist\//, './');
}

delete pkgJson.devDependencies;
delete pkgJson.scripts.prepack;
delete pkgJson.scripts.prepublishOnly;
delete pkgJson.scripts.prepare;

console.log(JSON.stringify(pkgJson, null, 2));

```

## High-Level Overview

This is a source file with extension .cjs.

## Detailed Walkthrough

### Functions

- **processExportMap**: Function defined at character position 80

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

No specific performance or security notes detected.
