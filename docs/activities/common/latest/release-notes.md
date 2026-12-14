---
id: release-notes
title: Release Notes
sidebar_label: Release Notes
sidebar_position: 2
description: What's new, improved, and fixed in each version of Common package.
displayed_sidebar: activitiesSidebar
---

# Release notes

## v5.0.1

Build date: Dec 11, 2026

**New features**

- Added **Output to** options to **Take Screenshot**: save to a file, return an image, or copy to the clipboard. File output supports overwriting, indexed names, or date-and-time suffixes, with a **Saved file path** output. Added **Delay before screenshot**. New activities default to Clipboard; existing workflows retain their image-output behavior until an output option is selected.
- Added **Mouse position** editing in **Selection Options** for **Click**, **Hover**, **Mouse Scroll**, and both source and destination targets of **Drag and Drop**. Choose the center or a corner, adjust horizontal and vertical offsets, and preview the point on the target. Mouse positioning requires **Input method: Default (hardware)**.

**Improvements and fixes**

- Improved indicated-target screenshots on activity cards to show surrounding application content, target and anchor highlights, and the configured mouse position.
- Improved selector validation and highlighting in **Selection Options**: matching boxes appear together, stale highlights are cleared, and target/anchor overlays return when re-indication is canceled.
- Fixed anchored UIA and MSAA targets using only the first strict-selector match, locally and through Remote Runtime. Fixed anchored Java targets missing matches in later panels.
- Improved compatible Java fuzzy selectors, including anchored targets, and reduced search delays when unrelated Java applications contain large tables.
- Fixed **Type Into** with **Simulate** on enabled, read-only, single-line Java fields to replace the value instead of appending. Date/time values are committed when the field supports it; failures on disabled fields now include a clearer diagnostic.
- Fixed **Use Application/Browser** ignoring **WindowResize** for browser windows.
- Fixed compatible desktop selectors inside **Use Application/Browser** failing to find Firefox download dialogs, and Firefox dialog selectors failing when accessibility roles change. Added a title-based fallback for download tabs left at `about:blank`.
- Fixed Shift combinations with arrow, Home, End, Page Up, Page Down, Insert, and Delete keys in **Send Hotkey**, **Keyboard Shortcuts**, and **Type Into**. Fixed the `win` key name to send the correct extended key code for Remote Desktop, Citrix, and other scan-code-based input handlers.

## v5.0.0

Build date: Nov 30, 2026

**New features**

- Added **Use Application/Browser**, **Navigate Browser**, **Get URL**, **Inject JavaScript**, **Check Element**, **Keyboard Shortcuts**, **Drag and Drop**, **Mouse Scroll**, **Text Exists**, **Key Press Trigger**, and **Element Scope**.
- Added native text, image, and OCR target activities, with Akabot, Tesseract, Windows, Google Cloud, and Microsoft Azure OCR engines.
- Added target-and-anchor automation with automatic anchors, fuzzy matching, selector variables/expressions, and compatible selectors for Windows, Java, SAP, and web applications.
- Added Remote Runtime support for indication and execution in Remote Desktop and Citrix sessions.

**Improvements and fixes**

- Redesigned Indicate and Selection Options with hover selection, pause, validation, anchor editing, UI Explorer integration, and multi-monitor/per-monitor DPI support.
- Improved Chromium, IE mode, Java, SAP, UIA, MSAA, Table Extraction, cross-origin iframe, and browser-recovery reliability.
- Fixed selector, scaling, click, type, wait, close, highlight, and browser-tab issues across local and remote targets.

## v4.9.2.0

Build date: Oct 18, 2026

- Added: **Select By Attribute** property in **Select Item** and **Select Multiple Items** (Chromium and IE) — options are matched by an attribute such as `value` or `data-id` instead of their text; exact match first, then wildcards (`*`, `?`).
- Added: **Ctrl + Space** in the selector editors lists the attributes not yet on the tag and inserts the one you choose; **Choose variable/argument** moved to the context menu.
- Added: **Policy (Offline)** extension mode support in the browser environment check.
- Update: the environment check uses `DeveloperToolsAvailabilityAllowlist` / `DeveloperToolsAvailabilityBlocklist`.
- Fixed: **Select Item** on IE now fails with an error when no option matches, like Chromium, instead of selecting nothing.
- Fixed: the `parentname` attribute was never matched in web selectors at runtime (Chromium and IE).

## v4.9.1.0

Build date: Oct 15, 2026

- Improved: **Open Browser** and **Attach Browser** find the browser faster.

## v4.9.0.1

Build date: Oct 14, 2026

