---
id: release-notes
title: Release Notes
sidebar_label: Release Notes
sidebar_position: 2
description: What's new, improved, and fixed in each version of Akabot Studio.
displayed_sidebar: studioSidebar
---

# Akabot Studio — Release Notes

## v3.3.0.0

Release date: Nov 30, 2026

**Studio**

New features

- Added **UI Explorer** for inspecting element trees and editing, validating, and highlighting selectors, including targets in Remote Desktop and Citrix sessions.
- Added Remote Runtime integration for indicating and automating Windows, Java, SAP, Internet Explorer, Chrome, and Edge applications in remote sessions. See [About Remote Runtime](./remote-runtime/overview.md).
- Added search to the **Variables** and **Arguments** panels.
- Added **Open File Location**, **Copy Path**, and **Open in Text Editor** with Find/Replace to Project Explorer; all project files are now shown by default.
- Added command-line installation with `/EXTMODE` and `/REMOTEEXT`, strict option validation, `/HELP`, deployment logs, and user, policy, or offline-policy browser extension modes.
- New projects use **NextCore 1.0.0** by default.

Improvements

- Universal Search now uses fuzzy matching, per-word highlighting, and smoother incremental results.
- VB IntelliSense now uses Roslyn.
- Large workflows open, copy, and paste more responsively.
- Toolbox ordering follows each package's XML configuration, and a package that fails to load is skipped with an error instead of crashing Studio.
- **Options > Extensions** now manages the Remote Desktop and Citrix client extensions and provides clearer status messages.
- Updated Akabot product naming, logos, icons, and native/managed version metadata.

Fixed

- A failed publish no longer crashes Studio or increments the project version.
- Invalid project names show the correct validation message.
- Missing or deleted main workflows, compatible `main`/`entryPoints` project settings, and **Set as Main Workflow** are handled safely.
- Debug errors and invoked-workflow errors now identify and report the activity that actually failed.
- Built libraries preserve `System.Type` values such as **Invoke Method > Target Type**.
- Studio prompts before closing when files have unsaved changes.
- License storage, backup, and diagnostic logging use consistent Windows profile paths.

**Agent**

- Added support for running on an already locked Windows 11 desktop when the session was locked before the Akabot service started, without an unnecessary unlock attempt.
- Fixed invoked-workflow errors so the activity that actually failed is reported.
- Standardized Windows profile folder resolution across Studio, Agent, Robot, and licensing components.
- Moved license backup outside the user profile and added licensing diagnostic logs.
- Updated Akabot branding, icons, service names, and localized resources.

## v3.2.7.1

**Studio**

- Added: **Error List** shows dependency resolution errors and library version conflicts.
- Added: a warning before publishing a package larger than the configured threshold (25 MB by default, configurable in **Options > Common**).
- Fixed: Studio crashed when publishing to Center failed. It now shows an error dialog.
- Fixed: publishing crashed when the project name was not a valid package ID, such as when it contained a full-width space, Japanese brackets, or a trailing period (`.`). Studio now explains how to rename the project and does not change the project version.
- Fixed: Package Manager could overwrite loaded assemblies when several packages were extracted at the same time.
- Fixed: the "The license machine code is invalid" error that occurred after WMIC was removed or disabled on Windows 11 when the license had been activated while WMIC was available. This fix applies to both per-user and machine licenses.

## v3.2.7.0

**Studio**

- Fixed: duplicate namespace imports created when a variable is added with the **Ctrl+K** shortcut.
- Fixed: workflows invoked from compiled libraries can receive required input arguments without being rejected by the direct-activity validation.
- Added: digital signing certificate to `.exe`, `.dll` and the installer files.
- Added: package `RCA.Activities.Excel.3.4.0.3` to ship with the installer.

## v3.2.6.0

**Debugger** — see [How to Use the Debugger](./user-guide/how-to-use-debugger.md)

