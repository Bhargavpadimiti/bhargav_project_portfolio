# Gym and Calories

> An Android and Wear OS app that keeps track of food, calories burned and gym visits,
> mostly by itself, and that has no permission to use the internet.

![The phone app, its Home screen widget and the watch tile, all with made-up data](images/overview.png)

This page shows what the app does and how it was designed. The source code is private.

## Highlights

- **Problem:** I want to see what I ate, what I burned and whether I trained, without typing
  everything in and without handing that data to anyone.
- **Approach:** Calories burned, workouts, steps, weight and logged food come from the watch through
  Health Connect. For the rest I type `2 idli, sambar`, and the phone works out the calories by
  itself from a table of 356 foods. Phone, widget, watch and a weekly Excel all show one journal
  that is stored on the phone.
- **Result:** Two apps of about 4 MB each, without the internet permission. A test asks Android to
  open a connection and expects a refusal.

## What it does

| | |
| --- | --- |
| **Home screen widget** | Four pages (today, meals, gym, week) at any size, with buttons that work without opening the app |
| **Food** | Free text with amounts, spelling variants and Indian and British foods; each number can be corrected and is remembered |
| **Next meal** | An idea that is lighter after a heavy or cheat meal, richer in protein when the day lacks it, and vegetarian on the days I choose |
| **Gym** | Visits from the watch or by one tap, weight and reps for each lift with last time's numbers beside them |
| **Watch** | A tile, a number for the watch face, food by voice, and sets logged between two exercises |
| **Every Sunday** | An Excel file with formulas and six charts, made on the phone |
| **Three copies** | App storage, a backup file each night, and Android's own backup, but only when it is end-to-end encrypted |

### Meals, the week, and adding food

![The pages for meals and the week, and the sheet that adds food](images/pages.png)

### The widget at other sizes, and the watch app

![More pages and sizes of the widget, and the watch app](images/widget-and-watch.png)

### The weekly Excel

![The first sheet of the weekly Excel: the week in short, and calories eaten and burned each day](images/weekly-excel.png)

## Where the data goes

| Place | What is there | Who can read it |
| ----- | ------------- | --------------- |
| The app's own storage | Everything | Only this app |
| `Documents/Gym and Calories` on the phone | A backup file and the Excel files. Both can be turned off | Apps that were given access to all files |
| The watch | Today's numbers and the last sets | Only the watch app. Google Play services carries them, encrypted, over Bluetooth, or over Google's servers when the two are apart |
| Android's backup to the Google account | The journal, only if the phone encrypts it with the screen lock | Nobody without the screen lock |
| Any server of this app | Nothing. There is none | |

The app only reads from Health Connect, and only five kinds of data: total calories, exercise, steps,
weight and nutrition.

## Design decisions

| Decision | Instead of | Because |
| -------- | ---------- | ------- |
| No internet permission | A promise in a privacy policy | Android refuses every connection, whatever the code tries, and anyone can look at an app's permissions |
| Health Connect | The watch maker's web API | No account, no server, no token to lose |
| A table and rules for food | A language model | Private, offline, testable, and the same answer each time |
| One journal that everything is drawn from | A copy of the numbers in each screen | Phone, widget, watch and Excel cannot disagree |
| Background work every 15 minutes | A service that always runs | It is the shortest interval that Android offers for this, and it spares the battery |

The price: no food database online, no barcode scanner with product data, no crash reports, no sync between two phones.

## How it is tested

- **Unit tests** for the rules: meals, sums of the day, ideas, training, backup, the watch link and the Excel file.
- **3,000 typed lines** with their expected answers keep the food reader from changing by accident.
- **Tests on a virtual phone** use the app as a person does, check the widget's tap areas at seven sizes,
  read from a pretend Health Connect, and try to open a connection.
- **Every pull request** also builds both release apps and fails if either one asks for a permission that is not on the list.

## Tech stack

Kotlin · Jetpack Compose · Health Connect · WorkManager · DataStore · Wear OS tiles and complications ·
Wearable Data Layer · kotlinx.serialization · GitHub Actions

There are no other libraries. The Excel writer, the food reader and the charts are part of this project.

## Limits

- Calories from typed food are estimates. The usual portion of a dish differs from kitchen to kitchen, so a `~` marks them and they can be corrected.
- Android lets the app read new data about every 15 minutes at best, and less often while the phone sleeps.
- It is not a medical tool.

## How it was made

I decided what the app must do, how it should look and what must never leave the phone, and gave feedback on
each version of a first prototype. [Claude](https://claude.com), Anthropic's AI, wrote the code, the tests and this page from that.

## What I learned

<!--
In my own words, after a few weeks of use. Some questions to answer:
- What did I ask for at first, and what did I change after trying it?
- Which design decision above would I take differently, and why?
- How far off were the estimates on days when I weighed my food?
-->

_To be written after the first weeks of use._

## Roadmap

- [ ] A month of daily use on a real phone and watch
- [ ] Compare the estimates with a week of weighed food

## Credits and rights

- Font in the pictures: [Google Sans Flex](https://github.com/googlefonts/googlesans-flex), SIL Open Font License 1.1.
  Icons: [Material Symbols](https://github.com/google/material-design-icons), Apache License 2.0.
- The text and pictures in this folder are © 2026 Bhargav Padimiti, all rights reserved. They are not covered by the
  MIT licence of the rest of this repository.
