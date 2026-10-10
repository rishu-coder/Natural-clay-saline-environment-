# Block 24: Document 2, pages 801–900

## Scope and verification
Source: 2.pdf, enterprise reference turn33search1, compilation pages 801–900 (source lines 7359–8604). Original paraphrased research notes based on retrieved text, tables and captions. All 100 page entries are accounted for. This is NOT a claim of line-perfect transcription or independent visual inspection. SEM images, figure sheets, plotted coordinates and original equation typography were not independently inspected or digitised. Supplementary/raw datasets were not obtained. Retrieved page-tag search returned unrelated passages; coverage was instead established by sequential source-line retrieval and explicit page boundaries. No public-source substitute was used for the compilation.

## Article inventory and continuity
| Pages in this block | Record | Identifier | Status |
|---|---|---|---|
|801–821|Evaluation and correction of the axial bearing capacity design methods for large-diameter steel pipe piles|10.1007/s11440-026-03262-5|Continues page800; closes821|
|822–838|Electrical resistivity-based evaluation of water retention and gas permeability in MICP-treated granite residual soils|10.1007/s11440-026-03267-0|Accessible text complete|
|839–847|Influence of Mineral Constituents on One-dimensional Compression Behaviour of Clayey Soils|HAL hal-01472596; Geotechnical Engineering46(3),2015|Cover plus article|
|848–857|Compressibility of montmorillonite/kaolinite mixtures in consolidation testing using discrete element method|10.1016/j.compgeo.2018.09.005|Accessible text complete|
|858–874|Volume change behaviour of clays: the influence of mineral composition, pore fluid composition and stress state|10.1016/S0167-6636(03)00070-X|Accessible text complete|
|875–884|A new correlation relating the shear strength of reconstituted soil to the proportions of clay minerals and plasticity characteristics|10.1016/j.clay.2011.04.021|Accessible text complete|
|885–889|Effect of clay mineralogy on coefficient of consolidation|Clays and Clay Minerals46(5),596–600,1998|Accessible text complete|
|890–900|Internal friction angle variation in a kaolin/montmorillonite clay mix and microstructural identification|10.1680/geot.13.P.081|Accessible text complete|

Eight article occurrences, including one carried over from Block23. These are not eight newly independent experimental datasets: the DEM and several comparison plots reuse published experiments. Reference-list entries are not counted as independently reviewed articles. Cross-corpus duplicate/version reconciliation remains pending.

## Detailed study records

### 1. Large-diameter steel pipe pile capacity: continuation
**Source:** pp801–821; Chen et al.,2026; DOI10.1007/s11440-026-03262-5. Peripheral to clay imaging, but relevant to separating constitutive mechanisms from empirical design correlations.

**Database:**42 static load tests, CPT/site information required, circular steel pipes, settlement0.1D or load plateau. Stated diameter criterion >0.8 m conflicts with included800 mm cases. Only28 cases separately report shaft/base and support component calibration. Four validation piles are stated to be independent of calibration database. Soil profiles classified by thickness-weighted cohesionless fraction:0–30% cohesive,31–69% mixed,70–100% cohesionless. Missing parameters are estimated, not directly measured: interface angle29° for cohesionless soils; cone factor14; OCR multiplier0.33. Source labels the multiplier as permeability in Table1, a notation inconsistency.

**Model:**Total capacity comprises outer shaft, annular base and soil-plug contributions. Poisson loading-direction factor1 compression/0.75 tension; dilatancy radial increment neglected for cohesive soil. PLR=plug height/penetration depth; IFR=incremental height/incremental penetration, not interchangeable by definition. The paper uses PLR as a practical proxy for large pipes. CPT cone diameter35.7 mm; radial displacement0.02 mm; atmospheric pressure101.3 kPa. Solver calibration on28 records minimizes variability with mean-ratio constraint. Site-specific recalibration explicitly advised. Annular unit resistance0.5qc cohesionless/qc cohesive; minimum plug0.2qc/0.35qc. Fifteen grouted-pile cases support0.2qc fit,R²0.87. Damaged exponents/signs in retrieved equations are not implementation-ready.

