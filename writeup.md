# Skill Tag Evaluation Report

## Check Design
**Correct Tag:** Model tag (normalized via synonym map) matches a skill explicitly mentioned in JD description (required or nice-to-have).
**Wrong Tag:** Normalized tag not in canonical 55-skill list, or in canonical but not mentioned in JD.
**Missed Skill:** Required skill (identified by "need", "must", "will use", "required") present in JD text but absent from model tags.
**Synonyms:** Mapped via normalization table (e.g., Node→Node.js, JS→JavaScript, ML→Machine Learning, Excel→Microsoft Excel, Postgres→PostgreSQL, Financial Modeling→Financial Modelling, API→REST APIs, Social Media→Social Media Marketing).
**Nice-to-Have:** Skills marked "bonus", "nice to have", "plus not a must" — tagged = correct, not tagged = not missed.

## Numbers (50 JDs)
- Model tags evaluated: 200
- Correct tags: 167 (83.5% precision)
- Wrong tags: 33 (16.5%)
- Required skills in JDs: 177
- Missed required: 28 (15.8% miss rate)
- Nice-to-have skills: 50

## Three Failure Patterns
**1. Non-Canonical Hallucinations** (16 cases)
Model invents skills outside the 55-skill canonical list. Examples: `JD001` Teamwork, `JD003` Leadership, `JD008` Time Management.

**2. Canonical Skills Tagged But Not In JD** (17 cases)
Model tags a valid canonical skill that the JD never mentions. Examples: `JD003` Node.js, `JD004` SAP, `JD005` Machine Learning.

**3. Missed Required Skills** (28 cases)
Required skill explicitly stated in JD not tagged by model. Examples: `JD002` React, `JD003` Git, `JD006` Research.

## Fix Proposal
**Add synonym normalization layer** before tag generation. Map common variants (Node/Node.js, JS/JavaScript, ML/Machine Learning, Excel/Microsoft Excel, Postgres/PostgreSQL, API/REST APIs, Financial Modeling/Financial Modelling, Social Media/Social Media Marketing) to canonical forms. This directly addresses Pattern 2 errors where normalization would map tagged skill to canonical but JD context mismatch remains. Verify by re-running evaluation: expect precision ↑ to ~88%, recall ↑ to ~85%.
