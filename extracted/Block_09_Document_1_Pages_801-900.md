# Block 09: Document 1, compilation pages 801–900

## Evidence status

Source: 1.pdf, enterprise reference turn14search4. This deliverable reviews retrieved text and captions for compilation pages 801–900, not printed journal page numbers. It is an original analytical extraction, not a verbatim reproduction. Figures have not been rendered, visually verified or digitised. Equations with flattened notation, damaged powers and ambiguous table cells are not reconstructed. The 100-entry ledger is an accounting of text/caption coverage, not a claim of complete visual inspection.

Block 8's granular reconstruction article continues through page 806. The anisotropy article beginning at page 873 remains open at page 900; its conclusions and references lie outside this block. Six local article records occur: one incoming continuation, four complete articles and one outgoing partial article. Earlier duplicate history has not been independently revalidated.

## Article inventory

| ID | Compilation pages | Article | Coverage |
|---|---|---|---|
| B09-A | 801–806 | Wang, Frost and Lai (2004), Three-Dimensional Digital Representation of Granular Material Microstructure from X-Ray Tomography Imaging; Journal of Computing in Civil Engineering 18(1), 28–35 | Continuation of B08-G; closes here |
| B09-B | 807–814 | Pires et al. (2008), Micromorphological analysis to characterize structure modifications of soil samples submitted to wetting and drying cycles; Catena 72, 297–304; DOI 10.1016/j.catena.2007.06.003 | Complete |
| B09-C | 815–827 | Lapierre, Leroueil and Locat (1990), Mercury intrusion and permeability of Louiseville clay; Canadian Geotechnical Journal 27, 761–773 | Complete |
| B09-D | 828–856 | Locat and Lefebvre (1985), The compressibility and sensitivity of an artificially sedimented clay soil: The Grande-Baleine Marine Clay, Québec, Canada; Marine Geotechnology 6(1), 1–28; DOI 10.1080/10641198509388178 | Cover plus complete article; online posting date is not publication year |
| B09-E | 857–872 | Low, Phoon, Tan and Leroueil (2008), Effect of soil microstructure on the compressibility of natural Singapore marine clay; Canadian Geotechnical Journal 45, 161–176; DOI 10.1139/T07-075 | Complete |
| B09-F | 873–900 | Hicher, Wahyudi and Tessier (2000), Microstructural analysis of inherent and induced anisotropy in clay; Mechanics of Cohesive-Frictional Materials 5, 341–371 | Partial; continues at 901 |

Inventory audit: six local records. A is an incoming continuation, B–E are four complete articles and F is an outgoing partial article.

## B09-A: Particle reconstruction continuation

### Representation and association

A radial surface representation is centred on each particle's mass centre and expanded using Fourier–Legendre coefficients. The authors explicitly restrict this representation to bulky particles; slender and plate-shaped objects require different forms. This matters for transfer to clay particles. Source: p. 801.

The reconstruction sequence uses CT grayscale sections, thresholding, section areas/centroids/perimeters, integrated volume and mass centre, boundary sampling at 5° intervals, coordinate transformation and coefficient calculation. These are descriptions of the published method, not an executable implementation. Flattened integrals and summations need original visual verification. Source: p. 801.

Multiple-particle reconstruction must associate sections across slices and handle particles appearing/disappearing. Matching uses section location, area and perimeter, searching the five nearest candidate sections. Machine decisions are interactively checked by human judgement. It is not an independently validated fully automatic tracker. The similarity-index equation combines features in damaged typography; feature normalisation/weighting is not clearly specified in the retrieved passage. Source: pp. 802–803.

### Demonstration

The aggregate demonstration uses sandstone particles 4.75–9.50 mm in a 35 mm diameter cartridge. There are 120 CT slices over a 50 mm specimen length, 0.07 mm/pixel in-plane resolution and 0.42 mm slice spacing. Fifty particles are individually represented. The anisotropic sampling must be retained; do not describe these as isotropic 0.07 mm voxels. Source: p. 804.

The single-particle comparison table uses 0.0346 mm/pixel, a different resolution from the aggregate CT example. Printed measured/predicted radii provide a representation check, not an independent segmentation-ground-truth study. Minus signs in percentage differences are corrupted in retrieval; no repaired error series is supplied. Source: p. 803.

Volumes and inertia quantities are calculated to support rigid-body dynamics. Contact detection remains a required future algorithm before simulation of a real granular system. Do not claim that the paper delivers a completed mechanics simulator. Source: pp. 804–805.

### Review use

Use for explicit 3D geometry, mass-centre representation and slice-association challenges. Do not transfer its bulky-particle morphology unchanged to clay platelets or infer pore-network accuracy from particle-radius agreement. References close at page 806.

