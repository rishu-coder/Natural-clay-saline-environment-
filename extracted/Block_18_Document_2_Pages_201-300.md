# Block 18: Document 2, compilation pages 201–300

## Scope, provenance and verification status

- Source: 2.pdf, enterprise source reference turn25search1.
- Scope: compilation pages 201–300 inclusive, not journal page numbers.
- Output: paraphrased study extraction and an individual 100-page evidence ledger. This is not a full-text reproduction.
- Status: retrieved text, numerical tables and captions reviewed. Original PDF binaries and page images were not available locally; pixel-level figure verification, graph digitisation and visual verification of damaged equations were not performed.
- All pages are accounted for below. Accounting for a page does not mean its figures or equations are fully verified.
- The effective-stress article closes on page 201, continuing the article from the preceding block. The clay-sediment microstructure review begins on page 290 and remains open at page 300; its remaining pages belong to Block 19.
- Study keys use document and article-start page so they remain stable across blocks. Prior output files were listed by the file service but were not locally accessible; this file does not claim to merge or validate their contents.
- Seven complete articles lie wholly within this block, alongside one closing reference page and one open review article.
- Source locations for every record and ledger entry refer to the retrieved compilation page markers in turn25search1.

## Article inventory

| Study key | Compilation pages in this block | Article | Status and relevance |
|---|---:|---|---|
| D2-P192 | 201 | Prediction of effective stress in partially saturated sand–kaolin mixtures | Closing references only; direct relevance, substantive discussion in preceding block |
| D2-P202 | 202–208 | Pressure retarded osmosis: Operating in a compromise between power density and energy efficiency | Complete article; peripheral membrane-transport/optimisation context |
| D2-P209 | 209–218 | Soil-water retention behavior of compacted soil with different densities over a wide suction range and its prediction | Complete article; direct pore/retention/density relevance |
| D2-P219 | 219–228 | Spatial and temporal variations of aeolian sediment input to the tributaries (the Ten Kongduis) of the upper Yellow River | Complete article; peripheral sediment transport and measurement uncertainty |
| D2-P229 | 229–238 | Spatially-explicit estimate of soil nitrogen stock and its implication for land model across Tibetan alpine permafrost region | Complete article; peripheral machine-learning/upscaling context |
| D2-P239 | 239–253 | Three-dimensional elasto-plastic damage model for gravelly soil-structure interface considering the shear coupling effect | Complete article; adjacent constitutive/interface relevance |
| D2-P254 | 254–268 | Two stages of granitoid intrusions and their implications on the early Paleoproterozoic tectonic evolution of the Quanji Massif | Complete article; outside core clay-pore scope |
| D2-P269 | 269–289 | Using paleo-liquefaction features to determine the likely source, magnitude and ground accelerations of pre-historic earthquakes in the Kashmir Basin (Northwestern Himalaya), India | Complete article; adjacent geotechnical hazard relevance |
| D2-P290 | 290–300 | The Microstructure of Clay Sediments | Open article; direct historical fabric/domain relevance |

## Detailed study records

### D2-P192: effective-stress article closure

Page 201 is the final reference page of the article by Heibrock and co-authors in Geomechanics for Energy and the Environment 15 (2018), 85–94, DOI 10.1016/j.gete.2018.06.001. It is not a new experiment or a new article. References link effective stress to water retention, capillarity, adsorption, pore classes, tensile strength and shear strength. The page includes the PDI retention-model references, the microstructurally based effective-stress literature, pore-size classification and earlier sand–clay suction-stress work.

**Boundary control:** do not count these cited papers as separately reviewed studies. The conclusions on pages 199–200 were retrieved for boundary checking but are outside the current ledger. No new quantitative result is assigned to page 201.

### D2-P202: pressure-retarded osmosis optimisation

**Bibliography:** Rui Long, Xiaotian Lai, Zhichun Liu and Wei Liu; Energy 172 (2019), 592–598; DOI 10.1016/j.energy.2019.01.169. Compilation pages 202–208.

**Question:** how should hydraulic pressure be chosen when maximum power density and maximum conversion efficiency occur at different operating conditions?

**Methods:** a simplified spatial mass-transfer model includes internal concentration polarisation, external concentration polarisation, reverse salt permeation and pressure losses in the channels. Genetic-algorithm optimisation treats power density and energy efficiency separately. NSGA-II constructs a Pareto frontier; TOPSIS selects an illustrative compromise. The authors explicitly make the final choice dependent on technical/economic conditions, water availability and local energy policy rather than declaring a universally optimal point.

**Validation setup:** flat-sheet channel length 75 mm, width 25 mm, depth 2.5 mm, membrane area 18.75 cm²; draw solution 35 g/L NaCl; deionised feed water; both flow rates 0.5 L/min; temperature 25 °C. Comparison is against experimental data from earlier literature, not a newly reported validation campaign in this paper.

**Readable relations:**

$$J_w(x)=A[\Delta\pi_m(x)-\Delta P(x)]$$

$$J_s(x)=B[C_{D,m}(x)-C_{F,m}(x)]$$

$$\overline{J_w}=\frac{V_D(L)-V_D(0)}{WL},\qquad P_d=\overline{J_w}\Delta P_{net}$$

These express water transport, reverse salt transport and membrane-area-normalised power. Detailed polarisation expressions contain extraction damage and are not supplied as implementation-ready equations.

**Results:** increasing hydraulic pressure initially increases power density and efficiency, but both later decline. The efficiency-maximising pressure is higher than the power-density-maximising pressure. Increasing feed salinity reduces maximum power density; increasing draw salinity raises it. The authors report increasing optimal efficiency with increasing feed and draw concentrations in the investigated scenarios.

**Compromise results from page 207:** at draw/feed concentrations 35/2 g/L, the compromise power density is 5.87% below the power maximum and 17.63% above the efficiency-optimised case. Its efficiency is 8.90% below the efficiency maximum and 35.99% above the power-optimised case. For deionised feed, the corresponding power differences are −2.97% and +8.57%, and efficiency differences +11.83% and −3.51%.

**Extraction caution:** the text extraction of Table 1 interleaves the comparison columns; use the narrative on page 207 for the signs and comparison baselines. The structural and permeability coefficients on page 205 have damaged exponent signs; they are not silently reconstructed here.

**Review relevance:** peripheral. It provides an example of separating competing objectives and selecting a Pareto compromise, not evidence on clay fabric, soil permeability or pore morphology.

### D2-P209: density-dependent retention over a wide suction range

