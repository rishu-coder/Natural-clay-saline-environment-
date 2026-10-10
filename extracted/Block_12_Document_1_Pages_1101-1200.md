# Block 12: Document 1, compilation pages 1101–1200

## Evidence and scope

Source: 1.pdf, enterprise reference turn17search4. Reviewed source windows: lines 15847–16383. Page numbers refer to compilation positions, not printed journal pagination. This is an original analytical text-and-caption extraction, not a verbatim reproduction or full equation transcription.

No source PDF bytes or usable page-image data were available locally. No rendering, visual inspection, graph digitisation or image-derived measurements were performed. Image tokens alone are not visual evidence. Pages with only image placeholders remain unresolved, rather than being assigned plausible content. Embedded publisher directions were ignored.

All 100 positions are accounted for, but 23 have no substantive readable text: 1101–1114, 1190–1194 and 1196–1199. Accounting is not equivalent to reviewing their content. Readable captions on other pages do not establish that their figures have been visually verified.

## Inventory and continuity

| Record | Compilation pages | Publication | Status |
|---|---|---|---|
| B12-U | 1101–1114 | Unidentified image-only content | Identity, article boundaries and findings unresolved |
| B12-A | 1115–1136 | Cerrolaza and Delage (1997), Microstructure and volume change behaviour of soft clays: a boundary element simulation. International Journal for Numerical and Analytical Methods in Geomechanics 21, 665–686 | Complete text/caption coverage; equations damaged |
| B12-B | 1137–1165 | Locat and Lefebvre (1985), The compressibility and sensitivity of an artificially sedimented clay soil: The Grande-Baleine Marine Clay, Québec, Canada. Marine Geotechnology 6(1), 1–28. DOI 10.1080/10641198509388178 | Cover plus complete article; repeated publication already listed in Block 9 at 828–856 |
| B12-C | 1166–1179 | Juang and Holtz (1986), Fabric, pore size distribution, and permeability of sandy soils. Journal of Geotechnical Engineering 112(9), 855–868 | Complete text/caption coverage; main permeability equation incomplete |
| B12-D | 1180–1200 | Collins and McGown (1974), The form and function of microfabric features in a variety of natural soils. Géotechnique 24(2) | Partial record; continues at 1201; nine image-only pages within this segment |

Four identified publication records and one unresolved interval are represented. This is not a count of independent experiments. The duplicate flag is based on the matching title, authors, year and DOI in the current source and the earlier Block 9 record provided in this conversation. Earlier file bytes were not available for an independent text comparison. The printed opening header for B12-D gives 223–254, while the earlier BEM reference list gives 233–254 and the earlier reference year is inconsistent. Retain the primary opening metadata; do not treat these as separate publications.

## B12-A: Boundary-element pore-collapse simulation

### Experimental motivation versus model geometry

The paper draws on previously observed St. Marcel clay, not a new complete experimental programme. MIP gives a unimodal entrance-radius distribution centred near 0.18 µm, corresponding to 0.36 µm entrance diameter. SEM discussion describes an approximately 2 µm aggregate and approximately 0.5 µm interaggregate pores. The difference between entrance size and visible pore dimension is explicitly attributed to MIP's ink-bottle limitation. Sudden volume decrease above about 50 kPa in the cited clay compression curve is interpreted as progressive pore collapse. Source: pp. 1116–1118.

The simulation represents a two-dimensional continuous matrix containing randomly located circular pores. Matrix elasticity is linear and isotropic; local failure follows a Tresca criterion. The pore radii follow a specified Gaussian distribution with bounds and minimum spacing. This is a simplified synthetic numerical geometry, not a reconstruction of an exact SEM image. Water flow, pore-pressure dissipation and pore interconnections are not included; the authors describe the calculation as the drained skeleton response. Source: pp. 1115, 1119, 1124.

### Numerical process

A direct BEM formulation uses boundary displacements and tractions, with two-node linear elements. Six elements represent each pore and six each external side. Stress is evaluated near pore boundaries. When the criterion is reached at a boundary point, the whole pore is removed and its void volume becomes zero; the model is renumbered and solved at the next increment. Nonlinearity arises from changing geometry, not a fully resolved plastic zone around every pore. Source: pp. 1120–1128.

