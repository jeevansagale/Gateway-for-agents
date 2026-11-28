# Doom Scroll Kill — Android Digital-Wellbeing App

## Purpose

An Android app intended to help users manage time spent in selected apps through configurable usage limits and reminders.

## Recorded implementation context

- Android package: `com.example.doomscroller`
- Language / platform context: Kotlin and Android.
- User selects apps to monitor.
- Usage controls include reminder interval, usage cap, and penalty / cooldown behavior.
- Previously recorded default penalty: 5 minutes.
- UI direction: official Android UI patterns with a Bauhaus-inspired visual treatment.
- Engineering priorities: performance and battery efficiency.

## Product behavior recorded

The owner described a configurable flow around selected-app usage, reminders, caps, and a penalty. Exact semantics and current implementation must be checked in the project source before modifying it.

## Engineering concerns

- Android usage access permissions and lifecycle handling.
- Correct aggregation of selected-app usage.
- Reliable scheduling / reminders without excessive background work.
- Battery and performance impact.
- Clear permission explanation and graceful failure when access is revoked.
- Avoid making claims that Android can enforce behavior beyond the implemented APIs and permissions.

## Current status

A project exists in prior context. Current build state, UI completion, persistence behavior, tests, and package configuration must be rechecked.