- Added: step highlight coloured by phase — amber before an activity runs, green after it finishes (stepping only), red when it faults, darker amber on a breakpoint hit.
- Added: execution trail — finished activities are marked, a faulted activity shows a red ✕; a new loop iteration clears the trail of the previous one.
- Added: the debugger expands collapsed containers and opens Flowchart, State Machine and State Entry/Exit bodies so the paused activity is always on screen.
- Update: larger breakpoint glyph, with an arrow on the breakpoint that is currently hit.
- Update: **Step Into** stops at a container's first child; **Step Over** runs the whole activity and stops at its end (or fault).
- Update: the debugger always stops where an activity faults, handled or not, and **Locals** shows the exception there.
- Update: **Slow Step** switches to manual stepping on a breakpoint hit or a Step Into/Over; **Continue** resumes slow stepping.
- Fixed: breakpoints and steps being skipped on the second and later iterations of a loop, and in parallel branches.
- Fixed: a breakpoint firing a second time when its activity finished.
- Fixed: Studio freezing while debugging State Machine workflows; **Stop** stays responsive in endless internal loops.
- Fixed: workflow arguments missing from **Locals** and **Watches**.
- Fixed: the invoked workflow being aborted when debugging a workflow compiled into a library; such workflows are now skipped by the debugger.
- Fixed: **Continue** being disabled at a fault stop until the designer was clicked.

**Universal Search**

- Update: searches all files in the project, opened or not.
- Added: filters `type:`, `file:`, `var:` and `arg:`, which can be combined with each other and with search text, and a **?** icon that shows the syntax on hover.

**Browser extension**

- Added: **Policy (Offline)** install mode for Chrome and Edge in **Options > Extension** — the extension package is staged on the machine and installed by policy without access to the browser store. Works only on machines joined to a domain or enrolled in MDM.
- Added: **Refresh** link in **Options > Extension**.
- Fixed: detection of the installed extension in **Options > Extension**.
- Update: policy checks use `DeveloperToolsAvailabilityAllowlist` / `DeveloperToolsAvailabilityBlocklist` instead of `DeveloperToolsAvailability`.

**Studio**

- Improved: faster project opening — workflows are loaded when they are needed.

**Installer**

- Added: `/EXTMODE` command-line parameter to choose how the browser extension is installed during unattended setup.
- Added: `RCA.Activities.Excel.3.4.0.2` and `RCA.Activities.Common.4.8.0.1` to the packages shipped with the installer.

## v3.2.5.0

**New features**

- [Project settings](./user-guide/project-settings.md) — edit the project name and description from the Project panel.

**Event Trigger**

- Added: **Desktop Trigger** button on the Studio **Home** tab to open the Event Trigger Manager.
- Added: browse for the executable in **Process** and **Window** triggers.
- Added: **Service** trigger lists the Windows services on the machine.
- Update: **Process** trigger checks that exactly one of **File Path** or **Process Name** is set; **Service** trigger accepts `*` and `?` wildcards in the service name.
- Added: **Email** trigger credentials stored in Windows Credential Manager (**Add** / **Remove**), and a check interval in seconds (30–86,400) or minutes (1–1,440).
- Added: the trigger action's argument dialog shows the variables that can be passed; add arguments with **New**, and update or delete them from the **⋯** button.
- Update: the trigger server is started and stopped by BotService according to the enabled triggers, and keeps running when the Event Trigger Manager is closed. The tray icon lists the active triggers.

**Library build** — see [Build Workflow to Library Package](./user-guide/build-workflow-to-library.md)

- Added: **Build Library** remembers its settings per project and applies them to the package.
- Added: set the **Library name** and see the resulting **Full library name** (package ID) as you type.
- Added: choose an **Icon** for the library's activities in the toolbox.
- Update: required arguments of the library workflows are marked as required on the generated activities.

**Studio**

- Improved: project name validation when creating a blank project; the error lists the invalid characters.
- Fixed: `PSObject` imports for variables created with shortcuts.

**Agent**

