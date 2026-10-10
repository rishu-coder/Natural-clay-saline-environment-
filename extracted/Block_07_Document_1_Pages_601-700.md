# Block 07: Document 1, compilation pages 601–700

## Evidence status

Source: 1.pdf, enterprise reference turn12search4, compilation page tags 601–700. This is an original analytical extraction of retrieved text and captions, not a verbatim reproduction and not a pixel-verified transcription. No local source PDF was available for rendering. Figures have not been digitised or independently visually verified. Equations with damaged typography and tables with ambiguous cell alignment are flagged rather than guessed. All 100 pages are accounted for in the ledger below; page accounting is not equivalent to complete visual review.

The locally available Block 06 was checked for continuity of format. The reconstruction article ending on compilation page 600 is not counted again here. Eight article records occur in this block, seven complete within the block and one continuing beyond page 700. Record IDs are local identifiers, not independently deduplicated counts across the whole compilation. All substantive source statements below refer to turn12search4 and the compilation pages specified.

## Article inventory

| Record | Compilation pages | Publication | Status |
|---|---|---|---|
| B07-A | 601–610 | F. Bouchelaghem and R. Pusch (2017), Fluid flow and effective conductivity calculations on numerical images of bentonite microstructure. Applied Clay Science 144, 9–18. DOI 10.1016/j.clay.2017.04.023 | Text/caption extraction; mathematical layout damaged |
| B07-B | 611–630 | Abbas Mahboobi, Ali Reza Bagherieh and Farzad Heydari (2023), Experimental Study and Prediction of Water Retention Curves of an Unsaturated Kaolin. DOI 10.1007/s40515-022-00269-9 | Severe character loss in prose; many numerical fields readable; Butterworth equation absent from retrieved text |
| B07-C | 631–638 | In-Mo Lee, Sang-Gyu Sung and Gye-Chun Cho (2005), Effect of stress state on the unsaturated shear strength of a weathered granite. Canadian Geotechnical Journal 42, 624–631. DOI 10.1139/T04-091 | Readable prose; some equations require visual verification |
| B07-D | 639–654 | Partha Narayan Mishra, Yuan Zhang, Md Habibullah Bhuyan and Alexander Scheuermann (2020), Anisotropy in volume change behaviour of soils during shrinkage. Acta Geotechnica 15, 3399–3414. DOI 10.1007/s11440-020-01015-6 | Readable prose and tabulated values; damaged mathematical symbols |
| B07-E | 655–671 | S. K. Vanapalli, D. G. Fredlund and D. E. Pufahl (1999), The influence of soil structure and stress history on the soil–water characteristics of a compacted till. Géotechnique 49(2), 143–159 | Text/caption extraction; measured and extrapolated suction coverage distinguished |
| B07-F | 672–682 | Tadikonda Venkata Bharat and Yagom Gapak (2021), Soil-water characteristic curves of bentonites in isochoric conditions during wetting: measurement and prediction. Canadian Geotechnical Journal 58, 711–721. DOI 10.1139/cgj-2019-0818 | Readable prose; selected parameter cells and powers need checking |
| B07-G | 683–693 | T. Thyagaraj, Sona Rachel Thomas and Amiya Prakash Das (2017), Physico-Chemical Effects on Shrinkage Behavior of Compacted Expansive Clay. International Journal of Geomechanics 17(2), 06016013. DOI 10.1061/(ASCE)GM.1943-5622.0000698 | Text/caption extraction; numerical inconsistencies retained and flagged |
| B07-H | 694–700 | F. Tavenas, J.-Y. Chagnon and P. La Rochelle (1971), The Saint-Jean-Vianney Landslide: Observations and Eyewitnesses Accounts. Canadian Geotechnical Journal 8, opening journal page 463 | Partial record; continues on compilation page 701 |

A–G are seven complete articles; H is an eighth partial article. The ledger is the controlling coverage record.

## B07-A: Image-based bentonite flow and conductivity

### Aim, material and scale hierarchy

The study calculates effective flow properties from a digitised TEM image of hydrated MX-80 bentonite. It distinguishes particle-scale structure, aggregate-scale structure and sample-scale response. The mesoscopic image separates soft gels/voids, dense gels and non-smectite grains. The physical interpretation assigned to these phases is varied between simulations, so a segmented image is not by itself a complete hydraulic model. Source: pp. 601–603.

MX-80 composition is reported as 65–75% montmorillonite, 10–14% quartz, 5–9% feldspars, 2–4% mica/chlorite, 3–5% carbonates/chlorite and 1–3% heavy minerals. The repeated chlorite label is retained as a source feature, not corrected. Buffer blocks are described as compacted at 100 MPa. TEM sections are about 3 × 10⁻² μm thick. Source: p. 602.

### Image processing and numerical representation

The TEM grayscale image is thresholded into three labels: non-smectite grains, dense gels, and soft gels/voids. Contours are imported into a finite-element model. Image phase fractions are 41.6%, 18.2% and 40.2% for soft gels/voids, dense gels and grains respectively; the numerical representation gives 44.6%, 20.2% and 35.2%. The authors attribute the differences to image noise and removal of very small inclusions during meshing. These are material changes in the model geometry, not exact preservation of image fractions. Source: p. 603.

The reported image resolution is approximately 10 nm/pixel. The quarter-cell mesh has 271,156 elements and 143,862 mesh points. A size-convergence investigation is reported, with convergent results for domains larger than two thirds of the illustrated microstructure. This is a convergence statement for this numerical representation, not proof that a single TEM section is a three-dimensional representative volume. Source: p. 603.

### Governing assumptions

Flow in the clay matrix is represented by a homogenised Darcy description. Mesopore flow is represented by steady incompressible Stokes flow. Periodicity, scale separation, no penetration at grains, and continuity of pressure and normal velocity at matrix–mesopore interfaces are imposed. Near-surface viscosity variation is discussed at particle scale, whereas mesopore viscosity is treated as constant because the smallest simulated constrictions are about 0.05 μm. Source: pp. 603–605.

