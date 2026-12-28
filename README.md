# DFP40443 – MK02

## Bahagian 3: Latihan Formatif

### Soalan 1 (Analisis Ralat)

**Soalan:** Bandingkan kesan `include` dan `require` sekiranya fail `config.php` terpadam secara tidak sengaja.

**Jawapan:**

- **include:** PHP akan memaparkan amaran (warning) tetapi skrip akan diteruskan walaupun fail `config.php` tiada.
- **require:** PHP akan menghasilkan ralat maut (fatal error) dan menghentikan pelaksanaan skrip.

Kesimpulannya, `require` lebih sesuai digunakan untuk fail penting seperti `config.php` kerana sistem memerlukan fail tersebut untuk berfungsi.

### Soalan 2 (Pengekodan)

**Soalan:** Tulis kod PHP menggunakan `foreach` untuk mengira dan memaparkan purata markah.

**Jawapan:**

```php
<?php
$pelajar = [
    ['nama' => 'Ali', 'markah' => 70],
    ['nama' => 'Mei', 'markah' => 85],
    ['nama' => 'Devi', 'markah' => 91],
];

$jumlah = 0;

foreach ($pelajar as $p) {
    $jumlah += $p['markah'];
}

$purata = $jumlah / count($pelajar);

echo "Purata markah: " . $purata;
?>
```

**Pengiraan:**

(70 + 85 + 91) / 3 = 82

**Output:**
Purata markah: 82

### Soalan 3 (Aliran Git)

**Soalan:** Seorang pelajar menjalankan `git add .` dan kemudian `git push origin main`. Apakah langkah penting yang tertinggal?

**Jawapan:**

Langkah yang tertinggal ialah `git commit`. Arahan ini digunakan untuk merekod perubahan sebelum dihantar ke GitHub.

Contoh arahan yang betul:

```bash
git add .
git commit -m "Update project files"
git push origin main
```

**Penerangan:**
- `git add .` – Memilih semua perubahan untuk direkodkan.
- `git commit` – Menyimpan rekod perubahan dalam Git.
- `git push` – Menghantar perubahan ke GitHub.