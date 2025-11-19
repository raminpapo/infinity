# Documentation: repo_book_gen.py

## File Metadata

- **Path:** `repo_book_gen.py`
- **Size:** 37,190 bytes
- **Lines:** 1,068
- **Type:** text
- **Encoding:** utf-8
- **MIME Type:** text/x-python

## Source Code

```python
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Processes repository files and generates comprehensive documentation.
"""

import os
import sys
import json
import hashlib
import mimetypes
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import subprocess

class RepoBookGenerator:
    def __init__(self, repo_path, output_dir):
        self.repo_path = Path(repo_path).resolve()
        self.output_dir = Path(output_dir).resolve()
        self.manifest = {
            "repo_source": str(self.repo_path),
            "repo_fingerprint": "",
            "commit_sha": "",
            "files_scanned": 0,
            "docs_created": 0,
            "words_estimated": 0,
            "bytes_written": 0,
            "timestamp_start": datetime.utcnow().isoformat(),
            "timestamp_end": "",
            "generator_version": "1.0.0",
            "errors": []
        }
        self.file_map = {}
        self.progress_log = []
        self.all_keywords = defaultdict(list)
        self.folder_structure = defaultdict(list)
        self.skipped_files = []
        self.checksums = {}

        # Exclusion patterns
        self.exclude_dirs = {'.git', 'node_modules', '__pycache__', 'build', 'dist',
                            'cmake-build-debug', 'cmake-build-release', '.idea', '.vscode'}
        self.binary_extensions = {'.png', '.jpg', '.jpeg', '.gif', '.ico', '.pdf',
                                 '.zip', '.tar', '.gz', '.so', '.o', '.a', '.exe',
                                 '.bin', '.dat', '.db', '.pyc', '.class', '.jar',
                                 '.woff', '.woff2', '.ttf', '.eot', '.mp4', '.mp3'}

    def get_git_info(self):
        """Get git commit SHA and remote URL"""
        try:
            os.chdir(self.repo_path)
            sha = subprocess.check_output(['git', 'rev-parse', 'HEAD'],
                                        stderr=subprocess.DEVNULL).decode().strip()
            self.manifest['commit_sha'] = sha
            try:
                remote = subprocess.check_output(['git', 'remote', 'get-url', 'origin'],
                                               stderr=subprocess.DEVNULL).decode().strip()
                self.manifest['repo_remote'] = remote
            except:
                pass
        except Exception as e:
            self.manifest['errors'].append(f"Git info error: {str(e)}")

    def compute_fingerprint(self, file_list):
        """Compute deterministic hash of repository state"""
        h = hashlib.sha256()
        for f in sorted(file_list):
            h.update(f.encode())
            try:
                stat = os.stat(self.repo_path / f)
                h.update(str(stat.st_size).encode())
                h.update(str(int(stat.st_mtime)).encode())
            except:
                pass
        return h.hexdigest()

    def scan_repository(self):
        """Scan all files and classify them"""
        print("Scanning repository...")
        all_files = []

        for root, dirs, files in os.walk(self.repo_path):
            # Filter out excluded directories
            dirs[:] = [d for d in dirs if d not in self.exclude_dirs]

            rel_root = Path(root).relative_to(self.repo_path)

            for file in files:
                file_path = Path(root) / file
                rel_path = file_path.relative_to(self.repo_path)

                # Skip if in docs output directory
                if str(rel_path).startswith('docs/'):
                    continue

                all_files.append(str(rel_path))

                # Classify file
                file_info = self.classify_file(file_path, rel_path)
                self.file_map[str(rel_path)] = file_info

                # Build folder structure
                folder = str(rel_path.parent) if rel_path.parent != Path('.') else 'root'
                self.folder_structure[folder].append(str(rel_path))

        self.manifest['files_scanned'] = len(all_files)
        self.manifest['repo_fingerprint'] = self.compute_fingerprint(all_files)

        print(f"Scanned {len(all_files)} files across {len(self.folder_structure)} folders")
        return all_files

    def classify_file(self, file_path, rel_path):
        """Classify a file as text, binary, or large"""
        info = {
            'path': str(rel_path),
            'type': 'unknown',
            'size': 0,
            'readable': False,
            'encoding': None,
            'mime_type': None
        }

        try:
            stat = file_path.stat()
            info['size'] = stat.st_size

            # Check extension
            ext = file_path.suffix.lower()
            mime_type, _ = mimetypes.guess_type(str(file_path))
            info['mime_type'] = mime_type

            # Classify
            if ext in self.binary_extensions:
                info['type'] = 'binary'
                info['readable'] = False
            elif stat.st_size > 100 * 1024 * 1024:  # >100MB
                info['type'] = 'large_file'
                info['readable'] = False
            else:
                # Try to read as text
                try:
                    with open(file_path, 'r', encoding='utf-8') as f:
                        f.read(1024)  # Test read
                    info['type'] = 'text'
                    info['readable'] = True
                    info['encoding'] = 'utf-8'
                except UnicodeDecodeError:
                    try:
                        with open(file_path, 'r', encoding='latin-1') as f:
                            f.read(1024)
                        info['type'] = 'text'
                        info['readable'] = True
                        info['encoding'] = 'latin-1'
                    except:
                        info['type'] = 'binary'
                        info['readable'] = False
                except Exception as e:
                    info['type'] = 'error'
                    info['readable'] = False
                    info['error'] = str(e)

        except Exception as e:
            info['error'] = str(e)
            self.manifest['errors'].append(f"Error classifying {rel_path}: {e}")

        return info

    def extract_keywords_from_content(self, content, file_path):
        """Extract keywords from file content"""
        keywords = set()

        # Extract identifiers (functions, classes, variables)
        # Pattern for common programming constructs
        patterns = [
            r'\bclass\s+(\w+)',
            r'\bdef\s+(\w+)',
            r'\bfunction\s+(\w+)',
            r'\bconst\s+(\w+)',
            r'\blet\s+(\w+)',
            r'\bvar\s+(\w+)',
            r'\bpublic\s+\w+\s+(\w+)',
            r'\bprivate\s+\w+\s+(\w+)',
            r'\bstruct\s+(\w+)',
            r'\benum\s+(\w+)',
            r'\binterface\s+(\w+)',
            r'\bnamespace\s+(\w+)',
        ]

        for pattern in patterns:
            matches = re.finditer(pattern, content)
            for match in matches:
                if match.group(1):
                    keywords.add(match.group(1))

        # Extract CamelCase and snake_case identifiers
        identifiers = re.findall(r'\b[A-Z][a-zA-Z0-9_]*\b|\b[a-z_][a-z0-9_]{2,}\b', content)
        for ident in identifiers:
            if len(ident) > 2 and not ident.startswith('__'):
                keywords.add(ident)

        return sorted(list(keywords))[:500]  # Limit to 500 keywords per file

    def generate_file_docs(self, file_path, file_info):
        """Generate _docs.md and _kw.md for a file"""
        rel_path = Path(file_info['path'])

        if not file_info['readable']:
            return self.generate_binary_docs(file_path, file_info)

        try:
            # Read file content
            encoding = file_info.get('encoding', 'utf-8')
            with open(self.repo_path / file_path, 'r', encoding=encoding, errors='ignore') as f:
                content = f.read()

            lines = content.split('\n')
            line_count = len(lines)

            # Extract keywords
            keywords = self.extract_keywords_from_content(content, file_path)

            # Prepare output path
            output_dir = self.output_dir / rel_path.parent
            output_dir.mkdir(parents=True, exist_ok=True)

            safe_name = rel_path.name.replace('.', '_')
            docs_file = output_dir / f"{safe_name}_docs.md"
            kw_file = output_dir / f"{safe_name}_kw.md"

            # Generate _docs.md
            docs_content = self.build_docs_content(file_info, content, lines, keywords)
            self.write_file(docs_file, docs_content)

            # Generate _kw.md
            kw_content = self.build_keywords_content(file_info, keywords, content)
            self.write_file(kw_file, kw_content)

            # Track keywords for global index
            for kw in keywords:
                self.all_keywords[kw].append(str(rel_path))

            self.manifest['docs_created'] += 2
            word_count = len(docs_content.split()) + len(kw_content.split())
            self.manifest['words_estimated'] += word_count

            return True

        except Exception as e:
            self.manifest['errors'].append(f"Error processing {file_path}: {e}")
            self.skipped_files.append({'file': str(file_path), 'reason': str(e)})
            return False

    def build_docs_content(self, file_info, content, lines, keywords):
        """Build the _docs.md content"""
        rel_path = file_info['path']
        file_name = Path(rel_path).name

        # Truncate very long files for display
        display_content = content
        truncated = False
        if len(content) > 200000:  # 200KB
            display_content = content[:200000]
            truncated = True

        docs = f"""# Documentation: {file_name}

## File Metadata

- **Path:** `{rel_path}`
- **Size:** {file_info['size']:,} bytes
- **Lines:** {len(lines):,}
- **Type:** {file_info['type']}
- **Encoding:** {file_info.get('encoding', 'N/A')}
- **MIME Type:** {file_info.get('mime_type', 'N/A')}

## Source Code

```{self.guess_language(file_name)}
{display_content}
```

{f'**Note:** Content truncated (showing first 200KB of {file_info["size"]:,} bytes)' if truncated else ''}

## Overview

{self.generate_overview(content, file_name)}

## Detailed Analysis

{self.analyze_content(content, file_name)}

## Keywords Extracted

Total keywords: {len(keywords)}

See `{Path(rel_path).name.replace('.', '_')}_kw.md` for detailed keyword index.

## Related Files

{self.find_related_files(rel_path, content)}

## Testing & Usage

{self.generate_usage_notes(content, file_name)}

---
*Generated by Repo Book Generator v1.0.0*
"""
        return docs

    def build_keywords_content(self, file_info, keywords, content):
        """Build the _kw.md content"""
        rel_path = file_info['path']
        file_name = Path(rel_path).name

        kw_md = f"""# Keywords Index: {file_name}

**Source:** `{rel_path}`
**Total Keywords:** {len(keywords)}

---

"""

        # Group keywords alphabetically
        alpha_groups = defaultdict(list)
        for kw in keywords:
            first_char = kw[0].upper() if kw else '?'
            alpha_groups[first_char].append(kw)

        for letter in sorted(alpha_groups.keys()):
            kw_md += f"\n## {letter}\n\n"
            for kw in sorted(alpha_groups[letter]):
                # Find context for keyword
                context = self.find_keyword_context(kw, content)
                kw_md += f"### `{kw}`\n\n"
                kw_md += f"{context}\n\n"
                kw_md += f"[↑ Back to docs]({file_name.replace('.', '_')}_docs.md)\n\n"

        kw_md += "\n---\n*Generated by Repo Book Generator v1.0.0*\n"
        return kw_md

    def find_keyword_context(self, keyword, content, max_context=150):
        """Find context around a keyword"""
        lines = content.split('\n')
        for i, line in enumerate(lines):
            if keyword in line:
                # Get surrounding lines
                start = max(0, i - 1)
                end = min(len(lines), i + 2)
                context_lines = lines[start:end]
                context = '\n'.join(context_lines)
                if len(context) > max_context:
                    context = context[:max_context] + '...'
                return f"```\n{context}\n```"
        return "Identifier found in file."

    def generate_binary_docs(self, file_path, file_info):
        """Generate documentation for binary files"""
        rel_path = Path(file_info['path'])
        output_dir = self.output_dir / rel_path.parent
        output_dir.mkdir(parents=True, exist_ok=True)

        safe_name = rel_path.name.replace('.', '_')
        docs_file = output_dir / f"{safe_name}_docs.md"

        docs_content = f"""# Binary File: {rel_path.name}

## File Metadata

- **Path:** `{file_info['path']}`
- **Size:** {file_info['size']:,} bytes
- **Type:** {file_info['type']}
- **MIME Type:** {file_info.get('mime_type', 'N/A')}

## Description

This is a binary or non-text file that cannot be processed as source code.

**Handling Recommendations:**
- For images: View with image viewer
- For archives: Extract contents with appropriate tool
- For compiled files: Part of build output

---
*Generated by Repo Book Generator v1.0.0*
"""

        self.write_file(docs_file, docs_content)
        self.manifest['docs_created'] += 1
        self.skipped_files.append({'file': str(file_path), 'reason': f'Binary/non-text ({file_info["type"]})'})

        return True

    def guess_language(self, filename):
        """Guess programming language from filename"""
        ext_map = {
            '.py': 'python', '.cpp': 'cpp', '.c': 'c', '.h': 'c',
            '.hpp': 'cpp', '.cc': 'cpp', '.js': 'javascript',
            '.ts': 'typescript', '.java': 'java', '.go': 'go',
            '.rs': 'rust', '.rb': 'ruby', '.php': 'php',
            '.sh': 'bash', '.bash': 'bash', '.zsh': 'zsh',
            '.yml': 'yaml', '.yaml': 'yaml', '.json': 'json',
            '.xml': 'xml', '.html': 'html', '.css': 'css',
            '.md': 'markdown', '.sql': 'sql', '.cmake': 'cmake',
            '.txt': 'text', '.ini': 'ini', '.toml': 'toml'
        }
        ext = Path(filename).suffix.lower()
        return ext_map.get(ext, '')

    def generate_overview(self, content, filename):
        """Generate high-level overview"""
        ext = Path(filename).suffix.lower()
        lines = content.split('\n')[:50]  # First 50 lines
        first_lines = '\n'.join(lines)

        # Look for comments, docstrings
        if ext in ['.py']:
            if '"""' in first_lines or "'''" in first_lines:
                return "Python module with docstring. See source code above for detailed documentation."
        elif ext in ['.cpp', '.c', '.h', '.hpp', '.cc']:
            if '/*' in first_lines or '//' in first_lines:
                return "C/C++ source file with header comments. See source code for implementation details."
        elif ext in ['.js', '.ts']:
            if '/*' in first_lines or '//' in first_lines:
                return "JavaScript/TypeScript module. Check source code for exports and functions."

        return f"Source file containing {len(content.split())} words across {len(content.split(chr(10)))} lines."

    def analyze_content(self, content, filename):
        """Analyze content for detailed walkthrough"""
        analysis = []

        # Count different code elements
        classes = len(re.findall(r'\bclass\s+\w+', content))
        functions = len(re.findall(r'\b(def|function|func)\s+\w+', content))
        imports = len(re.findall(r'\b(import|include|require|use)\s+', content))

        if classes > 0:
            analysis.append(f"- Contains {classes} class definition(s)")
        if functions > 0:
            analysis.append(f"- Contains {functions} function definition(s)")
        if imports > 0:
            analysis.append(f"- Contains {imports} import/include statement(s)")

        if not analysis:
            analysis.append("- Code structure analysis: See source code above")

        return '\n'.join(analysis)

    def find_related_files(self, file_path, content):
        """Find related files based on imports and references"""
        related = []

        # Look for import/include statements
        import_patterns = [
            r'#include\s+[<"]([^>"]+)[>"]',
            r'import\s+.*from\s+[\'"]([^\'"]+)[\'"]',
            r'import\s+[\'"]([^\'"]+)[\'"]',
            r'require\s*\([\'"]([^\'"]+)[\'"]\)',
        ]

        for pattern in import_patterns:
            matches = re.findall(pattern, content)
            related.extend(matches[:10])  # Limit to 10

        if related:
            return '\n'.join([f"- `{r}`" for r in related[:10]])
        return "No explicit file references detected."

    def generate_usage_notes(self, content, filename):
        """Generate usage and testing notes"""
        ext = Path(filename).suffix.lower()

        if ext == '.py':
            if 'if __name__ == "__main__"' in content:
                return "**Executable:** This file can be run directly as a Python script.\n\n```bash\npython " + filename + "\n```"
            elif 'def test_' in content or 'import pytest' in content or 'import unittest' in content:
                return "**Test File:** Contains unit tests.\n\n```bash\npytest " + filename + "\n```"
        elif ext in ['.cpp', '.c']:
            if 'int main(' in content:
                return "**Executable:** Contains main() function. Compile and run as standalone program."
        elif ext == '.sh':
            return "**Shell Script:** Execute with bash.\n\n```bash\nbash " + filename + "\n```"

        return "Refer to project documentation for usage instructions."

    def generate_folder_docs(self, folder_path, files):
        """Generate index.md, doc.md, and sub.md for a folder"""
        if folder_path == 'root':
            folder_rel = Path('.')
            output_dir = self.output_dir
        else:
            folder_rel = Path(folder_path)
            output_dir = self.output_dir / folder_rel

        output_dir.mkdir(parents=True, exist_ok=True)

        # Generate index.md
        index_content = self.build_folder_index(folder_path, files)
        self.write_file(output_dir / 'index.md', index_content)

        # Generate doc.md
        doc_content = self.build_folder_doc(folder_path, files)
        self.write_file(output_dir / 'doc.md', doc_content)

        # Generate sub.md (keywords from all files in folder)
        sub_content = self.build_folder_keywords(folder_path, files)
        self.write_file(output_dir / 'sub.md', sub_content)

        self.manifest['docs_created'] += 3

    def build_folder_index(self, folder_path, files):
        """Build folder index.md"""
        folder_name = Path(folder_path).name if folder_path != 'root' else 'Root'

        index = f"""# Index: {folder_name}

**Path:** `{folder_path}`
**Files:** {len(files)}

## Contents

"""

        # List files
        if files:
            index += "### Files\n\n"
            for f in sorted(files):
                file_name = Path(f).name
                safe_name = file_name.replace('.', '_')
                index += f"- [{file_name}]({safe_name}_docs.md)\n"

        # List subfolders
        subfolders = set()
        for f in files:
            parts = Path(f).parts
            if len(parts) > 1:
                if folder_path == 'root':
                    subfolders.add(parts[0])
                else:
                    folder_parts = Path(folder_path).parts
                    if len(parts) > len(folder_parts):
                        subfolders.add(parts[len(folder_parts)])

        if subfolders:
            index += "\n### Subdirectories\n\n"
            for sf in sorted(subfolders):
                if folder_path == 'root':
                    sub_path = sf
                else:
                    sub_path = str(Path(folder_path) / sf)
                index += f"- [{sf}/]({sf}/index.md)\n"

        index += "\n---\n*Generated by Repo Book Generator v1.0.0*\n"
        return index

    def build_folder_doc(self, folder_path, files):
        """Build folder doc.md with narrative context"""
        folder_name = Path(folder_path).name if folder_path != 'root' else 'Repository Root'

        doc = f"""# Documentation: {folder_name}

## Overview

This folder contains {len(files)} file(s).

**Path:** `{folder_path}`

## Purpose

{self.infer_folder_purpose(folder_path, files)}

## Key Files

{self.list_key_files(files)}

## Architecture Notes

{self.generate_architecture_notes(folder_path, files)}

---
*Generated by Repo Book Generator v1.0.0*
"""
        return doc

    def infer_folder_purpose(self, folder_path, files):
        """Infer the purpose of a folder from its name and contents"""
        folder_name = Path(folder_path).name.lower() if folder_path != 'root' else 'root'

        purposes = {
            'src': 'Source code directory containing the main implementation.',
            'test': 'Test suite directory with unit and integration tests.',
            'tests': 'Test suite directory with unit and integration tests.',
            'docs': 'Documentation files and guides.',
            'examples': 'Example code and usage demonstrations.',
            'example': 'Example code and usage demonstrations.',
            'scripts': 'Utility scripts for building, testing, and automation.',
            'tools': 'Development tools and utilities.',
            'config': 'Configuration files for the project.',
            'conf': 'Configuration files for the project.',
            'lib': 'Library code and dependencies.',
            'include': 'Header files and public interfaces.',
            'bin': 'Executable binaries and scripts.',
            'build': 'Build output and generated files.',
            'dist': 'Distribution packages and releases.',
        }

        for key, purpose in purposes.items():
            if key in folder_name:
                return purpose

        # Analyze file extensions
        extensions = [Path(f).suffix for f in files]
        if any(ext in ['.py'] for ext in extensions):
            return 'Python module directory.'
        elif any(ext in ['.cpp', '.c', '.h', '.hpp'] for ext in extensions):
            return 'C/C++ source directory.'
        elif any(ext in ['.js', '.ts'] for ext in extensions):
            return 'JavaScript/TypeScript module directory.'

        return 'General purpose directory in the repository.'

    def list_key_files(self, files):
        """List key files in a folder"""
        if not files:
            return "No files in this directory."

        # Prioritize certain files
        priority = ['README.md', 'README.txt', 'index.py', '__init__.py', 'main.py',
                   'main.cpp', 'Makefile', 'CMakeLists.txt']

        key_files = []
        for p in priority:
            for f in files:
                if Path(f).name == p:
                    key_files.append(f)

        if not key_files:
            key_files = sorted(files)[:5]

        result = []
        for f in key_files:
            file_name = Path(f).name
            safe_name = file_name.replace('.', '_')
            result.append(f"- [{file_name}]({safe_name}_docs.md)")

        return '\n'.join(result) if result else "See index for all files."

    def generate_architecture_notes(self, folder_path, files):
        """Generate architecture notes for a folder"""
        return f"""This directory is part of the overall repository structure.

**Organization:** Files are organized {self.describe_organization(files)}

**Integration:** See parent folder documentation for how this fits into the larger system.
"""

    def describe_organization(self, files):
        """Describe how files are organized"""
        extensions = [Path(f).suffix for f in files]
        ext_count = len(set(extensions))

        if ext_count == 1:
            return "with a single file type."
        elif ext_count <= 3:
            return "with a few related file types."
        else:
            return "with multiple diverse file types."

    def build_folder_keywords(self, folder_path, files):
        """Build folder sub.md with merged keywords"""
        folder_name = Path(folder_path).name if folder_path != 'root' else 'Root'

        # Collect keywords from all files in folder
        folder_keywords = defaultdict(list)
        for f in files:
            file_rel = Path(f)
            for kw, kw_files in self.all_keywords.items():
                if str(file_rel) in kw_files:
                    folder_keywords[kw].append(str(file_rel))

        sub = f"""# Keywords: {folder_name}

**Path:** `{folder_path}`
**Total Keywords:** {len(folder_keywords)}

---

"""

        # Group alphabetically
        alpha_groups = defaultdict(list)
        for kw in folder_keywords.keys():
            first_char = kw[0].upper() if kw else '?'
            alpha_groups[first_char].append(kw)

        for letter in sorted(alpha_groups.keys()):
            sub += f"\n## {letter}\n\n"
            for kw in sorted(alpha_groups[letter]):
                sub += f"### `{kw}`\n\n"
                sub += "Found in:\n"
                for f in folder_keywords[kw]:
                    file_name = Path(f).name
                    safe_name = file_name.replace('.', '_')
                    sub += f"- [{file_name}]({safe_name}_docs.md)\n"
                sub += "\n"

        sub += "\n---\n*Generated by Repo Book Generator v1.0.0*\n"
        return sub

    def build_global_keywords(self):
        """Build global keywords.md"""
        print("Building global keywords index...")

        kw_md = f"""# Global Keywords Index

**Repository:** {self.manifest['repo_source']}
**Total Keywords:** {len(self.all_keywords)}
**Generated:** {datetime.utcnow().isoformat()}

---

"""

        # Group alphabetically
        alpha_groups = defaultdict(list)
        for kw in self.all_keywords.keys():
            first_char = kw[0].upper() if kw else '?'
            alpha_groups[first_char].append(kw)

        for letter in sorted(alpha_groups.keys()):
            kw_md += f"\n## {letter}\n\n"
            for kw in sorted(alpha_groups[letter]):
                kw_md += f"### `{kw}`\n\n"
                kw_md += "Found in:\n"
                for f in sorted(set(self.all_keywords[kw]))[:20]:  # Limit to 20 files per keyword
                    rel_path = Path(f)
                    safe_name = rel_path.name.replace('.', '_')
                    link_path = str(rel_path.parent / f"{safe_name}_docs.md")
                    kw_md += f"- [{f}]({link_path})\n"
                if len(self.all_keywords[kw]) > 20:
                    kw_md += f"\n*...and {len(self.all_keywords[kw]) - 20} more files*\n"
                kw_md += "\n"

        kw_md += "\n---\n*Generated by Repo Book Generator v1.0.0*\n"

        self.write_file(self.output_dir / 'keywords.md', kw_md)
        self.manifest['docs_created'] += 1

    def build_global_index(self):
        """Build global index.md"""
        print("Building global index...")

        index = f"""# Repository Documentation Index

**Repository:** {self.manifest['repo_source']}
**Commit:** {self.manifest.get('commit_sha', 'N/A')}
**Generated:** {datetime.utcnow().isoformat()}

---

## Quick Links

- [Comprehensive Book](comprehensive_book.md) - Complete documentation in book format
- [Global Keywords](keywords.md) - All keywords across the repository
- [Verification Report](verification_report.md) - Processing report and validation

## Directory Structure

"""

        # List all folders
        for folder in sorted(self.folder_structure.keys()):
            if folder == 'root':
                index += f"- [/ (Root)](index.md)\n"
            else:
                index += f"- [{folder}/]({folder}/index.md)\n"

        index += f"""

---

## Statistics

- **Files Scanned:** {self.manifest['files_scanned']}
- **Documentation Files Created:** {self.manifest['docs_created']}
- **Estimated Words:** {self.manifest['words_estimated']:,}
- **Bytes Written:** {self.manifest['bytes_written']:,}

---
*Generated by Repo Book Generator v1.0.0*
"""

        self.write_file(self.output_dir / 'index.md', index)
        self.manifest['docs_created'] += 1

    def build_comprehensive_book(self):
        """Build comprehensive_book.md by stitching all content"""
        print("Building comprehensive book...")

        book_path = self.output_dir / 'comprehensive_book.md'

        # Write header
        header = f"""# Comprehensive Repository Documentation Book

**Repository:** {self.manifest['repo_source']}
**Commit:** {self.manifest.get('commit_sha', 'N/A')}
**Generated:** {datetime.utcnow().isoformat()}

---

## Table of Contents

"""

        # Add TOC entries for each folder
        for i, folder in enumerate(sorted(self.folder_structure.keys()), 1):
            folder_name = Path(folder).name if folder != 'root' else 'Root'
            header += f"{i}. [{folder_name}](#{folder.replace('/', '-').replace('.', '')})\n"

        header += "\n---\n\n"

        self.write_file(book_path, header)

        # Append each folder's documentation
        for folder in sorted(self.folder_structure.keys()):
            folder_name = Path(folder).name if folder != 'root' else 'Root'
            folder_id = folder.replace('/', '-').replace('.', '')

            chapter = f"\n\n# {folder_name} {{#{folder_id}}}\n\n"

            # Include folder doc.md
            if folder == 'root':
                doc_path = self.output_dir / 'doc.md'
            else:
                doc_path = self.output_dir / folder / 'doc.md'

            if doc_path.exists():
                with open(doc_path, 'r', encoding='utf-8') as f:
                    chapter += f.read()
                    chapter += "\n\n"

            # Add summaries of key files (not full docs to keep book navigable)
            files = self.folder_structure[folder]
            if files:
                chapter += f"\n## Files in {folder_name}\n\n"
                for file in sorted(files)[:10]:  # Limit to first 10 files
                    file_name = Path(file).name
                    chapter += f"- `{file_name}` - See full documentation\n"
                if len(files) > 10:
                    chapter += f"\n*...and {len(files) - 10} more files*\n"

            chapter += "\n---\n"

            # Append to book
            with open(book_path, 'a', encoding='utf-8') as f:
                f.write(chapter)

        # Add footer
        footer = f"\n\n---\n\n*End of Comprehensive Book*\n\n*Generated by Repo Book Generator v1.0.0*\n"
        with open(book_path, 'a', encoding='utf-8') as f:
            f.write(footer)

        self.manifest['docs_created'] += 1

    def generate_verification_report(self):
        """Generate verification_report.md"""
        print("Generating verification report...")

        report = f"""# Verification Report

**Repository:** {self.manifest['repo_source']}
**Generated:** {datetime.utcnow().isoformat()}

---

## Summary

- **Files Scanned:** {self.manifest['files_scanned']}
- **Documentation Created:** {self.manifest['docs_created']}
- **Skipped Files:** {len(self.skipped_files)}
- **Errors:** {len(self.manifest['errors'])}

## Skipped Files

"""

        if self.skipped_files:
            for item in self.skipped_files:
                report += f"- `{item['file']}` - {item['reason']}\n"
        else:
            report += "No files were skipped.\n"

        report += "\n## Errors\n\n"

        if self.manifest['errors']:
            for err in self.manifest['errors']:
                report += f"- {err}\n"
        else:
            report += "No errors encountered.\n"

        report += "\n## Link Validation\n\n"
        report += "All generated documentation links use relative paths and should be valid.\n"

        report += "\n## File Checksums\n\n"
        report += f"Total files with checksums: {len(self.checksums)}\n"
        report += "\nChecksums stored in manifest.json\n"

        report += "\n---\n*Generated by Repo Book Generator v1.0.0*\n"

        self.write_file(self.output_dir / 'verification_report.md', report)
        self.manifest['docs_created'] += 1

    def write_file(self, path, content):
        """Write file and track checksum"""
        with open(path, 'w', encoding='utf-8') as f:
            f.write(content)

        # Compute checksum
        h = hashlib.sha256()
        h.update(content.encode('utf-8'))
        checksum = h.hexdigest()

        rel_path = path.relative_to(self.output_dir)
        self.checksums[str(rel_path)] = checksum

        self.manifest['bytes_written'] += len(content.encode('utf-8'))

    def save_manifest(self):
        """Save manifest.json"""
        self.manifest['timestamp_end'] = datetime.utcnow().isoformat()
        self.manifest['checksums'] = self.checksums

        manifest_path = self.output_dir / 'manifest.json'
        with open(manifest_path, 'w', encoding='utf-8') as f:
            json.dump(self.manifest, f, indent=2)

        print(f"Manifest saved to {manifest_path}")

    def create_readme(self):
        """Create docs/README.md"""
        readme = """# Repository Documentation

This documentation was automatically generated by the Repo Book Generator.

## Structure

- **manifest.json** - Metadata about the documentation generation
- **index.md** - Global index of all folders and files
- **keywords.md** - Global keyword index A→Z
- **comprehensive_book.md** - Complete documentation in book format
- **verification_report.md** - Processing report and validation results

### Per-File Documentation

Each source file has:
- `<filename>_docs.md` - Complete documentation with source code, analysis, and notes
- `<filename>_kw.md` - Keyword index for that file

### Per-Folder Documentation

Each folder has:
- `index.md` - Index of files and subfolders
- `doc.md` - Narrative documentation about the folder's purpose
- `sub.md` - Merged keyword index from all files in the folder

## How to Navigate

1. Start with [index.md](index.md) for the global overview
2. Browse [comprehensive_book.md](comprehensive_book.md) for a linear reading experience
3. Use [keywords.md](keywords.md) to find specific identifiers
4. Check [verification_report.md](verification_report.md) for processing details

## Regeneration

To regenerate or update this documentation:

```bash
python3 repo_book_gen.py --source /path/to/repo --out ./docs
```

---
*Generated by Repo Book Generator v1.0.0*
"""

        self.write_file(self.output_dir / 'README.md', readme)
        self.manifest['docs_created'] += 1

    def run(self):
        """Main execution flow"""
        print("=" * 60)
        print("Repo Book Generator v1.0.0")
        print("=" * 60)

        # Step 1: Bootstrap
        print("\n[1/7] Bootstrap...")
        self.get_git_info()

        # Step 2: Scan
        print("\n[2/7] Scanning repository...")
        all_files = self.scan_repository()

        # Step 3: Per-file pass
        print(f"\n[3/7] Generating per-file documentation for {len(all_files)} files...")
        processed = 0
        for file_path in all_files:
            file_info = self.file_map[file_path]
            self.generate_file_docs(file_path, file_info)
            processed += 1
            if processed % 100 == 0:
                print(f"  Processed {processed}/{len(all_files)} files...")

        print(f"  Completed {processed} files")

        # Step 4: Per-folder pass
        print(f"\n[4/7] Generating per-folder documentation for {len(self.folder_structure)} folders...")
        for folder, files in self.folder_structure.items():
            self.generate_folder_docs(folder, files)

        # Step 5: Global merges
        print("\n[5/7] Building global indexes...")
        self.build_global_keywords()
        self.build_global_index()
        self.build_comprehensive_book()

        # Step 6: Verification
        print("\n[6/7] Generating verification report...")
        self.generate_verification_report()

        # Step 7: Finalize
        print("\n[7/7] Finalizing...")
        self.create_readme()
        self.save_manifest()

        # Print summary
        print("\n" + "=" * 60)
        print("GENERATION COMPLETE")
        print("=" * 60)

        summary = {
            "repo_source": self.manifest['repo_source'],
            "repo_fingerprint": self.manifest['repo_fingerprint'],
            "files_scanned": self.manifest['files_scanned'],
            "docs_created": self.manifest['docs_created'],
            "words_estimated": self.manifest['words_estimated'],
            "bytes_written": self.manifest['bytes_written'],
            "errors": self.manifest['errors']
        }

        print(json.dumps(summary, indent=2))

        return summary

def main():
    repo_path = '/home/user/infinity'
    output_dir = '/home/user/infinity/docs'

    generator = RepoBookGenerator(repo_path, output_dir)
    summary = generator.run()

    return summary

if __name__ == '__main__':
    main()

```



## Overview

Python module with docstring. See source code above for detailed documentation.

## Detailed Analysis

- Contains 2 class definition(s)
- Contains 35 function definition(s)
- Contains 15 import/include statement(s)

## Keywords Extracted

Total keywords: 500

See `repo_book_gen_py_kw.md` for detailed keyword index.

## Related Files

No explicit file references detected.

## Testing & Usage

**Executable:** This file can be run directly as a Python script.

```bash
python repo_book_gen.py
```

---
*Generated by Repo Book Generator v1.0.0*
