# VRain: Rainfall Design Tools

Seven Windows programs for rainfall data preparation, areal rainfall, storm
analysis, frequency analysis and design rainfall. The interface is in Bahasa
Indonesia and English.

**Download:** [latest release](https://github.com/vempi/VRain/releases/latest)
(choose `VRain_Suite_v2026-12.zip` under *Assets*). No installation and no
Python needed. Extract everything into one folder, open `VRainMaster.exe`, then
*File → Load Demo* and *Run*.

**Documentation (Bahasa Indonesia):** https://hidro-docs.vercel.app/vrain

## Programs

| Program | Version | What it does |
|---|---|---|
| **VRainMaster** | v.6 | Start here. Runs the whole analysis for many stations and writes a Word report |
| **VRainBasin** | v.4 | Design storms per sub-basin from gridded rainfall, with HEC-HMS output |
| **VRainFreq** | v.6 | Frequency analysis: Normal, Log-Normal, Gumbel, Log-Pearson III, GEV, with goodness-of-fit tests |
| **VRainStorm** | v.5 | Storm events, dominant duration, Huff patterns, IDF and DDF curves |
| **VRainThiessen** | v.3 | Thiessen polygons and station weights |
| **VRainPrep** | v.3 | Cleans and aggregates rainfall tables |
| **VRainDownload** | v.2 | Satellite rainfall (GPM IMERG, GSMaP) through Google Earth Engine |

The result is a small file, `vrain_design_rainfall.json`, that the VBasin
catchment model reads directly.

## Release 2026-12 corrects calculation errors

All calculations were tested again for this release, and several errors in
earlier versions were corrected. Design rainfall, areal reduction factors and
Huff patterns can differ from earlier versions, so recompute any work in
progress. The details are in the
[release notes](https://github.com/vempi/VRain/releases/latest).

## About the files in this repository

The `src/`, `build/`, `demo/` and `help/` folders hold the older version of four
programs, published in April 2026. They do **not** contain the corrections above.
Use the programs from the release page, not this source code, for real work.

## Terms of use

Free for education, research and technical work, including commercial work.
Please do not redistribute, modify or sell the programs without written
permission: share the link to this page instead. The full licence is in the ZIP.
The software comes without warranty. Check the results before using them for
design decisions.

If you use VRain in a report or publication, please cite:

> Hendrawan, V. S. A. (2026). *VRain: Rainfall Design Tools* (version 2026.12).
> Universitas Gadjah Mada. https://github.com/vempi/VRain

**Vempi Satriya Adi Hendrawan, Ph.D.**, Department of Civil and Environmental
Engineering, Universitas Gadjah Mada · vempi@ugm.ac.id
