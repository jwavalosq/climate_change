# Climate in Charts: Warming Trends and Extreme Events

Read the story version on the live site: https://jwavalosq.github.io/climate_change/

## The question I started with

I wanted to see, for myself, what the public record actually shows about a warming planet. Not a headline, and not one hot year, but the long record, decade by decade, from the sources that keep it. I started with a small R plot in this repo and a temperature file from NASA, and I built the story out from there with real data I could check.

## Why it matters

Climate numbers get argued about a lot, and most of us never get to see the data behind the argument. This project is my way of showing the work. If you are a recruiter, a manager, or just a curious reader with no background in climate science, you can read this in a few minutes and see exactly what rose, by how much, and where the data stops. Every hard word is explained before it is used, and every number names its source.

## What I did

I built the project in six notebooks, using only public data that needs no key and no sign in. Temperature came from NASA GISTEMP. Carbon dioxide came from NOAA Mauna Loa in Hawaii. Disaster counts and costs came from NOAA NCEI, the Billion-Dollar Weather and Climate Disasters archive for the United States.

1. **Notebook 1, global temperature by decade.** I learned what an anomaly is, then watched decade averages climb.
2. **Notebook 2, CO2 and temperature together.** I learned what ppm means, then put the two series side by side, with a correlation of 0.964 for 1959 to 2023. Correlation means they moved together. It does not, alone, prove a sole cause.
3. **Notebook 3, extreme events.** I learned what a billion-dollar disaster is, then counted events and costs by year, decade, and type.
4. **Notebook 4, regional patterns.** I compared hemispheres, latitude bands, and seasons.
5. **Notebook 5, two original checks.** A warming pace check, and a cost versus frequency check. The second one surprised me, and it is the finding I am proudest of.
6. **Notebook 6, what the data shows and does not show.** I audited every headline number, plus the limits, in plain words.

All 6 notebooks ran end to end with zero cell errors, 37 code cells in total. The project has 15 charts. Charts live in `charts/`, processed tables live in `data/processed/`, and the story website version lives in `docs/index.html`, with chart copies in `docs/charts/`.

## What I found

**The Earth, on average, is warmer now than it was in the 1880s, and that shows up in decade averages, not just one hot year.** Global decade averages, from the NASA GISTEMP repo file, baseline 1951 to 1980: 1880s, minus 0.209 degrees Celsius. 1980s, plus 0.247 degrees. 2010s, plus 0.806 degrees. 2020 to 2023 only, plus 0.980 degrees. The warmest single year in the repo file was 2023, plus 1.17 degrees.

**Warming sped up.** The linear trend is 0.079 degrees per decade since 1880, 0.195 per decade since 1980, and 0.235 per decade since 2000. Recent decades warmed faster than the long run average.

**Carbon dioxide rose at the same time.** NOAA Mauna Loa annual mean: 315.98 parts per million in 1959, 421.08 ppm in 2023, 427.35 ppm in 2025. That is a rise of 111.37 ppm from 1959 to 2025. The correlation between annual CO2 and the annual temperature anomaly, 1959 to 2023, is 0.964. Strong and positive. I state it as correlation, not as proof of sole cause, because that distinction matters.

**Not everywhere warmed at the same pace.** Comparing the 1880 to 1889 mean with the 2014 to 2023 mean, from the NASA zonal file: global, about 1.14 degrees. Northern hemisphere, about 1.51 degrees. Southern hemisphere, about 0.78 degrees. Far north, 64N to 90N, about 3.55 degrees, about 3.1 times the global rise. Every season rose. Winter went from a 1880s mean of minus 0.24 degrees to plus 0.92 degrees in 2014 to 2023. Summer went from minus 0.20 degrees to plus 0.87 degrees.

