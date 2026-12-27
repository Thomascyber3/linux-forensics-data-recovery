
# Linux Digital Forensics & Data Recovery

**Author:** Thomas R. Taylor Jr.  
**Institution:** University of Maryland Global Campus (UMGC)  
**Course:** CYOP 625 — Legal, Ethical, and Forensics Foundations  
**Completed:** November 2026  
**Environment:** Authorized academic forensic laboratory

## Project Overview

This project involved conducting a command-line digital forensic examination of a Linux forensic disk image using Kali Linux, The Sleuth Kit, and Foremost.

The objective was to compare metadata-based file recovery with signature-based file carving, validate recovered-file counts, and document forensic findings.

## Cybersecurity Skills Demonstrated

- Digital forensics and incident response (DFIR)
- Linux file-system analysis
- Forensic disk-image examination
- Metadata-based file recovery
- Signature-based file carving
- Linux command-line operations
- Evidence examination and verification
- Technical investigation and reporting
- Comparative forensic analysis

## Tools and Technologies

| Tool | Application |
|---|---|
| Kali Linux | Forensic investigation environment |
| The Sleuth Kit | Command-line forensic analysis |
| fls | File-system enumeration |
| tsk_recover | Metadata-based file recovery |
| Foremost | Signature-based file carving |
| E01 disk image | Forensic evidence format |
| Bash/Linux CLI | Command execution and analysis |
| find, wc, ls | Output examination and validation |

## Investigation Methodology

### 1. File-System Enumeration

I performed recursive file-system enumeration against the supplied forensic disk image.

```bash
fls -r Sample1.E01 > filelist.txt
wc -l filelist.txt
```

The examination identified:

- 24 regular file entries
- 4 directory entries
- 1 virtual entry
- 29 total file-system entries

### 2. Metadata-Based File Recovery

I used The Sleuth Kit's tsk_recover utility to attempt file recovery using available file-system metadata.

```bash
mkdir -p tsk_recovery
tsk_recover Sample1.E01 tsk_recovery/
ls -l tsk_recovery/
```

**Result:** Zero files were recovered using the default metadata-based recovery method.

The recovery directory was examined to validate the result.

### 3. Signature-Based File Carving

I conducted a separate recovery attempt using Foremost.

```bash
foremost -i Sample1.E01 -o foremost_output
ls -l foremost_output/
```

Foremost identified image-format data based on recognizable file signatures and generated an audit report.

### 4. Recovery Verification

I examined the recovery directories using Linux command-line utilities, including find and wc, to validate the recovered-file counts.

## Documented Results

| File Type | Count |
|---|---:|
| JPEG | 938 |
| GIF | 18 |
| PNG | 125 |
| **Total carved files** | **1,081** |

## Comparative Analysis

| Recovery Method | Tool | Files Recovered |
|---|---|---:|
| Default metadata-based recovery | tsk_recover | 0 |
| Signature-based file carving | Foremost | 1,081 |

The results demonstrate the value of employing multiple forensic recovery techniques when examining digital evidence.

## Findings and Limitations

- Default metadata-based recovery did not identify recoverable files.
- Signature-based file carving identified substantial image-format data.
- Recovered-file counts were verified through directory examination.
- The results do not independently establish that every carved file was unique or previously deleted.
- Additional hash verification and file-content validation would strengthen a subsequent investigation.

## Supporting Lab Evidence

The following screenshots were captured during my completed UMGC digital forensics laboratory investigation.

### Evidence 1: File-System Enumeration

Verification of 29 file-system entries using The Sleuth Kit.

![File-System Enumeration](filesystem-enumeration.png)

### Evidence 2: Metadata-Based File Recovery

Verification that the default tsk_recover operation recovered zero files.

![Metadata-Based File Recovery](metadata-recovery.png)

### Evidence 3: Signature-Based File Carving

Verification of 938 JPEG, 125 PNG, and 18 GIF files, totaling 1,081 carved files.

![Foremost File Carving Results](foremost-recovery.png)

## Professional Application

This project demonstrates practical skills relevant to:

- Digital Forensics Analyst
- Cybersecurity Analyst
- Incident Response Analyst
- Security Operations Analyst
- Digital Evidence Examiner
- Information Assurance Analyst

## Conclusion

This investigation demonstrated my ability to conduct Linux-based forensic examinations, employ multiple file-recovery techniques, validate findings, and communicate technical results with appropriate limitations.

## References

- [The Sleuth Kit — fls](https://www.sleuthkit.org/sleuthkit/man/fls.html)
- [The Sleuth Kit — tsk_recover](https://www.sleuthkit.org/sleuthkit/man/tsk_recover.html)
- [Foremost](https://foremost.sourceforge.net/)

## Professional Portfolio

[View my cybersecurity portfolio website](https://thomascyber3.github.io)

---

This project was completed in an authorized academic laboratory. The original forensic disk image and private evidence are not distributed through this repository.
