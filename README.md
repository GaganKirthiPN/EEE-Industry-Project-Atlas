# EEE Industry & Career Intelligence Atlas

A GitHub-ready knowledge base that combines the three Excel workbooks supplied by the repository owner with a clearly separated supplemental project idea catalogue.

## At a glance

- **4 specialization tracks** from the career blueprint workbook
- **25 technical skill-matrix entries**
- **20 certification, membership and event entries**
- **20 master-dashboard flagship project proposals**
- **20 specialization-level flagship project proposals**
- **180 Indian company directory records**
- **54 targeted company/recruitment research records** (snapshot dated 2 Dec 2026 in the source)
- **100 supplemental project ideas** carried over from the previous Atlas draft; these are separately labelled as generated ideas, not source-workbook facts

## Source hierarchy and accuracy

1. `sources/original-workbooks/` preserves all three supplied Excel files unchanged.
2. `data/` contains normalized CSV exports. User-provided facts retain their original wording where practical.
3. Company vacancy/status data is a **historical snapshot** from the research workbook dated 2 Dec 2026. Re-open the official link before applying; never assume an opening is still live.
4. Companies listed beside projects are associations stated in the source workbook. This does **not** prove that the company is executing that exact project, uses that exact BOM, or has a current vacancy.
5. `supplemental_project_ideas.csv` is a separate, model-generated expansion from the earlier repository draft. Treat it as idea prompts requiring technical review.

## Specialization tracks in the source blueprint

- **1. Power Electronics & EV Systems:** High-efficiency power conversion, EV traction inverters, BMS, SiC/GaN wide-bandgap semiconductors.
- **2. Smart Grids & AI Data Center Power:** High-voltage T&D, substation automation, renewable grid codes, hyperscale AI data center 2N power.
- **3. Semiconductors & VLSI:** Digital/Analog IC design, RISC-V/ARM architecture, UVM verification, RTL-to-GDSII physical design.
- **4. Industrial Robotics & Embedded Systems:** Bare-metal C/C++, FreeRTOS/Zephyr, Embedded Linux (Yocto), ROS 2 SLAM, industrial PLCs.

## Combined Excel workbook

`EEE_Industry_Career_Intelligence_Master.xlsx` provides the normalized datasets in filterable sheets, with a START_HERE guide. The three original Excel workbooks are also preserved unchanged under `sources/original-workbooks/`.

## Repository map

```text
.
├── README.md
├── CONTRIBUTING.md
├── SAFETY.md
├── LICENSE
├── data/
│   ├── specialization_tracks.csv
│   ├── technical_skill_matrix.csv
│   ├── certifications_memberships_events.csv
│   ├── master_flagship_projects.csv
│   ├── specialization_flagship_projects.csv
│   ├── india_company_directory.csv
│   ├── company_tier_guide.csv
│   ├── targeted_company_research.csv
│   ├── candidate_and_research_handoff.csv
│   ├── project_to_company_reference.csv
│   └── supplemental_project_ideas.csv
├── docs/
│   ├── getting-started.md
│   ├── project-quality-standard.md
│   ├── company-research-policy.md
│   └── roadmap.md
├── project-tracks/
│   ├── power-electronics-ev.md
│   ├── smart-grids-data-centres.md
│   ├── semiconductors-vlsi.md
│   └── robotics-embedded.md
└── sources/original-workbooks/   # original supplied Excel files
```

## Suggested use

- Freshers: begin with the `Entry-Level / Fresher` project proposals, then document tests and measured results.
- Career planning: use the skill matrix and credential sheet as a checklist, not as a requirement to collect every certificate.
- Company discovery: filter the India company directory by sector and tier.
- Application research: use targeted company research as a lead list only; verify role, location, experience, salary and deadline from the official source.
- Project matching: use `project_to_company_reference.csv` as a research starting point, not as a claim of company endorsement.

## Data refresh

Add a dated row to `data/update-log.csv` (create it on first update) with dataset, field changed, source URL, source publication date, checked date, contributor, confidence and next review date. Keep old vacancy snapshots for auditability; do not silently overwrite historical records.

## Prepared

11 December 2026. This package is prepared locally and is not yet published to GitHub.
