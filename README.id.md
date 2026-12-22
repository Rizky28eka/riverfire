<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Riverfire: perencana tugas dengan Riverpod dan Firestore

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Riverpod](https://img.shields.io/badge/Riverpod-0B7285?style=flat-square)](#tech-stack)
[![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)](#tech-stack)

Riverfire adalah perencana tugas yang menyimpan tugas di Cloud Firestore. Pengguna menambah tugas dengan judul, deskripsi, kategori, dan waktu di bottom sheet, lalu melihat tugas hari ini di beranda.

**Bentuk produk:** aplikasi seluler Android dan iOS dengan back end Firebase. Ini proyek belajar.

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

Proyek ini melatih cara menyambungkan provider Riverpod ke koleksi Firestore, sehingga daftar tugas ikut berubah saat data berubah.

## Fitur

**Tugas**
- Beranda dengan tugas hari ini.
- Bottom sheet tugas baru dengan judul, deskripsi, kategori, tanggal, dan waktu.
- Tugas tersimpan di Cloud Firestore.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Halaman Flutter"]
    S --> P["Provider Riverpod"]
    P --> F[("Cloud Firestore")]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.5 <4.0.0`) |
| Manajemen state | Riverpod |
| Layanan back end | Cloud Firestore |
| Antarmuka | intl |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek belajar. Belum ada login, sehingga semua pengguna berbagi satu koleksi tugas.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.5 <4.0.0`)
- Proyek Firebase dengan Cloud Firestore; jalankan `flutterfire configure` untuk membuat `firebase_options.dart` sendiri.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/riverfire.git
cd riverfire
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