Three macroscopic cases are derived: connected mesopores, disconnected mesopores and no mesopores. In the connected case, matrix flow is neglected relative to mesopore flow. In the disconnected case, transport through the clay matrix links otherwise isolated mesopores. The local matrix is assumed isotropic in the numerical examples, but the effective response can remain anisotropic. Source: pp. 604–606.

### Quantitative results

| Configuration | Transverse result | Longitudinal result | Source |
|---|---:|---:|---|
| Connected soft gels only | Intrinsic permeability 1.041 × 10⁻¹⁷ m²; reported hydraulic conductivity 3.319 × 10⁻¹¹ to 7.735 × 10⁻¹¹ | Approximately zero in the connected-path calculation | pp. 605–606 |
| Connected soft and dense gels | Intrinsic permeability 3.787 × 10⁻¹⁶ m²; reported hydraulic conductivity 1.207 × 10⁻⁹ to 2.683 × 10⁻⁹ | Approximately zero in the connected-path calculation | pp. 605–606 |
| Disconnected mesopores | 0.0950 K_c | 0.1095 K_c | Table 1, p. 606 |
| No mesopores, soft gels only | 0.0215 K_c | Approximately zero | Table 1, p. 606 |
| No mesopores, soft and dense gels | 0.1294 K_c | 4.9667 × 10⁻⁵ K_c | Table 1, p. 606 |

K_c denotes the assigned matrix property in the relevant formulation. The paper uses conductivity/permeability terminology across formulations; do not interchange m² and m/s. The conversion passage uses a density labelled bulk density of 1300 kg/m³ and viscosity 1.8–4 mPa·s. These are reported modelling inputs, not endorsed conversion defaults. Source: p. 605.

For disconnected mesopores, off-diagonal components are approximately 0.00197 K_c and 0.0020 K_c. Principal values are 0.1098 K_c and 0.0947 K_c; principal directions are inclined by about 0.131 rad. Source: p. 606.

Ca-form experimental conductivity is 2 × 10⁻⁹ m/s. The connected configuration including both gel classes gives the preferred agreement. Na-form experimental conductivity is 8 × 10⁻¹¹ m/s, with the connected soft-gel-only case closest; disconnected/no-mesopore cases also give the same order of magnitude. These comparisons are conditional on assigned phase properties, not unique identification of the real pore topology. Source: pp. 607–610.

### Limits and review use

The authors explicitly discuss missing three-dimensional pathways, constant gel conductivity, gel-density heterogeneity and the need for more data. Their suggestion that 2D and 3D results may have similar orders of magnitude is an argument, not direct 3D validation. Narrow necks and preferential paths govern flow; large gel regions may carry little flow. Use this paper for coupling phase identity, connectivity and constitutive properties, rather than a porosity-only conductivity relation. Source: pp. 606–610.

## B07-B: Kaolin retention, density and model transfer

### Experimental scope

Commercial kaolin is tested by pressure plate at dry unit weights 12, 13, 14 and 15 kN/m³ and by filter paper at 12–16 kN/m³. The pressure-plate comparison is limited to suction no greater than 500 kPa. The filter-paper data extend further, but plotted endpoints have not been digitised. Source: pp. 616–620.

Reported properties are LL 49%, PL 29%, PI 20%, 67% particles below 2 μm, kaolinite 79.5%, quartz 8.5%, illite 12%, specific surface 21.1 m²/g and G_s 2.63. USCS classification is printed as ML despite the listed index properties; preserve the reported classification and verify the original chart before reuse. Source: p. 615.

Specimens are statically compacted in 50 mm diameter, 20 mm thick moulds after at least 72 h moisture equilibration. Filter-paper measurements use three Whatman No. 42 papers, at least seven days equilibration and a 0.0001 g balance. Pressure-plate specimens are saturated for 24 h before drying. These are study procedures, not current standard recommendations. Source: pp. 616–617.

### Findings

Increasing dry unit weight increases air-entry suction and suction at a given saturation. Curves have similar slopes and converge at high suction. The authors interpret the lower-suction response as drainage of inter-aggregate pores and the higher-suction response as drainage of intra-aggregate pores. Their approximately 1000 kPa transition is material-specific. Source: pp. 618–620.

At matched dry unit weight, the two methods give similar retention behaviour over their overlapping range. The authors conclude that initial water-content differences and pressure application did not substantially affect retention for this kaolin. This must not be generalised to all clays or all preparation paths. Volume changes must be considered when calculating saturation. Source: p. 620.

### Model calibration and validation

The Wijaya–Leong model is calibrated at 12 kN/m³. Reported parameters are m_1 = 0, m_2 = 14, m_3 = 0.7, s_1 = 1 kPa, s_2,0 = 70 kPa, s_3 = 20,000 kPa, k_2 = 2 and k_3 = 5. The unchanged calibration does not transfer adequately across the full density range, including negative predicted water contents at higher density. Source: pp. 621–623.

The authors modify the transition suction parameter using its relationship with void ratio. Figure 10 prints a fitted relationship with coefficient 8181.8, exponent −4.255 times the horizontal variable and R² = 0.9797. The horizontal variable is void ratio. The precise equation typography should be checked visually before implementation; no raw points are extracted. Source: p. 624.

A Butterworth-type alternative is also tested with reported constants T = 0.02 and a = 0.55. The equation itself is missing from the retrieved text. Do not reconstruct it from a generic filter formula. R² values in Figure 12 are readable but their association with individual curves is ambiguous in the flattened text; no curve-specific mapping is asserted. Source: pp. 626–627.

### Review use and limits

Use this study as evidence that fitting one retention curve does not establish transferability across density. The density-dependent transition parameter improves predictions for the tested kaolin. The reported equivalence of measurement methods applies to the overlap actually measured; broader concurrence is anticipated by the authors, not demonstrated. Source: pp. 620–628.

