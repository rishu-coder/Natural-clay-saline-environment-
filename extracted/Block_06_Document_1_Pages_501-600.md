# Block 06: Document 1, compilation pages 501–600

## Evidence status

Source: 1.pdf, enterprise reference turn11search4, compilation page tags 501–600. This is an original text-and-caption analytical extraction, not verbatim article reproduction and not a pixel-verified extraction. No local source PDF was available for rendering. Graph values are not digitised. Damaged equations and tables are flagged rather than guessed. All 100 pages are accounted for below; accounting is not equivalent to complete visual review.

Block 5 handover was checked against the locally available Block_05_Document_1_Pages_401-500.md. The open Calladine record closes with references on page 501. Earlier block IDs and duplicate histories have not been independently revalidated; records below are local identifiers, not new independent-study counts.

## Article inventory

| Record | Compilation pages | Publication | Evidence status |
|---|---|---|---|
| B06-A | 501 | Mechanical properties of saturated clay, Calladine continuation | Reference-page closure only |
| B06-B | 502–518 | Romero (2013), A microstructural insight into compacted clayey soils and their hydraulic properties; Engineering Geology 165, 3–19; DOI 10.1016/j.enggeo.2013.05.024 | Readable text and captions |
| B06-C | 519–540 | Adler, Jacquin and Quiblier (1990), Flow in simulated porous media; International Journal of Multiphase Flow 16(4), 691–712 | Readable text, damaged mathematical typography |
| B06-D | 541–551 | Lee et al. (2015), Numerical simulation of particulate flow in interconnected porous media for central particle-heating receiver applications; Solar Energy 113, 14–24; DOI 10.1016/j.solener.2014.12.017 | Readable text; adjacent-method evidence, not clay hydraulic validation |
| B06-E | 552–563 | Ichikawa et al. (2001), Seepage and consolidation of bentonite saturated with pure- or salt-water by the method of unified molecular dynamics and homogenization analysis; Engineering Geology 60, 127–138; DOI 10.1016/S0013-7952(00)00095-8 | Heavily corrupted source text; metadata and abstract scope corroborated externally, detailed results unresolved |
| B06-F | 564–570 | Tomioka et al. (2010), Analysis of microstructural images of dry and water-saturated compacted bentonite samples observed with X-ray micro CT; Applied Clay Science 47, 65–71; DOI 10.1016/j.clay.2008.09.001 | Readable text and captions; threshold bias explicitly retained |
| B06-G | 571–587 | Blair, Berge and Berryman (1996), Using two-point correlation functions to characterize microgeometry and estimate permeabilities of sandstones and porous glass; JGR 101(B9), 20359–20375; DOI 10.1029/96JB00879 | Readable text; page 578 image-only |
| B06-H | 588–600 | Tahmasebi and Sahimi (2012), Reconstruction of three-dimensional porous media using a single thin section; Physical Review E 85, 066709; DOI 10.1103/PhysRevE.85.066709 | Readable text and captions; numerical-validation caveats retained |

Source for inventory and page notes: turn11search4. External corroboration for B06-E: Okayama University research record, turn11search37; Geological Survey of Japan bibliographic record, turn11search38. External abstract information is not a substitute for reviewing the damaged compilation pages.

## Study-level extraction

### B06-B: evolving microstructure and hydraulic behaviour

**Material and design.** The paper combines literature and experimental evidence for compacted clayey soils, including Boom clay, Barcelona clayey silt and an 80/20 dry-mass sand–bentonite mixture. MIP on freeze-dried samples and ESEM provide complementary information. Mechanical loading at constant water ratio primarily reduces inter-aggregate porosity; wetting and drying change intra-aggregate volume and can invade or recover macrovoids even at nearly constant total void ratio.

**Operational definitions.** Total void ratio is decomposed into microvoid and macrovoid contributions. The division is behavioural and material-specific, not a universal diameter threshold. Reported delimiting diameters include 1.2 μm for the illitic–kaolinitic clay, 4.9 μm for clayey silt and 30 μm for the sand–bentonite mixture. MIP misses the smallest pores; the paper corrects non-intruded volume using macroscopic void ratio. Do not equate an MIP entrance diameter with an independently imaged pore-body diameter.

