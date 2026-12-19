# Bay Area elementary schools

An interactive dashboard comparing public, charter and private elementary schools within 10 miles of San Francisco, Oakland and Berkeley city halls.

It ranks schools on four measures, each weighted by a slider:

- **Black representation** (40% by default): the share of students who are Black, as a percentile among the schools shown.
- **Black students' results**: the share of Black students meeting the state English and math standards in 2026.
- **Test scores** (20%): the average share of 3rd–5th graders meeting the English, math and science standards.
- **Diversity** (20%): the chance that two students picked at random are of different races or ethnicities.

The page is one self-contained file (`index.html`) with the data and charting library built in, so it works offline too.

## Data

- California Department of Education, CAASPP 2026 Smarter Balanced and CAST research files (caaspp-elpac.ets.org)
- California Department of Education school directory (sd.cde.ca.gov)
- Private school tuition and grades were collected separately from each school and may change. Private schools don't take state tests, so they aren't ranked.

The state hides results for any group of fewer than 11 students, so some schools have no figure for Black students' results. Those schools are ranked on the other three measures only.

## Top choices

The dashboard includes deep dives on the family's top choices: programs (art, music, dance, sports, language, outdoor), what makes each school unique, daily logistics and before/after care, how to get in, and how Black students fare (share of Black teachers, suspension and chronic-absence rates for Black students vs. all students, and Black students' test results for 2023–2026).

The hand-researched details live in `top-choices.json`, which is built into `index.html`. Each school lists its sources and the date its facts were checked.
