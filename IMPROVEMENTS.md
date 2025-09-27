# Project Improvements

## Maven Migration

This project has been migrated to use **Maven** as the build system for better dependency management and standardized project structure.

## Requirements

- **Maven** - Required for building and running the project
- **Azul Zulu JDK** - Recommended for macOS (better JavaFX compatibility)
- **ADB tools** - Required for device communication (install via Homebrew: `brew install android-platform-tools`)

## Basic Commands

### Compile
```bash
mvn clean compile
```

### Run Application
```bash
mvn javafx:run
```

### Build JAR
```bash
mvn clean package
```
The executable JAR will be created in `target/XiaomiADBFastbootTools.jar`

### Clean Build Artifacts
```bash
mvn clean
```

## Project Structure

The project now follows standard Maven conventions:
- `src/main/java/` - Java source files
- `src/main/resources/` - Resources (images, FXML, binaries)
- `src/test/java/` - Test files
- `target/` - Build output (ignored by Git)
- `pom.xml` - Maven configuration

## Benefits

- ✅ Automatic dependency management
- ✅ Standardized project structure
- ✅ Better IDE integration
- ✅ Cross-platform builds
- ✅ Security vulnerability management