**Bibliography:** You Gao and De’an Sun; Computers and Geotechnics 91 (2017), 17–26; DOI 10.1016/j.compgeo.2017.06.016. Compilation pages 209–218.

**Aim:** connect dry-density effects on water retention with pore-size distribution and derive parameters for density-dependent Fredlund–Xing retention curves.

**Material:** Pearl clay, described as clayey silt; liquid limit 43%, plasticity index 17.5, specific gravity 2.71; 26% clay-size fraction below 2 µm and approximately 74% silt. XRD identifies quartz, pyrophyllite and kaolinite in descending dominance. The authors report little expansive clay mineral. Hydraulic conductivity at initial void ratio 1.1 is approximately 1.58 × 10⁻⁶ cm/s; this is a reported material property, not a newly derived permeability relation.

**Preparation:** static compaction at approximately 26% gravimetric water content in specimens 61.8 mm diameter and 20 mm high. Initial void ratios approximately 1.36, 1.24 and 1.10. Bottom wetting through the ceramic disc leaves entrapped air, so the wetted specimens are not fully saturated.

| Series | Initial e | Initial w (%) | Initial Sr (%) | Wetted e | Wetted w (%) | Wetted Sr (%) | Suction techniques |
|---|---:|---:|---:|---:|---:|---:|---|
| 1 | 1.36 | 25.34 | 50.49 | 1.32 | 45.04 | 92.40 | Pressure plate and vapour equilibrium |
| 2 | 1.24 | 25.27 | 55.23 | 1.21 | 40.24 | 90.20 | Pressure plate |
| 3 | 1.10 | 25.42 | 63.20 | 1.09 | 37.56 | 93.10 | Pressure plate and vapour equilibrium |

**Suction control:** pressure-plate/axis translation over approximately 1–1500 kPa; vapour equilibrium with saturated salts over approximately 3–367 MPa. These control matric and total suction respectively and should not be treated as identical measurement types. Irregular sample volume is measured by fluid-paraffin replacement. Freeze-dried samples are used for MIP.

| Salt at 20 °C | Relative humidity (%) | Reported total suction (MPa) |
|---|---:|---:|
| LiBr | 6.6 | 367.54 |
| MgCl₂ | 33.1 | 149.51 |
| NaBr | 59.1 | 71.12 |
| KI | 69.9 | 48.42 |
| NaCl | 75.5 | 38.00 |
| KCl | 85.1 | 21.82 |
| KNO₃ | 94.6 | 7.48 |
| K₂SO₄ | 97.6 | 3.29 |

**Direct findings:** air-entry values for initial void ratios 1.36, 1.24 and 1.10 are approximately 37, 52 and 73 kPa. Above approximately 200 kPa, gravimetric-water-content retention curves become nearly independent of initial void ratio. Curves expressed as degree of saturation remain density dependent. The distinction between these two representations is central and must be retained.

**Residual behaviour:** Pearl-clay residual suction and water content are reported at approximately 1600 kPa and 2.5%. Void ratio changes little below air entry, decreases in the intermediate suction range and becomes nearly constant above residual suction. This does not establish that all pore populations remain unchanged.

**MIP evidence:** specimens at initial void ratios approximately 1.15 and 1.35 show bimodal distributions: a larger-pore population approximately 1–200 µm and a smaller-pore population approximately 0.01–1 µm. The smaller-pore portions are similar between densities; approximately 1 µm is used as the intra-/inter-aggregate boundary. This is a soil- and preparation-specific boundary, not a universal micro/macro cutoff.

**Author mechanism:** density mainly alters the larger inter-aggregate pores, whereas high-suction retention is associated with smaller intra-aggregate pores. Wetting and pressure can modify aggregate contacts. The authors use this distinction to explain convergence of gravimetric retention at high suction.

**Readable relations:**

$$s=\frac{4\sigma\cos\theta_w}{d}$$

At interfacial tension 0.072 N/m and zero assumed contact angle, the authors associate 1 µm diameter with 288 kPa, near the observed approximately 200 kPa convergence threshold.

$$e_s=A+B\log(s_a),\qquad w_s=\frac{e_s}{G_s}\quad\text{for full saturation}$$

$$S_r=\frac{wG_s}{e}$$

The last two relations require fractional rather than percentage water content/saturation when used numerically. For the incompletely saturated Pearl specimens, measured saturation must be retained rather than replaced with unity.

**Model:** the Fredlund–Xing expression is used with a high-suction correction factor and an assumed upper suction of 10⁶ kPa. Parameters are linked to saturated water content, air entry, residual suction and transition-zone slope. The inflection-point estimate in extracted Eq. (18) is ambiguous: a suction parameter is printed as an average of logarithms. No corrected formula is substituted without visual checking.

**External comparison datasets:** Boom clay at initial dry densities 1.37 and 1.67 Mg/m³, specific gravity 2.65, liquid/plastic limits 56/29%; reported air entry approximately 90/650 kPa and residual suction 150 MPa. Clayey silty sand contains 72% sand, 18% silt and 10% clay, specific gravity 2.65, liquid/plastic limits 25/14.5%; clay minerals include smectite, chlorite and phyllite. These are reused datasets, not new independent experiments by the current authors.

**Reported prediction inputs:** Pearl clay A=2.5, B=−0.78, residual suction 1600 kPa; Boom clay A=1.44, B=−0.28, residual suction 150 MPa; clayey silty sand A=0.75, B=−0.17, residual suction 8000 kPa. The text tables often lose minus signs; the narrative values are retained with that discrepancy flagged. Table 3 gives Pearl A=2.56, whereas the prediction narrative uses 2.5; these are not merged.

**Limitations and review use:** main drying only; model agreement is described qualitatively rather than by a retrieved error statistic. Do not extend the findings automatically to wetting hysteresis, all clay mineralogies, saturated strength or permeability prediction. Strong relevance to density-dependent retention and the distinction between pore entrance distributions and water-content representations.

### D2-P219: aeolian–fluvial sediment input

**Bibliography:** Hui Yang and Changxing Shi; Aeolian Research 30 (2018), 1–10; DOI 10.1016/j.aeolia.2017.10.002. Compilation pages 219–228.

**Aim:** quantify spatial and temporal sand input to ephemeral tributaries and distinguish seasonal storage from fluvial release.

