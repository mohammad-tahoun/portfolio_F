# Task 2 — 2-Minute Video Demo Script (M57-Jean Forensic Lab)

**Target Duration:** 2:00 – 2:30 minutes  
**Tools to Show on Screen:** Your merged Task 2 Lab Manual PDF (or SIFT terminal / screenshots).  
**Recording Shortcut on Windows 11:** Press `Win + Alt + R` (Xbox Game Bar) or `Win + Shift + S` (Snipping Tool Video mode) or OBS Studio.

---

## Script Outline

### 0:00 – 0:25 | Intro & Lab Setup (Show Page 1 — Cover & Setup)
> "Hi, I'm Mohammad Tahoun, Cybersecurity student at ERU. In this lab, I designed a reproducible Disk and Artifact Forensics lab based on the M57-Jean scenario using SANS SIFT Workstation and The Sleuth Kit. Before starting analysis, we verified both `.E01` and `.E02` evidence segments and generated SHA-256 hashes to preserve Chain of Custody."

### 0:25 – 0:55 | Partition & File System Analysis (Show `mmls` & `fsstat` Screenshots)
> "First, I ran `mmls` on `nps-2008-jean.E01` and identified the primary NTFS partition starting at Sector 63. Passing `-o 63` to `fsstat` confirmed a Windows XP NTFS volume with a 512-byte sector size and 4096-byte cluster size."

### 0:55 – 1:35 | Inode Traversal, AIM Chat Logs & `m57biz.xls` (Show `fls`, `icat`, and `file` Screenshots)
> "Next, using `fls` we traversed `Documents and Settings` to Jean's profile (Inode 16144), located `alisonm57.html` (Inode 32194), and extracted it with `icat`. The chat log revealed Jean discussing an email she sent around July 20–21. I then extracted the leaked spreadsheet `m57biz.xls` from Desktop (Inode 32712) and verified with `file` that it was authored by Alison Smith and last modified by Jean on July 20 at 1:28 AM."

### 1:35 – 2:10 | Email Forensics & Final Verdict (Show `readpst` & `grep` Screenshot)
> "Finally, I navigated through Local Settings and Application Data to extract `outlook.pst` (Inode 17358), converted it with `readpst`, and searched `Sent Items.mbox` for `m57biz.xls`. We uncovered a spoofed email displaying `alison@m57.biz` whose real sender address was `tuckgorge@gmail.com`. This proves Jean's machine wasn't hacked—she fell victim to email spoofing/phishing."

### 2:10 – 2:30 | Peer Review & Sign-Off (Show Peer Review Page)
> "My teammate Youssef Saeed independently tested this lab guide, and based on his feedback I added SHA-256 pre-check steps, intermediate inode paths, and offline HTML rendering in Version 1.1. Thank you!"
