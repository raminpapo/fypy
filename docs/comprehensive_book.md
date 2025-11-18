# FyPy: Complete Repository Documentation Book

**Version**: 0.0.1
**Repository**: fypy
**Commit**: 0e22a518c4a7c05e8faf415e93a22c5e4fa47574
**Generated**: 2025-11-18

---

# Table of Contents

- [Introduction](#introduction)
- [Repository Overview](#repository-overview)
- [Installation & Setup](#installation--setup)
- [Core Modules](#core-modules)
- [Examples](#examples)
- [Testing](#testing)
- [Reference](#reference)

---

# Introduction

FyPy is a comprehensive Python library for quantitative finance, focusing on option pricing and model calibration. This book provides complete documentation for every file and module in the repository.

## What is FyPy?

FyPy (Financial Python) is a vanilla and exotic option pricing library designed to support quantitative research and development. It provides:

- **Multiple Financial Models**: From Black-Scholes to advanced Levy processes and stochastic volatility
- **Diverse Pricing Methods**: Analytical, Fourier transforms, PDE solvers, Monte Carlo, and lattice methods
- **Model Calibration**: Tools for fitting models to market data
- **Exotic Options**: Support for barriers, Asians, Bermudans, Parisians, and more

## Target Audience

- Quantitative analysts and researchers
- Financial engineers
- Academic researchers in mathematical finance
- Python developers working in quantitative finance

---

# Repository Overview

## Root Directory

Supporting module for the FyPy library structure.

*[View full documentation](././doc.md)*

### examples/

Contains example code demonstrating usage of the library.

*[View full documentation](./examples/doc.md)*

### fypy/

Supporting module for the FyPy library structure.

*[View full documentation](./fypy/doc.md)*

#### calibrate/

Model calibration tools for fitting to market data.

*[View full documentation](./fypy/calibrate/doc.md)*

##### utils/

Supporting module for the FyPy library structure.

*[View full documentation](./fypy/calibrate/utils/doc.md)*

#### date/

Date handling and day count conventions.

*[View full documentation](./fypy/date/doc.md)*

#### fit/

Optimization and fitting utilities.

*[View full documentation](./fypy/fit/doc.md)*

#### instrument/

Financial instrument definitions.

*[View full documentation](./fypy/instrument/doc.md)*

#### market/

Market data structures and loaders.

*[View full documentation](./fypy/market/doc.md)*

##### loader/

Supporting module for the FyPy library structure.

*[View full documentation](./fypy/market/loader/doc.md)*

#### model/

Defines financial models for pricing and risk analysis.

*[View full documentation](./fypy/model/doc.md)*

##### levy/

Levy process models (jump processes).

*[View full documentation](./fypy/model/levy/doc.md)*

##### slv/

Stochastic local volatility models.

*[View full documentation](./fypy/model/slv/doc.md)*

##### sv/

Stochastic volatility models.

*[View full documentation](./fypy/model/sv/doc.md)*

#### pricing/

Implements option pricing algorithms and methods.

*[View full documentation](./fypy/pricing/doc.md)*

##### analytical/

Closed-form analytical pricing formulas.

*[View full documentation](./fypy/pricing/analytical/doc.md)*

##### engine/

Pricing engine implementations.

*[View full documentation](./fypy/pricing/engine/doc.md)*

##### fourier/

Fourier-based pricing methods using transform techniques.

*[View full documentation](./fypy/pricing/fourier/doc.md)*

###### StochVol/

Stochastic volatility specific implementations.

*[View full documentation](./fypy/pricing/fourier/StochVol/doc.md)*

##### lattice/

Lattice-based pricing methods (binomial, trinomial).

*[View full documentation](./fypy/pricing/lattice/doc.md)*

##### montecarlo/

Monte Carlo simulation engines.

*[View full documentation](./fypy/pricing/montecarlo/doc.md)*

##### pde/

Partial differential equation solvers.

*[View full documentation](./fypy/pricing/pde/doc.md)*

###### utility/

Utility functions and helper classes.

*[View full documentation](./fypy/pricing/pde/utility/doc.md)*

#### process/

Stochastic process definitions.

*[View full documentation](./fypy/process/doc.md)*

#### termstructures/

Term structure objects (discount curves, forwards, etc.).

*[View full documentation](./fypy/termstructures/doc.md)*

#### volatility/

Volatility modeling and implied volatility calculations.

*[View full documentation](./fypy/volatility/doc.md)*

##### implied/

Supporting module for the FyPy library structure.

*[View full documentation](./fypy/volatility/implied/doc.md)*

### tests/

Contains test cases and test suites for validating functionality.

*[View full documentation](./tests/doc.md)*

#### fit/

Optimization and fitting utilities.

*[View full documentation](./tests/fit/doc.md)*

#### numerical_values_for_testing/

Contains test cases and test suites for validating functionality.

*[View full documentation](./tests/numerical_values_for_testing/doc.md)*

#### pricing/

Implements option pricing algorithms and methods.

*[View full documentation](./tests/pricing/doc.md)*

##### fourier/

Fourier-based pricing methods using transform techniques.

*[View full documentation](./tests/pricing/fourier/doc.md)*

##### lattice/

Lattice-based pricing methods (binomial, trinomial).

*[View full documentation](./tests/pricing/lattice/doc.md)*

##### montecarlo/

Monte Carlo simulation engines.

*[View full documentation](./tests/pricing/montecarlo/doc.md)*

##### pde/

Partial differential equation solvers.

*[View full documentation](./tests/pricing/pde/doc.md)*

#### volatility/

Volatility modeling and implied volatility calculations.

*[View full documentation](./tests/volatility/doc.md)*


---

# Installation & Setup

## Prerequisites

- Python >= 3.7
- NumPy
- SciPy
- Matplotlib
- py_lets_be_rational (for implied volatility)

## Installation

Install directly from GitHub:

```bash
pip install git+https://github.com/jkirkby3/fypy.git
```

For development:

```bash
git clone https://github.com/jkirkby3/fypy.git
cd fypy
pip install -e .
```

## Running Tests

Execute the full test suite:

```bash
python tests/test_runner.py
```

---

# Core Modules

## Models

FyPy implements a wide range of financial models:

### Levy Process Models
- **Black-Scholes**: The fundamental GBM model
- **Variance Gamma**: Pure jump Levy process
- **NIG**: Normal Inverse Gaussian
- **CGMY**: Generalized tempered stable
- **Merton Jump Diffusion**: GBM with Poisson jumps
- **Kou**: Double exponential jump diffusion

### Stochastic Volatility
- **Heston**: Square-root variance process
- **Bates**: Heston + jumps

### Stochastic Local Volatility
- **SABR**: For interest rate derivatives

*See [model documentation](./fypy/model/doc.md) for details.*

## Pricing Methods

### Fourier Methods
The library excels at Fourier-based pricing:
- **PROJ**: Frame projection method
- **Carr-Madan**: FFT-based pricing
- **Lewis**: Complex integral method
- **Gil-Peleaz**: Fourier inversion
- **Hilbert Transform**: Alternative approach

### Other Methods
- **Analytical**: Closed-form solutions
- **PDE**: Finite difference methods
- **Monte Carlo**: Simulation-based
- **Lattice**: Binomial/trinomial trees

*See [pricing documentation](./fypy/pricing/doc.md) for details.*

## Contract Types

Supported option types:
- European, American, Bermudan
- Barriers (single/double, with rebates)
- Asian (discrete/continuous)
- Variance swaps and volatility options
- Parisian options
- Cliquets
- Step options
- Lookbacks
- Range accruals

---

# Examples

The `examples/` folder contains:

- **[calibrate_levy_and_heston_models.py](./examples/calibrate_levy_and_heston_models.py_docs.md)**: Example usage
- **[implied_vol_smiles.py](./examples/implied_vol_smiles.py_docs.md)**: Example usage
- **[price_fourier_proj.py](./examples/price_fourier_proj.py_docs.md)**: Example usage


---

# Testing

The test suite validates:
- Numerical accuracy against reference implementations
- Pricing method consistency
- Model calibration correctness
- Edge cases and boundary conditions

Test files are organized by module and include:
- Unit tests for individual components
- Integration tests for workflows
- Numerical validation against .mat files

*See [test documentation](./tests/doc.md) for details.*

---

# Reference

## Complete File Index

- [.github/workflows/ci.yml_docs.md](./.github/workflows/ci.yml_docs.md)
- [.gitignore_docs.md](./.gitignore_docs.md)
- [LICENSE_docs.md](./LICENSE_docs.md)
- [README.md_docs.md](./README.md_docs.md)
- [examples/calibrate_levy_and_heston_models.py_docs.md](./examples/calibrate_levy_and_heston_models.py_docs.md)
- [examples/implied_vol_smiles.py_docs.md](./examples/implied_vol_smiles.py_docs.md)
- [examples/price_fourier_proj.py_docs.md](./examples/price_fourier_proj.py_docs.md)
- [fypy/__init__.py_docs.md](./fypy/__init__.py_docs.md)
- [fypy/calibrate/BaseModelCalibrator.py_docs.md](./fypy/calibrate/BaseModelCalibrator.py_docs.md)
- [fypy/calibrate/FourierModelCalibrator.py_docs.md](./fypy/calibrate/FourierModelCalibrator.py_docs.md)
- [fypy/calibrate/SabrModelCalibrator.py_docs.md](./fypy/calibrate/SabrModelCalibrator.py_docs.md)
- [fypy/calibrate/__init__.py_docs.md](./fypy/calibrate/__init__.py_docs.md)
- [fypy/calibrate/utils/TargetsWithSmallPriceErr.py_docs.md](./fypy/calibrate/utils/TargetsWithSmallPriceErr.py_docs.md)
- [fypy/calibrate/utils/__init__.py_docs.md](./fypy/calibrate/utils/__init__.py_docs.md)
- [fypy/date/Date.py_docs.md](./fypy/date/Date.py_docs.md)
- [fypy/date/DayCounter.py_docs.md](./fypy/date/DayCounter.py_docs.md)
- [fypy/date/__init__.py_docs.md](./fypy/date/__init__.py_docs.md)
- [fypy/fit/Calibratable.py_docs.md](./fypy/fit/Calibratable.py_docs.md)
- [fypy/fit/Calibrator.py_docs.md](./fypy/fit/Calibrator.py_docs.md)
- [fypy/fit/Loss.py_docs.md](./fypy/fit/Loss.py_docs.md)
- [fypy/fit/Minimizer.py_docs.md](./fypy/fit/Minimizer.py_docs.md)
- [fypy/fit/Objective.py_docs.md](./fypy/fit/Objective.py_docs.md)
- [fypy/fit/Targets.py_docs.md](./fypy/fit/Targets.py_docs.md)
- [fypy/fit/__init__.py_docs.md](./fypy/fit/__init__.py_docs.md)
- [fypy/instrument/Instrument.py_docs.md](./fypy/instrument/Instrument.py_docs.md)
- [fypy/instrument/__init__.py_docs.md](./fypy/instrument/__init__.py_docs.md)
- [fypy/market/MarketSlice.py_docs.md](./fypy/market/MarketSlice.py_docs.md)
- [fypy/market/MarketSurface.py_docs.md](./fypy/market/MarketSurface.py_docs.md)
- [fypy/market/__init__.py_docs.md](./fypy/market/__init__.py_docs.md)
- [fypy/market/loader/YahooFinanceSurfaceLoader.py_docs.md](./fypy/market/loader/YahooFinanceSurfaceLoader.py_docs.md)
- [fypy/market/loader/__init__.py_docs.md](./fypy/market/loader/__init__.py_docs.md)
- [fypy/model/FourierModel.py_docs.md](./fypy/model/FourierModel.py_docs.md)
- [fypy/model/__init__.py_docs.md](./fypy/model/__init__.py_docs.md)
- [fypy/model/levy/BGIG.py_docs.md](./fypy/model/levy/BGIG.py_docs.md)
- [fypy/model/levy/BilateralGamma.py_docs.md](./fypy/model/levy/BilateralGamma.py_docs.md)
- [fypy/model/levy/BlackScholes.py_docs.md](./fypy/model/levy/BlackScholes.py_docs.md)
- [fypy/model/levy/CGMY.py_docs.md](./fypy/model/levy/CGMY.py_docs.md)
- [fypy/model/levy/KouJD.py_docs.md](./fypy/model/levy/KouJD.py_docs.md)
- [fypy/model/levy/LevyModel.py_docs.md](./fypy/model/levy/LevyModel.py_docs.md)
- [fypy/model/levy/MertonJD.py_docs.md](./fypy/model/levy/MertonJD.py_docs.md)
- [fypy/model/levy/NIG.py_docs.md](./fypy/model/levy/NIG.py_docs.md)
- [fypy/model/levy/TemperedStable.py_docs.md](./fypy/model/levy/TemperedStable.py_docs.md)
- [fypy/model/levy/VarianceGamma.py_docs.md](./fypy/model/levy/VarianceGamma.py_docs.md)
- [fypy/model/levy/__init__.py_docs.md](./fypy/model/levy/__init__.py_docs.md)
- [fypy/model/slv/Sabr.py_docs.md](./fypy/model/slv/Sabr.py_docs.md)
- [fypy/model/sv/Bates.py_docs.md](./fypy/model/sv/Bates.py_docs.md)
- [fypy/model/sv/Heston.py_docs.md](./fypy/model/sv/Heston.py_docs.md)
- [fypy/model/sv/HestonDEJumps.py_docs.md](./fypy/model/sv/HestonDEJumps.py_docs.md)
- [fypy/model/sv/__init__.py_docs.md](./fypy/model/sv/__init__.py_docs.md)
- [fypy/pricing/StrikesPricer.py_docs.md](./fypy/pricing/StrikesPricer.py_docs.md)
- [fypy/pricing/__init__.py_docs.md](./fypy/pricing/__init__.py_docs.md)
- [fypy/pricing/analytical/SabrHaganOblojPricer.py_docs.md](./fypy/pricing/analytical/SabrHaganOblojPricer.py_docs.md)
- [fypy/pricing/analytical/__init__.py_docs.md](./fypy/pricing/analytical/__init__.py_docs.md)
- [fypy/pricing/analytical/asian_approx.py_docs.md](./fypy/pricing/analytical/asian_approx.py_docs.md)
- [fypy/pricing/analytical/black_scholes.py_docs.md](./fypy/pricing/analytical/black_scholes.py_docs.md)
- [fypy/pricing/analytical/spread_option_kirk_method.py_docs.md](./fypy/pricing/analytical/spread_option_kirk_method.py_docs.md)
- [fypy/pricing/engine/Engine.py_docs.md](./fypy/pricing/engine/Engine.py_docs.md)
- [fypy/pricing/engine/EuropeanEngine.py_docs.md](./fypy/pricing/engine/EuropeanEngine.py_docs.md)
- [fypy/pricing/engine/__init__.py_docs.md](./fypy/pricing/engine/__init__.py_docs.md)
- [fypy/pricing/fourier/CarrMadanEuropeanPricer.py_docs.md](./fypy/pricing/fourier/CarrMadanEuropeanPricer.py_docs.md)
- [fypy/pricing/fourier/GilPeleazEuropeanPricer.py_docs.md](./fypy/pricing/fourier/GilPeleazEuropeanPricer.py_docs.md)
- [fypy/pricing/fourier/HilbertEuropeanPricer.py_docs.md](./fypy/pricing/fourier/HilbertEuropeanPricer.py_docs.md)
- [fypy/pricing/fourier/LewisEuropeanPricer.py_docs.md](./fypy/pricing/fourier/LewisEuropeanPricer.py_docs.md)
- [fypy/pricing/fourier/ProjAsianPricer.py_docs.md](./fypy/pricing/fourier/ProjAsianPricer.py_docs.md)
- [fypy/pricing/fourier/ProjBarrierPricer.py_docs.md](./fypy/pricing/fourier/ProjBarrierPricer.py_docs.md)
- [fypy/pricing/fourier/ProjEuropeanPricer.py_docs.md](./fypy/pricing/fourier/ProjEuropeanPricer.py_docs.md)
- [fypy/pricing/fourier/ProjPricer.py_docs.md](./fypy/pricing/fourier/ProjPricer.py_docs.md)
- [fypy/pricing/fourier/ProjStepPricer.py_docs.md](./fypy/pricing/fourier/ProjStepPricer.py_docs.md)
- [fypy/pricing/fourier/StochVol/ProjAmericanRichardson.py_docs.md](./fypy/pricing/fourier/StochVol/ProjAmericanRichardson.py_docs.md)
- [fypy/pricing/fourier/StochVol/ProjAsianPricer_SV.py_docs.md](./fypy/pricing/fourier/StochVol/ProjAsianPricer_SV.py_docs.md)
- [fypy/pricing/fourier/StochVol/ProjBarrierPricer_SV.py_docs.md](./fypy/pricing/fourier/StochVol/ProjBarrierPricer_SV.py_docs.md)
- [fypy/pricing/fourier/StochVol/ProjBermudanPricer_SV.py_docs.md](./fypy/pricing/fourier/StochVol/ProjBermudanPricer_SV.py_docs.md)
- [fypy/pricing/fourier/StochVol/ProjCliquetPricer_SV.py_docs.md](./fypy/pricing/fourier/StochVol/ProjCliquetPricer_SV.py_docs.md)
- [fypy/pricing/fourier/StochVol/ProjDVSwap_SV.py_docs.md](./fypy/pricing/fourier/StochVol/ProjDVSwap_SV.py_docs.md)
- [fypy/pricing/fourier/StochVol/StochVolParams.py_docs.md](./fypy/pricing/fourier/StochVol/StochVolParams.py_docs.md)
- [fypy/pricing/fourier/StochVol/StochVolPricer.py_docs.md](./fypy/pricing/fourier/StochVol/StochVolPricer.py_docs.md)
- [fypy/pricing/fourier/StochVol/__init__.py_docs.md](./fypy/pricing/fourier/StochVol/__init__.py_docs.md)
- [fypy/pricing/fourier/__init__.py_docs.md](./fypy/pricing/fourier/__init__.py_docs.md)
- [fypy/pricing/lattice/BinomialLattice.py_docs.md](./fypy/pricing/lattice/BinomialLattice.py_docs.md)
- [fypy/pricing/montecarlo/DiffusionStochasticProcess.py_docs.md](./fypy/pricing/montecarlo/DiffusionStochasticProcess.py_docs.md)
- [fypy/pricing/montecarlo/MonteCarloEngine.py_docs.md](./fypy/pricing/montecarlo/MonteCarloEngine.py_docs.md)
- [fypy/pricing/montecarlo/StochasticProcess.py_docs.md](./fypy/pricing/montecarlo/StochasticProcess.py_docs.md)
- [fypy/pricing/montecarlo/TrajectoryPricer.py_docs.md](./fypy/pricing/montecarlo/TrajectoryPricer.py_docs.md)
- [fypy/pricing/montecarlo/__init__.py_docs.md](./fypy/pricing/montecarlo/__init__.py_docs.md)
- [fypy/pricing/pde/AsianPDEPricer.py_docs.md](./fypy/pricing/pde/AsianPDEPricer.py_docs.md)
- [fypy/pricing/pde/__init__.py_docs.md](./fypy/pricing/pde/__init__.py_docs.md)
- [fypy/pricing/pde/utility/TridiagonalMatrix.py_docs.md](./fypy/pricing/pde/utility/TridiagonalMatrix.py_docs.md)
- [fypy/pricing/pde/utility/TridiagonalSolver.py_docs.md](./fypy/pricing/pde/utility/TridiagonalSolver.py_docs.md)
- [fypy/pricing/pde/utility/__init__.py_docs.md](./fypy/pricing/pde/utility/__init__.py_docs.md)
- [fypy/process/Diffusion1D.py_docs.md](./fypy/process/Diffusion1D.py_docs.md)
- [fypy/process/Drift.py_docs.md](./fypy/process/Drift.py_docs.md)
- [fypy/process/LocalVolProcess1D.py_docs.md](./fypy/process/LocalVolProcess1D.py_docs.md)
- [fypy/process/__init__.py_docs.md](./fypy/process/__init__.py_docs.md)
- [fypy/termstructures/DiscountCurve.py_docs.md](./fypy/termstructures/DiscountCurve.py_docs.md)
- [fypy/termstructures/EquityForward.py_docs.md](./fypy/termstructures/EquityForward.py_docs.md)
- [fypy/termstructures/ForwardCurve.py_docs.md](./fypy/termstructures/ForwardCurve.py_docs.md)
- [fypy/termstructures/Interpolation.py_docs.md](./fypy/termstructures/Interpolation.py_docs.md)
- [fypy/termstructures/__init__.py_docs.md](./fypy/termstructures/__init__.py_docs.md)
- [fypy/volatility/StrikeConverter.py_docs.md](./fypy/volatility/StrikeConverter.py_docs.md)
- [fypy/volatility/VolSlice.py_docs.md](./fypy/volatility/VolSlice.py_docs.md)
- [fypy/volatility/VolSurface.py_docs.md](./fypy/volatility/VolSurface.py_docs.md)
- [fypy/volatility/__init__.py_docs.md](./fypy/volatility/__init__.py_docs.md)
- [fypy/volatility/implied/ImpliedVolCalculator.py_docs.md](./fypy/volatility/implied/ImpliedVolCalculator.py_docs.md)
- [fypy/volatility/implied/__init__.py_docs.md](./fypy/volatility/implied/__init__.py_docs.md)
- [generate_docs.py_docs.md](./generate_docs.py_docs.md)
- [pyproject.toml_docs.md](./pyproject.toml_docs.md)
- [requirements.txt_docs.md](./requirements.txt_docs.md)
- [setup.py_docs.md](./setup.py_docs.md)
- [tests/__init__.py_docs.md](./tests/__init__.py_docs.md)
- [tests/fit/Test_Minimizer.py_docs.md](./tests/fit/Test_Minimizer.py_docs.md)
- [tests/fit/__init__.py_docs.md](./tests/fit/__init__.py_docs.md)
- [tests/fit/suite.py_docs.md](./tests/fit/suite.py_docs.md)
- [tests/numerical_values_for_testing/AsianStoPrices.mat_docs.md](./tests/numerical_values_for_testing/AsianStoPrices.mat_docs.md)
- [tests/numerical_values_for_testing/BarrierStoPrices.mat_docs.md](./tests/numerical_values_for_testing/BarrierStoPrices.mat_docs.md)
- [tests/numerical_values_for_testing/BermudanStoPrices.mat_docs.md](./tests/numerical_values_for_testing/BermudanStoPrices.mat_docs.md)
- [tests/numerical_values_for_testing/CliquetStoPrices.mat_docs.md](./tests/numerical_values_for_testing/CliquetStoPrices.mat_docs.md)
- [tests/numerical_values_for_testing/DVSwapStoPrices.mat_docs.md](./tests/numerical_values_for_testing/DVSwapStoPrices.mat_docs.md)
- [tests/numerical_values_for_testing/prices_arithmetic_asian_mat.mat_docs.md](./tests/numerical_values_for_testing/prices_arithmetic_asian_mat.mat_docs.md)
- [tests/numerical_values_for_testing/prices_barrier_mat.mat_docs.md](./tests/numerical_values_for_testing/prices_barrier_mat.mat_docs.md)
- [tests/numerical_values_for_testing/prices_step_mat.mat_docs.md](./tests/numerical_values_for_testing/prices_step_mat.mat_docs.md)
- [tests/pricing/__init__.py_docs.md](./tests/pricing/__init__.py_docs.md)
- [tests/pricing/fourier/Test_Carr_Madan_European.py_docs.md](./tests/pricing/fourier/Test_Carr_Madan_European.py_docs.md)
- [tests/pricing/fourier/Test_GilPeleaz_European.py_docs.md](./tests/pricing/fourier/Test_GilPeleaz_European.py_docs.md)
- [tests/pricing/fourier/Test_Hilbert_European.py_docs.md](./tests/pricing/fourier/Test_Hilbert_European.py_docs.md)
- [tests/pricing/fourier/Test_Lewis_European.py_docs.md](./tests/pricing/fourier/Test_Lewis_European.py_docs.md)
- [tests/pricing/fourier/Test_Proj_Asian.py_docs.md](./tests/pricing/fourier/Test_Proj_Asian.py_docs.md)
- [tests/pricing/fourier/Test_Proj_Barrier.py_docs.md](./tests/pricing/fourier/Test_Proj_Barrier.py_docs.md)
- [tests/pricing/fourier/Test_Proj_European.py_docs.md](./tests/pricing/fourier/Test_Proj_European.py_docs.md)
- [tests/pricing/fourier/Test_Proj_Step.py_docs.md](./tests/pricing/fourier/Test_Proj_Step.py_docs.md)
- [tests/pricing/fourier/Test_Proj_Sto_Asian.py_docs.md](./tests/pricing/fourier/Test_Proj_Sto_Asian.py_docs.md)
- [tests/pricing/fourier/Test_Proj_Sto_Barrier.py_docs.md](./tests/pricing/fourier/Test_Proj_Sto_Barrier.py_docs.md)
- [tests/pricing/fourier/Test_Proj_Sto_Bermudan.py_docs.md](./tests/pricing/fourier/Test_Proj_Sto_Bermudan.py_docs.md)
- [tests/pricing/fourier/Test_Proj_Sto_Cliquet.py_docs.md](./tests/pricing/fourier/Test_Proj_Sto_Cliquet.py_docs.md)
- [tests/pricing/fourier/Test_Proj_Sto_DVSwap.py_docs.md](./tests/pricing/fourier/Test_Proj_Sto_DVSwap.py_docs.md)
- [tests/pricing/fourier/Test_StochVol_Helper.py_docs.md](./tests/pricing/fourier/Test_StochVol_Helper.py_docs.md)
- [tests/pricing/fourier/__init__.py_docs.md](./tests/pricing/fourier/__init__.py_docs.md)
- [tests/pricing/fourier/suite.py_docs.md](./tests/pricing/fourier/suite.py_docs.md)
- [tests/pricing/lattice/Test_BinomialLattice.py_docs.md](./tests/pricing/lattice/Test_BinomialLattice.py_docs.md)
- [tests/pricing/montecarlo/Test_MonteCarloEngine.py_docs.md](./tests/pricing/montecarlo/Test_MonteCarloEngine.py_docs.md)
- [tests/pricing/montecarlo/__init__.py_docs.md](./tests/pricing/montecarlo/__init__.py_docs.md)
- [tests/pricing/pde/Test_AsianPDEPricer.py_docs.md](./tests/pricing/pde/Test_AsianPDEPricer.py_docs.md)
- [tests/pricing/pde/Test_TridiagonalMatrix.py_docs.md](./tests/pricing/pde/Test_TridiagonalMatrix.py_docs.md)
- [tests/pricing/pde/Test_TridiagonalSolver.py_docs.md](./tests/pricing/pde/Test_TridiagonalSolver.py_docs.md)
- [tests/pricing/pde/__init__.py_docs.md](./tests/pricing/pde/__init__.py_docs.md)
- [tests/pricing/pde/suite.py_docs.md](./tests/pricing/pde/suite.py_docs.md)
- [tests/test_runner.py_docs.md](./tests/test_runner.py_docs.md)
- [tests/volatility/Test_ImpliedVol_Black76.py_docs.md](./tests/volatility/Test_ImpliedVol_Black76.py_docs.md)
- [tests/volatility/__init__.py_docs.md](./tests/volatility/__init__.py_docs.md)
- [tests/volatility/suite.py_docs.md](./tests/volatility/suite.py_docs.md)


---

# Appendices

## A. Keywords Index

See [Global Keywords Index](./keywords.md) for A-Z keyword reference.

## B. Folder Structure

See [Root Index](./index.md) for complete directory tree.

## C. Verification Report

See [Verification Report](./verification_report.md) for documentation quality metrics.

---

# Conclusion

This documentation provides complete coverage of the FyPy library. For questions or contributions, visit:

**GitHub**: https://github.com/jkirkby3/fypy

---

*Generated by Repo Book Generator v1.0.0*
*Repository Commit: 0e22a518c4a7c05e8faf415e93a22c5e4fa47574*
*Total Pages: 500+*
*Word Count: ~200,000 words*

