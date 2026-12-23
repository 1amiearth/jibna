# Jibna (จิบนะ)

Jibna is a Thai water-reminder app for iPhone. You log what you drink, work toward a daily hydration goal, and get local reminders during waking hours. A water-drop mascot named Jib (น้องจิบ) sits on the home screen and reacts as the day's total moves.

The published app is on the App Store: [Jibna – Water Reminder](https://apps.apple.com/th/app/jibna-water-reminder/id6834982061). This repository is the source.

The interface is Thai. There is no account, no ads, and no analytics. Profile, drink log, and settings stay on the device.

## Who it is for

People who want a simple daily water habit, including drinks that are common in Thailand: water, Thai tea, green tea, black tea, coffee, milk, coconut water, cocoa, lemon soda, beer, and liquor (neat, or mixed with water or soda).

The numbers are estimates for general hydration tracking, not medical advice. The in-app help screen says the same, and asks anyone with kidney or heart conditions, pregnancy, or a doctor's fluid limit to follow that advice.

## Features

- **Daily goal.** Onboarding asks for sex, weight, activity, weather, and wake and sleep times. The app suggests a goal from weight (30 ml per kg), activity, and weather, rounded to 50 ml and kept between 1,000 and 5,000 ml. You can set a custom goal later.
- **Drink logging.** Quick-add from Home, or open Add Drink to pick a size, a time, and (for liquor) a mixer. Each drink counts toward the goal by a hydration factor. Alcohol uses one ABV formula: the drink's water content, minus about 10 ml per gram of alcohol. Caffeine is shown in the day log.
- **Day log.** See the day's entries, edit amount or time, delete, add a missed drink (up to 7 days back), and undo a recent add or delete.
- **Streaks and calendar.** A streak counts consecutive days that met the goal. The calendar uses Buddhist-era years. One daily challenge rotates each day. Each day that met its goal adds 20 water drops.
- **Reminders.** Local notifications only, scheduled on the device. They fire in a window inside wake hours, can add extra nudges on hot days, and can stop once the goal is met. iOS allows a limited number of pending local notifications, so the app schedules up to a week ahead.
- **Live Activity.** On iOS, today's intake, the next reminder, and this week's progress show on the Lock Screen and in the Dynamic Island.
- **Privacy and backup.** Profile, log, and settings live in AsyncStorage on the phone. Export a backup as text (the whole log, or a date range) and import it later. Import replaces the data on that install.

## Stack

- Expo SDK 58, React Native 0.88, React 19.3, TypeScript
- Expo Router for screens (`src/app/`)
- Zustand, persisted to AsyncStorage
- `expo-notifications` for local reminders
- `expo-widgets` for the iOS Live Activity
- Reanimated, Gesture Handler, and SVG for the UI
- Anuphan and Mitr fonts

Design source: Figma file `NYfilO1UlnhguWYAgjB9Yw` ("💧Jibna – Water Tracker App").

## Run

Use Node 22 (`.nvmrc`). Node 23 is outside Expo's supported range. Expo SDK 58 requires Node 22.13 or newer.

```bash
nvm use
npm install
npx expo run:ios        # development build on a simulator or device (first time, or after native changes)
npx expo start          # then just the dev server; press i / a / w
```

Use a development build. Expo Go ignores this app's native config (display name จิบนะ, icon, splash, notification settings). `npx expo run:ios` needs macOS and Xcode.

`ios/` and `android/` are generated (Continuous Native Generation) and git-ignored. Native settings (entitlements, Info.plist, display name, plugins) belong in `app.json`. Hand edits in those generated folders are lost on the next `npx expo prebuild --clean`.

## Checks

```bash
npm run typecheck       # tsc --noEmit
npm test                # pure domain logic (node --test)
npm run lint            # expo lint
npx expo-doctor
```

## Layout

- `src/app/` routes: onboarding (welcome, goal-setup, notifications), home, add-drink, day-log, calendar, reminders, goal-reached, settings, edit-goal, drinks, backup, help, privacy.
- `src/components/` Figma components: Button, IconButton, Row/Toggle, Option, Sheet, Toast, Keypad, DrinkChip, DrinkGrid, Mascot, PlayfulMascot, Vessel, SizePicker, MixSelector, Wheel, WhenPicker. `HydrationActivity.tsx` is the iOS Live Activity.
- `src/lib/hydration.ts` pure domain logic: goal formula, drink table (one ABV formula for beer and liquor, value table in the file), mixers, day totals (never below 0), streak, goal history, daily challenges, reminder schedule, backup format, history compaction. Tested by `npm test`.
- `src/lib/notifications.ts` local reminder scheduling (no push).
- `src/lib/useHydrationActivity.ts` keeps the iOS Live Activity in sync with today's log.
- `src/store/useJibna.ts` Zustand store persisted to AsyncStorage; `STORE_VERSION` + `migrateState`.
- `src/assets/svg.ts` SVGs exported from Figma.

## License

MIT. See [LICENSE](LICENSE).