**Methods:** three dune-bank segments in Maobula and Xiliugou surveyed in November 2014, June 2015 and November 2015; satellite bank positions interpreted over 2005–2015. FARO Focus 3D scanning, scene registration, manual vegetation/noise removal, Geomagic processing and ArcGIS TIN/DEM construction. DEMs resampled to 0.1 m grids. Scanner manufacturer precision is stated as 2 mm at 50 m for 90% albedo; this is not equivalent to achieved registration accuracy.

**Registration errors:** approximately 0.0021–0.0077 m across the reported surveys. Point spacing approximately 0.001–0.01 m. Table 1 point totals and narrative totals differ in order of magnitude for some surveys; preserve this as a verification issue rather than choosing one silently.

**Uncertainty:** the authors combine errors from two surfaces and apply a 95% detection threshold. The extracted equation is damaged; no implementation-ready expression is supplied. Meteorological analysis uses Dongsheng records, a 6 m/s entrainment threshold and 16 directional bins for drift potential.

**Results:** estimated annual aeolian input approximately 14.94 × 10⁴ t/yr in Maobula and 5.76 × 10⁴ t/yr in Xiliugou for November 2014–November 2015. Mean Maobula bank flux approximately 8.4 t/m. For November 2014–June 2015, unvegetated/vegetated Xiliugou dune fluxes approximately 2.0/0.41 t/m. Vegetation is associated with smaller fluxes in the studied plots.

**Table 2 volume changes:** Maobula north +131.22 and +77.28 m³; Maobula south +81.08 and +21.92 m³; unvegetated Xiliugou +11.63 and −28.17 m³; vegetated Xiliugou +6.83 and −53.25 m³ for the two successive monitoring intervals. The narrative attribution of summer erosion fluxes to vegetated/unvegetated plots is inconsistent with its following sentence; retain the raw volume table separately.

**Regression:** Xiliugou mean annual sand flux is related to the frequency of daily maximum winds above 6 m/s by the reported relation q=2×10⁻⁴ f^1.004, R²=0.656, N=6, P=.05. This small-sample relation is not a general transport law.

**Mechanism:** wind deposits sediment in winter/spring; summer flows may remove it. Multi-year net storage is not identical to gross aeolian transport. The authors argue that long-term fluvial export should approach long-term aeolian input.

**Discrepancies:** the paper describes tributaries flowing south-to-north but one later passage says north-to-south. A conclusion gives June 2014 where the monitored second interval is June 2015. Neither is silently corrected. This study is peripheral to clay pore morphology, but useful for uncertainty propagation, temporal support and distinguishing flux from storage.

### D2-P229: permafrost nitrogen inventory and machine-learning upscaling

**Bibliography:** Dan Kou and co-authors; Science of the Total Environment 650 (2019), 1795–1804; DOI 10.1016/j.scitotenv.2018.09.252. Compilation pages 229–238.

**Sampling:** 173 sites in summer 2013/2014; 519 pedons, comprising 342 three-metre cores at 114 sites and 177 shallow pits at 59 sites. Additional swamp-meadow profiles from earlier work are incorporated. Sites were accessed along major roads; the authors discuss representativeness across climatic and vegetation gradients, but this does not remove potential accessibility bias.

**Laboratory work:** air drying, 2 mm sieving and root removal; finer milling/sieving for total nitrogen analysis with Vario EL III. Surface texture is measured by laser particle-size analysis after organic-matter/carbonate removal; cation exchange capacity is also measured. Deep-core bulk density is estimated from an empirical carbon relationship calibrated on 51 natural profiles at 17 sites, with reported r²=0.46. Estimated bulk density is not a direct measurement at every deep-core interval.

**Models:** support vector machine and random forest predict 0–50 cm nitrogen density using longitude, latitude, altitude, mean annual temperature/precipitation, EVI, CEC and sand content. Leave-one-out validation, Taylor diagrams and scatterplots evaluate predictions. Deep stocks are extrapolated using empirical relationships. SVM/RF outputs are averaged; swamp meadow is handled separately by thematic upscaling. The workflow figure indicates 1000 iterations for uncertainty analysis; exact supplementary implementation is not independently verified here.

**Validation:** SVM Pearson r=0.84, RMSE=0.24 kg N/m²; RF r=0.88, RMSE=0.21 kg N/m² for 0–50 cm density. These are spatial stock-prediction results, not SEM image-classification results.

| Depth | Median N density (kg N/m²) | Median stock (Tg N) | Stock interquartile range (Tg N) |
|---|---:|---:|---:|
| 0–50 cm | 0.56 | 644 | 571–723 |
| 0–100 cm | 0.81 | 930 | 826–1039 |
| 0–200 cm | 1.22 | 1392 | 1241–1558 |
| 0–300 cm | 1.58 | 1802 | 1605–2008 |

**Three-metre stocks by grassland:** alpine steppe 754 Tg, alpine meadow 781 Tg, swamp meadow 267 Tg. The 1–3 m layer stores 872 Tg, reported as 48% of the total. Density decreases from southeast to northwest.

**Model comparison:** CLM4.5 underestimates top-metre stock by 59% for steppe, 21% for meadow, 78% for swamp meadow and 44% overall. Biological nitrogen fixation explains 83.2% of the sum-of-squares contribution in the authors’ GLM of CLM-derived spatial nitrogen density; all included processes explain 92.0%. These percentages are model-based attribution, not experimental proof of causality.

**Important qualification:** the observation-derived BNF comparison is itself estimated from MODIS NPP using a model-derived relation, not direct fixation measurement everywhere. Simulated 1995–2004 stocks are compared with observation-related 2010–2014 data; the authors justify this by slow nitrogen turnover. That assumption must remain visible.

**Future projection:** the discussion extrapolates active-layer deepening to estimate potential activation of approximately 246 Tg N. Treat this as a paper-specific scenario, not a verified present-day forecast or newly measured release.

**Review relevance:** peripheral methods context for ensembles, validation, spatial extrapolation and uncertainty. No clay-fabric images, pore morphology segmentation or learned image descriptors are reported in this record.

### D2-P239: three-dimensional gravel–structure interface model

**Bibliography:** Zia ur Rehman and Ga Zhang; Computers and Geotechnics 129 (2021), 103868; DOI 10.1016/j.compgeo.2020.103868. Compilation pages 239–253.

**Aim:** extend the two-dimensional elasto-plastic damage interface model to coupled orthogonal shear under monotonic and cyclic loading.

**Evidence base:** literature datasets for steel–gravel and concrete–gravel interfaces, including a concrete-face rockfill dam interface. The paper develops and validates a model; the retrieved validation experiments are not newly conducted by the authors within this article.

