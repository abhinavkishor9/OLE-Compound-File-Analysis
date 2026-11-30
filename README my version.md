# OLE-Compound-File-Analysis
## Overview
### Introduction

OLE (Object Linking and Embedding) Compound File Binary Format, commonly known as CFB, is a container format historically used by Microsoft Office applications and other Windows software.

Legacy Microsoft Office documents such as `.doc`, `.xls`, and `.ppt` may use OLE Compound File structures to organize their internal data.

Unlike modern Office Open XML documents, which are generally ZIP-based packages containing XML files and related components, OLE Compound Files use a structured storage system that resembles a small filesystem within a single file.

### OLE Compound File Structure

An OLE Compound File may contain:

- **Header:** Contains information about the compound file and its structure.
- **Directory entries:** Describe the storages and streams within the container.
- **Storages:** Container-like entries that organize other entries.
- **Streams:** Data entries containing document content, metadata, or other binary information.
- **FAT (File Allocation Table):** Tracks sectors used by streams and structural elements.
- **MiniFAT:** Supports allocation of smaller streams.
- **DIFAT:** Helps locate FAT sectors when the compound file requires additional allocation information.

The internal structure allows a document to contain multiple organized data components rather than being represented as one simple text file.

### Why OLE Documents Matter in DFIR

Legacy Office documents can be used for legitimate business purposes, but document formats have also been abused to deliver malware, exploit vulnerable applications, execute macros, or carry embedded content.

A document extension alone cannot determine the actual file format or its safety.

During document triage, analysts should examine:

- File type and signature
- Compound-file structure
- Internal streams and storage entries
- Metadata
- VBA project and macro indicators
- Embedded objects
- External references
- Strings and potentially relevant content
- Integrity and evidence provenance

### OLE Signature

The standard OLE Compound File signature is:

```text
D0 CF 11 E0 A1 B1 1A E1
```

The signature can be examined using a hexadecimal viewer such as `xxd`.

Signature verification helps identify the file format, but a valid signature does not indicate that the document is benign.

### Legacy Word Indicators

Legacy Word documents may contain format-related strings such as:

```text
Microsoft Word-Document
MSWordDoc
Word.Document.8
```

Such strings can support document-format identification.

They are not malicious indicators by themselves and must be interpreted in context.

### Static Analysis Workflow

A structured static analysis process includes:

1. Identify the file format.
2. Preserve the original sample.
3. Create a working copy.
4. Verify hashes.
5. Confirm the file signature.
6. Examine the OLE structure.
7. Review document metadata.
8. Inspect VBA and macro indicators.
9. Check embedded-object indicators.
10. Extract components where supported.
11. Review strings and other relevant artifacts.
12. Record observations and limitations.

### Evidence Integrity

The original sample should be preserved and analysis performed on a separate working copy.

SHA-256 hashes help verify that the working copy matches the original at the time of copying and allow analysts to identify subsequent changes.

Evidence should include the sample hash, identification results, structure output, metadata, tool results, extracted-component inventory, and analysis notes.

### Interpretation

OLE Compound File format is not inherently malicious.

The presence of streams, storages, metadata, legacy Word identifiers, or a valid OLE signature is expected in many legitimate documents.

Analysts must correlate multiple artifacts before drawing conclusions. A suspicious indicator should be documented as an observation and assessed in context rather than treated as proof of malicious activity.

### Limitations

Static analysis does not reveal all possible runtime behavior.

A document may contain content that is not fully recognized or extracted by the tools used. Parser limitations, unsupported structures, encryption, obfuscation, or document complexity may affect the analysis.

The absence of identified macro or embedded-object indicators does not prove that a document is completely safe.

### Conclusion

OLE Compound File analysis is an important document-triage skill for DFIR and malware analysis.

Understanding the container structure, verifying the file format, examining internal components, inspecting metadata and macro indicators, and preserving evidence allows analysts to conduct a structured investigation without executing a potentially suspicious document.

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

## Lab Objectives

### Primary Objectives

- Generate and analyze a synthetic legacy Microsoft Word document.
- Understand the OLE Compound File Binary Format (CFB).
- Identify the document format using file-identification tools.
- Verify the OLE signature using hexadecimal inspection.
- Preserve the original sample and create a separate working copy.
- Verify evidence integrity using SHA-256 hashes.
- Examine the compound-file structure and internal components.
- Review document metadata using OLE-aware tools.
- Inspect VBA and macro-related indicators.
- Investigate embedded-object indicators.
- Extract and inventory components where supported.
- Perform strings analysis on the document and extracted content.
- Identify format-related strings and interpret them correctly.
- Preserve tool outputs and analysis evidence.
- Document observed findings, interpretation, unknowns, and limitations.

### Learning Outcomes

By completing this lab, the analyst should be able to:

- Recognize a legacy Word document stored in OLE Compound File format.
- Differentiate OLE-based legacy Office documents from ZIP-based Office Open XML documents.
- Understand the purpose of streams, storages, and allocation structures.
- Use command-line tools for document triage.
- Maintain original and working-copy integrity.
- Interpret document-format indicators without incorrectly classifying them as malicious.
- Perform evidence-based static analysis.
- Explain the limitations of document triage and extraction tools.

## Lab Scenario

### Scenario

A legacy Microsoft Word document has been prepared for a document-analysis exercise. As a DFIR analyst, you are tasked with examining the document to understand its underlying file format and identify the types of information that can be recovered through static analysis.

The document was generated locally as a synthetic sample and converted into legacy `.doc` format. It is provided to simulate the initial triage stage of a document investigation, where analysts must verify the file type, inspect its internal structure, and determine what relevant artifacts are available.

### Investigation Tasks

You are expected to:

- Verify the document's actual file format rather than relying only on its extension.
- Preserve the original sample and perform analysis on a working copy.
- Verify the sample's integrity using SHA-256.
- Examine the OLE Compound File signature and internal structure.
- Review available metadata and document-related indicators.
- Investigate VBA macro and embedded-object indicators.
- Extract and examine components where supported.
- Review strings and identify format-related indicators.
- Record evidence, observations, and limitations.

### Analyst Expectations

The investigation must remain evidence-driven. Format-related strings, metadata, or OLE structures should not automatically be classified as malicious.

The analyst must distinguish between observed artifacts, their interpretation, and findings that remain unconfirmed. Any tool limitations or unsuccessful extraction attempts must be documented.

The objective is to understand the legacy document structure and demonstrate a repeatable static-analysis workflow while maintaining evidence integrity and avoiding execution of the sample.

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

