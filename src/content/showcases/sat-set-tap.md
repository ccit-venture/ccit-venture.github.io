---
productName: "Sat Set Tap"
tagline: "Tap Kartu, Masuk Tanpa Antre"
jurusan: "ISA"
status: "Under Enhancement"
description: "Manajemen akses event berbasis IoT: peserta cukup tap e-KTP, sistem memverifikasi lewat LoRa mesh tanpa perlu QR code atau gelang. Dibangun dengan ESP32 dan Raspberry Pi."
team:
  - "Muhammad Yanuar Andrianto Putra"
  - "Rezan Dzaky Ambrita"
githubUrl: "https://github.com/ccit-venture/sat-set-tap"
batch: "Batch 1"
---

## Masalah yang Dipecahkan

Antrean masuk event macet karena verifikasi tiket manual: scan QR satu per satu, atau bagi-bagi gelang yang gampang hilang dan dipalsukan.

## Cara Kerjanya

- Peserta tap e-KTP di reader
- ESP32 membaca UID kartu, lalu mengirimkannya lewat LoRa mesh
- Raspberry Pi mencocokkan UID dengan data peserta, lalu menampilkan status akses
- Dashboard kehadiran terisi otomatis, tanpa operator di tiap pintu

## Kenapa LoRa

LoRa mesh tidak bergantung pada WiFi venue yang biasanya padat dan tidak stabil, dan bisa dipakai di area tanpa jaringan internet sama sekali.

## Status

Under enhancement: versi pertama sudah berjalan, sekarang masuk pengembangan lanjutan.
