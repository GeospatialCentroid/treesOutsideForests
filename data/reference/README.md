# Reference inputs

The small inputs every stage reads, tracked in git. Everything else under
`data/` is ignored. Paths are set in the root `config.yml`.

## Boundary and grid layers

| File | Contents | CRS | Came from |
|------|----------|-----|-----------|
| `lower48MLRA.gpkg` | 221 Major Land Resource Area polygons; fields `MLRA_ID`, `MLRARSYM`, `MLRA_NAME`, `LRRSYM`, `LRR_NAME` | EPSG:4326 | Byte-identical copy of `neymanSampling/data/derived/mlra/lower48MLRA.gpkg` (24 February 2026), md5 `dcc56f178922bb4e24025f3bc8ec2ae6` |
| `lower48LRR.gpkg` | 21 Land Resource Region polygons; fields `LRRSYM`, `lrrNAME` | EPSG:4326 | Not recorded |
| `grid100km_aea.gpkg` | 2,310 cells of the 100 km grid the 1 km cell ids are built from | Albers equal area (NAD83) | Byte-identical copy of `neymanSampling/data/raw/grid100km_aea.gpkg` |

### What is known about the MLRA layer (checked 1 October 2026)

- The NRCS source file and version it was derived from are **not recorded**
  here or in `neymanSampling`. The symbols (56A and 56B as separate MLRAs)
  match the 2022 revision of the MLRA map, not the 2006 one.
- The boundaries are generalised: the 11 MLRAs of LRR F have 92 to 886
  vertices each for areas of 8,000 to 76,000 km². A partner working from the
  full-resolution NRCS layer will get slightly different per-MLRA areas and
  cell assignments along the boundaries.
- For LRR F the polygons are valid, each is a single part, none overlap, and
  their union equals the LRR F polygon of `lower48LRR.gpkg` exactly.
- Areas measured in the analysis CRS (EPSG:5070) agree with ellipsoidal areas
  within 0.003 % per MLRA. LRR F totals 366,491.4 km².
- `MLRA_ID` is this file's own running number (56 to 66 in LRR F), not an
  NRCS identifier; `MLRARSYM` is the NRCS symbol (52 to 56B).

The area tables built from this layer are `mlraAreas_lrr_F.csv` and
`aoiAreasByMlra_lrr_F.csv` (`estimates/tools/mlra_aoi_areas.R`).

## `sampleGrids/`

| File | Rows | Contents | Written by |
|------|------|----------|------------|
| `selectedSample_lrr_F_05_2026.csv` | 15,395 | The systematic sample of 1 km cells for LRR F: `id`, `MLRA_ID`, `LLR_ID` | May 2026 draw; reproduced byte for byte by `sampling/00_draw_sample_grid.R` |
| `selectedSample_lrr_G_draw_1400_05_2026.csv` | 25,207 | The same for LRR G (out of scope for now; kept for the replication test) | as above |
| `sampleFrame_marginalCells_03_2026.csv` | 2,222 | Boundary cells and whether the March 2026 grid contained them; pins the sampling frame across PROJ / GEOS versions | `sampling/tools/derive_frame_corrections.R` |
| `groundTruth_ids_lrr_F_06_2026.csv` | 218 | Cells with reference masks and the mask year (`year`, `id`) | not recorded |
| `testSetPartition_34_lrr_F_09_2026.csv`, `testSetPartition_44_lrr_F_09_2026.csv` | 134 each | The partner's two train / validation / test partitions of the labelled scenes (`sampling$partitions` in `config.yml`) | partner |
| `siteRoles_lrr_F_test34_09_2026.csv`, `siteRoles_lrr_F_test44_09_2026.csv` | 15,385 each | Role of every sampled cell under each partition | `sampling/00_prepare_sites.R` |
| `siteRoles_lrr_F_09_2026.csv` | 15,385 | Roles file without a partition key, older than the two above; no script reads it | not recorded |
| `evaluationPanel_lrr_F_09_2026.csv` | 1,100 | The evaluation panel for the model testing plan | `sampling/04_draw_evaluation_panel.R` |
| `evaluationPanel_lrr_F_t1_y2015.csv` | 165 | Tranche 1 panel cells with 2015 imagery; read only by `model/tools/harmonize_year_test.sh` | not recorded |