**Selected quantitative evidence.** At e = 0.40, the active mixture changes from e_m = 0.28 and e_M = 0.12 as compacted to e_m = 0.39 and e_M = 0.01 when saturated. The inhibited mixture changes from 0.27/0.13 to 0.29/0.11. Saturated water conductivities are 2.7×10⁻¹² to 4.1×10⁻¹² m/s for active bentonite and 2.4×10⁻⁹ m/s for inhibited bentonite. These are source values, not converted intrinsic permeabilities. Bentonite filling is 98% versus 81% at saturation. Lead nitrate at 1% of dry mixture mass is used to inhibit swelling; the comparison is chemically altered, not solely a change of geometric fabric.

**Model.** A water-ratio-dependent microvoid model uses e_m* and β to describe aggregate expansion. Reported pairs are 0.38/0.40 for Boom clay, 0.21/0.22 for clayey silt and 0.56/0.43 for the bentonites discussed. The constant microvoid assumption below e_m* does not hold for highly active bentonites. Intrinsic and relative permeability both evolve with saturation. The active-mixture model gives a conductivity maximum around S_r = 0.80 followed by decline as swelling occludes macrovoids. Air-flow simulations introduce a 100-fold intrinsic air/water multiplier; this is a modelling choice, not a universal material constant.

**Interpretation and limits.** Aggregate invasion provides a mechanism for major hydraulic differences at equal total void ratio. Water retention comparisons involve different wetting constraints and drying stresses, which must remain attached to the observations. MIP-derived drying curves rely on an intrusion analogy. These results do not establish a single transferable pore cutoff or universal β.

### B06-C: statistical reconstruction and Stokes flow

The authors measure porosity and pore-space autocorrelation on Fontainebleau sandstone thin sections, generate binary three-dimensional media from filtered Gaussian fields, and solve low-Reynolds-number flow with no-slip solid boundaries and periodicity. The reconstruction honours two statistical descriptors; it does not reproduce the exact original geometry.

Reported sandstone porosity is approximately 0.03–0.35. Experimental permeability at a fixed porosity can vary by nearly a factor of ten. The fitted overall power-law exponent is 4.15, with acknowledged departures at the extremes. Numerical results depend on correlation sampling, filter extent and cell size. The authors recommend avoiding a cell only slightly larger than the filter; N_c > 2L_c reduces periodicity bias. Their practical compromise is N_c = 20, L_c = 8 and n = 4. These are historical study settings, not modern universal convergence criteria.

Permeability averages must include non-percolating configurations, not only the conducting subset. Calculated permeability differs from measurements by at most a factor of five and tends to be too low. Proposed explanations include finite-size effects, voxel blockage of narrow constrictions and inadequate connectivity information from two descriptors. The source explicitly regards the small-ensemble results as orders of magnitude rather than precise estimates. Matching porosity and autocorrelation is therefore not sufficient proof of transport fidelity.

### B06-D: particulate flow through a stationary porous structure

An Eulerian–Eulerian granular solid–gas model is coupled to a packed-bed representation of stationary porous material. Validation is isothermal; solar heating and heat transfer are future extensions, not validated results of this article.

The first experiment uses fracking sand with density 2600 kg/m³, Sauter mean diameter 229 μm and slit widths 3.5, 5.4, 7.8 and 9.8 mm. Model–experiment flow-rate differences are below 6%. The second uses 2.7 or 5.4 cm porous layers, porosity 0.85 and 15 pores per inch, with a 19 mm slit. White sand has density 2600 kg/m³ and SMD 343 μm; proppant has density 3200 kg/m³ and SMD 268 μm. Packed-bed comparisons generally differ by less than 20%, with numerical overprediction.

The stationary rod diameter is selected as 0.4 mm after sensitivity tests; pitch/diameter is 2.29. Model packing limit 0.60 and friction onset 0.55 are assumptions selected through preliminary studies. Increasing layer thickness has little effect in the tested configuration. The proppant flow rate is nearly twice that of white sand. These results concern dense moving particles and collisions, not seepage of water through compacted clay; use only as an adjacent example of geometric-model calibration and dimensional simplification.

### B06-E: damaged-text multiscale bentonite record

External university metadata confirms the 2001 article and its scope: molecular dynamics for hydrated sodium montmorillonite, pure/salt-water diffusivity and viscosity, homogenization of spatially distributed viscosity to permeability, and Cam-clay treatment of long-term consolidation. Compilation pages 552–563 contain pervasive character corruption. Legible axes and captions indicate basal spacing, water diffusivity/viscosity, interlamellar-distance permeability and consolidation plots, but numerical curves, formulae, material parameters and conclusions are not reliably extracted here. No inferred transcription is supplied.

