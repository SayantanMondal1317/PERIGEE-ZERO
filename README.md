# Perigee Zero: Europa Clipper Gravity-Assist Trajectory Reconstruction

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Data: NASA JPL HORIZONS](https://img.shields.io/badge/Data-NASA%20JPL%20HORIZONS-orange.svg)](https://ssd.jpl.nasa.gov/horizons/)
[![Organization](https://img.shields.io/badge/Astronomy%20Club-IIT%20Kanpur-purple.svg)](https://astroclubiitk.in/)
[![Project Report](https://img.shields.io/badge/Project-Report-red.svg)](https://www.overleaf.com/project/6b1d2d9bf68266d0891d349a/share#c8ef4e7ac9737ebb1bf8c26ce242e53a1cc8f973ef59689c)
[![Project Presentation](https://img.shields.io/badge/Project-Presentation-blue.svg)](https://canva.link/5jqmua4xidubahh)
[![Project Webpage](https://img.shields.io/badge/Project-Webpage-green.svg)](https://sayantanmondal1317.github.io/PERIGEE-ZERO/)

> **Winter Project 2026 · Astronomy Club, IIT Kanpur**  
> A mentor-led computational astrodynamics winter project reverse-engineering NASA’s **Europa Clipper Mars–Earth Gravity-Assist (MEGA)** trajectory using real NASA JPL HORIZONS ephemeris data.

---

## 1. Executive Summary

On **14 October 2024**, NASA launched **Europa Clipper**—the largest planetary exploration spacecraft ever flown by the agency—on a 2.9-billion-kilometer voyage to investigate the habitability of Jupiter's icy moon Europa. Beneath Europa’s fractured ice crust lies a global liquid water ocean harboring more water than all of Earth’s oceans combined.

Launching a ~5,800 kg spacecraft directly into a transfer orbit to Jupiter would demand an impractical amount of propellant. Instead, mission navigators designed the **Mars–Earth Gravity-Assist (MEGA)** trajectory:

1. **Mars Flyby** — 1 March 2025 (altitude $\approx 884\text{ km}$, gravity-braking pass)
2. **Earth Flyby** — 3 December 2026 (altitude $\approx 3,200\text{ km}$, trailing gravity-assist boost)
3. **Jupiter Orbit Insertion** — 11 April 2030

**Perigee Zero** is an **Astronomy Club, IIT Kanpur Winter Project** bringing together 3 mentors and 16 mentees for a hands-on reconstruction of the mission. Starting from fundamental physics and vector mathematics (no heavy astrodynamics black boxes), the cohort works through four structured meet sessions (`Meet01`–`Meet04`), a curated NASA JPL HORIZONS ephemeris dataset (`#MAIN/DATA/`), and guided Jupyter notebooks (`#MAIN/NOTEBOOK TASKS/`), culminating in a unified reconstruction notebook (`Final_Notebook.ipynb`) and technical report.

---

## 2. Project Architecture & Winter Project Workflow

Organized under `#MAIN/`, this **Astronomy Club, IIT Kanpur Winter Project** flows from NASA JPL HORIZONS data ingestion and validation through four mentor-led meet sessions (`Meet01`–`Meet04`), guided notebook tasks, cohort pull-request submissions, and the final report.

```mermaid
flowchart TD
    subgraph External["External Data Source"]
        HORIZONS["NASA JPL HORIZONS API"]
    end

    subgraph DataLayer["#MAIN/DATA/ — Ephemeris & Utilities"]
        BuildScript["code/build_dataset_local.py (Data Ingestion)"]
        Utils["code/clipper_utils.py (Constants & Helpers)"]
        Validator["code/validate_dataset.py (Integrity Checks)"]
        CSVs["Ephemeris CSVs & manifest.json (Daily, Hourly, 1-min)"]
    end

    subgraph Slides["#MAIN/SLIDES/ — Meet Sessions (Astro Club, IITK)"]
        M1["Meet01_Fuel_Problem.pdf"]
        M2["Meet02_Orbits_Hohmann.pdf"]
        M3["Meet03_Flyby_And_Real_Data.pdf"]
        M4["Meet04_Earth_Slingshot_And_Lab.pdf"]
        Guide["Final_Notebook_Assembly_Guide.pdf"]
    end

    subgraph Tasks["#MAIN/NOTEBOOK TASKS/ — Guided Project Tasks"]
        NB0["Notebook0_Getting_Started.ipynb (Python & Pandas Basics)"]
        NB1["Notebook1_Fuel_Problem.ipynb (Rocket Equation)"]
        NB2["Notebook2_Orbits_Hohmann.ipynb (Orbits & Hohmann Transfer)"]
        NB3a["Notebook3a_Flyby_Hyperbola.ipynb (Hyperbolic Flybys)"]
        NB3b["Notebook3b_Real_Data.ipynb (2024–2030 Cruise Data)"]
        NB4a["Notebook4a_Earth_Slingshot.ipynb (3 Dec 2026 Earth Flyby)"]
        NB4b["Notebook4b_Slingshot_Lab.ipynb (Single-Flyby Lab vs MEGA)"]
        FinalNB["Final_Notebook.ipynb (Capstone Synthesis)"]
        OptNB["Mini_astroquery.ipynb (Optional Live Query)"]
    end

    subgraph Outputs["Winter Project 2026 — Cohort & Deliverables"]
        Mentees["16 Mentee PR Submissions (Astro Club, IITK Cohort)"]
        Report["Perigee Zero Report.pdf & Presentation.pdf"]
    end

    HORIZONS --> BuildScript
    Utils --> BuildScript
    Utils --> Validator
    BuildScript --> CSVs
    CSVs --> Validator

    M1 --> NB1
    M2 --> NB2
    M3 --> NB3a
    M3 --> NB3b
    M4 --> NB4a
    M4 --> NB4b
    Guide --> FinalNB

    NB0 --> NB1 --> NB2 --> NB3a --> NB3b --> NB4a --> NB4b --> FinalNB
    CSVs --> NB0
    CSVs --> NB3b
    CSVs --> NB4a

    HORIZONS -.->|"optional live fetch"| OptNB
    OptNB -.->|"optional appendix"| FinalNB

    Tasks --> Mentees
    FinalNB --> Report
```

---

## 3. Core Modules: Slides, Notebooks & Physics

Every core notebook inside `#MAIN/NOTEBOOK TASKS/` pairs with a corresponding meet deck in `#MAIN/SLIDES/` and builds one link of the trajectory reconstruction chain:

| Stage | Slide Deck (`#MAIN/SLIDES/`) | Notebook Task (`#MAIN/NOTEBOOK TASKS/`) | Core Physics & Implementation | Data Used (`#MAIN/DATA/`) |
| :--- | :--- | :--- | :--- | :--- |
| **Onboarding** | `PERIGEE-ZERO_software.pdf` *(allied setup guide)* | `Notebook0_Getting_Started.ipynb` | Python basics, loops, functions, `au_to_km()`, Matplotlib orbit plots, Pandas tables, and loading CSV files. | Daily Clipper cruise CSV |
| **Module 1** | `Meet01_Fuel_Problem.pdf` | `Notebook1_Fuel_Problem.ipynb` | Tsiolkovsky rocket equation ($\Delta v = I_{sp} g_0 \ln(m_0/m_f)$), `mass_ratio()`, `fuel_fraction()`, exponential cost curves, and why a direct $\Delta v = 6.3\text{ km/s}$ at $I_{sp}=320\text{ s}$ demands $\sim 87\%$ propellant ($\approx 20\text{ t}$ for a 3-ton dry probe). | None (analytical) |
| **Module 2** | `Meet02_Orbits_Hohmann.pdf` | `Notebook2_Orbits_Hohmann.ipynb` | Conservation of energy & angular momentum, `circular_speed()`, `vis_viva()`, `hohmann_burns()`, `trip_days()`, launch windows, and synodic periods. Compares Mars ($\Delta v \approx 5.60\text{ km/s}$, $\approx 259\text{ d}$) with Jupiter ($\Delta v \approx 14.4\text{ km/s}$, $\approx 998\text{ d}$, $v_{\text{dep}} \approx 38.6\text{ km/s}$). | None (analytical) |
| **Module 3a** | `Meet03_Flyby_And_Real_Data.pdf` | `Notebook3a_Flyby_Hyperbola.ipynb` | Patched-conic hyperbolic encounters: `periapsis_distance()`, `eccentricity()` ($e = 1 + r_p v_\infty^2/\mu$), `turning_angle()` ($\delta = 2\arcsin(1/e)$), `peri_speed()`, impact parameter $b$, and rotating $\vec{v}_\infty$ relative to the planet's motion. Benchmark ($v_\infty=6\text{ km/s}, h=3,200\text{ km}$): $e\approx 1.86$, $\delta\approx 64.9^\circ$, $v_p\approx 10.9\text{ km/s}$. | None (analytical) |
| **Module 3b** | `Meet03_Flyby_And_Real_Data.pdf` | `Notebook3b_Real_Data.ipynb` | Ephemerides, ecliptic J2000 reference frames, Julian Date (TDB), unit conversion (`1 AU/day = 1,731.46 km/s`), plotting the 2024–2030 cruise, computing 3D heliocentric speeds, and spotting planetary flyby kinks at Mars and Earth. | Daily cruise CSVs (Clipper, Earth, Mars, Jupiter) |
| **Module 4a** | `Meet04_Earth_Slingshot_And_Lab.pdf` | `Notebook4a_Earth_Slingshot.ipynb` | Measuring the 3 December 2026 Earth flyby from real state vectors: closest approach from 1-min sampling ($\approx 3,236\text{ km}$ altitude), 3D velocity deflection ($\delta \approx 27.2^\circ$), heliocentric speed jump ($\approx +2.40\text{ km/s}$, from $36.08$ to $38.48\text{ km/s}$), and energy exchange with Earth's orbit. | Hourly & 1-min Earth-flyby CSVs (heliocentric & geocentric) |
| **Module 4b** | `Meet04_Earth_Slingshot_And_Lab.pdf` | `Notebook4b_Slingshot_Lab.ipynb` | Idealized collinear trailing flyby lab: `bend_deg()`, `speed_after()` (Law of Cosines), `after_velocity()`, and `aphelion_au()`. Shows one Earth flyby stalls near $\sim 31\text{ km/s}$ ($\sim 1.3\text{ AU}$)—a $\sim 7\text{ km/s}$ gap below Jupiter's $38.6\text{ km/s}$ requirement—explaining why Mars gravity-braking (lowering perihelion to $0.84\text{ AU}$) unlocks the MEGA route to $5.54\text{ AU}$. | None (analytical, compared with Module 4a) |
| **Capstone** | `Final_Notebook_Assembly_Guide.pdf` *(allied guide)* | `Final_Notebook.ipynb` | End-to-end static report notebook combining Modules 1–4b (replacing interactive `ipywidgets` sliders with static figures), summary results dictionary, synthesis plots, and model limitations. | Daily & Earth-flyby CSVs |
| **Optional** | `Final_Notebook_Assembly_Guide.pdf` | `Mini_astroquery.ipynb` | **Optional bonus task (not required for `Final_Notebook.ipynb`):** introduces live NASA JPL HORIZONS queries using `astroquery` to fetch and plot planetary state vectors directly. | Live API (optional fallback: daily Earth CSV) |

---

## 4. Dataset Overview (`#MAIN/DATA/`)

All trajectory analysis uses **NASA JPL HORIZONS ephemeris data** stored in `#MAIN/DATA/` in the ecliptic J2000 reference frame (positions in $\text{AU}$, velocities in $\text{AU/day}$, timestamps in Julian Date $\text{TDB}$).

- **Daily Interplanetary Cruise (2024–2030):** Heliocentric daily state vectors (`500@10`) for Europa Clipper (`-159`), Earth (`399`), Mars (`499`), and Jupiter (`599`) spanning launch through Jupiter orbit insertion.
- **Mars Flyby Window (±5 days around 1 Mar 2025):** Hourly heliocentric and Mars-centric (`500@499`) tables, plus a high-resolution 1-minute Mars-centric closest-approach window.
- **Earth Flyby Window (±5 days around 3 Dec 2026):** Hourly heliocentric and geocentric (`500@399`) tables (including the Moon), plus a high-resolution 1-minute geocentric closest-approach window—critical because Clipper traverses tens of thousands of kilometers per hour near perigee.
- **Provenance & Validation (`manifest.json` & `#MAIN/DATA/code/`):**
  - `clipper_utils.py`: Shared physical constants, unit conversions, rocket/orbital/flyby functions, and HORIZONS query helpers.
  - `build_dataset_local.py`: Downloads the ephemeris tables from NASA JPL HORIZONS and writes SHA-256 checksums and metadata into `manifest.json`.
  - `validate_dataset.py`: Runs automated schema, NaN, monotonic-epoch, frame-consistency, closest-approach altitude, and Earth sphere-of-influence checks.

For detailed setup and script usage instructions, see [`#MAIN/DATA/README.md`](./%23MAIN/DATA/README.md).

---

## 5. Repository Structure

The winter project's datasets, scripts, meet decks, and master task notebooks are organized under `#MAIN/`:

```text
PERIGEE-ZERO/
├── #MAIN/
│   ├── DATA/                        # NASA JPL HORIZONS ephemeris CSVs, manifest.json & README.md
│   │   └── code/                    # build_dataset_local.py, clipper_utils.py, validate_dataset.py
│   ├── NOTEBOOK TASKS/              # Core curriculum notebooks (Notebook0–4b), Final_Notebook.ipynb & optional Mini_astroquery.ipynb
│   ├── SLIDES/
│   │   ├── Meet01_Fuel_Problem.pdf              # Core teaching deck — Module 1
│   │   ├── Meet02_Orbits_Hohmann.pdf            # Core teaching deck — Module 2
│   │   ├── Meet03_Flyby_And_Real_Data.pdf       # Core teaching deck — Modules 3a & 3b
│   │   ├── Meet04_Earth_Slingshot_And_Lab.pdf   # Core teaching deck — Modules 4a & 4b & MEGA
│   │   ├── europa_clipper_intro.pdf             # Allied deck: Europa & mission overview
│   │   ├── Astro_intro_lec.pdf                  # Allied deck: general astronomy introduction
│   │   ├── Astro_day_2.pdf                      # Allied deck: astronomy fundamentals
│   │   ├── PERIGEE-ZERO_software.pdf            # Allied guide: Git, GitHub, terminal, VS Code & PR workflow
│   │   └── Final_Notebook_Assembly_Guide.pdf    # Allied guide: assembling Final_Notebook.ipynb
│   ├── PDFs/                        # Additional handout PDFs
│   └── REFERENCE MATERIALS/         # Background astronomy & astrodynamics textbooks/notes
├── Perigee Zero Report.pdf          # Compiled technical project report
├── Perigee Zero Presentation.pdf    # Final project presentation deck
├── <Mentee Name> <Roll No.>/ (×16)  # Individual mentee folders containing completed notebooks submitted via PRs
└── README.md
```

> **Scope note for navigation & diagramming:** All project code, datasets, core slides, and master assignment notebooks live in `#MAIN/`. The 16 individual mentee directories only archive each student's completed copies of the notebooks from `#MAIN/NOTEBOOK TASKS/` submitted via pull requests and do not define separate project modules. Likewise, `index.html` is an unrelated standalone GitHub Pages test file and is not part of the computational pipeline.

---

## 6. Cohort

### Mentors:

- Sayantan Mondal 250996
- Furzaan S Ullah 250378
- Sheetal 251012

### Mentees:

- Aarush Mehta 260016
- Aarush Mishra 260015
- Abhigyan Singh Bhadauria 260030
- Belekar Samyak Dhananjay 260257
- Durvasula Yashaswini Kameswari 261310007
- Eshan Rawat 260388
- Gaurav Goswami 260399
- M Aditya 260574
- Naman 260670
- Ojas Jain 260707
- Perna Karthikeya 260754
- Rishith Kyatham 260859
- Rishith Raj Raizada 260860
- Rohneesh Sachan 261290013
- Sanketh S Prabhu 260928
- Viraj Juneja 261195

---

## 7. References & Attribution

- **Mission Data**: Courtesy of NASA / Jet Propulsion Laboratory (JPL) Solar System Dynamics Group ([HORIZONS System](https://ssd.jpl.nasa.gov/horizons/)).
- **Mission Information**: NASA Science Europa Clipper Mission ([science.nasa.gov](https://science.nasa.gov/mission/europa-clipper/)).
- **Orbital Mechanics**: Curtis, H. D., _Orbital Mechanics for Engineering Students_; Braeunig, R. A., _Basics of Space Flight_.
- **Course Administration**: Designed and mentored by the **Astronomy Club, IIT Kanpur** for Winter Project 2026.

---

_“Somewhere, something incredible is waiting to be known.” — Carl Sagan_
