# VA Abbreviation/Acronyms Expansion Annotation Guidline

## Purpose of the Project

The Health Factor domain frequently uses VA abbreviations and acronyms, some of which can have multiple meanings. We've developed a Large Language Model (LLM)-based workflow that first identifies acronyms in the Health Factor Type and Health Factor Category columns, then uses context clues from the other columns to determine the most likely meaning of the acronym. This annotation task is to review the accuracy of the LLM-assigned acronym expansions. 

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

You will be evaluating the acronym expansions for correctness and completeness. Each row will have the following columns: `Health Factor Type`, `Health Factor Category`, `Health Factor Print Name`, `Health Factor Synonym`, `Health Factor Description`, `LLM Identified Acronym(s)`,`LLM Acronym Expansion(s)`, `Completeness`, `Correctness`, and `Comments`. **IMPORTANT:** You only need to evaluate the extraction and expansion of the acronyms in the `Health Factor Type` and `Health Factor Category` columns. Use the columns `Health Factor Print Name`, `Health Factor Synonym`, `Health Factor Description` to determine the meaning of the acronyms in the Type and Cateogory columns (if not discernable from general vocabulary). Do not evaluate whether there are acronyms in these columns that are unextracted/expanded.

### Correctness Labels

1. **All Correct**: The expansions given in `LLM expansions` are all correct. 
2. **Partially Incorrect**: At least one expansion in `LLM expansions` is incorrect. In `Comments`, note which expansion is wrong and the suggested correct meaning (if discernable).
3. **All Incorrect**: All of the suggested expansions in `LLM expansions` are incorrect. In `Comments`, note which expansion is wrong and the suggested correct meaning (if discernable).
4. **Unable to Determine**: The `Health Factor Print Name`, `Health Factor Synonym` and `Health Factor Description` columns do not include enough information to determine the meaning of the acronym and the correctness of the LLM expansion.

### Completeness Labels
1. **All Captured**: All acronyms that need expansion are listed in `LLM Acronyms`. 
2. **Partially Captured**: One or more acronyms that need expansion are not listed in `LLM Acronyms`. In `Comments`, list the missing acronyms and the suggested correct meaning (if discernable).
3. **None Captured**: None of the acronyms in the Health Factor Type column are listed in `LLM Acronyms`. In `Comments`, list the missing acronyms and the suggested correct meaning (if discernable).


### Additional Instructions

For label combinations other than **All Correct** and **All Captured**, describe the error(s) in the `Comments` column. Correctness and Completeness errors can be described in the same column.

Some common acronyms, such as 'COVID', 'PTSD', and 'HA1C', do not need to be expanded. Only use **Missed Acronym(s)** for unusual or VA-specific acronyms (ask if unsure).

If an acronym appears in several forms in the same Health Factor, make sure each form is expanded. For example, 'INPAT' and 'INPT' both refer to 'inpatient'.

## Examples

| Health Factor Type | Health Factor Category | Health Factor Print Name | Health Factor Synonym | Health Factor Description | LLM Identified Acronym(s) | LLM Acronym Expansion(s) | Completeness | Correctness | Comments |
|---|---|---|---|---|---|---|---|---|---|
| C DIFF TOXIN EIA STOOL FECES LB. | REMINDER FACTORS [C] | C DIFF TOXIN EIA STOOL FECES LB. REMINDER FACTORS [C] | | | "EIA", "LB" | "EIA": ENZYME IMMUNOASSAY; "LB": LAB | All Captured | All Correct | |
| C DIFF TOXIN EIA STOOL FECES LB. | REMINDER FACTORS [C] | C DIFF TOXIN EIA STOOL FECES LB. REMINDER FACTORS [C] | | | "EIA", "LB" | "EIA": ENZYME IMMUNOASSAY; "LB": LENGTH | All Captured | Partially Incorrect | LB should be LAB, not LENGTH |
| C DIFF TOXIN EIA STOOL FECES LB. | REMINDER FACTORS [C] | C DIFF TOXIN EIA STOOL FECES LB. REMINDER FACTORS [C] | | | "EIA" | "EIA": ENZYME IMMUNOASSAY | Partially Captured | All Correct | LB is also an acronym that needs to be expanded; it should be LAB |


## Special Cases

This section will be populated after the first round of annotations.



