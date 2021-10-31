## Instalasi

Frastyle CSS Framework memiliki beberapa cara mudah untuk instalasi ke dalam proyek anda. Cara yang paling sering digunakan adalah menginstal menggunakan CDN atau _Content Delivery Network_. Mengapa CDN? karena, mampu meningkatkan kecepatan website saat diakses. Cukup dengan menambahkan beberapa baris kode ke proyek untuk menginstal CDN, Frastyle siap untuk anda gunakan.

Ingin menggunakan metode instalasi lain? Tenang, kami menyediakan metode lain untuk instalasi, yaitu menggunakan _package manager_ atau secara manual dengan mengunduh file template awal proyek.

> _Kami menyarankan menggunakan framework versi terakhir yang telah setabil untuk digunakan. Namun apabila ingin menggunakan versi sebelumnya, anda dapat temukan di [Catatan Versi Rilis](https://github.com/frastyle/frastyle-css/releases)._

Berikut terdapat 3 mode instlasi yang tersedia saat ini. Pilih salah satu metode yang menurut anda nyaman digunakan.

### # Instalasi dengan CDN (Content Delivery Network)

Cukup dengan memasukkan perintah berikut ke file `.html` di dalam elemen tag `<head>`, Anda sudah melakukan instalasi Frastyle framework.

``` html
<!-- Compressed CSS -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/frastyle-css/dist/css/frastyle.min.css">
```

### # Instalasi dengan Manejer Paket (Package Manager)

Sering menggunakan package manager? Cukup dengan menjalankan salah satu kode berikut anda sudah bisa menggunakan Frastyle framework.

Anda menggunakan Yarn? pakai kode berikut:

``` bash
yarn add frastyle
```

atau anda menggunakan NPM? pakai kode berikut:

``` bash
npm install frastyle --save
```

Setelah selesai melakukan instalasi Yarn/NPM, masukkan kode berikut ke dalam file `.css` proyek Anda untuk menggunakan framework.

``` css
@import "./node_modules/frastyle-css/dist/css/frastyle.min.css";
```

### # Instalasi Manual

Template awal website besserta file framework yang sudah terkompresi. Cukup dengan mengunduh dan ekstrak file, proyek website sudah siap digunakan.

<a href='https://github.com/frastyle/frastyle-css/releases/download/v0.1.0/frastyle-css-v0.1.0.zip' target='_blank'>Unduh Framework</a>