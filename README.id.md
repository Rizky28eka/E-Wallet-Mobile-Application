<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Dompetku: aplikasi dompet digital dengan kartu dan statistik pengeluaran

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Dompetku adalah antarmuka dompet digital. Beranda menampilkan saldo dan transaksi terbaru, layar dompet menggeser kartu, layar statistik menggambar pengeluaran, dan layar akun berisi profil.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan data contoh, bukan layanan pembayaran.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Aplikasi dompet dinilai dari seberapa cepat saldo dan transaksi terakhir bisa dibaca. Proyek ini melatih struktur folder per fitur, navigasi go_router, dan tumpukan kartu yang bisa digeser.

## Fitur

**Uang**
- Beranda dengan saldo dan transaksi terbaru.
- Halaman dompet dengan kartu yang bisa digeser (card_swiper).
- Halaman statistik pengeluaran.

**Akun**
- Halaman akun dengan pengaturan profil.
- Navigasi bawah lewat go_router.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.2.0 <4.0.0`) |
| Navigasi | go_router |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.16 atau rilis 3.x yang lebih baru (Dart SDK `>=3.2.0 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/dompetku.git
cd dompetku
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
