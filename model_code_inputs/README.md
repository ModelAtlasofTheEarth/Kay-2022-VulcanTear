# Model Code & Inputs

## Notes:
The inversion was run with CGG RLM-3D (build of July 2022) from Geotools 3.1.0. The code is commercial and not included, so reproducing the model needs a licence.

All inputs are in inputs/:
- EDI_input/: impedances for the 100 sites, as given to the inversion.
- EDI_used/ holds the same data with the error floors applied.
- sites.csv: site positions (UTM zone 53 south, metres).
- freq.dat: the 20 frequencies, 178 to 0.0032 Hz.
- Model_02_Default_start.out: start model, uniform 100 ohm.m, on the 67 x 67 x 164 mesh.
- Dataset.tear: the tear, as flagged cells in layer 69 (840 to 881 m below the model top).
- Job_RLM3DMT_1_parameters.txt: every inversion setting.

To reproduce: load the start model, the EDI_input impedances and the tear file, apply the settings in the parameters file, and run 50 iterations. Key settings are full impedance tensor with no tipper, error floors of 5 % on Zxx and Zyy and 2 % on Zxy and Zyx, a real 2 x 2 distortion matrix solved at each site, and resistivity bounds of 0.5 to 5000 ohm.m. The published run ended at nRMS 1.08.