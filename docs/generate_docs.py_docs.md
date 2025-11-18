# Documentation: generate_docs.py

## File Metadata
- **File Path**: `./generate_docs.py`
- **File Name**: `generate_docs.py`
- **File Type**: Python
- **Lines of Code**: 541
- **File Size**: 18079 bytes
- **Last Modified**: See git history

## Original Source

```python
#!/usr/bin/env python3
"""
Repo Book Generator - Automated Documentation Generator
Processes all files in the repository and generates comprehensive documentation.
"""

import os
import json
import hashlib
import re
from pathlib import Path
from datetime import datetime
import mimetypes

# Configuration
REPO_ROOT = Path("/home/user/fypy")
DOCS_DIR = REPO_ROOT / "docs"
REPO_SHA = "0e22a518c4a7c05e8faf415e93a22c5e4fa47574"

# Binary file extensions to skip
BINARY_EXTENSIONS = {'.mat', '.pyc', '.so', '.egg', '.whl', '.png', '.jpg', '.gif', '.pdf'}

# Track progress
progress = {
    "files_processed": 0,
    "docs_created": 0,
    "keywords_created": 0,
    "bytes_written": 0,
    "errors": []
}

def get_all_repo_files():
    """Get all files in repository excluding .git and docs."""
    files = []
    for root, dirs, filenames in os.walk(REPO_ROOT):
        # Skip .git and docs directories
        dirs[:] = [d for d in dirs if d not in {'.git', 'docs'}]

        for filename in filenames:
            filepath = Path(root) / filename
            rel_path = filepath.relative_to(REPO_ROOT)
            files.append(rel_path)

    return sorted(files)

def is_binary_file(filepath):
    """Check if file is binary."""
    ext = filepath.suffix.lower()
    if ext in BINARY_EXTENSIONS:
        return True

    # Try to read as text
    try:
        with open(REPO_ROOT / filepath, 'r', encoding='utf-8', errors='strict') as f:
            f.read(1024)  # Try reading first 1KB
        return False
    except (UnicodeDecodeError, Exception):
        return True

def extract_python_keywords(content):
    """Extract keywords from Python code."""
    keywords = set()

    # Class names
    keywords.update(re.findall(r'class\s+(\w+)', content))

    # Function names
    keywords.update(re.findall(r'def\s+(\w+)', content))

    # Import statements
    keywords.update(re.findall(r'(?:from|import)\s+([\w.]+)', content))

    # Common variable assignments (capitalized or meaningful)
    keywords.update(re.findall(r'([A-Z][A-Z_]+)\s*=', content))

    # Docstring important terms
    doc_keywords = re.findall(r'(?:Args|Returns|Parameters|Attributes):\s*(\w+)', content)
    keywords.update(doc_keywords)

    return sorted(keywords)

def extract_general_keywords(content, filename):
    """Extract keywords from non-Python files."""
    keywords = set()

    # Capitalized words (likely important terms)
    keywords.update(re.findall(r'\b([A-Z][a-z]+(?:[A-Z][a-z]+)+)\b', content))

    # Technical terms (all caps)
    keywords.update(re.findall(r'\b([A-Z]{2,})\b', content))

    # Configuration keys (key: value or key =)
    keywords.update(re.findall(r'(\w+)\s*[:=]', content))

    return sorted(keywords)[:50]  # Limit to top 50

def generate_file_docs(filepath, content):
    """Generate comprehensive documentation for a file."""
    filename = filepath.name
    file_ext = filepath.suffix
    line_count = content.count('\n') + 1

    # Determine file type/language
    lang_map = {
        '.py': 'Python',
        '.md': 'Markdown',
        '.yml': 'YAML',
        '.yaml': 'YAML',
        '.toml': 'TOML',
        '.txt': 'Plain Text',
        '.json': 'JSON',
        '.sh': 'Shell Script'
    }
    language = lang_map.get(file_ext, 'Unknown')

    docs = f"""# Documentation: {filepath}

## File Metadata
- **File Path**: `./{filepath}`
- **File Name**: `{filename}`
- **File Type**: {language}
- **Lines of Code**: {line_count}
- **File Size**: {len(content)} bytes
- **Last Modified**: See git history

## Original Source

```{language.lower() if language != 'Unknown' else ''}
{content if len(content) < 50000 else (content[:50000] + chr(10) + '... [TRUNCATED - Full source exceeds display limit]')}
```

## High-Level Overview

"""

    # Add language-specific overview
    if file_ext == '.py':
        docs += f"""This Python module is part of the FyPy quantitative finance library located at `{filepath.parent}`.

### Purpose
{_analyze_python_purpose(content, filepath)}

### Key Components
{_extract_python_components(content)}
"""
    elif file_ext in {'.md', '.txt'}:
        docs += f"""This documentation file provides information about {filepath.stem.replace('_', ' ')}.

### Content Summary
{content[:500] if len(content) > 500 else content}
"""
    elif file_ext in {'.yml', '.yaml'}:
        docs += f"""This YAML configuration file defines settings for {filepath.stem.replace('_', ' ')}.
"""
    elif file_ext == '.toml':
        docs += f"""This TOML configuration file specifies {filepath.stem.replace('_', ' ')} settings.
"""
    elif filepath.name == 'LICENSE':
        docs += """This file contains the software license agreement for the FyPy project.
The project is licensed under the MIT License, granting broad permissions for use, modification, and distribution.
"""
    elif filepath.name == '.gitignore':
        docs += """This file specifies which files and directories Git should ignore in version control.
"""

    docs += f"""

## Detailed Analysis

{_generate_detailed_analysis(content, filepath)}

## Related Files

{_find_related_files(filepath, content)}

## Usage Notes

{_generate_usage_notes(filepath, content)}

---
*Generated by Repo Book Generator v1.0.0*
*Repo Commit: {REPO_SHA}*
"""

    return docs

def _analyze_python_purpose(content, filepath):
    """Analyze Python file to determine purpose."""
    # Check for common patterns
    if 'test' in str(filepath).lower() or 'Test' in content:
        return f"This file contains test cases for validating functionality."
    elif 'class' in content and 'def __init__' in content:
        return f"This module defines classes and their methods."
    elif 'def ' in content:
        return f"This module provides utility functions and methods."
    elif '__init__.py' in str(filepath):
        return f"This is a package initialization file that may expose public APIs."
    else:
        return f"This module contributes to the FyPy library functionality."

def _extract_python_components(content):
    """Extract main components from Python code."""
    components = []

    # Find classes
    classes = re.findall(r'class\s+(\w+)(?:\([^)]*\))?:', content)
    if classes:
        components.append(f"**Classes**: {', '.join(classes)}")

    # Find top-level functions
    functions = re.findall(r'^def\s+(\w+)\(', content, re.MULTILINE)
    if functions:
        if len(functions) > 10:
            components.append(f"**Functions**: {len(functions)} functions defined")
        else:
            components.append(f"**Functions**: {', '.join(functions)}")

    # Find imports
    imports = re.findall(r'^(?:from|import)\s+([\w.]+)', content, re.MULTILINE)
    if imports:
        unique_imports = sorted(set(i.split('.')[0] for i in imports))
        components.append(f"**Key Imports**: {', '.join(unique_imports[:10])}")

    return '\n'.join(components) if components else "No major components identified."

def _generate_detailed_analysis(content, filepath):
    """Generate detailed content analysis."""
    if filepath.suffix == '.py':
        return _analyze_python_details(content)
    elif filepath.suffix in {'.md', '.txt'}:
        lines = content.split('\n')
        return f"This file contains {len(lines)} lines of documentation/text content."
    elif filepath.suffix in {'.yml', '.yaml', '.toml', '.json'}:
        return "This configuration file defines structured settings and parameters."
    else:
        return f"Content analysis not available for {filepath.suffix} files."

def _analyze_python_details(content):
    """Detailed analysis of Python code."""
    analysis = []

    # Docstrings
    docstrings = re.findall(r'"""(.*?)"""', content, re.DOTALL)
    if docstrings:
        analysis.append(f"The module contains {len(docstrings)} docstring(s) providing inline documentation.")

    # Class analysis
    classes = re.findall(r'class\s+(\w+)(?:\(([^)]*)\))?:.*?(?=\nclass|\Z)', content, re.DOTALL)
    if classes:
        analysis.append(f"\n### Classes\n")
        for cls_name, bases in classes[:5]:  # Limit to 5 classes
            bases_str = f" (inherits from {bases})" if bases else ""
            analysis.append(f"- **{cls_name}**{bases_str}")

    # Function analysis
    funcs = re.findall(r'def\s+(\w+)\((.*?)\):', content)
    if funcs and 'class' not in content[:100]:  # Module-level functions
        analysis.append(f"\n### Functions\n")
        for func_name, params in funcs[:5]:
            analysis.append(f"- **{func_name}**({params[:50]})")

    return '\n'.join(analysis) if analysis else "Standard Python module structure."

def _find_related_files(filepath, content):
    """Find related files based on imports and references."""
    related = []

    # For Python files, extract imports
    if filepath.suffix == '.py':
        imports = re.findall(r'from\s+(fypy[\w.]*)\s+import', content)
        imports += re.findall(r'import\s+(fypy[\w.]*)', content)

        for imp in set(imports[:5]):  # Limit to 5
            # Convert import to file path
            imp_path = imp.replace('.', '/') + '.py'
            related.append(f"- [{imp}](./{imp_path}_docs.md)")

    # For test files, find the corresponding source file
    if 'test' in str(filepath).lower():
        # Extract what's being tested
        tested_modules = re.findall(r'from\s+(fypy[\w.]+)\s+import', content)
        for mod in tested_modules[:3]:
            related.append(f"- [Tested Module: {mod}](./{mod.replace('.', '/')}.py_docs.md)")

    return '\n'.join(related) if related else "*No direct file dependencies identified.*"

def _generate_usage_notes(filepath, content):
    """Generate usage notes for the file."""
    notes = []

    if filepath.suffix == '.py':
        if '__init__.py' in str(filepath):
            notes.append("- This is a package initialization file; import the package to access its contents.")
        elif 'test' in str(filepath).lower():
            notes.append("- This is a test file; run it as part of the test suite using `python tests/test_runner.py`.")
        elif 'class' in content and 'def __init__' in content:
            notes.append("- This module defines reusable classes; import them for use in other modules.")
        else:
            notes.append("- Import functions/classes from this module as needed in your code.")

    if 'setup.py' in str(filepath):
        notes.append("- Run `pip install -e .` to install the package in development mode.")
        notes.append("- This file defines package metadata and dependencies.")

    if 'requirements' in str(filepath).lower():
        notes.append("- Install dependencies using: `pip install -r requirements.txt`")

    return '\n'.join(notes) if notes else "*No specific usage notes.*"

def generate_keywords_file(filepath, content):
    """Generate keyword index for a file."""
    # Extract keywords based on file type
    if filepath.suffix == '.py':
        keywords = extract_python_keywords(content)
    else:
        keywords = extract_general_keywords(content, filepath.name)

    if not keywords:
        keywords = [filepath.stem]

    # Create keyword documentation
    kw_doc = f"""# Keywords: {filepath}

## Extracted Keywords

"""

    # Group by first letter
    by_letter = {}
    for kw in keywords:
        letter = kw[0].upper() if kw else 'Z'
        if letter not in by_letter:
            by_letter[letter] = []
        by_letter[letter].append(kw)

    for letter in sorted(by_letter.keys()):
        kw_doc += f"\n## {letter}\n\n"
        for kw in sorted(by_letter[letter]):
            # Generate description based on keyword type
            if filepath.suffix == '.py':
                if kw[0].isupper() and kw[1:].islower():  # Class name
                    desc = f"Class defined in this module"
                elif kw.startswith('test_') or kw.startswith('Test_'):
                    desc = f"Test case or test function"
                elif '_' not in kw and kw.islower():
                    desc = f"Function or method"
                else:
                    desc = f"Identifier or constant"
            else:
                desc = f"Keyword from {filepath.name}"

            kw_doc += f"### {kw}\n"
            kw_doc += f"**Description**: {desc}  \n"
            kw_doc += f"**Location**: `{filepath}`  \n"
            kw_doc += f"**Link**: [View Documentation](./{filepath.name}_docs.md)\n\n"

    kw_doc += f"\n---\n*Generated by Repo Book Generator v1.0.0*\n"

    return kw_doc

def process_text_file(filepath):
    """Process a single text file."""
    try:
        # Read file content
        with open(REPO_ROOT / filepath, 'r', encoding='utf-8') as f:
            content = f.read()

        # Create docs directory structure
        docs_file_dir = DOCS_DIR / filepath.parent
        docs_file_dir.mkdir(parents=True, exist_ok=True)

        # Generate documentation
        docs_content = generate_file_docs(filepath, content)
        docs_path = docs_file_dir / f"{filepath.name}_docs.md"

        with open(docs_path, 'w', encoding='utf-8') as f:
            f.write(docs_content)

        progress["docs_created"] += 1
        progress["bytes_written"] += len(docs_content)

        # Generate keywords
        kw_content = generate_keywords_file(filepath, content)
        kw_path = docs_file_dir / f"{filepath.name}_kw.md"

        with open(kw_path, 'w', encoding='utf-8') as f:
            f.write(kw_content)

        progress["keywords_created"] += 1
        progress["bytes_written"] += len(kw_content)

        progress["files_processed"] += 1

        print(f"✓ Processed: {filepath}")

    except Exception as e:
        error_msg = f"Error processing {filepath}: {str(e)}"
        progress["errors"].append(error_msg)
        print(f"✗ {error_msg}")

def process_binary_file(filepath):
    """Create metadata documentation for binary files."""
    try:
        file_path = REPO_ROOT / filepath
        file_size = file_path.stat().st_size
        mime_type = mimetypes.guess_type(str(filepath))[0] or 'application/octet-stream'

        docs_content = f"""# Binary File Documentation: {filepath}

## File Metadata
- **File Path**: `./{filepath}`
- **File Name**: `{filepath.name}`
- **File Type**: Binary ({filepath.suffix})
- **MIME Type**: {mime_type}
- **File Size**: {file_size:,} bytes
- **Last Modified**: See git history

## Description

This is a binary file that cannot be displayed as text.

### File Type Information
"""

        if filepath.suffix == '.mat':
            docs_content += """
This is a MATLAB data file (`.mat`) containing numerical test data.

**Purpose**: Used for validation and testing of pricing algorithms against reference implementations.

**Handling**:
- Load using `scipy.io.loadmat()` in Python
- Contains matrices and arrays for test cases
- Used in the test suite for numerical accuracy validation
"""

        docs_content += f"""

## Usage

Binary files should be accessed programmatically:
- Use appropriate libraries to read the file format
- For `.mat` files: Use `scipy.io.loadmat()`
- This file is part of the test suite infrastructure

---
*Generated by Repo Book Generator v1.0.0*
*Repo Commit: {REPO_SHA}*
"""

        # Save documentation
        docs_file_dir = DOCS_DIR / filepath.parent
        docs_file_dir.mkdir(parents=True, exist_ok=True)

        docs_path = docs_file_dir / f"{filepath.name}_docs.md"
        with open(docs_path, 'w', encoding='utf-8') as f:
            f.write(docs_content)

        # Create minimal keyword file
        kw_content = f"""# Keywords: {filepath}

## Binary File

### {filepath.stem}
**Description**: Binary data file
**Type**: {filepath.suffix}
**Location**: `{filepath}`

---
*Generated by Repo Book Generator v1.0.0*
"""

        kw_path = docs_file_dir / f"{filepath.name}_kw.md"
        with open(kw_path, 'w', encoding='utf-8') as f:
            f.write(kw_content)

        progress["docs_created"] += 1
        progress["keywords_created"] += 1
        progress["files_processed"] += 1
        progress["bytes_written"] += len(docs_content) + len(kw_content)

        print(f"✓ Processed (binary): {filepath}")

    except Exception as e:
        error_msg = f"Error processing binary file {filepath}: {str(e)}"
        progress["errors"].append(error_msg)
        print(f"✗ {error_msg}")

def main():
    """Main execution function."""
    print("=" * 60)
    print("REPO BOOK GENERATOR - Starting Documentation Generation")
    print("=" * 60)
    print(f"Repository: fypy")
    print(f"Commit SHA: {REPO_SHA}")
    print(f"Output Directory: {DOCS_DIR}")
    print("=" * 60)

    # Get all files
    all_files = get_all_repo_files()
    print(f"\nTotal files to process: {len(all_files)}\n")

    # Process each file
    for filepath in all_files:
        if is_binary_file(filepath):
            process_binary_file(filepath)
        else:
            process_text_file(filepath)

    # Print summary
    print("\n" + "=" * 60)
    print("PROCESSING COMPLETE")
    print("=" * 60)
    print(f"Files processed: {progress['files_processed']}")
    print(f"Docs created: {progress['docs_created']}")
    print(f"Keyword files created: {progress['keywords_created']}")
    print(f"Total bytes written: {progress['bytes_written']:,}")
    print(f"Errors encountered: {len(progress['errors'])}")

    if progress['errors']:
        print("\nErrors:")
        for error in progress['errors'][:10]:
            print(f"  - {error}")

    # Save progress to log
    log_path = DOCS_DIR / ".progress.log"
    with open(log_path, 'a') as f:
        f.write(f"\n\n=== Processing Complete: {datetime.now()} ===\n")
        f.write(f"Files processed: {progress['files_processed']}\n")
        f.write(f"Docs created: {progress['docs_created']}\n")
        f.write(f"Keywords created: {progress['keywords_created']}\n")
        f.write(f"Bytes written: {progress['bytes_written']}\n")
        f.write(f"Errors: {len(progress['errors'])}\n")

    print(f"\nProgress saved to: {log_path}")

    return progress

if __name__ == "__main__":
    result = main()

```

## High-Level Overview

This Python module is part of the FyPy quantitative finance library located at `.`.

### Purpose
This file contains test cases for validating functionality.

### Key Components
**Functions**: 15 functions defined
**Key Imports**: datetime, hashlib, json, mimetypes, os, pathlib, re


## Detailed Analysis

The module contains 30 docstring(s) providing inline documentation.

### Functions

- **get_all_repo_files**()
- **is_binary_file**(filepath)
- **extract_python_keywords**(content)
- **extract_general_keywords**(content, filename)
- **generate_file_docs**(filepath, content)

## Related Files

*No direct file dependencies identified.*

## Usage Notes

- This module defines reusable classes; import them for use in other modules.

---
*Generated by Repo Book Generator v1.0.0*
*Repo Commit: 0e22a518c4a7c05e8faf415e93a22c5e4fa47574*