- Improved: workflow parameters show a loading state while they are read.
- Improved: long project names wrap instead of being cut off.
- Added: a clear error when BotService cannot start because the saved machine name does not match this computer.

**Browser extension**

- Update: Commander no longer writes duplicate registry keys.

**Installer**

- Added: `RCA.Activities.Common.4.9.0.1` to the packages shipped with the installer.

## v3.2.4.0

**Studio**

- Fixed: compiled libraries using the Invoke Workflow File activity.
- Fixed: debugger startup logging for required arguments.
- Added: Core 3.6.0 as the default package when creating a new project.

## v3.2.3.1

- Fixed: license not found error by including username in requests for Windows 10/11.

## v3.2.3.0

**License Module**

- Added: per-user Studio and Agent license file on Windows 10/11.
- Update: Changed all license file operations to UTF-8.
- Update: License and settings writes are now flushed to physical storage to reduce corruption risk.
- Fixed: Invalid or placeholder settings keys now fall back to a valid key from the `.lic` file.
- Fixed: License settings are saved only after activation succeeds.
- Fixed: The licensing wizard remains usable after detecting corrupted settings, allowing users to enter new information and replace the file.

## v3.2.2.0

**Studio**

- Added support for the new Return activity in the workflow runner, debugger, visual tracking and breakpoint handling, so a workflow file can end early and still surface its output arguments.
- Fixed the Package Manager showing details for the wrong package version: the details panel now follows the version drop-down, version comparison is normalized, and the release date falls back to the on-disk copy for feeds without publish metadata (local folders, unlisted versions).
- Fixed C# expression editor completions for generic types; variable scopes are now typed with real CLR types, generic type names are rendered correctly, and identifiers are escaped.
- Fixed silent failures when starting a workflow run: the error is now written to the output pane and log file with message and stack trace, and the job is completed with the failure instead of being swallowed.

**Agent**

- Update the Agent to a redesigned UI, including input-argument configuration, Task History, and a job Detail tab.
- Added the argument type to the argument configuration view.
- Added validation when a string value is assigned to an integer argument, and a 4000-character limit for string values in the configuration tab.
- Added checks for `IsRequired` and default values when configuring arguments.

**Executor**

- Added a dedicated `ERROR_MISSING_REQUIRED_ARGUMENT` return code: an agent-triggered run now fails fast when a required input argument has neither a supplied value nor a default, instead of starting the workflow.
- Added Return activity support to the console executor.

**Installer**

- Added `RCA.Activities.Core.3.5.0`, `RCA.Activities.Excel.3.3.0` and `RCA.Activities.Common.4.8.0` to the packages shipped with the installer.

## v3.2.1.0

- Added: package `Core 3.4.1` to installer.
- Added: browser extension v3.0.5 CRX files for browser (Chrome, Edge).
- Update: changed default Core version to 3.4.1 when create new project.
- Fixed: Install browser (Chrome, Edge) extension in policy mode.
- Fixed: duplicate references error when using Studio to compile workflow to a shared library.
- Fixed: missing appender for log4net in Native Host.

## v3.2.0.0

**1. Studio Highlights**

| Feature | Description |
|---|---|
| **Security:** | Fixed vulnerability across the entire platform. |
| **C# expression language** | Projects can now use C# expressions in addition to VB, with a Roslyn-powered editor, IntelliSense, and auto-`using` resolution. |
| **Enhanced Debugger** | Breakpoints, Watches panel, local-value editing, step execution, and an execution-trail marker. |
| **AkaNinja pane** | In-Studio AI assistant for asking questions and generating expression code, with slash (`/`) and `@` context commands, now powered by **AI Hub**. |
| **Recorder for Web/Window app** | New recorder for capturing UI interactions directly into a workflow. |
| **Workflow Analyzer** | Static analysis of workflows against configurable rules, available in Studio, as a CLI, and via a client. |
| **`project.v1.json` format** | New project descriptor with guided migration from the legacy `project.json`. |

