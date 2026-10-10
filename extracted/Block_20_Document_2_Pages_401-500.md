# Block 20: Document 2, compilation pages 401–500

## Scope, provenance and verification status

Source: 2.pdf, enterprise reference turn27search1. Compilation page numbers, not journal pagination, define this block. This is an original paraphrased evidence review, not article reproduction. The requested text and captions were retrieved in targeted windows spanning pages 401–500. No PDF binary was available locally, so original-page rendering, visual verification of graphs, image segmentation, graph digitisation and pixel-level equation checks were not performed. Figure descriptions below are based on captions and surrounding text only. Damaged expressions, inconsistent values and missing graph data remain flagged rather than silently repaired.

Continuation from Block 19: SHAO2020 began on compilation page 397 and closes on page 407. XIE2018 on pages 473–489 has the same title, authors, DOI and journal pagination as the record on pages 320–336 in Block 19: it is a repeated article occurrence, not a second independent study. The prior Block 19 Markdown file was inspected locally to verify that identity. All articles in this block close by page 500. The next article begins on page 501 and is outside this block.

Keywords: microstructure; pore; clay; soil; suction; permeability; porosity; void ratio; effective stress; fabric; orientation; mineralogy; hydraulic conductivity; creep; consolidation; SEM; image analysis; electrical resistivity; tortuosity; particle shape; rolling resistance; machine learning; seismic velocity; tunnel stability; supplementary binder.

## Article inventory and evidence classification

| Study key | Compilation pages here | Bibliographic identity | Evidence classification |
|---|---:|---|---|
| SHAO2020 | 401–407 | Science of the Total Environment 716, 137082; DOI 10.1016/j.scitotenv.2020.137082 | Basin-scale land degradation; continuation; contextual, not pore-scale experiments |
| HAN2021 | 408–422 | An analytical model for face stability of tunnels traversing the fault fracture zone with high hydraulic pressure; Computers and Geotechnics 140, 104467; DOI 10.1016/j.compgeo.2021.104467 | Analytical/FEM hydro-mechanical modelling |
| WANG2023 | 423–437 | A Rock Mass Strength Prediction Method Integrating Wave Velocity and Operational Parameters Based on the Bayesian Optimization Catboost Algorithm; KSCE Journal of Civil Engineering 27(7), 3148–3162; DOI 10.1007/s12205-023-2475-9 | Field-data machine learning; not SEM classification |
| ZHANG2020 | 438–446 | Biaxial compression test and application considering interparticle rolling resistance and particle shape effects; Soil Dynamics and Earthquake Engineering 139, 106394; DOI 10.1016/j.soildyn.2020.106394 | Two-dimensional DEM micromechanics |
| TRIPATHY2022 | 447–472 | Characterization of bagasse ash and its sustainable use in concrete as a supplementary binder – A review; Construction and Building Materials 322, 126391; DOI 10.1016/j.conbuildmat.2022.126391 | Secondary review of cementitious materials; cited datasets are not independent experiments by these authors |
| XIE2018 | 473–489 | Creep behavior and the microstructural evolution of loess-like soil from Xi'an area, China; Engineering Geology 236, 43–59; DOI 10.1016/j.enggeo.2017.11.003 | Direct quantitative SEM/optical microscopy; duplicate occurrence of Block 19 |
| KIBRIA2018 | 490–500 | Determination of consolidation properties using electrical resistivity; Journal of Applied Geophysics 152, 150–160; DOI 10.1016/j.jappgeo.2018.03.011 | Coupled oedometer/electrical testing with SEM fabric descriptors |

Source for inventory: 2.pdf, pages 401–500, turn27search1. Keys are bibliographic merge keys, not a claim about the total unique-paper count of the corpus.

## Study record SHAO2020: land-use, vegetation and water-resource coupling

### Continuation and scope

Pages 401–407 complete the study of the Heihe River Basin during 1990–2010 introduced in Block 19. The evidence concerns cultivated land, grassland, water area and NDVI, not clay fabric, SEM pores or laboratory permeability. Preserve the record for complete corpus coverage, but keep it outside quantitative pore-morphology meta-analysis. Source: pp. 401–407.

### Quantitative results

The authors report cultivated-land growth of 197.03 km² during 1990–2000. Transfers include 654.78 km² from cultivated to unused land and 706.06 km² from unused to cultivated land. The text also gives 501.80 km² for continued increase over the entire period; its precise transfer/net-growth interpretation should be checked against the original land-transition data rather than assumed. Source: p. 401.

For grassland in 1990–2000, reported transfers to grassland total 30,257.34 km² and transfers out total 30,473.78 km². The text separately reports 4,329.56 km² of degraded grassland and 4,278.10 km² converted from unused land. These are different transfer categories, not interchangeable estimates of total net loss. Conversion to cultivated land is associated with a net grassland reduction of 116.76 km² in the cited discussion. The authors warn that newly created grassland can have low vegetation cover. Source: p. 401.

Water area increases by 1.79 km² during 1990–2000 and decreases by 24.34 km² during 2000–2010. Cultivated-land annual dynamic degree rises from 0.32% to 0.93% across those two decades. Vegetation coverage over 1990–2010 increases at 0.47%/10 a, with a decrease of −0.13%/10 a during 1990–2003 and an increase of 3.2%/10 a after 2003; the text reports p < 0.05. These are the paper's reported vegetation metrics, not measurements of soil porosity. Source: pp. 401–403.

### Final-model coefficient extraction

| Response/model | Predictor | Final coefficient printed | Interpretation boundary |
|---|---|---:|---|
| Cultivated land, Table 2 | Agricultural research investment | −19.239 | Sign changes with covariate inclusion; observational association |
| Cultivated land | Sand percentage | −0.374 | Negative association in final model |
| Cultivated land | Slope | −0.148 | Negative association |
| Cultivated land | Plain-area percentage | 0.177 | Positive association |
| Cultivated land | Temperature | −0.162 | Final-model coefficient |
| Cultivated land | Sunshine | −12.027 | Final-model coefficient |
| Cultivated land | Accumulated temperature ≥10°C | 1.113 | Positive association |
| Cultivated land | Distance to highway | 3.700 | Positive printed coefficient; prose interprets highways as promoting expansion |
| Cultivated land | Lagged primary-industry GDP | 0.125 | Positive association |
| Grassland degradation, Table 3 | Temperature | 0.161 | Positive printed coefficient |
| Grassland degradation | Rainfall | −0.001 | Negative printed coefficient |
| Grassland degradation | Relative humidity | −2.713 | Negative printed coefficient |
| Grassland degradation | Cultivated-land percentage | 0.181 | Positive association |
| Grassland degradation | NDVI | −6.206 | Negative association |
| Water-area change, Table 4 | Rainfall | 0.003 | Positive association |
| Water-area change | Evaporation | −0.008 | Negative association |
| Water-area change | Temperature | −0.057 | Negative association |
| Water-area change | Sunshine | −0.014 | Negative association |
| Water-area change | Cultivated-land percentage | −0.048 | Negative association |
| Water-area change | Grassland percentage | 0.015 | Positive association |

Final R² values are 0.42, 0.39 and 0.36 for cultivated land, grassland degradation and water-area change respectively. Source: p. 404, Tables 2–4. Not all coefficients are elasticities: the cultivated-land equation uses logarithms, whereas other equations include level variables. The paper's general use of “elasticity” should not be transferred indiscriminately to a database field.

### Interpretation and limitations

The authors attribute improved vegetation after 2003 partly to restoration policies and discuss warming as another possible influence. They recommend water-saving agriculture, agricultural research investment, circular agricultural production and less dependence on agricultural expansion. These are author interpretations/recommendations, not experimental intervention effects. Source: pp. 402–407.

Reviewer observations: the positive distance-to-highway coefficient and the narrative of improved highway proximity need reconciliation; lagged primary-industry GDP is printed as a negative rounded-zero coefficient in the grassland model while the prose discusses increasing degradation. Preserve both without assigning an unverified causal direction. NDVI, land area and water area are distinct proxies and do not measure soil pore structure. Bibliography entries on p. 407 are discovery leads only.

## Study record HAN2021: geological interfaces and seepage-driven tunnel-face stability

Authors: Kaihang Han, Lin Wang, Dong Su, Chengyu Hong, Xiangsheng Chen and Xing-Tao Lin. Publication and DOI are listed in the inventory. Source: p. 408.