The authors report sensitivity checks supporting their discretisation for the examples. They do not establish a general convergence standard for arbitrary geometries. Integral kernels, stress tensors and the near-boundary distance rule have damaged mathematical typography and are not transcribed into executable equations here. Source: pp. 1121–1127.

### Reported model inputs and outputs

| Item | Printed value | Source |
|---|---|---|
| Number of pores | 58 | 1128–1129 |
| Minimum / maximum / mean pore-radius inputs | 0.1 / 0.46 / 0.18 µm | 1128 |
| Minimum pore separation | 0.1 µm | 1128 |
| Initial distribution standard deviation | 0.2 µm | 1128 |
| Initial void ratio | 1.40 | 1128 |
| Matrix Young's modulus / Poisson ratio | 50 MPa / 0.3 | 1129 |
| Initial pressure / increment | 100 / 20 kPa | 1129 |
| Stated loading endpoint | 280 kPa in loading description; 300 kPa in later endpoint discussion | 1129–1130 |
| Maximum compression index, first distribution | 5.24, associated with 140–160 kPa | 1130 |
| Inferred model preconsolidation pressure | 130 kPa | 1130 |
| Reduced distribution standard deviation | 0.1 µm | 1131 |
| Maximum compression index, narrower distribution | 6.34, associated with 160–180 kPa | 1131 |
| Loading–unloading swelling indices | 0.25 and 0.243 | 1134 |

These are model results and assigned properties, not independently measured St. Marcel calibration parameters. E = 50 MPa is selected as realistic and ν = 0.3 as standard; the authors explicitly call for experimental confirmation. The model comparison concerns compression-curve shape and qualitative mechanisms, not a reported statistical prediction error. Source: pp. 1129–1134.

### Limitations and inconsistencies

The model reaches e = 0.1 at the stated 300 kPa endpoint, which the authors call unphysical for whole clay. They interpret its void ratio as predominantly interaggregate and discuss a separate intraaggregate contribution around 0.6. That proposed addition is not applied to the printed results in this extraction. A second pore population is not implemented. Source: p. 1130.

Pore size alone does not determine collapse: boundary position and applied stress distribution also matter, with some smaller exterior pores collapsing earlier. A narrower size distribution produces more abrupt compression and greater apparent brittleness in the examples. Source: pp. 1131–1132.

The text prints the swelling/compression-index ratio as 15, inconsistent with the surrounding index magnitudes. The intended fraction or ratio cannot be recovered confidently from the text layer; no corrected ratio is substituted. The caption at 1125 calls a geometric maximum a diameter while the model inputs describe radii. These conventions require original-page verification. Source: pp. 1125, 1134.

Three-dimensional, partially saturated and damage-mechanics extensions are future work, not completed validation. Source: pp. 1134–1135.

## B12-B: Repeated Grande-Baleine sedimentation study

### Duplicate treatment

This is the same publication recorded in Block 9, not independent replication. It is retained here to account for compilation pages and check the repeated evidence. Its results must not be pooled twice. The cover's 2008 online posting is distinct from the 1985 journal publication. Source: pp. 1137–1138; prior Block 9 inventory in the conversation.

### Design and results rechecked in this copy

Natural clay has Swedish-cone sensitivity >300, specific gravity 2.75, clay-size fraction 55–70%, LL 26–30%, PL 18–23%, specific surface 24–26 m²/g and CEC 8–15 meq/100 g. Mineralogy is rock-flour-dominated, including quartz, feldspars and hornblende. The amorphous fraction is measured by the Ségalen method and should remain method-labelled. Source: pp. 1148–1149.

Two preparation routes are distinguished: ten successive suspension additions for sedimented specimens, and one bulk addition for accumulated specimens. Initial dispersion concentration is about 200 g/L; subsequent additions are about 100 g/L. Salinities 0.2 and 35 g/L represent the selected fresh and marine conditions. A hydrometer test identifies about 0.5 g/L as the material-specific transition between flocculation and dispersion. Source: pp. 1149–1151.

The first 10.2 cm cell is loaded to about 50 kPa, followed by unloading, trimming and transfer to a 6.35 cm cell for loading to about 1500 kPa. Loading ratio is 1:1.5 at 24-hour intervals and unloading ratio 1:2. Total test duration is 50–84 days. Four sedimentation-compression tests are reported. Source: pp. 1150–1151.

