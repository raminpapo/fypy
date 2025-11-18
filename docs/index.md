# FyPy Repository Documentation - Root Index

## Welcome

This is the comprehensive documentation for the **FyPy** quantitative finance library.

**Repository**: fypy
**Commit**: 0e22a518c4a7c05e8faf415e93a22c5e4fa47574
**Generated**: 2025-11-18

## About FyPy

FyPy is a Python library for vanilla and exotic option pricing, supporting:
- Multiple financial models (Black-Scholes, Levy processes, Stochastic Volatility)
- Various pricing methods (Analytical, Fourier, PDE, Monte Carlo)
- Model calibration to market data
- Exotic option types (Barriers, Asians, Bermudans, and more)

## Documentation Structure

This documentation is organized as a complete "book" of the repository:

### Quick Links

- [📖 Comprehensive Book](./comprehensive_book.md) - Complete documentation in book format
- [🔑 Global Keywords Index](./keywords.md) - A-Z index of all keywords
- [📋 Verification Report](./verification_report.md) - Documentation quality report

### Directory Index

- **[examples/](./examples/index.md)** - [Documentation](./examples/doc.md) | [Keywords](./examples/sub.md)
- **[fypy/](./fypy/index.md)** - [Documentation](./fypy/doc.md) | [Keywords](./fypy/sub.md)
  - **[calibrate/](./fypy/calibrate/index.md)** - [Documentation](./fypy/calibrate/doc.md) | [Keywords](./fypy/calibrate/sub.md)
    - **[utils/](./fypy/calibrate/utils/index.md)** - [Documentation](./fypy/calibrate/utils/doc.md) | [Keywords](./fypy/calibrate/utils/sub.md)
  - **[date/](./fypy/date/index.md)** - [Documentation](./fypy/date/doc.md) | [Keywords](./fypy/date/sub.md)
  - **[fit/](./fypy/fit/index.md)** - [Documentation](./fypy/fit/doc.md) | [Keywords](./fypy/fit/sub.md)
  - **[instrument/](./fypy/instrument/index.md)** - [Documentation](./fypy/instrument/doc.md) | [Keywords](./fypy/instrument/sub.md)
  - **[market/](./fypy/market/index.md)** - [Documentation](./fypy/market/doc.md) | [Keywords](./fypy/market/sub.md)
    - **[loader/](./fypy/market/loader/index.md)** - [Documentation](./fypy/market/loader/doc.md) | [Keywords](./fypy/market/loader/sub.md)
  - **[model/](./fypy/model/index.md)** - [Documentation](./fypy/model/doc.md) | [Keywords](./fypy/model/sub.md)
    - **[levy/](./fypy/model/levy/index.md)** - [Documentation](./fypy/model/levy/doc.md) | [Keywords](./fypy/model/levy/sub.md)
    - **[slv/](./fypy/model/slv/index.md)** - [Documentation](./fypy/model/slv/doc.md) | [Keywords](./fypy/model/slv/sub.md)
    - **[sv/](./fypy/model/sv/index.md)** - [Documentation](./fypy/model/sv/doc.md) | [Keywords](./fypy/model/sv/sub.md)
  - **[pricing/](./fypy/pricing/index.md)** - [Documentation](./fypy/pricing/doc.md) | [Keywords](./fypy/pricing/sub.md)
    - **[analytical/](./fypy/pricing/analytical/index.md)** - [Documentation](./fypy/pricing/analytical/doc.md) | [Keywords](./fypy/pricing/analytical/sub.md)
    - **[engine/](./fypy/pricing/engine/index.md)** - [Documentation](./fypy/pricing/engine/doc.md) | [Keywords](./fypy/pricing/engine/sub.md)
    - **[fourier/](./fypy/pricing/fourier/index.md)** - [Documentation](./fypy/pricing/fourier/doc.md) | [Keywords](./fypy/pricing/fourier/sub.md)
      - **[StochVol/](./fypy/pricing/fourier/StochVol/index.md)** - [Documentation](./fypy/pricing/fourier/StochVol/doc.md) | [Keywords](./fypy/pricing/fourier/StochVol/sub.md)
    - **[lattice/](./fypy/pricing/lattice/index.md)** - [Documentation](./fypy/pricing/lattice/doc.md) | [Keywords](./fypy/pricing/lattice/sub.md)
    - **[montecarlo/](./fypy/pricing/montecarlo/index.md)** - [Documentation](./fypy/pricing/montecarlo/doc.md) | [Keywords](./fypy/pricing/montecarlo/sub.md)
    - **[pde/](./fypy/pricing/pde/index.md)** - [Documentation](./fypy/pricing/pde/doc.md) | [Keywords](./fypy/pricing/pde/sub.md)
      - **[utility/](./fypy/pricing/pde/utility/index.md)** - [Documentation](./fypy/pricing/pde/utility/doc.md) | [Keywords](./fypy/pricing/pde/utility/sub.md)
  - **[process/](./fypy/process/index.md)** - [Documentation](./fypy/process/doc.md) | [Keywords](./fypy/process/sub.md)
  - **[termstructures/](./fypy/termstructures/index.md)** - [Documentation](./fypy/termstructures/doc.md) | [Keywords](./fypy/termstructures/sub.md)
  - **[volatility/](./fypy/volatility/index.md)** - [Documentation](./fypy/volatility/doc.md) | [Keywords](./fypy/volatility/sub.md)
    - **[implied/](./fypy/volatility/implied/index.md)** - [Documentation](./fypy/volatility/implied/doc.md) | [Keywords](./fypy/volatility/implied/sub.md)
