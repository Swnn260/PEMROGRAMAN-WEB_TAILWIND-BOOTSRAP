# Catatan Tailwind

## 1. Grid-cols dan Gap di Tiap Breakpoint
Kenapa settingan grid-cols/gap beda-beda?  
Karena tiap device punya ukuran layar berbeda.  
- Hp → biasanya cukup 1 kolom biar gampang dibaca.  
- Tablet → bisa 2 kolom.  
- Desktop → bisa 3 atau 4 kolom.  

Gap juga menyesuaikan:  
- Di hp biasanya kecil (misal `gap-2`) supaya muat.  
- Di layar besar bisa dikasih lebih lega (misal `gap-6`) biar tampilan enak dilihat.  

---

## 2. Manfaat Utility Responsive di Mobile
Tailwind punya prefix responsive:  
- `sm:` (small)  
- `md:` (medium)  
- `lg:` (large)  
- `xl:` (extra large)  

Prefix ini dipakai buat ngatur layout sesuai ukuran layar.  

Contoh masalah: grid 4 kolom di desktop kalau dipakai di hp jadi terlalu sempit.  
Solusi pakai responsive class:  

```html
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
  ...
</div>