**New features**

- **Browser environment check** — when **Indicate** cannot reach Chrome or Edge, Studio shows what is wrong with the browser, extension or native host, and fixes it where possible. Unattended robots only log the result.

## v4.9.0

Build date: Sep 28, 2026

**New features**

- **Check App State** — new activity that checks whether a UI element appears or disappears and runs the matching branch.

**Improvements & fixes**

- Added: table cell selectors `tableRow` / `tableCol` for Chromium and IE; a value of `*` matches any row or column.
- Added: custom HTML attributes in web selectors (e.g. `data-*`, `aria-*`, `ng-reflect-name`) are now matched (Chromium and IE).
- Improved: **Select Item** and **Select Multiple Items** support wildcards.
- Improved: IE browser lookup also finds hidden windows.
- Improved: Table Extraction error logging and UTF-8 output.
- Fixed: IE elements inside custom tags with `-` in the name (e.g. `my-control`) could not be found.
- Fixed: a second highlight rectangle left on screen when indicating IE pages.

## v4.8.0.1

Build date: Aug 25, 2026

- Fixed: property `Output Browser` of `Open Browser` and `Attach Browser` activities. Only dispose object when there is no output variable.

## v4.8.0

Build date: Aug 20, 2026

- Added Set Focus and Activate to the activity toolbox with icons, display names and tooltips.
- Added a `VisibilityCheck` property on Target with three options — None, Interactive (for Fuzzy Selector) and Fully visible.
- Update the browser inspector so it can indicate popup and child browser windows, and use `idx` to select which window to target.
- Fixed Attach Browser ignoring `TimeoutMS`: the activity now keeps retrying to locate the browser window and tab for the full timeout instead of failing immediately when it is not found on the first attempt.
- Fixed the overlay window shown when indicating a table for Table Extraction.
- Update flow validation in the Selection Options designer control.
- Fixed async activity completion after a cancellation request.

## v4.7.0.0

Build date: Jul 31, 2026

- Added: **Table Extraction** activity that can works with table in browser and desktop applications.
- Added: **Semantic Selector** (AI-based semantic targeting). It works as an alternative to strict/fuzzy/image selectors.
- Update: Dependency `Newtonsoft.Json` (net472) changed to 13.0.3.
- Fixed: `Indicator` now resets mouse state and stops inspectors correctly, preventing stale mouse/process info from carrying over between inspections.

> NOTE: Semantic Selector required to connect to LLM provider via AI Hub.

## v4.6.0.1

Build date: Jun 15, 2026

* Added: mechanism to retry open browser on a slow machine
* Added: browser name to log line when 'Preferences file not found' to let user understand well the context
* Update: bring target browser window to foreground in case of multiple browser windows
* Fixed: Close Tab activity to not throw exception if target tab is not exists

## v4.6.0

Build date: May 25, 2026

* Fixed: change dependency to Newtonsoft.Json 10.0.1 in net452
* Fixed: backward compatible with named pipe library in older platform version
* Fixed: extension script to find browser window
* Fixed: managing named pipe connection pool for better stability
* Fixed: logic that get descendant process to prevent stack overflow exception
* Fixed: Eager-loads ProcessName during collection so that downstream consumers iterating the returned list don't race on property access after the child has exited
* Fixed: Reused the same request id when retrying browser script execution. This allows the activity to accept the result of an earlier request if the NativeHost delays forwarding messages to the browser extension.
* Update: change logger.tag() to logger.log() to let Common package compatible with lower version of NativeHost/Platform.
* Update: log trace level

## v3.3.0
- Added: Kill Process activity
- Update: MSAA element to check overlap when checking visible
- Update: UIA, SAP element find table element by row /colum
- Update: UIA FindAll algorithm
- Fixed: IE element not extracting data properly.
- Fixed: Restoring minimized windows causing target window to be resized.
- Fixed: Show Window not retaining Window Size and position.
- Fixed: Timeout not working for OpenApplication, AttachWindow, CloseWindow.

## v3.2.0

- Added: support create and choose variable in Selection Options dialog
- Fixed: Attach Browser delay in getting Edge Selector

## v3.1.0.1

- Added: support native Internet Explorer selector and matching engine
- Updated: improve matching element performance for UIAutomation technology.
- Update: attach window inspector to allow select small window on top of larger browser window.
- Update: task async code activity to always set output result
- Update: activity ElementExists to not throw exception if element is not found
- Update: activity WaitElementVanish to return bool result if ContinueOnError was set to true
- Fixed: IsVisible method in case WPF app that a Button can contains a TextBlock inside
- Fixed: IsExistsAsync method still wait until timed out event if the target tab is closed

