# ProcMon

Download latest version from Releases:       
https://github.com/prcmon/ProcMon/releases/tag/v4.01

## Introduction

ProcMon, also known as Process Monitor, is a Windows diagnostic utility for tracing operating-system activity at event level. It records file-system, Registry, process and thread, DLL and driver-load, and network activity, allowing an administrator to reconstruct what an application or service actually attempted to do before a visible failure occurred. Network events are collected through Event Tracing for Windows and expose endpoints and transfer sizes rather than packet payloads.

Each event is associated with execution context. Useful fields include process name, PID, TID, user account, session, operation, path, result, duration, command line, and operation-specific detail. File-system paths are shown in the context of the session that generated the operation, so a mapped drive such as `Z:` may refer to a remote share that exists only for that user session. Registry paths use abbreviated root names such as `HKLM`.

The main diagnostic value comes from correlating events rather than searching for isolated failures. A `NAME NOT FOUND` result can be part of normal probing, while a sequence of failed lookups followed by no successful alternative may indicate a missing dependency or configuration value. `ACCESS DENIED` can expose permission, integrity, or execution-context problems.

ProcMon also preserves process relationships, per-event thread stacks, and trace metadata. These capabilities make it possible to move from a high-level symptom to the responsible process, resource, operation, and, when symbols are available, the module or function that initiated the access.

## Capturing and Filtering Events

ProcMon begins collecting activity as soon as capture is enabled, so a controlled capture window is essential. Clear the current display, start capture with `Ctrl+E`, reproduce the issue once, and stop capture immediately afterward. `Ctrl+X` clears existing events, while autoscroll can keep the newest activity visible during short interactive tests.

Start filtering with the narrowest reliable execution identity, usually a process name or PID. If the application window is visible, the target tool can be dragged onto that window to create an include filter for its owning process. Filters may also use operation, path, result, user, session, or other event attributes. Filters for multiple values of the same attribute are combined as logical OR conditions, while different attribute types are combined as AND conditions. For example, two process-name include rules plus `Path begins with C:\ProgramData` show matching paths from either selected process.

Normal filtering is non-destructive: excluded events remain in the captured data and can reappear when filters change. This is preferable during exploratory troubleshooting. `Drop Filtered Events` changes that behavior by discarding excluded events during capture. It reduces trace size but removes the ability to recover activity that was filtered too aggressively.

Use highlighting when suspicious events should remain in context. A highlight rule for `ACCESS DENIED`, for example, makes permission failures easy to locate without hiding successful operations before and after them. Saved filters are useful for repeatable support procedures across multiple captures.

## Event Analysis and Process Correlation

The Event Properties dialog separates analysis into Event, Process, and Stack views. The Event view exposes the event sequence number, issuing thread, operation, result, timestamp, resource path when applicable, and expanded operation-specific details. The main `Detail` field is especially important because it contains parameters specific to the recorded operation and can clarify what the process attempted to access.

The Process view identifies the executable responsible for the event and provides execution context such as image path, PID, user account, architecture, and loaded images. This matters when an application delegates work to helper processes, installers, service hosts, or child utilities. The Process Tree reconstructs parent-child relationships for processes seen in the trace and can be used to follow execution from a launcher to the component that actually generated the failing operation.

The Stack view records the thread call stack at the time of an event. With symbols configured, raw addresses can be resolved into module and function names. This can distinguish an operation initiated by application code from one triggered by a runtime, driver, plug-in, or another loaded component.

Interpret result codes in sequence. Repeated `NAME NOT FOUND` events are not automatically faults; applications can probe multiple locations before succeeding. A stronger diagnostic signal is a failed operation that is not followed by a successful fallback. After identifying a candidate cause, reproduce the issue again after one controlled change and compare the resulting traces.

## Trace Summaries, Logging, and Automation

Large captures are easier to analyze with summary views before inspecting individual events. Process Summary provides a compact inventory of observed processes, including identifiers, image names, and command lines. File Summary and Registry Summary aggregate activity by path, showing event counts, operation types, and time spent performing I/O. Network Summary groups activity by destination, while Stack Summary groups repeated call stacks and can reveal code paths responsible for recurring operations. Unique Values and Count Occurrences are useful for quickly identifying frequently accessed paths, processes, or other attribute values.

For preservation, use native `PML` when the trace may need to be reopened in ProcMon because it retains captured event detail. `CSV` is better suited to tabular analysis, while `XML` supports structured parsing and automated processing. For long-running captures, a backing file can write events to disk instead of relying only on memory. History depth can also be constrained when only the most recent events are required.

ProcMon can be scripted for reproducible collection. A typical unattended workflow starts it minimized with a backing file, waits until capture is active, launches the workload, and then terminates ProcMon cleanly. Relevant options include `/BackingFile`, `/Minimized`, `/WaitForIdle`, `/Terminate`, `/NoConnect`, and `/AcceptEula`.

For example, a test harness can start ProcMon before launching an installer, wait for initialization, execute the installer, and then terminate ProcMon so outstanding events are committed. This produces consistent traces across repeated test runs.

## Boot and Performance Diagnostics

Some failures occur before an interactive ProcMon session can be started. Boot logging addresses this by enabling the ProcMon driver to capture activity from an early phase of system startup. The trace can include boot-start driver initialization and later operating-system activity until ProcMon processes the boot log. This is useful for startup failures, delayed service initialization, missing boot-time files, driver-loading problems, and configuration reads that occur before user logon. Network events collected through ETW are not part of boot logs, so network-dependent startup problems require separate analysis.

When examining a boot trace, begin with process and file-system activity around the affected component rather than searching the entire log. Advanced output can expose lower-level system operations that are normally hidden from the simplified view. File and Registry summaries can then identify paths with unusually high activity, while process relationships help determine which startup component initiated the work.

ProcMon can also generate profiling events for active threads. Profiling records thread CPU consumption and context-switch information between samples and can include thread stacks. This is useful when the problem is excessive CPU rather than failed I/O. Instead of filtering for an error result, identify the process or thread with recurring profiling activity and inspect repeated stacks to determine which code path consumes processor time.

When diagnosing performance issues, focus your boot traces and CPU profiles on the problem at hand. These tools can generate large volumes of data, so clearly define what you're investigating, limit the capture window, and apply summaries and filters to isolate relevant information before diving into individual events.
