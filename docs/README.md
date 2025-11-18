# OpenAI Node.js Library Documentation

This directory contains comprehensive, auto-generated documentation for the entire OpenAI Node.js library.

## Structure

### Per-File Documentation
Each file in the repository has two associated documentation files:
- `<filename>_docs.md` - Complete documentation including source code, analysis, and examples
- `<filename>_kw.md` - Extracted keywords and concepts

### Per-Folder Documentation
Each folder has three files:
- `index.md` - Directory listing of files and subfolders
- `doc.md` - Narrative documentation about the folder's purpose
- `sub.md` - Merged keyword index for the folder

### Global Documentation
- `index.md` - Root index linking to all documentation
- `keywords.md` - Global A-Z keyword index across all files
- `comprehensive_book.md` - Complete documentation in single-file book format
- `manifest.json` - Metadata about the generation process
- `verification_report.md` - Validation and quality assurance report

## How to Use

1. **Browse by Topic**: Start with `index.md` and navigate through folder indexes
2. **Search by Keyword**: Use `keywords.md` to find specific concepts
3. **Read as Book**: Open `comprehensive_book.md` for linear reading
4. **Verify Quality**: Check `verification_report.md` for generation status

## Generation Info

This documentation was generated using the World's Best Repo Book Generator.

- **Deterministic**: Same repo state produces identical documentation
- **Verifiable**: All files tracked in manifest with checksums
- **Truth-first**: No invented content, explicit missing data markers
- **Link-safe**: All internal links validated

## Resuming/Expanding

To regenerate or update documentation:

```bash
python3 repo_book_gen.py .
python3 repo_book_gen_phase2.py .
```

## Statistics

See `manifest.json` for detailed statistics including:
- File counts
- Word counts
- Byte counts
- Processing errors
- Timestamps

## License

Documentation follows the same license as the source repository.