## v3.0.1.1

- Fixed: activity WaitElementVanish in case browser tab closed, reloaded, navigated to new url
- Fixed: return from wait element vanish interval when condition matched

## v3.0.1.0

- Fixed: change RefreshJvms method to synchronously to fix issue cannot validate Java element at first time
- Update: check null or empty exception list before use to prevent unwanted exception
- Added: implement WaitElementVanish activity
- Removed: Xceed.Wpf.Toolkit package from Common project
- Removed: selector window and dependency packages from Common project
- Added: a delay after bring window to foreground for all elements
- Fixed: refresh Java accessible node before getting properties value (In case restored window)
- Update: use new selector builder algorithm for Java apps
- Update: file structure and namespace for Java models, extensions and utils class
- Fixed: java inspector does not highlight element at first time inspect
- Update: do not start browser inspector when changed UI framework. Just start/stop it when mouse enter, leave browser area.
- Fixed: make sure window Width, Height is always >= 0
- Added: allow to inspect java app that has process name different than java.exe
- Update: logic to find target browser and then NativeHost process to throw the meaningful error message
- Fixed: cannot get Chrome, Edge window state. Because it has Pane only
- Update: return null and write a warning log when parent selector is null
- Removed: code logic V1 of selector generator and search engine for MSAA, UIA
- Added: comment to constructor methods
- Added: MSAA role enumeration and related utilities
- Update: use index to handle accessibility role (to not depdends on OS language culture)
- Fixed: do not set focus element when bring to foreground to prevent some app UI changes unexpectedly
- Fixed: check item exists before get element by key
- Update: rename methods and variables
- Fixed: sonar code smell suggestions
- Fixed: MSAA not Finding Element from Selector.
- Fixed: WinElement not finding Context menus.
- Fixed: Validating Strict Selector using MSAA instead of UIA.
- Fixed: Attach Window not working with Pane control type.
- Fixed: Msaa Finding extra windows.
- Update: GetAttributeValue method to priority to get element attribute name. If not exists, get document attribute name
- Update: Get Text activity to handle case get text content from many input types, table, select one, select multiple
- Fixed: null result when get native web element attribute
- Fixed: method SafeGetAttribute to not throw exception if attribute name is not found
- Added: trace log when exception
- Update: GetText method to get text value from some kind of UIA controls.
- Update: GetRoleText and GetStateText win32 apis to support unicode (Japanese)
- Fixed: Can't generate selector for popup/menu because it be vanished after inspect
- Fixed: UIA found multi elements by strict selector
- Fixed: could not attach to process (explorer) in case there is already exists a running instance of the application.
- Added: workaround to find target element that was overlayed by a container element when inspecting using UIA.
- Removed: unused dependency packages (RestSharp, log4net)
- Fixed: typo '20203' in nuspec file
- Fixed: do not check file exists before start process. Let Windows find it in %PATH% and working directory.
- Update: FindAllImplV2 and [Add] FindElementByIdx apply for MSAA when find element from selector
- Fixed: wrong browser name when indicate/validate google page in Edge browser
- Update: Change algorithm find element with idx selector from DFS to BFS for matching with algorithm generate selector
- Fixed: Not found Dialog of IE mode because root node is Panel (not window)
- Added: Implement new algorithm to generate selector for UIA, MSAA, Java
- Fixed: not show web inspector with element index >999999999.
- Encode and decode js scripts content when passing via named pipe

## v2.0.0.7

- Added: Arguments support for InjectJsScript Activity.
- Various Bug fixings and Improvements for interaction with Browser.

## v1.0.0.0

- Added: new activities.
    - Attach Browser
    - Close Browser
    - Close Tab
    - Extract Structured Data
    - Go Back
    - Go Forward
    - Inject Javascript
    - Navigate To
    - Open Browser
    - Refresh
    - Set Web Attribute
    - Wait Page Load Complete
    - Wait Page Url
    - Wait Web Attribute
    - Wait Web Title

## **How to install activity?**

**1. Download package manually**

- Click [here](https://ws3.akabot.com/s/GDKJf2eUpNfGjHe) to download activity file.

- Put the \*.nupkg file to folder: **C:\ProgramData\akaBot\Packages\\**

- In **Studio > Package Manager**, search and install this activity from the list.

**2. Use Studio Package Manager**

- In **Studio > Package Manager > Settings > User package sources,** add this repository: https://gitlab.com/api/v4/projects/75840319/packages/nuget/index.json

- Search and install this activity from the list.