| Validation pile | Predicted shaft kN | Predicted base kN | Predicted total kN | Measured total kN | Reported total error |
|---|---:|---:|---:|---:|---:|
|TP1|17,940|12,848|30,788|28,200|9.2%|
|TP2|26,830|9,007|35,837|32,800|9.3%|
|TP3|21,029|12,524|33,553|30,000|11.8%|
|TP4|18,961|9,186|28,147|26,000|8.3%|

Source Tables3 pp812–813. TP1 prose says30,118 kN whereas table says30,788; preserve discrepancy. TP3 reported shaft error8.0% is inconsistent with printed21,029 versus18,447 kN; do not silently repair. TP4 prose says28,1147 versus table28,147. Tokyo PLR0.92/0.85 back-calculated from UWA results; Fujian TP3 measured plug23.9 m/PLR0.89; TP4 estimated0.97. Therefore not all validation inputs independently measured.

**Limitations:**Base components lack direct separate monitoring; double-walled tests proposed, not performed here. Parameter sensitivity assumes uniformqc, wall30 mm, unit weight19 kN/m³, qc10 MPa sand/2.5 MPa cohesive. PLR explanation on817 conflicts with increasing-resistance trend on816. Figure15/16 parameter labels have apparent swaps. Reported shaft<10% and base<30% are validation claims, not universal error bounds. No design compliance assessment made.

### 2. MICP, water retention, gas permeability and electrical resistivity
**Source:** pp822–838; Wang et al.,2026; DOI10.1007/s11440-026-03267-0.

**Material:**Granite residual soil near Shantou; sieved<4.75 mm and oven dried. Table1: sand fractions34/29/19.5%, fines17.5%; Gs2.65,LL49%,PL31.5%,PI17.5%,OMC36%,maximum dry unit weight16.8 kN/m³. Source calls it CL despite coarse-dominated gradation; retain classification as reported rather than independently endorsing it.

**Treatment/testing:**Untreated,0.5 M and1.0 M cementation groups;S. pasteurii ATCC11859. One grouting cycle at0.1 MPa; bacterial solution1.2 pore volumes,2-hour interval,cementation solution1.2 pore volumes. Mold200 mm diameter×300 mm height, specimen thickness150 mm; dry unit weight12.60 kN/m³ (75%maximum). Fifty-day drying monitoring. EC-5 VWC andTEROS21 suction sensors70 mm below surface;TH283X LCR/four copper electrodes5 cm apart. Electrode insertion depth inconsistently5/7 cm. CO2 gas flow,Darcy gas permeability;hydraulic conductivity measured separately. SEM/EDS/XRD samples from top only;carbonate gravimetric acidification. Replicate count not established in retrieved methods.

**Observations:**Suction starts increasing at~3/8/13 days;VWC decline~6/14/19 days untreated/0.5/1.0 M. Highest carbonate11.2% at1.0 M;reported gas permeability reduction93%. SEM binary-image porosity49.26%,46.89%,44.80% untreated/0.5/1.0 M. These are image-derived values, not independently validated3D pore fractions. Calcite supported by XRD peaks29.4°,39.4°,47.5° and increasedCa inEDS. Top-down treatment creates a vertical gradient, acknowledged by authors.

| Group | alpha kPa^-1 | n | m | Saturated VWC m³/m³ | Residual VWC m³/m³ |
|---|---:|---:|---:|---:|---:|
|Untreated|0.15|1.55|0.35|0.558|0.135|
|0.5 M|0.035|1.45|0.31|0.55|0.25|
|1.0 M|0.025|1.35|0.26|0.545|0.25|

Source Table2 p831. Saturated VWC for treated soils was assumed from curve trends, not directly measured. Resistivity–gas fitR²0.92;Archie andvan Genuchten coupling is calibrated correlation, not independently established field validation. Table3 header/value alignment ambiguous; do not export as verified coefficients. Gas methods usem² but Figure12 caption usesm/s and repeats conductivity-like values. Hydraulic values printed with damaged multiplication symbols on829 require original typography verification. Ion removal by rinsing is stated on827, while later chemistry explanation invokes residual/modified ionic conduction; causal separation unresolved. Field self-repair, methane mitigation andIoT deployment are prospects, not demonstrated experiments. No CT/MIP network connectivity measurement reported here.