**Concepts:** resultant stress/strain response is treated as approximately homogeneous across shear paths; orthogonal component responses remain coupled. Irreversible volumetric strain depends on accumulated resultant shear strain; reversible dilatancy contains homotropic and aeolotropic components. Aeolotropy denotes asymmetric direction dependence and is distinguished by the authors from conventional anisotropy. Particle breakage motivates a damage description.

**Readable relations:**

$$\tau_f=\sigma\tan\phi$$

$$\eta_x=\eta_0\left(\frac{\tau_x}{\tau_f}\right)^2,\qquad \eta_y=\eta_0\left(\frac{\tau_y}{\tau_f}\right)^2$$

$$\varepsilon_{vd}=\varepsilon_{vd,ir}+\varepsilon_{vd,re},\qquad \varepsilon_{vd,re}=\varepsilon_{vd,re,a}+\varepsilon_{vd,re,h}$$

$$\begin{bmatrix}d\gamma_x\\d\gamma_y\\d\varepsilon_{3D}\end{bmatrix}=\mathbf C\begin{bmatrix}d\tau_x\\d\tau_y\\d\sigma\end{bmatrix}$$

Only one new coupling parameter, η₀, is added to the existing EPDI parameters. It is fitted to a three-dimensional monotonic stress–strain response or assigned based on experience. The reported example sets all use η₀=0.1; this is not established as universal.

**Parameter groups:** damage, strength, shear strain, reversible dilatancy, aeolotropy and compression, plus shear coupling. Existing parameters require cyclic constant-normal-stress tests and a compression test, with detailed determination referred to the earlier EPDI paper.

**Validation:** monotonic and cyclic two-/three-dimensional paths, including linear coupling, cross paths and rotational paths. Comparisons cover component stress–displacement curves, resultant response, displacement accumulation and volumetric change. The authors describe good agreement; no retrieved global numerical fit statistic is supplied.

**Extraction/implementation cautions:** interface thickness is described as approximately 5–10 D50, but Table 1 extraction prints 50 m and 100 m for example interfaces. Units are unresolved and must not be silently replaced. Several matrix denominators, sign functions and effective-shear-strain expressions are damaged in extraction. The compact equations above do not constitute a complete executable model.

**Review relevance:** adjacent constitutive context, not direct clay-pore imaging. Useful for separating direction-dependent response, resultant variables and accumulated deformation, but it does not quantify clay pore shape or fabric evolution.

### D2-P254: granitoid intrusions and tectonic interpretation

**Bibliography:** Li-Qiang Sun and co-authors; Lithos 362–363 (2020), 105479; DOI 10.1016/j.lithos.2020.105479. Compilation pages 254–268.

**Scope:** petrology, geochemistry, zircon U–Pb dating and Hf isotopes of the Delingha pluton. Outside the clay-pore literature scope, retained to ensure complete page accounting.

**Methods:** zircon separation by crushing, magnetic/heavy-liquid methods; LA-ICP-MS U–Pb analysis with a 193 nm laser, 33 µm spot, 6 Hz, 40 s; whole-rock XRF major elements and ICP-MS trace elements; LA-MC-ICP-MS Hf analysis with 40 µm spot, 8 Hz, 40 s. Standards and quality controls are reported. Weighted average ages are quoted at 95% confidence; individual analytical spot errors are 1σ.

**Results:** biotite-granite crystallisation ages 2483±19, 2451±19 and 2441±20 Ma; granodiorite ages 2345±11 and 2383±19 Ma. The authors distinguish an older approximately 2.48–2.44 Ga granite event from a younger approximately 2.38–2.35 Ga granodiorite event.

**Petrography:** biotite granite approximately 35–45% K-feldspar, 20–25% plagioclase, 25–30% quartz and 5–7% biotite. Granodiorite approximately 30–35% K-feldspar, 30–35% plagioclase, 25–30% quartz and 5–10% biotite. These are reported mineralogical ranges, not soil clay-fraction estimates.

**Interpretation:** both have I-type affinity; granodiorite additionally has oxidised A₂-type affinity. The authors infer older subduction-related magmatism, collision approximately 2.43–2.40 Ga, then post-collisional extension approximately 2.39–2.32 Ga. Initial magma temperature estimates are approximately/slightly above 780 °C for granite and above 860 °C for granodiorite. These are interpreted thermal/tectonic histories, not direct temperature measurements.

**Review use:** exclude from core quantitative clay-microstructure synthesis. Photomicrographs here describe crystalline rock mineralogy, not pore morphology or soil hydraulic behaviour. The regional evidence should not be recast as proof of a universal global tectonic history.

### D2-P269: palaeoliquefaction and earthquake back-analysis

**Bibliography:** Maqbool Yousuf, Syed Kaiser Bukhari and Gulam Rasool Bhat; Engineering Geology 293 (2021), 106302; DOI 10.1016/j.enggeo.2021.106302. Compilation pages 269–289.

**Aim:** use preserved injection dykes and fluid-escape structures, source-sediment properties and SPT data to infer plausible earthquake source areas, magnitude and threshold ground acceleration.

**Methods:** field cuts/trenches and geological logging; grain-size distributions, bulk/relative density, Atterberg limits and water content; groundwater observations from 74 boreholes; SPT at five locations; empirical magnitude/intensity relations and cyclic-stress back-analysis. The inferred earthquake parameters are not instrumental recordings.

**Sites:** Nagum, Palar, Pakherpora, Parigam and Narigund for SPT; additional observed structures at Lakhripora and Badipora. Source sands and silts are capped by finer layers in several sections. Dykes vary from narrow needles to metre-scale conduits, and the authors interpret some as evidence of multiple injection episodes.

**Key geometry:** Nagum dyke exceeds 2.5 m height with approximately 3.5 m base; a Palar dyke is approximately 3 m high and 0.8 m wide; Narigund dyke approximately 1.3 m long and 2–5 cm wide. These are macroscopic sedimentary structures, not microscopic pore descriptors.

**Susceptibility:** Methawoin, Pampur and recent alluvium are identified as relatively susceptible in the investigated setting; dense/coarse or clay-rich units are less susceptible. Groundwater and density matter in addition to grain size. Present groundwater conditions need not match those at the time of the inferred events.