### Objective and modelling architecture

The study modifies a homogeneous-ground hydraulic-head approximation and replaces a conventional wedge–prism failure mechanism with a three-dimensional trapezoid–prism mechanism near a fault-fracture interface. FEM first characterises seepage; fitted hydraulic-head corrections are then integrated into effective-stress force equilibrium. Slip surfaces obey Mohr–Coulomb strength. This is a model-based investigation, not a direct measurement of pore morphology or a field-validated support-pressure prescription. Source: pp. 408–417.

### Numerical setup and parameter extraction

The seepage model is 100 m long, 40 m wide and 40 m deep, with a 10 m tunnel diameter and 10 m cover. Bottom, lateral boundaries and lining are impermeable. Face hydraulic head is set to zero; the upper boundary corresponds to 80 m water depth. Relative permeability ratios k₁/k₂ are 0.001, 0.01, 0.1, 0.5 and 1. The extracted intact-rock permeability expression has a damaged exponent and is not silently repaired here. Source: pp. 410–412.

A separate mechanical validation model is 100 × 50 × 50 m, with a 10 m tunnel diameter, gravity 9.8 m/s² and water level 100 m above ground. Fault-zone widths are 5, 10, 15 and 20 m. Excavation is simplified by removing the tunnel region in one step; progressive face instability is induced by proportionally reducing trapezoidally distributed support pressures. Source: p. 421.

| Parameter | Intact rock | Fault fracture zone | Printed unit |
|---|---:|---:|---|
| Unsaturated unit weight | 19.50 | 18.50 | kN/m³ |
| Saturated unit weight | 20.50 | 19.50 | kN/m³ |
| Young's modulus | 50 × 10³ | 10 × 10³ | kN/m² |
| Poisson ratio | 0.2 | 0.3 | Dimensionless |
| Shear modulus | 20.83 × 10³ | 3846 | kN/m² |
| Cohesion | 300 | 50 | kN/m² |
| Friction angle | 25 | 10 | Degrees |
| K₀ | 0.5774 | 0.8264 | Dimensionless |
| Permeability | 0.00173 | 0.173 | m/day |

Source: p. 419, Table 1. These values belong to the stated numerical example and are not recommended design values.

### Equations and notation retained

The paper defines χ as signed face distance relative to the first interface: negative before entry, positive inside the fault zone. D is tunnel diameter, C is cover, Δ is fault-zone width, L is face-to-interface distance and β is the failure-plane angle. The fitted corrections A₁ and A₂ depend on face position. Source: pp. 411–414.

The intact-rock and interface effective shear-strength terms have the readable form:

\[
\tau'_j=c'_j+\lambda_j\sigma'_v\tan\phi'_j.
\]

Prism loading is separated into buoyant-weight and seepage contributions:

\[
\sigma'_v=\sigma'_{v,bw}+\sigma'_{v,s}.
\]

The final support-pressure relation is expressed through grouped Λ terms; its OCR loses signs and fraction layout, so it is not reproduced as implementation-ready mathematics. The critical pressure is obtained by maximising support pressure over β, constrained by 0 ≤ β ≤ arctan(D/L). The new mechanism applies near the interface; beyond a critical distance the homogeneous mechanism is used. Source: pp. 414–420. Piecewise A₁/A₂ conditions, exponents and the long Λ expressions require original-page verification before coding.

### Results and applicability

Permeability-ratio changes alter horizontal hydraulic-head profiles, with maximum reported differences of 8.56% and 9.17% in the illustrated cases. Vertical monitored profiles are nearly unchanged by those ratios. Because differences are below 10% in the studied cases, the authors omit relative-permeability dependence from the subsequent fitted correction. This is a simplifying choice, not proof that permeability contrast is universally negligible. Source: p. 412.

Face position strongly affects gradients. Required support pressure rises sharply approaching the first interface, reaches its maximum immediately before crossing, then drops after entry and continues decreasing toward the second interface. The trapezoid–prism predictions agree with the paper's numerical results; differences in critical distance arise because the analytical mechanism presupposes a failure geometry while numerical deformation evolves continuously. Source: pp. 420–421.

The authors explicitly restrict the analysis to near-vertical fault zones and do not study fault dip. Reviewer limitations: steady seepage and prescribed failure geometry simplify transient excavation; no laboratory or field validation is supplied in the retrieved article; pressure-control conclusions are conditional on the model assumptions. For a microstructure review, this is an application of hydraulic heterogeneity to stability, not evidence of measured pore-size changes. Source: pp. 410, 421–422.

## Study record WANG2023: wave-velocity/TBM data fusion for UCS prediction

Authors: Yaxu Wang, Ruirui Wang, Jiwen Wang, Ningbo Li and Hongyi Cao. Source: p. 423.

### Dataset, target and acquisition

The first project is the Zhujiang Delta Water Resources Allocation Engineering, C1 section 2# main tunnel, mileage SL5+013–SL15+353, a 10.34 km TBM section. Rocks include granite, gneiss and metamorphic quartzite. Inputs are thrust Th, torque Tor, cutterhead speed RPM, penetration P, P-wave velocity and S-wave velocity. UCS labels come from laboratory testing of cores associated with mileage, with at least three cores collected per point; prepared specimens are 100 mm high and 50 mm in diameter. Stable operational segments are averaged. Source: pp. 424–427.

Direct waves are acquired during TBM downtime to reduce machine vibration. A hammer source excites the rock near the face; 6–9 three-component geophones on sidewalls receive signals. Arrival times are picked and velocities obtained by linear regression. The method is not a SEM or mineral-fraction model. Source: pp. 426–427.

| Variable | Original n | Minimum | Maximum | Mean | SD |
|---|---:|---:|---:|---:|---:|
| Th, kN | 70 | 15755.12 | 19111.98 | 18155.71 | 617.23 |
| Tor, kN·m | 70 | 1846.53 | 2782.41 | 2440.49 | 267.53 |
| RPM, r/min | 70 | 4.82 | 7.20 | 6.29 | 0.82 |
| P, mm | 70 | 4.21 | 6.94 | 5.17 | 0.77 |
| UCS, MPa | 70 | 119.5 | 329.8 | 200.95 | 49.40 |
| P-wave velocity, ×10³ m/s | 70 | 3.57 | 6.45 | 4.91 | 0.53 |
| S-wave velocity, ×10³ m/s | 70 | 2.21 | 3.88 | 2.97 | 0.34 |

Source: p. 427, Table 3. The original sample count remains 70 despite augmentation.

### Augmentation, training and optimisation

The paper selects 50 original samples for training and 20 for testing. Multiplicative Gaussian-noise augmentation expands the training data to 500, producing 520 total records including the 20 tests. Augmented examples are not new independent field observations. The readable perturbation relation is x′ᵢₖ = xᵢₖ(1 + E). The extracted Gaussian density has damaged square-root/layout details and is not copied as verified mathematics. Source: p. 428.

CatBoost is tuned using Bayesian optimisation, maximising R², with five-fold cross-validation. Optimised values reported in Table 5 are learning rate 0.45, depth 7, bagging temperature 1.5, subsample 0.6, iterations 197 and L2 leaf regularisation 2.1. Some range/step cells are merged in extraction and require original-table verification. Source: pp. 430–431.

### Performance values preserved as printed

| Model | MAPE, % | RMSE printed | VAF, % | a20-index |
|---|---:|---:|---:|---:|
| BO-CatBoost | 9.91 | 499.38 | 90.7 | 0.95 |
| BO-CatBoost without wave velocity | 16.39 | 980.22 | 88.07 | 0.75 |
| CatBoost with grid search | 13.02 | 840.88 | 87.26 | 0.85 |
| BO-XGBoost | 10.78 | 665.99 | 85.77 | 0.85 |
| BO-Random Forest | 13.32 | 805.89 | 88.36 | 0.85 |

Source: pp. 432–433, Table 6. Prose labels RMSE in MPa. These values are suspicious relative to the stated UCS range and other metrics; no square-root correction, rescaling or unit change is applied. The without-wave VAF is 88.08 in prose but 88.07 in Table 6. The paper describes “accuracy” as 100 minus MAPE in parts of the discussion; this is not classification accuracy.

The second project is the fourth section of the Songhua River water-supply project. It provides 84 original records, split into 60 training records before augmentation and 24 test records. Reported performance is MAPE 13.58%, RMSE 61.41 MPa, VAF 94.35% and a20-index 0.71. Sample errors range from 1.39% to 35%; 83.3% of predicted trends are reported as consistent with measurements. Source: pp. 433–435.

