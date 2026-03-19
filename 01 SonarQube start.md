# SonarQube Setup and SQ Report Generation for COBOL Programs (macOS)

This guide explains how to run **SonarQube Server and SonarScanner on macOS** to generate an **SQ report for COBOL programs**.

The process uses **two terminals**:

- **Terminal 1 → Run SonarQube Server**
- **Terminal 2 → Run SonarScanner**

---

# 1. Prerequisites

Ensure the following are installed:

- Java JDK 17 or later
- SonarQube Server
- SonarScanner
- COBOL Plugin (if required)

Check Java installation:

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

Download SonarQube Community Edition:

https://www.sonarsource.com/products/sonarqube/downloads/

Extract the zip file.

Example location:

```
/Users/mac/sonarqube-26.3.0
```

Folder structure:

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

# 3. TERMINAL 1 — Start SonarQube Server

Open **Terminal 1**.

### Step 1 — Navigate to SonarQube folder

```bash
cd "/Users/mac/Library/CloudStorage/OneDrive-Personal/UNISYS/sonarqube-26.3.0.120487"
```

### Step 2 — Go to macOS startup directory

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

⚠️ Keep this terminal running.

---

# 4. Open SonarQube Dashboard

Open browser:

```
http://localhost:9000
```

Default login:

```
Username: admin
Password: admin
```

After first login, change the password.

---

# 5. Generate SonarQube Token

Steps:

1. Click **Profile Icon**
2. Go to **My Account**
3. Click **Security**
4. Generate Token

Example:

```
Token Name: sonar-token
```

Copy the generated token.

---

# 6. Install SonarScanner (macOS)

Open **Terminal 2**.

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

# 7. Create Project Folder

In **Terminal 2**, create the project directory.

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

Create a file named:

```
program.cbl
```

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

This will produce an **Unused Variable rule violation**.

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

with the token generated earlier.

---

# 10. TERMINAL 2 — Run SonarScanner

Ensure you are inside the project folder:

```bash
cd Unused1
```

Run analysis:

```bash
sonar-scanner
```

SonarScanner will:

1. Read `sonar-project.properties`
2. Analyze the COBOL program
3. Send results to the SonarQube server

Expected output:

```
ANALYSIS SUCCESSFUL
```

---

# 11. View SQ Report

Open browser:

```
http://localhost:9000
```

Navigate to:

```
Projects → Unused1
```

You will see:

- Bugs
- Code Smells
- Vulnerabilities
- Security Hotspots
- Rule Violations

Example:

```
Unused Variable: WS-AGE
```

---

# 12. Troubleshooting

## SonarQube not starting

Check Java version:

```bash
java -version
```

Must be **Java 17 or later**.

---

## Port 9000 already in use

Edit file:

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

## SonarScanner command not found

Install using Homebrew:

```bash
brew install sonar-scanner
```

Verify:

```bash
sonar-scanner -v
```

---

# 13. Workflow Summary

Terminal 1:

```
cd sonarqube/bin/macosx-universal-64
./sonar.sh start
```

Terminal 2:

```
cd Unused1
sonar-scanner
```

Open report:

```
http://localhost:9000
```