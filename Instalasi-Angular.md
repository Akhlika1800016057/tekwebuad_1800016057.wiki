   ** Langkah-langkah Instalasi Angular **

1. Sebelum melakukan instalasi pada angular, pastikan laptop atau komputer sudah melakukan instalasi node js dan npm.

2. Setelah itu instal angular dengan cara mengetik "npm isntall -g @angular/cli" pada CMD. Kemudian akan muncul pertanyaan 
   Would you like to share anonymous usage data with the Angular...?(y/N) lalu klik y. Kemudian akan muncul  pertanyaan 
   pertanyaan lagi yaitu Which stylesheet format would you like to use? maka pilihlah SCSS lalu enter.

3. Untuk melihat angular yang telah di instal maka ketik "ng --version" pada CMD.
   ![1](https://user-images.githubusercontent.com/62317429/77840259-869ef000-71af-11ea-9f9b-7b45ee9f425e.jpg)

4. Selanjutnya buatlah project baru pada direktori  dengan mengetik kan " ng new nama project"  pada CMD. jika berhasil 
   maka akan muncul tulisan package installed successfully.
   ![2](https://user-images.githubusercontent.com/62317429/77840263-8ef72b00-71af-11ea-892d-6fd5194ebeab.jpg)

5. Masuk ke direktori tempat project baru dibuat dengan mengetikkan "cd nama project".
   
6. Untuk menjalankan project yang sudah dibuat, ketik lah " ng serve".

7. Sebelum project dijalankan akan muncul pertanyaan "Would you like to share anonymous usage data about this project...? 
   (y/N) kwmudian ketik y. Jika berhasil maka akan muncul tulisan "Compiled Successfully".

8. Buatlah file dengan nama halaman-utama.html dengan mengetik kodingan seperti gambar berikut ini.
   ![4](https://user-images.githubusercontent.com/62317429/77840268-98809300-71af-11ea-8d89-37f2afc3d069.jpg)

9. Ubahlah templateURL dalam file app.component.ts dengan nama file yang telah dibuat dilangkah sebelumnya, mengubahnya 
   seperti contoh gambar dibawah ini.
   ![3](https://user-images.githubusercontent.com/62317429/77840267-93bbdf00-71af-11ea-95aa-f4c952c0de5c.jpg)

10. Maka hasil tampilan beranda angular akan berubah seperti berikut.
    ![5](https://user-images.githubusercontent.com/62317429/77840271-9f0f0a80-71af-11ea-82ad-91deee7e538c.jpg)