## B09-B: Wetting–drying changes in tropical soils

### Materials and design

Three surface soils from Piracicaba are compared: Geric Ferralsol (GF), Eutric Nitosol (EN) and Rhodic Ferralsol (RF). Sand/silt/clay fractions are 66/6/28%, 24/33/43% and 15/44/41%, respectively. Organic matter is 16.0, 20.2 and 27.0 g/kg; dry bulk density is 1.56, 1.62 and 1.33 g/cm³. Land uses differ, so between-soil contrasts are not controlled texture-only experiments. Source: p. 808.

Treatments are zero, three and nine wetting–drying cycles. Wetting is capillary saturation over 24 h; drying uses 400 kPa pressure. Saturation water contents are 21.3 ± 1.2%, 26.4 ± 1.0% and 35.4 ± 3.1%; corresponding 400-kPa values are 7.3 ± 0.3%, 15.8 ± 0.5% and 19.8 ± 0.8%, based on six replicates. Source: p. 808.

The abstract describes 50 cm³ samples, whereas the methods give cylinders of height 3.0 cm, diameter 4.8 cm and volume 55 cm³. Preserve this discrepancy. Fifteen samples per soil are collected; nine are selected for micromorphology, three per treatment. Each specimen supplies two vertical slices and six fields per slice, giving 36 images per treatment. These images are nested observations, not 36 independent specimens. Source: pp. 807–809.

### Imaging and descriptors

After 400-kPa dehydration and three weeks in air, specimens are vacuum resin-impregnated and hardened for about six weeks. Imaging uses 1024 × 768 pixels, 100 μm²/pixel area and ×10 optics. Pore area by image (PAI) is a two-dimensional void-area fraction. The authors assume isotropy and state that PAI generally underestimates volumetric total porosity. Source: p. 809.

The first shape index uses perimeter squared divided by 4π times area. The retrieved π symbol is damaged; its exact original equation should be checked before coding. Rounded pores have I1 ≤ 5. For 5 < I1 ≤ 25, elongated pores have I2 ≤ 2.2 and irregular pores I2 > 2.2; I1 > 25 is irregular regardless of I2. The second index uses directional intercept counts and Feret diameters, but its fraction grouping is damaged. Size classes are 20–50, 50–500 and >500 μm. Source: p. 809.

### Results

| Soil | Control PAI | Nine-cycle PAI | Main distinction |
|---|---:|---:|---|
| GF | 19.0% | 28.9% | Large-pore area increases with nearly unchanged large-pore count |
| EN | 5.9% | 11.7% | Increased large-macropore count contributes to area change |
| RF | 13.0% | 17.2% | Large-pore area contribution rises; three versus nine cycles is not significantly different |

Source: pp. 809, 812–813. Statistical tests use ANOVA and Duncan at α = 0.05; comparisons are within soils/treatments, not between soils. Source: pp. 809–811.

For GF, the 50–500 μm contribution falls from 62% to 33% of PAI and >500 μm contribution rises from 36% to 66%. Fourteen >500 μm pores account for about 36% of control PAI; their count remains practically constant while their area contribution rises. For RF, >500 μm contribution rises from 53% to 67%, with irregular-pore contribution rising from 47% to 63%. These are shares of PAI, not volumetric porosity percentages. Source: pp. 810–811.

No cracks are observed in these samples, although microfissure formation is considered possible. Increased interconnectivity is inferred from images and morphology, not independently measured by 3D connectivity or flow. Source: pp. 812–813.

### Review use

Retention testing can alter the specimen whose properties it measures. Distinguish count, individual pore area and total area fraction; increased area need not mean more pores. Do not equate 2D shape classes with measured hydraulic functions. Drying/impregnation and ring confinement remain methodological limitations.

## B09-C: MIP and hydraulic conductivity of Louiseville clay

### Material and tests

Natural clay at 9.1–9.35 m depth has water content 71.5% (68–75%), LL 68%, PL 30%, organic matter 1.1%, pore-water salinity 7.7 g/L, clay content 80%, 24-hour preconsolidation pressure 160 kPa and OCR 2.8. Main minerals are quartz, hornblende and feldspar, with smaller phyllosilicate amounts. Source: p. 817.

Remoulding uses water content about 140%, followed by loading to 25 kPa over 38 days. Resulting water content is 69%, LL/PL 64/28% and salinity about 3.5 g/L. Preparation therefore changes chemistry as well as fabric, although the authors argue that the salinity change has little effect on the reported index properties. Source: p. 817.

Intact specimens are compressed in oedometer and anisotropic triaxial series; remoulded specimens use oedometer compression. The methods list an intact maximum strain of 44.5%, whereas the abstract/conclusion describe up to 42%. Preserve the different reported scopes. Tests use deaired tap water at 20°C, triaxial gradient 20 and initial falling-head gradient 40. Inflow is below one void volume. Source: pp. 815, 817, 826.