### B06-F: micro-CT morphology before and after hydration

Na-type Kunipia-F montmorillonite is purified, ground and sieved to 75–150 μm, then compacted to dry density 1.0 Mg/m³ in 5 mm internal-diameter, 10 mm-high glassy carbon tubes. Water saturation lasts more than two weeks. Reference glass spheres occupy approximately 1.3 vol.% in some samples. The instrument's ideal resolution is about 0.8 μm, but the actual observation resolution is about 2 μm. These must not be conflated.

Images are acquired through 360° in 0.1° steps; acquisition is approximately 16 hours per sample. A 400×400×256-pixel region, approximately 800×800×500 μm, is analysed. Ring correction and spectrum-informed Gaussian filtering precede interpolated contour extraction. Open contours are excluded to avoid truncated-grain measurements; negative-area contours representing holes are also excluded. Consequently this is a grain-shape analysis, not a full pore-network census.

The dry threshold is 103.2, using theoretical solid fraction 0.347 from dry density 1.0 and particle density 2.88 Mg/m³. The saturated threshold is 141.9 and can classify gel as solid, overestimating grain size. Approximately 24,000 dry and 12,000 saturated grain contours are identified; these are section-analysis counts, not necessarily unique three-dimensional grains. The count decrease is linked to more open boundaries, not simply grain destruction.

The identified dense grain regions become smaller after saturation, while aspect ratio changes little. The authors interpret this as outer sheets swelling into gel while dense inner regions remain. This is an interpretation supported by image analysis and discussed XRD evidence, not direct imaging of individual nanometre-scale sheets. Threshold-induced gel inclusion can also affect the apparent aspect-ratio result.

### B06-G: correlation descriptors and equivalent-conduit permeability

Four fused-glass sandstone analogues and eight natural sandstone samples are analysed using SEM cross sections. The method uses low magnification for representative porosity and pore/grain scales, and high magnification for image-specific surface. The latter is resolution-dependent and is not identical to gas-adsorption specific surface.

The correlation function at zero lag gives porosity; its large-lag limit gives squared porosity. The near-origin slope relates to interfacial area. Effective pore and grain scales are obtained from correlation-curve features. The equivalent-conduit permeability relation combines porosity, image-specific surface and electrical formation factor. Measured formation factors are preferred; missing values are estimated using an Archie exponent of 2 for selected natural rocks and 1.5 for glass beads. These are sample-dependent assumptions.

Natural sandstone image-specific surface ranges from 0.076 to 0.13 μm⁻¹, versus approximately 0.02±0.005 μm⁻¹ for glass-bead samples. Most natural-rock estimates agree within a factor of about two, and all within about three; most are lower than measurements, with Flathead the exception. Porosity alone does not explain natural-rock permeability: the sampled porosities span less than one order of magnitude while permeability spans nearly three.

The authors limit demonstrated applicability to granular, pore-controlled materials. Crack-controlled media, very low permeability, large isolated-pore fractions and heterogeneity beyond the sampled field require further study. This paper does not validate the method for nanoporosity-dominated bentonite. Page 578 is image-only in retrieved content and remains visually unresolved.

### B06-H: multiple-point reconstruction and validation

CCSIM is a pattern-based reconstruction using cross-correlation, raster traversal, overlap continuity, adaptive template splitting and entropy-guided quadtree sampling of conditioning data. Layers are reconstructed and stacked, with four external frames providing boundary continuity. Too many conditioning points can over-copy the preceding layer; too few can lose continuity. A single representative image is appropriate under stationarity; nonstationary structures may require multiple sections.

Reported settings include acceptance threshold δ = 0.2 and entropy threshold ζ = 0.5. Carbonate uses a 35×35 template and overlap 5; Berea uses 20×20 and overlap 4. Five percent conditioning data are used. The carbonate reconstruction is 200×200×200 voxels. Berea training-section porosity is 0.20 versus 0.22 for the original 3D sample. No complete original carbonate 3D image was available, limiting direct volumetric validation.

Validation includes directional autocorrelation, layer porosity, multiple-point connectivity, coordination number, pore/throat distributions and flow properties. Autocorrelation or visual similarity alone is explicitly insufficient. Single-phase FLOWSIM uses a 30³ grid with pore/grain assigned permeabilities of 100 and 0.01 mD; nonzero grain permeability is numerical regularisation. Table II gives mean values 73.73/73.64/74.23 for original and 75.01/74.54/70.12 for reconstructed x/y/z cases. These are model outputs under assigned phase properties, not independent laboratory rock permeabilities.