## B07-C: Stress-dependent retention and unsaturated strength

### Material and tests

A Korean weathered-granite residual soil is classified SM, non-plastic, with G_s 2.65, maximum dry unit weight 18.64 kN/m³, optimum water content 10% and 12.4% passing No. 200 sieve. Specimens are reconstituted at 90% relative compaction, porosity 0.358. Source: pp. 632–633.

Retention is measured using tempe cells, pressure plates and a confining-pressure-controlled extractor. The modified extractor covers 0–500 kPa suction and uses a 550 kPa air-entry disk. Consolidated-drained triaxial tests use a strain rate of 0.0001%/s. Apparatus corrections address leakage, diffusion, bubbles and pressure/temperature effects using an acrylic dummy specimen. Source: pp. 633–634.

### Findings and parameters

At a given suction, increasing net confining stress increases retained water and saturation, and flattens the curve beyond air entry. The curves are almost identical above about 1500 kPa. The authors interpret this as stress sensitivity of macropores and reduced sensitivity of the smaller-pore/contact-water regime. Source: pp. 633–635.

| Net confining stress, kPa | a, kPa | n | m | Residual parameter ψ_r, kPa |
|---:|---:|---:|---:|---:|
| 0 | 3.2935 | 5.5878 | 0.3087 | 12.9 |
| 100 | 7.1951 | 3.3159 | 0.3967 | 40.2 |
| 200 | 13.2882 | 2.4237 | 0.4797 | 92.7 |
| 300 | 22.4849 | 2.2241 | 0.5165 | 161.3 |

Source: Table 3, p. 636. These are fitted retention parameters, not directly measured pore sizes.

Strength predictions using only the zero-net-stress retention curve differ from experimental results. Using stress-dependent retention improves agreement. The modified model relates air-entry value to net normal stress and adds a stress-sensitive suction contribution. The printed air-entry relation is AEV = AEV_I + AEV_S(σ_n − u_a), with AEV_I = 2.3 kPa, AEV_S = 0.014, κ = 1.34 and λ = 0.001. Source: pp. 636–637.

The piecewise strength equation is not transcribed here because flattened mathematical typography is ambiguous. The authors explicitly limit the proposed relation to the low-suction regime where saturation changes with net stress. This is not a universal strength law for clay. Source: pp. 637–638.

## B07-D: Shrinkage anisotropy and geometry factor

### Scope and methods

Commercial kaolin and Port of Brisbane dredged mud are dried from initially saturated conditions. Diameter, height and mass are monitored to obtain diametrical, longitudinal and volumetric strains. Laboratory temperature is 22.5 ± 1.5°C. Tests vary mould size and side-surface covering; published saline-kaolin data supplement the new tests. Source: pp. 639–645.

Mould dimensions are approximately: small 6.7 cm diameter × 1.5 cm height; medium 9.5 × 2.0 cm; large 9.5 × 4.9 cm. Side covering uses plastic wrap. Saline datasets use NaCl and KCl at 0.2–1.0 mol/kg. None of the specimens in the reported investigation exhibited cracking. Source: pp. 643–645, 649.

Kaolin LL/PL are 90/36%, versus 54/18% for dredged mud. Specific gravities are 2.62 and 2.55. Laser-analysis fractions below 2 μm are 7% and 12%, respectively. These are different kaolin properties and a different sizing method from B07-B; do not merge the datasets under a generic kaolin label. Source: p. 643.

### Geometry and interpretation

For a cylindrical specimen, volume follows diameter squared times height. The representative static geometry factor relates fractional volume change to fractional height change. The article distinguishes this representative factor from separate directional factors and from formulations assuming equal diametrical and longitudinal strains. Geometry-factor interpretation depends on specimen geometry, no swelling and no cracking. Source: pp. 641–642.

A factor near 1 indicates vertical-only shrinkage in the stated framework. Intermediate values indicate anisotropic shrinkage, but directional strain ratios are needed to determine the dominant contribution. Pure diametrical shrinkage with zero longitudinal strain makes the height-based factor undefined. Source: pp. 641–642.

### Findings

Longitudinal strains are generally larger than diametrical strains. As drying progresses, the relative longitudinal contribution decreases while the diametrical contribution increases. Geometry-factor evolution is approximately sigmoidal, starting near 1 and reaching a plateau. The plateau is not the shrinkage limit: for the representative kaolin example it occurs around 51% gravimetric moisture content, whereas the shrinkage limit is around 35–36%. Source: pp. 645–652.

| Specimen | Reported fitted plateau parameter b | R | RMSE |
|---|---:|---:|---:|
| Kaolin, small | 1.831 | 0.977 | 0.070 |
| Kaolin, medium | 1.868 | 0.963 | 0.071 |
| Kaolin, large | 2.009 | 0.991 | 0.039 |
| Kaolin, large with side cover | 2.227 | 0.971 | 0.099 |
| Dredged mud, small | 1.963 | 0.983 | 0.064 |
| Dredged mud, medium | 2.046 | 0.993 | 0.040 |
| Dredged mud, large | 2.389 | 0.991 | 0.056 |
| Dredged mud, large with side cover | 2.776 | 0.850 | 0.243 |

Source: Table 3, p. 650. R is reported as a correlation coefficient, not R². The side-covered large dredged-mud fit is weaker than the other listed fits.

Larger moulds and side covering increase the plateau factor. KCl concentration generally increases it, while NaCl concentration generally decreases it. Exceptions occur at high concentration and low fluid content, with salt precipitation discussed. Sample placement/remoulding and ionic effects are not isolated. Source: pp. 647–650.

### Review use

The paper supports pairing a shrinkage characteristic curve with directional strains and a moisture-dependent geometry factor. Total volume change alone does not describe directional deformation. Crack susceptibility is discussed, but cracks were not observed; it is not a direct crack-initiation dataset. Microstructural explanations are proposed and require further supporting investigation. Source: pp. 649–652.

