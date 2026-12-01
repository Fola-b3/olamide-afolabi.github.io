# Olamide Afolabi: Data Analytics Portfolio

**Live site → [fola-b3.github.io/olamide-afolabi.github.io](https://fola-b3.github.io/olamide-afolabi.github.io/)**

Source for my portfolio site: a static HTML/CSS site served by GitHub Pages, with no build step.

## Projects

| Project | Tools | Folder |
|---|---|---|
| Three-strikes laws and state crime trends (DASC 690 capstone, in progress) | Python, pandas, Tableau | [`projects/crime-policy`](projects/crime-policy) |
| The five safest U.S. states for violent crime (CS 625) | Python, pandas, Matplotlib | [`projects/safest-states`](projects/safest-states) |
| Finding Superstore's profit leak (BNAL 403) | Tableau, Excel | [`projects/superstore`](projects/superstore) |
| Tornadoes and tropical storms in Hampton Roads, 2009–2024 | Tableau | [`projects/hampton-roads-storms`](projects/hampton-roads-storms) |
| Bellabeat smart-device case study | Tableau Public | [`projects/bellabeat`](projects/bellabeat) |

## Repository layout

```
index.html                 home page
resume.pdf                 resume
my-work.html               redirect from the old page to projects/bellabeat/
assets/css/style.css       shared styles
assets/img/                dashboard and chart images
projects/<name>/index.html one page per project
projects/safest-states/    Python scripts, data/ and the full write-up (README.md)
projects/superstore/       Tableau workbook (.twbx) and report (.docx)
```

## Run the CS 625 analysis

```bash
cd projects/safest-states
pip install pandas matplotlib
python cleaned_dataset.py   # writes data/cleaned_crime_data.csv
python top5states.py        # saves barchart.png
```

## Contact

[LinkedIn](https://www.linkedin.com/in/olamide-afolabi-/) · [Tableau Public](https://public.tableau.com/app/profile/olamide.a.afolabo) · holartobad@gmail.com
