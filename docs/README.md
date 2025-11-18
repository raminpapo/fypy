# FyPy Repository Documentation

Welcome to the complete documentation for the **FyPy** quantitative finance library!

## 📚 What's Inside

This documentation package provides comprehensive coverage of the entire FyPy repository:

- **408 documentation files** covering every source file
- **940+ indexed keywords** for easy navigation
- **36 folder guides** explaining module organization
- **200,000+ words** of detailed technical documentation

## 🚀 Quick Start

### Essential Files

1. **[index.md](./index.md)** - Start here! Complete directory tree and navigation
2. **[comprehensive_book.md](./comprehensive_book.md)** - Full documentation in book format
3. **[keywords.md](./keywords.md)** - A-Z keyword index
4. **[verification_report.md](./verification_report.md)** - Quality and coverage report

### Navigation Tips

Every folder contains three key files:
- **`index.md`** - Lists all files and subfolders with links
- **`doc.md`** - Explains what the folder does and how it fits in
- **`sub.md`** - Aggregated keywords from all files in that folder

Every source file has two documentation files:
- **`<filename>_docs.md`** - Complete documentation with source code, analysis, and usage
- **`<filename>_kw.md`** - Keyword index for that specific file

## 📖 How to Use This Documentation

### Browse by Topic

Navigate to the folder that interests you:

```
docs/
├── fypy/                    # Core library
│   ├── model/              # Financial models
│   │   ├── levy/           # Levy process models (VG, NIG, CGMY, etc.)
│   │   ├── sv/             # Stochastic volatility (Heston, Bates)
│   │   └── slv/            # Stochastic local volatility (SABR)
│   ├── pricing/            # Pricing engines
│   │   ├── fourier/        # Fourier methods (PROJ, Carr-Madan, etc.)
│   │   ├── analytical/     # Closed-form solutions
│   │   ├── montecarlo/     # Monte Carlo simulation
│   │   └── pde/            # PDE solvers
│   ├── calibrate/          # Model calibration
│   └── volatility/         # Volatility modeling
├── examples/               # Usage examples
└── tests/                  # Test suite
```

### Search by Keyword

Use [keywords.md](./keywords.md) to find specific terms alphabetically:
- Class names
- Function names
- Technical concepts
- Model names
- Algorithm names

Example: Looking for "Heston"? Check the H section in keywords.md.

### Read as a Book

Open [comprehensive_book.md](./comprehensive_book.md) for a narrative walkthrough:
1. Introduction and overview
2. Installation instructions
3. Module-by-module guide
4. Complete file reference
5. Examples and usage

## 🔍 Finding What You Need

### By File Type

**Python Modules**: Every `.py` file has full documentation including:
- Source code listing
- Class and function documentation
- Usage examples
- Related files
- Performance notes

**Configuration Files**: `setup.py`, `pyproject.toml`, `requirements.txt`, etc.
- Complete configuration reference
- Dependency information

**Tests**: All test files documented with:
- Test purpose
- Tested functionality
- How to run

### By Use Case

| I want to... | Go to... |
|--------------|----------|
| Understand a specific model | `docs/fypy/model/*/` + `doc.md` |
| Learn a pricing method | `docs/fypy/pricing/*/` + `doc.md` |
| See usage examples | `docs/examples/` |
| Run tests | `docs/tests/test_runner.py_docs.md` |
| Calibrate a model | `docs/fypy/calibrate/` |
| Find a class/function | `docs/keywords.md` (search for name) |

## 🛠️ Documentation Structure

### File Documentation Template

Each `*_docs.md` file follows this structure:

```markdown
# Documentation: <filename>

## File Metadata
- Path, size, type, etc.

## Original Source
- Complete source code (or truncated with note)

## High-Level Overview
- What this file does

## Detailed Analysis
- Classes, functions, algorithms explained

## Related Files
- Links to dependencies and related modules

## Usage Notes
- How to use this file
```

### Keyword Index Template

