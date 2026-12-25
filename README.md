# DF-001: Insider Data Exfiltration Investigation

Digital forensics investigation of a forensic disk image (E01) to determine whether confidential company files were copied for exfiltration.

**Investigator:** Selekebunate Doubara Johnson  
**Tools:** FTK Imager 8.3.0.27 (image creation and verification), Autopsy (analysis)  
**Evidence:** Evidence.E01 (trimmed practice image, not uploaded)  
**Date of activity:** 2026-12-09 (WAT)

## Executive Summary

Investigation confirmed batch copying of 3 confidential files. Identical copies were found in `USB_Copy/` with matching Modified times and file sizes. All 3 copies were created at **2026-12-09 06:25:37 WAT**, 2 minutes 41 seconds after the last original file was modified.

## Evidence & Integrity

- Evidence: Evidence.E01
- Created and verified with: FTK Imager 8.3.0.27
- MD5: 6cb6be6618cebda96faae3e18e49d4e9
- SHA1: 33be64a6558b84d30001d518a0df4fbb0d1ca575
- Verification: Stored and computed MD5 and SHA1 hashes match
- Bad blocks: None found

![Hash Verification](screenshots/00-hash-verification.png)

## Methodology

1. Created forensic image (E01) using FTK Imager
2. Opened and verified the image in FTK Imager before analysis
3. Ingested the working copy into Autopsy and verified file system structure
4. Located confidential files in `Company/Confidential/`
5. Searched for duplicates and located copies in `USB_Copy/`
6. Compared MAC timestamps and file sizes between originals and copies
7. Examined `$RECYCLE.BIN` for deleted files
8. Built timeline and documented limitations

## Findings

### Finding 1: Confidential files located
- `Pricing.docx` - 15,094 bytes
- `Passwords.txt` - 34 bytes
- `Client_List.xlsx` - 9,047 bytes

![Company Confidential](screenshots/01-company-confidential.png)

### Finding 2: Batch copy to USB_Copy confirmed
All 3 files in `USB_Copy/` have identical Modified times, identical file sizes, and identical Created time: **2026-12-09 06:25:37 WAT**. This pattern is consistent with a single batch copy operation.

![USB Copy](screenshots/02-usb-copy.png)

### Finding 3: No deleted files recovered
`$RECYCLE.BIN` for user SID `S-1-5-21-3220429177-2403770654-1905855141-1001` contained only `desktop.ini` (129 bytes). No deleted user files were recovered.

![Recycle Bin](screenshots/03-recycle-bin.png)

## Timeline (WAT, 2026-12-09)

| Time | Event |
| --- | --- |
| 05:57:00 | Passwords.txt created |
| 06:02:17 | Client_List.xlsx created |
| 06:14:10 | Pricing.docx created |
| 06:22:56 | Pricing.docx last modified |
| 06:25:37 | All 3 files copied to USB_Copy/ |

## Limitations

This was a trimmed practice image with no `Windows/` folder. Therefore USBSTOR registry artifacts, Prefetch, browser history, and Scheduled Tasks could not be examined. Physical USB device attribution could not be confirmed from this image alone.

## Recommendations

1. Reset credentials exposed in Passwords.txt
2. Review client notification obligations for Client_List.xlsx
3. Enforce USB device control and Data Loss Prevention (DLP)
4. Enable file-access auditing on confidential shares
5. Re-image affected workstation and preserve full disk image for follow-up

## Skills Demonstrated

FTK Imager, Autopsy, E01 image creation and hash verification, MAC timeline analysis, duplicate file analysis, $RECYCLE.BIN examination, forensic reporting