**Back-analysis results:** magnitude approximately Mw 6.4–7.3 and PGA approximately 0.29–0.64 g. Intensity approximately 8.2 is estimated for the selected 21 km distance. Different empirical methods yield different magnitudes: magnitude-bound approximately 6.4; energy-stress approximately 6.7–7.3; intensity/distance relation approximately 6.7; the other intensity relation approximately 6.4.

**Table 5 extracted PGA values:**

| Site | Borehole 1: liquefied site (g) | Borehole 2: non-liquefied site (g) |
|---|---:|---:|
| Nagum | 0.37 | 0.41 |
| Palar | 0.35 | 0.63 |
| Pakherpora | 0.40 | 0.48 |
| Parigam | 0.30 | 0.34 |
| Narigund | 0.29 | 0.49 |

The largest extracted table value is 0.63 g whereas the narrative range ends at 0.64 g. Preserve both without inventing a correction. Narigund penetration resistance does not follow the other sites’ liquefied/non-liquefied ordering; the authors discuss post-event densification and ageing as possible causes.

**Readable methodological relation:** FS=CRR/CSR, with the triggering boundary taken at FS=1. Detailed CRR, correction-factor and PGA expressions have missing signs/fractions in extraction and are not transcribed as reliable computational equations.

**Source interpretation:** the authors favour intrabasinal faults and an unknown or poorly documented historical/late-Holocene event rather than confidently identifying a specific known earthquake. Single- versus two-event scenarios are discussed. No securely dated recurrence interval is established in the retrieved record.

**Critical flags:** the historical-event table contains claims requiring independent verification and is not treated as an authoritative modern earthquake catalogue. The table and narrative differ on one ancient-event year and on the number of listed events. Liquidity-index values in Table 3 do not obviously match the accompanying water-content/plasticity data; no values are recalculated or silently repaired. The extracted magnitude equations also have sign/parenthesis damage.

**Review relevance:** adjacent soil-hazard context. Do not equate macroscopic injection geometry with SEM pore morphology, or use back-calculated PGA as a current design recommendation without separate verification.

### D2-P290: clay-sediment microstructure review, open record

**Bibliography:** C. F. Moon; Earth-Science Reviews 8 (1972), 303–321. Compilation pages 290–300 reviewed here; the article continues beyond the block.

**Scope:** historical review of freshly deposited and compacted clay fabric, microscopy limitations, particle association, domains/tactoids and early compaction theories. This is a review, not a single controlled experimental dataset.

**Central distinction:** a fresh sediment is defined as material at the depositional interface, not simply an undisturbed sample taken at depth. Sampling, drying and even modest loading may reorganise fabric. Consequently, natural or unremoulded samples cannot automatically be used as evidence of original depositional structure.

**Technique critique:** optical microscopy may not resolve individual flakes; XRD basal-reflection intensity gives indirect orientation information and can miss the distinction between within-domain alignment and between-domain orientation. Transmission microscopy is limited by two-dimensional views and preparation/replication effects. SEM improves direct observation, but this block does not provide a modern quantitative image-analysis workflow.

**Historical models:** honeycomb/cardhouse arrangements; salt-flocculated, non-salt-flocculated and dispersed structures; face-to-face, edge-to-face and edge-to-edge associations; aggregates and turbostratic domains. The review questions treating dense clay sediments as collections of independent single plates.

**Domain argument:** packets of a few aligned flakes can themselves be randomly oriented. Thus strong local alignment does not necessarily imply bulk preferred orientation. The author discusses small packets of approximately two or three particles in freshly deposited laboratory kaolinite. This is a historical observation/interpretation, not a universal particle-count rule.

**Compaction:** geological compaction and engineering mechanical compaction are distinguished. Engineering preparation may include remoulding and controlled water-content changes, whereas burial-related compaction follows a different history. Water content facilitates rearrangement; the review discusses both increasing alignment and possible growth of domains with pressure.

**Evidence hierarchy:** the author explicitly labels a geometric simulation of domain emergence as speculative because it omits interparticle forces. Historical quickclay explanations are debated; they should not be presented as settled current consensus.

**Literature-review use:** strong conceptual relevance for multi-scale fabric, local versus global orientation, preparation artefacts and the danger of inferring microstructure from indirect bulk measurements. This record remains open; conclusions and later classification material are not claimed reviewed within pages 201–300.

## Cross-study synthesis: reviewer interpretation, not additional measured results

1. The retention study shows why density independence must specify the plotted quantity: gravimetric water content may converge while saturation curves remain separated.
2. The historical fabric review distinguishes local alignment inside packets from bulk alignment of packets. An image descriptor should specify its spatial scale and observation plane.
3. The interface model separates accumulated deformation, resultant variables and directional coupling. These concepts are relevant to constitutive modelling but do not substitute for pore-scale measurements.
4. The nitrogen inventory illustrates that ensemble predictions can depend on estimated input properties, extrapolation and spatial support. Validation scores must remain tied to the actual target and sampling design.
5. Sediment storage and transport flux are not interchangeable; similarly, a pore-volume distribution is not a direct measurement of connectivity or permeability.
6. Peripheral articles are retained for coverage but excluded from the core clay-pore evidence set. No claim is made that every article containing the word “structure” is a microstructural soil study.

## Duplicate and reused-data register

- D2-P192 is a continuation, not a new paper.
- D2-P209 reuses Boom-clay and clayey-silty-sand datasets; do not count them as new independent experimental campaigns.
- D2-P202 validates against earlier PRO experiments.
- D2-P239 validates against earlier interface experiments and extends the existing EPDI formulation.
- D2-P229 includes earlier swamp-meadow profiles and model-derived auxiliary quantities.
- D2-P290 reviews earlier fabric literature; cited papers are not separately verified merely because they appear in the bibliography.
- Whole-corpus duplicate reconciliation remains outstanding; this block alone cannot establish that the articles occur only once in the compilations.

## Verification and discrepancy register

