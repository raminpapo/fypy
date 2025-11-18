# Documentation: tests/pricing/fourier/Test_Lewis_European.py

## File Metadata
- **File Path**: `./tests/pricing/fourier/Test_Lewis_European.py`
- **File Name**: `Test_Lewis_European.py`
- **File Type**: Python
- **Lines of Code**: 88
- **File Size**: 3427 bytes
- **Last Modified**: See git history

## Original Source

```python
import unittest

from fypy.model.levy import VarianceGamma, NIG, CMGY, KouJD
from fypy.model.levy.MertonJD import MertonJD
from fypy.pricing.fourier.LewisEuropeanPricer import LewisEuropeanPricer
from fypy.model.levy.BlackScholes import *
from fypy.termstructures.DiscountCurve import DiscountCurve_ConstRate
from fypy.termstructures.EquityForward import EquityForward
from fypy.pricing.analytical.black_scholes import black76_price


class Test_Lewis_European(unittest.TestCase):
    def test_price_black_scholes(self):
        S0 = 100
        r = 0.03
        q = 0.01
        T = 1
        sigma = 0.2

        disc_curve = DiscountCurve_ConstRate(rate=r)
        div_disc = DiscountCurve_ConstRate(rate=q)
        fwd = EquityForward(S0=S0, discount=disc_curve, divDiscount=div_disc)
        model = BlackScholes(sigma=sigma, forwardCurve=fwd, discountCurve=disc_curve)
        pricer = LewisEuropeanPricer(model=model, N=2 ** 8)

        for is_call in [True, False]:
            for K in [S0 - 10, S0, S0 + 10]:
                price = pricer.price(T=T, K=K, is_call=is_call)
                true_price = black76_price(F=fwd(T), K=K, is_call=is_call, vol=sigma, disc=disc_curve(T), T=T)
                self.assertAlmostEqual(price, true_price, 13)

        # pres = pricer.price_strikes(T=T, K=np.array([S0-10, S0, S0+10]), is_calls=np.array([True, False, True]))

    def test_levy_models(self):
        S0 = 100
        r = 0.05
        q = 0.01
        T = 1

        disc_curve = DiscountCurve_ConstRate(rate=r)
        div_disc = DiscountCurve_ConstRate(rate=q)
        fwd = EquityForward(S0=S0, discount=disc_curve, divDiscount=div_disc)

        # 1) Black Scholes
        model = BlackScholes(sigma=0.15, forwardCurve=fwd, discountCurve=disc_curve)
        pricer = LewisEuropeanPricer(model=model, N=2 ** 8)
        price = pricer.price(T=T, K=S0, is_call=True)

        self.assertAlmostEqual(price, 7.94871378854164, 13)

        # 2) Variance Gamma
        model = VarianceGamma(sigma=0.2, theta=0.1, nu=0.85, forwardCurve=fwd, discountCurve=disc_curve)
        pricer = LewisEuropeanPricer(model=model, N=2 ** 8)
        price = pricer.price(T=T, K=S0, is_call=True)

        self.assertAlmostEqual(price, 10.13935062748614, 6)

        # 3) NIG
        model = NIG(alpha=15, beta=-5, delta=0.5, forwardCurve=fwd, discountCurve=disc_curve)
        pricer = LewisEuropeanPricer(model=model, N=2 ** 8)
        price = pricer.price(T=T, K=S0, is_call=True)

        self.assertAlmostEqual(price, 9.63000693130414, 11)

        # 4) MJD
        model = MertonJD(sigma=0.12, lam=0.4, muj=-0.12, sigj=0.18, forwardCurve=fwd, discountCurve=disc_curve)
        pricer = LewisEuropeanPricer(model=model, N=2 ** 8)
        price = pricer.price(T=T, K=S0, is_call=True)

        self.assertAlmostEqual(price, 8.675684635426279, 11)

        # 5) CGMY
        model = CMGY(forwardCurve=fwd, discountCurve=disc_curve)
        pricer = LewisEuropeanPricer(model=model, N=2 ** 10)
        price = pricer.price(T=T, K=S0, is_call=True)
        self.assertAlmostEqual(price, 5.80222163947386, 5)

        # 6) Kou's Jump Diffusion
        model = KouJD(forwardCurve=fwd, discountCurve=disc_curve)
        pricer = LewisEuropeanPricer(model=model, N=2 ** 8)
        price = pricer.price(T=T, K=S0, is_call=True)

        self.assertAlmostEqual(price, 11.92430307601936, 10)


if __name__ == '__main__':
    unittest.main()

```

## High-Level Overview

This Python module is part of the FyPy quantitative finance library located at `tests/pricing/fourier`.

### Purpose
This file contains test cases for validating functionality.

### Key Components
**Classes**: Test_Lewis_European
**Key Imports**: fypy, unittest


## Detailed Analysis


### Classes

- **Test_Lewis_European** (inherits from unittest.TestCase)

### Functions

- **test_price_black_scholes**(self)
- **test_levy_models**(self)

## Related Files

- [fypy.model.levy.BlackScholes](./fypy/model/levy/BlackScholes.py_docs.md)
- [fypy.model.levy.MertonJD](./fypy/model/levy/MertonJD.py_docs.md)
- [fypy.termstructures.DiscountCurve](./fypy/termstructures/DiscountCurve.py_docs.md)
- [fypy.pricing.fourier.LewisEuropeanPricer](./fypy/pricing/fourier/LewisEuropeanPricer.py_docs.md)
- [fypy.model.levy](./fypy/model/levy.py_docs.md)
- [Tested Module: fypy.model.levy](./fypy/model/levy.py_docs.md)
- [Tested Module: fypy.model.levy.MertonJD](./fypy/model/levy/MertonJD.py_docs.md)
- [Tested Module: fypy.pricing.fourier.LewisEuropeanPricer](./fypy/pricing/fourier/LewisEuropeanPricer.py_docs.md)

## Usage Notes

- This is a test file; run it as part of the test suite using `python tests/test_runner.py`.

---
*Generated by Repo Book Generator v1.0.0*
*Repo Commit: 0e22a518c4a7c05e8faf415e93a22c5e4fa47574*