### 3. Four-mineral compression/swelling mixtures
**Source:** pp839–847; Ye et al.,2015;HAL hal-01472596.

**Design:**49 mixtures:4 K/I,15 K/I/M,15 K/I/C calibration and15 K/I/M/C verification. Commercial Ca-montmorillonite,kaolinite,illite,chlorite;purity and particle-size equality explicitly imperfect. XRD Cu-Kalpha40 kV/40 mA,laser sizing,Atterberg limits,pycnometer. Slurry1.8LL,distilled water;61.8 mm diameter×20 mm fixed rings,greased. Saturation25 kPa>7 days;24-hour load stages25,50,100,200,100,50,100,200,400,800,1600 kPa. Compression index from200–1600 kPa;swelling/reloading interval description25–200 kPa conflicts with listed minimum unloading50 kPa.

| Mineral | Gs | LL% | PL% | Cc | Cs |
|---|---:|---:|---:|---:|---:|
|Kaolinite|2.66|76.3|60.3|0.17|0.025|
|Illite|2.72|47.1|27.9|0.25|0.041|
|Ca-montmorillonite|2.69|121.9|66.6|0.92|0.101|
|Chlorite|2.64|40.3|25.2|0.25|0.035|

Source Table1 p841. Nonlinear interpolation parameters Table3:compression alpha0.57,beta0.8,gamma0.9;swelling1.75,0.76,1.0. Chlorite compression prose alpha1.75 on844 conflicts with Table3 alpha0.57. Fifteen four-mineral verification mixtures:reported relative errors4.2–5.2% Cc and6.4–9.4% Cs. No natural-soil validation performed;future comparison proposed. Montmorillonite dominant,illite/chlorite weaker influence in tested materials. No new SEM/MIP evidence;do not infer a pore mechanism from mineral fractions alone. Equation extraction damaged and mass-percent/fraction convention must be checked before implementation.

### 4. DEM mixture consolidation and platelet flexibility
**Source:** pp848–857;Khabazian et al.,2018;DOI10.1016/j.compgeo.2018.09.005.

**Approach:**2D DEM,mechanical contacts,DDL repulsion andvan der Waals attraction;unlike-mineral electrostatic potentials treated separately. Flexible particles1–3 connected segments;axial/shear/bending interactions prevent separation. This is a simulation study using literature laboratory comparisons, not seven newly tested laboratory soils.

**Numerical specification:**PureM NaCl0.01/0.1 M flexible/rigid;M35/M50/M65/M100/M0 CaCl2 0.01 M flexible;293 K,dielectric80. M lengths100/200/300 nm;K1/2/3 μm. PureM900 particles in1400×1400 nm;M35 1600 particles/2627 segments in35000×35000 nm. Width variation tested forM35;not universal representative-volume proof. E0.02 N/μm²,Kn0.003,Ks0.0012 N/μm. CEC100/5 andspecific surface800/20 m²/g forM/K;Hamaker8.7×10^-21/1.0×10^-19 J. Strain rate0.001 reported without clear time-unit specification.

**Results:**Flexible particles lower porosity at500 kPa;improved experimental agreement especially>1000 kPa. IncreasingM increasesDDL contacts and decreasesmechanical contacts at30%strain;higherM retains higher porosity atsame stress. M35/M65 comparisons use Hammad2013 data. Loading/unloading fitted exponents5.77/3.95. Terms called consolidation coefficients here describe curve indices, not Terzaghi hydrauliccv. Equation notation in857 misidentifies one loading subscript;full formulas not exported as executable. Calibration againstM35 limits independence of subsequent comparisons. No code execution or new model validation performed for this review.

### 5. Mineralogy, fluid chemistry and stress-dependent volume change
**Source:** pp858–874;Di Maio et al.,2004;DOI10.1016/S0167-6636(03)00070-X.

**Materials:**PonzaNa-bentonite,commercialkaolin,Bisaccia andMarino soils,plusbentonite/kaolin mixtures. XRD andapproximate methylene-blue specific surface. Table1:LL390/50/110/50% forPonza/kaolin/Bisaccia/Marino;surface500/17/190/130 m²/g. PonzaNa-smectite70–80%;BisacciaCa-smectite30%;kaolin75–80%kaolinite withonly30%clay-sized fraction. Mineral fraction andgrain-size fraction differ.

