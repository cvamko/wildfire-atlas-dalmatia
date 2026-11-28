# Wildfires in Dalmatia: where they occur and what drives them

An interactive atlas of wildfires over 0.5 ha in Šibenik-Knin and Split-Dalmatia counties (Croatia) in the 2011 and 2013 fire seasons.

Data from Pavlek et al. (2016) and Jajtić et al. (2019), with interpretation drawing on Tekić et al. (2024).

## Files

- `index.html` is the whole atlas (maps and charts drawn with d3).
- `data/atlas.json` holds the boundaries, fire points, grid and model results.

## View locally

Open a terminal in this folder and run `python3 -m http.server`. Then open http://localhost:8000. Opening `index.html` directly from disk will not load the data.