**C# Expression Support & Roslyn Editor**
- Added **C# as a project expression language** alongside VB, selectable via radio buttons in the new-project wizard.
- Added a **code IntelliSense workspace** and **auto-detection / insertion of `using` namespaces** for unknown data types.

**VB Expression Editor**
- Overload grouping, quote pairing, and literal-aware suggestions.
- Member suggestions on literal/compound receivers with improved quote and selection handling.
- Stopped space from committing a suggestion.

**Enhanced Debugger**
- **Breakpoints** that persist across project open/close, with a dedicated Breakpoints panel and identity-based breakpoint tracking.
- **Watches panel** with expandable value models, local-value edit dialog, and Watch expressions evaluated by the real VB/C# compiler.
- **Execution-trail marker** aligned to the title bar; stepping-highlight and step-over pause-position fixes.
- Debugger restricted to **VB projects only**; debug buttons are disabled on C# projects with an explanatory tooltip.

**AkaNinja Assistant**
- New **AkaNinja pane** for chat-style assistance and **AI-generated expression code**.
- **Slash commands** (`/workflow`, `/log`) and **`@` context commands** to pull context from a specific XAML file and its scope, with helper text and prompt guidance.
- C# language support for AkaNinja and generated expressions.

**Project Format & Migration**
- Support for **`project.v1.json`** alongside legacy `project.json`, including opening projects via either file.
- **Confirm-before-migrate** dialog when upgrading a legacy `project.json`, with silent-by-default option controls and a themed, resourced, fixed-size dialog.
- Upgrade package `Dirkster.MRULib` to 1.30 to fix a license-unknown issue.

**UI/UX**
- Recent-project and status-bar **VB/C# language badges**.
- Selector-dialog detection optimized to reduce load time.
- Help menu points to the new akaBot docs; documentation links are language-specific.

**Workflow Analyzer**

- **Workflow Analyzer feature** with a configurable rule set; analysis scope changed from global to **per-project**.
- **Navigate to the offending activity/workflow** by double-clicking an analysis result.

**Recorder**

- Web/app recording engine with **counter actions** and **"navigate to"** support.
- Root-selector trimming and dependency-project handling in exported results.
- Fixes: navigation mapper, image-search step compatibility, and Unicode variable names returned by *Get Text*.
- Recorder version aligned to Common ≥ 4.7.0.

**2. akaBot Agent**

- **Agent**: tray-menu "About" update; fixes for missing language designer code.
- **Bot Executor**: prefers `project.v1.json`, falling back to legacy `project.json`.
- Target frameworks standardized to **net472**.
- **Auto Logon module**: Improved discovery of the **LogonUI** candidate windows.

**3. Event Trigger Manager**

- Language-aware combobox that updates when the UI language changes.
- Removed unused resources and enhanced the UI with icons; added event-trigger translations.

**4. Licensing and Named-pipe**

- Obtain machine UUID via **PowerShell** when WMIC is disabled/deprecated, with a fix for `IsWmicAvailable` when WMIC returns an invalid format.
- Replaced hard-coded `C:\WINDOWS` with `%SystemRoot%` for non-C: Windows installs.
- Improved named-pipe connection-pool management for stability.

**5. Setup Installer**

- **Support multi-languages:** English, Japanese, Chinese
- **Removed packages:** Common.1.0.0, Common.2.0.0.5, Common.2.0.0.6, FormBuilder.2.1.1.1, OCR.2.1.0.1, OCR.2.1.0, PDF.2.1.0, PDF.2.1.1, PDF.2.1.2

