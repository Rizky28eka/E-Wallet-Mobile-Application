# E-Wallet Mobile Application

## Deskripsi Proyek

Aplikasi E-Wallet mobile yang dikembangkan menggunakan Flutter. Proyek ini bertujuan untuk menyediakan platform yang nyaman bagi pengguna untuk mengelola dompet digital mereka, melacak transaksi keuangan, melihat statistik pengeluaran, dan menangani fungsionalitas terkait akun. Aplikasi ini dirancang dengan antarmuka pengguna yang modern dan intuitif, berfokus pada pengalaman pengguna yang mulus untuk manajemen keuangan sehari-hari.

## Teknologi yang Digunakan

*   **Framework:** Flutter
*   **Bahasa Pemrograman:** Dart
*   **Navigasi:** `go_router`
*   **Manajemen State:** Stateless Widget Architecture, Router-based state management
*   **UI/UX:** Dark Theme, Custom Poppins Font, Material Design Principles

## Cara Instalasi

Pastikan Anda telah menginstal Flutter SDK (versi >=3.2.0).

1.  **Clone repositori:**
    ```bash
    git clone https://github.com/your-username/e-wallet-mobile-application.git
    cd e-wallet-mobile-application
    ```
    *(Note: Replace `https://github.com/your-username/e-wallet-mobile-application.git` with the actual repository URL if available, otherwise, this is a placeholder.)*

2.  **Instal dependensi:**
    ```bash
    flutter pub get
    ```

## Cara Menjalankan Aplikasi

Setelah instalasi, Anda dapat menjalankan aplikasi di emulator atau perangkat fisik:

```bash
flutter run
```

## Struktur Folder

Struktur folder utama proyek ini dirancang untuk modularitas dan kemudahan pemeliharaan:

```
lib/
├── common/         # Utilitas bersama, konstanta, dan gaya umum (warna, teks)
│   ├── common_color.dart
│   └── common_textstyle.dart
├── features/       # Implementasi fitur-fitur utama aplikasi
│   ├── account/    # Fitur manajemen akun pengguna
│   │   └── screen/
│   │       └── account_screen.dart
│   ├── home/       # Halaman utama/dashboard aplikasi
│   │   ├── model/
│   │   │   └── transaction_model.dart
│   │   ├── screen/
│   │   │   └── home_screen.dart
│   │   └── widget/
│   │       └── card.dart
│   ├── statistics/ # Fitur untuk menampilkan statistik keuangan
│   │   ├── statistics_screen.dart
│   │   └── screen/
│   └── wallet/     # Fitur manajemen dompet dan transaksi
│       ├── wallet_page.dart
│       ├── Model/
│       └── screen/
├── router/         # Konfigurasi navigasi menggunakan go_router
│   ├── router_config.dart
│   └── router.dart
├── screen/         # Implementasi layar-layar utama (jika ada yang tidak spesifik fitur)
│   └── navigation.dart
├── widget/         # Komponen UI yang dapat digunakan kembali di seluruh aplikasi
│   └── custom_widget.dart
└── main.dart       # Titik masuk utama aplikasi
```

## Kontribusi

Kami menyambut kontribusi untuk proyek ini! Jika Anda ingin berkontribusi, silakan ikuti langkah-langkah berikut:

1.  Fork repositori ini.
2.  Buat branch baru (`git checkout -b feature/nama-fitur-baru`).
3.  Lakukan perubahan Anda.
4.  Commit perubahan Anda (`git commit -m 'feat: Tambahkan fitur baru'`).
5.  Push ke branch Anda (`git push origin feature/nama-fitur-baru`).
6.  Buka Pull Request.

Pastikan kode Anda mengikuti konvensi gaya yang ada dan lulus semua pengujian.

## Project Overview

A sleek and modern mobile wallet application built with Flutter, designed to provide users with a seamless digital payment experience. The application features a dark theme UI with smooth animations and intuitive navigation.

## Problem Statement

Traditional banking and payment methods often lack the convenience and speed that modern users demand. This E-Wallet application aims to bridge this gap by providing a user-friendly, secure, and efficient digital payment solution.

## Target Users / Use Cases

- Mobile users seeking quick and convenient payment solutions
- Individuals looking for a modern digital wallet experience
- Users who prefer dark-themed applications
- People who need to manage their digital transactions on the go

## Tech Stack

- Flutter (Mobile Framework)
- Dart (Programming Language)
- Go Router (Navigation)
- Iconsax (Icon System)
- Card Swiper (UI Component)

## Core Architecture / Methodology

The application follows a clean architecture pattern with:

- Feature-based directory structure
- Router-based navigation
- Widget-based UI components
- Common utilities and shared components

## Key Features

- Dark theme UI design
- Smooth card swiping interface
- Modern icon system
- Responsive layout
- Intuitive navigation

## User Interface Design

- Dark theme optimized for reduced eye strain
- Custom Poppins font family integration
- Material Design principles
- Smooth animations and transitions
- Card-based interface for better user experience

## State Management / Logic Flow

- Stateless widget architecture
- Router-based state management
- Clean separation of concerns

## Authentication / Authorization

_To be implemented in future versions_

## Testing & Validation

- Flutter test framework integration
- Linting rules configured via analysis_options.yaml

## Challenges & Solutions

- Implemented custom navigation using Go Router for better routing control
- Integrated custom font family (Poppins) for consistent typography
- Optimized asset management for better performance

## Performance Metrics / Evaluation

- Debug banner disabled for production-like experience
- Optimized asset loading
- Efficient widget tree structure

## Results & Impact

- Clean and modern user interface
- Smooth navigation experience
- Efficient resource management

## Screenshots / Demo

_To be added with actual application screenshots_

## Future Improvements

- Authentication system implementation
- Payment gateway integration
- Transaction history feature
- User profile management
- Push notification system
- Biometric authentication

## Lessons Learned

- Importance of proper project structure
- Value of using modern navigation solutions
- Benefits of custom theming
- Asset management best practices

## Credits / Acknowledgments

- Flutter team for the amazing framework
- Iconsax for the icon system
- Card Swiper package contributors
- Go Router team for the navigation solution