Two-phase validation uses extracted networks, assumed fluid properties and simulated drainage/imbibition. The prose's description of primary drainage is inconsistent with conventional phase-displacement terminology; retain this as a source-check issue rather than silently correcting the reported experiment. The timing comparison reports 14 versus 1.25 CPU hours but calls it approximately fourteen-fold faster; the printed times and claimed factor are inconsistent. No corrected ratio is substituted.

## Page-by-page evidence ledger

### Compilation page 501

Reference-only continuation closes the Calladine article; no new experimental result. Source: turn11search4, page_501.

### Compilation page 502

Romero article begins: multimodal compacted fabric and evolving hydraulic properties; DOI and publication metadata. Source: turn11search4, page_502.

### Compilation page 503

Preparation history matters at equal dry density; micro/macro domains are behavioural. MIP non-intruded volume requires correction. Source: turn11search4, page_503.

### Compilation page 504

Compression reduces macrovoids; wetting expands aggregates and reduces macrovoid volume, including at constant volume. Source: turn11search4, page_504.

### Compilation page 505

ESEM wetting/drying interpretation and Table 1 material properties. Shielding sand skeleton permits recovery of inter-grain voids. Source: turn11search4, page_505.

### Compilation page 506

600 versus 85 kPa wetting tests show collapse versus swelling. Macrovoid change separates aggregate invasion and skeleton volume change. Source: turn11search4, page_506.

### Compilation page 507

ESEM aggregate deformation complements MIP; Figure 4 compares hydraulic-path PSD changes. Source: turn11search4, page_507.

### Compilation page 508

Microvoid model and material-specific cutoffs. Constant low-water-ratio microvoid approximation is introduced, not universally established. Source: turn11search4, page_508.

### Compilation page 509

Active bentonite violates the low-water constant-microvoid assumption; specific surface correlations and alternative state variables. Source: turn11search4, page_509.

### Compilation page 510

Figures 8–10: aggregate invasion and global deformation contributions; captions reviewed, graph points not digitised. Source: turn11search4, page_510.

### Compilation page 511

Figures 11–14: microvoid evolution, bentonite data and Proctor-plane contours; plotted values not independently read from pixels. Source: turn11search4, page_511.

### Compilation page 512

Active versus lead-nitrate-inhibited bentonite preparation; Table 2 competing microstructural expressions has damaged typography. Source: turn11search4, page_512.

### Compilation page 513

Macrovoids above 30 μm dominate the modelled mixture conductivity; capillary integration assumes correlated equal-size connections. Source: turn11search4, page_513.

### Compilation page 514

Table 3 active/inhibited microvoids, filling and conductivity; saturation maximum in modelled active-mixture conductivity. Source: turn11search4, page_514.

### Compilation page 515

Air-flow reduction linked to evolving macrovoids. Air multiplier and relative-permeability complement are modelling assumptions. Source: turn11search4, page_515.

### Compilation page 516

Drying retention and air-entry comparisons; different stress/volume constraints must accompany interpretation. Source: turn11search4, page_516.

### Compilation page 517

Conclusions and references: evolving intrinsic permeability and aggregate invasion, not total void ratio alone. Source: turn11search4, page_517.

### Compilation page 518

Reference closure; no additional primary dataset. Source: turn11search4, page_518.

### Compilation page 519

Adler article begins: porosity/autocorrelation reconstruction and numerical Stokes permeability. Source: turn11search4, page_519.

### Compilation page 520

Overview of reconstruction and finite-size limits; quartz-only Fontainebleau material avoids clay-fluid chemistry. Source: turn11search4, page_520.

### Compilation page 521

Thin-section Figure 1 captions: example porosities 0.31, 0.25, 0.21 and 0.11; no pixel inspection. Source: turn11search4, page_521.

### Compilation page 522

Experimental porosity/permeability measurements and exponent 4.15; fixed-porosity permeability scatter approaches factor ten. Source: turn11search4, page_522.

### Compilation page 523

Binary indicator and correlation definitions; manual contrast preparation and image homogeneity checks. Source: turn11search4, page_523.

### Compilation page 524

Figures 3–4 correlation curves; field subdivision exposes sampling variability. Source: turn11search4, page_524.

### Compilation page 525

