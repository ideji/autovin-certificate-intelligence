# AutoVIN Batch PDF Extraction & Certificate Intelligence

> A practical Python document-processing project focused on building a reliable, validated workflow for screening and extracting information from a large AutoVIN certificate PDF repository.

## Project Status

**In progress**

The project has moved beyond proof-of-concept and validation. A validated baseline has been established, and the immediate next milestone is repository-wide **PDF preflight screening** before full-scale extraction.

## Project Overview

The project began with a practical operational problem: AutoVIN certificates needed to be handled in bulk rather than processed individually. The work has evolved into a structured PDF-processing and data-quality workflow designed to distinguish usable certificate documents from blank, unrelated, or otherwise unsuitable PDFs before large-scale extraction.

### Repository baseline

- **120,511 PDFs** in the `autovin_certificates` project directory
- **Python 3.13+** environment
- Core PDF-processing and data-handling libraries installed
- CSV-based validation and exception outputs

> **Privacy note:** Source certificates, personally identifiable information, internal records, credentials, and other sensitive operational data are not included in this public repository.

## Objectives

- Develop a repeatable workflow for processing AutoVIN certificate PDFs in batches.
- Validate identifiers and extracted VIN information before scaling.
- Detect unsuitable source documents before they enter the main extraction pipeline.
- Maintain an auditable record of validation results and exceptions.
- Progress from small controlled batches towards safe processing of the full repository.
- Document the technical learning, decisions, challenges, and milestones throughout the project.

## Progress & Milestones

### 1. Initial setup and proof of concept — Completed

- Established the project environment.
- Began testing approaches for batch PDF processing.
- Progressed from initial experimentation to controlled batch validation.

### 2. Pilot batch — Completed

**Result: 25 / 25 successful**

- 25 pilot records processed successfully.
- Identifier matches confirmed.
- VINs met the standard 17-character format.
- No extraction errors recorded in the pilot.

### 3. 500-record validation batch — Completed

**Result: 495 / 500 MATCH/PASS**

This established a **99% successful baseline** for the validation batch.

| Outcome | Records |
|---|---:|
| MATCH / PASS | 495 |
| Incorrect 39-page report PDFs | 2 |
| Blank PDFs | 3 |
| Total | 500 |

### 4. Exception handling — Completed

The five non-passing records were investigated rather than treated simply as extraction failures:

- **2** were incorrect 39-page report PDFs.
- **3** were blank documents.
- An exception register was created.

This reinforced an important project lesson: **source-document quality must be checked separately from extraction accuracy**.

### 5. Validated baseline — Completed

- Created `validated_baseline_495.csv`.
- Created a backup of the validated baseline.
- Completed manual review of **30 records**.
- No discrepancies were found in that manual-review sample.

### 6. PDF preflight screening — Next milestone

The immediate next stage is to screen the larger PDF repository before full-scale extraction.

The intended screening stage will help separate:

- valid certificate candidates;
- blank PDFs;
- unexpected or unrelated report documents; and
- documents requiring manual review.

The full **120,511-document repository has not yet been processed through the final extraction workflow**.

## Current Workflow

```text
AutoVIN PDF Repository
        |
        v
Controlled Pilot
        |
        v
500-Record Validation Batch
        |
        +--> 495 MATCH/PASS --> Validated Baseline
        |
        +--> 5 Exceptions ----> Exception Register
        |
        v
Manual QA Sample
        |
        v
PDF Preflight Screening  <-- CURRENT/NEXT STAGE
        |
        v
Full-Scale Extraction    <-- NOT YET COMPLETED
```

## Tools & Technologies

Current project experience includes:

- **Python 3.13+**
- PDF-processing libraries
- CSV processing
- Filesystem and directory processing
- Batch-processing scripts
- Identifier and VIN validation
- Exception handling
- Manual quality assurance

## What I Am Learning

This project is part of a broader professional learning journey. Key areas of practical development include:

### Python automation
Moving from one-off manual tasks towards repeatable scripts and controlled batch-processing workflows.

### Document processing
Learning to work with large collections of PDFs where the source documents themselves may vary in quality and suitability.

### Data validation
Developing checks that distinguish a successful extraction from a trustworthy result.

### Data quality and exception management
Recognising that a failed record may indicate an unsuitable source document rather than an error in the extraction logic.

### Quality assurance
Combining automated validation with manual sampling rather than relying on automation alone.

### Scalable pipeline thinking
Testing with a small pilot, establishing a validated baseline, recording exceptions, and introducing preflight controls before attempting the full repository.

## Key Lessons So Far

1. **Start small before scaling.** A 25-record pilot provided a controlled way to test the workflow.
2. **Validation is as important as extraction.** Producing data is not enough; identifiers and expected values need to be checked.
3. **Not every PDF is the document you expect.** The validation batch exposed both unrelated multi-page reports and blank documents.
4. **Keep exceptions visible.** An exception register prevents problematic records from disappearing inside aggregate results.
5. **Create a trustworthy baseline.** The 495 validated records provide a reference point for future development and testing.
6. **Manual QA still matters.** A 30-record review added an additional verification layer to the automated checks.
7. **Preflight before scale.** Screening source files first should reduce avoidable problems during repository-wide extraction.

## Project Evidence

Evidence generated during the project includes:

- Pilot-processing results
- 500-record validation results
- `validated_baseline_495.csv`
- Exception register
- Baseline backup
- 30-record manual-review results
- Python scripts and project notes
- Screening and validation rules as they are developed

Sensitive source documents and operational data will remain outside the public repository.

## Planned Repository Structure

```text
autovin-certificate-intelligence/
├── README.md
├── docs/
│   ├── learning-journey.md
│   ├── milestones.md
│   ├── methodology.md
│   └── lessons-learned.md
├── src/
│   ├── preflight/
│   ├── extraction/
│   └── validation/
├── examples/
│   └── README.md
├── tests/
├── .gitignore
└── requirements.txt
```

This is the **planned public repository structure** and does not imply that every listed file or directory has already been created.

## Roadmap

- [x] Establish Python environment
- [x] Complete proof-of-concept work
- [x] Process 25-record pilot
- [x] Run 500-record validation batch
- [x] Establish 495-record validated baseline
- [x] Create exception register
- [x] Back up validated baseline
- [x] Manually review 30 records
- [ ] Complete PDF preflight screening across the repository
- [ ] Review and resolve preflight exceptions
- [ ] Scale the extraction workflow to suitable PDFs
- [ ] Validate repository-scale outputs
- [ ] Document final methodology and outcomes

## Portfolio Summary

Built and validated a Python-based batch PDF-processing workflow for an AutoVIN certificate repository containing 120,511 documents. Successfully processed a 25-record pilot and a 500-record validation batch, achieving 495 MATCH/PASS results. Identified and documented five source-document exceptions, created a validated baseline and exception register, and completed a 30-record manual quality review with no discrepancies. The project is now progressing to repository-wide PDF preflight screening before full-scale extraction.

## Learning Journey

This repository is not intended only to showcase a finished product. It also documents the progression from a real operational problem through experimentation, validation, exception analysis, quality assurance, and eventually scalable processing.

As the project progresses, this README and the supporting documentation will be updated to distinguish clearly between:

- **completed work**;
- **validated results**;
- **work in progress**; and
- **planned next steps**.

---

**Project stage:** Validation baseline completed · PDF preflight screening next
