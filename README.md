# Optimized near-field phase maps

Supporting data for *Sparse Background Sampling for Hologram Optimization*.

Each of the 40 MATLAB files contains one 300 × 300 single-precision matrix, `Phi_opt_rad`. The values are optimized scalar aperture phases in radians, before device encoding. Rows follow +y and columns follow +x. For unit amplitude, the aperture field is `exp(1i * double(Phi_opt_rad))` in MATLAB.

## File names

In `RingE_UP_3L_seed42.mat`, `RingE` identifies the target, `UP` the design, `3L` the square window width, and `seed42` the random initialization.

- `NP` uses no background penalty.
- `UP` and `SP` sample the background at intervals of P and 3P, respectively.

The aperture and image grids have pitch P = 774.225774 nm. The image width is L = 300P. The wavelength is 1550 nm and the propagation distance is 800 µm.

## Files used in the paper

- `RingE_main/` (15 maps) contains the main ring-and-E results. Figure 3(a) uses seed 42 for NP, UP at 3L, and SP at 3L. Figure 3(b) averages these designs over seeds 42, 43, and 44.
- `RingE_matched/` (12 maps) and `Emblem/` (13 maps) contain the 12 UP–SP pairs with matched background boundaries in Figure 3(c).
- Figure 1(b) uses `Emblem_NP_seed42.mat` and `Emblem_UP_3L_seed42.mat`. The latter also appears in Figure 3(c) and is stored once.