**In the United States, billion-dollar disasters became much more frequent.** NOAA NCEI, 1980 to 2024: 403 events, about 2,917.6 billion dollars CPI adjusted, 16,941 deaths listed. Counts by decade: 1980s, 33 events. 1990s, 57. 2000s, 67. 2010s, 131. 2020 to 2024, 115. By type, tropical cyclones cost the most in total, about 1,543.0 billion dollars from 67 events. Severe storms were most frequent, about 514.0 billion dollars from 203 events. Drought cost about 367.8 billion dollars from 32 events. The costliest single event was Hurricane Katrina, 2005, about 201.3 billion dollars CPI adjusted. The deadliest listed was Hurricane Maria, 2017, 2,981 deaths.

**My cost versus frequency check is the surprise.** Average cost per event, by decade: 1980s, 6.66 billion dollars. 1990s, 5.88. 2000s, 9.28. 2010s, 7.59. 2020 to 2024, 6.49. The average bounces, it does not climb steadily, while the count climbs. So the total cost rise in this dataset is driven mainly by more events, not by a steady rise in the average cost of each event.

## What it means, and who it helps

For anyone who plans, builds, insures, or budgets around weather, the frequency finding is the practical one. More events, more often, is a different problem from each event getting steadily worse, and it points to different preparation. For a reader who just wants the honest picture, the three threads together are the point: warming in decade averages, CO2 rising alongside it, and US disasters becoming more frequent, each with its source named and its limits stated.

## How to run it yourself

Install the libraries, then process the data, then run the notebooks:

```bash
pip install -r requirements.txt
python3 scripts/download_data.py
python3 scripts/process_data.py
python3 scripts/make_charts.py
python3 scripts/build_notebooks.py
jupyter nbconvert --to notebook --execute --inplace notebooks/*.ipynb
```

Or run everything except notebook execution with:

```bash
bash scripts/rebuild_all.sh
```

See `BUILD_REPORT.md` for exactly which files were used, what ran, what failed or was approximated, and what was cut and why. See `data/raw/PROVENANCE.md` for every URL and coverage date.

## What the limits are, stated honestly

- The disaster file covers the United States only, counts only events over 1 billion dollars, and ends in 2024. I do not claim a global disaster trend.
- Disaster data stops at 2024 because NOAA stopped updating the product in 2025. Post 2024 events from other lists were not added, so the years stay comparable.
- The 2020s decade rows are partial by design: temperature 2020 to 2023 in the repo file, disasters 2020 to 2024 in the archive. They are labelled partial everywhere, and they are never presented as full decades.
- The zonal file runs to 2025 while the repo global file runs to 2023. The two are not mixed in any decade mean. Zonal values for 2024, 1.28 degrees, and 2025, 1.18 degrees, are reported separately.
- Correlation is not claimed as proof of sole cause. A full causal attribution model was cut on purpose. That needs physics, many datasets, and models outside this project.
- Disaster costs use NOAA point estimates. NOAA also publishes confidence bounds in its time series file. Those bounds were not charted.
- No map was drawn, because no gridded map dataset was used. Regional patterns are shown with hemisphere and latitude band lines instead. Drawing a map from band averages would have been fake precision.
- Early temperature records are thinner than modern ones, especially in the far north and far south. That is why decade averages matter more than any single early year.
- No statistical significance tests are presented. This is a descriptive, beginner friendly story, and inventing a test on aggregated series would have added false rigour.
- I do not claim a temperature for any single town or day. These are global and regional averages.

## Sources

- NASA GISTEMP global and zonal temperature, via the original repo file and the NASA tabledata files.
- NOAA Global Monitoring Laboratory, Mauna Loa CO2.
- NOAA NCEI, Billion-Dollar Weather and Climate Disasters archive, 1980 to 2024, CPI adjusted.

Full URLs and coverage dates are in `data/raw/PROVENANCE.md`.

## Original repo files built on

This project builds on, and does not delete or overwrite, these files in this repo: `data/GLB.Ts+dSST.csv`, `code/temperature_index_plot.R`, `figures/temperature_index_plot.png`, and the original README stub. The temperature file was refetched from its raw URL for this build. The R script was not rerun, because this build uses Python.

## Licence and reuse note

The source datasets are United States government public data. Cite NASA GISTEMP, NOAA Global Monitoring Laboratory, and NOAA NCEI when you reuse the numbers, and keep the year ranges and units with them.
