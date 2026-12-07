# derivatives-pricing-python

Python code from my MS in Mathematical Finance (computational finance track) at UNC Charlotte. Most of it prices derivatives numerically, starting from closed-form Black-Scholes and moving through Monte Carlo, Fourier methods and finite differences.

## MATH 6204: Numerical Methods for Financial Derivatives

Each assignment folder has the problem set (PDF), the code, and a screenshot of the console output.

| Folder | Topic |
|---|---|
| hw1_black_scholes | Black-Scholes pricing |
| hw2_brownian_motion | Simulating Brownian motion paths |
| hw3_monte_carlo | Monte Carlo option pricing |
| hw4_monte_carlo_american_options | Monte Carlo for American options |
| hw5_monte_carlo_regression | Monte Carlo with regression |
| hw6_fourier_transform | Fourier transform pricing |
| hw7_fourier_transform_fft | Pricing with the FFT |
| hw8_eigen_values | Eigenvalue computations |
| hw9_thomas_algorithm | Thomas algorithm for tridiagonal systems |
| hw10_sor_algorithm | Successive over-relaxation (SOR) |

`Project_Finite_Difference_Methods` pulls these together. It has finite-difference schemes (`explicit.py`, `fdm.py`), tridiagonal and iterative solvers (`thomas.py`, `sor.py`, `psor.py`), the Brennan-Schwartz method for American options (`brennan.py`), and Monte Carlo pricers for European and American options to check the grid results against. The write-up is in `summary.pdf`.

## FIN 6212: Advanced Derivatives

`Project_Pricing_Barrier_Options` prices an up-and-out call option by Monte Carlo simulation. The pricer is in `up_and_out_call_option.py`, and `main.ipynb` walks through it. The project report and slides are in the same folder.

## Running the code

The scripts use NumPy and SciPy. To run an assignment, go into its folder and run `main.py`, or the single `.py` file if there's no `main.py`:

    cd MATH6204_Numerical_Methods_for_Financial_Derivatives/Assignments/hw3_monte_carlo
    python main.py