| Flag | Pages | Issue | Handling |
|---|---:|---|---|
| V01 | 201–300 | Original page images unavailable locally | Text/caption review only; no visual-verification claim |
| V02 | 205, 207 | Damaged exponent signs and interleaved PRO comparison columns | Use clear narrative comparisons; unresolved coefficients omitted |
| V03 | 210–211 | Matric versus total suction and incomplete saturation | Preserve method and state distinctions |
| V04 | 215–217 | Missing negative B signs; Pearl A=2.56 versus prediction A=2.5 | Preserve narrative/table distinction |
| V05 | 216 | Inflection-point Eq. (18) ambiguous in extracted form | No silent repair or executable formula |
| V06 | 217 | Clayey-silty-sand initial void-ratio list conflicts with figure/list elsewhere | Retain as unresolved transcription/source discrepancy |
| V07 | 221 | Point totals differ from narrative order of magnitude | Do not silently select or rescale |
| V08 | 223–227 | Vegetated/unvegetated erosion attribution and flow direction conflict | Keep raw volume table and flag narrative |
| V09 | 227 | June 2014 versus monitored June 2015 | Flag date discrepancy |
| V10 | 231–236 | Deep bulk density and BNF are partly model-derived | Do not label all inputs directly measured |
| V11 | 243 | Interface thickness units extracted as metres | Unit verification outstanding |
| V12 | 246–249 | Damaged constitutive matrix/fraction expressions | Only readable structural relations retained |
| V13 | 274 | Liquidity-index values need checking against other table properties | Preserve printed values; no correction |
| V14 | 280–281 | Damaged cyclic-stress equations | Not implementation-ready |
| V15 | 285–286 | PGA table maximum 0.63 versus narrative 0.64; historical table discrepancies | Preserve distinctions; no modern hazard endorsement |
| V16 | 290–300 | Historical review incomplete at block boundary | Keep D2-P290 open for Block 19 |

## Individual page-by-page evidence ledger

All entries below refer to compilation page numbers in 2.pdf. “Text reviewed” means accessible extracted text was examined. Figure content is represented by captions and author discussion only; numerical curve digitisation and visual equation verification remain outstanding.

### Compilation page 201

**D2-P192**. Final reference page: effective-stress, retention, PDI, pore-class and tensile/shear literature. Closes the article from the preceding block; no new experiment.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 201, turn25search1.

### Compilation page 202

**D2-P202**. Title, abstract and motivation for power-density/efficiency compromise; internal/external polarisation and reverse salt transport identified.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 202, turn25search1.

### Compilation page 203

**D2-P202**. Spatial water/salt mass balances, local water/salt flux and support-layer resistance; Figure 1 mass-transfer schematic. Damaged detailed expressions flagged.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 203, turn25search1.

### Compilation page 204

**D2-P202**. Channel pressure losses, average flux, power density and efficiency definitions; experimental-literature validation setup and Figure 2.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 204, turn25search1.

### Compilation page 205

**D2-P202**. Pressure sensitivity and genetic-algorithm power optimisation; Figures 3–5. Exponent signs in membrane coefficients unresolved.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 205, turn25search1.

### Compilation page 206

**D2-P202**. Efficiency optimisation, NSGA-II Pareto frontier and compromise-selection discussion; Figures 6–7. Different objectives yield different pressure optima.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 206, turn25search1.

### Compilation page 207

**D2-P202**. TOPSIS example, quantitative compromise comparisons, conclusions, nomenclature and Table 1; column ordering checked against narrative.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 207, turn25search1.

### Compilation page 208

**D2-P202**. Subscripts, abbreviations and bibliography; closes the article. References are not independently reviewed datasets.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 208, turn25search1.

### Compilation page 209

**D2-P209**. Title/abstract, density and retention motivation, pore-structure context; establishes gravimetric versus saturation distinction.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 209, turn25search1.

### Compilation page 210

**D2-P209**. Pressure plate and vapour equilibrium, Pearl-clay properties, specimen preparation, salt/RH/suction table and grading Figure 1.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 210, turn25search1.

### Compilation page 211

**D2-P209**. Air-entry values 37/52/73 kPa; convergence above about 200 kPa; initial/wetted state Table 2 and Figure 2. Entrapped air retained.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 211, turn25search1.

### Compilation page 212

**D2-P209**. Boom-clay high-suction density comparison; bimodal Pearl-clay MIP evidence and smaller-pore similarity; Figures 3–4.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 212, turn25search1.

### Compilation page 213

**D2-P209**. Capillary diameter/suction relation and 1 µm/288 kPa example; clayey-silty-sand retention, Boom contours and Pearl PSD Figures 5–7.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 213, turn25search1.

### Compilation page 214

**D2-P209**. Author explanation of intra-/inter-aggregate behaviour; logarithmic air-entry versus saturated void-ratio relation; Figure 8.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 214, turn25search1.

### Compilation page 215

**D2-P209**. Transition slopes, Fredlund–Xing correction/parameter expressions, schematic Figure 9 and fitted-parameter Table 3. Signs/fractions flagged.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 215, turn25search1.

### Compilation page 216

**D2-P209**. Parameter workflow and ambiguous inflection Eq. (18); Pearl/Boom prediction setup and Figure 10. Measured partial saturation retained.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 216, turn25search1.

### Compilation page 217

**D2-P209**. Boom and clayey-silty-sand comparisons; Tables 4–5 and Figures 11–12. Initial void-ratio list discrepancy flagged.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 217, turn25search1.

### Compilation page 218

**D2-P209**. Conclusions, clayey-silty-sand Table 6 and references. Density effects depend on retention representation; closes article.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 218, turn25search1.

### Compilation page 219

**D2-P219**. Title/abstract, annual input estimates and wind–water interaction context; defines sediment input study.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 219, turn25search1.

### Compilation page 220

**D2-P219**. Regional setting, seasonal climate, tributary geometry and Figure 1 locations; three monitored dune segments introduced.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 220, turn25search1.

### Compilation page 221

**D2-P219**. TLS acquisition/registration, satellite bank mapping, error propagation, meteorology and drift potential; scanning Table 1. Point-count discrepancy flagged.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 221, turn25search1.

### Compilation page 222

**D2-P219**. Figure-only wind roses for 2006–2015; caption reviewed, directional frequencies not digitised.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 222, turn25search1.

### Compilation page 223

**D2-P219**. Wind/rainfall results, low-energy drift regime and surveyed sand fluxes; Figures 3–4. Vegetation flux attribution conflict flagged.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 223, turn25search1.

### Compilation page 224

**D2-P219**. Satellite-derived input and annual scaling; dune volume-change Table 2 and Figure 5. Raw signed volumes preserved.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 224, turn25search1.

### Compilation page 225

**D2-P219**. Time-support discussion and Figure 6 bank-position changes; maps/captions reviewed, no independent area measurement.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 225, turn25search1.

### Compilation page 226

**D2-P219**. Comparison with earlier saltation estimates; Figures 7–8. Distinguishes transported sand from sand actually deposited in channels.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 226, turn25search1.

### Compilation page 227