## B07-E: Compacted till, preparation fabric and stress history

### Material and preparation

Indian Head sandy clay till is classified CL. It contains 28% sand, 42% silt and 30% clay; LL is 35.5%, PL 16.8%, and solid relative density 2.73. The clay fraction is predominantly calcium montmorillonite. Source: p. 659.

| Preparation state | Initial water content | Dry density, Mg/m³ | C_c | C_s |
|---|---:|---:|---:|---:|
| Dry of optimum | 13% | 1.73 | 0.16 | 0.016 |
| Optimum | 16.3% | 1.80 | 0.10 | 0.017 |
| Wet of optimum | 19.2% | 1.77 | 0.08 | 0.010 |

Source: pp. 660–661. Equivalent pressures 0, 25, 100 and 200 kPa are imposed through loading/unloading histories. Equivalent pressure is the loading-branch pressure corresponding to the final void ratio, not necessarily the maximum historical load. Source: p. 660.

Pressure-plate measurements cover 0–1500 kPa. Desiccator measurements extend to about 300,000 kPa; the conceptual/full fitted curve extends to 1,000,000 kPa. Do not describe the upper conceptual endpoint as a direct measurement. Saturation calculations use the void ratio at equivalent pressure; subsequent volume changes are neglected after being judged small for this till. Source: pp. 661–662.

### Findings

Dry-of-optimum specimens have a more aggregated macrostructure, steeper low-suction desaturation and greater stress-history sensitivity. Wet-of-optimum specimens have flatter curves and relatively weak stress-history sensitivity over the tested equivalent-pressure range. At equal void ratio, air-entry values still differ with preparation state. Source: pp. 663–665.

| Preparation | AEV at equivalent pressure 0 kPa | AEV at 100 kPa | AEV at 200 kPa |
|---|---:|---:|---:|
| Dry of optimum | 3.5 kPa | 15 kPa | 36 kPa |
| Optimum | 25 kPa | 80 kPa | 100 kPa |
| Wet of optimum | 80 kPa | 90 kPa | 100 kPa |

Source: Figures 6–8 captions/labels, pp. 664–665. Values are printed labels, not digitised estimates.

At high suction the curves converge. The text reports similar behaviour in the measured 20,000–300,000 kPa range and discusses extension to 1,000,000 kPa. A phrase on p. 665 describes the inter-aggregate structure as similar at high suction; retain it as the authors' interpretation rather than treating convergence as direct imaging of unchanged structure. Source: pp. 665–671.

Individually compacted specimens at different water contents do not necessarily trace the drying curve of one specimen. Similar water content, density and stress conditions improve correspondence, but equal void ratio alone does not ensure identical fabric. Source: pp. 666–670.

### Review use and caution

This study supplies a counterpoint to B07-B: preparation water content and stress history matter for the till, while matched-density kaolin showed little method-related difference in its measured overlap. The materials, paths and density ranges differ. A residual-state graphical construction is proposed, but the authors note difficulty for expansive/slurried soils without a distinct curve break. Source: pp. 658–659, 669–671.

## B07-F: Isochoric bentonite wetting and approximate prediction

### Experimental design and properties

Four Indian bentonites B1–B4 are tested at dry densities 1.4, 1.6 and 1.8 Mg/m³ under volume restraint. Osmotic measurements cover 20–1600 kPa; vapour equilibrium covers 2–40 MPa. Initial hygroscopic-state suction supplies higher-suction endpoints. Specimens are 38 mm diameter × 20 mm length. Osmotic equilibration takes 12–14 days; vapour tests take several weeks depending on material and environment. Source: pp. 672–675.

| Property | B1 | B2 | B3 | B4 |
|---|---:|---:|---:|---:|
| Clay-size fraction, % | 62 | 69 | 78 | 84 |
| LL, % | 175 | 296 | 393 | 597 |
| PL, % | 27 | 46 | 50 | 51 |
| G_s | 2.76 | 2.76 | 2.77 | 2.77 |
| Specific surface, m²/g | 380 | 465 | 530 | 560 |
| CEC, meq/100 g | 38.8 | 55.2 | 71.7 | 108.8 |
| Montmorillonite, % | 39 | 42 | 55 | 61 |

Source: Table 1, p. 673. Initial suction at 1.4 Mg/m³ is 63.8, 71.5, 75 and 80.4 MPa for B1–B4, respectively, varying by no more than about 2% when density increases to 1.8 Mg/m³. Source: p. 674.

### Findings and model

Dry-end gravimetric retention above about 10 MPa is relatively insensitive to compaction density. At lower suction, loosely compacted specimens accommodate more water; high-density specimens show a smaller increment. Plasticity influences retention, with its effect decreasing as density increases. These observations are for isochoric wetting, not free-swelling drying. Source: pp. 675–676.

The extended modified Kovács model combines capillary and adhesion contributions. Inputs include specific surface, void ratio, solid density and liquid limit. Empirical parameters are fitted by modified particle swarm optimisation and correlated with dry density. Source: pp. 674–679.

Saturation calculated with conventional water density exceeds 100% at low suction. The authors attribute this to water-density effects, acknowledge unresolved interpretation and cap saturation at 100% for parameter fitting. This is a modelling adjustment in the source, not a new measured saturation value. Preserve raw and adjusted representations separately. Source: pp. 675–678.

The proposed model cannot predict low-suction gravimetric water-content increments from a constant 100% saturation without water-density adjustment. A Fredlund–Xing fit is used to produce a smooth water-content curve using higher-suction predicted points and saturated water content. Source: p. 679.

### Validation and limitations

