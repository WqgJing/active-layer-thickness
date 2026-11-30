# active-layer-thickness

MATLAB functions for the depth of the thaw (or freeze) front in permafrost, from the 1-D Stefan problem with a boundary condition that changes in time.

- `ALT_Ts.m` takes a surface temperature series.
- `ALT_G.m` takes a ground heat flux series.

Other inputs are the thermal conductivity `k`, bulk density `rho_s`, specific heat `C_s`, ice content `theta_i`, ice density `rho_i`, latent heat `L` and the time step `dt`, all in SI units. Both return the front depth `X` and the heat flux at the front `Q_X`.

    [X, Q_X] = ALT_Ts(Ts, k, rho_s, C_s, theta_i, rho_i, L, dt);

Paper: Jing et al., Prediction of freeze-thaw layer development in permafrost regions from time-varying surface temperature and heat flux, Geophysical Research Letters (in revision).
