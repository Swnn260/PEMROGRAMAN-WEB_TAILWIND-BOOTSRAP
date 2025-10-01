# Catatan Tambahan Tailwind

## 1. Konfigurasi col di tiap breakpoint
Kenapa pilih col tertentu?  
Karena ukuran layar beda-beda, jadi jumlah kolom disesuaikan.  
- Hp → 1 kolom biar gak sempit.  
- Tablet → bisa 2 atau 3 kolom.  
- Desktop → bisa lebih banyak, misalnya 4 kolom.  
Tujuannya biar konten tetap rapi dan mudah dibaca di semua device.  

---

## 2. Tombol Follow / Edit Profile di mobile
Supaya tombol tetap gampang dijangkau:  
- Ditaruh di area yang mudah diakses jempol (biasanya bagian atas atau bawah).  
- Ukuran tombol dibuat cukup besar (`px-4 py-2`) supaya mudah diklik.  
- Gunakan utility responsive, misalnya `w-full sm:w-auto`, jadi di hp tombol bisa full lebar, tapi di layar besar ukurannya normal.  

Pendekatannya: pastikan tombol **visible** dan **tap-friendly** di semua ukuran layar.  

---

## 3. Jika postingan bertambah jadi 50
Potensi masalah:  
- Grid jadi terlalu panjang → scrolling bisa terasa berat.  
- Loading awal halaman bisa lambat karena banyak gambar.  

Solusi:  
- Gunakan grid dengan `grid-cols` responsif supaya postingan tetap tersusun rapi.  
- Bisa ditambah **lazy loading** untuk gambar biar gak semua gambar diload sekaligus.  
- Kalau mau lebih efisien, tambahkan **pagination** atau **infinite scroll** biar user gak harus buka 50 gambar sekaligus.  
