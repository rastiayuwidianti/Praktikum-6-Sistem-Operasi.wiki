Nama : Rasti Ayu Widianti
NIM : 09030282428044
Kelas : TK2B
Mata Kuliah : Sistem Operasi

Praktikum 6  Manajemen Proses 

1. Login sebagai studentOS dan lihat status proses, perhatikan kolom keluaran ps –au sebagai 
berikut :  
a. Sebutkan nama-nama proses yang bukan root  
b. Tulis PID dan COMMAND dari proses yang paling banyak menggunakan CPU time  
c. Sebutkan buyut proses dan PID dari proses tersebut . 
d. Sebutkan beberapa proses daemon  
e. Pada prompt login lakukan hal-hal sebagai berikut :  
$ csh   
$ who  
$ bash  
$ ls  
$ sh  
$ ps  
Sebutkan PID yang paling besar dan kemudian buat urut-urutan proses sampai ke PPID =1. 
Lakukan ^d atau exit atau logout sampai kembali muncul login: prompt
![p6 n01-1](https://github.com/user-attachments/assets/bd95462a-b37a-4ff9-aed9-25b635e369cb)
![p6 no1-2](https://github.com/user-attachments/assets/9f15c64d-0714-4e02-a99a-c3faa53a507d)

2. Modifikasi program prog.sh sebagai berikut :  
$ vi prog.sh  
#!/bin/sh  
trap “echo Hello Goodbye ; exit 0 “  1  2  3  15  
echo “Program berjalan …”  
while :  
do  
echo “X”  
sleep 20  
done 
Jalankan program tersebut sebagai background.  Coba lakukan kil dengan nomor sinyal 1, 2, 3 
dan 15 pada nomor PID proses tersebut.  Apakah proses berhenti atau tetap berjalan ? Nomor 
sinyal berapa yang digunakan untuk menghentikan proses diatas ?
![p6 no 2-1](https://github.com/user-attachments/assets/f970f14b-3fd4-4d4d-a5be-c5288caaf6c8)
![p6 no2-2](https://github.com/user-attachments/assets/0331c57a-9f23-4d20-8d85-23d896aa7f4f)
![p6 n02-3](https://github.com/user-attachments/assets/4a745446-4cac-4c65-9693-24b25d2f865e)

3. Modifikasi program  
myjob.sh. Buatlah trap sedemikian rupa, sehingga bila proses tersebut dihentikan (kil), otomatis 
file berkas akan terhapus.  
$ vi myjob.sh  
#!/bin/sh  
trap ______________________________  
i=1  
while :  
do  
find / -print > berkas  
sort berkas –o hasil  
echo “Proses selesai pada „date‟” >> proses.log  
sleep 60  
done  
$ kill –15 [Nomor PID]  
$ ls -l 
![p6 n03-1](https://github.com/user-attachments/assets/0c4c8a38-9c61-4a29-a5ea-079ca5c33163)
![p6 n03-2](https://github.com/user-attachments/assets/1d09904d-7503-473e-b623-92eb319cd9f5)

