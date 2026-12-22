<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Riverfire: task planner on Riverpod and Firestore

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Riverpod](https://img.shields.io/badge/Riverpod-0B7285?style=flat-square)](#tech-stack)
[![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)](#tech-stack)

Riverfire is a task planner that saves tasks in Cloud Firestore. Users add a task with title, description, category and time in a bottom sheet and see today's tasks on the home page.

**Product form:** a mobile app for Android and iOS with a Firebase back end. It is a learning project.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

This project practises connecting Riverpod providers to a Firestore collection, so the task list updates when the data changes.

## Features

**Tasks**
- Home with today's tasks.
- New task bottom sheet with title, description, category, date and time.
- Tasks stored in Cloud Firestore.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter pages"]
    S --> P["Riverpod providers"]
    P --> F[("Cloud Firestore")]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.1.5 <4.0.0`) |
| State management | Riverpod |
| Back-end services | Cloud Firestore |
| Interface | intl |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A learning project. There is no sign-in, so every user shares one task collection.

## Getting started

### Requirements

- Flutter 3.13 or a later 3.x release (Dart SDK `>=3.1.5 <4.0.0`)
- A Firebase project with Cloud Firestore; run `flutterfire configure` to create your own `firebase_options.dart`.

### Run

```bash
git clone https://github.com/Rizky28eka/riverfire.git
cd riverfire
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