MIP follows rapid unloading, freezing, fracture and sublimation. Maximum intrusion pressure is 410 MPa, minimum reported radius 0.0019 μm, surface tension 0.484 N/m and contact angle 141°. Radius is an entrance radius, not a pore-body diameter. The printed pressure equation's sign/grouping is damaged; no corrected formula is supplied. Source: p. 818.

### Mechanical, hydraulic and morphological results

For e > about 1.3, e–log k is linear with Ck = Δe/Δlog k = 0.96; at smaller e it curves. Remoulded data fall within the intact range and have less scatter. This equality is specific to this clay, not proof that remoulding never affects conductivity. Source: p. 818.

Natural aggregates are 3–15 μm in diameter, mean about 6 μm, linked by smaller aggregates/particles. Visible fabric anisotropy does not imply strong hydraulic anisotropy: reported natural kh/kv is 1.07–1.35, and remains ≤1.55 after 32% strain in cited measurements. Remoulded initial kh/kv is <1.1. Source: pp. 819–820.

Compression mainly reduces interaggregate pores up to about 23–25% strain, while the small-pore volume changes little. At 41% intact strain most pores have radii 0.02–0.08 μm. Uncompressed remoulded material has an interaggregate family of 0.5–4 μm occupying 50% of porous volume; at 40% strain about 80% lies at 0.01–0.2 μm. Source: pp. 821–823.

Unloading produces a larger MIP-derived void ratio than the permeability-test void ratio, especially at low e. The authors increase measured k to correspond to the MIP state for model comparison. This is a source-reported analytical adjustment, not an instruction to alter raw measurements in this extraction. Raw and adjusted states must remain distinct. Source: p. 823.

### Model transfer failure

Remoulded correlations have coefficients >0.96, but natural specimens scatter and small MIP cubes may be unrepresentative. Existing silt–kaolin relationships overpredict Louiseville conductivity by factors sometimes >100. Juang–Holtz predictions are relatively close for intact clay but typically about tenfold high for remoulded clay. No model gives a unique relationship across these materials/states. Source: p. 824.

Two specimens have similar void ratio and conductivity but different Marshall pore-size parameters, 0.11 versus 0.9 μm². Conductivity exponents in the paired numerical example are OCR-damaged, so no repaired conductivity pair is asserted. MIP can yield similar entrance distributions for geometries with different conductivities. Source: pp. 825–826.

### Review use

This is direct evidence against treating MIP-derived PSD as a universal conductivity predictor. Connectivity, channel shape, tortuosity, chemistry, flow direction and state matching remain relevant. Aggregate persistence after remoulding is observed/interpreted; it is not proof that all original bonding survives.

## B09-D: Artificial sedimentation, salinity and sensitivity

### Scope and material

Grande-Baleine natural clay is a low-plasticity rock-flour-dominated material with Swedish-cone sensitivity >300. Reported specific surface is 24–26 m²/g, CEC 8–15 meq/100 g, Gs 2.75, clay fraction 55–70%, LL 26–30%, PL 18–23% and water content 34–45%. Natural OCR is 1.5–3.6. Source: pp. 839–840.

Mineralogy includes quartz 14–17%, plagioclase 40–48%, microcline 14–15%, hornblende 11–13%, calcite 0–1%, dolomite 1–4%, illite 6–8%, chlorite 1–9% and amorphous 10%. The amorphous amount is obtained by the Segalen method; it is method-dependent and should not be treated as independently established cement content. Source: pp. 839–840.

### Preparation and test design

Salinities 0.2 and 35 g/L represent dispersed freshwater and marine conditions. A hydrometer experiment identifies about 0.5 g/L as a transition between dispersion/flocculation for this material. This is not a universal coagulation threshold. Source: p. 841.

Sedimented specimens receive ten additions of 200 mL suspension at about 100 g/L; accumulated specimens receive the equivalent mixture in one addition. The discussion emphasises the more regular sedimented specimens. Initial dispersion is described at about 200 g/L, distinct from the addition concentration. Source: pp. 840–841.

A 10.2 cm cell is loaded to about 50 kPa, then specimens are unloaded, trimmed and transferred to a 6.35 cm cell for loading to about 1500 kPa. Loading ratio is 1:1.5 at 24-hour intervals; unloading ratio 1:2. Total duration is 50–84 days. Four sedimentation-compression tests are reported. Source: pp. 841–842.

### Findings

