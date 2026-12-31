# ALZZZ AI Studio — mobile starter

## Menjalankan dari HP
1. Buat project baru di Replit (HTML/CSS/JS).
2. Upload isi folder ini, atau buat tiga file dengan struktur yang sama.
3. Jalankan project dan buka URL preview di Chrome Android.

## Fitur demo
- Story-to-scenes: memecah teks menjadi adegan sederhana.
- Karakter 3D procedural dengan Three.js.
- Gerakan dasar (bicara, melambai, berjalan sebagai label aksi).
- Dialog/subtitle, timeline, preview, dan perekaman WebM dari canvas.

## Batasan penting
Generator saat ini adalah prototipe berbasis aturan, bukan AI generatif sungguhan. Untuk produksi, buat endpoint backend `/api/story-to-scenes` yang menerima `{story, duration, style}` dan mengembalikan JSON adegan terstruktur (karakter, aksi, dialog, subtitle, timing, kamera). Jangan menaruh API key di browser. Rekaman browser disimpan sebagai WebM; MP4 memerlukan konversi server-side (mis. FFmpeg).

Contoh response:
```json
{
  "scenes": [{
    "duration": 4,
    "location": "pasar kota",
    "characters": [{"name":"Budi","model":"character-a","action":"wave"}],
    "dialogue": [{"character":"Budi","text":"Halo, Sari!"}],
    "subtitle": "Halo, Sari!",
    "camera": {"shot":"medium","move":"slow-push-in"}
  }]
}
```
