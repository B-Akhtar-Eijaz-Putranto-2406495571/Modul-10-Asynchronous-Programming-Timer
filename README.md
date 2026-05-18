## Refleksi

![alt text](images/image.png)
Ketika program mengeksekusi baris spawner.spawn(...), program tidak langsung menjalankan isi dari future block tersebut. Fungsi spawn hanya bertugas untuk mendaftarkan atau memasukkan task tersebut ke dalam antrean untuk dieksekusi nanti.

Oleh karena itu, main thread tidak terblokir dan langsung lanjut mengeksekusi baris kode berikutnya di luar blok spawn, yaitu mencetak "hey hey".

Setelah itu, barulah executor mulai mengambil tugas dari antrean dan menjalankannya. Executor mencetak "howdy!", lalu menemui perintah .await pada TimerFuture. Perintah .await ini membuat task di yield selama 2 detik. Setelah timer 2 detik selesai, task tersebut dibangunkan kembali oleh waker, dan executor menyelesaikan tugasnya dengan mencetak "done!".