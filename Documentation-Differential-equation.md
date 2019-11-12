# Simplified Situation.
This model uses a constant amount of nutrients like nitrogen.

## Dimensions
The current used dimensions are:

| quantity | symbol  |unit|
| ------------- | ------------- |-------------|
| Phytoplankton  | P(t)  |mmol/m^2|
| Herbivore  | H(t)  |mmol/m^2|

## Constants 

| constant | symbol  | unit| value |
| ------------- | ------------- |-------------|-------------|
| Grazing threshold | P_0  | mM m^(-3) | 1.0 |
| Maximum grazing rate | c  | d^(-1) | 1.0 |
| Grazing efficiency | f  | - | 0.5 |
| Loss to carnivores| g  | d^(-1) | 0.07 |
| Low ligth photosynthetic slope| α  | (ly)^(-1) | 0.04 |
| Light attenuation by water| k  | m^(-1) | 0.10 |

## Differential equation
The differential equation is currently 2 dimentional

### linear part 

### growfactor  α(t) 

### transferfactor
***
Test equation \
[f1]: http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{d}{dt}\begin{bmatrix}P\\ H\end{bmatrix}=\bar{f}(\bar{w},t)

![f1]