- **Added packages:** Aka.RPA.Extras.Taxonomy.3.2.0.1, ActiveDirectory.3.2.0, AIServices.1.1.0, AIServices.3.2.0, AppConnect.Salesforce.1.0.0.1, AppConnect.Salesforce.3.2.0, Box.1.0.0.1, Box.3.2.0, Browser.2.3.0.1, Browser.3.2.0.5, Browser.3.3.0, Catia.3.2.0, Common.2.0.0.9, Common.3.0.1.1, Common.3.0.1, Common.3.1.0.1, Common.4.2.0, Common.4.6.0.1, Common.4.7.0, ComputerVision.1.1.0.5, ComputerVision.3.2.0, Core.3.0.0.1, Core.3.0.0.2, Core.3.3.0, Core.3.4.0, DataService.1.0.1.1, DataService.1.0.1, DataService.3.2.0, Excel.3.2.0, FormBuilder.3.3.0, FTP.3.2.0, GoogleCloud.1.0.0.2, GoogleCloud.3.2.0, GSuite.2.2.1.1, GSuite.3.2.1, GSuite.3.3.0, IDP.1.0.0.1, IDP.3.2.0, IE.3.2.0, Java.2.3.0.1, Java.2.3.0.4, Java.3.4.0, Mail.3.2.0, NativeBrowser.5.0.0.5, NativeBrowser.6.0.0.4, NativeBrowser.6.2.0, OCR.2.1.0.2, OCR.3.2.0, Office365.1.0.1.1, Office365.3.2.0, PCOMM.3.2.0, PDF.2.1.2.1, PDF.3.2.0, Python.3.2.0, Salesforce.1.0.0.1, Salesforce.3.2.0, Windows.3.2.0, Word.3.2.1, Word.3.3.0

---
## v3.0.0.0

> NOTE: THIS IS BETA VERSION. PLEASE USE AT YOUR OWN RISK!

**Changes**
* Upgrade platform to .NET Framework 4.7.2
* Update: changed installer from msi to exe file format
* Changed: platform dependency to Newtonsoft.Json 13.0.2
* Changed: algorithm to encrypt sensitive information in settings.json file to AES-256
* Changed: when create new workflow project in Studio, the default version of packages will be Core 3.3.0, Excel 3.1.1.2, Common 4.2.0
* Added: option to remove unused screenshot images and log files before publish package to Center
* Changed: Windows SDK version to 10.0.19041.0
* Added: show user confirmation dialog before install browser extension

**Backward compatible activity**

**These packages will compatible and can be run with older platform version.**

* AIServices 3.1.0.0
* Box 3.0.0.0
* CVLocalServer 3.1.1.8
* Common 4.2.0.0
* IDP 3.0.0.0
* IE 3.1.2.4
* AppConnect.Salesforce 3.0.0.0
* Java 3.3.0.3
* NativeBrowser 6.0.0.4
* OCRLocalServer 3.1.1.7
* OCR 3.1.0.1
* PDF 3.1.2.0
* Salesforce 3.0.0.0
* Browser 3.2.0.5
* Windows 3.1.2.1

**These packages will not depends on platform from this version.**
* ActiveDirectory 3.1.0.0
* Catia 3.1.0.0
* Excel 3.1.1.2
* FTP 3.1.0.3
* FormBuilder 3.1.1.2
* GSuite 3.2.1.0
* GoogleCloud 3.0.0.1
* Mail 3.1.2.0
* Office365 3.0.1.0
* PCOMM 3.1.0.0
* Python 3.1.0.5
* Word 3.2.1.0

---
## v2.2.0.14

* Update: licensing module to get UUID by PowerShell (in case MWIC disabled or deprecated)

---
## v2.2.0.13

* Added: support bypass SecureLockLostModeText screen for AutoLogonTool
* Added: logging browser and app version at startup for NativeHost
* Added: logging app version at startup for AutoLogonTool

---
## v2.2.0.12

* Added: CRX files for Chrome and Edge extension v3.0.5
* Added: Common v3.3.0 and v4.6.0 packages
* Added: registry scripts to enable, disable Chrome/Edge developer tools to allow to run extension policy mode
* Added: [NativeHost] watchdog to monitor if parent process has exited with safer mechanism
* Update: [NamedPipeWrapper] improve error handling and connection management in NamedPipeClient and NamedPipeConnection
* Update: [Studio] change default Common package version to 3.3.0
* Fixed: [NativeHost]send message via stdout on a worker thread so a browser shutting down cannot hang the extension thread forever.
* Fixed: [NamedPipeWrapper.dll] named pipe server to not allow adding connections while disposing
* Fixed: [Agent] log4net logging format

