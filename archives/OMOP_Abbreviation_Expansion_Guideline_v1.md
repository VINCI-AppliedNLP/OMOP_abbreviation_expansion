# VA Abbreviation/Acronyms Expansion Annotation Guidline

## Purpose of the Project

VA abbreviations and acronyms are widely used in Health Factor Types and Categories, which makes them hard for researchers to understand. Expanding and normalizing them is necessary to understand and process the Health Factor Types and Categories. Relying only on expansions from a Large Language Model (LLM) causes problems for VA-specific abbreviations. This annotation effort provides a definitive label for each LLM expansion. The annotated labels will be used to:

1. Adjust LLM instructions so they generate more accurate expansions.
2. Build a list of VA-specific abbreviations and acronyms with their meanings.

 ## Harvest Time Tracking
Project Name in Harvest: XXXX **[CONFIRM]**

## Location of notes
- Annotation Tool: Excel spreadsheet

## Estimated Time for Annotation
- Training: TBD (set after pilot) **[CONFIRM]**
- Annotation round: TBD seconds to minutes per item (set after pilot) **[CONFIRM]**

## Contact Information
- **Principal Investigator**: Dr. X Y., X.Y@va.gov
- **Clinical Expert**: Dr. X Y., X.Y@va.gov
- **NLP Team**: X Y., X.Y@va.gov
- **Annotation Team**: X Y., X.Y@va.gov

## Overview

In each row, you will see columns including: `Health Factor Type`, `Health Factor Category`, `LLM Acronyms`, `LLM expansions`, `Annotator Decision` and `Comments` like the following table. You only need to choose label from a drop down list in column `Annotator Decision` and put your comments in column `Comments` if necessary.

| Health Factor Type | Health Factor Category | Combined Type Category | LLM Acronyms | LLM expansions | Annotator Decision | Comments |
|---|---|---|---|---|---|---|
| C DIFF TOXIN EIA STOOL FECES LB. | REMINDER FACTORS [C] | C DIFF TOXIN EIA STOOL FECES LB. REMINDER FACTORS [C] | "ENZYME IMMUNOASSAY", "LAB" | C DIFF TOXIN ENZYME IMMUNOASSAY STOOL FECES LAB. REMINDER FACTORS [C] | Right | |
| C DIFF TOXIN EIA STOOL FECES LB. | REMINDER FACTORS [C] | C DIFF TOXIN EIA STOOL FECES LB. REMINDER FACTORS [C] | "ENZYME IMMUNOASSAY", "LENGTH" | C DIFF TOXIN ENZYME IMMUNOASSAY STOOL FECES LENGTH. REMINDER FACTORS [C] | Wrong | LB should be LAB not LENGTH |
| C DIFF TOXIN EIA STOOL FECES LB. | REMINDER FACTORS [C] | C DIFF TOXIN EIA STOOL FECES LB. REMINDER FACTORS [C] | "ENZYME IMMUNOASSAY" | C DIFF TOXIN ENZYME IMMUNOASSAY STOOL FECES LENGTH. REMINDER FACTORS [C] | Missing | LB is also a acronym need to be expanded as LAB |

## Instructions for Making Annotations

In the `Annotator Decision` column, choose one of three values from the dropdown list: **Right**, **Wrong**, or **Missing**. Add a note in the `Comments` column when needed.

1. **Wrong**: Every acronym that needs expansion is listed in `LLM Acronyms`, but at least one expansion in `LLM expansions` is incorrect. In `Comments`, note which expansion is wrong.
2. **Missing**: One or more acronyms that need expansion are not listed in `LLM Acronyms`. In `Comments`, list the missing acronyms.
3. **Right**: Both `LLM Acronyms` and `LLM expansions` are correct.

## Special Cases

1. Do not extract or expand acronyms that are always written in their acronym form, such as 'COVID', 'PTSD', and 'HA1C'.
2. Expand every abbreviation or acronym, even when it appears in several forms. For example, 'INPAT' and 'INPT' both refer to 'inpatient'.