Short-range correlation and homogeneity tradeoff; small negative Fourier coefficients are assessed. Source: turn11search4, page_525.

### Compilation page 526

Discrete cubic reconstruction and periodicity; periodic geometry needed to avoid artificial face disconnection. Source: turn11search4, page_526.

### Compilation page 527

Linear Gaussian filtering followed by nonlinear binary thresholding; damaged equations not transcribed. Source: turn11search4, page_527.

### Compilation page 528

Hermite-series correlation relation and inverse problem; equation typography requires original visual verification. Source: turn11search4, page_528.

### Compilation page 529

Slow convergence near correlation one; numerical approximation and inverse-filter checks. Source: turn11search4, page_529.

### Compilation page 530

Isotropic filter coefficients and nonunique inverse solutions; interpolation and minimisation procedure. Source: turn11search4, page_530.

### Compilation page 531

Tables 1–2 filter coefficients and ensemble statistics; larger ensembles improve statistical agreement. Source: turn11search4, page_531.

### Compilation page 532

Cell/filter/sampling sensitivity; generated cross-section variability, not exact original geometry. Source: turn11search4, page_532.

### Compilation page 533

Reconstruction comparisons and limits of isotropic restriction. Source: turn11search4, page_533.

### Compilation page 534

Stokes-flow formulation begins; low-Reynolds-number incompressible Newtonian fluid. Source: turn11search4, page_534.

### Compilation page 535

No-slip/periodic boundaries, permeability tensor and artificial-compressibility solver; damaged equations flagged. Source: turn11search4, page_535.

### Compilation page 536

Historical computation limits and ensemble averaging definitions; dimensional permeability tied to image scale. Source: turn11search4, page_536.

### Compilation page 537

Non-percolating configurations must enter overall mean; N_c > 2L_c reduces periodicity bias. Source: turn11search4, page_537.

### Compilation page 538

Table 4 sensitivity; too coarse correlation sampling loses connectivity. Authors regard estimates as orders of magnitude. Source: turn11search4, page_538.

### Compilation page 539

At-most-factor-five mismatch; voxel blockage, finite size and missing higher-order geometry discussed. Source: turn11search4, page_539.

### Compilation page 540

References close Adler record. Source: turn11search4, page_540.

### Compilation page 541

Lee article begins: dense particulate flow through stationary porous structure, not clay seepage. Source: turn11search4, page_541.

### Compilation page 542

Receiver design context and prior-model limits; prospective thermal claims are not validated here. Source: turn11search4, page_542.

### Compilation page 543

Isothermal validation scope and Eulerian–Eulerian formulation; solar heat transfer reserved for future work. Source: turn11search4, page_543.

### Compilation page 544

Drag, collision and friction models; packing assumptions and particle repose angles. Source: turn11search4, page_544.

### Compilation page 545

Packed-bed stationary rods and experimental recirculation setup; captions only for apparatus images. Source: turn11search4, page_545.

### Compilation page 546

Variable slit and porous-layer experiments; repeat measurement uncertainty and porous structure specifications. Source: turn11search4, page_546.

### Compilation page 547

White sand/proppant properties, 2D geometry, boundary conditions and mesh sensitivity. Source: turn11search4, page_547.

### Compilation page 548

Rod-diameter calibration and first validation; Figure 7 confidence intervals not digitised. Source: turn11search4, page_548.

### Compilation page 549

Below-6% slit-flow differences and generally-below-20% porous-layer differences; 2D overprediction. Source: turn11search4, page_549.

### Compilation page 550

Conclusions retain qualitative packed-bed agreement and intended receiver application. Source: turn11search4, page_550.

### Compilation page 551

Reference closure. Source: turn11search4, page_551.

### Compilation page 552

Corrupted article opening. External records identify Ichikawa 2001; detailed source abstract not reliably decoded. Source: turn11search4, page_552.

### Compilation page 553

Pervasive character corruption; microstructural overview figure caption partially legible. No quantitative extraction. Source: turn11search4, page_553.

### Compilation page 554

Basal-spacing plot axes legible; molecular-dynamics details and formulae unresolved. Source: turn11search4, page_554.

### Compilation page 555

Model and mean-square-displacement figures indicated; image-only numerical interpretation not attempted. Source: turn11search4, page_555.

### Compilation page 556

Pure/salt-water diffusivity and viscosity axes legible; text and numerical results unresolved. Source: turn11search4, page_556.

### Compilation page 557