**Methods:**2 cm fixed-ring specimens;distilled water,NaCl concentrations,cyclohexane anddry states. Powders generally not washed;native salts retained exceptwashedkaolin. Reconstitution at/abovefluid-specificLL;cyclohexane/dry preparation105°C3 days;matchingfluid atporousstones. Loads doubled/halved andheldthroughprimary/secondary response. Direct residual shear36 cm²,6 mm reversals,0.005 mm/min,~24 hbetween cycles. Dry-state effective stress/suction uncertain.

**Findings:**More smectite increaseswater compressibility/swelling;Cc/Cs differences decreasewithstress,butratecoefficientsremainstronglymineral-dependent. Ten percentbentonitealreadychangestime response. ConcentratedNaCl reducescompressibility;Ponza cv changes2–3 orders,Bisaccia~1 order,kaolinlittlechange. Kaolinsettlinglimits85%water/109%salt arelow-stress evidence,notcontradictionofweakchemistryeffectinoedometers. Initialwatercontentcanoutweighchemistryforlow-activitymaterials. Cyclohexane/drysoilsnegligibleswelling;cv0.015 cm²/s onlymeasurableathighstressfortwosoils. Residualangleswater~4°Bisaccia/~6°Ponza versus~15°saturatedsalt. Drystrengthupperboundmayincludesuction.

**Mechanism/evidence:**Mechanicalandchemicalswellingtimesdiffer:Bisaccia1 M20↔40 kPa inflection~40 minconsolidation/~1500 minswelling. NoSEMperformed;proposedtightdomainsareexplicitconjecture. Do not label this as direct imaging evidence. Cc/Cs areindices;cv/cs aretimecoefficients. SourceintrinsicrelationCc*=0.256eL−0.04 limited0.6<eL<4.5;Ponza waterexcludedasoutofrange. No universal mineral-only prediction justified withoutfluid/stress/preparation.

### 6. Fully softened shear correlations
**Source:** pp875–884;Tiwari/Ajmera2011;DOI10.1016/j.clay.2011.04.021.

**Design:**36Na-montmorillonite/kaolinite/quartz mixtures;82natural specimens (62landslides,8slopefailures,8debrisflows,4volcanic). Powders~90%M/~85%K;quartz<0.005 mm. LLslurryhydrated72 h;100×100×25 mm directshearbox;incrementalconsolidationfrom12.5 kPa;normalstresses50/100/150/200 kPa;submerged. Ratecapped0.01 mm/min. Fullysoftenedpeak2–6 mm,usually3–5 mm;testsendedafterremouldedpeak,notresidual. Residualanglesreusedfrom2005ring-sheardataset.

**Results:**IncreasingMstronglyreducesfullysoftenedangle;40%mineralcontentexample~10°M/quartz versus~30°K/quartz. LL/PI correlationsdependonmineralgroup;PIthreshold80. Table1 contains23regressionswithpiecewiseLL/PI/mineralboundaries. Equation5 printed−2.306(claycontent)+214.2 appears inconsistent with usualangle range;no silentcorrection. Normalizeddifference(phi_fs−phi_r)/phi_fs withLLrecommendedbyauthorswhenmineralogy/residualknown. Ternarychartusesapproximatefeldspar→quartzandilliteallocationbyspecificsurface;notuniversalmineralmapping.

**Verification:**Authorsreportmajoritynaturalsoilsestimatedwith75%accuracybyregressionsand>85%byternarychart;metricnotindependentlyrecomputed. Ballmillingandlimitedmineralcoverageaffecttransferability. FittedR²doesnotmeanout-of-sampleaccuracy. Fullysoftened,critical-stateandresidualterminologyshouldnotbeautomaticallymergedacrossdifferenttestprotocols. NoSEM/MIPnetworkdatahere.

### 7. Consolidation-rate dependence on mineralogy
**Source:** pp885–889;Robinson/Allam1998;Clays and Clay Minerals46(5),596–600.

