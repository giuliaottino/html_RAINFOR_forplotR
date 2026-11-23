# forplotR example: ForestPlots.net / RAINFOR field sheet

Supplementary example for the manuscript describing the R package **forplotR**.

A 1-ha permanent plot (100 subplots of 10 x 10 m) read from a ForestPlots.net standard field sheet (`input_type = "field_sheet"`).

## Files

- `index.html`: field report written by `forplot_balance()` (collection balance, subplot pages, floristics and phytosociology, checklist; it can be printed to PDF from the browser). The button at the top opens the map.
- `map.html`: interactive plot map written by `forplot_map()` (Leaflet), with a button back to the report.

## Data

Real census data of plot RUS01 (Atlantic Forest, Brazil), distributed with the package as the dataset `RUS01`.

## How it was made

```r
fp <- file.path(tempdir(), "RUS01.xlsx")
openxlsx::write.xlsx(forplotR::RUS01, fp)
forplot_map(fp, input_type = "field_sheet", vertex_coords = corners, language = "en",
            report_url = "index.html")
forplot_balance(fp, input_type = "field_sheet", language = "en", map_url = "map.html")
```

Team names were replaced by a generic label for double-anonymous review.