### Critical interpretation

The second-project procedure includes training on that project's data. It therefore demonstrates application/retraining in another setting, not necessarily untouched transfer of the first fitted model. Five-fold cross-validation is reported, but the retrieved description does not establish whether augmented descendants of a given original record were kept together across folds. Reviewer recommendation: retain a grouped original-sample split and test augmentation only inside training folds when reproducing the study; do not assume leakage was prevented or that it occurred. Source basis: pp. 428, 431–433.

Sensitivity ordering is Th > P > RPM > S-wave > P-wave > Tor. The authors acknowledge delayed strength acquisition, omitted rock-integrity information, black-box interpretability and a need for more field data and physical rock–machine laws. Source: pp. 433–435. For the review, use this as a methodological comparison for multimodal engineering ML, not evidence that images alone identify mineralogy or mechanical properties.

## Study record ZHANG2020: rolling resistance is not a complete substitute for particle shape

Authors: Xiao-ling Zhang, Xiao-li Wang, Shong-loong Chen and Cheng-Shun Xu. Source: p. 438.

### DEM design

PFC2D with FISH implements rolling resistance; CLUMP constructs circular, elliptic-like, triangular-like and square-like particle groups. Comparisons seek equal particle area, equal particle count and equal initial porosity. The biaxial model is reported as 40 × 60 mm, with particle diameters 4–10 mm and about 5000 particles. These dimensions/counts are mutually questionable for a dense 2D packing and must be checked against the original paper/model files before replication. No alternative dimensions are invented. Source: pp. 438–441.

The reported initial porosity is 0.15, particle density 2650 kg/m³, normal stiffness 1.2 × 10⁶ N/m, tangential stiffness 1.0 × 10⁶ N/m, sliding coefficient 0.5 and rolling coefficients 0, 0.1, 0.3 and 0.5. Normal/tangential damping coefficients are both 0.2. The extracted time-step exponent is damaged. Samples are isotropically consolidated to 100 kPa, then axially loaded at 0.02%/min to 16% strain while lateral confinement remains 100 kPa. Source: pp. 441–442.

### Readable contact and shape relations

\[
|F_s|\geq\mu_sF_n,\qquad F_n=k_nx_n,\qquad \Delta F_s=k_s\Delta x_s.
\]

\[
M_r^c=\mu_rr|F_n|,\qquad k_r=k_sr^2,\qquad \theta_r^m=M_r^c/k_r.
\]

The rotational balance contains tangential-force moments and rolling moments. The text calls a double-dot angular term a velocity, although its notation represents acceleration; retain this as a terminology discrepancy. The rolling spring update and damping branches have damaged signs/layout and are not supplied as implementation-ready code. Source: pp. 439–440.

Shape smoothness α₁ is particle area divided by the area of a circle with the same perimeter; α₂ uses the maximum enclosed standard ellipse area divided by that same reference-circle area. The combined shape coefficient is α = 0.5α₁ + 0.5α₂. Source: p. 441.

| Shape | α₁ | α₂ | Combined α |
|---|---:|---:|---:|
| Circle | 1.000 | 1.000 | 1.000 |
| Elliptic-like | 0.949 | 0.884 | 0.916 |
| Triangular-like | 0.898 | 0.552 | 0.725 |
| Square-like | 0.840 | 0.538 | 0.689 |

Source: p. 441, Table 1. Lower α denotes greater irregularity in this model.

### Results and mechanism

Higher rolling resistance increases peak and residual deviatoric strength and delays the peak to greater axial strain. More irregular particle shapes also increase strength, with square-like particles strongest in the illustrated comparison. The trends in strength are similar, but volumetric-strain magnitudes differ: calibrating rolling resistance to reproduce shear capacity does not ensure reproduction of deformation. Source: pp. 442–444.

The authors analyse rotation and force chains. About 12% of particles exceed 30° absolute rotation in the stated discussion. Increasing rolling resistance reduces large rotations and narrows shear zones; normal and tangential contact forces increase in the discussed angular sectors. These are numerical micro-mechanical outputs, not observed SEM pore changes. Source: pp. 442–443.

A ground-collapse case uses a 30 × 20 m domain and about 18,879 particles, a pipe radius of 0.6 m and a cavity radius of 3 m. Soil–water interaction is represented through equivalent material parameters after leakage/saturation; seepage pressure and velocity are not separately analysed. Rolling resistance and explicit shape both reduce predicted settlement, delay collapse and reduce its extent, but their effects differ. Source: pp. 445–446.

Reviewer limitations: 2D idealised particles, fixed porosity/confinement and simplified fluid effects limit direct transfer to clay platelets, cohesion, suction or 3D pore connectivity. The prose initially describes the volumetric sequence in the opposite order to its subsequent contraction-then-dilation explanation. Keep the ambiguity visible. No numerical graph peaks are digitised from the unverified figures.

## Study record TRIPATHY2022: bagasse-ash processing, pore refinement and durability

Authors: Amaresh Tripathy and Prasanna Kumar Acharya. This is a review, not a new experimental dataset. Source: p. 447.

### Scope and characterisation

The review distinguishes sugarcane bagasse ash (SCBA) as supplementary cementitious material (SCM) and supplementary filler material (SFM). It covers raw-material properties, sieving, grinding, calcination, fresh behaviour, mechanical properties, transport and chemical durability. It is relevant to pore refinement and image interpretation in cementitious systems, but not directly equivalent to clay compression. Source: pp. 447–450.

Reported specific gravity spans 1.13–2.69, fineness modulus 0.52–1.46 and dry density 1.27–2.69 g/cm³ across cited sources. Quartz, cristobalite and calcite are common reported minerals; other phases vary. XRF quantifies oxide composition and XRD identifies mineral phases. High silica content alone does not establish amorphous reactive silica. Source: pp. 449–453.

The review cites historical pozzolan specifications and leaching limits. These are recorded as claims within the reviewed paper, not independently verified current regulatory requirements. It reports a cited Brazilian leaching study classifying its tested ash as non-hazardous; this cannot establish safety for all SCBA sources. Source: pp. 449–450, 453.

### Processing and selected quantitative evidence

| Cited processing result | Reported value/change | Source location |
|---|---|---|
| Ball-mill processing in Cordeiro et al. | Mean size 300 to 4.7 µm after 4 h | p. 455 |
| Chusilp et al. grinding | Specific gravity 2.08 to 2.29 | p. 455 |
| Bahurudeen et al. processing | Specific gravity 1.91 to 2.12; SSA 145 to target 300 | p. 455; units require table reconciliation |
| Yadav et al., raw / calcined / calcined+ground | SG 1.94 / 2.14 / 2.26 | p. 456, Table 7 |
| Same three conditions | Initial setting 170 / 125 / 90 min | p. 456 |
| Same three conditions | Final setting 350 / 300 / 275 min | p. 456 |
| Same three conditions | PAI 57.04 / 69.27 / 94.74% | p. 456 |
| Cordeiro et al., raw / 600°C, 180 min | LOI 20.90 / 2.10% | p. 456, Table 8 |
| Deepika et al., raw / 700°C, 90 min | LOI 21.00 / 3.00% | p. 456 |

Sieving removes coarse unburnt fractions, grinding changes porous/tubular morphology and increases fineness, and calcination removes carbon/volatiles but can promote crystallisation at excessive temperature. The review discusses an often useful 600–800°C range, while cited studies differ. Do not treat one universal calcination optimum as established. Source: pp. 450–456.

A key internal discrepancy: the prose describes maximum PAI at 800°C for one cited series, but Table 7 gives 74, 86, 77 and 67% at 600, 700, 800 and 900°C respectively, with the largest tabulated value at 700°C. SSA headings also differ between m²/kg and m²/g across tables. Preserve printed values and flag the mismatch; no automatic factor-of-1000 conversion is made. Source: pp. 451, 455–456.

### Fresh and mechanical properties

Untreated ash often raises water demand and reduces slump because of shape, roughness, porosity and powder volume. Processing and superplasticiser can improve workability. Compaction-factor results in a cited series decline from 0.92 to 0.64. SCC passing ability and V-funnel behaviour depend on replacement level and mix composition. Source: pp. 456–458.