| Test | Route | Salinity g/L | Initial e | Sensitivity | Remoulded strength kPa |
|---|---|---:|---:|---:|---:|
| 4 | Sedimented | 0.2 | 2.725 | 26 | 0.34 |
| 5 | Sedimented | 35 | 5.632 | 6 | 1.54 |
| 6 | Accumulated | 0.2 | 3.943 | 21 | 0.74 |
| 7 | Accumulated | 35 | 5.109 | 7 | 1.51 |

Source: Table 5, p. 1152. Other flattened stress/index cells are not reconstructed. Test 6's ring slipped into a coarser basal region, giving about 47% clay fraction after transfer; its low compression index is therefore not a clean preparation-route comparison. Source: pp. 1153, 1157.

Natural and artificial curves differ below about 300 kPa and nearly converge above it; compression indices approach about 0.3 at high pressure. At equal pressure, natural material sustains a larger void ratio. The authors interpret this as stronger natural structuration and metastability. Source: pp. 1154–1158.

Artificial sensitivity is reported as 5–26 in the abstract and 6–26 in the later table/discussion. Lower salinity primarily reduces remoulded strength. Sensitivity can therefore arise without leaching in these artificial preparations, but this does not explain the full natural >300 sensitivity by itself. No sustained-loading stage tests delayed consolidation. Source: pp. 1138–1139, 1158–1161.

### Evidence hierarchy

Sedimentation-rate and fresh-sediment void-ratio tables are literature compilations, not new observations from the four tests. They should not be pooled as extra experiments. Proposed thixotropic, cementation and leaching mechanisms remain interpretations rather than isolated causal tests. Source: pp. 1142–1147, 1157–1161.

## B12-C: Sandy-soil fabric and permeability

### Materials and controlled comparisons

Soil A is 100% Ottawa sand; B is 90% sand + 10% kaolinitic clay; C is 70% sand + 30% clay. B has LL 16 and PI 3; C has LL 34 and PI 18. The kaolin component separately has Gs 2.65, LL 59, PI 22 and 76% below 2 µm. Do not substitute component properties for mixture properties. Source: pp. 1168–1169.

Pure sand is prepared by dry pluviation with 0.5% phenolic resin by dry mass to stabilise specimens for MIP. Mixtures use kneading compaction in five layers, with 30 tamps per layer. Medium/high efforts are selected to approximate standard/modified Proctor densities. Soil B cannot be reliably prepared at the desired modified-Proctor density; this missing condition is not inferred. Source: pp. 1169–1171.

Permeability is measured through the whole moulded specimen by falling head with back pressure up to 345 kPa, gradients 2–5 and top-to-bottom flow. Coefficients are reported at 20°C. Only two pure-sand specimens per effort are permeated; the other pure-sand specimens supply PSD data. MIP replication is not independent permeability replication. Source: p. 1171.

### MIP and measurement state

Pure-sand MIP pieces are about 12 × 8 × 8 mm and oven dried; mixture pieces are about 8 mm cubes and freeze dried. Three PSD pieces per pure-sand specimen and six per mixture specimen are reported, with small within-specimen variation. These are nested subsamples. Source: pp. 1171–1172.

Mercury surface tension is 0.484 N/m; contact angles are 147° for B/C and 154° for the resin-stabilised sand. The latter is measured for phenolic resin and used because of its surface properties. PSD is apparent entrance diameter, not directly imaged pore-body size. The Washburn equation itself is missing in the retrieved text and is not guessed. Source: p. 1172.

### Findings

Sand has one log-diameter mode near 200 µm. Mixtures have a small mode near 0.1 µm and a larger mode described as 10–100 µm in the results and 25–100 µm in the conclusions. Preserve the two ranges rather than silently choosing one. Source: pp. 1174, 1178.

For C at medium effort, dry/optimum/wet permeability values printed with Figure 6 are 4.5 × 10^-5, 7.3 × 10^-7 and 6.0 × 10^-7 cm/s. The large mode shifts downward from dry to optimum, with little additional difference between optimum and wet. The small mode is comparatively stable. Source: p. 1174.

Increasing effort reduces the large mode and permeability; increasing clay content also reduces the large mode. The small mode's position remains similar, but its probability density decreases with less clay. Effort comparisons are explicitly qualitative because water contents differ. Do not attribute all differences solely to compaction energy. Source: p. 1175.

