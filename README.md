# Whole-Ecosystem Warming Shifts Dormancy Timing but Not Chill-Dependent Dormancy Dynamics in Boreal Plants

Code and data used to analyze how whole-ecosystem warming affects bud dormancy (budbreak forcing requirements and deacclimation) of boreal overstory and understory species at the SPRUCE experiment.

## Analysis

The folder contains:

### Data files

* **All_SPR_100826.csv**: cold hardiness and deacclimation data, with Species, Collection, Treatment, Plot, deacclimation days (deacc.days, days under forcing conditions; 0 = cold hardiness at collection), LTE (low temperature exotherm = cold hardiness measurement), and LTEOutliers (outlier flag).
* **budbreak_final_100826.csv**: budbreak assay data for individual cuttings, with Species, Collection, Treatment, Plot, CO2, Date_Day_One (date placed under forcing), days_to_bb (days to budbreak), Season, and Analysis (1 = broke, 0 = did not break, −1 = dried, −2 = not collected).
* **SPR_weather_data_100826.csv**: overstory (2 m) air temperature by Plot; used for overstory chill accumulation and corrected plot temperature (ΔT) calculations.
* **SPR_weather_data_0_5_100826.csv**: understory (0.5 m) air temperature by Plot; used for understory species when snow is absent.
* **SPR_weather_data_100826_TS_0_avg.csv**: soil surface (0 m) temperature by Plot; used for understory species when snow is present.
* **Spruce_Snow_On_Ground_100826.csv**: daily snow presence (1 = present, 0 = absent) per plot, from PhenoCam observations; used to select the understory temperature record.

### Analysis file

* **Dormancy_SPRUCE_Analysis.Rmd**: analysis, figure, and supplementary table code.

Species codes:
* Overstory (2 m): LALA (*Larix laricina*), PIMA (*Picea mariana*)
* Understory (0 / 0.5 m): CHCA (*Chamaedaphne calyculata*), RHGR (*Rhododendron groenlandicum*)

## How to run the analysis

1. All analysis and data files should be in the same folder. The working directory is set automatically to the folder containing the .Rmd file. 
2. Open the .Rmd file and run the chunks in order, starting with the packages and shared constants chunks, then the data import, chill accumulation, and corrected temperature (ΔT) chunks.
3. Steps within the analysis are annotated in the code. The main sections are:
   * Chill accumulation (Dynamic Model) per plot, with understory temperature based on snow presence
   * Budbreak data and  of forcing sensitivity
   * Deacclimation rates and deacclimation sensitivity
   * Forcing requirement and deacclimation potential (Ψdeacc) as functions of accumulated chill
   * Cold hardiness at budbreak and predicted time to budbreak (cold hardiness framework)
4. Main figures, supplementary figures, supplementary tables, and supplementary notes are in separate chunks at the end of the file. These chunks use objects created earlier, so the full analysis must be run first. Lines to export figures (`ggsave`) and tables (`write_xlsx`) are commented out; update the file paths before using them.


## Data, code, and materials availability

The raw environmental data, cold hardiness data, and snow cover data are available at:

* https://doi.org/10.3334/cdiac/spruce.032 (Hanson et al., 2016)
* https://doi.org/10.25581/spruce.125/2569521 (Richardson et al., 2025)
* https://doi.org/10.15485/17430990 (Campos-Arguedas et al., 2026) - Dataset not published as of Dec.04.26