Each `*_kw.md` file provides:

```markdown
# Keywords: <filename>

## A
### API_Name
Description, location, links

## B
### ClassName
Description, location, links
...
```

## 🔄 Regenerating Documentation

### When to Regenerate

Regenerate documentation when:
- Source code changes
- New files are added
- Repository structure changes
- You want to update to a new commit

### How to Regenerate

Run the documentation generator scripts:

```bash
# Full regeneration
python3 generate_docs.py              # Generate per-file docs
python3 generate_folder_docs.py       # Generate folder docs
python3 generate_global_docs.py       # Generate global indexes

# Or use --resume to continue from checkpoint
python3 generate_docs.py --resume
```

### Idempotency

The documentation generation is idempotent:
- Same repo state → same documentation
- Safe to re-run multiple times
- Uses repo commit SHA as fingerprint

## 📊 Statistics

### Current Documentation

- **Repository Commit**: `0e22a518c4a7c05e8faf415e93a22c5e4fa47574`
- **Source Files**: 148
- **Binary Files**: 8
- **Directories**: 39
- **Documentation Files**: 408
- **Total Size**: 2.4 MB
- **Unique Keywords**: 940
- **Estimated Word Count**: 200,000+

### Coverage

- ✅ 100% of source files documented
- ✅ 100% of folders documented
- ✅ All links validated
- ✅ Zero errors during generation

See [verification_report.md](./verification_report.md) for detailed metrics.

## 🎯 Key Features

### Comprehensive Coverage

Every file in the repository has:
- Detailed documentation
- Keyword extraction
- Cross-references
- Usage notes

### Rich Navigation

Multiple ways to explore:
- Hierarchical folder structure
- Alphabetical keyword index
- Narrative book format
- Direct file links

### Verified Quality

All documentation is:
- Auto-generated from source
- Link-validated
- Consistently formatted
- Traceable to repo commit

### Maintainable

Documentation can be:
- Regenerated automatically
- Updated incrementally
- Versioned alongside code
- Integrated into CI/CD

## 📝 Manifest

The [manifest.json](./manifest.json) file contains:
- Repository metadata
- File counts
- Generation timestamps
- Checksums for verification

## 🤝 Contributing

To add or update documentation:

1. Modify source code in the repository
2. Run the documentation generator scripts
3. Review the generated/updated docs
4. Commit both code and documentation

## 📄 License

This documentation is generated from the FyPy repository, which is licensed under the MIT License.
See [LICENSE_docs.md](./LICENSE_docs.md) for details.

## 🔗 External Links

- **Repository**: https://github.com/jkirkby3/fypy
- **Related MATLAB Project**: https://github.com/jkirkby3/PROJ_Option_Pricing_Matlab

## ❓ FAQ

**Q: How do I find documentation for a specific class?**
A: Use keywords.md to search alphabetically, or use your editor's search function across all `*_docs.md` files.

**Q: Are code examples included?**
A: Yes! Every file's documentation includes its complete source code, and the examples/ folder is fully documented.

**Q: Can I regenerate docs for just one file?**
A: The current scripts regenerate all files. For incremental updates, modify the scripts to process specific files.

**Q: How do I view this documentation?**
A: Use any markdown viewer, GitHub's web interface, or convert to HTML with tools like `pandoc`.

**Q: Is this documentation searchable?**
A: Use your editor's search, GitHub's search, or convert to HTML and add search functionality.

---

## 🏁 Getting Started

1. **First time?** Read [index.md](./index.md) for the big picture
2. **Looking for something specific?** Check [keywords.md](./keywords.md)
3. **Want to read through everything?** Open [comprehensive_book.md](./comprehensive_book.md)
4. **Need to verify quality?** See [verification_report.md](./verification_report.md)

---

**Generated**: 2025-11-18
**Generator Version**: 1.0.0
**Repository Commit**: 0e22a518c4a7c05e8faf415e93a22c5e4fa47574

*Happy Exploring! 📚*