Macro/micro homogenization schematic legible in captions; governing equations corrupted. Source: turn11search4, page_557.

### Compilation page 558

Interlamellar-distance permeability plot indicated; values and model derivation unresolved. Source: turn11search4, page_558.

### Compilation page 559

Water-content/permeability plot and parameter table damaged; no guessed units or coefficients. Source: turn11search4, page_559.

### Compilation page 560

Barrier-system and settlement-time plots indicated; no graph digitisation or reliable model-parameter extraction. Source: turn11search4, page_560.

### Compilation page 561

Deformation and permeability-distribution figures indicated; conclusions unreadable. Source: turn11search4, page_561.

### Compilation page 562

Conclusions/references heavily corrupted; no source-based detailed finding asserted. Source: turn11search4, page_562.

### Compilation page 563

Damaged reference closure. B06-E remains incomplete beyond external metadata/abstract scope. Source: turn11search4, page_563.

### Compilation page 564

Tomioka begins: micro-CT dry/saturated montmorillonite and ideal-versus-actual resolution distinction. Source: turn11search4, page_564.

### Compilation page 565

Sample saturation, acquisition settings and analysis sequence; actual resolution approximately 2 μm. Source: turn11search4, page_565.

### Compilation page 566

Ring/noise reduction and interpolated boundaries; open contours excluded. Source: turn11search4, page_566.

### Compilation page 567

Grain area, major/minor axes, equivalent diameter and aspect-ratio definitions; holes excluded by area sign. Source: turn11search4, page_567.

### Compilation page 568

Dry threshold 103.2 and solid fraction 0.347; approximately 24,000 contours; grain diameter distribution. Source: turn11search4, page_568.

### Compilation page 569

Saturated threshold 141.9 may include gel; approximately 12,000 contours; outer-sheet gel interpretation and bias caveats. Source: turn11search4, page_569.

### Compilation page 570

Reference closure. Source: turn11search4, page_570.

### Compilation page 571

Blair article begins: two-point correlations and permeability of glass analogues/natural sandstones. Source: turn11search4, page_571.

### Compilation page 572

Characteristic transport lengths and alternative permeability approaches; formation factor role. Source: turn11search4, page_572.

### Compilation page 573

Equivalent-conduit model and indicator correlations; assumptions of isotropy and granular morphology. Source: turn11search4, page_573.

### Compilation page 574

Zero/large-lag limits and slope-based surface estimate; effective pore/grain scales. Source: turn11search4, page_574.

### Compilation page 575

Resolution-dependent image-specific surface; representative low-power versus roughness-resolving high-power images. Source: turn11search4, page_575.

### Compilation page 576

Glass-bead Table 1 and preparation; measured versus estimated formation factors. Source: turn11search4, page_576.

### Compilation page 577

SEM examples and correlation extraction; first-points linear slope fit. Source: turn11search4, page_577.

### Compilation page 578

Image-only page in retrieved source; substantive figure content remains visually unresolved. Source: turn11search4, page_578.

### Compilation page 579

Glass surface range and hydraulic diameters; natural-rock analysis begins. Source: turn11search4, page_579.

### Compilation page 580

Natural sandstone images and sample descriptions; Ironton-Galesville heterogeneity. Source: turn11search4, page_580.

### Compilation page 581

Table 2 material descriptors; measured porosity and grain sizes compared with image estimates. Source: turn11search4, page_581.

### Compilation page 582

Effective pore/grain scale comparisons and poorly sorted material limitations. Source: turn11search4, page_582.

### Compilation page 583

High-power roughness and surface-area estimates; natural-rock surfaces exceed glass-bead roughness. Source: turn11search4, page_583.

### Compilation page 584

Tables 3–4 calculated/measured permeabilities; formation-factor assumptions and uncertainty ranges. Source: turn11search4, page_584.

### Compilation page 585

Most natural-rock estimates low; agreement factors and absence of a simple natural-rock porosity-permeability trend. Source: turn11search4, page_585.

### Compilation page 586

Applicability limits: pore-controlled granular media; isolated pores, very low permeability and field heterogeneity not resolved. Source: turn11search4, page_586.

### Compilation page 587

References close Blair record. Source: turn11search4, page_587.

### Compilation page 588

Tahmasebi/Sahimi begins: single-section multiple-point reconstruction and connectivity validation. Source: turn11search4, page_588.

### Compilation page 589

