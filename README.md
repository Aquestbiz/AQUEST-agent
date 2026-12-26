# AQUEST AGEN

AQUEST AGEN adalah prototipe asisten AI untuk AQUEST TECH dengan enam peran: AI Manager, Customer Service, Marketing, Programmer, Finance, dan Administrator.

## Fitur
- Antarmuka responsif untuk Android dan desktop.
- Menghasilkan teks menggunakan Gemini API.
- Menyalin hasil dan membuka WhatsApp dengan teks yang sudah diisi.
- Pengiriman WhatsApp tetap manual oleh pengguna.
- Riwayat disimpan lokal di browser perangkat.

## Menjalankan
1. Aktifkan GitHub Pages dari repository settings, pilih branch `main` dan folder `/ (root)`.
2. Buka URL GitHub Pages setelah proses publikasi selesai.
3. Buka Pengaturan di aplikasi.
4. Buat API key melalui Google AI Studio dan masukkan langsung ke aplikasi. Jangan kirim API key melalui chat atau commit ke repository.
5. Masukkan pesan/konteks dan tekan Buat jawaban AI.

## Peringatan keamanan penting
Versi ini adalah prototipe sisi-klien. Panggilan Gemini dilakukan langsung dari browser. API key tidak disimpan secara permanen oleh aplikasi, tetapi tetap digunakan di perangkat saat sesi berjalan dan dapat terlihat oleh pengguna perangkat atau melalui alat pengembang browser. **Jangan gunakan versi ini sebagai layanan publik multi-pengguna atau untuk data sensitif.** Untuk produksi, pindahkan panggilan AI ke backend/proxy yang menyimpan API key sebagai secret server-side.

## Batasan saat ini
- Firebase belum diintegrasikan.
- Tidak ada sinkronisasi antarperangkat.
- Tidak membaca pesan WhatsApp secara otomatis.
- Tidak mengirim pesan WhatsApp otomatis.
- Kuota gratis Gemini mengikuti kebijakan dan ketersediaan Google; tidak dijamin tanpa batas.

© 2026 AQUEST TECH