The PSD derivative is defined on a logarithmic diameter scale. Its values cannot be interchanged with a derivative per linear micrometre without conversion and a clearly stated convention. Source: pp. 1172–1174.

### Model evidence and transfer limitation

A probability-based model uses the pore-size density function and an experimentally determined length function. The double integral, kernel and length notation are damaged in retrieval; no code-ready equation is supplied. Combined measured/predicted comparisons from this study and an independent earlier study give r² = 0.98. This is a regression-fit statistic for the reported comparison, not a universal uncertainty bound or guarantee for natural clay. Source: pp. 1177–1178.

The result should be contrasted with Block 9's Louiseville-clay transfer failures, not averaged into a universal PSD–permeability law. That comparison is reviewer synthesis based on the earlier conversation record; the earlier source was not reopened in this block.

## B12-D: Natural-soil microfabric, partial article

### Scope and preparation

The paper compares normally consolidated/lightly overconsolidated recent clays, silts and sands from marine, brackish, freshwater, aeolian and glacial environments. It seeks relationships between microfabric, deposition and sensitivity/collapse/expansiveness. The study does not isolate all depositional variables experimentally. Source: pp. 1180–1181, 1187.

SEM preparation is air-dry–fracture–peel–coat, with vertical sections and magnifications 20×–20,000×. Stereopairs and overlapping photographs support observation across scales. Drying and fracture are part of the observation state; these are not in-situ hydrated images. Source: p. 1181.

### Definitions available within this block

The authors introduce three feature classes: elementary particle arrangements; particle assemblages with definable boundaries and a mechanical function; and pore spaces within/between these features. Individual clay-platelet interaction is rare, whereas groups of face-to-face plates are common. Exact contact/orientation cannot always be resolved in partly discernible systems. Source: pp. 1188–1189.

Similar arrangements coexist in one soil and appear across depositional environments. Some types are more common in particular soils, but this does not establish a unique fabric for each environment. Larger grains in the studied alluvial silty clays generally do not touch; contacts are more common in some freshwater, aeolian and glacial samples. Coatings complicate the distinction between clean grain contact and coating-mediated contact. Source: p. 1189.

Table 1 at 1186 is severely flattened: site names, properties and behavioural labels cannot be safely aligned into a numerical matrix. The narrative at 1187 provides the reliable qualitative grouping. No repaired table is supplied.

Figure 8's readable caption at 1195 identifies connectors, irregular/regular aggregations, interweaving bunches and clay/granular matrices. Figure 13 at 1200 labels intra-elemental, intra-assemblage, interassemblage and transassemblage pore categories. These are caption-level identifications only. Detailed definitions and engineering-behaviour discussion appear after 1200 and are intentionally excluded here.

### Unresolved visual content and boundary

Pages 1190–1194 and 1196–1199 contain no substantive readable text. Their micrographs cannot be analysed from image tokens alone. The paper remains open at 1200; continue at 1201. No whole-paper conclusion is asserted from this partial record.

## Reviewer synthesis

- Pore-collapse modelling, MIP-based transport prediction and qualitative fabric classification address different outcomes and different representations. Circular disconnected model pores are not a measured transport network.
- Narrow pore-size distributions can yield abrupt model compression, but boundary location also affects collapse. Size statistics alone do not identify the order of failure.
- Strong fit within compacted sand/kaolin datasets does not establish transfer to natural structured clay. Material, phase properties, specimen preparation and flow geometry must remain attached to results.
- A repeated article is coverage, not independent corroboration. B12-B must not increase pooled study counts.
- Image-only pages remain missing evidence. Their presence in a 100-page ledger is not a substitute for OCR or visual inspection.

## Page-by-page evidence ledger

Source for each readable entry: turn17search4, corresponding compilation-page tag. All figure notes refer to captions/text, not visual inspection.

### Page 1101

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1101.

### Page 1102

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1102.

### Page 1103

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1103.

### Page 1104

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1104.

### Page 1105

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1105.

### Page 1106

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1106.

### Page 1107

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1107.

### Page 1108

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1108.

### Page 1109

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1109.

### Page 1110

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1110.

### Page 1111

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1111.

### Page 1112

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1112.

### Page 1113

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1113.

### Page 1114

