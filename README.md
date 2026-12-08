# New [M@TE](https://mate.science/)! model: 
 _we have provided a summary of your model as a starting point for the README, feel free to edit_
## Section 1: Summary of your model   

**Model Submitter:**  

Ben Kay ([0000-0002-9738-7277](https://orcid.org/0000-0002-9738-7277))

**Model Creator(s):**  

- Ben Kay ([0000-0002-9738-7277](https://orcid.org/0000-0002-9738-7277))  
- Graham Heinson ([0000-0001-7106-0789](https://orcid.org/0000-0001-7106-0789))  
- Ying Liu ([0000-0002-4159-5755](https://orcid.org/0000-0002-4159-5755))  
- Goran Boren ([0000-0002-7743-7812](https://orcid.org/0000-0002-7743-7812))  
  
**Model slug:**  

`Kay-2022-VulcanTear` 

(this will be the name of the model repository when created) 

**Model name:**  

_Vulcan 2022 magnetotelluric survey, South Australia: 3D electrical resistivity 'tear' model_  

**License:**  

[Creative Commons Attribution 4.0 International]( https://creativecommons.org/licenses/by/4.0/legalcode.txt)

**Model Category:**  

- inverse model   
  
**Model Status:**  

- completed   
  
**Associated Publication title:**  

_[Magnetotelluric imaging of an iron-oxide copper gold (IOCG) deposit under thick cover](https://doi.org/10.1080/08123985.2024.2378132)_ 

**Short description:**  

This model shows how well the ground conducts electricity beneath the Vulcan iron-oxide copper-gold (IOCG) prospect, about 30 km north-east of Olympic Dam, South Australia. It was made from magnetotelluric measurements at 100 sites on a 1 km grid. Drill holes show the conductive sedimentary cover ends about 880 m down, so the model was allowed to change sharply at that depth instead of blending cover into basement. That step is an input, not a result. It is the "tear" model of Kay et al. (2024); the "smooth" model is its companion.

**Abstract:**  

A three-dimensional electrical resistivity model of the Vulcan iron-oxide copper-gold (IOCG) prospect, about 30 km north-east of Olympic Dam, South Australia, from inversion of broadband magnetotelluric (MT) impedances at 100 sites on a 1 km grid. The inversion used the CGG RLM-3D code, starting from a uniform 100 ohm.m half-space. Vertical smoothing is switched off ("torn") across one horizontal surface about 880 m below the model top, at the base of the conductive sedimentary cover as known from drill holes, so the model can step sharply from cover to basement. It is the "tear" model of Kay et al. (2024). The companion "smooth" model is Model 1 (10.25914/arwp-q219). The record holds the model, the data, settings and tear it was computed from, and its responses and misfit. The inversion code is commercial and not included.

**Scientific Keywords:**  

- magnetotelluric   
- electrical resistivity   
- IOCG   
- Gawler Craton   
  
**Software & algorithm keywords (model-wide):**  

- RLM-3D   
- Geotools   
- magnetotelluric inversion   
- 3D inversion   
- regularised inversion   
- tear surface   
- structural constraint   
- full impedance tensor   
- galvanic distortion correction   
  
**Funder(s):**  
- AuScope (https://ror.org/04s1m4564)  
- GSSA (https://ror.org/0121cjp70)  
- Fortescue (https://ror.org/04ry64d12)  
  
## Section 2: your model code, output data  

**No embargo on model contents requested** 

**Include model code:**   

True 

**Model links:**   

https://doi.org/10.25914/htcq-3537

**Model code notes:**   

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

**Include model output data:**   

True 

**Model output data notes:**   

Outputs are in outputs/:
- model/: the final resistivity model in ohm.m (0.8 to 1894; air cells are 1e10). The full model with padding cells, for computing, is in .out (native WinGLink / RLM-3D) and .msh + .mod (UBC). A trimmed copy for viewing only is in _trimmed.vtk and _trimmed.xyzv: 21.1 x 21.1 km, to 20.4 km below the model top.
= responses/: predicted impedances with and without the distortion matrices, and the matrices themselves.
- misfit/: nRMS by iteration, site, frequency and component.
- figures/: depth slices, sections, and nRMS against iteration.

Positions are UTM zone 53 south, WGS84. The mesh is not rotated and the model top is at +125 m. 

## Section 3: software framework and compute details   
### Software framework 1

**Software Framework DOI/URL:**  

Found software: _[Unnamed software](#software-1)_ 

**Software framework authors:**  
  
## Section 4: web material (for mate.science)   
**Landing page image:**  

Filename: [graphics/Vulcan_CrossSections_MATE.png](https://github.com/user-attachments/assets/b9770c32-3614-480d-8dd5-c0083cce61b7)  
Caption: Comparison of smooth and tear-constrained 3D resistivity models showing improved resolution of basement structures and strong spatial agreement with gravity and drillhole constraints, highlighting a conductive pathway linked to the mineral system.  
  
**Animation:**  

Filename: [None]()  
  
**Graphic abstract:**  

Filename: [graphics/Vulcan_3D_perspective_tear_model.png](https://github.com/user-attachments/assets/4acaa440-a478-4384-b9c0-7361435ceda2)  
Caption: 3D perspective views of the tear resistivity model, highlighting differences in basement structure. Clipped resistivity values (30–60 Ωm) emphasise the vertical conductive feature and haematite breccia zone; the tear model resolves structure at the top of basement consistent with drillhole and gravity constraints.  
  
**Model setup figure:**  

Filename: [graphics/Model_Setup.png](https://github.com/user-attachments/assets/b5591d51-2d35-42e0-afd9-9fc41d009d8e)  
Caption: Inversion mesh used for 3D MT modelling, including padding cells and a structural “tear” boundary at the base of the sedimentary cover. MT site locations are shown as black triangles; drillhole logs provide constraints on the tear depth. Mesh projection UTM Zone 54S.  
  
