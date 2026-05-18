## Refleksi

![alt text](images/image.png)
Ketika program mengeksekusi baris spawner.spawn(...), program tidak langsung menjalankan isi dari future block tersebut. Fungsi spawn hanya bertugas untuk mendaftarkan atau memasukkan task tersebut ke dalam antrean untuk dieksekusi nanti.

Oleh karena itu, main thread tidak terblokir dan langsung lanjut mengeksekusi baris kode berikutnya di luar blok spawn, yaitu mencetak "hey hey".

Setelah itu, barulah executor mulai mengambil tugas dari antrean dan menjalankannya. Executor mencetak "howdy!", lalu menemui perintah .await pada TimerFuture. Perintah .await ini membuat task di yield selama 2 detik. Setelah timer 2 detik selesai, task tersebut dibangunkan kembali oleh waker, dan executor menyelesaikan tugasnya dengan mencetak "done!".

![alt text](images/image2.png)
Saat kita melakukan multiple spawn, kita mendaftarkan beberapa task sekaligus ke dalam antrean. Saat dieksekusi, program akan menjalankan semua task tersebut secara konkuren. Kita akan melihat semua tulisan "howdy!", "howdy2!", dan "howdy3!" dicetak berurutan. Setelah itu, semua task menemui fungsi .await pada timer dan ditangguhkan selama 2 detik. Setelah timer selesai, tulisan "done!", "done2!", dan "done3!" akan dicetak. Ini membuktikan bahwa thread utama tidak terblokir oleh satu task saja, dan executor bisa berpindah mengerjakan task lain saat task sebelumnya sedang menunggu.

![alt text](images/image3.png)
Jika drop(spawner) dihilangkan, program akan tetap berjalan dan mencetak output seperti biasa, tetapi programnya akan menggantung dan tidak mau berhenti secara otomatis di akhir eksekusi.
Hal ini terjadi karena Executor (sebagai Receiver) masih mengira akan ada task baru yang dikirimkan oleh Spawner karena jalur Sendernya belum ditutup secara eksplisit. Akibatnya, loop pada executor akan terus menunggu pesan baru tanpa henti.