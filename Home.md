# Welcome to the xCaMEAr wiki!
## 1. Calcium 
Every transient contains:
### Transient time 
Time(s) from the first minimum `lmin` to the next minimum `rmin` of the transient. 
### Time to peak
Time(s) from the first minimum `lmin` of the transient to the maximum `_maxabs` of the transient.
### Rise 
Parameters calculated from the fitting of the 2° polynomial function to the ascending part of the curve.<br /> 
function: `ax²+bx+c`<br /> 
software output: `(a;b;c)` <br /> 
`a` --> steepness of the polynome <br />
`b` --> lean of the polynome <br />
`c` --> displacement along y axis <br />
### Rise fit quality
r² value from the fitting rise function.
### Decay
tau (s⁻) calculated from the fitting of the exponential decay function to the descending part of the curve.<br /> 
### Decay fit quality
r² value from the fitting decay function.

### Ascending slope
Linear slope calculated between 20% of the rise `lmin20` and absolute maximum of the transient `_maxabs`.
### Descending slope
Linear slope calculated between 90% of the decay `rmax90` and 20% of decay `rmin20`.
### Time at half maximum
Time(s) calculated between 50% of the rise `lmid50` and 50% of the decay `rmid50`.
### Rise time
Time(s) calculated between absolute maximum of the transient `_maxabs` and 20% of the rise `lmin20`.
### Decay time
Time(s) calculated between absolute maximum of the transient `_maxabs` and 20% of decay `rmin20`.
### RT50
Time(s) calculated between 90% of the decay `rmax90` and 50% of the decay `rmid50`.
### Peak frequency
Frequency of peaks per second.
### Peak irregularity
Standard deviation of frequency.
## 2. Field potential
### Baseline
Index of the baseline reading at 20% of the rise.
### FPmin
Index of the corresponding minimum.
### Rise time
Time(s) from baseline to FPmin.













