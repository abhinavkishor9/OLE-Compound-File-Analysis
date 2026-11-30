# Timeline
| Phase | Activity | Result / Purpose |
|---|---|---|
| 01 | Workspace preparation | Created directories for intake, original sample, working copy, evidence, metadata, analysis, extraction, reports, and logs. |
| 02 | Synthetic sample creation | Created a benign source document for controlled analysis. |
| 03 | Legacy format conversion | Converted the synthetic document into a legacy Microsoft Word `.doc` format. |
| 04 | Sample identification | Used `file` to identify the document format. |
| 05 | Evidence preservation | Preserved the original sample and created a separate working copy. |
| 06 | Hash verification | Calculated SHA-256 hashes and compared the original with the working copy. |
| 07 | Signature verification | Examined the file header and checked the OLE Compound File signature. |
| 08 | Structure inspection | Used `7z` to inspect the compound-file structure. |
| 09 | OLE triage | Used `oleid` to review document characteristics and indicators. |
| 10 | Metadata analysis | Used `olemeta` and `exiftool` to inspect available document metadata. |
| 11 | VBA inspection | Used `olevba` to examine macro-related indicators. |
| 12 | Embedded-object review | Used `oleobj` to investigate embedded-object indicators. |
| 13 | Component extraction | Attempted extraction and reviewed available extracted components. |
| 14 | Component inventory | Recorded extracted component names and sizes where available. |
| 15 | Strings analysis | Reviewed strings from the document and extracted components. |
| 16 | Indicator review | Identified legacy Word-related strings and evaluated their context. |
| 17 | Evidence organization | Retained analysis outputs, hashes, metadata, and structure results. |
| 18 | Final assessment | Documented observations, interpretation, limitations, and conclusion. |