The abstract highlights 20% replacement, while the detailed tables show varying optima, often 10–20% for binder replacement and different values for sand replacement. Examples include approximately 17% compressive-strength gain at 10% SCBA in Ganesan et al., 14% gain at 15% in the cited UHSC study, and 9% gain at 10% in Gar et al. The review includes studies with no benefit from untreated ash. Source: pp. 458–461.

The review links early strength partly to filler/packing effects and later strength partly to silica reaction with calcium hydroxide and additional C–S–H. This is an interpretation assembled from cited studies, not direct measurement of pore-network connectivity by the review authors. Tensile, flexural and elastic-modulus effects are not uniformly beneficial. Source: pp. 461–463, 468.

### Transport and durability

Water absorption and sorptivity show source-, processing- and replacement-dependent behaviour. Some studies favour 10% replacement, while others show higher absorption at greater ash content or better performance in finely processed UHSC. The readable absorption relation is A = A₀ + S√t. The coefficient expression Cw = (Q/A)²/t is also given. The separate sorptivity expression has damaged fraction layout and should not be silently normalised. Source: pp. 464–465.

Chloride charge passed and penetration often decrease with processed SCBA, attributed to refined microstructure. Carbonation can increase at high replacement/porosity. Sulphate expansion depends on ash quality and LOI; some cited studies show reduced expansion, while high-LOI ash can increase susceptibility. Acid resistance is mixed: the review also reports 90-day weight losses of 5, 13, 18 and 19% at 5, 10, 15 and 20% replacement in the discussed series. Source: pp. 465–466.

Electrical resistivity can improve with replacement; one cited best result combines 15% SCBA with 5% nanosilica. Elevated-temperature results show sharp residual-strength loss above 300°C, with 10% SCBA favourable for compressive performance in the cited series but flexural performance below the control. A cited hydration example reports 220 kJ/kg over five days at 10% SCBA, 65 kJ/kg below the OPC reference. Source: p. 468.

### Gaps and review use

The authors identify combined SCM+SFM use, long-term durability, geopolymer applications, curing regimes, mass-concrete heat, lower-energy processing and precast/pavement uses as research needs. Source: pp. 469–470. Their qualitative gap matrix is not a systematic risk-of-bias assessment or a quantitative meta-analysis.

Reviewer use: extract mechanisms and methodological contrasts, but cite the primary experiments before using their numbers in pooled datasets. SEM images cited in the review are reused evidence, not new observations. “Processed SCBA improves durability” is too broad without preserving contradictory carbonation, acid and high-LOI sulphate results. References on pp. 470–472 are bibliographic leads, not newly reviewed primary papers.

## Study record XIE2018: repeated loess-creep article, reconciled with Block 19

### Duplicate handling

Authors: Xing Xie, Shengwen Qi, Fasuo Zhao and Donghong Wang. DOI 10.1016/j.enggeo.2017.11.003; Engineering Geology 236, 43–59. Compilation pages 473–489 repeat the article on pages 320–336. Retain both occurrence ranges for page coverage, but one bibliographic study and one dataset in any synthesis. Source: pp. 473–489 and the locally inspected Block 19 record.

### Material and preparation

Loess-like soil is collected from the first terrace of the Jing River north of Xi'an, at depths of 1–10 m. Natural moisture is 15.1–23.2%, void ratio 0.82–0.97, liquid limit 29.2–31.4%, plastic limit 17.9–19.0% and compressibility coefficient 0.37 MPa⁻¹. Silt is 49.67–75.73% and clay-sized particles 14.47–41.91%; total clay minerals are 17–28%. Quartz, feldspars, calcite/dolomite and clay minerals including illite are reported. Source: pp. 474–479.

A CSS-2901TS triaxial rheological apparatus tests 39.1 mm diameter × 80 mm specimens. Moisture levels of 5, 15, 20, 27 and 30% are prepared by air drying/water-film migration, with equilibration over 48 h. Temperature is 20°C. Samples consolidate for 12 h before stepped creep loading; each deviatoric-stress step lasts 720 min. CU shear tests at 0.08 mm/min establish failure stress. The detailed microscopy comparisons principally use 20% moisture and 200 kPa confinement, with one failure specimen at 50 kPa. Source: p. 479.

After testing, samples are air-dried and split into vertical and transverse sections. Quanta 400 SEM images are acquired at 2000×; optical polarising microscopy complements SEM. Image-Pro Plus supplies two-dimensional pore descriptors. Reviewer limitation: air drying and post-test sectioning can alter pore morphology; comparisons are not in-situ time-resolved imaging of the same pores. Source: pp. 479–483.

### Pore descriptors and classification

The paper first defines an equivalent pore diameter but then gives pore classes by radius: micropores <1 µm, small pores 1–4 µm, mesopores 4–16 µm and macropores >16 µm. Preserve the radius/diameter distinction; do not merge these thresholds with diameter-based studies without clarification. Source: p. 480.

Shape ratio C = Da/Db. Roundness index R = A²/(4πS), where A is perimeter and S is pore area: values near one are rounder and larger values indicate more irregularity. This is inverse circularity, not the circularity convention 4πS/A². Directional frequency uses 10° sectors over 0–180°. Directional entropy ranges from zero for complete alignment to one for random orientation; the extracted formula's normalisation/log-base notation needs visual verification. Fractal dimension Dc characterises outline roughness. Source: pp. 480–481.

### Quantitative morphology and creep states

| Specimen-section | State | Mean R | Directional entropy Hm |
|---|---|---:|---:|
| H5-2-2 | Undisturbed, vertical | 1.20 | 0.885 |
| H5-2-3 | Undisturbed, transverse | 1.16 | 0.844 |
| H10-1-2 | Decay creep, vertical | 1.22 | 0.867 |
| H10-1-3 | Decay creep, transverse | 1.16 | 0.838 |
| H2-5-2 | Steady creep, vertical | 1.26 | 0.836 |
| H2-5-3 | Steady creep, transverse | 1.17 | 0.820 |
| H3-5-2 | Before accelerated creep, vertical | 1.28 | 0.805 |
| H3-5-3 | Before accelerated creep, transverse | 1.17 | 0.812 |
| H3-7-2 | Failure, vertical, 50 kPa confinement | 1.24 | 0.888 |
| H3-7-3 | Failure, transverse, 50 kPa confinement | 1.23 | 0.846 |
| H5-8-2 | Failure, vertical, 200 kPa confinement | 1.23 | 0.894 |
| H5-8-3 | Failure, transverse, 200 kPa confinement | 1.36 | 0.846 |

Source: p. 486, Table 3. These values show that orientation becomes more ordered before accelerated creep and less ordered at failure; they do not support a universal monotonic anisotropy increase. Shape-ratio bins are predominantly 1.6–2.5. The printed >5 fraction for H5-8-2 is 2.610%, compared with 0.864% for undisturbed H5-2-2. Source: p. 486.

The discussed stress steps are 21, 67, 120, 173, 235 and 298 kPa. Decay/steady creep occurs at lower steps; 235 kPa is associated with the before-accelerated state and 298 kPa with accelerated creep/failure in the detailed explanation. The preceding prose uses H3-5 differently in one sentence, so state labels should follow Table 1 and the detailed page-485 explanation while preserving the discrepancy. Source: pp. 474, 484–485.

Micropores are most numerous, whereas mesopores occupy the largest area and are interpreted as especially important to creep. Pore number/area decrease through decay and steady creep, then increase at failure. Soft illite deforms/reorients; hard quartz/feldspar form a skeleton and eventually rearrange with damage. Mesopore outlines become smoother before acceleration and rougher at failure. Source: pp. 485–489.

Reviewer interpretation: a multidescriptor approach is justified because number, area, elongation, roughness and orientation follow different trajectories. Cross-sectional differences and distinct sample depths/stress histories limit attribution to stress alone. The paper contains inconsistent abstract/conclusion claims about which state has maximum pore area; retain the stage-specific results rather than forcing a single monotonic summary. No 3D connectivity or MIP validation is measured in this study.

## Study record KIBRIA2018: electrical conduction, consolidation and fabric

Authors: Golam Kibria, Sahadat Hossain and Mohammad Sadik Khan. Source: p. 490.

### Materials and coupled test system

Four undisturbed specimens from a slope along Highway Loop 12, Dallas, Texas, are labelled B1–15, B2–20, B2–15 and B2–10. All are CH by USCS. Kaolinite dominance is inferred using free-swell-ratio methodology, not independently established by XRD in the retrieved study. Source: pp. 490–491.