---
## v2.2.0.11

**New features**

* Common v4.4.0 package included in the installer.
* log4net as the logging engine with 7-day backup.

**Bug fixes**

* Race condition causing multiple script loads in Browser Extension v3.0.5.
* Race condition when sending and receiving messages in Native Host.

---
## v2.2.0.10

* [Updated] Windows SDK upgraded to version 10.0.19041.0.
* [Updated] C++ platform toolset upgraded to v142.
* [Updated] Event Trigger disabled by default.

To enable Event Trigger, set AutoStartEventTrigger=True in the file: C:\\Program Files\\FPT Software\\akaBot Platform\\BotService.exe.config

---
## v2.2.0.9

* Added: install Firefox extension from Studio Options screen
* Added: Firefox xpi files to installation folder

---
## v2.2.0.8b

* Fixed: wrong Microsoft Edge extension id and registry value

---
## v2.2.0.8a

* Fixed: deserialize JSON string value before encode to make it compatible with platform version &lt;= 2.2.0.7

---
## v2.2.0.8

* Added: gitlab nuget repository server to Studio configuration
* Added: build CSharp code files to dll and load into Studio/Executor
* Fixed: issues when build project to shared library
* Update: encode input arguments to base64 format before pass to bot executor to prevent parse JSON error
* Fixed: do not pause BotExecutor process if graceful exited (to prevent bot hang forever)
* Added: activity package to integrate with OpenAI, Gemini, Anthropic service providers
* Added: Start/Stop/Get Task, Repeat number of time, Pick, Pick Branch activities to Core v2.3.0 package
* Added: Studio management page that allows users to install, uninstall Chrome & Edge extensions
* Fixed: browser auto-detect not works correctly when settings changed in Agent UI

---
## v2.2.0.7c

**Studio & Agent**

* [Added] Ability to automatically create a new RDP connection when running tasks.
* [Updated] Session elevation handling and privilege inheritance.
* [Updated] Improved unlock/session handling for Console vs RDP modes.
* [Fixed] RDP session switching, AutoLogon edge cases, and Windows 10/11 connection issues.

**Browser Extension MV3**

* [Updated] Version upgrade → 3.0.3.
* [Improved] Better highlight visibility by increasing z-index.
* [Updated] Console log control for performance improvement.
* [Removed] Unused permissions/methods and removed tab auto-reload.

**Common (v2.1.0.0 → v2.1.0.1)**

* [Added] New Common activity package.
* [Added] Improved selector generation and inspection logic across UIA, MSAA, Browser, and Java.
* [Added] Meaningful error handling, validation improvements & partial selector support.
* [Added] Extended multi-framework selector support including idx matching logic.
* [Added] UI/UX improvements to activity toolbox ordering.
* [Updated] Attach Browser/Window logic, default framework selection, and activity classification.
* [Updated] Cancel token support for multiple element interaction operations.
* [Fixed] Window/Browser focus, Close Window logic, tab detection, screenshot behavior, inspector highlight issues, and multiple selector edge cases.
* [Fixed] Process attach issues; Remove unused dependencies.

**Browser (v2.2.0.4 → v2.2.0.5)**

* [Added] ScrollElementToView support (vertical + horizontal).
* [Added] WaitPageLoadInteractive activity.
* [Fixed] WaitPageLoadComplete hanging issue.
* [Updated] Page readiness logic (interactive/completed states).

**Excel (v2.1.1.2)**

* [Added] LookupRange activity.
* [Fixed] Lookup behavior on merged cell scenarios.

---
## v2.2.0.5

**akaBot Studio**

