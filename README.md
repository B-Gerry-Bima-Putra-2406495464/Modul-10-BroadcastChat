# Modul 10 Broadcast Chat

## Experiment 2.1: Original code, and how it run
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
Cara Menjalankan:
Aplikasi ini terdiri dari dua binary, yaitu server dan client. Untuk menjalankannya, saya membuka beberapa terminal. Di terminal pertama, saya menjalankan cargo run --bin server untuk memulai websocket server. Kemudian, saya membuka tiga terminal lainnya dan menjalankan cargo run --bin client di masing-masing terminal untuk menghubungkan 3 client ke server.

Apa yang Terjadi:
Ketika saya mengetikkan pesan di salah satu client dan menekan Enter, pesan tersebut dikirim ke server. Server kemudian menerima pesan tersebut dan secara otomatis menyiarkannya ke semua client lain yang sedang terhubung melalui protokol websocket. Oleh karena itu, teks yang diketik di satu terminal akan muncul di terminal client lainnya.

## Experiment 2.2: Modifying port
Modifikasi dilakukan pada client.rs (alamat tujuan) dan server.rs (alamat listening).
Karena ini adalah koneksi dua arah, jika server pindah "pintu" (port), maka client juga harus diarahkan ke nomor "pintu" yang sama agar bisa terhubung

## Experiment 2.3: Small changes, add IP and Port
![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)
Pada eksperimen ini, saya memodifikasi kedua sisi aplikasi (Server dan Client) untuk mencapai output yang diinginkan:
1. Modifikasi Server (server.rs): Saya mengubah logika broadcast pesan masuk. Sebelum disiarkan ke client lain, pesan teks asli digabungkan dengan SocketAddr (IP dan Port) milik pengirim menggunakan fungsi format!("{}: {}", addr, text). Ini memastikan semua penerima tahu dari mana pesan itu berasal.
2. Modifikasi Client (client.rs): Saya mengubah bagian penanganan pesan masuk (incoming message) di sisi klien dengan menambahkan signature nama saya pada perintah println!. Hasilnya menjadi: println!("Gerry's Computer - From server: {}", text);.
Dengan kombinasi kedua modifikasi ini, output akhir di terminal client berhasil menampilkan format yang tepat