**Methods:**Kaolinite,illite,montmorillonite,quartz<75 μm;60×20 mmgreasedfixedrings;waterremoulding~1.1LL,quartz37.6%;loadincrementratio1.0;48 hM-water/24 hothers. Falling-headkbeforeeachincrement;cv derivedfromk/(mv*gamma_w),notsolelycurve-fitting. WaterandCCl4;Na/Ca-dominanttreatedclays. Homoionizedstatesnotchemicallyperfect,asTable4retainsothercations.

**Properties:**LL53/131/321% K/I/M;PI21/53/263%;clay-sizedfraction29/64/98%,quartz2%. Cationtotals3.0/30.9/112.8 meq/100 g. Water:cv increaseswithpressureK/I/quartz,decreasesM. TrendpersistsforNa/Catreatments. CCl4:allincreasewithpressure;cv increases~1orderK,4ordersI,5ordersM;averagek increases~30/4500/75000timesK/I/M,quartz2.8times. Mechanicalversusphysicochemicalcontrolisauthors’interpretation. Nonpolarfluidexperimentsaremechanisticcomparisons,notpracticaltreatmentrecommendations. NoindependentSEMverificationofproposedaggregation.

### 8. Ca-montmorillonite/kaolin friction and microstructure
**Source:** pp890–900;Hattab/Hammad/Fleureau2015;DOI10.1680/geot.13.P.081.

**Materials/preparation:**KaolinP300~96%kaolinite;GreekMilosCa-M97.7%;fines<2 μm84/80%. VariablemixturesM0/10/35/50/65/75/100%. Slurry1.5LL,distilledwater,preconsolidation100 kPa. Specimendimensionsprinted35×35 mm;retainedasreported. DrainedsaturatedNCtriaxial,Bnear100%,backpressure300 kPa;isotropic200/600/1000 kPa. Post-test~1 cm³samples,liquidnitrogenfreeze-fracture/freeze-drying;vertical/horizontalSEMplanes,ImageJorientationroseanddepolarisationline.

**MIP:**AutoPoreIV9500,contactangle147°K/139°M/141°mixtures,surfacetension0.484 N/m. Printedmaximum200 kPa with3 nmradiusaccessisdimensionallysuspect;notcorrectedtoMPawithoutoriginalverification. Entrance-sizeevidence,notdirectporebodydiameter. BulkvoidratioandHg-derivedvoidratiooftenverydifferent;keepboth.

| Material | Initial porosity | Cc1 | Cc2 | Cs |
|---|---:|---:|---:|---:|
|K|0.51|0.24|notgiven|0.056|
|M10|0.52|0.37|notgiven|0.078|
|M35|0.69|0.65|0.64|0.092|
|M65|0.76|1.38|1.21|0.16|
|M100|0.82|1.81|1.32|0.19|

SourceTable4 p894. At600 kPa,qmax936/688/475/408/365 kPa forK/M10/M35/M65/M100 (Table3). UltimateM slopes1.02/0.83/0.62/0.58/0.56. Beyond~35%MfrictionapproachesM~15°;thisisamaterial-specificthreshold,notuniversalclayfractioncriterion.

**Micro–macro:**Isotropicloadingmainlyreducesinter-aggregatepores;finepores<0.02 μmK/<0.05 μmmixtureslittlechangeinthetestedrange. Peaks~100 μmprobablypreparationcracks. SEMorientationbecomesmoreisotropicunderisotropicloading;triaxialsheardevelopsface-to-facebands~40°,preferentiallyM,withmicrocracks/slipplanesinferred. M35late-shearMIPpeaks0.5/0.7 μm;duplicated200 kPalabelinprosepreventsdefinitivestressassignment. Figure15M55versusM65labeldiscrepancyandFigure14duplicatepanelletterretained. Post-mortemSEM/MIPassociationdoesnotdirectlytrackin-situbandformation. Earlieroedometricdataarecitedcomparisons,notnewindependenttests.

## Cross-study synthesis (reviewer interpretation)
- Mineralogy alone is insufficient: exchangeable cations, fluid chemistry, preparation and stress interval change compressibility and strength.
- Keep compression/swelling indices distinct from hydraulic consolidation/swelling rate coefficients; identical terminology in the DEM paper can otherwise cause category errors.
- Imaging porosity, mercury-accessible porosity and bulk void ratio are different measurements. MICP top-surface image fractions do not establish a whole-column 3D network.
- A fitted resistivity proxy needs chemistry and saturation calibration; high R² does not prove field portability.
- The ~35% montmorillonite threshold recurs in particular experiments but uses different material denominators and outcomes. Do not merge it with a universal clay-sized fraction threshold.
- SEM/MIP post-test evidence supports hypotheses about inter-aggregate collapse and localization, with preparation cracks and missing intrusion volume explicitly retained.

