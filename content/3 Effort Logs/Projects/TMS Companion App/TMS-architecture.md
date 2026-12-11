---
title: TMS Architecture
date: 2026-12-09
tags:
  - tms
  - notion
  - android
  - architecture
---

# TMS Architecture

> A reusable map of the personal Task Management System (TMS): its Notion data model, Android companion, sync behavior, and operational boundaries. Snapshot recorded 2026-12-09. Update this note when a database property, filter, or app behavior changes.

## At a glance

Notion is the system of record. The Android app is a fast mobile interface for viewing today’s work and sphere habits, checking items off, and capturing a generic task due today. The app reads and writes the existing Notion databases directly over HTTPS; there is no separate server or database.

## Architecture

```mermaid
flowchart LR
    Person[User]
    subgraph Notion[Notion workspace — source of truth]
      Focus[Focus page / desktop planning]
      Things[(All Things)]
      Projects[(Projects)]
      Spheres[(Spheres of activity)]
      Focus --> Things
      Focus --> Projects
      Focus --> Spheres
      Things <-->|Project relation| Projects
      Things <-->|Sphere relation| Spheres
    end
    subgraph Phone[Android companion]
      UI[Jetpack Compose UI<br/>Today and Habits]
      Cache[(Private local JSON cache)]
      Sync[NotionApi HTTPS client]
      UI <--> Cache
      UI <--> Sync
    end
    Person --> UI
    Person --> Focus
    Sync <-->|Notion API| Things
    Sync <-->|access check / relation names| Projects
    Sync <-->|access check / relation names| Spheres
```
![[mermaid-diagram.png]]
### Responsibilities

- **Notion desktop:** plan and organize work, maintain projects/spheres, and handle the normal planning/reset process for `Done` and habit completion. The app does not reset checkboxes.
- **Android:** show a quick mobile view, update checkboxes, and create a simple same-day task. It does not replace the desktop planning workflow.
- **Notion API:** persists records and property changes. The Android app has no backend.
- **On-device cache:** holds only the current phone-local day’s Today and Habits results to make opening the app immediate. Notion remains authoritative.

## Notion data model

### All Things

Primary task/habit database. Main properties used by the app:

| Property | Type / role | Android use |
| --- | --- | --- |
| `Thing` | Title | Displayed task or habit name; Quick Add writes this |
| `Which Endeavor?` | Select: `Generic`, `Project Thing`, `Sphere Thing` | Routes Today items into sections; identifies sphere things |
| `Done` | Checkbox | Today completion state |
| `Due Date` | Date | Source date field; app queries the derived date below |
| `Final Due Date` | Formula | Today query matches this to the phone’s local date |
| `Priority Type` | Select: `Normal`, `Urgent` | Urgent tasks receive red emphasis |
| `Project` | Relation to Projects | Project label shown under Today items |
| `Spheres of activity` | Relation to Spheres | Sphere label shown in Today; used to group Habits |
| `Habit Done??` | Checkbox | Habit completion state |
| `Planned to` | Select: `Future Fortnight`, `Fortnight` | Habits query keeps `Fortnight` |
| `Spheres pinned?` | Rollup | Habits query requires a checked value |

Other properties and rollups exist, including `Project pinned?`, `Area of Project`, `Area of Sphere`, `Project Done/Archived?`, `Sphere retired?`, `This Thing Set?`, and `Type of Thing`. The current Android app does not use all of them.

### Projects

- `Name` is the title.
- `Pinned` is the pin checkbox.
- `Area of Project` classifies the project.
- `All things` relates back to All Things.
- Additional rollups support desktop progress/count views.

### Spheres of activity

- `Name` is the title.
- `Pin??` is the pin checkbox; All Things exposes the related state as `Spheres pinned?`.
- `Area of Sphere` classifies the sphere.
- `Sphere retired?` marks retired spheres.
- `✅ All Things` relates back to All Things.
- Additional rollups support desktop progress/count views.

## Android app behavior

### Today tab

1. Query All Things where `Final Due Date` equals the phone’s current local date.
2. Include both open and completed items. The completed items are needed for the progress count and collapsible completed list.
3. Group open items by `Which Endeavor?`: Generic, Project Thing, and Sphere Thing.
4. Show project/sphere relation labels, urgent styling, and a completion progress bar.
5. Put completed items in a collapsible section at the bottom.

The Android Today query intentionally does **not** copy every filter from the desktop Notion **My Day** view. The saved desktop view filters `Done=false`, date equals today, and uses an advanced OR filter involving pinned Project, pinned Sphere, Generic, or Urgent, grouped by `Which Endeavor?`. The app instead includes all items due today regardless of Done and does not apply that pinned/urgent/Generic OR filter. So the two views can show different items by design.

### Habits tab

Habits are queried from All Things where all of these conditions apply:

- `Which Endeavor?` is `Sphere Thing`
- `Spheres pinned?` has a checked value
- `Planned to` is `Fortnight`
- `Habit Done??` is false

Results are grouped by related Sphere name. The app hides the extra sphere label on each row because the sphere is already shown as the group heading. Checking a habit sets `Habit Done??`; it does not create history, streaks, or an automatic reset.

### Quick Add

Quick Add creates a new All Things page with:

- `Thing` = entered title
- `Done` = false
- `Which Endeavor?` = `Generic`
- `Due Date` = today on the phone

It does not assign a Project or Sphere. The app refreshes after creation so the new task appears in Today.

## Sync and local responsiveness