| Sample | Specific gravity | LL, % | PI, % | Passing #200, % |
|---|---:|---:|---:|---:|
| B1–15 | 2.67 | 52 | 33 | 90.34 |
| B2–20 | 2.65 | 53 | 30 | 92.34 |
| B2–15 | 2.68 | 53 | 30 | 85.28 |
| B2–10 | 2.66 | 50 | 22 | 82.67 |

Source: p. 491, Table 1.

The modified fixed-ring oedometer uses insulating high-strength plexiglass and two perforated stainless-steel electrodes, with drainage at both ends through porous plexiglass. Specimen dimensions are approximately 63.5 mm diameter and 25–25.4 mm height. Transparent walls permit monitoring electrode contact. Pneumatic pressure is calibrated against a pressure cell to account for piston friction. Source: pp. 491–493.

Specimens saturate for three days under 20 kPa using deionised water. Regulator pressure ranges 200–800 kPa in 100 kPa steps, with 24 h per load. These regulator values are not the actual specimen pressures: calibration determines induced load. Electrical measurements use SuperSting R8/IP, two-electrode configuration and reported direct current of 70–100 mA. Water is drained during electrical measurements to avoid external short circuits, then replaced to maintain saturation. Only 9.75% of electrode area is exposed steel; resistance is geometry-corrected. Source: p. 493.

### SEM preparation and evidence boundary

SEM uses low-voltage electrons below 25 keV without silver coating. Powdered samples are prepared through sedimentation: at least 72 h under water, followed by filtering and drying. AutoCAD measurements of length and width on 50× images yield two-dimensional aspect ratios. The authors explicitly call these qualitative measurements because out-of-plane shape is unresolved. Source: pp. 493–494.

Reviewer caution: powdered/slurried preparation can disturb intact fabric. These aspect ratios cannot be treated as direct quantitative imaging of the preserved in-situ pore network. The term “particle” may include imaged fabric aggregates at this magnification. The study itself limits interpretation to general before/after behaviour.

### Consolidation and electrical results

| Sample | Preconsolidation pressure, kPa | Compression index | Conductivity-curve inflection, kPa | Aspect ratio before | After |
|---|---:|---:|---:|---:|---:|
| B1–15 | 120 | 0.19 | 120 | 1.61 | 1.84 |
| B2–15 | 150 | 0.12 | 120 | 1.43 | 1.56 |
| B2–10 | 280 | 0.19 | 200 | 1.40 | 1.57 |
| B2–20 | 240 | 0.22 | 275 | 1.42 | 1.68 |

Source: pp. 494–495. Inflections are associated with, but not identical to, mechanical preconsolidation pressures. Do not describe them as exact yield-stress determinations.

Electrical conductivity decreases with increasing load, following trends similar to e–logP. Conductivity and void ratio are linearly related within specimens, with reported slopes 61.85–106.38, but slopes differ among samples. Authors interpret changes through pore-water loss, fabric rearrangement, tortuosity, particle contacts and cementation. Source: pp. 494–496.

Reported aspect-ratio increases are 14.3%, 9.1%, 12.1% and 18.3% for B1–15, B2–15, B2–10 and B2–20 respectively. These are paper-reported percentages, not independently recalculated values. Source: p. 498.

### Equations and notation

Archie's relation is:

\[
F=\frac{\rho}{\rho_w}=an^{-m},
\]

where ρ is bulk resistivity, ρw pore-fluid resistivity, n porosity, a a fitting parameter and m a cementation parameter. Source: p. 491. Its use here is conditional on the study's finding of small surface-conduction contribution.

The surface-conductivity expression is damaged in extraction and is not silently reconstructed. The paper reports pore-water conductivity between 103 and 143 mS/m and estimated surface conductivity of 0.025–0.034 mS/m. It attributes the small contribution to kaolinite-dominated material and predominantly interstitial-water conduction. Source: p. 496.

The empirical normalised conductivity/strain relation is printed as:

\[
\frac{\Delta\sigma}{1+\sigma_v}=3.233\frac{\Delta e}{1+e}+0.023.
\]

Here σ denotes electrical conductivity, not mechanical stress, and σv initial vertical conductivity. Source: pp. 497, 500. The source calls its correlation coefficient “63%” and also says 63% of variation is explained; the precise statistical definition is not resolved. Addition of 1 to a dimensional conductivity also requires clarification of normalisation/units before reuse. Preserve the expression, but do not treat it as a universal constitutive law.

Hydraulic conductivity is calculated from consolidation parameters:

\[
k=\frac{c_va_v\gamma_w}{1+e}.
\]

Source: p. 498. Thus the reported k is derived from cv, compressibility av and void ratio, not a separate direct permeability validation of the electrical proxy.

### Conclusions and limitations

Taylor's method is applied to displacement-time and resistivity-time curves to estimate cv; the authors find electrical resistivity useful for consolidation assessment. Within-specimen hydraulic/electrical relations can be fitted, but no reliable general correlation between hydraulic and electrical conductivity is found across specimens. Source: pp. 496–500.

Reviewer synthesis: bulk electrical measurements can complement local microscopy, but fabric, chemistry, saturation and specimen preparation affect interpretation. Four samples and qualitative 2D fabric measurements limit generalisation. The lack of a transferable k–electrical relation is a material negative result and should remain prominent. The direction of time-dependent resistivity wording is inconsistent with some conductivity discussion; inspect the original time curves before assigning a universal sign.

## Cross-study synthesis for the literature review

1. **Separate direct morphology from indirect proxies.** XIE2018 measures 2D pore descriptors; KIBRIA2018 couples bulk electrical response with qualitative fabric aspect ratio; ZHANG2020 computes particle rotations/contacts. These are complementary evidence classes, not interchangeable pore measurements. Source: pp. 438–446, 473–500.
2. **Do not reduce morphology to one scalar.** Loess pore counts, occupied area, elongation, roughness and orientation do not evolve identically. Rolling-resistance calibration reproducing strength does not necessarily reproduce volume strain. Source: pp. 444, 485–489.
3. **Preserve negative and conditional results.** No general hydraulic/electrical correlation is established across Kibria's specimens; SCBA durability is not uniformly improved; tunnel-interface corrections are limited to near-vertical faults. Source: pp. 421, 465–470, 498–500.
4. **Distinguish dataset expansion from independent evidence.** WANG2023's 500 training records derive from 50 originals; XIE2018 appears twice in the compilation; TRIPATHY2022 reuses cited experiments. Counting all records/occurrences as independent studies would inflate evidence. Source: pp. 428, 447–472, 473–489; Block 19 duplicate identity check.
5. **Keep preparation and scale visible.** Air-dried loess sections and sedimented/powdered clay SEM do not preserve the same state as bulk loaded specimens. Two-dimensional descriptors do not establish 3D connectivity. Source: pp. 479, 493–494.

Reviewer-proposed synthesis wording: Pore-informed interpretation benefits from combining size, shape and orientation with bulk response, but correlations remain conditional on mineralogy, preparation, stress path and measurement scale. The present block supports this as a synthesis of the cited evidence, not as a universal calibrated model.

## Discrepancy and verification register

| ID | Pages | Issue | Treatment |
|---|---:|---|---|
| D20-01 | 404–405 | Highway-distance sign versus prose; grassland GDP rounded-zero coefficient | Preserve table and narrative separately |
| D20-02 | 410–420 | Damaged hydraulic-head exponents, piecewise conditions and support-pressure equations | Not implementation-ready; original-page check required |
| D20-03 | 423, 432–435 | RMSE values versus UCS range and other metrics | Keep printed 499.38 etc.; no rescaling or square-root correction |
| D20-04 | 432–433 | VAF 88.08 prose versus 88.07 table | Retain discrepancy |
| D20-05 | 428–433 | Augmented-sample fold grouping unspecified; second project retrained | Do not claim leakage-free validation or zero-shot transfer |
| D20-06 | 439–442 | DEM dimensions/count/particle-size consistency; time-step exponent | Preserve reported geometry; flag before replication |
| D20-07 | 442 | Volumetric contraction/dilation wording inconsistent | Do not infer graph signs without original visuals |
| D20-08 | 451, 455–456 | SSA units and PAI optimum mismatch | Preserve printed values and table maximum; no unit conversion |
| D20-09 | 459–472 | Cited SCBA study years/reference numbering and optima vary | Primary-source checking required for pooled numerical use |
| D20-10 | 473–489 | Same loess article as pp. 320–336 | One study, two page occurrences |
| D20-11 | 480–481 | Radius/diameter classes and entropy notation | Keep source distinction; no unverified normalisation |
| D20-12 | 484–489 | State labels and maximum-pore-area wording conflict | Prefer explicit table/state-specific results; retain caveat |
| D20-13 | 493–497 | Powdered SEM, dimensional conductivity normalisation, “63%” statistic | Qualitative fabric evidence; empirical equation needs clarification |
| D20-14 | 498–500 | No reliable general k–electrical correlation | Retain as negative result |

