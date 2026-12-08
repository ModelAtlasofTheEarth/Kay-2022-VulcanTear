### submitter ORCID (or name)

0000-0002-9738-7277

### slug

Kay-2022-VulcanTear

### license

CC-BY-4.0

### alternative license URL

_No response_

### description

```text
This model shows how well the ground conducts electricity beneath the Vulcan iron-oxide copper-gold (IOCG) prospect, about 30 km north-east of Olympic Dam, South Australia. It was made from magnetotelluric measurements at 100 sites on a 1 km grid. Drill holes show the conductive sedimentary cover ends about 880 m down, so the model was allowed to change sharply at that depth instead of blending cover into basement. That step is an input, not a result. It is the "tear" model of Kay et al. (2024); the "smooth" model is its companion.
```

### model category

inverse model

### model status

completed

### publication DOI

10.1080/08123985.2024.2378132

### title

Vulcan 2022 magnetotelluric survey, South Australia: tear 3D electrical resistivity model

### contributing authors

```text
0000-0002-9738-7277
0000-0001-7106-0789
0000-0002-4159-5755
0000-0002-7743-7812
```

### abstract

```text
A three-dimensional electrical resistivity model of the Vulcan iron-oxide copper-gold (IOCG) prospect, about 30 km north-east of Olympic Dam, South Australia, from inversion of broadband magnetotelluric (MT) impedances at 100 sites on a 1 km grid. The inversion used the CGG RLM-3D code, starting from a uniform 100 ohm.m half-space. Vertical smoothing is switched off ("torn") across one horizontal surface about 880 m below the model top, at the base of the conductive sedimentary cover as known from drill holes, so the model can step sharply from cover to basement. It is the "tear" model of Kay et al. (2024). The companion "smooth" model is Model 1 (10.25914/arwp-q219). The record holds the model, the data, settings and tear it was computed from, and its responses and misfit. The inversion code is commercial and not included.
```

### scientific keywords

magnetotelluric, electrical resistivity, IOCG, Gawler Craton

### funder

```text
https://ror.org/04s1m4564
https://ror.org/0121cjp70, RD02-260
https://ror.org/04ry64d12, RD02-260
```

### model links

```text
https://doi.org/10.25914/htcq-3537
```

### include model inputs?

- [x] yes

### model input usage, a.k.a reproducibility

```text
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
```

### include model output?

- [x] yes

### model output notes

```text
Outputs are in outputs/:
- model/: the final resistivity model in ohm.m (0.8 to 1894; air cells are 1e10). The full model with padding cells, for computing, is in .out (native WinGLink / RLM-3D) and .msh + .mod (UBC). A trimmed copy for viewing only is in _trimmed.vtk and _trimmed.xyzv: 21.1 x 21.1 km, to 20.4 km below the model top.
= responses/: predicted impedances with and without the distortion matrices, and the matrices themselves.
- misfit/: nRMS by iteration, site, frequency and component.
- figures/: depth slices, sections, and nRMS against iteration.

Positions are UTM zone 53 south, WGS84. The mesh is not rotated and the model top is at +125 m.
```

### model output size

90 Mb

### model embargo?

_No response_

### software DOI/URI

```text

```

### software name (e.g. Underworld, ASPECT, Badlands, OpenFOAM)

```text
RLM-3D
```

### software authors

```text
CGG (now Viridien)
```

### software source repository

```text

```

### software version used.

```text
build of July 2022
```

### software & algorithm keywords

```text
RLM-3D, Geotools, magnetotelluric inversion, 3D inversion, regularised inversion, tear surface, structural constraint, full impedance tensor, galvanic distortion correction
```

### computer URI/DOI

_No response_

### add landing page image

<img width="3457" height="2406" alt="Vulcan_CrossSections_MATE" src="https://github.com/user-attachments/assets/b9770c32-3614-480d-8dd5-c0083cce61b7" />
Comparison of smooth and tear-constrained 3D resistivity models showing improved resolution of basement structures and strong spatial agreement with gravity and drillhole constraints, highlighting a conductive pathway linked to the mineral system.

### add an animation

_No response_

### add a graphic abstract figure

<img width="2725" height="2454" alt="Vulcan_3D_perspective_tear_model" src="https://github.com/user-attachments/assets/4acaa440-a478-4384-b9c0-7361435ceda2" />
3D perspective views of the tear resistivity model, highlighting differences in basement structure. Clipped resistivity values (30–60 Ωm) emphasise the vertical conductive feature and haematite breccia zone; the tear model resolves structure at the top of basement consistent with drillhole and gravity constraints.

### add a model setup figure

<img width="1814" height="508" alt="Model_Setup" src="https://github.com/user-attachments/assets/b5591d51-2d35-42e0-afd9-9fc41d009d8e" />
Inversion mesh used for 3D MT modelling, including padding cells and a structural “tear” boundary at the base of the sedimentary cover. MT site locations are shown as black triangles; drillhole logs provide constraints on the tear depth. Mesh projection UTM Zone 54S.