**D2-P219**. Wind-frequency regression, seasonal/interannual storage-release mechanisms and conclusions. Date/flux discrepancies retained.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 227, turn25search1.

### Compilation page 228

**D2-P219**. Bibliography; closes article without adding a new experimental dataset.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 228, turn25search1.

### Compilation page 229

**D2-P229**. Title/abstract, 1802 Tg three-metre nitrogen estimate and machine-learning/CLM comparison motivation.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 229, turn25search1.

### Compilation page 230

**D2-P229**. Study area, sampling access and 173-site/519-pedon design; shallow versus deep sampling distinction.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 230, turn25search1.

### Compilation page 231

**D2-P229**. Bulk-density estimation, laboratory nitrogen/texture/CEC methods, climate/EVI predictors, upscaling and depth/vegetation stock Table 1.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 231, turn25search1.

### Compilation page 232

**D2-P229**. Empirical deep extrapolation, separate swamp-meadow upscaling, CLM historical simulation and workflow Figure 1.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 232, turn25search1.

### Compilation page 233

**D2-P229**. BNF estimation and statistics; SVM/RF validation r and RMSE; regional stocks and CLM biases; Taylor Figure 2.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 233, turn25search1.

### Compilation page 234

**D2-P229**. Comparison with earlier nitrogen inventories and sampling bias discussion; spatial density maps and grassland comparisons Figures 3–4.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 234, turn25search1.

### Compilation page 235

**D2-P229**. Deep nitrogen, paper-specific thaw extrapolation and BNF attribution; Figure 5 and GLM Table 2. Scenario not treated as current forecast.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 235, turn25search1.

### Compilation page 236

**D2-P229**. Other nitrogen-process biases, conclusions, supplementary-data pointer and BNF comparison Figure 6; auxiliary BNF is model-derived.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 236, turn25search1.

### Compilation page 237

**D2-P229**. References, first continuation page; cited studies not independently reviewed here.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 237, turn25search1.

### Compilation page 238

**D2-P229**. Final references and article closure.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 238, turn25search1.

### Compilation page 239

**D2-P239**. Title/abstract and motivation for 3D gravel–structure interface model; coupling and damage framework.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 239, turn25search1.

### Compilation page 240

**D2-P239**. Interface thickness assumption, resultant strength and Mohr–Coulomb criterion; Figures 1–2 coupling evidence.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 240, turn25search1.

### Compilation page 241

**D2-P239**. Cyclic resultant response, envelope and dilatancy/coupling observations; Figures 3–7.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 241, turn25search1.

### Compilation page 242

**D2-P239**. Homogeneous resultant response, particle breakage and stress-increment concepts; Figures 8–11.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 242, turn25search1.

### Compilation page 243

**D2-P239**. Reversible/irreversible volumetric strain, coupling sensitivity Figures 12–13 and model-parameter Table 1; thickness units unresolved.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 243, turn25search1.

### Compilation page 244

**D2-P239**. Accumulated shear strain, reversible dilatancy bands and aeolotropy; Figure 14 two-dimensional monotonic validation.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 244, turn25search1.

### Compilation page 245

**D2-P239**. Normal compression and damage/evolution concepts; Figure 15 three-dimensional monotonic validation.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 245, turn25search1.

### Compilation page 246

**D2-P239**. Coupling index ηx/ηy, shear-strain equations and Figure 16; damaged matrix fractions not implementation-ready.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 246, turn25search1.

### Compilation page 247

**D2-P239**. Three-dimensional dilatancy and effective shear-strain concept; constants 1.1/0.2/1 reported; Figure 17.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 247, turn25search1.

### Compilation page 248

**D2-P239**. Modified stress-dilatancy integrands and 3×3 constitutive form; Figure 18 concrete–gravel monotonic comparison.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 248, turn25search1.

### Compilation page 249

**D2-P239**. Constitutive matrix and path-specific computation qualification; Figure 19 cyclic coupling comparison.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 249, turn25search1.

### Compilation page 250

**D2-P239**. Parameter identification and validation design; cross/rotational cyclic Figures 20–21. Existing EPDI calibration referred elsewhere.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 250, turn25search1.

### Compilation page 251

**D2-P239**. Inclined monotonic paths and Figure 22 concrete–gravel cyclic comparison; qualitative agreement reported.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 251, turn25search1.

### Compilation page 252

**D2-P239**. Cyclic steel/concrete interface validation, Figure 23 and main conclusions; no retrieved global error statistic.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 252, turn25search1.

### Compilation page 253

**D2-P239**. Final conclusions, Appendix A EPDI structure and references; closes article. Earlier datasets remain linked.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 253, turn25search1.

### Compilation page 254

**D2-P254**. Title/abstract, two granitoid events and tectonic motivation; outside core clay-pore scope.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 254, turn25search1.

### Compilation page 255

**D2-P254**. Regional geology and pluton background; Figure 1 map/age compilation.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 255, turn25search1.

### Compilation page 256

**D2-P254**. Petrography, zircon preparation/U–Pb analytical settings and whole-rock XRF/ICP-MS; Figure 2 map.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 256, turn25search1.

### Compilation page 257

**D2-P254**. Hf analytical settings and Figure 3 outcrop/mineral photomicrographs; mineral fractions, not soil pore descriptors.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 257, turn25search1.

### Compilation page 258

**D2-P254**. Standards, U–Pb ages and major/trace-element results; granite and granodiorite events distinguished.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 258, turn25search1.

### Compilation page 259

**D2-P254**. Figure 4 zircon CL/concordia panels for granite; weighted ages 2483±19, 2451±19, 2441±20 Ma.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 259, turn25search1.

### Compilation page 260

**D2-P254**. Granodiorite geochemistry/Hf results and Figure 5 ages 2345±11 and 2383±19 Ma.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 260, turn25search1.

### Compilation page 261

**D2-P254**. Hf distributions, two-event discussion and Figure 6 classification diagrams; initial temperature discussion begins.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 261, turn25search1.

### Compilation page 262

**D2-P254**. Zircon-saturation temperature interpretation, I-/A-type classification and Figures 7–8 geochemical trends.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 262, turn25search1.

### Compilation page 263

**D2-P254**. HFSE/Ga-Al evidence, Hf histogram Figure 9 and zircon-temperature Figure 10; source interpretations not direct measurements.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 263, turn25search1.

### Compilation page 264

**D2-P254**. Petrogenetic types and proposed crustal sources; Figure 11 discrimination diagrams.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 264, turn25search1.

### Compilation page 265

