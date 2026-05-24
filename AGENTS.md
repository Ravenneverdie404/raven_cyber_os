# AGENTS.md

## Cursor Cloud specific instructions

This repository (`raven_cyber_os`) is currently a bare-bones project with no source code, dependencies, or services. The README mentions "插件" (plugins), suggesting a plugin-oriented architecture is planned.

### Current state
- No build system, package manager, or dependency files exist.
- No services to start, no tests to run, no lint checks configured.
- The update script is a no-op (`true`) since there are no dependencies to install.

### When code is added
Once source code and dependency files are added to this repository, update the VM environment script (via `SetupVmEnvironment`) to install dependencies (e.g., `npm install`, `pip install -r requirements.txt`, etc.) and update this file with relevant build/test/run instructions.
