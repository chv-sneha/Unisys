# SonarQube Setup and SQ Report Generation for COBOL Programs

This document explains how to install, start, and run SonarQube analysis for COBOL programs using SonarScanner. Follow the steps carefully to avoid errors.

---

## 1. Prerequisites

Before starting, ensure the following software is installed:

- Java JDK 17 or later  
- SonarQube Server  
- SonarScanner  
- COBOL Plugin (if required)

---

## 2. Install Java

SonarQube requires Java.

Check if Java is installed:

```bash
java -version
```

Expected output:

```
java version "17.x.x"
```

If Java is not installed, download it from:

https://adoptium.net/

Install **JDK 17 or later**.

---

## 3. Download SonarQube

Download SonarQube Community Edition from:

https://www.sonarsource.com/products/sonarqube/downloads/

Extract the downloaded zip file.

Example installation directory:

```
C:\sonarqube
```

---

## 4. Start SonarQube Server

Navigate to the SonarQube bin directory.

Example:

```
C:\sonarqube\bin\windows-x86-64
```

Run the following command:

```bash
StartSonar.bat
```

Wait until the console displays:

```
SonarQube is operational
```

---

## 5. Open SonarQube Dashboard

Open a browser and go to:

```
http://localhost:9000
```

Default login credentials:

```
Username: admin
Password: admin
```

After first login, SonarQube will ask you to change the password.

---

## 6. Generate SonarQube Token

A token is required to authenticate SonarScanner.

Steps:

1. Click the **profile icon** (top right corner)
2. Go to **My Account**
3. Click **Security**
4. Generate a new token

Example:

```
Token Name: sonar-token
```

Copy the generated token. You will use it later.

---

## 7. Install SonarScanner

Download SonarScanner:

https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner/

Extract the folder.

Example installation path:

```
C:\sonar-scanner
```

Add the following directory to **System PATH**:

```
C:\sonar-scanner\bin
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

## 8. Create Project Folder

Create a folder for the COBOL project.

Example:

```
Unused1
```

Project structure:

```
Unused1
│
├── program.cbl
└── sonar-project.properties
```

---

## 9. Add COBOL Program

Example COBOL program:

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

This will create an **Unused Variable rule violation**.

---

## 10. Create sonar-project.properties File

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

with the token generated in Step 6.

---

## 11. Run SonarScanner

Open terminal in the project folder:

```bash
cd Unused1
```

Run the scanner:

```bash
sonar-scanner
```

SonarScanner will:

1. Read the configuration file
2. Analyze the COBOL program
3. Upload results to SonarQube

Expected output:

```
ANALYSIS SUCCESSFUL
```

---

## 12. View SonarQube Report

Open SonarQube in browser:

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

## 13. Troubleshooting

### SonarQube not starting

Check Java version:

```bash
java -version
```

Java must be **17 or later**.

---

### Port 9000 already in use

Edit:

```
sonarqube/conf/sonar.properties
```

Change:

```
sonar.web.port=9001
```

Restart SonarQube.

---

### SonarScanner command not recognized

Ensure the following path is added to system PATH:

```
C:\sonar-scanner\bin
```

Restart the terminal and run:

```bash
sonar-scanner -v
```

---

## 14. Workflow Summary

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