## Individual page coverage ledger

All entries below refer to 2.pdf compilation pagination and enterprise source turn27search1. Status T means retrieved text reviewed; C means captions/figure discussion reviewed but original image unverified; E means mathematical layout or numerical transcription requires original-page checking. These statuses are not claims of pixel-level verification.

### Compilation page 401 | SHAO2020 | T/C

Land transitions and dynamics: cultivated land +197.03 km² in 1990–2000, water area +1.79 km² then −24.34 km² in the next decade. Figure 2 maps transitions. Transfer categories are not collapsed into a single net-loss statistic. Source: 2.pdf, p. 401, turn27search1.

### Compilation page 402 | SHAO2020 | T/C

Grassland/water dynamics and vegetation time trend. Figures 3–4 compare dynamics spatially. Reported NDVI/vegetation improvement after 2003 is distinguished from land-area change. Source: 2.pdf, p. 402, turn27search1.

### Compilation page 403 | SHAO2020 | T/C

Vegetation maps and time series, Figures 5–6; cultivated-land driving mechanisms begin. Agricultural investment changes sign as covariates enter the model. Source: 2.pdf, p. 403, turn27search1.

### Compilation page 404 | SHAO2020 | T/E

Tables 2–4 supply model coefficients, t statistics and significance marks. Final R² is 0.42/0.39/0.36. Highway-distance interpretation and rounded-zero GDP terms remain flagged. Source: 2.pdf, p. 404, turn27search1.

### Compilation page 405 | SHAO2020 | T

Grassland and water-area drivers: climate, agricultural expansion, population and location. These are observational associations, not experimental causal estimates. Source: 2.pdf, p. 405, turn27search1.

### Compilation page 406 | SHAO2020 | T

Discussion of cultivated-land quality, grassland restoration and water allocation; conclusions begin. Water-saving/circular agriculture are recommendations. Source: 2.pdf, p. 406, turn27search1.

### Compilation page 407 | SHAO2020 | T

Conclusions, declarations and references close the article begun on p. 397. Bibliography is retained as discovery evidence only. Source: 2.pdf, p. 407, turn27search1.

### Compilation page 408 | HAN2021 | T

Title, abstract and motivation for a fault-interface trapezoid–prism model under high hydraulic pressure. New analytical/FEM study begins. Source: 2.pdf, p. 408, turn27search1.

### Compilation page 409 | HAN2021 | T/C

Literature context and FEM seepage approach; Figure 1 mesh/monitoring geometry. No laboratory pore-morphology measurements are supplied. Source: 2.pdf, p. 409, turn27search1.

### Compilation page 410 | HAN2021 | T/C/E

Homogeneous head approximations and near-vertical fault restriction. Figure 2 head contours. Exponents and signs are extraction-damaged. Source: 2.pdf, p. 410, turn27search1.

### Compilation page 411 | HAN2021 | T/C/E

100 × 40 × 40 m seepage model, D=10 m, C=10 m, signed χ and hydraulic-head contrasts. Figures 3–4; intact-rock k exponent unverified. Source: 2.pdf, p. 411, turn27search1.

### Compilation page 412 | HAN2021 | T/C

Permeability ratios 0.001–1 and reported head differences 8.56%/9.17%. Vertical profiles nearly unchanged; relative-permeability correction omitted for these cases. Source: 2.pdf, p. 412, turn27search1.

### Compilation page 413 | HAN2021 | T/C/E

Face-location effects and corrected horizontal/vertical head formulas, Figures 7–11. Fitted A₁/A₂ introduced; mathematical layout unverified. Source: 2.pdf, p. 413, turn27search1.

### Compilation page 414 | HAN2021 | T/C/E

Piecewise A₁/A₂ and trapezoid–prism geometry; Mohr–Coulomb shear terms and prism equilibrium. Figure 12 comparison. Conditions/signs need visual check. Source: 2.pdf, p. 414, turn27search1.

### Compilation page 415 | HAN2021 | C

Figure 13 illustrates the trapezoid–prism mechanism. Caption identifies geometry; original diagram has not been inspected or measured. Source: 2.pdf, p. 415, turn27search1.

### Compilation page 416 | HAN2021 | T/C/E

Prism-loading differential equation and buoyant/seepage decomposition; Figures 14–15 force diagrams. Long expressions are not copied as code-ready equations. Source: 2.pdf, p. 416, turn27search1.

### Compilation page 417 | HAN2021 | T/E

Force balance for upper and lower trapezoid parts, with side/interface shear and seepage terms. Grouped Q coefficients introduced. Source: 2.pdf, p. 417, turn27search1.

### Compilation page 418 | HAN2021 | T/C/E

Lower-part solution and continuity condition for Ω; Figures 16–17 pressure sensitivity/model geometry. Exponential expressions remain unverified. Source: 2.pdf, p. 418, turn27search1.

### Compilation page 419 | HAN2021 | T/C/E

Final support-pressure relation and Table 1 rock/fault properties. Figure 18 pressure/displacement curves. Numerical parameter units retained as printed. Source: 2.pdf, p. 419, turn27search1.

### Compilation page 420 | HAN2021 | T/C/E

Maximisation over β and critical distance for switching mechanisms. Figure 19 comparisons; grouped Λ expressions need original-page verification. Source: 2.pdf, p. 420, turn27search1.

### Compilation page 421 | HAN2021 | T

Pressure peaks before first interface and drops after entry; mechanical FEM validation and limitations. Near-vertical fault condition explicitly retained. Source: 2.pdf, p. 421, turn27search1.

### Compilation page 422 | HAN2021 | T

References close the article. Cited tunnel models are leads, not independently reviewed experiments in this block. Source: 2.pdf, p. 422, turn27search1.

### Compilation page 423 | WANG2023 | T

Title/abstract, field UCS prediction with BO-CatBoost. Reported RMSE 499.38 MPa is retained and flagged against target range. Source: 2.pdf, p. 423, turn27search1.

### Compilation page 424 | WANG2023 | T

Wave-velocity and TBM-data rationale; Zhujiang project description. This is multimodal field ML, not image-based mineral classification. Source: 2.pdf, p. 424, turn27search1.

### Compilation page 425 | WANG2023 | T/C

10.34 km study section and rock-grade/geology table; Figures 1–2 project/mileage maps. Rock types and ground variability are contextualised. Source: 2.pdf, p. 425, turn27search1.

### Compilation page 426 | WANG2023 | T/C

Operational inputs, core labels and geophone acquisition. Table 2 TBM equipment; cores 100 × 50 mm. Stable segments are averaged. Source: 2.pdf, p. 426, turn27search1.

### Compilation page 427 | WANG2023 | T/C

6–9 geophones, direct-wave regression and 70 original records. Table 3 original input/UCS statistics and Figures 4–5 acquisition. Source: 2.pdf, p. 427, turn27search1.

### Compilation page 428 | WANG2023 | T/E

50 original training/20 test records; Gaussian augmentation expands training to 500. Table 4 augmented statistics; density formula layout damaged. Source: 2.pdf, p. 428, turn27search1.

### Compilation page 429 | WANG2023 | T/C

Figure 6 distributions after augmentation and CatBoost explanation. Augmented distributions are not additional independent observations. Source: 2.pdf, p. 429, turn27search1.

### Compilation page 430 | WANG2023 | T/C

Ordered boosting and Bayesian optimisation explanation; Figure 7 algorithm schematic. Optimisation uses previous observations of objective performance. Source: 2.pdf, p. 430, turn27search1.

### Compilation page 431 | WANG2023 | T/C/E

Six tuned hyperparameters, five-fold validation and metric formulas. Table 5 values extracted; range/step cells and metric layout partly merged. Source: 2.pdf, p. 431, turn27search1.

### Compilation page 432 | WANG2023 | T/C/E

