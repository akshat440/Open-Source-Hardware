oss-audit-24BCE11456

Student Name: Akshat Singh Tomar
Roll Number: 24BCE11456
Course: Open Source Software — NGMC Capstone
Chosen Software: Git (GPL v2)

About This Project

This repository is part of my Open Source Audit capstone project. In this project, I have explored and analyzed Git, the widely used distributed version control system created by Linus Torvalds in 2005.

Along with the theoretical audit (included in the report), I have developed a set of practical shell scripts that demonstrate different aspects of system inspection, logging, permissions, and open-source philosophy. The aim of this project is to combine conceptual understanding with hands-on implementation.

Repository Structure
oss-audit-24BCE11456/
│
├── scripts/
│   ├── script1_system_identity.sh       
│   ├── script2_package_inspector.sh     
│   ├── script3_disk_permission_auditor.sh  
│   ├── script4_log_analyzer.sh          
│   └── script5_manifesto_generator.sh   
│
├── report/
│   └── OSS_Audit_Git_Report.md          
│
└── README.md
What Each Script Does

Here’s a quick overview of all the scripts included:

System Identity Report
Displays basic system information such as OS, kernel version, user, uptime, and a brief open-source note.
FOSS Package Inspector
Checks whether a package (like Git or Python) is installed and displays its version, license, and related details.
Disk & Permission Auditor
Scans important directories and reports their size and permission settings, including Git-related paths.
Log File Analyzer
Reads log files, searches for specific keywords (like errors), and summarizes occurrences along with recent matches.
Manifesto Generator
An interactive script that collects user input and generates a personalized open-source philosophy statement.
How to Run
Prerequisites
macOS: Bash (pre-installed), Git, optional Homebrew
Linux: Bash, Git, and either dpkg or rpm depending on the distribution
Step 1: Make Scripts Executable
cd scripts/
chmod +x *.sh
Running Individual Scripts
Script 1 — System Identity
./script1_system_identity.sh

Automatically detects system details and displays them.

Script 2 — Package Inspector
./script2_package_inspector.sh

Or specify a package:

./script2_package_inspector.sh git
./script2_package_inspector.sh python3
Script 3 — Disk & Permissions
./script3_disk_permission_auditor.sh

Analyzes key system directories and reports their usage and permissions.

Script 4 — Log Analyzer
./script4_log_analyzer.sh

With custom file and keyword:

./script4_log_analyzer.sh /var/log/syslog WARNING

If no log file is found, a sample log is generated automatically.

Script 5 — Manifesto Generator
./script5_manifesto_generator.sh

Interactive script that generates a personal manifesto file based on your inputs.

Quick Demo (Run Everything)
cd scripts/
chmod +x *.sh

echo "=== Script 1 ===" && ./script1_system_identity.sh
echo "=== Script 2 ===" && ./script2_package_inspector.sh git
echo "=== Script 3 ===" && ./script3_disk_permission_auditor.sh
echo "=== Script 4 ===" && ./script4_log_analyzer.sh

(Note: Script 5 is interactive and should be run separately.)

License

This project is developed for academic purposes as part of the Open Source Software course.
The audited software, Git, is licensed under the GNU General Public License v2 (GPL v2).

References
Pro Git Book: https://git-scm.com/book
Git Source Code: https://github.com/git/git
GNU GPL v2: https://www.gnu.org/licenses/old-licenses/gpl-2.0.html
Linux Command Line Guide: https://linuxcommand.org/tlcl.php