- On resume/open, an existing same-day cache is displayed immediately; a refresh runs in the background.
- A manual Refresh control is also available.
- A single background executor performs API work; UI state updates return to the main thread.
- Checking a task or habit changes the UI immediately (optimistic update), then sends a Notion PATCH request. The row is disabled while its write is pending.
- If a write fails, the app restores the previous checkbox state and shows an error.
- Successful checkbox writes do not force a full list reload. A later foreground or manual refresh reconciles the view with Notion.
- Cache entries are keyed by local date. After midnight, yesterday’s cache is not shown as today’s list.
- Disconnecting clears cached task data.

This means that a list can briefly reflect a local optimistic change while Notion is processing it. If another device changes the same record at the same time, a later refresh resolves the display from Notion.

## Connection and security

- The app calls Notion’s REST API directly over HTTPS; API version header currently `2026-03-11`.
- Connection verification checks access to All Things, Projects, and Spheres of activity.
- The user enters the Notion internal integration token inside the Android app. Do not put the token in this note, source files, screenshots, chat, or version control.
- The token is encrypted with Android Keystore AES/GCM and stored in private app preferences. The app disables Android backup (`allowBackup=false`).
- The integration needs access to all three databases and capabilities to read, update, and insert content.
- Disconnect removes the saved token/key and clears the local task cache.

## Project and key files

Project: `work/TmsCompanion`

- `app/src/main/java/com/example/tmscompanion/MainActivity.kt` — Compose screens, app state, background refresh, optimistic checkbox behavior, progress and completed section.
- `app/src/main/java/com/example/tmscompanion/NotionApi.kt` — Notion queries, pagination, relation-name lookup, checkbox PATCHes, Quick Add, and API error mapping.
- `app/src/main/java/com/example/tmscompanion/NotionTokenStore.kt` — encrypted token storage using Android Keystore.
- `app/src/main/java/com/example/tmscompanion/NotionCacheStore.kt` — private same-day JSON cache.
- `app/src/main/AndroidManifest.xml` — Internet permission and app settings.
- `app/build.gradle.kts` — Android and Compose build configuration.
- `README.md` — project setup notes.

Recorded build configuration: Kotlin + Jetpack Compose; application ID `com.example.tmscompanion`; min SDK 26, compile/target SDK 37; version `0.1` (version code 1). The current implementation uses Compose BOM `2026.09.00`, Activity Compose `1.13.0`, Material 3, and Notion API version `2026-03-11`. These versions can change as the project is updated.

## Troubleshooting map

| Symptom | Likely checks |
| --- | --- |
| Connection fails with 401 | Re-enter the integration token in the app; confirm it is current. Never share it in chat. |
| Connection fails with 403 | Share all three databases with the integration and confirm read, update, and insert access. |
| Connection fails with 404 | Check the database references/IDs and that each database is shared with the integration. |
| App opens with an empty list | Check the active date, `Final Due Date`, filters above, network, and whether the same-day cache exists. A previous day’s cache is intentionally ignored. |
| A task is absent on Android but visible in desktop My Day | Compare `Final Due Date` with phone-local today and remember Android does not apply the desktop view’s pinned/urgent/Generic OR filter. |
| Completed task is absent | Confirm `Done` is true and its `Final Due Date` is still today; the completed section only includes today-query results. |
| Habit is absent | Check all four Habits filters, especially pinned Sphere and `Planned to = Fortnight`; checked habits are excluded. |
| Checkbox appears to revert | Read the in-app error, verify network/integration update access, then refresh to compare with Notion. |
| Related project/sphere label is missing | Check the relation is populated and the related database is shared. The client resolves the first relation entry for display. |
| Quick Add does not appear | Confirm connection, then check that a new All Things record was created with today’s `Due Date`; refresh and inspect the formula result. |
| Too many results or slow query | Notion queries are paginated in batches of 100; Notion’s query API has a 10,000-result cap. Review database size and filters. |

## Notion reference links

- [Focus page](https://app.notion.com/p/b9251c2d17be4753ac88149740a438a6)
- [All Things](https://app.notion.com/p/7fa4438ee3fc422aa2de05cb365624bc?pvs=204) — data source ID `2e923eea-ce55-41b0-9b7e-30d8f2a9d661`
- [Projects](https://app.notion.com/p/49aadb2004234e7693a04aadf78ba832?pvs=204) — data source ID `78f45026-f237-400e-b7a5-f06ffbd8b200`
- [Spheres of activity](https://app.notion.com/p/80a84f67d4514ea1b46e60f9cf377350?pvs=204) — data source ID `d3c7ddea-a612-4119-b43b-017086c23666`

## Context to give a future assistant

Copy this section when asking for future TMS work:

> This is my personal Notion-based Task Management System. Notion is the source of truth; my Android companion is a Kotlin + Jetpack Compose app in `work/TmsCompanion` that calls the Notion API directly. It has two tabs: Today and Habits. Today queries All Things where `Final Due Date` is today on my phone, includes open and completed items, groups open items by Generic/Project Thing/Sphere Thing, and supports optimistic `Done` updates plus Quick Add of a Generic task due today. Habits filters All Things to Sphere Thing + pinned Sphere + `Planned to = Fortnight` + `Habit Done?? = false`, grouped by Sphere; checking a habit updates `Habit Done??`. The app uses a same-day local cache, refreshes in the background on resume, and rolls back a failed optimistic update. Desktop Notion handles planning and checkbox resets. There are no automatic resets, habit history/streaks, or third planning tab. The desktop My Day view has extra filters that the Android Today query does not use. See this architecture note for schema, security, file map, and troubleshooting. Do not ask me to paste my Notion token; it stays in the app.

---
*When troubleshooting, ask for the symptom, relevant database property values, app version, and a redacted error message. Never request or include the integration token.*

