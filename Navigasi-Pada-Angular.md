NAVIGASI PADA ANGULAR
1.	Praktikum ini merupakan lanjutan dari praktikum pada minggu lalu, jadi pastikan sebelum mengerjakan tugas pada pertemuan ini node js, npm dan angular sudah ada atau sudah terinstall. Selain itu pastikan juga Gitbash(bagi pemilik dengan sistem operasi windows) sudah terinstall di laptop atau komputer
2.	Pertama buat program pada notepad +++ seperti gambar dibawah
![1](https://user-images.githubusercontent.com/62317429/78177299-c4e81980-7412-11ea-979c-8b375d965e13.png)
3.	Kemudian buat pages dengan menggunakan gitbash 
Kode programnya : ng generate component pages/praktikum1
(lakukan hingga praktikum 3)
![2](https://user-images.githubusercontent.com/62317429/78177856-a20a3500-7413-11ea-9f01-d38325245cc7.png)
4.	Setelah itu cek pada folder yang sudah dibuat pada minggu lalu yaitu folder tekweb1800016057
Jika sudah ada berarti pembuatan halaman berhasil
![3](https://user-images.githubusercontent.com/62317429/78178068-ea295780-7413-11ea-9f20-784774e22912.png)
5.	Kemudian buka file app.module.ts 
Setelah itu copy kode pada bagian import praktikum1 -3 
![4](https://user-images.githubusercontent.com/62317429/78178450-82bfd780-7414-11ea-8321-7404aeb1011c.png)
6.	Setelah bagian import praktikum 1-3 di copy dari file app.module.ts, paste again tersebut pada file app.routing.module.ts. setelah itu pada bagian path buat praktikum 1-3 kemudian pada bagian component buat praktikum(1,2,3)Component seperti gambar dibawah ini
![5](https://user-images.githubusercontent.com/62317429/78198411-6ab07e00-743d-11ea-8bfe-84a531bf5c66.png)
7.	Jika sudah, maka cek pages yang telah dibuat. Cek menggunakan Command prompt dengan perintah : ng serve. Tapi sebelumnya pastikan pada command prompt sudah masuk di direktori tempat pages dibuat atau pada folder tekweb1800016057 yang sudah dibuat minggu lalu
![6](https://user-images.githubusercontent.com/62317429/78198417-6f753200-743d-11ea-99ff-650623049908.png)
8.	Jika sudah, run kembali program pertama pada notepad ++ yang sudah dibuat 
![7](https://user-images.githubusercontent.com/62317429/78198423-71d78c00-743d-11ea-82fc-87a61e17bddd.png)
9. Kemudian cek localhost:4200 untuk memastikan berhasil tidaknya program
![8](https://user-images.githubusercontent.com/62317429/78198427-73a14f80-743d-11ea-8e8e-328387cab050.png)
10. push tugas yang sudah dibuat pada gitbash cmd dengan perintah
git add.
git commit -m"first commit"
git push -u origin master 