| Preparation | Salinity | Initial void ratio | Sensitivity | Remoulded strength |
|---|---:|---:|---:|---:|
| Sedimented, test 4 | 0.2 g/L | 2.725 | 26 | 0.34 kPa |
| Sedimented, test 5 | 35 g/L | 5.632 | 6 | 1.54 kPa |
| Accumulated, test 6 | 0.2 g/L | 3.943 | 21 | 0.74 kPa |
| Accumulated, test 7 | 35 g/L | 5.109 | 7 | 1.51 kPa |

Source: Table 5, p. 843. Table alignment for other stress/index fields is damaged and not reconstructed. Test 6 has a sampling problem: the ring slides to a coarser basal region, reducing clay fraction in the reloaded specimen to about 47%. Source: pp. 844, 848.

The abstract gives artificial sensitivities 5–26; the discussion/table gives 6–26. Preserve both descriptions. Sensitivity increases at low salinity primarily because remoulded strength falls, not because intact artificial strength rises strongly. Source: pp. 829, 849–851.

At low stresses natural clay sustains greater void ratio than artificial specimens; curves almost merge above about 300 kPa. Compression indices converge toward about 0.3 at high pressures. The natural skeleton is interpreted as more structured and metastable. Source: pp. 845–849.

Sensitive artificial soil is produced without leaching. This demonstrates that leaching is not necessary for the sensitivities achieved in this experiment, not that it is irrelevant to natural quick clay with sensitivity >300. No sustained-loading period investigates delayed consolidation. Source: pp. 850–852.

### Review use

Separate depositional salinity from subsequent leaching, intact from remoulded strength, and artificial from natural structuration. The paper provides mechanical/sedimentation evidence, not a quantitative imaged pore network. Literature tables of sedimentation rates and fresh-sediment void ratios are secondary compilations, not new experiments.

## B09-E: Phenomenological destructuration of Singapore clay

### Evidence type and sample selection

The paper explicitly defines microstructure phenomenologically through natural-versus-reconstituted compressibility. It does not investigate micro-level fabric changes during consolidation. Reconstituted Pulau Tekong compression data are unavailable from the primary PARI programme; the intrinsic baseline is estimated using established relations supported by earlier work. Source: pp. 858, 860–861.

Natural specimens are recovered by Japanese fixed-piston thin-walled sampling and tested at constant strain rate 0.02%/min. Upper/lower LL ranges are 84–101% and 86–103%; the intermediate member contains up to 33% sand and has highly variable properties. Intermediate samples and samples at −25.4 and −41.3 m are excluded from subsequent analysis for reliability/quality reasons. Source: pp. 858–860.

### Framework and calibration

Void index normalises e using intrinsic void ratios at 100 and 1000 kPa. The natural virgin curve is nonlinear and converges progressively toward the intrinsic compression line. Maximum normalised compressibility occurs at stress/yield-stress ratio about 1.2; high-stress compressibility ratios approach unity. These are mechanical observations interpreted as destructuration. Source: pp. 860–862.

The model adds a decaying structure-supported void-ratio increment to the intrinsic curve. Parameter b is a compression destructuration index. The source equations have lost superscripts/stars and fraction grouping; they require visual checking before implementation. Source: pp. 863–866.

Reported regressions are Δei = 0.47 log S0 with r² = 0.79 for all points, and 0.46 log S0 with r² = 0.78 after excluding an extreme Δei = 0.58 point. The coefficient should be locally checked for different deposits, especially highly sensitive clays. Source: p. 865.

Fitted b ranges 0.40–1.32, mean about 0.75. The liquidity-index trend is scattered; b = 0.75 is a first-order average, not a precisely predicted material constant. Liquid-limit method matters: the source uses LL_Casagrande = 1.18 LL_cone − 5.3 for conversion. Source: pp. 861, 865–866.

### Independent validation

Seven lower-marine-clay samples from the Singapore Art Centre programme validate the procedure. They use the same sampling type and 0.02%/min CRS rate. Most predicted compression indices with b = 0.75 lie within ±20% of measurements. b = 0.4 and 1.3 give reported bounds ±35% and ±25%, respectively. These are reported comparison bounds, not statistical confidence intervals. Source: pp. 867–871.

### Review use

Use for stress-dependent compression and empirical structure increments, not direct evidence of a particular pore-collapse mechanism. Sample quality, intrinsic-baseline estimation, liquid-limit method and local calibration are central limitations. The proposed extension to other clays is conditional on calibration, not demonstrated universal validity.

## B09-F: Inherent and induced anisotropy, partial record

### Materials and observation methods

Kaolinite and Mg-smectite bentonite have specific surfaces 10.80 and 288.38 m²/g, LL 40/100%, PL 20/46%, solid densities 2.65/2.70 t/m³ and swelling indices 0.049/0.128. Slurries are prepared at twice LL. Source: p. 874.

