# TaskScheduler - Full Document (aggregated view)

This page previously held a single monolithic copy of every other wiki page. With the v4.0.7 refresh, the wiki is now maintained exclusively on the individual topic pages below. Keeping a duplicate long-form version in sync was producing drift: the same fact was stated in two places with different wording, and updates landed on one page but not the other.

There is no current single-file version of the documentation. The PDF in the `extras` folder of the repository is out of date: the offline documents were retired in May 2020.

---

## Overview

- [Home](https://github.com/arkhipenko/TaskScheduler/wiki/Home) - why cooperative multitasking, quick start, learning path, feature list, supported platforms, table of contents.
- [Changelog](https://github.com/arkhipenko/TaskScheduler/wiki/Changelog) - release notes from v1.0.0 through the current release.

## Tutorials

- [Tutorials](https://github.com/arkhipenko/TaskScheduler/wiki/Tutorials) - 12 common jobs solved first in the usual way and then with tasks. The sketches are in the `examples/Tutorials` folder of the repository.

## Guides

- [Writing cooperative callbacks](https://github.com/arkhipenko/TaskScheduler/wiki/Writing-cooperative-callbacks) - the rules for callbacks, with code for each rule.
- [Common mistakes](https://github.com/arkhipenko/TaskScheduler/wiki/Common-mistakes) - signs, causes and corrections.
- [TaskScheduler or an RTOS?](https://github.com/arkhipenko/TaskScheduler/wiki/TaskScheduler-or-an-RTOS) - cooperative and preemptive scheduling, how to select, how to use the two together.
- [Examples index](https://github.com/arkhipenko/TaskScheduler/wiki/Examples-index) - all example sketches of the library with their compile options.

## Concepts

- [Concept of Task and Cooperative Task Scheduling](https://github.com/arkhipenko/TaskScheduler/wiki/Concept-of-Task-and-Cooperative-Task-Scheduling) - what a Task is, what a Scheduler is, and task priority layers.
- [Compile options](https://github.com/arkhipenko/TaskScheduler/wiki/Compile-options) - the full list of `_TASK_*` compile-time options.
- [Implementation scenarios and ideas](https://github.com/arkhipenko/TaskScheduler/wiki/Implementation-scenarios-and-ideas) - eight worked scenarios (event-driven, FSM, multi-callback, ISR-driven, onEnable/onDisable, StatusRequest, LTS pointer, prioritization).
- [Creating TaskScheduler-friendly libraries](https://github.com/arkhipenko/TaskScheduler/wiki/Creating-TaskScheduler---friendly-libraries) - how to design non-blocking library APIs that compose cleanly with cooperative scheduling.
- [Using `_TASK_THREAD_SAFE` Compile Option](https://github.com/arkhipenko/TaskScheduler/wiki/Using-_TASK_THREAD_SAFE-Compile-Option) - the request-queue model for FreeRTOS / Zephyr / multi-core use, with a worked FreeRTOS queue example.

## API reference

- [API Documentation (index)](https://github.com/arkhipenko/TaskScheduler/wiki/API-Documentation) - one-page map of every public method.
- [Task API](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task) - construction, enable/disable, intervals, iterations, timeouts, StatusRequest hooks, IDs/control points, local task storage, scheduling options, self-destruct.
- [Scheduler API](https://github.com/arkhipenko/TaskScheduler/wiki/API-Task-Scheduler) - chain management, execute loop, enable/pause, priority, CPU-load monitoring, scheduler statistics, tickless (`getNextRun`), thread-safe (`requestAction`).
- [StatusRequest API](https://github.com/arkhipenko/TaskScheduler/wiki/API-Status-Request) - signaling, waiting, timeouts, the reserved `TASK_SR_*` status codes.

## External references

- Doxygen-generated reference: https://arkhipenko.github.io/ts - auto-generated from source comments; useful for a flat searchable view of every method with its full signature.
- Source of truth for compile-time constants and method signatures: [`src/TaskSchedulerDeclarations.h`](https://github.com/arkhipenko/TaskScheduler/blob/master/src/TaskSchedulerDeclarations.h) in the repository.

---

*If you arrived here from an older link, the content you want is on one of the topic pages above; every section that used to live in this file now has a dedicated home.*
