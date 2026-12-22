<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Dompetku: e-wallet app with cards and spending statistics

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Dompetku is an e-wallet interface. The home screen shows the balance and recent transactions, the wallet screen swipes through cards, the statistics screen charts spending, and the account screen holds the profile.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample data, not a payment service.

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

Wallet apps are judged by how quickly the balance and the last transactions can be read. This project practises a feature-based folder structure, go_router navigation and a swipeable card stack.

## Features

**Money**
- Home with balance and recent transactions.
- Wallet page with swipeable cards (card_swiper).
- Statistics page for spending.

**Account**
- Account page with profile settings.
- Bottom navigation through go_router.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.2.0 <4.0.0`) |
| Navigation | go_router |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.16 or a later 3.x release (Dart SDK `>=3.2.0 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/dompetku.git
cd dompetku
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
