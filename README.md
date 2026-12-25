# A multistage sample for Detroit’s transportation survey

**Team Neyman · Namit Shrivastava and Nicholas Reign Lugu · SURV 745**

The proposed Detroit Transportation Security Survey needs **250 completed interviews in each of four age groups**. A single sampling rate would yield an estimated 228 interviews among adults aged 35–49 and 264 among those aged 50–64. We designed age-specific selection rates to close that gap while keeping fieldwork close to 25 completed interviews per sampled tract.

[Read the final report](Final%20deliverables/REPORT_NEYMAN.pdf) · [See the selected areas](Final%20deliverables/REPORT_NEYMAN_files/figure-pdf/selected-map-1.pdf) · [Inspect the sample file](Final%20deliverables/SAMPLE_NEYMAN.csv)

## How the sample works

```mermaid
flowchart TD
    A["Detroit tract identifiers and 2020 Census counts"] --> B["266 tracts and 614 block groups"]
    C["Age targets and expected response rates"] --> D["Composite measure of size"]
    B --> D
    D --> E["Select 40 tracts with probability proportional to size"]
    E --> F["Select one block group per tract"]
    F --> G["Allocate adult selections within age groups"]
    G --> H["Calculate base weights and anticipated precision"]
```

The sampling frame covers 480,102 adults. We combined age-specific counts with the planned sampling fractions to give each geographic unit a measure of the expected field workload. Larger values raise an area's chance of selection. The final step translates fractional allocations into whole numbers of people using the largest-remainder method.

| Age group | Assumed response rate | Planned selections | Target interviews |
| --- | ---: | ---: | ---: |
| 18–34 | 35% | 714 | 250 |
| 35–49 | 45% | 556 | 250 |
| 50–64 | 50% | 500 | 250 |
| 65+ | 65% | 385 | 250 |
| **Total** | | **2,155** | **1,000** |

These are design targets for civilian, non-institutionalized Detroit adults. The project selects geographic areas and specifies how interviewers would list households and sample adults in the field.

## What precision could the survey support?

If 15% of adults use public transit as their main mode of travel, a sample of 1,000 completed interviews would yield an estimated 95% margin of error between **±2.4 and ±3.0 percentage points** under design effects of 1.2 to 1.8. The [precision curves](Final%20deliverables/REPORT_NEYMAN_files/figure-pdf/fig-precision-curves-1.pdf) show how that range changes with the assumed proportion.

## Audit or rebuild the design

Use the [final submission folder](Final%20deliverables/) for a consistent set of sources, data and reports. Earlier versions remain at the repository root.

1. Trace Census inputs through the [Quarto source](Final%20deliverables/REPORT_NEYMAN.qmd) into the [tract frame](Final%20deliverables/FRAME1_NEYMAN.csv) and [block group frame](Final%20deliverables/FRAME2_NEYMAN.csv).
2. In the [sample listing](Final%20deliverables/SAMPLE_NEYMAN.pdf), follow one tract from its selection probability through the conditional block group draw. The CSV also records within-group rates, base weights and integer allocations.
3. To regenerate the files, work in a copy of the final folder. Run `quarto render REPORT_NEYMAN.qmd` with R, XeLaTeX and the packages listed in its setup chunk. The report writes the three CSVs. The companion R Markdown files turn the CSVs into printable listings for [tracts](Final%20deliverables/FRAME1_NEYMAN.Rmd), [block groups](Final%20deliverables/FRAME2_NEYMAN.Rmd) and the [selected sample](Final%20deliverables/SAMPLE_NEYMAN.Rmd). Map generation uses `sf` and `tigris` and needs cached or downloadable Census boundaries.

The report includes the weighting and variance estimation plans, data sources and a disclosure of AI use.