Cryo-SEM observes freeze-fractured material; TEM uses solvent/resin replacement and sections about 50 nm thick. MIP supplies complementary pore-size information. Extraction and treatment of small fragments can still disturb structure; complementary agreement is not proof of zero artefact. Exact cryogenic temperatures are corrupted in retrieval and not reconstructed. Source: pp. 875–877.

The paper distinguishes layers, crystals, particles/tactoids and aggregates. These definitions should remain attached to reported breakage: aggregate fragmentation and tactoid delamination are not interchangeable. Source: p. 874.

### Loading and quantitative observations

Kaolinite Cc is about 0.23 over 100–6000 kPa. Bentonite Cc decreases from about 1.5 at 100–1000 kPa to about 0.23 at 6000 kPa. At the same mean stress, isotropic consolidation retains a larger void ratio than one-dimensional consolidation. Triaxial tests include NC and OCR 10 states. Source: p. 877.

Kaolinite states at 0.3 MPa NC and 0.1 MPa OC have similar e ≈ 0.75 but different mean element size because the OC specimen experienced 1 MPa maximum stress. Isotropic consolidation to 6 MPa gives e ≈ 0.5. One-dimensional loading to 6.3 MPa gives strong face-to-face orientation. Source: pp. 878–880.

Quantitative shape/area/concentration analysis is possible only for kaolinite; bentonite geometry is too complex for the authors' analysis. Shape index is length/width, and area is approximated by an ellipse. The printed area equation is ambiguous and is not silently replaced with a standard ellipse formula. Source: pp. 886–888.

Element size and size scatter decrease with loading; particle concentration rises partly because elements break, not solely because bulk density rises. The source describes increasing aspect ratio as greater angularity, but aspect ratio alone does not measure boundary angularity; retain the descriptor definition rather than adopting that equivalence. Source: pp. 888–889.

Rose diagrams pool ten photographs per state and use 15° bins, with isotropic share 1/12 ≈ 8.3%. At about 20% kaolinite axial strain, the preferred-direction share is 19–21%. One-dimensional kaolinite loading gives 25% at 800 kPa and 30% at 6.3 MPa; bentonite gives 31% at 1 MPa and 33% at 6.3 MPa. These are directional bin shares, not fractions of all particles perfectly aligned. Source: pp. 889–892.

Bentonite pore families at low stress are around 8 μm and 10 nm in diameter. At high one-dimensional stress 6.3 MPa, large pores nearly disappear and small-pore dimensions decrease to about 4 nm. TEM reports tactoids generally containing 50–80 layers, with internal discontinuities up to about 10 nm at low stress. Source: pp. 895–897.

Orientation index Ior is the summed share in three bins around the direction perpendicular to the maximum, divided by the three bins around the maximum. It ranges from 1 for isotropic to 0 for perfect anisotropy. This scale differs from raw preferred-bin share and from earlier fabric indices. Source: pp. 897–898.

### Mechanical anisotropy

Kaolinite prepared with Ior = 0.67 shows similar horizontal/vertical responses; Ior = 0.23 shows larger stiffness/strength when loaded in the previous consolidation direction. The example tangent modulus is reported as 1.5 times higher. Source: p. 899.

Three-dimensional tests induce initial anisotropy by 5% axisymmetric compression, then vary principal-stress directions. Initial stiffness depends on direction, but large subsequent plastic deformation erases the initial-anisotropy influence on maximum shear strength in these tests. Do not generalise this to all clay failure criteria. Source: p. 900.

### Review use and boundary

This paper combines microscopy, MIP and mechanical testing, unlike B09-E's phenomenological approach. Section orientation and localisation matter: shear-band observations are not representative whole-specimen averages. Conclusions and references occur after page 900 and are not included here. Continue the same record at page 901.

## Cross-study synthesis: analytical interpretation

1. **Descriptor meaning must remain explicit.** PAI is 2D area fraction; MIP is an entrance-radius distribution; particle harmonics represent bulky surfaces; rose-bin shares describe orientation. These are not interchangeable porosity/fabric measures.
2. **State matching is essential.** Wetting–drying, drying for impregnation, unloading before MIP and reconstitution all change the material or observation state. A predictor trained on one state should not be assumed transferable to another.
3. **Fit is not universal prediction.** Louiseville correlations fail across intact/remoulded/material groups. Singapore destructuration requires a local intrinsic baseline and calibration. Single-particle radius agreement does not establish granular contact mechanics.
4. **Microstructure evidence has levels.** B09-F directly examines structural elements; B09-E infers a structure contribution from compression. Their use of microstructure does not imply equivalent observation methods.
5. **History cannot be replaced by density alone.** Similar void ratios can coexist with different pore-size parameters, element sizes, chemistry or structure-supported strength. This is a synthesis of the cited study comparisons, not a universal quantitative law.