GMZ and FEBEX comparisons are generally satisfactory within the scatter discussed. The paper reports errors below about 20% in water content in its validation discussion. Granulated MX80 is overpredicted at high suction, attributed to smaller accessible hydration surface; the conclusion excludes granulated bentonites from applicability of the proposed parameter procedure. Source: pp. 679–681.

The model cannot capture wetting-induced pore-size changes. Table 2 contains a B4 parameter at 1.6 Mg/m³ printed in retrieved text as 9.74 × 10⁻³, unlike nearby values around 10⁻³ with different coefficients; do not silently change its exponent. Exact powers and formula typography need visual checking before coding. Source: pp. 678–681.

## B07-G: Chemical history and shrinkage of expansive clay

### Material and paths

Chennai expansive soil is montmorillonite-dominant, classified CH, with LL 81%, PL 25%, shrinkage limit 9%, G_s 2.72, CEC 60.80 meq/100 g and 65/23/12% clay/silt/sand. Optimum water content is 27% and maximum dry unit weight 13.83 kN/m³. Source: p. 684.

Specimens are compacted at w = 27%, e = 0.93 and S_r = 79%, with initial matric suction 1722 kPa. They swell for 15 days under 6.25 kPa vertical stress in distilled water, 0.4 M or 4.0 M NaCl, or 0.4 M or 4.0 M CaCl₂, then air-dry to constant mass. Three identical specimens are prepared per series. SEM specimens are freeze-dried at compacted/swollen states and gold-coated. Source: pp. 685–686.

### Swollen-state results

| Series | Inundating fluid | Induced osmotic suction, kPa | Swell/compression, % | Swollen w, % | Swollen e |
|---|---|---:|---:|---:|---:|
| D | Distilled water | 100 | 13.7 | 43.8 | 1.19 |
| N1 | 0.4 M NaCl | 1863 | 12.7 | 42.7 | 1.17 |
| N2 | 4.0 M NaCl | 19701 | 4.2 | 36.9 | 1.01 |
| C1 | 0.4 M CaCl₂ | 2866 | 12.6 | 42.4 | 1.15 |
| C2 | 4.0 M CaCl₂ | 29624 | −2.1 | 32.6 | 0.89 |

Source: Table 2, p. 685. Negative C2 response is compression, not swelling. Ion exchange increases exchangeable sodium in NaCl-treated specimens and calcium in CaCl₂-treated specimens. Source: p. 686.

### Shrinkage and microstructure

The source describes structural, primary and residual shrinkage. Primary shrinkage supplies most of the volume change. Transition to primary shrinkage occurs around 35–40% water content for D/N1/C1 and 26–30% for N2/C2; transition to residual shrinkage occurs around 8–12%. Source: p. 689.

The authors report persistent double structure after swelling and drying, enhanced aggregation with chemical treatment, and suppression of double layers. High NaCl concentration leaves a larger residual void ratio than lower NaCl concentration, attributed to salt precipitation preventing closer packing. CaCl₂-treated material is more densely arranged at the dry state. These are SEM-supported source interpretations, not measured pore-network reconstructions. Source: pp. 686–692.

Table 3 prints total shrinkage 36.3%, 42.4%, 31.5%, 35.4% and 33.0% for D, N1, N2, C1 and C2. The C2 row also prints e_s = 0.89, e_ss = 0.80, e_ps = 0.30 and e_rs = 0.30, but its listed stage percentages do not align straightforwardly with those endpoints. Retain the discrepancy and verify the original table before quantitative reuse; no repaired row is supplied. Source: p. 689.

### Fitting and limits

Modified van Genuchten and Fermi functions fit the shrinkage curves. Adjusted R² ranges are reported as 0.9904–0.9991 with end constraints and 0.9962–0.9994 without them. The table on p. 691 contains the unconstrained fitted parameters. Good fit is not independent validation of a chemical-mechanical constitutive law. Source: pp. 691–692.

The source calls for further study of simultaneous chemical effects and wet–dry cycles on swelling, shrinkage and hydraulic conductivity. The experiment is a swelling-to-drying path, not a repeated-cycle hydraulic-conductivity validation. Source: p. 692.

## B07-H: Saint-Jean-Vianney landslide, partial record

The article begins on p. 694 and continues beyond this block. It reports observations and eyewitness accounts following the 4 May 1971 landslide. The authors explicitly state that detailed geotechnical investigation had not been completed and that the opening report does not establish the causes. Source: pp. 694–695.

The opening account reports 40 homes destroyed and 31 deaths, an affected area about 268,000 m² and estimated displaced volume about 6.9 million m³. The English abstract's volume exponent is damaged, while the French abstract explicitly gives millions of cubic metres. Retain the estimate as reported, not a surveyed exact volume. Source: p. 694.

The site lies within an older landslide crater. A typical local section is described as 21–30 m of older slide debris above undisturbed clay and bedrock around 60 m depth. The new slide is suggested to involve mainly older debris; this is an initial interpretation. Source: p. 695.

Rainfall, thaw and temporary flooding precede the event. The article reports rainfall totals of 0.71 inches for 21–24 April and 0.73 inches for 3–4 May. These observations do not by themselves prove the trigger. A smaller prior slide is reported as occurring on 24 April, but its date is not confirmed by a written record. Source: pp. 696, 700.

Page 700 contains subjective eyewitness reports and the authors' estimated early progression. The distinction between testimony, photographic localisation and inferred timing must be retained. Do not use anecdotal animal behaviour as an established warning indicator. Detailed progression and later mechanism discussion are outside this block and are not extracted here. Source: p. 700.

## Cross-study synthesis for literature-review development

