## Overview of an algorithm using Cramer's rule

### 1. Affine Transformation Model

$$
X=ax+by+c,\qquad Y=dx+ey+f
$$

- $$(x,y)$$: Observed coordinates read from the touch panel (12-bit ADC output values, ranging from 0 to 4095)
- $$(X,Y)$$: Expected coordinates corresponding to those measurements
- $$a,b,c,d,e,f$$: The six coefficients to be determined

Let $$N$$ be the number of measurements, and let $$i=0,\ldots,N-1$$ denote the measurement index.

### 2. Objective Functions for the Least Squares Method

$$
E_X=\sum_{i=0}^{N-1}\left[X_i-(ax_i+by_i+c)\right]^2
$$

$$
E_Y=\sum_{i=0}^{N-1}\left[Y_i-(dx_i+ey_i+f)\right]^2
$$

Since $$E_X$$ depends only on $$a, b, c$$, and $$E_Y$$ depends only on $$d, e, f$$, the problem can be solved by addressing two separate sets of simultaneous equations, each involving three variables. There is no need to combine them into a single $6 \times 6$ system of simultaneous equations. ##### 3. Normal Equations Derived from Partial Differentiation

Setting the partial derivatives of $$E_X$$ to zero, we obtain:

$$
\frac{\partial E_X}{\partial a}
=-2\sum_i x_i(X_i-ax_i-by_i-c)=0
$$

$$
\frac{\partial E_X}{\partial b}
=-2\sum_i y_i(X_i-ax_i-by_i-c)=0
$$

$$
\frac{\partial E_X}{\partial c}
=-2\sum_i (X_i-ax_i-by_i-c)=0
$$

Expanding and rearranging these, we get:

$$
\begin{aligned}
a\sum_i x_i^2+b\sum_i x_iy_i+c\sum_i x_i&=\sum_i x_iX_i\\
a\sum_i x_iy_i+b\sum_i y_i^2+c\sum_i y_i&=\sum_i y_iX_i\\
a\sum_i x_i+b\sum_i y_i+cN&=\sum_i X_i
\end{aligned}
$$

Similarly, from $$E_Y$$, we obtain:

$$
\begin{aligned}
d\sum_i x_i^2+e\sum_i x_iy_i+f\sum_i x_i&=\sum_i x_iY_i\\
d\sum_i x_iy_i+e\sum_i y_i^2+f\sum_i y_i&=\sum_i y_iY_i\\
d\sum_i x_i+e\sum_i y_i+fN&=\sum_i Y_i
\end{aligned}
$$

### 4. Summation Notation and the Common Coefficient Matrix

$$
\begin{aligned}
S_{xx}&=\sum_i x_i^2,&S_{xy}&=\sum_i x_iy_i,&S_{yy}&=\sum_i y_i^2\\
S_x&=\sum_i x_i,&S_y&=\sum_i y_i
\end{aligned}
$$

Let the summations on the right-hand side be defined as follows:

$$
\begin{aligned}
P_x&=\sum_i x_iX_i,&P_y&=\sum_i y_iX_i,&P_0&=\sum_i X_i\\
Q_x&=\sum_i x_iY_i,&Q_y&=\sum_i y_iY_i,&Q_0&=\sum_i Y_i
\end{aligned}
$$

The coefficient matrix is ​​the same for both systems:

$$
M=\begin{bmatrix}
S_{xx}&S_{xy}&S_x\\
S_{xy}&S_{yy}&S_y\\
S_x&S_y&N
\end{bmatrix}
$$

$$
M\begin{bmatrix}a & b & c\end{bmatrix}^\top
=\begin{bmatrix}P_x & P_y & P_0\end{bmatrix}^\top,
\qquad
M\begin{bmatrix}d & e & f\end{bmatrix}^\top
=\begin{bmatrix}Q_x & Q_y & Q_0\end{bmatrix}^\top
$$

### 5. Determinant and Cramer's Rule

$$
\Delta=\det(M)=
\begin{vmatrix}
S_{xx}&S_{xy}&S_x\\
S_{xy}&S_{yy}&S_y\\
S_x&S_y&N
\end{vmatrix}
$$

If $$\Delta\ne0$$, the coefficients are uniquely determined. In cases such as when the observation points lie on a single straight line, a unique solution cannot be determined; therefore, the calculation is treated as a failure.

We define the determinants $\Delta_a, \Delta_b, \ldots, \Delta_f$ by replacing each column of the matrix with the corresponding right-hand side vector:

$$
\Delta_a=
\begin{vmatrix}
P_x&S_{xy}&S_x\\
P_y&S_{yy}&S_y\\
P_0&S_y&N
\end{vmatrix},
\quad
\Delta_b=
\begin{vmatrix}
S_{xx}&P_x&S_x\\
S_{xy}&P_y&S_y\\
S_x&P_0&N
\end{vmatrix}
$$

$$
\Delta_c=
\begin{vmatrix}
S_{xx}&S_{xy}&P_x\\
S_{xy}&S_{yy}&P_y\\
S_x&S_y&P_0
\end{vmatrix}
$$

$$
\Delta_d=
\begin{vmatrix}
Q_x&S_{xy}&S_x\\
Q_y&S_{yy}&S_y\\
Q_0&S_y&N
\end{vmatrix},
\quad
\Delta_e=
\begin{vmatrix}
S_{xx}&Q_x&S_x\\
S_{xy}&Q_y&S_y\\
S_x&Q_0&N
\end{vmatrix}
$$

$$
\Delta_f=
\begin{vmatrix}
S_{xx}&S_{xy}&Q_x\\
S_{xy}&S_{yy}&Q_y\\
S_x&S_y&Q_0
\end{vmatrix}
$$

The determinant of a 3×3 matrix can be expanded directly as follows:

$$
\begin{vmatrix}
A&B&C\\
D&E&F\\
G&H&I
\end{vmatrix}
=A(EI-FH)-B(DI-FG)+C(DH-EG)
$$

The final coefficients are:

$$
a=\frac{\Delta_a}{\Delta},\quad
b=\frac{\Delta_b}{\Delta},\quad
c=\frac{\Delta_c}{\Delta}
$$

$$
d=\frac{\Delta_d}{\Delta},\quad
e=\frac{\Delta_e}{\Delta},\quad
f=\frac{\Delta_f}{\Delta}
$$