## Page-by-page ledger

Each entry refers to turn14search4 and the stated compilation page. Figure descriptions below are caption/text coverage only, not independent image interpretation.

### Compilation page 801

Radial Fourier–Legendre representation, bulky-particle restriction and published reconstruction sequence; equations flattened. Source: turn14search4, page_801.

### Compilation page 802

Slice association, particle appearance/disappearance and pattern-recognition rationale. Source: turn14search4, page_802.

### Compilation page 803

Five-nearest-neighbour matching, interactive human verification and radius-comparison table; minus signs damaged. Source: turn14search4, page_803.

### Compilation page 804

50-particle CT demonstration: 120 slices, 0.07 mm/pixel and 0.42 mm spacing; mass-centre table. Source: turn14search4, page_804.

### Compilation page 805

Inertia/dynamics preparation and conclusions; contact detection remains undeveloped. Source: turn14search4, page_805.

### Compilation page 806

References close the granular reconstruction continuation. Source: turn14search4, page_806.

### Compilation page 807

Wetting–drying article opens; three soils, zero/three/nine cycles and abstract results. Source: turn14search4, page_807.

### Compilation page 808

Material properties, land uses, sampling and pressure-cycle procedure; 50 versus 55 cm³ discrepancy. Source: turn14search4, page_808.

### Compilation page 809

Replicate hierarchy, resin preparation, PAI and shape classification; statistical comparisons within soils. Source: turn14search4, page_809.

### Compilation page 810

GF pore-area shares and size/shape comparisons; no graph digitisation. Source: turn14search4, page_810.

### Compilation page 811

EN/RF size shares and pore counts; a few large pores dominate area. Source: turn14search4, page_811.

### Compilation page 812

Large-pore count versus individual-area changes; inferred interconnectivity and binary-image caption. Source: turn14search4, page_812.

### Compilation page 813

No cracks observed; conclusions and final PAI values; references begin. Source: turn14search4, page_813.

### Compilation page 814

References close wetting–drying article. Source: turn14search4, page_814.

### Compilation page 815

Louiseville article opens: MIP-based conductivity models and lack of universal relationship. Source: turn14search4, page_815.

### Compilation page 816

Capillary/hydraulic-radius/probabilistic models; equations and regression powers damaged. Source: turn14search4, page_816.

### Compilation page 817

Natural/remoulded properties and permeability test programme; strain-scope discrepancy retained. Source: turn14search4, page_817.

### Compilation page 818

MIP preparation/constants and e–log k behaviour; unloading/fissuring caveat. Source: turn14search4, page_818.

### Compilation page 819

Aggregate dimensions and low hydraulic anisotropy despite visible fabric anisotropy. Source: turn14search4, page_819.

### Compilation page 820

Compression SEM interpretations and remoulded aggregate persistence; captions not pixel verified. Source: turn14search4, page_820.

### Compilation page 821

Entrance-radius versus visible pore-body distinction; intact PSD caption. Source: turn14search4, page_821.

### Compilation page 822

Intact/remoulded PSD evolution; interaggregate volume collapses first. Source: turn14search4, page_822.

### Compilation page 823

MIP versus permeability-state void-ratio mismatch; source-adjusted conductivity comparisons. Source: turn14search4, page_823.

### Compilation page 824

Model-transfer failure, >100-fold and about tenfold overprediction; table powers unresolved. Source: turn14search4, page_824.

### Compilation page 825

Similar e/k with different PSP and combined-factor interpretation; numerical exponents damaged. Source: turn14search4, page_825.

### Compilation page 826

Nonunique MIP-to-flow geometry and conclusion; global conductivity needs additional descriptors. Source: turn14search4, page_826.

### Compilation page 827

References close Louiseville article. Source: turn14search4, page_827.

### Compilation page 828

Grande-Baleine publisher cover: 1985 article and later online posting distinguished. Source: turn14search4, page_828.

### Compilation page 829

Artificial sedimentation abstract; natural sensitivity >300 and artificial range 5–26. Source: turn14search4, page_829.

### Compilation page 830

Introduction: sensitive artificial material without leaching; historical marine context. Source: turn14search4, page_830.

### Compilation page 831

Sedimentation/mineralogy/environment review and study scope. Source: turn14search4, page_831.

### Compilation page 832

Site-map caption and sedimentation-rate comparison context; no map measurements. Source: turn14search4, page_832.

### Compilation page 833

Fresh-deposit void ratios and formation stages from literature; secondary evidence. Source: turn14search4, page_833.

### Compilation page 834

Sedimentation-rate table, first part; row alignment needs visual checking. Source: turn14search4, page_834.