## Page-by-page ledger
All entries refer to 2.pdf, compilation page shown, enterprise source turn33search1. Text/table/caption review; original visual verification unresolved throughout.

### Page 801
Pile-paper notation and introduction; distinguish cohesive/cohesionless plugging mechanisms.

### Page 802
42-test database selection; capacity is shaft plus base; inferred CPT parameters and end influence zones.

### Page 803
Table 2: 42 pile cases; starred cases separately report shaft/base. Diameter criterion says >0.8 m but includes 800 mm cases.

### Page 804
Diameter, wall thickness and slenderness effects; UWA/ICP comparisons are dataset-specific.

### Page 805
Soil-type comparison begins; Figures 2–3 thickness/slenderness captions.

### Page 806
Cohesionless thickness classes 70–100%, mixed31–69%, cohesive0–30%; only28 component-complete cases used for calibration.

### Page 807
Shaft/annulus/plug decomposition; Poisson loading-direction factor; PLR and CPT cone diameter35.7 mm.

### Page 808
Modified diameter, cavity-expansion increment; Solver calibration on28 cases; site-specific recalibration caveat.

### Page 809
Annular and plug resistance; IFR replaced by PLR; thickness exponent2;15 grouted-pile cases used for minimum plug fit.

### Page 810
Plug coefficients and independent validation; Tokyo TP1/TP2; TP1 prose total differs from table.

### Page 811
Fujian TP3/TP4; TP3 plug measured23.9 m, PLR0.89; TP4 PLR estimated0.97. TP4 prose value malformed.

### Page 812
Table3 TP1–TP3 component predictions/measurements; CPTU profiles. TP1 table total30,788 kN.

### Page 813
Table3 TP4 total28,147 kN versus26,000 kN measured; parametric assumptions begin.

### Page 814
Cone resistance10/2.5 MPa, unit weight19 kN/m³; CPTU TP4 and diameter sensitivity.

### Page 815
Diameter/length sensitivity; figure parameter labels contain apparent thickness/diameter swaps.

### Page 816
PLR sensitivity: decreasing PLR increases shaft/base in proposed/UWA calculations.

### Page 817
Plug explanation conflicts with previous trend; cone-resistance sensitivity begins.

### Page 818
Conclusions and Figure20; shaft deviations within10% stated for validation, not universal guarantee.

### Page 819
Base prediction limitations; proposed double-walled experiments; data on request; references begin.

### Page 820
References continue; cited studies not independently reviewed here.

### Page 821
References close pile article.

### Page 822
MICP-resistivity article opens; abstract reports retention improvement30–50%, gas reduction93%, correlationR²0.92.

### Page 823
Research gap;0.5/1.0 M treatments;50-day monitoring;SEM/EDS/XRD and gravimetric carbonate.

### Page 824
Soil preparation <4.75 mm; Table1 gradation/limits; bacterial quality characterization.

### Page 825
200 mm mold,150 mm specimen,75% maximum dry unit weight;single treatment cycle; electrode depth discrepancy5/7 cm.

### Page 826
SWCC sensors EC-5/TEROS21;CO2 gas Darcy measurement; equations partly damaged.

### Page 827
Gas-relative permeability, Archie model and resistivity coupling; hydraulic conductivity procedure; equation/unit ambiguities.

### Page 828
Top-only microanalysis; suction rise at3/8/13 days; VWC decline6/14/19 days untreated/0.5/1.0 M.

### Page 829
Carbonate11.2% for1.0 M; conductivity values and SEM descriptions;93% gas reduction claim.

### Page 830
ImageJ porosity46.89/44.80%; EDS/XRD calcite; saturated VWC assumed from trends.

### Page 831
SWCC Table2; gas-permeability trend; Figure12 caption uses m/s despite intrinsic gas units m² in methods.

### Page 832
Resistance rises during drying; treated resistivity lower; early change not explained by water loss alone.

