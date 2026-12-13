<p align="center">
  <img src="docs/assets/header.svg" alt="Employability Pathway II: IPE II, 2nd year of DAM, entrepreneurship and internships" width="100%">
</p>

<p align="center"><b>Entrepreneurship and internship coursework: the Diabetes Tracker App business project, its pitch, the unit notes and the internship search workflow.</b></p>

Work for Personal Employability Pathway II (IPE II), 2nd year of DAM, 2026-27, IES Isidra de Guzmán. The core is Group 6's business project, **Diabetes Tracker App**, by José Antonio Pastor Rivera and José Almansa.

```text
+--------+     +----------+     +-----------+     +---------+
| Idea   | --> | Lean     | --> | Report,   | --> | Pitch   |
| (UD04) |     | Canvas   |     | parts 1-6 |     | deck    |
+--------+     +----------+     +-----------+     +---------+
```

---

## Getting started

The repository holds documents, not code. Clone it and open the PDFs; edit a report part in its `.odt` file with LibreOffice or OpenOffice.

```bash
git clone https://github.com/joseantoniopastorrivera-dev/personal-employability-pathway-ii.git
```

Check the Markdown files the same way the CI does:

```bash
npx markdownlint-cli2 "**/*.md"
```

---

## Contents

| Folder | Contents | Key idea |
| --- | --- | --- |
| `teoria/` | Unit notes for UD04 (entrepreneurship and the idea), UD05 (the entrepreneurial idea and business culture) and UD06 (marketing plan), plus the first-term summary | Theory comes before the project |
| `el-emprendimiento-y-la-idea/` | Group 6's business project: briefs, cumulative report, figures, pitch and submissions | Each part builds on the last |
| `busqueda-de-practicas/` | `flujo-candidaturas.md`: how to search for internships, prepare each application and track it | The student sends every application |
| `docs/assets/` | The README header image | One look across every repo |
| `.github/` | Pull request template and the markdownlint workflow | Every change passes review and lint |

---

## The entrepreneurship project

| Item | Contents |
| --- | --- |
| Briefs (`enunciado-*.docx`) | The final guide for the business project and both versions of the index guide (v1, basic index; v2, index by session) |
| Report by part | One folder per submission, each with the report accumulated up to that section in `.odt` (editable) and `.pdf` (deliverable) |
| `imagenes/` | Report figures: logo, Lean Canvas, buyer persona, Google Trends comparison, social media creatives and the MVP prototype |
| `pitch/` | The pitch deck in PDF and its thumbnail sheet |
| `resumen-parte-jose-almansa-negocio-y-comunidad.pdf` | Summary of José Almansa's part: business and community |

<details>
<summary><b>Report folders and the sections they include</b></summary>

| Folder | Sections | Extra files |
| --- | --- | --- |
| `parte-1/` | 1 | |
| `partes-1-2/` | 1 and 2 | |
| `partes-1-3/` | 1 to 3 | Lean Canvas PDF and the part 3 submission `.zip` (report and Lean Canvas) |
| `partes-1-4/` | 1 to 4 | |
| `partes-1-5/` | 1 to 5 | |
| `partes-1-6/` | 1 to 6 (full report) | Part 6 submission `.zip` (report and pitch deck) |

</details>

---

## Internship search

`busqueda-de-practicas/flujo-candidaturas.md` (in Spanish) sets the target roles, the job sources and the steps of each session: find offers, pick them, tailor the cover letter and log the result. The student's profile, CVs, applications and tracking sheet hold personal data, so `.gitignore` keeps them local.

---

## Related repositories

The business idea grows from a real project: the Telegram bot in [`diabetes-tracker-app`](https://github.com/joseantoniopastorrivera-dev/diabetes-tracker-app).

---

## Team

| | Name | GitHub | Role |
| --- | --- | --- | --- |
| <img src="https://github.com/joseantoniopastorrivera-dev.png?size=120" width="60" height="60" alt="José Antonio Pastor Rivera"> | **José Antonio Pastor Rivera** | [@joseantoniopastorrivera-dev](https://github.com/joseantoniopastorrivera-dev) | Creator and co-author |
| | **José Almansa** | | Co-author |

&copy; 2026-2027 José Antonio Pastor Rivera and José Almansa, IES Isidra de Guzmán (DAM).