1. **Density is not a universal sufficient state variable.** B07-B shows density-controlled kaolin retention in its tested range; B07-E demonstrates different till air-entry values at similar void ratios because preparation fabric and history differ. B07-F concerns isochoric wetting and distinguishes accessible hydration surface from nominal specific surface. This is a synthesis of material- and path-specific evidence, not a universal ranking of mechanisms.
2. **Topology and phase physics must be considered together.** B07-A changes flow predictions by changing gel participation even on the same image geometry. B07-F cannot capture evolving pore sizes and excludes granulated material from its parameter procedure. A pore image or porosity value alone is insufficient to reproduce these model assumptions.
3. **Volume measurement matters.** B07-B cautions about volume changes in saturation calculations; B07-D shows why total shrinkage misses directionality; B07-F separates raw saturation estimates from capped modelling values. These are distinct measurement/model issues and should not be combined into one correction rule.
4. **Chemical history is a state variable, not a nuisance label.** B07-G links fluid type, concentration, ion exchange and precipitation to swelling and drying paths. B07-D finds contrasting NaCl/KCl trends but cannot isolate remoulding from ionic effects. A simple monotonic salinity–shrinkage relation is not supported across both studies.
5. **Fit, validation and observation have different evidential weight.** B07-B demonstrates failed parameter transfer; B07-C restricts a strength model to low suction; B07-G reports strong curve fits without repeated-cycle hydraulic validation; B07-H is explicitly preliminary observation rather than an established causal explanation.

## Equation and data reuse register

| Item | Status | Safe reuse |
|---|---|---|
| B07-A conductivity tensors and local boundary-value equations | Flattened mathematical typography | Conceptual formulation and printed scalar results only; visually verify before implementation |
| B07-B transition equation | Partly readable, layout damaged | Parameter definitions and calibration values; verify signs/subscripts |
| B07-B Butterworth equation | Not present in retrieved text | Constants only; no reconstructed equation |
| B07-C piecewise strength relation | Mathematical grouping ambiguous | Air-entry linear relation and parameter table; verify strength formula |
| B07-D geometry-factor expressions | Definitions clear, some symbols damaged | Geometry interpretation; check exact equation before coding |
| B07-F MK relations and density correlations | Some powers/units ambiguous | Conceptual capillary/adhesion decomposition; visual check for code |
| B07-G shrinkage functions | Flattened fractions/exponents | Fitting outcomes and definitions; check exact formula |
| B07-G Table 3 C2 row | Internal mismatch in extracted endpoints/stages | Preserve printed values and flag; no silent correction |
| B07-H meteorological table | Row alignment lost | Narrative totals only; no reconstructed daily series |

## Page-by-page evidence ledger

Each entry records retrieved text/caption content. A figure-only or damaged page is explicitly limited. No entry claims independent pixel inspection.

### Compilation page 601

Article A opens: multiscale conductivity from hydrated MX-80 microstructure; gel participation and mesopore connectivity are central modelling variables. Source: turn12search4, page 601.

### Compilation page 602

Material composition, TEM preparation and scale hierarchy; dense/soft gels and grains are assigned alternative hydraulic roles. Source: turn12search4, page 602.

### Compilation page 603

Thresholding and finite-element mesh; image/model phase fractions differ. Figure 1 is caption-level evidence only. Source: turn12search4, page 603.

### Compilation page 604

Darcy matrix flow, Stokes mesopore flow, interface conditions and disconnected-mesopore upscaling; equation layout is damaged. Source: turn12search4, page 604.

### Compilation page 605

Connected/no-mesopore formulations and numerical cases; scalar intrinsic permeabilities are readable, tensor equations need visual checking. Source: turn12search4, page 605.

### Compilation page 606

Preferential paths and narrow necks; Table 1 gives configuration-dependent results and non-negligible anisotropy. Source: turn12search4, page 606.

### Compilation page 607

2D/3D limitations and Ca/Na experimental comparisons; agreement depends on which gels carry flow. Source: turn12search4, page 607.

### Compilation page 608

Conclusion begins; Figure 4 presents disconnected-case local fields in captions, without digitised field values. Source: turn12search4, page 608.

### Compilation page 609

Conclusion continues; Table 2 gives Ca-clay results, Figures 5–6 describe no-mesopore fields. Source: turn12search4, page 609.

### Compilation page 610

Constant gel properties and future 3D reconstruction are limitations; Table 3 gives Na-clay results; references close Article A. Source: turn12search4, page 610.

### Compilation page 611

Article B opens: kaolin retention experiments and density-dependent prediction; prose has systematic character loss. Source: turn12search4, page 611.

### Compilation page 612

Retention background and density/water-content/stress influences; cited literature is not a new experimental dataset. Source: turn12search4, page 612.

### Compilation page 613

Volume-change issues and measurement-method motivation; distinguish authors’ questions from demonstrated outcomes. Source: turn12search4, page 613.

### Compilation page 614

Materials and grain-size method; Figure 1 caption identifies kaolin grading, but no curve points are digitised. Source: turn12search4, page 614.

### Compilation page 615

Table 1 properties and three-zone model definitions; reported ML classification is retained with a verification flag. Source: turn12search4, page 615.

### Compilation page 616

Transition/model equations and specimen preparation; mathematical typography is incomplete. Source: turn12search4, page 616.

### Compilation page 617

Filter-paper and pressure-plate procedures; apparatus photographs/captions do not supply calibration datasets. Source: turn12search4, page 617.

### Compilation page 618

Pressure-plate curves for 12–15 kN/m³; increasing density raises air-entry suction. Source: turn12search4, page 618.

### Compilation page 619

Filter-paper curves for 12–16 kN/m³; dual-porosity interpretation and high-suction convergence. Source: turn12search4, page 619.

### Compilation page 620

Method comparison limited to pressure-plate range up to 500 kPa; volume changes affect saturation calculation. Source: turn12search4, page 620.

### Compilation page 621

Figure 7 printed AEV labels and Table 2 calibration parameters; values are source labels, not digitisation. Source: turn12search4, page 621.

### Compilation page 622

Calibration at 12 kN/m³ and failed wider-density validation; fixed transition suction is identified as a weakness. Source: turn12search4, page 622.

### Compilation page 623