### Compilation page 835

Sedimentation-rate table continuation; conventional versus compaction-adjusted values. Source: turn14search4, page_835.

### Compilation page 836

Fresh-sediment void-ratio literature table; not a new experiment. Source: turn14search4, page_836.

### Compilation page 837

Artificial-soil literature and structuration mechanisms; cited experiments not counted anew. Source: turn14search4, page_837.

### Compilation page 838

Review concludes and Grande-Baleine material introduced. Source: turn14search4, page_838.

### Compilation page 839

Natural material geology, sensitivity, mineralogy and mechanical characteristics. Source: turn14search4, page_839.

### Compilation page 840

Mineralogy/index-property tables and sedimented versus accumulated preparation. Source: turn14search4, page_840.

### Compilation page 841

Two-stage loading, salinity choice and material-specific coagulation transition. Source: turn14search4, page_841.

### Compilation page 842

Four sedimentation-compression tests and hydrometer-curve caption. Source: turn14search4, page_842.

### Compilation page 843

Table 5: preparation-specific e, sensitivity and remoulded strength; damaged other cells not repaired. Source: turn14search4, page_843.

### Compilation page 844

Test 6 coarser basal sampling artefact and property comparisons. Source: turn14search4, page_844.

### Compilation page 845

Compression curves differ below about 300 kPa and converge above; liquidity-index comparison. Source: turn14search4, page_845.

### Compilation page 846

Compression-index convergence toward 0.3 and natural versus artificial comparison. Source: turn14search4, page_846.

### Compilation page 847

Preparation/void-ratio versus maximum-compression-index comparisons include earlier data. Source: turn14search4, page_847.

### Compilation page 848

No quasi-preconsolidation in artificial tests; natural structure-supported void ratio interpretation. Source: turn14search4, page_848.

### Compilation page 849

Salinity-dependent initial e/compressibility and remoulded-strength control of sensitivity. Source: turn14search4, page_849.

### Compilation page 850

Sensitivity without leaching and plasticity relation for unleached material. Source: turn14search4, page_850.

### Compilation page 851

Limits of plasticity–sensitivity relation and no sustained-loading investigation. Source: turn14search4, page_851.

### Compilation page 852

Structuration/leaching interpretation; acknowledgements and references begin. Source: turn14search4, page_852.

### Compilation page 853

References only; no new primary results. Source: turn14search4, page_853.

### Compilation page 854

References only; no new primary results. Source: turn14search4, page_854.

### Compilation page 855

References only; no new primary results. Source: turn14search4, page_855.

### Compilation page 856

References close Grande-Baleine article. Source: turn14search4, page_856.

### Compilation page 857

Singapore article opens: nonlinear virgin compression and first-order empirical estimation. Source: turn14search4, page_857.

### Compilation page 858

Explicit phenomenological microstructure scope, CRS testing and material layers. Source: turn14search4, page_858.

### Compilation page 859

Yield-stress-ratio profiles and sample-quality motivation; figures not digitised. Source: turn14search4, page_859.

### Compilation page 860

Sample exclusions and unavailable primary reconstituted baseline; intrinsic framework. Source: turn14search4, page_860.

### Compilation page 861

Intrinsic relations and liquid-limit conversion; natural curves converge toward ICL. Source: turn14search4, page_861.

### Compilation page 862

Normalised compression-index peak near 1.2 times yield stress and progressive-destructuration interpretation. Source: turn14search4, page_862.

### Compilation page 863

Structure-supported void-ratio model and destructuration index; equation grouping damaged. Source: turn14search4, page_863.

### Compilation page 864

Stress-sensitivity approximation and idealised curve captions. Source: turn14search4, page_864.

### Compilation page 865

0.47/0.46 regressions, b range 0.40–1.32 and mean 0.75; local calibration caution. Source: turn14search4, page_865.

### Compilation page 866

Published estimation procedure and fitted-b table; not an executable verified implementation. Source: turn14search4, page_866.

### Compilation page 867

Seven independent validation samples and sensitivity to b; ±20% comparison bound. Source: turn14search4, page_867.

### Compilation page 868

Measured/predicted compression-curve caption only; no curve points extracted. Source: turn14search4, page_868.

### Compilation page 869

b = 0.4/1.3 bounds ±35%/±25%; not confidence intervals. Source: turn14search4, page_869.

### Compilation page 870

Conclusions on nonlinear compression and intrinsic-baseline role. Source: turn14search4, page_870.

### Compilation page 871

Validation conclusion and conditional extension to other clays; references begin. Source: turn14search4, page_871.

### Compilation page 872

References close Singapore article. Source: turn14search4, page_872.

### Compilation page 873

