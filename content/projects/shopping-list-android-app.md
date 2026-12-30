---
title: "Shopping List"
description: "Offline Android shopping list app in Kotlin and Jetpack Compose, with Room storage, 152 tests and CI."
date: "2026-12-29"
tags: ["Kotlin", "Jetpack Compose", "Material 3", "Room", "Navigation 3", "Coroutines", "GitHub Actions", "Android"]
github: "https://github.com/ahmadfahim2k/android-shopping-list"
live: ""
demo: ""
paper: ""
featured: false
screenshots:
  - "/images/projects/shopping-list-android-app/home.jpg"
  - "/images/projects/shopping-list-android-app/home-dark.jpg"
  - "/images/projects/shopping-list-android-app/list.jpg"
  - "/images/projects/shopping-list-android-app/list-dark.jpg"
  - "/images/projects/shopping-list-android-app/add-panel.jpg"
  - "/images/projects/shopping-list-android-app/add-panel-dark.jpg"
---

## Overview

I built Shopping List, a small native Android app for keeping shopping lists on the phone. It works completely offline, with no account, no sign-in and no internet connection. I made it because a supermarket app's built-in list changed after an update, needed an internet connection, and took two or three taps to reach, so I wanted a list that opens straight away and is quick to use.

## Approach

I split the app into two layers: a data layer with a Room (SQLite) database and a repository that holds all of the app's rules, and a UI layer with one ViewModel per screen exposing a single StateFlow to stateless Jetpack Compose screens built with Material 3. I kept the rules in the repository so they could be tested without a UI, and I used the real repository over in-memory fake DAOs in the unit tests instead of mocking libraries. I used Navigation 3 with a single activity and wrote the dependency injection by hand, with no framework, to keep the app small and every part explainable. There are no external data sources or models; everything is stored locally. Design decisions included letting only ticked items be deleted, returning an unticked item to its original place, showing a letter tile for each item instead of a checkbox, and limiting list names to 50 characters and making them unique. I added an optional emoji icon per list, which needed a Room auto-migration from schema version 1 to 2. I first allowed free typing of the emoji, then replaced it with a grid of 24 presets, partly because of the keyboard overhead and for a cleaner dialog. For release I turned on R8 code and resource shrinking, and set up local signing so the keystore stays out of Git.

## Results

The app lets you create, edit and delete lists with optional icons, add items, tick and untick them, edit and delete items, and clear all ticked items, in light and dark mode. It has 102 unit tests that run on every push in GitHub Actions along with the build and lint, plus 50 instrumented tests (DAOs, Compose UI and one end-to-end flow) that I run on a physical phone. The signed release build is about 1.4 MB (1.2 MB download size), and I clicked through every feature on that shrunk build by hand. I checked accessibility with Google's Accessibility Scanner on each screen, at the largest font and display sizes, and with TalkBack on the Home screen, a list and the New list dialog. I published v1.0 as a [GitHub release](https://github.com/ahmadfahim2k/android-shopping-list/releases/latest), where the signed APK can be downloaded.

## What I learned

This was my first Android project, coming from three years of React, and I learned to keep rules in one tested layer and keep screens simple, which made the later changes (the emoji icon and its migration) easy to add safely. I also learned that automated checks need judgement: the Accessibility Scanner flagged the emoji as low-contrast text and TalkBack's "3 items" turned out to be the list count, so both were false alarms, and that shrinking a release build has to be tested by actually running it, not just building it.