Wave-velocity ablation and model comparisons, Figures 9–11. Printed RMSE values and MAPE-based “accuracy” terminology remain qualified. Source: 2.pdf, p. 432, turn27search1.

### Compilation page 433 | WANG2023 | T/E

Table 6 metrics; Songhua project 84 records with 60/24 split; sensitivity ordering and limitations. Retraining is not zero-shot transfer. Source: 2.pdf, p. 433, turn27search1.

### Compilation page 434 | WANG2023 | T/C

Interpretability/rock-integrity limitations and Figure 12 second-project distributions. Original distribution plots not digitised. Source: 2.pdf, p. 434, turn27search1.

### Compilation page 435 | WANG2023 | T/C

Conclusions, Table 7 second-project metrics, Figures 13–14 predictions/tornado plot. MAPE 13.58%, RMSE 61.41, VAF 94.35%, a20 0.71. Source: 2.pdf, p. 435, turn27search1.

### Compilation page 436 | WANG2023 | T

Bibliography begins; seismic, TBM and machine-learning references. No new experimental record is created for cited titles. Source: 2.pdf, p. 436, turn27search1.

### Compilation page 437 | WANG2023 | T

Bibliography closes the 15-page article. Data-augmentation and CatBoost citations are bibliographic leads only. Source: 2.pdf, p. 437, turn27search1.

### Compilation page 438 | ZHANG2020 | T

DEM rolling resistance/particle-shape article begins. Abstract distinguishes similar strength trends from different volumetric effects. Source: 2.pdf, p. 438, turn27search1.

### Compilation page 439 | ZHANG2020 | T/E

Contact forces, Coulomb sliding and rotational balance. Double-dot term called velocity in prose; rotational equation terminology flagged. Source: 2.pdf, p. 439, turn27search1.

### Compilation page 440 | ZHANG2020 | T/C/E

Rolling spring/damping laws and CLUMP shape construction; Figures 1–2. Readable torque cap retained, damaged branches not reconstructed. Source: 2.pdf, p. 440, turn27search1.

### Compilation page 441 | ZHANG2020 | T/C/E

Shape coefficients and Table 1; equal-area/count/porosity design, reported geometry and 100 kPa loading. Model dimensions/count need consistency check. Source: 2.pdf, p. 441, turn27search1.

### Compilation page 442 | ZHANG2020 | T/C/E

Strength, volume strain, rotations and Table 2 parameters. Figures 4–5; time-step exponent and contraction/dilation wording remain unresolved. Source: 2.pdf, p. 442, turn27search1.

### Compilation page 443 | ZHANG2020 | T/C

Rotation/force-chain distributions and contact-force rose diagrams, Figures 6–7. Numerical microscale outputs, not observed pore images. Source: 2.pdf, p. 443, turn27search1.

### Compilation page 444 | ZHANG2020 | T/C

Explicit-shape versus rolling-resistance comparison, Figures 8–9. Similar strength response does not imply matching volume strain. Source: 2.pdf, p. 444, turn27search1.

### Compilation page 445 | ZHANG2020 | T/C

30 × 20 m leakage/collapse example, 18,879 particles and equivalent saturated-zone properties. Figures 10–12; conclusions begin. Source: 2.pdf, p. 445, turn27search1.

### Compilation page 446 | ZHANG2020 | T

Conclusions, data-availability statement and references. Simplified 2D/equivalent-water application closes; no field validation inferred. Source: 2.pdf, p. 446, turn27search1.

### Compilation page 447 | TRIPATHY2022 | T

SCBA review title/abstract and abbreviations. 20% highlighted in abstract is not a universal optimum across detailed studies. Source: 2.pdf, p. 447, turn27search1.

### Compilation page 448 | TRIPATHY2022 | T/C

SCM/agro-waste context and sugarcane-production graphics. Historical production/carbon claims are not updated or independently verified here. Source: 2.pdf, p. 448, turn27search1.

### Compilation page 449 | TRIPATHY2022 | T/C

Physical properties, oxide/LOI and mineralogy discussion. SG 1.13–2.69; fineness 0.52–1.46. Figure 3 production trend is contextual. Source: 2.pdf, p. 449, turn27search1.

### Compilation page 450 | TRIPATHY2022 | T/C

Leaching/carbon-footprint discussion and preprocessing; Figures 4–5 process/ash. Non-hazardous classification applies only to cited tested ash. Source: 2.pdf, p. 450, turn27search1.

### Compilation page 451 | TRIPATHY2022 | T/C/E

Grinding methods and Table 1 physical properties/SSA. Figure 6 density. SSA units must be reconciled with later Table 7. Source: 2.pdf, p. 451, turn27search1.

### Compilation page 452 | TRIPATHY2022 | T/C/E

Table 2 oxide composition, Figure 7 particle categories and Figure 8 reactions. Chemical-equation OCR is not visually verified. Source: 2.pdf, p. 452, turn27search1.

### Compilation page 453 | TRIPATHY2022 | T/E

Tables 3–5 mineralogy, leaching and processing; mix-design methods. Values belong to cited primary studies, not new review experiments. Source: 2.pdf, p. 453, turn27search1.

### Compilation page 454 | TRIPATHY2022 | T/E

Table 6 selected concrete proportions. Multi-level columns and missing cells limit automatic reuse; no inferred zero values added. Source: 2.pdf, p. 454, turn27search1.

### Compilation page 455 | TRIPATHY2022 | T/C

Processing effects on size/SG/PAI and SEM Figure 9. Mean size 300→4.7 µm in cited 4 h grinding example; source-specific interpretation. Source: 2.pdf, p. 455, turn27search1.

### Compilation page 456 | TRIPATHY2022 | T/C/E

Tables 7–8 physical/chemical processing results and Figure 10 SEM. PAI table peaks at 700°C despite prose claim of 800°C. Source: 2.pdf, p. 456, turn27search1.

### Compilation page 457 | TRIPATHY2022 | T/C

Slump, compaction-factor and flow discussion; Figures 11–12. Compaction factor 0.92→0.64 in cited series; ash processing matters. Source: 2.pdf, p. 457, turn27search1.

### Compilation page 458 | TRIPATHY2022 | T/C

J-ring/V-funnel and compressive-strength methods; Figure 13. SCC passing/viscosity and strength depend on mix/curing. Source: 2.pdf, p. 458, turn27search1.

### Compilation page 459 | TRIPATHY2022 | T/E

Table 9 compressive-test conditions, replacements and optima. Different SCM/SFM bases and curing regimes prevent a single pooled optimum. Source: 2.pdf, p. 459, turn27search1.

### Compilation page 460 | TRIPATHY2022 | T/E

Table 9 continuation and contrasting strength findings. Untreated SCBA sometimes offers no benefit; alkali-activated systems kept separate. Source: 2.pdf, p. 460, turn27search1.

### Compilation page 461 | TRIPATHY2022 | T/C/E

Compressive/tensile outcomes and Figure 14. Cited gains at 10–15% coexist with no-benefit studies; tensile relation constants source-specific. Source: 2.pdf, p. 461, turn27search1.

### Compilation page 462 | TRIPATHY2022 | T/C

Flexural/modulus discussion, Table 10 tensile methods and Figure 15 regressions. Correlation varies across cited datasets. Source: 2.pdf, p. 462, turn27search1.

### Compilation page 463 | TRIPATHY2022 | T/C

Modulus-code comparison and UPV results, Figures 16–17. Unverified plotted velocities not digitised or treated as exact values. Source: 2.pdf, p. 463, turn27search1.

### Compilation page 464 | TRIPATHY2022 | T/C/E

Water absorption/sorptivity, Figure 18 and readable A=A₀+S√t. Results vary by ash treatment, replacement and curing. Source: 2.pdf, p. 464, turn27search1.

### Compilation page 465 | TRIPATHY2022 | T/C/E

Chloride, carbonation, acid and sulphate evidence; Figure 19. Sorptivity fraction layout damaged; adverse acid/porosity outcomes retained. Source: 2.pdf, p. 465, turn27search1.

### Compilation page 466 | TRIPATHY2022 | T/C

High-LOI sulphate expansion and abrasion; Figures 20–22 chloride/carbonation/acid. Chemical resistance is not uniformly improved. Source: 2.pdf, p. 466, turn27search1.

### Compilation page 467 | TRIPATHY2022 | T/C

