# Lab 37 - OLE Compound File Analysis
## Overview

This lab focuses on static analysis of a legacy Microsoft Word document stored in the OLE Compound File Binary Format (CFB).

The objective is to understand how legacy Office documents are structured, identify OLE-related characteristics, examine internal components, review metadata, inspect macro and embedded-object indicators, and preserve investigation evidence.

A locally generated synthetic Word document was used as the analysis sample. The document was created for educational purposes and was not obtained from a malware repository or external source.

## Lab Environment

- Operating System: Ubuntu 24.04.5 LTS (WSL)
- Analysis approach: Static analysis
- Sample format: Legacy Microsoft Word `.doc`
- Document creation: LibreOffice
- Tools:
  - `file`
  - `xxd`
  - `7z`
  - `oleid`
  - `olemeta`
  - `olevba`
  - `oleobj`
  - `exiftool`
  - `strings`
  - `sha256sum`

## Objectives

- Identify the legacy Word document format.
- Verify the OLE Compound File signature.
- Preserve the original sample and work on a separate copy.
- Record and compare SHA-256 hashes.
- Examine the internal compound-file structure.
- Review document metadata.
- Check for VBA macro indicators.
- Examine embedded-object indicators.
- Extract and inventory available components where supported.
- Review strings and format-related indicators.
- Document findings, limitations, and evidence.

## Sample Information

| Attribute | Value |
|---|---|
| Sample name | `ole-lab-source.doc` |
| Sample type | Synthetic legacy Word document |
| File format | OLE Compound File / CFB |
| Source | Locally generated lab sample |
| Analysis method | Static analysis |
| Execution | Not performed |

## Observed Format-Related Strings

The following strings were identified during the investigation:

- `Caolan80`
- `Microsoft Word-Document`
- `MSWordDoc`
- `Word.Document.8`

These strings are consistent with legacy Microsoft Word document-format identification. They are not independently malicious indicators.

## Investigation Workflow

1. Create the lab workspace and analysis directories.
2. Generate a synthetic document.
3. Convert the document into legacy `.doc` format.
4. Identify the file using `file`.
5. Preserve the original and create a working copy.
6. Calculate and compare SHA-256 hashes.
7. Verify the OLE/CFB signature.
8. Examine the compound-file structure.
9. Inspect document metadata.
10. Review macro-related indicators using `oleid` and `olevba`.
11. Examine embedded-object indicators using `oleobj`.
12. Extract components where supported.
13. Review component names, sizes, and hashes.
14. Analyze strings from the document and extracted components.
15. Record observations and investigation limitations.

## Directory Structure

```text
lab37/
├── sample-intake/
│   └── build/
├── samples-original/
├── working-copy/
├── analysis/
├── evidence/
├── metadata/
├── reports/
├── logs/
├── extraction/
└── tools-venv/
```

## Evidence Collection

Evidence generated during this lab includes:

- File identification results
- OLE signature verification
- Original and working-copy hashes
- Compound-file structure listing
- OLE identification results
- Metadata output
- VBA inspection output
- Embedded-object inspection output
- Extracted component inventory
- Extracted component sizes and hashes
- Sample strings
- Extracted strings
- Evidence inventory

## Key Observations

- The sample was generated locally for the lab.
- The document was converted to a legacy Microsoft Word `.doc` format.
- OLE/CFB format indicators were examined.
- Legacy Word-related strings were observed.
- Structural, metadata, macro, embedded-object, and strings analysis were performed as part of the investigation workflow.

## Conclusion

This lab demonstrated how a legacy Microsoft Word document can be examined as an OLE Compound File rather than treated as an ordinary text document.

The investigation used file identification, signature verification, structure inspection, metadata analysis, macro and embedded-object checks, strings analysis, and evidence preservation.

Format-related strings and the presence of OLE structures are not sufficient to determine whether a document is malicious. Findings must be interpreted in context and supported by multiple artifacts.

## Limitations

- The sample was synthetic and locally generated.
- Static analysis only was performed.
- The document was not opened in Microsoft Word.
- The document was not executed.
- No dynamic behavior was observed.
- Tool output may not expose every internal component.
- Absence of detected indicators is not proof of absence.
- Metadata alone cannot establish authorship, authenticity, or provenance.

## Safety

This investigation was conducted using a locally generated benign sample.

The document was analyzed statically. No suspicious document was executed, and no macros or embedded content were intentionally activated.

## Skills Practiced

- Legacy document triage
- OLE/CFB identification
- File signature verification
- Evidence integrity
- Document metadata analysis
- VBA macro inspection
- Embedded-object analysis
- Strings analysis
- Component extraction and inventory
- DFIR documentation
- Evidence-based reporting