### Page 833
Archie/gas correlationR²0.92; Table3 header/value alignment ambiguous; mechanism discussion.

### Page 834
Untreated image porosity49.26%; top-down heterogeneity; field self-repair/emission benefits are proposed applications.

### Page 835
Vertical treatment gradient and prospects; conclusions;data on request;references begin.

### Page 836
References continue, including prior MICP pore-scale work; no independent review of cited papers.

### Page 837
References continue; IoT and field-scale literature not experiments in this paper.

### Page 838
References/affiliations close MICP article.

### Page 839
HAL cover for mineral-constituent compression paper; administrative page.

### Page 840
49 mixtures:34 calibration and15 verification;Ca-montmorillonite/K/I/C;XRD and purity caveat.

### Page 841
Tables1–2 properties and mixture design;1.8LL slurry;61.8×20 mm oedometer;25–1600 kPa stages.

### Page 842
K/I nonlinear interpolation; compression exponent0.57, swelling1.75;montmorillonite influence begins.

### Page 843
K/I/M exponents0.8 compression,0.76 swelling;ternary contours;calibration fits.

### Page 844
K/I/C compression gamma0.9, swelling1.0; prose alpha1.75 conflicts with compression table0.57.

### Page 845
Table3 parameter summary;general four-mineral correlations;equation extraction damaged.

### Page 846
15-mixture verification and conclusions;reported relative errors4.2–5.2% compression,6.4–9.4% swelling.

### Page 847
References close mineral-constituent article.

### Page 848
DEM mixture compressibility article opens;flexible/rigid particle comparison.

### Page 849
DDL forces for like/unlike minerals;mechanical/van der Waals forces;equations1–6.

### Page 850
Unequal-mineral potential;contact detection;1–3 connected segments per flexible platelet.

### Page 851
900 montmorillonite particles in1400×1400 nm domain;293 K;particle length distributions.

### Page 852
Simulation tables:NaCl0.01/0.1 M andCaCl2 0.01 M;E0.02 N/μm²;CEC/surface/Hamaker values.

### Page 853
Flexible assembly lower porosity at500 kPa;M35 domain35000×35000 nm,1600 particles,2627 segments;width check.

### Page 854
Contact calibrationKn0.003,Ks0.0012 N/μm;flexibility improves comparison above1000 kPa;contact counts.

### Page 855
M35/M65 experimental comparison;higher montmorillonite increases porosity and loading/unloading slopes.

### Page 856
Figures14–16 mixture curves and slope relationships;plots not independently digitised.

### Page 857
Fitted exponents5.77/3.95;conclusions/references. Loading/unloading indices not hydraulic cv.

### Page 858
Di Maio volume-change article opens;mineral/fluid/stress factorial comparisons.

### Page 859
Background and notation;separate Cc/Cs indices from cv/cs rate coefficients.

### Page 860
Ponza/Bisaccia/Marino/kaolin characterization;XRD and fall-cone;settling tests.

### Page 861
Table1 mineralogy/surface/limits;kaolin settling limits85% water versus109% salt;different stress regime.

### Page 862
Four fluid/state preparations;105°C3-day drying;2 cm specimens;load doubling/halving;fluid-matched stones.

### Page 863
Smectite controls compressibility and transient response;10% bentonite already changes time evolution.

### Page 864
Cc/Cs differences narrow at high stress;cv/cs depend strongly on mineral content;Figures7–9.

### Page 865
Concentrated NaCl reduces bentonite compressibility;Figures10–12.

### Page 866
Initial water content versus chemistry;cv changes2–3 orders Ponza,~1 order Bisaccia;kaolin little change.

### Page 867
Cyclohexane/dry comparison introduced;Figures16–19 salt and rate coefficients.

### Page 868
Figure20 fluid/state compression comparisons;initial void ratio remains important.

### Page 869
Cyclohexane rapid consolidation,negligible swelling;cv0.015 cm²/s measurable only at high stresses for two soils.

### Page 870
Residual direct shear6 mm reversals,0.005 mm/min;water friction4° Bisaccia/6° Ponza versus~15° salt.

### Page 871
Mechanical/chemical swelling distinction;Bisaccia1 M inflection40 min consolidation/1500 min swelling;intrinsic-index relation.