Impact-resistance discussion and Figures 23–25 sulphate/abrasion/impact. Inconsistent impact trends remain source-specific. Source: 2.pdf, p. 467, turn27search1.

### Compilation page 468 | TRIPATHY2022 | T/C

Electrical resistivity, elevated-temperature response, hydration and gap matrix introduction. Strength drops above 300°C in cited series. Source: 2.pdf, p. 468, turn27search1.

### Compilation page 469 | TRIPATHY2022 | T/C

Research gaps, conclusions, Figure 27 and Table 11 qualitative gap matrix. Combined SCM/SFM and long-term durability remain underexplored. Source: 2.pdf, p. 469, turn27search1.

### Compilation page 470 | TRIPATHY2022 | T

Conclusions and references begin. Combined calcination/grinding favoured by authors; energy and contradictory durability results remain caveats. Source: 2.pdf, p. 470, turn27search1.

### Compilation page 471 | TRIPATHY2022 | T

References continue: primary ash-processing/mechanical studies. Cited titles/DOIs are leads, not independently read full texts. Source: 2.pdf, p. 471, turn27search1.

### Compilation page 472 | TRIPATHY2022 | T

References and historical standards close the review. No claim of current code compliance or universal ash safety is made. Source: 2.pdf, p. 472, turn27search1.

### Compilation page 473 | XIE2018 | T

Repeated article title/abstract; DOI matches Block 19 pp. 320–336. One unique study, second compilation occurrence. Source: 2.pdf, p. 473, turn27search1.

### Compilation page 474 | XIE2018 | T/C

Location Figure 1 and Table 1 sample/stage/section assignments. 20% moisture, mainly 200 kPa confinement; H3-7 at 50 kPa. Source: 2.pdf, p. 474, turn27search1.

### Compilation page 475 | XIE2018 | T/C

Literature context and Figure 2 grain-size panels. Particle-size distributions are caption/text evidence, not digitised curves. Source: 2.pdf, p. 475, turn27search1.

### Compilation page 476 | XIE2018 | T/C

Secondary-loess motivation and sample location/preparation; Figure 2 continuation. Distinct samples are not repeated imaging of one specimen. Source: 2.pdf, p. 476, turn27search1.

### Compilation page 477 | XIE2018 | C

Figure 3 XRD panels for samples. Caption identifies mineralogical evidence; peaks not independently assigned from original images. Source: 2.pdf, p. 477, turn27search1.

### Compilation page 478 | XIE2018 | C

Figure 3 XRD continuation. Figure-only evidence remains visually unverified; no invented phase percentages. Source: 2.pdf, p. 478, turn27search1.

### Compilation page 479 | XIE2018 | T/C

Material ranges, Table 2 mineralogy, triaxial protocol and SEM preparation. Air drying, 2000× SEM and vertical/transverse sections recorded. Source: 2.pdf, p. 479, turn27search1.

### Compilation page 480 | XIE2018 | T/C/E

Radius-based pore classes, C and inverse-circularity R; Figure 5 creep curves. Diameter/radius distinction retained. Source: 2.pdf, p. 480, turn27search1.

### Compilation page 481 | XIE2018 | T/C/E

Directional frequency/entropy definitions and Figure 6 isochronous curves. Entropy normalisation notation requires visual check. Source: 2.pdf, p. 481, turn27search1.

### Compilation page 482 | XIE2018 | C

Figure 7 optical micrographs across stages/sections. Caption identifies panels; no independent visual claims or mineral identification added. Source: 2.pdf, p. 482, turn27search1.

### Compilation page 483 | XIE2018 | C

Figure 8 SEM panel sheet, caption continued on p. 484. Original micrographs unverified; no pixel-level pore measurements performed. Source: 2.pdf, p. 483, turn27search1.

### Compilation page 484 | XIE2018 | T/C

Creep-stage definitions, Figure 8 caption and Figures 9–10 pore counts/areas. Failure criterion 20% axial strain; state-label prose discrepancy noted. Source: 2.pdf, p. 484, turn27search1.

### Compilation page 485 | XIE2018 | T/C

Stress-step/stage explanation, microscopy interpretation and pore number/area trends; Figure 11 directions. Micropores numerous, mesopores largest area. Source: 2.pdf, p. 485, turn27search1.

### Compilation page 486 | XIE2018 | T/C

Table 3 C bins, R and Hm; Figure 12 entropy. Strongest alignment before acceleration, weaker at failure; section-specific values retained. Source: 2.pdf, p. 486, turn27search1.

### Compilation page 487 | XIE2018 | T/C

Shape/roundness histograms Figures 13–14 and microstructural discussion. Larger pores become more elongated; exact graph values not digitised. Source: 2.pdf, p. 487, turn27search1.

### Compilation page 488 | XIE2018 | T/C

Soft/hard particle relocation and mesopore mechanism; Figure 15 fractal dimension. Smoothing before failure and roughening at failure distinguished. Source: 2.pdf, p. 488, turn27search1.

### Compilation page 489 | XIE2018 | T

Conclusions/references close duplicate article. Contradictory maximum-area wording retained; duplicate not counted as independent dataset. Source: 2.pdf, p. 489, turn27search1.

### Compilation page 490 | KIBRIA2018 | T

Title/abstract and rationale for coupled electrical/consolidation measurements. Four specimens and SEM aspect-ratio evidence introduced. Source: 2.pdf, p. 490, turn27search1.

### Compilation page 491 | KIBRIA2018 | T/E

Archie relation, prior work, Table 1 CH soils and modified cell. Kaolinite dominance inferred from FSR, not assumed XRD confirmation. Source: 2.pdf, p. 491, turn27search1.

### Compilation page 492 | KIBRIA2018 | T/C

Two-electrode/porous drainage construction and pressure calibration; Figure 1 cell schematic. Electrode contact monitored through transparent walls. Source: 2.pdf, p. 492, turn27search1.

### Compilation page 493 | KIBRIA2018 | T/C

Saturation/loading/current protocol and powdered SEM preparation. 200–800 kPa regulator pressure differs from calibrated specimen load. Source: 2.pdf, p. 493, turn27search1.

### Compilation page 494 | KIBRIA2018 | T/C

SEM dimension measurement and mechanical/electrical results; Figure 4 e–logP. Preconsolidation pressures and compression indices extracted. Source: 2.pdf, p. 494, turn27search1.

### Compilation page 495 | KIBRIA2018 | T/C

Conductivity/void-ratio relations and before/after aspect ratios; Figure 5. Sample-dependent slopes and tortuosity interpretation distinguished. Source: 2.pdf, p. 495, turn27search1.

### Compilation page 496 | KIBRIA2018 | T/C/E

Surface conductivity, formation factors and cv method; Figure 6. Surface equation extraction damaged; reported 0.025–0.034 mS/m retained. Source: 2.pdf, p. 496, turn27search1.

### Compilation page 497 | KIBRIA2018 | T/C/E

Empirical normalised strain/conductivity relation; Figures 7–8 SEM/aspect ratio. “63%” statistic and dimensional normalisation need clarification. Source: 2.pdf, p. 497, turn27search1.

### Compilation page 498 | KIBRIA2018 | T/C

Derived k equation, Figure 9 Archie fits and conclusions. No reliable general hydraulic/electrical correlation across specimens. Source: 2.pdf, p. 498, turn27search1.

### Compilation page 499 | KIBRIA2018 | C

Figures 10–12 displacement/resistivity-time, cv comparisons and strain relation. Captions identify 111.6, 237.2 and 362.8 kPa example loads; curves unverified. Source: 2.pdf, p. 499, turn27search1.

### Compilation page 500 | KIBRIA2018 | T/C/E

Final conclusions, empirical relation, negative k-correlation result, Figure 13 and references. Article closes exactly at block end. Source: 2.pdf, p. 500, turn27search1.

## Block handoff and audit

- All 100 compilation pages 401–500 have individual ledger entries.
- SHAO2020 closes the record begun in Block 19 on p. 397.
- XIE2018 pp. 473–489 is linked to the duplicate occurrence pp. 320–336; do not double-count its experimental evidence.
- KIBRIA2018 closes on p. 500. No article remains open across this boundary.
- Block 21 starts at p. 501 with the railway sand-hazard article; no content beyond p. 500 is claimed reviewed here.
- Text/caption coverage is complete for this block; original visual, graph and damaged-equation verification remains outstanding.
- This block is not a claim that the entire two-document corpus is complete.