CCSIM rationale and limitations of low-order descriptors and search-tree pattern storage. Source: turn11search4, page_589.

### Compilation page 590

Cross-correlation and raster overlap continuity; unconditional reconstruction. Source: turn11search4, page_590.

### Compilation page 591

Conditional hard-data matching and adaptive template splitting; anisotropy direction handling. Source: turn11search4, page_591.

### Compilation page 592

Entropy-guided quadtree selection and frame construction; conditioning density balances continuity and variability. Source: turn11search4, page_592.

### Compilation page 593

Entropy threshold 0.5; carbonate/Berea sample properties and available original data. Source: turn11search4, page_593.

### Compilation page 594

Template settings, 5% conditioning, 200³ reconstruction and timing discrepancy; nonstationarity may need multiple sections. Source: turn11search4, page_594.

### Compilation page 595

Directional autocorrelation and porosity comparisons; ACF alone insufficient. Source: turn11search4, page_595.

### Compilation page 596

Multiple-point connectivity and layer-porosity validation; similar statistics may hide different flow properties. Source: turn11search4, page_596.

### Compilation page 597

FLOWSIM 30³ and assigned phase permeabilities; pore-network extraction and two-phase assumptions. Source: turn11search4, page_597.

### Compilation page 598

Table II directional model outputs; coordination/pore/throat distributions and relative-permeability comparison. Source: turn11search4, page_598.

### Compilation page 599

Relative-permeability plots and summary; captions/prose only, not graph digitisation. Source: turn11search4, page_599.

### Compilation page 600

Reference closure of reconstruction article; next article begins at compilation page 601. Source: turn11search4, page_600.

## Cross-study synthesis for literature-review use

Reviewer synthesis, not a new experimental result:

1. Distinguish total porosity from connected transport porosity. The sandstone reconstruction and CCSIM studies explicitly show why descriptor matching needs connectivity/flow validation.
2. Separate pore-body morphology, pore-entry measurements and image-derived equivalent scales. MIP, grain contour analysis and correlation lengths do not measure interchangeable quantities.
3. In swelling clays, hydraulic state changes geometry as well as phase occupancy. Romero's equal-void-ratio comparisons demonstrate why fixed intrinsic permeability can be inadequate.
4. Resolution and representativeness are separate constraints. Tomioka's actual 2 μm observation does not resolve nanometre sheets; Blair's high-power fields do not independently provide representative bulk porosity.
5. Validation strength differs: measured conductivity comparisons, image-to-image model comparisons and flow under assigned phase conductivities should not be pooled as equivalent evidence.
6. Treat sandstone and moving-particle methods as methodological context, not direct quantitative validation for compacted clay.

## Unresolved and conflicting evidence register

| Issue | Pages | Treatment |
|---|---|---|
| Pervasive character corruption | 552–563 | External metadata/abstract scope only; detailed equations, tables and findings unresolved |
| Image-only page | 578 | Accounted for, not visually reviewed |
| Mathematical OCR damage | 508–509, 512–514, 523–539, 543–544, 566–568, 572–575, 590–592 | No guessed transcription; original visual check required |
| Source timing inconsistency | 594 | Preserve 14 and 1.25 CPU hours and stated approximately fourteen-fold claim without substitution |
| Primary drainage phase description | 597 | Source terminology conflict retained; no silent correction |
| Nonzero solid-phase conductivity | 597–598 | Numerical regularisation; not physical measured grain permeability |
| Count interpretation | 568–569 | Section-contour counts, not confirmed unique 3D grains |
| Duplicate history | Entire block | Earlier corpus records not independently checked; no independent-study total asserted |

## Completion audit and handover

- Exactly 100 page entries, 501–600 inclusive; no missing or repeated page numbers.
- Calladine closes at 501. The reconstruction article closes at 600.
- All readable text/caption content was considered; this is not a line-by-line verbatim extraction or original-pixel verification.
- Detailed B06-E evidence and page 578 remain unresolved.
- Prior block files are not merged or independently revalidated here.
- Next block: Document 1, compilation pages 601–700. Page 601 begins Fluid flow and effective conductivity calculations on numerical images of bentonite microstructure, Bouchelaghem and Pusch (2017), Applied Clay Science 144, 9–18, DOI 10.1016/j.clay.2017.04.023. Only boundary identification is recorded here; that article is outside this block.

**Status: Block 6 text-and-caption review delivered with explicit source-quality gaps. Whole-corpus extraction is not complete.**