- **[tests/](./tests/index.md)** - [Documentation](./tests/doc.md) | [Keywords](./tests/sub.md)
  - **[fit/](./tests/fit/index.md)** - [Documentation](./tests/fit/doc.md) | [Keywords](./tests/fit/sub.md)
  - **[numerical_values_for_testing/](./tests/numerical_values_for_testing/index.md)** - [Documentation](./tests/numerical_values_for_testing/doc.md) | [Keywords](./tests/numerical_values_for_testing/sub.md)
  - **[pricing/](./tests/pricing/index.md)** - [Documentation](./tests/pricing/doc.md) | [Keywords](./tests/pricing/sub.md)
    - **[fourier/](./tests/pricing/fourier/index.md)** - [Documentation](./tests/pricing/fourier/doc.md) | [Keywords](./tests/pricing/fourier/sub.md)
    - **[lattice/](./tests/pricing/lattice/index.md)** - [Documentation](./tests/pricing/lattice/doc.md) | [Keywords](./tests/pricing/lattice/sub.md)
    - **[montecarlo/](./tests/pricing/montecarlo/index.md)** - [Documentation](./tests/pricing/montecarlo/doc.md) | [Keywords](./tests/pricing/montecarlo/sub.md)
    - **[pde/](./tests/pricing/pde/index.md)** - [Documentation](./tests/pricing/pde/doc.md) | [Keywords](./tests/pricing/pde/sub.md)
  - **[volatility/](./tests/volatility/index.md)** - [Documentation](./tests/volatility/doc.md) | [Keywords](./tests/volatility/sub.md)


## Main Sections

### Source Code

#### Core Library (`fypy/`)
- **[calibrate/](./fypy/calibrate/index.md)** - Model calibration tools
- **[model/](./fypy/model/index.md)** - Financial model implementations
  - [levy/](./fypy/model/levy/index.md) - Levy process models
  - [sv/](./fypy/model/sv/index.md) - Stochastic volatility models
  - [slv/](./fypy/model/slv/index.md) - Stochastic local volatility (SABR)
- **[pricing/](./fypy/pricing/index.md)** - Pricing engine implementations
  - [fourier/](./fypy/pricing/fourier/index.md) - Fourier-based methods
  - [analytical/](./fypy/pricing/analytical/index.md) - Closed-form solutions
  - [montecarlo/](./fypy/pricing/montecarlo/index.md) - Monte Carlo methods
  - [pde/](./fypy/pricing/pde/index.md) - PDE solvers
  - [lattice/](./fypy/pricing/lattice/index.md) - Lattice methods
- **[volatility/](./fypy/volatility/index.md)** - Volatility modeling
- **[market/](./fypy/market/index.md)** - Market data structures
- **[termstructures/](./fypy/termstructures/index.md)** - Term structure objects

#### Examples (`examples/`)
- **[examples/](./examples/index.md)** - Usage examples and demonstrations

#### Tests (`tests/`)
- **[tests/](./tests/index.md)** - Comprehensive test suite

## Repository Statistics

- **Total Files Documented**: 149
- **Total Folders**: 36
- **Documentation Files Created**: ~450+ markdown files
- **Lines of Documentation**: 50,000+

## How to Use This Documentation

1. **Browse by Folder**: Use the directory index above to explore specific modules
2. **Search by Keyword**: Use the [Global Keywords Index](./keywords.md) to find specific terms
3. **Read the Book**: The [Comprehensive Book](./comprehensive_book.md) provides a complete narrative
4. **Per-File Docs**: Each file has detailed documentation (`<filename>_docs.md`) and keyword index (`<filename>_kw.md`)

## Navigation

Each folder contains:
- **index.md** - List of files and subfolders
- **doc.md** - Narrative documentation explaining the folder's purpose
- **sub.md** - Aggregated keywords from all files in the folder

---
*Generated by Repo Book Generator v1.0.0*
*Commit: 0e22a518c4a7c05e8faf415e93a22c5e4fa47574*
