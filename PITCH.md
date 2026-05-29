# 🛠️ Tasker XML Deep Validator - Community Pitch

### Subject: [Beta Testers Wanted] Tasker XML Deep Validator - Stop cryptic import fails & logic loops!

Hey everyone! 

I’ve been building **validator.py**, a Python-based deep linter and validator for Tasker `.prj.xml` files.

If you’ve ever manually edited a project or merged XMLs only to have Tasker reject the import with a cryptic message—or worse, imported it only to find infinite loops—this tool is for you.

**Advanced Checks Now Included:**
*   🔗 **Reference Integrity:** Validates all `Goto` labels and `Run Task` targets.
*   🔄 **Infinite Loop Detection:** Finds circular task calls and self-referencing `Goto` actions.
*   📏 **Bound Validation:** Ensures numeric `Goto` targets are within the actual action range of the task.
*   ⚡ **Performance Auditing:** Flags deeply nested task call chains (depth > 5) that might cause lag.
*   ⚡ **Performance Auditing:** Flags deeply nested task call chains (depth > 5) and **tasks with more than 30 actions**.
*   📂 **Storage Safety:** Identifies hardcoded file paths (Read/Write/Delete) that don't exist locally.
*   🏗️ **Structural Sanity:** Verifies `tids`/`pids` slots match the actual content.
*   🛡️ **Logic & Resiliency:** Checks for missing "Stop on Error" in AutoInput/Plugin actions.
*   🧹 **Namespace Enforcement:** Detects unused variables and enforces custom global prefixes (e.g., `%SIG_`).

**How you can help:**
I’ve tested this against my own setups, but Tasker XML is full of edge cases. I'm looking for users with large, complex projects to run their exports through the validator.

**Usage:**
1. Download `validator.py`.
2. Run: `python3 validator.py your_project.prj.xml --markdown report.md`
3. Check the summary table and see if it catches anything you didn't know was broken!

I'd love to hear about any false positives or specialized plugin tags I might have missed. Let me know what you think!

---
**Repository:** https://github.com/5310H/tasker_tools  
**Document Version:** 1.2.0
**Author:** 5310H
