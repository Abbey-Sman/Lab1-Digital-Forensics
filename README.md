# Lab 1: Digital Forensics Case Handling, Autopsy and Sleuth Kit Analysis

## 1. Project Overview

This repository contains the practical work completed for Lab 1 of the Digital Forensics training programme.

The exercise involved examining a forensic disk image using **Autopsy** and **The Sleuth Kit (TSK)**. The investigation focused on identifying deleted files, examining file metadata, performing keyword searches, recovering deleted data and verifying the integrity of recovered files.

## 2. Objectives

The objectives of this practical exercise were to:

- Understand basic digital forensic case handling.
- Create and configure a forensic case in Autopsy.
- Add and examine a forensic disk image.
- Identify and examine deleted files.
- Perform keyword searches and review search results.
- Generate an HTML forensic report.
- Use Sleuth Kit commands to examine the file system.
- Recover files and verify their integrity using cryptographic hashes.

## 3. Tools and Environment

| Tool | Purpose |
|---|---|
| Kali Linux | Linux forensic examination environment |
| Autopsy 4.23.1 | Graphical digital forensic analysis |
| The Sleuth Kit | Command-line forensic examination and recovery |
| MD5 / SHA-256 | Evidence integrity verification |
| VMware shared folders | Transfer and preservation of practical evidence |

## 4. Evidence Information

**Evidence image:** `Ch01InChap01.dd`

**Autopsy case name:** `Ch01InChap01_Investigation`

**Case number:** `CIP-B101-M1-001`

**Examiner:** Suleiman Bello
**Registration Number:** C11/26/FCDF/17136
**Time zone:** Africa/Lagos (GMT+1)

### Evidence hashes

| Hash type | Value |
|---|---|
| MD5 | `a117773bcf1fc88ec0ab8e0a349fbbcb` |
| SHA-256 | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |

The original and preserved evidence copies were compared using the `cmp` command. The comparison confirmed that the copies were identical.

## 5. Autopsy Examination

The disk image was added to a new Autopsy case and examined using the available ingest modules.

The examination included:

- File-system browsing.
- Deleted-file identification.
- File-content examination.
- Metadata examination.
- Keyword searching.
- File tagging.
- HTML report generation.

### Deleted files identified

Four deleted files of interest were identified:

1. `Billing Letter.doc`
2. `confirmation.txt`
3. `letter1.txt`
4. `Regrets.doc`

The files were examined for their contents and metadata and tagged in Autopsy.

### Keyword search

Keyword searches were conducted to identify relevant information within the evidence image.

The search for **George Montgomery** returned seven matching records. Other extracted strings included email addresses, telephone numbers, IP addresses and URLs.

These search results were treated as forensic artefacts requiring interpretation within the context of the examination.

### HTML report

An HTML forensic report was generated successfully in Autopsy. The report included keyword hits, metadata records and tagged-file information.

## 6. Sleuth Kit Examination

The Sleuth Kit was used to perform additional command-line examination and file recovery.

The following commands were used:

| Command | Purpose |
|---|---|
| `fls` | Lists file-system entries, including deleted entries |
| `istat` | Displays metadata information for a file |
| `icat` | Extracts a file using its metadata address |
| `blkcat` | Extracts data from specified disk blocks |
| `tsk_recover` | Recovers files from the forensic image |

### Deleted-file identification

The `fls` command was used to identify deleted file-system entries and save the output for review.

### INCOME.XLS recovery

The file `INCOME.XLS` was identified and examined using its metadata address.

The file was recovered through different methods:

- `icat`
- `blkcat`
- `tsk_recover`

The recovered copies were compared using SHA-256 hashing.

### Recovery verification

The three recovered copies produced the same SHA-256 hash:

`8d7cd7204d3dae161a8fa879e184865b3bc4a57a4e688abd522a9ff03f62252d`

This confirmed that the recovered copies were identical.

## 7. Key Findings

The practical examination established that:

- Four deleted files of interest were identified in Autopsy.
- File contents and metadata were examined.
- Keyword searching revealed additional relevant artefacts.
- An HTML forensic report was generated.
- Sleuth Kit commands were used to identify and recover files.
- `INCOME.XLS` was recovered using three different methods.
- SHA-256 comparison confirmed that the three recovered copies were identical.

## 8. Repository Structure

The following structure is recommended for organising the submitted work:

```text
Lab1-Digital-Forensics/
│
├── README.md
│
├── Report/
│   └── Lab1_Digital_Forensics_Practical_Report.docx
│
├── Screenshots/
│   ├── Autopsy/
│   ├── Sleuth_Kit/
│   └── Evidence_Verification/
│
├── Recovered_Files/
│
└── Command_Outputs/
```

## 9. Conclusion

This practical exercise provided hands-on experience in digital forensic case handling, deleted-file examination, keyword searching, file recovery and evidence integrity verification.

The use of both Autopsy and The Sleuth Kit demonstrated how graphical and command-line forensic tools can complement one another during a digital investigation.

## 10. Submission Note

This repository is intended to document the procedures, findings and supporting evidence for the Lab 1 practical exercise.

**Evidence-handling reminder:** Do not publish passwords, confidential information or sensitive personal data. Confirm that the training rules permit sharing the disk image and recovered files before uploading them. Where necessary, submit screenshots and reports without exposing sensitive content.
