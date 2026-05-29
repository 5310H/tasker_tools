# Tasker XML Deep Validator 🛠️

A professional-grade CLI linter and validator for Tasker `.prj.xml` files. This tool identifies structural, logical, and resiliency issues that cause Tasker imports to fail or automations to hang.

## 🚀 Key Features

*   🔗 **Reference Integrity:** Validates all `Goto` labels and `Run Task` targets to prevent silent runtime failures.
*   🏗️ **Structural Sanity:** Verifies that Project metadata (`tids`/`pids`) matches the actual tasks and profiles present in the XML.
*   🛡️ **Plugin Resiliency:** Identifies AutoInput or plugin actions missing the "Stop on Error" flag, preventing device lockups if services are unresponsive.
*   🔐 **Security Auditing:** Scans XML text nodes for potential secrets like API keys, AWS keys, and Slack tokens.
*   ⚡ **Performance Auditing:** Flags deeply nested task call chains and tasks with excessive actions.
*   🧹 **Variable Auditing:** Detects unused local variables and enforces custom global namespaces.
*   📝 **Action Labeling:** Highlights critical actions (Run Task, AutoInput, App Launch) missing labels.
*   📊 **Markdown Reporting:** Generates a clean, professional summary table with emojis for easy auditing.

## 📥 Installation

Requires Python 3.6+. No external dependencies required.

1. Download `validator.py`.

## 📖 Usage

### Basic Validation
```bash
python3 validator.py your_project.prj.xml
```

### Generate Markdown Report
```bash
python3 validator.py your_project.prj.xml --markdown report.md
```

### Enforce a Custom Namespace
```bash
python3 validator.py your_project.prj.xml --prefix %MYPROJ_
```

## 📑 Summary Table Example

| Status | Check Category | Details |
| :--- | :--- | :--- |
| ✅ **PASS** | Slots | All Task slots present |
| ❌ **FAIL** | References | Profiles reference missing Task Names: ['Profile A -> MissingTask'] |
| ℹ️ **INFO** | Variables | Global variables defined but not used: ['%GLOBAL_UNUSED'] |

## 🤝 Contributing
This tool is currently in beta. Tasker XML is full of proprietary tags and edge cases; if you find a false positive or an unhandled tag, please report it!

---
**Version:** 1.1.0  
**Author:** kjgerhart