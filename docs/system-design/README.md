# SIWES SPMS — System Design Documentation

This directory contains the initial system-design artefacts for the **Student Profile Management System (SPMS)**.

The documents describe the proposed system from complementary perspectives:

| Artefact | Main question answered | File |
|---|---|---|
| Use-case model | What can each type of user do? | `use-case-diagram.puml` |
| Use-case descriptions | What happens within each use case? | `use-case-description.md` |
| Workflows | What steps and decisions make up each process? | `workflows.md` |
| Sitemap | What pages exist, and how are they grouped? | `sitemap.md` |
| Wireframes | What information and controls appear on each page? | `wireframes/` |
| Design decisions | What assumptions and design choices have been made? | `design-decisions.md` |

## 1. Project scope

The initial scope is a small web-based student profile management system with two roles:

- **Student:** registers or signs in, views their own profile, updates permitted profile information, and logs out.
- **Administrator:** signs in, views student records, views individual student details, adds students, edits records, deletes records, and logs out.

The system is not intended to be an e-commerce application or a general-purpose student information system.

## 2. Suggested reading order

1. `use-case-diagram.puml`
2. `use-case-description.md`
3. `workflows.md`
4. `sitemap.md`
5. Files in `wireframes/`
6. `design-decisions.md`

## 3. Viewing and editing the diagrams

### PlantUML use-case diagram

Open `use-case-diagram.puml` with a PlantUML-compatible editor or preview extension. The source is text-based and should be committed to Git.

### Mermaid diagrams

The workflow and sitemap diagrams are written in Mermaid. GitHub can render Mermaid diagrams in Markdown files. They can also be previewed in compatible Markdown editors.

### Draw.io wireframes

Open the `.drawio` files using [diagrams.net](https://app.diagrams.net/). Choose **File → Open From → Device** and select a wireframe file. The files are editable source diagrams, not screenshots.

## 4. Important status

These artefacts are an **initial proposed design**, not a final requirements baseline. Review them with the project team and update them when requirements are confirmed. In particular, confirm which fields students may edit and whether administrators create student accounts or only maintain existing records.

## 5. Naming and maintenance

- Keep filenames lowercase and use hyphens between words.
- Update the relevant diagram and written description together when a requirement changes.
- Record important changes and their reasons in `design-decisions.md`.
- Do not include real student personal information in wireframes, screenshots, test data, or repository documentation.
