# SHAFT_INTELLIJ (Archived)

> **Archived Repository Notice**
>
> This repository was extracted from [`ShaftHQ/SHAFT_ENGINE`](https://github.com/ShaftHQ/SHAFT_ENGINE) and **archived after `v10.4.20261211-final`**.
>
> It is **superseded** by:
> - **SHAFT agentic skills**
> - **`shaft-cli`**
> - **`shaft-mcp`**
> - **`copilot-intellij`**
>
> No further updates or releases will be published from this repository.

## Contents

- `shaft-intellij/` — SHAFT IntelliJ IDEA plugin Gradle project (with frozen `property-catalog.tsv`, `tool-index.json`, and `command-index.json` resources bundled for standalone builds).
- `tools/intellij-plugin-recording/` — IntelliJ plugin capture/recording tooling and runbook.
- `tools/intellij-e2e/` — IntelliJ plugin end-to-end harness utilities.

## Standalone Build & Verification

Requires JDK 25 for the Gradle daemon (plugin bytecode targets Java 17):

```bash
./shaft-intellij/gradlew -p shaft-intellij check buildPlugin
```
