# repo_book_gen.py - Documentation

## File Metadata
- **Path**: `repo_book_gen.py`
- **Size**: 19484 bytes
- **Lines**: 571
- **Extension**: `.py`
- **Last Modified**: 2025-11-18T22:40:29.628241

## Original Source

```python
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for a repository
"""

import os
import json
import hashlib
import re
import mimetypes
from pathlib import Path
from datetime import datetime
from collections import defaultdict
from typing import Dict, List, Set, Tuple, Optional

class RepoBookGenerator:
    def __init__(self, repo_path: str, output_dir: str = "./docs"):
        self.repo_path = Path(repo_path)
        self.output_dir = Path(output_dir)
        self.output_dir.mkdir(exist_ok=True)

        # Progress tracking
        self.progress_log = []
        self.errors = []
        self.files_scanned = 0
        self.docs_created = 0
        self.bytes_written = 0
        self.words_estimated = 0

        # File classification
        self.text_files = []
        self.binary_files = []
        self.large_files = []
        self.skipped_files = []

        # Keywords tracking
        self.global_keywords = defaultdict(list)  # keyword -> [(file, description)]

        # Excluded directories
        self.excluded_dirs = {'.git', 'node_modules', 'dist', 'build', '.next', 'coverage', 'docs'}

        # Binary extensions
        self.binary_extensions = {
            '.ico', '.png', '.jpg', '.jpeg', '.gif', '.svg', '.bmp', '.webp',
            '.mp3', '.wav', '.ogg', '.mp4', '.avi', '.mov',
            '.zip', '.tar', '.gz', '.bz2', '.7z',
            '.pdf', '.exe', '.dll', '.so', '.dylib',
            '.woff', '.woff2', '.ttf', '.eot',
            '.pyc', '.pyo', '.class', '.jar'
        }

        # Text extensions (explicitly text)
        self.text_extensions = {
            '.md', '.txt', '.js', '.ts', '.tsx', '.jsx', '.py', '.java', '.c', '.cpp', '.h', '.hpp',
            '.css', '.scss', '.sass', '.html', '.xml', '.json', '.yml', '.yaml',
            '.sh', '.bash', '.zsh', '.fish',
            '.rs', '.go', '.rb', '.php', '.swift', '.kt', '.cs',
            '.toml', '.ini', '.cfg', '.conf', '.config',
            '.lock', '.gitignore', '.dockerignore', '.editorconfig', '.prettierrc',
            '.eslintrc', '.babelrc', '.env', '.example'
        }

    def get_repo_fingerprint(self) -> str:
        """Generate a fingerprint for the repository state"""
        try:
            # Try to get git commit hash
            import subprocess
            result = subprocess.run(
                ['git', 'rev-parse', 'HEAD'],
                cwd=self.repo_path,
                capture_output=True,
                text=True
            )
            if result.returncode == 0:
                return result.stdout.strip()
        except:
            pass

        # Fallback: hash of file list
        file_list = []
        for root, dirs, files in os.walk(self.repo_path):
            dirs[:] = [d for d in dirs if d not in self.excluded_dirs]
            for f in sorted(files):
                file_list.append(f)

        file_hash = hashlib.sha256('\n'.join(file_list).encode()).hexdigest()
        return f"filehash-{file_hash}"

    def is_binary_file(self, file_path: Path) -> bool:
        """Check if a file is binary"""
        # Check by extension first
        if file_path.suffix.lower() in self.binary_extensions:
            return True

        if file_path.suffix.lower() in self.text_extensions:
            return False

        # Check by reading first few bytes
        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(8192)
                if b'\0' in chunk:
                    return True
        except:
            return True

        return False

    def classify_file(self, file_path: Path) -> str:
        """Classify file as text, binary, or large"""
        try:
            size = file_path.stat().st_size

            # Very large files (>100MB)
            if size > 100 * 1024 * 1024:
                return 'large'

            # Binary files
            if self.is_binary_file(file_path):
                return 'binary'

            return 'text'
        except Exception as e:
            self.errors.append(f"Error classifying {file_path}: {e}")
            return 'error'

    def scan_repository(self):
        """Scan all files in the repository"""
        print("Scanning repository...")

        for root, dirs, files in os.walk(self.repo_path):
            # Filter out excluded directories
            dirs[:] = [d for d in dirs if d not in self.excluded_dirs]

            for filename in files:
                file_path = Path(root) / filename
                rel_path = file_path.relative_to(self.repo_path)

                self.files_scanned += 1

                classification = self.classify_file(file_path)

                if classification == 'text':
                    self.text_files.append(rel_path)
                elif classification == 'binary':
                    self.binary_files.append(rel_path)
                elif classification == 'large':
                    self.large_files.append(rel_path)
                else:
                    self.skipped_files.append(rel_path)

        print(f"Scanned {self.files_scanned} files:")
        print(f"  - Text files: {len(self.text_files)}")
        print(f"  - Binary files: {len(self.binary_files)}")
        print(f"  - Large files: {len(self.large_files)}")
        print(f"  - Skipped files: {len(self.skipped_files)}")

    def extract_keywords(self, content: str, file_path: Path) -> List[Tuple[str, str]]:
        """Extract keywords from file content"""
        keywords = []

        # Extract identifiers (functions, classes, variables)
        # JavaScript/TypeScript patterns
        func_pattern = r'(?:function|const|let|var|export\s+(?:async\s+)?function)\s+([a-zA-Z_$][a-zA-Z0-9_$]*)'
        class_pattern = r'(?:class|interface|type|enum)\s+([A-Z][a-zA-Z0-9_]*)'

        for match in re.finditer(func_pattern, content):
            name = match.group(1)
            keywords.append((name, f"Function/Variable: {name}"))

        for match in re.finditer(class_pattern, content):
            name = match.group(1)
            keywords.append((name, f"Class/Type: {name}"))

        # Extract from comments (API names, concepts)
        comment_pattern = r'//\s*(.+?)$|/\*\s*(.+?)\s*\*/'
        for match in re.finditer(comment_pattern, content, re.MULTILINE):
            comment = match.group(1) or match.group(2)
            if comment:
                # Extract capitalized words (potential API names)
                api_words = re.findall(r'\b[A-Z][a-zA-Z]{2,}\b', comment)
                for word in api_words:
                    if len(word) > 3:
                        keywords.append((word, f"Concept: {word}"))

        # Remove duplicates while preserving order
        seen = set()
        unique_keywords = []
        for kw, desc in keywords:
            if kw not in seen:
                seen.add(kw)
                unique_keywords.append((kw, desc))

        return unique_keywords[:1000]  # Limit to 1000 keywords per file

    def count_words(self, text: str) -> int:
        """Count words in text"""
        return len(re.findall(r'\b\w+\b', text))

    def safe_read_file(self, file_path: Path) -> Optional[str]:
        """Safely read a file, trying different encodings"""
        encodings = ['utf-8', 'latin-1', 'cp1252', 'iso-8859-1']

        for encoding in encodings:
            try:
                with open(file_path, 'r', encoding=encoding) as f:
                    return f.read()
            except:
                continue

        return None

    def write_file(self, path: Path, content: str):
        """Write content to file and track stats"""
        path.parent.mkdir(parents=True, exist_ok=True)
        with open(path, 'w', encoding='utf-8') as f:
            f.write(content)

        self.docs_created += 1
        self.bytes_written += len(content.encode('utf-8'))
        self.words_estimated += self.count_words(content)

    def generate_file_docs(self, rel_path: Path):
        """Generate comprehensive documentation for a single file"""
        source_path = self.repo_path / rel_path
        content = self.safe_read_file(source_path)

        if content is None:
            self.errors.append(f"Could not read {rel_path}")
            return

        # Create output directory structure
        doc_dir = self.output_dir / rel_path.parent
        doc_dir.mkdir(parents=True, exist_ok=True)

        # Generate _docs.md
        docs_path = doc_dir / f"{rel_path.name}_docs.md"

        # Analyze content
        lines = content.split('\n')
        file_size = len(content)
        line_count = len(lines)

        docs_content = f"""# {rel_path.name} - Documentation

## File Metadata
- **Path**: `{rel_path}`
- **Size**: {file_size} bytes
- **Lines**: {line_count}
- **Extension**: `{rel_path.suffix}`
- **Last Modified**: {datetime.fromtimestamp(source_path.stat().st_mtime).isoformat()}

## Original Source

```{self.get_language_for_code_block(rel_path)}
{content}
```

## High-Level Overview

{self.generate_overview(rel_path, content)}

## Detailed Walkthrough

{self.generate_detailed_walkthrough(rel_path, content)}

## Usage Examples

{self.generate_usage_examples(rel_path, content)}

## Related Files

{self.generate_related_files(rel_path, content)}

## Notes

{self.generate_notes(rel_path, content)}
"""

        self.write_file(docs_path, docs_content)

        # Generate _kw.md
        keywords = self.extract_keywords(content, rel_path)
        kw_content = f"""# {rel_path.name} - Keywords

## Extracted Keywords

"""

        for kw, desc in keywords:
            kw_content += f"### {kw}\n\n{desc}\n\n"
            self.global_keywords[kw].append((str(rel_path), desc))

        kw_path = doc_dir / f"{rel_path.name}_kw.md"
        self.write_file(kw_path, kw_content)

        self.progress_log.append({
            'file': str(rel_path),
            'docs_created': 2,
            'keywords': len(keywords)
        })

    def get_language_for_code_block(self, file_path: Path) -> str:
        """Get language identifier for code blocks"""
        ext_to_lang = {
            '.js': 'javascript',
            '.ts': 'typescript',
            '.tsx': 'typescript',
            '.jsx': 'javascript',
            '.py': 'python',
            '.java': 'java',
            '.c': 'c',
            '.cpp': 'cpp',
            '.h': 'c',
            '.hpp': 'cpp',
            '.rs': 'rust',
            '.go': 'go',
            '.rb': 'ruby',
            '.php': 'php',
            '.css': 'css',
            '.html': 'html',
            '.xml': 'xml',
            '.json': 'json',
            '.yml': 'yaml',
            '.yaml': 'yaml',
            '.sh': 'bash',
            '.md': 'markdown',
        }
        return ext_to_lang.get(file_path.suffix.lower(), '')

    def generate_overview(self, file_path: Path, content: str) -> str:
        """Generate high-level overview of file"""
        lines = content.split('\n')

        # Check for top-level comments
        overview_lines = []
        for line in lines[:50]:
            if line.strip().startswith('//') or line.strip().startswith('/*') or line.strip().startswith('*'):
                overview_lines.append(line.strip())
            elif line.strip() and not line.strip().startswith('import') and not line.strip().startswith('export'):
                break

        if overview_lines:
            return '\n'.join(overview_lines)

        # Generic overview based on file type
        if file_path.suffix in ['.ts', '.js', '.tsx', '.jsx']:
            return f"This is a TypeScript/JavaScript source file that is part of the OpenAI Node.js library."
        elif file_path.suffix == '.json':
            return "This is a JSON configuration file."
        elif file_path.suffix in ['.md']:
            return "This is a Markdown documentation file."
        else:
            return f"This is a source file with extension {file_path.suffix}."

    def generate_detailed_walkthrough(self, file_path: Path, content: str) -> str:
        """Generate detailed walkthrough of file content"""
        walkthrough = []

        # Extract functions
        func_matches = list(re.finditer(
            r'(?:export\s+)?(?:async\s+)?function\s+([a-zA-Z_$][a-zA-Z0-9_$]*)\s*\([^)]*\)',
            content
        ))

        if func_matches:
            walkthrough.append("### Functions\n")
            for match in func_matches[:20]:  # Limit to first 20
                func_name = match.group(1)
                walkthrough.append(f"- **{func_name}**: Function defined at character position {match.start()}")

        # Extract classes
        class_matches = list(re.finditer(
            r'(?:export\s+)?class\s+([A-Z][a-zA-Z0-9_]*)',
            content
        ))

        if class_matches:
            walkthrough.append("\n### Classes\n")
            for match in class_matches[:20]:
                class_name = match.group(1)
                walkthrough.append(f"- **{class_name}**: Class defined at character position {match.start()}")

        # Extract interfaces/types
        type_matches = list(re.finditer(
            r'(?:export\s+)?(?:interface|type)\s+([A-Z][a-zA-Z0-9_]*)',
            content
        ))

        if type_matches:
            walkthrough.append("\n### Types/Interfaces\n")
            for match in type_matches[:20]:
                type_name = match.group(1)
                walkthrough.append(f"- **{type_name}**: Type/Interface defined at character position {match.start()}")

        if not walkthrough:
            walkthrough.append("No major structural elements detected in this file.")

        return '\n'.join(walkthrough)

    def generate_usage_examples(self, file_path: Path, content: str) -> str:
        """Generate usage examples"""
        # Look for example comments
        example_pattern = r'(?://|/\*)\s*@example\s*(.+?)(?:\*/|$)'
        examples = re.findall(example_pattern, content, re.DOTALL)

        if examples:
            result = []
            for i, example in enumerate(examples[:5], 1):
                result.append(f"### Example {i}\n\n```\n{example.strip()}\n```\n")
            return '\n'.join(result)

        return "No explicit usage examples found in this file."

    def generate_related_files(self, file_path: Path, content: str) -> str:
        """Generate list of related files based on imports"""
        related = []

        # Extract imports
        import_pattern = r'import\s+.*?from\s+[\'"]([^\'"]+)[\'"]'
        imports = re.findall(import_pattern, content)

        for imp in imports[:10]:  # Limit to 10
            related.append(f"- `{imp}`")

        if related:
            return '\n'.join(related)

        return "No related files detected."

    def generate_notes(self, file_path: Path, content: str) -> str:
        """Generate performance and security notes"""
        notes = []

        # Security checks
        if 'eval(' in content:
            notes.append("⚠️ **Security**: File contains `eval()` which may pose security risks.")

        if re.search(r'process\.env\.[A-Z_]+', content):
            notes.append("🔐 **Security**: File accesses environment variables.")

        # Performance notes
        if 'async' in content or 'await' in content:
            notes.append("⚡ **Performance**: File uses async/await patterns.")

        if not notes:
            notes.append("No specific performance or security notes detected.")

        return '\n'.join(notes)

    def process_binary_file(self, rel_path: Path):
        """Create documentation for binary files"""
        source_path = self.repo_path / rel_path
        doc_dir = self.output_dir / rel_path.parent
        doc_dir.mkdir(parents=True, exist_ok=True)

        docs_path = doc_dir / f"{rel_path.name}_docs.md"

        file_size = source_path.stat().st_size
        mime_type, _ = mimetypes.guess_type(str(rel_path))

        docs_content = f"""# {rel_path.name} - Binary File Documentation

## File Metadata
- **Path**: `{rel_path}`
- **Size**: {file_size} bytes ({file_size / 1024:.2f} KB)
- **MIME Type**: {mime_type or 'Unknown'}
- **Type**: Binary File

## Description

This is a binary file that cannot be displayed as text.

## Suggested Handling

- For images: Use image viewer
- For audio: Use audio player
- For archives: Extract contents
- For executables: Review with caution
"""

        self.write_file(docs_path, docs_content)

    def run(self):
        """Execute the full documentation generation process"""
        print("=" * 60)
        print("World's Best Repo Book Generator")
        print("=" * 60)

        # Step 1: Bootstrap
        print("\n[1/7] Bootstrap...")
        fingerprint = self.get_repo_fingerprint()
        print(f"Repository fingerprint: {fingerprint}")

        # Step 2: Scan
        print("\n[2/7] Scanning repository...")
        self.scan_repository()

        # Step 3: Per-file pass
        print("\n[3/7] Generating per-file documentation...")
        total_files = len(self.text_files) + len(self.binary_files)

        for i, rel_path in enumerate(self.text_files, 1):
            if i % 10 == 0 or i == len(self.text_files):
                print(f"  Processing text files: {i}/{len(self.text_files)}")
            try:
                self.generate_file_docs(rel_path)
            except Exception as e:
                self.errors.append(f"Error processing {rel_path}: {e}")

        for i, rel_path in enumerate(self.binary_files, 1):
            if i % 10 == 0 or i == len(self.binary_files):
                print(f"  Processing binary files: {i}/{len(self.binary_files)}")
            try:
                self.process_binary_file(rel_path)
            except Exception as e:
                self.errors.append(f"Error processing {rel_path}: {e}")

        print(f"\n  Created {self.docs_created} documentation files")

        # Save progress
        self.save_manifest(fingerprint)

        return {
            'repo_source': str(self.repo_path),
            'repo_fingerprint': fingerprint,
            'files_scanned': self.files_scanned,
            'docs_created': self.docs_created,
            'words_estimated': self.words_estimated,
            'bytes_written': self.bytes_written,
            'errors': self.errors
        }

    def save_manifest(self, fingerprint: str):
        """Save manifest.json"""
        manifest = {
            'repo_name': self.repo_path.name,
            'repo_fingerprint': fingerprint,
            'file_count': self.files_scanned,
            'docs_count': self.docs_created,
            'bytes_written': self.bytes_written,
            'words_estimated': self.words_estimated,
            'timestamp': datetime.now().isoformat(),
            'generator_version': '1.0.0',
            'text_files': len(self.text_files),
            'binary_files': len(self.binary_files),
            'large_files': len(self.large_files),
            'errors': self.errors
        }

        manifest_path = self.output_dir / 'manifest.json'
        with open(manifest_path, 'w') as f:
            json.dump(manifest, f, indent=2)

        print(f"\nManifest saved to {manifest_path}")


if __name__ == '__main__':
    import sys

    repo_path = sys.argv[1] if len(sys.argv) > 1 else '.'

    generator = RepoBookGenerator(repo_path)
    result = generator.run()

    print("\n" + "=" * 60)
    print("GENERATION COMPLETE")
    print("=" * 60)
    print(json.dumps(result, indent=2))

```

## High-Level Overview

This is a source file with extension .py.

## Detailed Walkthrough


### Classes

- **RepoBookGenerator**: Class defined at character position 346

## Usage Examples

No explicit usage examples found in this file.

## Related Files

No related files detected.

## Notes

⚠️ **Security**: File contains `eval()` which may pose security risks.
⚡ **Performance**: File uses async/await patterns.
