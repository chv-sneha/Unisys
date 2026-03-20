# SonarQube Custom Flex Plugin – Build & Deploy Guide

## Prerequisites
- Maven installed
- SonarQube running at `localhost:9000`
- sonar-flex project at `/Users/mac/Library/CloudStorage/OneDrive-Personal/sonar-flex/`

---

## Step 1: Build the Plugin
```bash
cd /Users/mac/Library/CloudStorage/OneDrive-Personal/sonar-flex
mvn clean install -DskipTests
```

## Step 2: Locate the JAR
```bash
find /Users/mac/Library/CloudStorage/OneDrive-Personal/sonar-flex -name "*.jar" | grep target
```
The plugin JAR will be at:
```
sonar-flex-plugin/target/sonar-flex-plugin-2.17.0-SNAPSHOT.jar
```

## Step 3: Remove Old Plugin (if any)
```bash
rm /Users/mac/Library/CloudStorage/OneDrive-Personal/UNISYS/sonarqube-26.3.0.120487/extensions/plugins/sonar-flex-plugin-*.jar
```

## Step 4: Copy New JAR to SonarQube
```bash
cp /Users/mac/Library/CloudStorage/OneDrive-Personal/sonar-flex/sonar-flex-plugin/target/sonar-flex-plugin-2.17.0-SNAPSHOT.jar /Users/mac/Library/CloudStorage/OneDrive-Personal/UNISYS/sonarqube-26.3.0.120487/extensions/plugins/
```

## Step 5: Restart SonarQube
```bash
/Users/mac/Library/CloudStorage/OneDrive-Personal/UNISYS/sonarqube-26.3.0.120487/bin/macosx-universal-64/sonar.sh restart
```

## Step 6: Run the Scanner
```bash
cd <your-project-folder-with-sonar-project.properties>
/Users/mac/Library/CloudStorage/OneDrive-Personal/UNISYS/sonar-scanner-8.0.1.6346/bin/sonar-scanner
```

## Step 7: Check Results
Open `http://localhost:9000` → select your project → check **Issues** tab for violations.