
# Lab 37 - Investigation Notes

## Investigation Overview

A synthetic legacy Microsoft Word document was created locally and converted into `.doc` format for OLE Compound File analysis.

The investigation focused on document identification, format verification, internal structure, metadata, macro-related indicators, embedded objects, extracted components, strings, and evidence integrity.

Analysis was conducted statically without executing the document.

## Sample Details

| Attribute | Observation |
|---|---|
| Sample filename | `ole-lab-source.doc` |
| Sample origin | Locally generated synthetic document |
| Format | Legacy Microsoft Word `.doc` |
| Container type | OLE Compound File / CFB |
| Analysis copy | `working-copy/ole-lab-source.doc` |
| Execution | Not performed |

## 1. File Identification

The sample was examined using the `file` utility to identify the document format.

The investigation confirmed that the sample was created in a legacy Word document format compatible with OLE Compound File analysis.

## 2. Integrity Verification

The original sample was preserved in `samples-original/` and copied into `working-copy/` for analysis.

SHA-256 hashes were calculated for both copies and compared to verify that the working copy matched the original at the time of acquisition.

### Evidence

- `evidence/sample-hashes.txt`

## 3. OLE Signature Verification

The file header was examined using `xxd`.

The expected OLE Compound File signature is:

```text
D0 CF 11 E0 A1 B1 1A E1
```

The signature was used to support format identification. A valid signature alone does not establish that a document is safe or malicious.

### Evidence

- `evidence/ole-signature.txt`

## 4. Compound-File Structure

The internal structure was examined using `7z`.

The review focused on the compound-file container and the availability of internal streams and storage entries.

The structure listing was retained for reference.

### Evidence

- `evidence/7z-structure-listing.txt`

## 5. OLE Identification

The sample was examined using `oleid` to identify potentially relevant OLE characteristics, including macro-related and other document indicators supported by the tool.

Tool results were treated as triage observations rather than definitive conclusions.

### Evidence

- `evidence/oleid-results.txt`

## 6. Metadata Analysis

Metadata was examined using `olemeta` and `exiftool`.

Metadata values were reviewed as document attributes. They were not treated as independently verified evidence of authorship, document origin, or authenticity.

### Evidence

- `metadata/olemeta-results.txt`
- `metadata/exiftool-results.txt`

## 7. VBA Macro Inspection

The document was examined using `olevba` to review macro-related indicators and determine whether VBA content was identified by the tool.

The review considered:

- VBA project indicators
- Macro/module information, if present
- Auto-execution procedure indicators
- Suspicious keyword indicators
- Tool-reported macro analysis results

No conclusion beyond the actual tool output should be made.

### Evidence

- `analysis/olevba-results.txt`

## 8. Embedded-Object Analysis

The document was examined using `oleobj` to review embedded-object indicators and extraction support.

Any reported embedded objects or extraction limitations were recorded rather than assumed.

### Evidence

- `analysis/oleobj-results.txt`

## 9. Component Extraction

The compound-file contents were extracted where supported by the available tooling.

The extracted files were inventoried and examined using file identification and size checks.

### Evidence

- `evidence/extracted-component-inventory.txt`
- `evidence/extracted-component-sizes.txt`
- `evidence/extracted-component-hashes.txt`

## 10. Strings Analysis

Strings were reviewed from the working document and extracted components where available.

The following format-related strings were observed:

```text
Caolan80
Microsoft Word-Document
MSWordDoc
Word.Document.8
```

These strings are consistent with legacy Word document identification and should not be interpreted as malicious indicators by themselves.

### Evidence

- `analysis/sample-strings.txt`
- `analysis/extracted-strings.txt`

## 11. Findings

### Observed

- A synthetic legacy Microsoft Word document was created for this lab.
- The document was converted into `.doc` format.
- The sample was examined as an OLE Compound File.
- Legacy Word-related strings were observed.
- Static analysis tools were used to inspect document characteristics.
- The original sample and working copy were maintained separately.
- Hash verification was used to support evidence integrity.

### Interpretation

The identified strings are format-related indicators associated with legacy Microsoft Word documents.

OLE Compound File structures are used by legitimate legacy Office documents and are not inherently suspicious.

### Unknown / Not Established

- Whether the document would exhibit any behavior when opened in an Office application.
- Whether any undocumented behavior exists outside the scope of the performed analysis.
- Whether the observed metadata represents meaningful or independently verified provenance.
- Whether tool limitations could have prevented identification of certain components.

## 12. Conclusion

The lab demonstrated a static analysis workflow for legacy Microsoft Word documents stored in OLE Compound File format.

The analysis covered identification, signature verification, structure inspection, metadata, macro indicators, embedded objects, component extraction, strings, and evidence preservation.

The observed legacy Word-related strings support format identification but do not establish maliciousness.

The sample was synthetic and was not executed.

## 13. Limitations

- Synthetic lab sample.
- Static analysis only.
- No document execution or opening in Word.
- No dynamic behavior analysis.
- Tool results depend on tool capability and parsing support.
- Metadata is not proof of provenance.
- Strings alone are not sufficient to establish malicious intent.