Unidentified image-only page. Retrieval supplies a repeated image placeholder and no readable substantive content. Article identity, methods, values and findings remain unresolved. Source: turn17search4, page_1114.

### Page 1115

BEM article opening: elastic matrix, Gaussian circular pores and Tresca-triggered collapse; numerical study, not exact image reconstruction. Source: turn17search4, page_1115.

### Page 1116

Aggregate-scale motivation and prior MIP evidence; pore collapse proposed as a compression mechanism. Source: turn17search4, page_1116.

### Page 1117

St. Marcel entrance radius 0.18 µm, visible pore size about 0.5 µm and aggregate about 2 µm; ink-bottle distinction. Source: turn17search4, page_1117.

### Page 1118

SEM/compression captions and chalk analogy; no image measurements or new chalk dataset. Source: turn17search4, page_1118.

### Page 1119

Single-pore elastic-domain background; model excludes water circulation and pressure dissipation. Source: turn17search4, page_1119.

### Page 1120

Direct BEM, plane strain and boundary conditions; integral formulation typography damaged. Source: turn17search4, page_1120.

### Page 1121

Somigliana/Kelvin formulation and boundary diagram caption; no repaired kernels. Source: turn17search4, page_1121.

### Page 1122

Boundary coefficients, strain/stress tensors and plane-strain constants; equations require original-page verification. Source: turn17search4, page_1122.

### Page 1123

Two-node linear boundary interpolation, Jacobian and outward normal; no executable reconstruction. Source: turn17search4, page_1123.

### Page 1124

Matrix system and random pore generation to target e; bounds, spacing and elastic inputs specified. Source: turn17search4, page_1124.

### Page 1125

Six elements per pore and per outer side; reported sensitivity checks; caption radius/diameter ambiguity. Source: turn17search4, page_1125.

### Page 1126

Near-boundary stress points and quasi-singular integration; distance-rule symbols damaged. Source: turn17search4, page_1126.

### Page 1127

Normal/shear boundary loads and incremental process; local Tresca event removes an entire pore. Source: turn17search4, page_1127.

### Page 1128

Pore deletion/renumbering; 58 pores, radius inputs 0.1/0.46/0.18 µm, SD 0.2 µm, e 1.40. Source: turn17search4, page_1128.

### Page 1129

E 50 MPa and ν 0.3 assigned; pressure 100 kPa with 20 kPa increments to stated 280 kPa. Source: turn17search4, page_1129.

### Page 1130

C_c 5.24 and yield 130 kPa; unphysical whole-soil e 0.1 at stated 300 kPa; missing intraaggregate population. Source: turn17search4, page_1130.

### Page 1131

Boundary position affects collapse order; SD 0.1 µm gives C_c 6.34 at 160–180 kPa. Source: turn17search4, page_1131.

### Page 1132

Narrower distribution has no strain below 120 kPa and greater abruptness; geometry captions only. Source: turn17search4, page_1132.

### Page 1133

Loading/unloading comparison captions; curves not digitised. Source: turn17search4, page_1133.

### Page 1134

Swelling indices 0.25/0.243; printed ratio 15 unresolved; model conclusions and proposed extensions. Source: turn17search4, page_1134.

### Page 1135

Future partially saturated/damage extensions and references; cited studies not new experiments. Source: turn17search4, page_1135.

### Page 1136

References close BEM article; no additional model results. Source: turn17search4, page_1136.

### Page 1137

Grande-Baleine cover: 1985 journal date distinct from 2008 online posting; repeated Block 9 publication. Source: turn17search4, page_1137.

### Page 1138

Abstract: artificial 0.2/35 g/L preparations, sensitivity 5–26 versus natural >300. Source: turn17search4, page_1138.

### Page 1139

Artificial sensitivity without leaching and contextual submarine-clay discussion. Source: turn17search4, page_1139.

### Page 1140

Study scope and literature-review distinction; comparisons with other sites are contextual. Source: turn17search4, page_1140.

### Page 1141

Site-map caption and sedimentation-rate methodology; no map extraction. Source: turn17search4, page_1141.

### Page 1142

Literature sedimentation rates and soil-formation stages; not four-test primary observations. Source: turn17search4, page_1142.

### Page 1143

Sedimentation-rate table first part; flattened row alignment not repaired. Source: turn17search4, page_1143.

### Page 1144