**D2-P254**. Tectonic setting argument, Hf-age Figure 12 and temperature/Sr-Y Figure 13; subduction interpretation qualified.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 265, turn25search1.

### Compilation page 266

**D2-P254**. Three-stage tectonic model, wider Siderian discussion, conclusions and Figure 14; regional inference retained as such.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 266, turn25search1.

### Compilation page 267

**D2-P254**. Conclusion closure, supplementary pointer, acknowledgements and first references.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 267, turn25search1.

### Compilation page 268

**D2-P254**. Final references; closes article, no clay-pore evidence added.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 268, turn25search1.

### Compilation page 269

**D2-P269**. Title/abstract, palaeoliquefaction back-analysis motivation and inferred Mw/PGA ranges.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 269, turn25search1.

### Compilation page 270

**D2-P269**. Karewa geological setting, field/laboratory methods, 74 groundwater boreholes and Figure 1.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 270, turn25search1.

### Compilation page 271

**D2-P269**. Five SPT sites, grain-size/geotechnical susceptibility and groundwater discussion; stratigraphic Table 1.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 271, turn25search1.

### Compilation page 272

**D2-P269**. Parigam dyke A/B/C and section B geometry; Figure 2 lithostratigraphy.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 272, turn25search1.

### Compilation page 273

**D2-P269**. Nagum/Palar structures and Table 2 grain-size statistics; multiple-injection interpretation.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 273, turn25search1.

### Compilation page 274

**D2-P269**. Figures 3–4 grading/plasticity and Table 3 properties; liquidity-index consistency unresolved.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 274, turn25search1.

### Compilation page 275

**D2-P269**. Pakherpora, Narigund and Badipora descriptions; groundwater Figure 5 and section Figure 6.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 275, turn25search1.

### Compilation page 276

**D2-P269**. Badipora geometry and Figures 7–8 Parigam injection features; captions reviewed, dimensions not independently measured.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 276, turn25search1.

### Compilation page 277

**D2-P269**. Possible source zones, single/two-event alternatives, intensity/magnitude methods and Figure 9.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 277, turn25search1.

### Compilation page 278

**D2-P269**. Magnitude methods and uncertainty; approximately 6.4–7.3 Mw range and Figure 10.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 278, turn25search1.

### Compilation page 279

**D2-P269**. Figure-only Nagum/Lakhripora fluid-escape structures, Figures 11–12; visual verification outstanding.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 279, turn25search1.

### Compilation page 280

**D2-P269**. Cyclic-stress triggering, CRR/MSF/overburden/fines corrections and Figure 13; damaged equations flagged.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 280, turn25search1.

### Compilation page 281

**D2-P269**. SPT normalisation, Narigund resistance anomaly and Figure 14; densification/ageing proposed.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 281, turn25search1.

### Compilation page 282

**D2-P269**. Threshold PGA interpretation and historical-event correlation begins; Figures 15–16.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 282, turn25search1.

### Compilation page 283

**D2-P269**. Figures 17–18 dyke geometry and source-zone alternatives; maps not independently measured.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 283, turn25search1.

### Compilation page 284

**D2-P269**. Historical correlation, seismic-origin criteria and magnitude Table 4; unknown event favoured rather than secure identification.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 284, turn25search1.

### Compilation page 285

**D2-P269**. Regional discussion and detailed PGA/SPT Table 5; extracted maximum 0.63 g versus narrative 0.64 g.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 285, turn25search1.

### Compilation page 286

**D2-P269**. Recommendations/conclusions, authorship and historical Table 6; historical catalogue claims not independently validated.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 286, turn25search1.

### Compilation page 287

**D2-P269**. Figures 19–20 historical intensity overlays and injected-material grading; figure/caption review only.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 287, turn25search1.

### Compilation page 288

**D2-P269**. Declaration/acknowledgements, references and Figure 21 seismicity/fault context.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 288, turn25search1.

### Compilation page 289

**D2-P269**. Final references and article closure.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 289, turn25search1.

### Compilation page 290

**D2-P290**. Title/abstract and introduction to fresh versus compacted clay fabric; historical review begins.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 290, turn25search1.

### Compilation page 291

**D2-P290**. Terminology and technique limitations: optical microscopy, XRD, light scattering and electron microscopy; biography excluded from technical evidence.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 291, turn25search1.

### Compilation page 292

**D2-P290**. Clay particle properties, fresh-sediment definition and sampling/loading artefacts; depositional-fluid chemistry.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 292, turn25search1.

### Compilation page 293

**D2-P290**. Honeycomb/cardhouse history and Lambe salt/non-salt/dispersed Figure 1; historical hypotheses, not current consensus.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 293, turn25search1.

### Compilation page 294

**D2-P290**. Freshness/2D-microscopy caveats and Van Olphen particle-association Figure 2.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 294, turn25search1.

### Compilation page 295

**D2-P290**. Face/edge association, aggregation and light-scattering evidence; aggregate Figure 3.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 295, turn25search1.

### Compilation page 296

**D2-P290**. Domains/turbostratic packets, early microscopy evidence and fresh-water kaolinite observations; distinction from single plates.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 296, turn25search1.

### Compilation page 297

**D2-P290**. Figure 4 kaolinite domains and explicitly speculative geometric explanation; local alignment versus random packet orientation.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 297, turn25search1.

### Compilation page 298

**D2-P290**. Historical quickclay debate and start of compacted-clay section; competing explanations retained.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 298, turn25search1.

### Compilation page 299

**D2-P290**. Engineering versus geological compaction and historical four-stage burial framework; remoulding caveat.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 299, turn25search1.

### Compilation page 300

**D2-P290**. Water-content/pressure effects, preferred orientation and domain growth discussion. Article remains open for Block 19.

Status: accessible text/captions reviewed; original visual verification outstanding. Source: 2.pdf, compilation page 300, turn25search1.

## Block audit and continuation

- Coverage ledger: 100 unique entries, compilation pages 201–300 inclusive.
- Unaccounted pages in this block: none in the retrieved text ledger.
- Visually verified original pages: none; this limitation applies to the entire block.
- Graph-digitised datasets: none.
- Damaged equations: explicitly flagged, not silently repaired.
- Closed article boundary: D2-P192 at page 201.
- Open article boundary: D2-P290, The Microstructure of Clay Sediments, continues on page 301.
- Next scheduled block: Block 19, Document 2 pages 301–400, beginning with that open review.
- Whole-corpus completion and duplicate audit: not claimed.