### Page 872
No SEM performed;proposed tight domains explicitly conjectural;dielectric mechanism hypothesis;conclusions begin.

### Page 873
Conclusions and references begin;fluid/mineral/stress effects retained.

### Page 874
References close volume-change article.

### Page 875
Fully softened shear correlation paper opens;36 mixtures;distinguish remoulded peak from residual.

### Page 876
100×100×25 mm shear box;LL slurry72 h;12.5→50 kPa consolidation;rate capped0.01 mm/min.

### Page 877
Normal stresses50/100/150/200 kPa;82 natural soils;purity90% M/85% K;remoulded peak2–6 mm.

### Page 878
Table1:23 regressions andR²;piecewise boundaries;equation5 suspicious and needs original check.

### Page 879
Mineral-specific strength relations;40% mineral gives~10° M/quartz versus~30° K/quartz;LL correlations.

### Page 880
PI threshold80;fully softened-minus-residual correlations;residual values reused from2005 study.

### Page 881
Normalizations by fully softened/residual angle;LL andPI thresholds;R² summaries.

### Page 882
Ternary chart;feldspar assigned to quartz and illite redistributed approximately;main limitation.

### Page 883
82-soil verification;authors report75% accuracy regressions and>85% ternary chart for majority;metric not recomputed.

### Page 884
Conclusions/references close fully softened paper;15% montmorillonite already influential.

### Page 885
Robinson/Allam consolidation-rate paper opens;60×20 mm rings;water/CCl4;direct k andmv used forcv.

### Page 886
Tables mineral properties/cations;Na/Ca-treated tests;CCl4 raisescv andk substantially.

### Page 887
Figures1–2 and homoionized-cation Table4;mechanical versus physicochemical interpretation.

### Page 888
Figures3–4 and conclusions:cv increases forK/I/quartz, decreases forM in water;all increase inCCl4.

### Page 889
References close consolidation-rate note.

### Page 890
Hattab2015 friction/microstructure paper opens;variable kaolin/Ca-montmorillonite material.

### Page 891
Kaolin~96%,GreekCa-M97.7%;SEM/laser size;activity andAtterberg changes.

### Page 892
1.5LL slurry,preconsolidation100 kPa;reported35×35 mm specimen;freeze-drying;Table1 limits.

### Page 893
AutoPoreIV9500;contact angles147/139/141°,surface tension0.484 N/m;printed200 kPa/3 nm mismatch;triaxialTable3.

### Page 894
Table4 isotropic compression/swelling indices;two slopes emerge;orientation depolarisation methodology.

### Page 895
Inter-aggregate pore collapse;fine pores<0.02 μm K/<0.05 μm mix little change;~100 μm peaks may be preparation cracks.

### Page 896
Ultimate-state slope1.02 K→0.56 M;~35% M approachesM response;friction~15° beyond threshold.

### Page 897
Bands~40° in montmorillonite fraction;M35 MIP after shear;0.5/0.7 μm peaks;duplicate stress label ambiguity.

### Page 898
Microcracks/localization interpretation;Figures17 and15–16;figure mixture55% versus65% discrepancy.

### Page 899
Conclusions:~35% material-specific threshold;Figures18–20;local slip mechanism inferred from post-test evidence.

### Page 900
Notation/references close friction article;next paper starts901.

## Verification and continuity audit
- Exactly100 consecutive ledger entries801–900, no page-number gaps.
- Eight article occurrences; carried-over pile article closes821; final friction article closes900.
- No claim that all figures were visually inspected. Page892 contains accessible text as well as a figure, despite the isolated search snippet showing only an image.
- Numerical discrepancies and damaged equation/unit conventions retained rather than silently corrected.
- Prior-block and full-corpus duplicate reconciliation not recomputed. Cited experiments reused by numerical/comparison studies not counted as new laboratory datasets.
- Next block begins901 with Microstructural organization of remoulded clays in relation with dilatancy/contractancy phenomena, DOI10.1007/s11440-019-00876-w. Only its opening was encountered for continuity; not reviewed as part of this block.
- This file is a research-note extraction, not an engineering design recommendation, regulatory compliance assessment or full-corpus completion claim.
