# The Open Source Audit: Git 

**Author:** Arjun Singh  
**Registration Number:** 24BSA10257  
**Course:** Open Source Software (NGMC) | VITyarthi 2025-26  
**Environment:** Ubuntu Linux (Oracle VirtualBox)  

## Project Overview
This repository contains the practical component of my "Open Source Audit" capstone project. It consists of five distinct Bash shell scripts designed to explore and audit a Linux system, focusing on **Git** (a widely-used distributed version control system licensed under GPL v2). 

These scripts demonstrate practical command-line operations, including system variable extraction, package management, directory permissions, log parsing, and interactive file generation.

## Included Files

| File | Descriptive Name | Purpose |
| :--- | :--- | :--- |
| `Linux_file_1.sh` | **System Identity Report** | Fetches and displays core system information (Kernel, Distro, Uptime) and prints a summary of the GPL v2 license. |
| `Linux_file_2.sh` | **FOSS Package Inspector** | Checks if Git (or another FOSS package) is installed via `dpkg`/`apt`, fetches its version, and prints a philosophical note about its open-source license. |
| `Linux_file_3.sh` | **Disk & Permission Auditor** | Uses a Bash array to loop through key system directories (`/etc`, `/var`, etc.), reporting disk usage, permissions, and checks for local `.git` repository states. |
| `Linux_file_4.sh` | **Log File Analyzer** | Parses a specified log file line-by-line, counts occurrences of a specific keyword (e.g., "error"), and outputs the last 5 matching lines. |
| `Linux_file_5.sh` | **Manifesto Generator** | An interactive script that prompts the user with 3 questions about software freedom and generates a personalised `manifesto.txt` file based on the answers. |

## Prerequisites
* **Operating System:** Ubuntu