# Contributing

Contributions should improve accuracy, reproducibility, traceability, and learning value.

## Before proposing a change

1. Open an issue or pull request describing the problem and proposed change.
2. Identify whether the contribution is source-derived, independently researched, or an editorial recommendation.
3. For source-derived facts, include the workbook, sheet, and row where available.
4. For public research, include the official source URL, publication date, access/check date, and the exact claim supported.
5. Preserve historical wording and dates when updating vacancy records; do not silently replace old snapshots.

## Data quality

- Keep CSV headers stable unless a schema change is documented.
- Quote fields containing commas, quotes, or line breaks according to CSV rules.
- Use UTF-8 encoding and consistent line endings.
- Do not invent vacancies, salaries, recruiters, eligibility, job IDs, company endorsements, or technical specifications.
- Distinguish official employer information from third-party listings and unverified leads.
- Add a dated entry to `data/update-log.csv` for dataset changes.
- Check for duplicate IDs, malformed rows, empty required fields, broken internal links, and accidental personal or confidential information.

## Project proposals

A project proposal should state its problem, target level, skills, tools, safety boundary, deliverable evidence, limitations, and any employer/sector alignment rationale. Company alignment is a research hypothesis, not an endorsement or proof of internal employer requirements.

Do not present copied tutorial work, reference designs, or generated material as independently implemented work. Credit sources and identify your own contribution.

## Review expectations

Changes should pass basic Markdown, CSV, link, and consistency checks. Physical prototypes require an explicit safety review. Do not upload confidential, personal, proprietary, or unlawfully obtained recruitment data.
