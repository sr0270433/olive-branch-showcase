<p align="center"><img src="images/icon.png" width="96" alt="Olive Branch icon: an olive sprig"></p>

# Olive Branch

An iPhone app that lets two parents track a newborn's day together, with live timers on both lock screens.

![Alex starts, pauses, switches and finishes a feed on one phone, and the timer follows along on Sam's locked phone](images/demo.gif)

*The pictures on this page are drawn from the app's own layout, colors and text. All names and data are made up.*

**The source code is private. It's available to employers on request.**

## Why I built it

The other baby tracker apps we tried offer much the same features. My main concern was that when one parent started a timer, the other couldn't see it live on their lock screen. That was hidden behind a paywall, with a monthly or yearly fee.

**No subscriptions, no ads, no fluff.** My app is straight to the point.

## What it does

With a newborn, two tired people need the same answers: when was the last feed, which side is next, and is the baby asleep? Olive Branch keeps one shared log that either parent can update with one hand.

- **Tracks the whole day:** nursing by side, bottles, sleep, pumping, diapers, vitamin D and baths.
- **Puts timers on the lock screen:** pause a feed or switch sides without unlocking the phone.
- **Shares timers live:** start a timer on one phone and it appears on the other parent's lock screen, even if the app is closed there.
- **Remembers the next side:** the Nurse button suggests the side to start on, based on where the last feed ended.
- **Sums up each day:** totals and a 24-hour timeline, with every entry editable.

It also adds a "since last feed" widget, Control Center buttons, and a "Smart feed" control for the iPhone's Action Button.

## Screens

| | |
|---|---|
| ![Lock screen with a running nursing timer](images/lock.png) | ![Today screen with a sleep timer, quick-log buttons and time since the last feed](images/today.png) |
| **Lock screen.** Pause and Switch work without unlocking. Stop asks for Face ID or the passcode first. | **Today.** The running timer, the time since the last feed and diaper, and one-tap logging. |
| ![Summary screen with daily totals](images/totals.png) | ![Summary screen with a 24-hour timeline](images/timeline.png) |
| **Daily totals.** Sleep split into night and naps, with feeds, bottles, diapers and pumping. | **Timeline.** Each day runs from 8 AM to 8 AM, so one night stays together. Overlapping entries sit side by side. |

<p align="center"><img src="images/diaper.png" width="50%" alt="Add diaper screen with type, size, color and texture"></p>
<p align="center"><b>Diaper details.</b> Optional size, color and texture, with a hint when a color is worth a call to the pediatrician.</p>

## How it works

```mermaid
flowchart LR
    A[Phone A<br>timer changes] --> B[(Shared database)]
    B -->|app is open| C[Phone B<br>live update]
    B -->|a timer changed| D[Server function]
    D --> E[Apple push service]
    E --> F[Phone B<br>lock screen]
```

| Part | Built with |
|---|---|
| App | Swift and SwiftUI, iOS 18 |
| Lock screen and widgets | ActivityKit, WidgetKit, App Intents |
| Accounts | Sign in with Apple |
| Database and live sync | Supabase (Postgres and Realtime) |
| Lock-screen updates | A TypeScript server function and Apple's push service |
| Builds | XcodeGen and Codemagic, delivered through TestFlight |

- **It works offline.** Each phone saves changes locally first, then uploads them when it can.
- **Timers don't drift.** The app stores start and pause times instead of counting seconds, so each phone works out the elapsed time itself.
- **Each family's data is separate.** Database rules limit every record to that family's members. Invite codes work once and expire after 48 hours, and too many wrong guesses pause joining for an hour.

## Status

**Live.** All features work as intended. I share the app through TestFlight with friends and relatives on request.
