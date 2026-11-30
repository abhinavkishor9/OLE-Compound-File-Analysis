
# Lab 37 - Troubleshooting Notes

## 1. LibreOffice Cannot Convert TXT Directly to DOC

### Issue

Direct conversion from plain text to legacy `.doc` format may fail or may not produce the intended format.

### Resolution

Use a two-stage conversion:

```bash
cd ~/malware-yara-labs/lab37

libreoffice --headless \
  --convert-to odt \
  --outdir sample-intake/build \
  sample-intake/build/ole-lab-source.txt
```

Then:

```bash
libreoffice --headless \
  --convert-to doc \
  --outdir sample-intake \
  sample-intake/build/ole-lab-source.odt
```

Verify the result:

```bash
file sample-intake/ole-lab-source.doc
```

Do not assume that a file extension alone confirms its format.

---

## 2. OLE Signature Does Not Match

### Issue

The file header does not match the expected OLE Compound File signature.

### Resolution

Inspect the first eight bytes:

```bash
xxd -p -l 8 working-copy/ole-lab-source.doc
```

Expected signature:

```text
d0cf11e0a1b11ae1
```

If the signature differs, verify the conversion output and file identification before proceeding.

---

## 3. `7z` Does Not Display or Extract Expected Components

### Issue

The compound-file structure listing is incomplete, or extraction does not produce the expected files.

### Resolution

Review the structure listing:

```bash
7z l working-copy/ole-lab-source.doc
```

Check the tool's output and exit status.

OLE Compound Files are not ordinary ZIP archives. A lack of ZIP-style contents or a failed extraction does not automatically mean the sample is corrupt.

Use other OLE-aware tools to inspect the file and document extraction limitations.

---

## 4. `oleid`, `olemeta`, `olevba`, or `oleobj` Is Not Found

### Issue

The OLE analysis commands are unavailable.

### Resolution

Activate the lab virtual environment:

```bash
cd ~/malware-yara-labs/lab37

source tools-venv/bin/activate
```

Verify installed commands:

```bash
command -v oleid
command -v olemeta
command -v olevba
command -v oleobj
```

If the tools are missing, install them into the lab environment:

```bash
python -m pip install oletools olefile
```

Avoid installing Python packages into the system environment when a virtual environment is available.

---

## 5. `oletools` Installation Problems

### Issue

Package installation fails or commands are unavailable after installation.

### Resolution

Confirm that the virtual environment is active:

```bash
which python
which pip
```

Expected paths should point to:

```text
lab37/tools-venv/
```

Upgrade pip and reinstall if necessary:

```bash
python -m pip install --upgrade pip
python -m pip install oletools olefile
```

Verify:

```bash
oleid --help
olevba --help
olemeta --help
oleobj --help
```

---

## 6. Metadata Results Differ Between Tools

### Issue

`olemeta` and `exiftool` may report different metadata fields or values.

### Resolution

Record the output from both tools separately.

Metadata differences may result from different parsing methods, supported fields, or document-format interpretation.

Do not treat metadata differences alone as evidence of tampering.

---

## 7. VBA Analysis Produces Unexpected Results

### Issue

`olevba` output does not match expectations or reports limited macro-related information.

### Resolution

Review the complete output:

```bash
olevba working-copy/ole-lab-source.doc
```

Capture it:

```bash
olevba working-copy/ole-lab-source.doc \
  | tee analysis/olevba-results.txt
```

Interpret the output based on what the tool actually identifies.

A tool reporting no VBA indicators does not prove that every possible document-based threat is absent.

---

## 8. Embedded-Object Extraction Is Unavailable

### Issue

`oleobj` does not report extractable embedded objects.

### Resolution

Capture the tool output:

```bash
oleobj working-copy/ole-lab-source.doc \
  | tee analysis/oleobj-results.txt
```

Review the compound-file structure and document the result.

Do not interpret the absence of extracted objects as proof that the document is harmless.

---

## 9. Extracted Directory Is Empty

### Issue

No files are present in the extraction directory.

### Resolution

Verify the extraction attempt:

```bash
7z x working-copy/ole-lab-source.doc \
  -oextraction/ole-extracted
```

Then inspect:

```bash
find extraction/ole-extracted -type f -print
```

If extraction is unsupported or no extractable components are produced, document the limitation and retain the structure listing and other tool outputs.

---

## 10. SHA-256 Hashes Differ

### Issue

The original sample and working copy produce different hashes.

### Resolution

Compare hashes:

```bash
sha256sum \
  samples-original/ole-lab-source.doc \
  working-copy/ole-lab-source.doc
```

If hashes differ, do not assume the working copy is identical.

Re-copy the original:

```bash
cp samples-original/ole-lab-source.doc \
   working-copy/ole-lab-source.doc
```

Recalculate and compare hashes.

---

## 11. `strings` Produces Large or Noisy Output

### Issue

The strings command generates a large amount of output.

### Resolution

Save output to a file:

```bash
strings -a working-copy/ole-lab-source.doc \
  > analysis/sample-strings.txt
```

Review it with:

```bash
less analysis/sample-strings.txt
```

Search for relevant terms:

```bash
grep -Ei \
  'Word.Document|MSWordDoc|Microsoft Word|macro|VBA|http|https' \
  analysis/sample-strings.txt
```

String matches should be correlated with structural and other analysis findings.

---

## 12. Virtual Environment Is Still Active

### Issue

The shell remains inside the Python virtual environment after analysis.

### Resolution

Exit the virtual environment:

```bash
deactivate
```

Confirm that the system environment is restored:

```bash
which python3
```

---

## General Troubleshooting Principle

Document tool errors, unsupported features, parsing limitations, and unexpected output.

Do not silently replace missing evidence with assumptions. A failed extraction or unavailable parsing capability is a limitation to report, not a finding of maliciousness.