Figure 9 shows validation comparisons including negative model water contents; no plotted data series reconstructed. Source: turn12search4, page 623.

### Compilation page 624

AEV–void-ratio relation and modification; printed fit coefficient/exponent require visual equation verification. Source: turn12search4, page 624.

### Compilation page 625

Figure 11 modified predictions at different densities; captions identify comparisons, not independent validation statistics. Source: turn12search4, page 625.

### Compilation page 626

Butterworth alternative and conclusion; constants readable but equation absent from retrieved text. Source: turn12search4, page 626.

### Compilation page 627

Figure 12 model comparisons and R² labels; curve-to-statistic mapping is ambiguous. Source: turn12search4, page 627.

### Compilation page 628

Conclusion, notation and references; preserve model parameter definitions despite corrupted prose. Source: turn12search4, page 628.

### Compilation page 629

Reference list; cited studies are contextual references, not additional extracted article records. Source: turn12search4, page 629.

### Compilation page 630

References and publication note close Article B; no new experimental result. Source: turn12search4, page 630.

### Compilation page 631

Article C opens: net stress changes retention and unsaturated strength of weathered granite. Source: turn12search4, page 631.

### Compilation page 632

Strength/retention formulations and specimen preparation; distinguish saturated parameters from suction-dependent terms. Source: turn12search4, page 632.

### Compilation page 633

Apparatus, corrections and stress-dependent retention; Table 1 soil properties and Figure 1 grading. Source: turn12search4, page 633.

### Compilation page 634

Table 2 specimen dimensions and CPCE schematic caption; no direct pixel verification of apparatus. Source: turn12search4, page 634.

### Compilation page 635

Stress–strain and failure-envelope discussion; Figure 3 stress-dependent retention comparisons. Source: turn12search4, page 635.

### Compilation page 636

Table 3 fitted retention parameters and Figures 4–7; one-curve strength prediction differs from measurements. Source: turn12search4, page 636.

### Compilation page 637

Modified low-suction strength model and Table 4 parameters; exact piecewise equation needs visual checking. Source: turn12search4, page 637.

### Compilation page 638

Conclusions and references close Article C; model applicability remains soil- and suction-range-specific. Source: turn12search4, page 638.

### Compilation page 639

Article D opens: shrinkage anisotropy characterised by geometry factors and directional strains. Source: turn12search4, page 639.

### Compilation page 640

Background and motivation; total shrinkage curves alone do not describe directional variability. Source: turn12search4, page 640.

### Compilation page 641

Cylindrical geometry framework; representative factor differs from equal-direction-strain assumptions. Source: turn12search4, page 641.

### Compilation page 642

Table 1 geometry-factor interpretation, assumptions and undefined pure-diametrical case. Source: turn12search4, page 642.

### Compilation page 643

Kaolin/dredged-mud properties, mould sizes, covering and salinity methods; temperature and direct dimensional measurements. Source: turn12search4, page 643.

### Compilation page 644

Experimental-method and reproducibility figure captions; no raw repeatability series digitised. Source: turn12search4, page 644.

### Compilation page 645

Strain evolution and Table 2 test inventory; saline datasets are drawn from earlier published tests. Source: turn12search4, page 645.

### Compilation page 646

Geometry-factor growth/plateau and material comparison; Figure 3 size/material comparisons. Source: turn12search4, page 646.

### Compilation page 647

Mould-size and side-cover effects; plateau increases with greater diametrical contribution. Source: turn12search4, page 647.

### Compilation page 648

KCl salinity effects and fluid-content treatment; high-concentration precipitation complicates ordering. Source: turn12search4, page 648.

### Compilation page 649

Contrasting NaCl trend and remoulding confounding; no specimens cracked in the reported investigation. Source: turn12search4, page 649.

### Compilation page 650

Directional strain contributions and Table 3 fitted parameters; R is correlation coefficient, not R². Source: turn12search4, page 650.

### Compilation page 651

Shrinkage-limit distinction; geometry-factor plateau around 51% versus shrinkage limit around 35–36% in the example. Source: turn12search4, page 651.

### Compilation page 652

Synthesis/conclusions: directional strain information should accompany shrinkage curves; Figure 8 links regimes. Source: turn12search4, page 652.

### Compilation page 653

Acknowledgements and references; reference numbering around model attribution needs checking before formal citation. Source: turn12search4, page 653.

### Compilation page 654

References close Article D; no new measurement dataset. Source: turn12search4, page 654.

### Compilation page 655

Article E opens: preparation water content and stress history influence compacted-till retention. Source: turn12search4, page 655.

### Compilation page 656

Conceptual phase relationships and review motivation; broad unsaturated-property discussion. Source: turn12search4, page 656.

### Compilation page 657

AEV, desaturation zones and Figure 1 conceptual retention; schematic is not measured pore topology. Source: turn12search4, page 657.

### Compilation page 658

Residual-state construction and high-suction interpretation; matric versus total suction methods distinguished. Source: turn12search4, page 658.

### Compilation page 659

Indian Head till properties and preparation; residual construction may be unsuitable for continuously desaturating expansive soils. Source: turn12search4, page 659.

### Compilation page 660

Equivalent-pressure loading/unloading definition and example; do not equate equivalent pressure with prestress. Source: turn12search4, page 660.

### Compilation page 661

Pressure-plate procedure, preparation matrix and compression/swelling indices; later volume changes neglected for this till. Source: turn12search4, page 661.

### Compilation page 662

Desiccator technique and salt/humidity table; high-suction measurements are total suction. Source: turn12search4, page 662.

### Compilation page 663

Preparation fabric and desaturation; Table 4 individually compacted specimens are not one specimen’s drying path. Source: turn12search4, page 663.

### Compilation page 664

Dry-of-optimum stress-history effects; printed AEV labels increase with equivalent pressure. Source: turn12search4, page 664.

### Compilation page 665