Sedimentation-rate table continuation; conventional/compaction-corrected rates kept distinct. Source: turn17search4, page_1144.

### Page 1145

Fresh-sediment void-ratio literature table; not new experimental replicates. Source: turn17search4, page_1145.

### Page 1146

Prior artificial-clay studies and proposed structuration mechanisms. Source: turn17search4, page_1146.

### Page 1147

Literature review closes; Grande-Baleine material introduced. Source: turn17search4, page_1147.

### Page 1148

Natural rock-flour clay, OCR 1.5–3.6, sensitivity >300 and site history. Source: turn17search4, page_1148.

### Page 1149

Mineralogy/index tables and successive versus bulk suspension addition; concentrations distinguished. Source: turn17search4, page_1149.

### Page 1150

10.2-to-6.35 cm cell sequence, 50-to-1500 kPa loading and 50–84 day duration. Source: turn17search4, page_1150.

### Page 1151

Four sedimentation-compression tests and material-specific 0.5 g/L transition. Source: turn17search4, page_1151.

### Page 1152

Table 5: tests 4–7 e, salinity, sensitivity and remoulded strength; other damaged cells not reconstructed. Source: turn17search4, page_1152.

### Page 1153

Test 6 sampling-ring slip into coarse basal material; reloaded fraction differs. Source: turn17search4, page_1153.

### Page 1154

Curves differ below about 300 kPa and nearly merge above; salinity/index comparison. Source: turn17search4, page_1154.

### Page 1155

Compression indices approach about 0.3 at high stress. Source: turn17search4, page_1155.

### Page 1156

Preparation-specific maximum compression versus initial e; includes earlier data. Source: turn17search4, page_1156.

### Page 1157

No quasi-preconsolidation observed; natural skeleton sustains greater e; test 6 confounded. Source: turn17search4, page_1157.

### Page 1158

Sensitivity 6–26 in discussion; lower salinity mainly reduces remoulded strength. Source: turn17search4, page_1158.

### Page 1159

Sensitive artificial clay without leaching; plasticity–sensitivity comparison restricted to unleached cases. Source: turn17search4, page_1159.

### Page 1160

No sustained-loading investigation; leached natural clay falls outside simple unleached correlation. Source: turn17search4, page_1160.

### Page 1161

Conclusions, delayed-consolidation interpretation and references begin. Source: turn17search4, page_1161.

### Page 1162

References only; not independent experiments. Source: turn17search4, page_1162.

### Page 1163

References only; not independent experiments. Source: turn17search4, page_1163.

### Page 1164

References only; not independent experiments. Source: turn17search4, page_1164.

### Page 1165

Final references close repeated article. Source: turn17search4, page_1165.

### Page 1166

Sandy-soil article opens: MIP plus back-pressure falling-head tests and probability-based prediction. Source: turn17search4, page_1166.

### Page 1167

Fabric versus equal void ratio; earlier study context and rationale. Source: turn17search4, page_1167.

### Page 1168

Soils A/B/C: 100/90/70% sand with 0/10/30% clay; mixture LL/PI and classifications. Source: turn17search4, page_1168.

### Page 1169

Kaolin-component properties and compaction matrix; Table 2 flattened, no full row reconstruction. Source: turn17search4, page_1169.

### Page 1170

0.5% resin stabilisation for sand; kneading mixtures in five layers with 30 tamps. Source: turn17search4, page_1170.

### Page 1171

Soil B high-effort condition unavailable; whole-mould flow, 345 kPa back pressure, gradients 2–5. Source: turn17search4, page_1171.

### Page 1172

MIP subsampling, drying routes, surface tension 0.484 N/m and contact angles 147°/154°. Source: turn17search4, page_1172.

### Page 1173

PSD/density-function captions for mixture and pure sand; no digitised curves. Source: turn17search4, page_1173.

### Page 1174

Sand mode 200 µm, mixture modes 0.1 and 10–100 µm; C medium-effort dry/optimum/wet k values. Source: turn17search4, page_1174.

### Page 1175

Large-mode/permeability decrease with effort and clay; effort comparison confounded by different w. Source: turn17search4, page_1175.

### Page 1176

Comparative PSD captions only; no reconstructed graph series. Source: turn17search4, page_1176.

### Page 1177

Probability model integral damaged; combined measured/predicted regression r² 0.98. Source: turn17search4, page_1177.

