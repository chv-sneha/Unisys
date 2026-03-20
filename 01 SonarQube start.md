# SonarQube Setup and SQ Report Generation for COBOL Programs (macOS)

This guide explains how to run **SonarQube Server** and **SonarScanner** on **macOS** to generate a **SonarQube (SQ) report for COBOL programs**.

The workflow uses **two terminals**:

* **Terminal 1 → Run SonarQube Server**
* **Terminal 2 → Run SonarScanner**

---

# 1. Prerequisites

Ensure the following are installed:

* **Java JDK 17 or later**
* **SonarQube Server**
* **SonarScanner**
* **COBOL Plugin (if required)**

### Check Java Installation

```bash
java -version
```

Expected output:

```
java version "17.x.x"
```

If Java is not installed:

```bash
brew install openjdk@17
```

---

# 2. Download SonarQube

Download **SonarQube Community Edition**:

https://www.sonarsource.com/products/sonarqube/downloads/

Extract the ZIP file.

Example location:

```
/Users/mac/Library/CloudStorage/OneDrive-Personal/UNISYS/sonarqube-26.3.0.120487
```

Example folder structure:

```
sonarqube-26.3.0.120487
├── bin
├── conf
├── data
├── extensions
├── logs
└── temp
```

---

# 3. Start SonarQube Server (Terminal 1)

Open **Terminal 1**.

### Step 1 — Navigate to SonarQube directory

```bash
cd "/Users/mac/Library/CloudStorage/OneDrive-Personal/UNISYS/sonarqube-26.3.0.120487"
```

### Step 2 — Move to macOS startup folder

```bash
cd bin/macosx-universal-64
```

### Step 3 — Start SonarQube

```bash
./sonar.sh start
```

### Step 4 — Check server status

```bash
./sonar.sh status
```

Expected output:

```
SonarQube is running
```

⚠️ **Keep this terminal running.**

---

# 4. Open SonarQube Dashboard

Open the browser and go to:

```
http://localhost:9000
```

Default login:

```
Username: admin
Password: admin
```

After first login, you will be asked to **change the password**.

---

# 5. Generate SonarQube Token

1. Click **Profile Icon**
2. Select **My Account**
3. Go to **Security**
4. Click **Generate Token**

Example:

```
Token Name: sonar-token
```

Copy the generated token.

---

# 6. Install SonarScanner (Terminal 2)

Open **Terminal 2**.

Install using **Homebrew**:

```bash
brew install sonar-scanner
```

Verify installation:

```bash
sonar-scanner -v
```

Expected output:

```
SonarScanner x.x.x
```

---

# 7. Create Project Folder

Create a project directory:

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

# 8. Add COBOL Program

Create a COBOL file:

```
program.cbl
```

Example program:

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

This triggers the **Unused Variable rule violation**.

---

# 9. Create sonar-project.properties

Create the file:

```
sonar-project.properties
```

Add the following configuration:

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

with your generated **SonarQube token**.

---

# 10. Run SonarScanner (Terminal 2)

Ensure you are inside the project directory:

```bash
cd Unused1
```

Run the scanner:

```bash
sonar-scanner
```

SonarScanner will:

1. Read `sonar-project.properties`
2. Analyze the COBOL program
3. Send results to SonarQube server

Expected output:

```
ANALYSIS SUCCESSFUL
```

---

# 11. View SonarQube Report

Open:

```
http://localhost:9000
```

Navigate to:

```
Projects → Unused1
```

The dashboard will show:

* Bugs
* Code Smells
* Vulnerabilities
* Security Hotspots
* Rule Violations

Example issue:

```
Unused Variable: WS-AGE
```

---

# 12. Troubleshooting

## SonarQube Not Starting

Check Java version:

```bash
java -version
```

Java **17 or later** is required.

---

## Port 9000 Already in Use

Edit:

```
sonarqube/conf/sonar.properties
```

Change:

```
sonar.web.port=9001
```

Restart server:

```bash
./sonar.sh restart
```

---

## SonarScanner Command Not Found

Install with Homebrew:

```bash
brew install sonar-scanner
```

Verify:

```bash
sonar-scanner -v
```

---

# 13. Workflow Summary

### Terminal 1 — Start SonarQube

```bash
cd sonarqube/bin/macosx-universal-64
./sonar.sh start
```

### Terminal 2 — Run Scanner

```bash
cd Unused1
sonar-scanner
```

### Open Report

```
http://localhost:9000
```

---

# Result

You will see a **SonarQube SQ Report** showing:

* Code Smells
* Bugs
* Vulnerabilities
* Rule Violations

This can be used to validate **COBOL static analysis rules**.