Optimum/wet-of-optimum comparisons and high-suction convergence; Figures 7–8 labels are readable. Source: turn12search4, page 665.

### Compilation page 666

Equal void ratio does not ensure identical structure; Figures 9–10 compare AEV and retention. Source: turn12search4, page 666.

### Compilation page 667

High-suction curves at equivalent pressures 100/200 kPa; no graph points digitised. Source: turn12search4, page 667.

### Compilation page 668

Individually compacted versus drying-path comparisons; preparation water content creates different structures. Source: turn12search4, page 668.

### Compilation page 669

Matched-state correspondence and conclusions begin; void-ratio range is limited. Source: turn12search4, page 669.

### Compilation page 670

Conclusions and individually compacted data plots; preparation/history dominate the studied low-suction response. Source: turn12search4, page 670.

### Compilation page 671

Conclusions/references close Article E; wider-soil generalisation is proposed, not tested across all fine-grained soils. Source: turn12search4, page 671.

### Compilation page 672

Article F opens: four bentonites, three densities and isochoric wetting; extended MK prediction. Source: turn12search4, page 672.

### Compilation page 673

Osmotic technique, material properties and Table 1; specimen/cell details and equilibration. Source: turn12search4, page 673.

### Compilation page 674

Vapour equilibrium, initial suction endpoints and capillary/adhesion theory; units/powers need careful checking. Source: turn12search4, page 674.

### Compilation page 675

Measured retention trends and saturation exceeding 100% with conventional water density. Source: turn12search4, page 675.

### Compilation page 676

Water-density interpretation and capped saturation used for fitting; raw and adjusted representations differ. Source: turn12search4, page 676.

### Compilation page 677

Figures 4–5 plasticity and raw saturation comparisons; figure labels/captions only, no numerical digitisation. Source: turn12search4, page 677.

### Compilation page 678

Optimisation and Table 2 MK parameters; suspect B4 exponent retained, not repaired. Source: turn12search4, page 678.

### Compilation page 679

Density correlations, water-content conversion limitation and GMZ validation discussion. Source: turn12search4, page 679.

### Compilation page 680

MX80 granulation limitation and FEBEX validation; accessible surface differs from nominal input surface. Source: turn12search4, page 680.

### Compilation page 681

Conclusions exclude granulated bentonites from parameter-procedure applicability; references begin. Source: turn12search4, page 681.

### Compilation page 682

References close Article F; no new independent experiments. Source: turn12search4, page 682.

### Compilation page 683

Article G opens: chemical effects on expansive-clay shrinkage; online publication 2016, journal issue 2017. Source: turn12search4, page 683.

### Compilation page 684

Double-structure discussion and soil properties; source sieve unit is corrupted and not corrected. Source: turn12search4, page 684.

### Compilation page 685

Swelling/drying paths and Table 2; C2 undergoes net compression, not swelling. Source: turn12search4, page 685.

### Compilation page 686

SEM preparation and chemical effects on swelling/ion exchange; source interpretations separated from direct imaging metrics. Source: turn12search4, page 686.

### Compilation page 687

SEM montage caption identifies swollen/dry states for D/N1/N2/C1/C2; images not independently visually inspected. Source: turn12search4, page 687.

### Compilation page 688

Osmotic-suction formulation and e–w plots; exact mathematical notation requires checking. Source: turn12search4, page 688.

### Compilation page 689

Shrinkage regimes, transitions and Table 3; C2 stage/endpoints mismatch flagged. Source: turn12search4, page 689.

### Compilation page 690

NaCl versus CaCl₂ comparisons and Figures 6–7; cation/induced-suction effects discussed. Source: turn12search4, page 690.

### Compilation page 691

Curve-fitting formulations and Table 4; flattened fractions/exponents not suitable for direct coding. Source: turn12search4, page 691.

### Compilation page 692

Fit statistics and conclusions; chemical cycles and hydraulic-conductivity effects remain further-study needs. Source: turn12search4, page 692.

### Compilation page 693

References close Article G; cited microstructural studies not separately counted. Source: turn12search4, page 693.

### Compilation page 694

Article H opens: preliminary landslide observations, impact estimates and explicit causal limitations. Source: turn12search4, page 694.

### Compilation page 695

Geological setting, old crater and stratigraphy; debris involvement is a preliminary interpretation. Source: turn12search4, page 695.

### Compilation page 696

Meteorological narrative, thaw and flooding; temporal association is not proof of triggering. Source: turn12search4, page 696.

### Compilation page 697

Figure 2 ancient-slide location/limits; caption only, no mapped boundaries extracted. Source: turn12search4, page 697.

### Compilation page 698

Image-dominant page with no substantive readable caption in retrieval; no visual interpretation invented. Source: turn12search4, page 698.

### Compilation page 699

Image-dominant page with no substantive readable caption in retrieval; no map/photograph measurements extracted. Source: turn12search4, page 699.

### Compilation page 700

Meteorological table alignment damaged; prior-slide date unconfirmed; subjective testimony and inferred initiation timing; article continues. Source: turn12search4, page 700.

## Verification gaps and handover

- No source PDF bytes were available locally, so no rendering, OCR comparison or pixel-level inspection was performed.
- Retrieval supplied readable text or captions for most pages; pp. 698–699 remain image-dominant without substantive text.
- Equations and graph series are not claimed as fully extracted. Specific damaged equations and numerical discrepancies are listed above.
- Page tags, article boundaries and the page-700 continuation were checked against opened source content. A keyword-finding result returned unrelated pages and was rejected as unreliable for boundary verification.
- A–G are seven complete article records; H is an eighth partial record. Earlier duplicate history has not been revalidated.
- Next block begins at compilation page 701, continuing the Saint-Jean-Vianney article. Do not count that continuation as a new article.
- All source facts in this document are grounded in enterprise reference turn12search4 with compilation-page locators. Cross-study review-use statements are explicitly analytical synthesis, not additional experimental findings.