### Page 1178

Conclusions give large-mode range 25–100 µm; preserve difference from earlier 10–100; references begin. Source: turn17search4, page_1178.

### Page 1179

References close sandy-soil study. Source: turn17search4, page_1179.

### Page 1180

Natural-soil microfabric opening: multilevel arrangements and depositional/behavioural comparison. Source: turn17search4, page_1180.

### Page 1181

Air-dry/fracture/peel/coat, vertical SEM sections 20–20,000× and stereopair/overlap methods. Source: turn17search4, page_1181.

### Page 1182

Figure 1 caption lists earlier conceptual fabrics; not newly measured geometries. Source: turn17search4, page_1182.

### Page 1183

Earlier platelet models and laboratory-clay literature; secondary context. Source: turn17search4, page_1183.

### Page 1184

Group/domain literature and natural-soil complexity; secondary context. Source: turn17search4, page_1184.

### Page 1185

Pore-boundary classification motivation and natural-soil sample scope. Source: turn17search4, page_1185.

### Page 1186

Table 1 severely flattened; property/site/behaviour alignment unresolved. Source: turn17search4, page_1186.

### Page 1187

Narrative marine/brackish/freshwater/aeolian/glacial groups and behaviours. Source: turn17search4, page_1187.

### Page 1188

Three feature classes: elementary arrangements, assemblages and pore spaces. Source: turn17search4, page_1188.

### Page 1189

Rare individual-plate contacts, common groups, partly discernible systems and coating-mediated contacts. Source: turn17search4, page_1189.

### Page 1190

Image-dominant page with no substantive readable text. Micrograph/caption content is not independently available; no visual findings or measurements inferred. Source: turn17search4, page_1190.

### Page 1191

Image-dominant page with no substantive readable text. Micrograph/caption content is not independently available; no visual findings or measurements inferred. Source: turn17search4, page_1191.

### Page 1192

Image-dominant page with no substantive readable text. Micrograph/caption content is not independently available; no visual findings or measurements inferred. Source: turn17search4, page_1192.

### Page 1193

Image-dominant page with no substantive readable text. Micrograph/caption content is not independently available; no visual findings or measurements inferred. Source: turn17search4, page_1193.

### Page 1194

Image-dominant page with no substantive readable text. Micrograph/caption content is not independently available; no visual findings or measurements inferred. Source: turn17search4, page_1194.

### Page 1195

Figure 8 caption identifies connectors, regular/irregular aggregations, interweaving bunches and clay/granular matrices. Caption-only coverage. Source: turn17search4, page_1195.

### Page 1196

Image-dominant page with no substantive readable text. Micrograph/caption content is not independently available; no visual findings or measurements inferred. Source: turn17search4, page_1196.

### Page 1197

Image-dominant page with no substantive readable text. Micrograph/caption content is not independently available; no visual findings or measurements inferred. Source: turn17search4, page_1197.

### Page 1198

Image-dominant page with no substantive readable text. Micrograph/caption content is not independently available; no visual findings or measurements inferred. Source: turn17search4, page_1198.

### Page 1199

Image-dominant page with no substantive readable text. Micrograph/caption content is not independently available; no visual findings or measurements inferred. Source: turn17search4, page_1199.

### Page 1200

Figure 13 caption labels intra-elemental, intra-assemblage, interassemblage and transassemblage pores. Detailed definitions lie after this block; article continues at 1201. Source: turn17search4, page_1200.

## Audit and handover

- 100 ordered page entries, 1101–1200 inclusive; 23 explicitly unresolved textless pages.
- Four identified publication records: three complete within the block, including one repeated publication, and one outgoing partial record. Unidentified pages may contain additional publications; their number is not known.
- No full visual verification or equation reconstruction is claimed. No local source PDF was available.
- No source values were rescaled, corrected or supplemented by simulated experimental data. The BEM geometry is the paper's numerical model, clearly distinguished from observed material.
- Duplicate B12-B is not new independent evidence. Other whole-corpus duplicates remain unchecked.
- B12-D remains open at 1200. Continue at 1201 in Block 13, pages 1201–1300; do not count its continuation as a new article.
- Whole-corpus extraction remains incomplete. Pages 1101–1114 and the nine image-only pages in B12-D require source-image/OCR recovery before a complete review can be claimed.
