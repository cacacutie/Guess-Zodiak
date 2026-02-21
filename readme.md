# Penjelasan Program Guess Zodiak

Program guess zodiak ini dibuat menggunakan JavaScript dan dirun di terminal menggunakan Node.js. 
Program meminta user memasukkan tanggal dan bulan lahir, lalu menentukan zodiak sesuai tanggal

## Penjelasan Kode

`const readline = require('readline');`  
Mengambil module readline agar program bisa menerima input dari keyboard melalui terminal.

`const rl = readline.createInterface({...});`  
Membuat penghubung antara program dan terminal.

`process.stdin`  
Menerima input dari keyboard.

`process.stdout`  
Menampilkan output ke terminal.

`rl`  
Objek yang digunakan untuk bertanya ke user.

`rl.question(...)`  
Digunakan untuk menampilkan pertanyaan dan menyimpan jawaban user ke dalam variabel (tanggal dan bulan).

`parseInt(tanggal)` dan `parseInt(bulan)`  
Mengubah input dari bentuk teks menjadi angka agar bisa dibandingkan dalam kondisi if.

`const namaBulan = ["Januari", ..., "Desember"];`  
Array yang berisi nama-nama bulan untuk mengubah angka bulan (1–12) menjadi nama bulan.

`namaBulan[bulan - 1]`  
Dipakai karena index array dimulai dari 0.

`let zodiak = "";`  
Variabel untuk menyimpan hasil zodiak yang sesuai.

`if ... else if`  
Percabangan untuk menentukan zodiak berdasarkan rentang tanggal dan bulan.  
Contoh: jika bulan 3 dan tanggal ≥ 21 sampai bulan 4 tanggal ≤ 19, maka zodiak = "Aries ♈".  
Emoji seperti ♈, ♉, ♊ ditambahkan langsung di dalam string zodiak agar hasil lebih menarik.

`console.log(...)`  
Digunakan untuk menampilkan hasil seperti tanggal lahir dan zodiak.

`\n`  
Digunakan untuk membuat baris baru agar tampilan lebih rapi.

`rl.close();`  
Menutup proses input dan mengakhiri program.

## SS Output

### Percobaan 1
![Percobaan 1](images/trial1.png)

### Percobaan 2
![Percobaan 2](images/trial2.png)

### Percobaan 3
![Percobaan 3](images/trial3.png)