Anisotropy article opens: kaolinite/bentonite microscopy and mechanical loading. Source: turn14search4, page_873.

### Compilation page 874

Material properties, slurry preparation and layers/crystals/particles/aggregates definitions. Source: turn14search4, page_874.

### Compilation page 875

Cryo-SEM preparation and slurry captions; temperatures OCR-damaged. Source: turn14search4, page_875.

### Compilation page 876

TEM resin replacement, tactoid observations and complementary MIP rationale. Source: turn14search4, page_876.

### Compilation page 877

Fragment disturbance caveat, loading programme and compressibility contrasts. Source: turn14search4, page_877.

### Compilation page 878

Kaolinite isotropic states and observation points; initial particle/aggregate sizes. Source: turn14search4, page_878.

### Compilation page 879

Similar e but different size after different stress history; 6 MPa densification. Source: turn14search4, page_879.

### Compilation page 880

One-dimensional kaolinite orientation at 6.3 MPa and face-to-face organisation. Source: turn14search4, page_880.

### Compilation page 881

NC shear observations and vertical-plane reorientation; wording of axial quantity needs checking. Source: turn14search4, page_881.

### Compilation page 882

Shear-band localisation, smaller elements and strong local orientation. Source: turn14search4, page_882.

### Compilation page 883

OC kaolinite fragmentation and bentonite isotropic-consolidation observations. Source: turn14search4, page_883.

### Compilation page 884

Bentonite isotropic versus one-dimensional organisation; flexible-element reorientation. Source: turn14search4, page_884.

### Compilation page 885

Bentonite breakage/deformation and triaxial reorientation at large strain. Source: turn14search4, page_885.

### Compilation page 886

Quantitative shape/size/concentration analysis restricted to kaolinite. Source: turn14search4, page_886.

### Compilation page 887

Aspect-ratio, elliptical-area and concentration definitions; area formula ambiguous. Source: turn14search4, page_887.

### Compilation page 888

Size/scatter decrease and delamination interpretation; aspect ratio is not independently angularity. Source: turn14search4, page_888.

### Compilation page 889

Concentration affected by breakage; orientation bins and rose-diagram method. Source: turn14search4, page_889.

### Compilation page 890

Bentonite triaxial and kaolinite shape-histogram captions; no digitisation. Source: turn14search4, page_890.

### Compilation page 891

Ten-photo pooling and isotropic 1/12 directional share; orientation evolution. Source: turn14search4, page_891.

### Compilation page 892

Preferred-direction percentages under triaxial and one-dimensional loading. Source: turn14search4, page_892.

### Compilation page 893

XRD corroboration and introduction of pore evolution. Source: turn14search4, page_893.

### Compilation page 894

Rose-diagram captions only; no independent directional counts. Source: turn14search4, page_894.

### Compilation page 895

Bentonite pore families around 8 μm and 10 nm diameter at low stress. Source: turn14search4, page_895.

### Compilation page 896

MIP cumulative-volume caption only; no graph digitisation. Source: turn14search4, page_896.

### Compilation page 897

Large-pore disappearance, small-pore reduction to 4 nm and tactoid delamination; orientation index introduced. Source: turn14search4, page_897.

### Compilation page 898

Orientation index 1 isotropic to 0 perfectly anisotropic; TEM/strain captions. Source: turn14search4, page_898.

### Compilation page 899

Orientation-index-conditioned horizontal/vertical stiffness comparisons; tangent modulus example 1.5-fold. Source: turn14search4, page_899.

### Compilation page 900

Three-dimensional loading-direction tests; large plastic strains erase initial strength anisotropy in this case; continues at 901. Source: turn14search4, page_900.

## Verification gaps and completion audit

- All 100 compilation pages 801–900 have ordered ledger entries; no missing/repeated page numbers.
- Six article records: one incoming continuation, four complete articles, one outgoing partial article. These are not deduplicated independent-study counts.
- No graph digitisation, image-derived counts or original-pixel inspection was performed.
- Damaged equations remain unresolved, including particle similarity/inertia expressions, the second pore-shape index, MIP model powers, intrinsic-curve superscripts and the elliptical-area expression.
- Source inconsistencies retained: 50/55 cm³ sample volume; 42/44.5% strain scope; 5–26 versus 6–26 sensitivity ranges. None silently repaired.
- Source-reported adjustments are described as analytical methods, not applied to source values in this file.
- The article beginning at 873 continues beyond 900. Conclusions at 901 onward are outside scope; no whole-paper conclusion is claimed.
- No external web verification was needed for this source-content transformation. Bibliographic details are taken from the compilation, not independently verified publisher records.

Next block: Document 1, pages 901–1000. Continue B09-F before starting a new article. Whole-corpus extraction remains incomplete.
