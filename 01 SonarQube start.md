# SonarQube Setup and SQ Report Generation for COBOL Programs (macOS)

This document explains how to install, start, and run SonarQube analysis for COBOL programs using SonarScanner on **macOS**.

---

# 1. Prerequisites

Before starting, ensure the following software is installed:

- Java JDK 17 or later
- SonarQube Server
- SonarScanner
- COBOL Plugin (if required)

---

# 2. Install Java

SonarQube requires Java.

Check if Java is installed:

```bash
java -version
```

Expected output:

```
java version "17.x.x"
```

If Java is not installed, install it using Homebrew:

```bash
brew install openjdk@17
```

After installation, verify again:

```bash
java -version
```

---

# 3. Download SonarQube

Download SonarQube Community Edition from:

https://www.sonarsource.com/products/sonarqube/downloads/

Extract the downloaded zip file.

Example location:

```
~/sonarqube-26.3.0
```

Folder structure will look like:

```
sonarqube-26.3.0
├── bin
├── conf
├── data
├── extensions
├── logs
└── temp
```

---

# 4. Start SonarQube Server (macOS)

Navigate to the SonarQube folder:

```bash
cd ~/sonarqube-26.3.0
```

Go to the macOS startup directory:

```bash
cd bin/macosx-universal-64
```

Start SonarQube:

```bash
./sonar.sh start
```

Check status:

```bash
./sonar.sh status
```

Expected output:

```
SonarQube is running
```

---

# 5. Open SonarQube Dashboard

Open your browser and go to:

```
http://localhost:9000
```

Default login credentials:

```
Username: admin
Password: admin
```

You will be prompted to change the password after the first login.

---

# 6. Generate SonarQube Token

A token is required for authentication.

Steps:

1. Click the **profile icon**
2. Go to **My Account**
3. Click **Security**
4. Generate a new token

Example:

```
Token Name: sonar-token
```

Copy the generated token.

---

# 7. Install SonarScanner (macOS)

Install SonarScanner using Homebrew:

```bash
brew install sonar-scanner
```

Verify installation:

```bash
sonar-scanner -v
```

Expected output:

```
SonarScanner version x.x
```

---

# 8. Create Project Folder

Create a folder for your COBOL project.

Example:

```bash
mkdir Unused1
cd Unused1
```

Project structure:

```
Unused1
├── program.cbl
└── sonar-project.properties
```

---

# 9. Add COBOL Program

Create a file named:

```
program.cbl
```

Example COBOL code:

```cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. UNUSED1.

DATA DIVISION.
WORKING-STORAGE SECTION.
01 WS-NAME PIC X(20).
01 WS-AGE PIC 9(3).
01 WS-MESSAGE PIC X(50).

PROCEDURE DIVISION.
MAIN-PARA.
    MOVE "JOHN" TO WS-NAME.
    MOVE "HELLO, JOHN" TO WS-MESSAGE.
    DISPLAY WS-MESSAGE.
    STOP RUN.
```

Note:

```
WS-AGE is declared but never used.
```

This will generate an **Unused Variable rule violation**.

---

# 10. Create sonar-project.properties File

Create a file named:

```
sonar-project.properties
```

Add the following content:

```properties
sonar.projectKey=Unused1
sonar.projectName=Unused1
sonar.projectVersion=1.0

sonar.sources=.

sonar.sourceEncoding=UTF-8

sonar.host.url=http://localhost:9000
sonar.login=YOUR_TOKEN
```

Replace:

```
YOUR_TOKEN
```

with the token generated earlier.

---

# 11. Run SonarScanner

Open terminal inside the project folder:

```bash
cd Unused1
```

Run SonarScanner:

```bash
sonar-scanner
```

SonarScanner will:

1. Read the `sonar-project.properties` file
2. Analyze the COBOL program
3. Upload results to the SonarQube server

Expected output:

```
ANALYSIS SUCCESSFUL
```

---

# 12. View SonarQube Report

Open:

```
http://localhost:9000
```

Navigate to:

```
Projects → Unused1
```

The dashboard will show:

- Bugs
- Code Smells
- Vulnerabilities
- Security Hotspots
- Rule Violations

Example violation:

```
Unused Variable: WS-AGE
```

---

# 13. Troubleshooting

## SonarQube not starting

Check Java version:

```bash
java -version
```

Java must be **17 or later**.

---

## Port 9000 already in use

Edit:

```
sonarqube/conf/sonar.properties
```

Change:

```
sonar.web.port=9001
```

Restart SonarQube:

```bash
./sonar.sh restart
```

---

## SonarScanner command not found

Install using Homebrew:

```bash
brew install sonar-scanner
```

Verify installation:

```bash
sonar-scanner -v
```

---

# 14. Workflow Summary

1. Install Java
2. Download SonarQube
3. Start SonarQube server
4. Open dashboard at `http://localhost:9000`
5. Generate authentication token
6. Install SonarScanner
7. Create project folder
8. Add COBOL program
9. Create `sonar-project.properties`
10. Run `sonar-scanner`
11. View SQ report in SonarQube