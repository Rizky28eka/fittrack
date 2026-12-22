<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# FitTrack Pro: pelacak latihan

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

FitTrack Pro menyatukan latihan, makan, dan tidur dalam satu aplikasi kebugaran. Setelah pengenalan dan profil dengan tinggi, berat, dan umur, pengguna mengikuti rencana latihan, menjadwalkan sesi, merencanakan makan dengan detail gizi, melacak tidur, serta membandingkan foto progres dan grafik.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan data contoh, tidak terhubung ke perangkat wearable.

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

Aplikasi kebugaran sering hanya mencakup satu kebiasaan. Proyek ini menjelajah pelacak "3 in 1" dan melatih grafik (fl_chart), bilah progres, dan kalender agenda di sekitar tiga puluh layar.

## Fitur

**Mulai**
- Pengenalan, daftar, masuk, dan lengkapi profil.
- Pemilihan tujuan.

**Latihan**
- Pelacak aktivitas dan pelacak latihan.
- Detail latihan dengan langkah, repetisi, dan beban khusus.
- Jadwal latihan dan layar latihan selesai.

**Makan dan tidur**
- Perencana makan, jadwal makan, dan detail makanan dengan gizi.
- Pelacak tidur, jadwal tidur, dan alarm waktu tidur.

**Progres**
- Foto progres dengan perbandingan berdampingan.
- Grafik berat badan dan aktivitas.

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
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | carousel_slider, fl_chart, intl |

`dev_lib/calendar_agenda` adalah salinan lokal paket calendar_agenda yang disesuaikan untuk desain ini.

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/fittrack.git
cd fittrack
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
