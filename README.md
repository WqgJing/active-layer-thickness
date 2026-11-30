# active-layer-thickness

MATLAB functions for the thaw (or freeze) front depth X(t) in permafrost soil, from the one-dimensional Stefan problem with a time-varying boundary condition. The front position is found at each time step from the integral equation for heat conduction, with a fixed-point iteration.

| file | boundary condition |
|---|---|
| `ALT_Ts.m` | surface temperature series `Ts` |
| `ALT_G.m` | ground heat flux series `Q_0` |

Both functions take the soil thermal conductivity `k`, bulk density `rho_s`, specific heat `C_s`, ice content `theta_i`, ice density `rho_i`, latent heat of fusion `L`, and the time step `dt` (SI units). They return the front depth `X` and the heat flux at the front `Q_X`.

```matlab
[X, Q_X] = ALT_Ts(Ts, k, rho_s, C_s, theta_i, rho_i, L, dt);
```

Reference: Jing, W., Wang, J., Ivanov, V., Sheshukov, A., Zhou, W., & Zhu, M. Prediction of freeze–thaw layer development in permafrost regions from time-varying surface temperature and heat flux. *Geophysical Research Letters*, in revision.
