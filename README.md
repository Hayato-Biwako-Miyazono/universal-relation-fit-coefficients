# Universal-relation fitting coefficients

Fitting coefficients of the equation-of-state-insensitive universal relations among
spin-induced multipole moments and electric/magnetic tidal deformabilities of
neutron stars and quark stars, as presented in

> H. Miyazono, K. Kyutoku, and K. Yagi,
> *Universal Relations among Various Spin-induced Multipole Moments and Tidal Deformabilities of Neutron Stars*,
> arXiv:XXXX.XXXXX

Everything is in a single machine-readable file, `data/fit_coefficients.csv`,
so that the coefficients can be used without transcribing them from the paper.

## Fitting formula

Each relation between two dimensionless quantities `x` and `y` is fitted by

```
ln y = a + b (ln x) + c (ln x)^2 + d (ln x)^3 + e (ln x)^4
```

## Quantities

Eleven dimensionless quantities are used, giving 11 x 10 = 110 ordered pairs `(y, x)`.

| name in CSV  | symbol                | meaning                                            |
|--------------|-----------------------|----------------------------------------------------|
| `lambda2bar` | $\bar\lambda_2$       | dimensionless electric tidal deformability, l = 2  |
| `lambda3bar` | $\bar\lambda_3$       | dimensionless electric tidal deformability, l = 3  |
| `lambda4bar` | $\bar\lambda_4$       | dimensionless electric tidal deformability, l = 4  |
| `sigma2bar`  | $\bar\sigma_2$        | dimensionless magnetic tidal deformability, l = 2  |
| `sigma3bar`  | $\bar\sigma_3$        | dimensionless magnetic tidal deformability, l = 3  |
| `sigma4bar`  | $\bar\sigma_4$        | dimensionless magnetic tidal deformability, l = 4  |
| `M2bar`      | $\bar M_2$            | dimensionless spin-induced mass quadrupole moment  |
| `S3bar`      | $\bar S_3$            | dimensionless spin-induced current octupole moment |
| `M4bar`      | $\bar M_4$            | dimensionless spin-induced mass hexadecapole moment|
| `Ibar`       | $\bar I$              | dimensionless moment of inertia                    |
| `C`          | $C = M_*/R_*$         | stellar compactness                                |

The normalizations are those defined in the paper.

## Equation-of-state groups

Three independent fits are provided for every pair:

| `group` | equations of state                        | stellar models |
|---------|-------------------------------------------|----------------|
| `NS`    | APR4, SLy4, LS220, Shen                   | 151            |
| `QS`    | SQM1, SQM2, SQM3                          | 225            |
| `NS+QS` | all seven above                           | 376            |

The `Gamma_e = 2` polytrope used in some figures of the paper is *not* included in
any of these fits.

Stellar models enter a fit only if all eleven quantities are positive and finite and
if $\bar\lambda_2 \le 3000$, $\bar\lambda_3 \le 10^8$, and $\bar M_4 > 0$.

## Columns of `data/fit_coefficients.csv`

330 rows = 110 ordered pairs x 3 groups.

| column                   | description                                                             |
|--------------------------|-------------------------------------------------------------------------|
| `y`, `x`                 | quantities of the relation `y = y(x)` (names from the table above)      |
| `group`                  | `NS`, `QS`, or `NS+QS`                                                  |
| `a`, `b`, `c`, `d`, `e`  | fitting coefficients of the formula above                               |
| `max_frac_diff_percent`  | maximum fractional difference (%) of the data from the fit (see below)  |
| `x_min`, `x_max`         | range of `x` covered by the fitted stellar models                       |
| `n_points`               | number of stellar models used in the fit                                |
| `y_latex`, `x_latex`     | LaTeX symbols of `y` and `x`                                            |

The maximum fractional difference is

```
max over stellar models of |y_data - y_fit| / y_fit x 100 [%]
```

which is the quantity quoted in the last column of the coefficient table of the paper.

The coefficients are given in full double precision; rounding them to the number of
digits shown in the paper reproduces the printed table exactly. Note that the fits are
polynomials of degree four in `ln x`, so the coefficients should not be truncated to
fewer digits, and the relations should not be extrapolated far outside `[x_min, x_max]`.

## Example

```python
import numpy as np, pandas as pd

df = pd.read_csv("data/fit_coefficients.csv")
r = df[(df.y == "S3bar") & (df.x == "lambda2bar") & (df.group == "NS+QS")].iloc[0]

def S3bar_of_lambda2bar(lam2):
    lx = np.log(lam2)
    return np.exp(r.a + r.b*lx + r.c*lx**2 + r.d*lx**3 + r.e*lx**4)

print(S3bar_of_lambda2bar(500.0))
```

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please cite the paper above
if you use these coefficients.
