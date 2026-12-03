# Übersetzung — Arabic ↔ German translator

Offline Arabic-German translator for Android: full sentences, a word dictionary with meanings and example sentences, and a history of your searches.

## Download

[Latest release](https://github.com/eslam-abdelqader/uebersetzung/releases/latest) — install `Uebersetzung.apk` (Android 7.0 or newer).

## Features

- Full-sentence translation between Arabic and German, direction detected automatically
- Works offline after a one-time language pack download (about 30 MB per language)
- Dictionary of about 9,400 German words with meanings and example sentences, searchable in both directions
- History of your searches
- Free, no account, no ads

## Build

The APK is built by GitHub Actions (`.github/workflows/build.yml`): it unpacks `mlkit.b64`, assembles the dictionary from the `dict.b64.*` chunks, and signs the release APK.