* [Added] Workflow-to-DLL conversion support.
* [Updated] New project template structure: removed Windows & NativeBrowser dependencies, added Common dependencies.
* [Updated] Licensing and EventTrigger library upgrade (BouncyCastle 1.8.1 → 1.8.9).
* [Updated] Runtime configuration updated for BouncyCastle compatibility.
* [Fixed] Package resolution issues.
* [Fixed] PATH environment variable not updated when resolving packages.
* [Fixed] Crash on publishing projects without description.

**Common Activity**

* [Added] Argument support for InjectJsScript activity.
* [Fixed] Browser interaction issues.
* [Updated] Script content encoding/decoding when exchanging via named pipes.

**Computer Vision Activity**

* [Fixed] Anchor/target detection issues.
* [Fixed] Various minor stability bugs.
* [Updated] Script content encoding/decoding via named pipes.

**Core Activity**

* [Added] New activities: MultipleAssign, StartProcess, InvokeProcess.
* [Added] BusinessRuleException support.
* [Added] Auto-increment support for numeric data types.
* [Fixed] MIME type handling for file upload (form-data).
* [Fixed] KeyModifiers compatibility in Workflow-to-DLL.
* [Fixed] In/Out variable handling for InvokeCode (C#).
* [Fixed] MaxLength validation logic.
* [Fixed] Default value validation for strings with MaxLength = -1.
* [Fixed] Asset assignment issues for OBJECT type.

**IE Activity**

* [Fixed] KeyModifiers compatibility for Workflow-to-DLL.

**Native Browser Activity**

* [Added] CursorPosition support (Hover, Click).
* [Added] Additional trace logs for diagnostics.
* [Updated] Native Host & Inspect library compatibility with NM 4.x.
* [Fixed] Firefox execution issue.
* [Fixed] Chrome duplicate native host process issue.
* [Fixed] Named pipe communication reliability and resource disposal.
* [Fixed] KeyModifiers compatibility in Workflow-to-DLL.

**Web (Browser) Activity**

* [Added] Argument property support for InjectJs.
* [Fixed] KeyModifiers compatibility for Workflow-to-DLL.

**New Packages Added**

* Box
* GC

**Browser Automation & Runtime Stability**

* [Updated] Auto-reconnect during user login while bot is running.
* [Fixed] Null reference issue when attaching browser.
* [Fixed] readyState exception in browser handling.
* [Fixed] Attach Browser performance slowdown.

**Java Automation**

* [Added] Fix for IndexInParent selector in element detection (Java automation).

**Licensing & Performance**

* [Improved] Faster license validation, eliminating long delay in specific environments.

**General Improvements**

* Workflow-to-DLL stability improvements
* Better cross-browser compatibility
* Enhanced Upload and HTTP processing
* More resilient named pipe communication
* Stronger logging and diagnostics

---
## v2.2.0.3

**New features**

* Support run Pip mode.
* Added activity package RCA.Activities.DataService.1.0.1.nupkg
* Added activity package RCA.Activities.GSuite.2.2.1.nupkg
* Added activity package RCA.Activities.Common.2.0.0.4.nupkg
* Added activity package RCA.Activities.SAP.2.1.0.1.nupkg
* Added activity package RCA.Activities.NativeBrowser.5.0.0.2.nupkg

**Bug fixes**

* Fix minor bugs RCA.Activities.Common.1.0.0.1.nupkg, RCA.Activities.Java.2.3.0.1.nupkg (Java x86 & SAP).
* Fix minor bugs on Load script for Native Browser package

---
## v2.2.0.2

**New features**

* Added Excel Set Range Format activity: This activity allows user to  format cells and ranges according to a specific format.
* Screen Status Check Activity: This activity helps you check the status of the device's screen while the agent is running. It allows you to determine if the screen is locked or not on that particular device.
* Automatic Screen Unlock Activity: This activity helps the user automatically unlock the screen if it is locked, preventing any disruptions to the agent's functionality.
* Some new VBA-related activities: These activities provide additional capabilities for working with VBA code within your automation workflows, empowering you to customize and automate Excel tasks using Visual Basic for Applications.
  * Insert VBA Activity: This activity allows you to insert new VBA code into a workbook or a specific module. It helps you extend the functionality of your Excel macros by adding custom VBA code.
  * Invoke VBA Activity: The Invoke VBA activity enables you to execute a specific VBA macro or function within your Excel workbook. It provides a way to call and run VBA code programmatically from your automation workflow.
  * Delete VBA Activity: This activity allows you to remove or delete VBA code from a workbook or a specific module. It helps you clean up unnecessary or outdated VBA code and streamline your Excel automation projects.
* Community license model: The Studio now has a community license model available. This is a free version of akaBot Studio available for individual users, small businesses, and learning purposes. It provides access to most of the features and capabilities of akaBot Studio.
* Add form builder activities.
* Add Event trigger activities.
* Support manifest v3 (NativeBrowser.5.0.0.nupkg).
* Splash screen for Studio
* MSAA option for Common package activities.
* Added Arguments, EdgeIEMode, EdgeExecutablePath properties in OpenBrowser(B) activity.
* Support automation app java 32 bit on akaBot Platform x64 (java32).

**Bug fixes**

* Activity Get File now has default values filled in for the "date from" and "date to" fields, preventing them from being empty.
* OCR - The issue with the "Activity Microsoft Azure OCR" has been resolved, and it can now be used without any errors.
* When using the "Terminate Process" activity on User A, it was also terminating the process on User B. The root cause was that the termination process was not checking the session ID of the current user, resulting in terminating all processes, including those of other users. To resolve this issue, we have fixed the code to differentiate the session ID. Now, when a user terminates a process, it will only terminate the processes belonging to that specific user
* The "Activity Export PDF Page as Image" is only functioning correctly for the first execution and throws an error on subsequent attempts - This error is no longer present.
* "Export PDF Page As Image" activity no longer opens the PDF file in the background after execution.
* Common activity: Can handle the action after Ctrl Z, the activity can reload the old image before such as (Activities): Click, AttachBrowser,...
* Unable to send SMTP email using the "Send SMTP Mail Message" activity -&gt; now able to successfully send.

**Updated**

* Optimize dependency load to increase the bot's startup speed.
* Specific error messages indicating the exact causes have been added when publishing the project.
* Activity take screenshot: default captures a full-screen image (if no selector is chosen).

---
## v2.2.0.1

**Bug fixes**

* Create Folder/Rename/New/NewFromTemplate file/folder name containing voiced characters.
* Expression Editor does not support clicking items from the suggestion list.
* The studio does not close the suggestion window when losing focus.
* Project explorer shows the wrong icon for the folder whose name has .xml, .txt, …
* Show error when project explorer creates or renames with a too-long full path.
* Variable/Argument in Selector property is not changed when Variable/Argument name is changed.
* Disable the Debug button while Studio is running.
* Button Start and Stop do not auto change status when ending workflow.
* Add a limit for Exception Details on [Runtime Execution Error] Dialog (10000 chars).

**Updated**

* Update Expression Editor to hide suggestion window and Tooltip when there is no result.
* Allow to create new Variable/Argument with Unicode characters and not allow Variable/Argument name to be the same as VB type when Ctrl+K, Ctrl+M, SelectorEditor.
* Import namespace/assembly RCA.Activities.Core into the default template.

---
## v2.0.5.5

**Bug fixes**

* Fatal is output even if Logging Level of Agent is OFF.

**Updated**

* License activation is possible before StartDate.

---
## v2.0.5.4

**New features**

* Added the modified date property to the condition filter of RCA.Activities.Core.GetFiles.

**Bug fixes**

* Fix the error message when the Agent does not start immediately after starting the PC.
* Change the Word application scope so that it does not close word files that are not specified as targets.
* You can change the type of type Activity by its properties.
* Save As ... doesn't work.
* Studio crashes when using Clipboard.
* Starting screen Recent does not switch correctly.
* The usage of GenerateDataTable Wizards in the Core category.

**Updated**

* Updated specification for Timeout MS property of Execute Query, Execute Non Query activity.
