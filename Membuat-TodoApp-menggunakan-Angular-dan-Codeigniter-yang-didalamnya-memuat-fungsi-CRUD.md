# Pada kesempatan kali ini saya akan membuat sebuah web aplikasi menggunakan Angular dan CodeIgniter 4 yang dapat melakukan operasi CRUD
### Pertama kita bagi dulu tahapan pembuatannya supaya lebih mudah saat pengerjaannya
### 1. Membuat front end (Angular)
### 2. Membuat back end (Codeigniter)
### 3. Integrasi front end dan back end

***
## Tahap pertama membuat front end (Angular)
### Pada tahap ini kita akan membuat componentnya kemudian tampilan atau User Interfacenya
1. Membuat component login dan todo
### Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project, kemudian ketikkan perintah berikut:
### `ng g c login`
### `ng g c todo`
### hasilnya akan terbuat dua buah folder yaitu login dan todo
### ![Capture1](https://user-images.githubusercontent.com/62328072/88656693-e9bb7780-d0fa-11ea-9c8b-8dd7451bb712.JPG)
### ![2](https://user-images.githubusercontent.com/62328072/88656698-ec1dd180-d0fa-11ea-9d0c-bcb3bfea01b7.JPG)
2. Menginstall material desain
### Kita dapat mengintegrasikan MD kedalam project kita dengan cara masuk kedalam project kemudian ketik:
`ng add @angular/material`
### dan hasilnya sebagai berikut
### ![3](https://user-images.githubusercontent.com/62328072/88657468-2dfb4780-d0fc-11ea-8770-5dff41cf4f7e.JPG)
### selanjutnya kita masuk folder `app` kemudian kita buat folder `material` didalam folder material kita buat file `material.ts` yang akan kita isi dengan kode dibawah ini.
### ![4](https://user-images.githubusercontent.com/62328072/88658481-b6c6b300-d0fd-11ea-8fed-3bd14b652fe1.JPG)
### ![5](https://user-images.githubusercontent.com/62328072/88658483-b8907680-d0fd-11ea-90bf-eff10f7a6e13.JPG)
### Kemudian tambahkan MD yang telah kita buat ke dalam file app.module.ts
### ![6](https://user-images.githubusercontent.com/62328072/88661031-08713c80-d102-11ea-9a72-55738d9fe091.JPG)
3. Mengatur routing
### mengatur routing digunakan untuk memudahkan navigasi antar halaman
### caranya, kita buka file `app-routing.module.ts` kemudian import `LoginComponent` dan `TodoComponent` lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.
### ![7](https://user-images.githubusercontent.com/62328072/88661852-68b4ae00-d103-11ea-9d39-4f023cbdb09a.JPG)
### pada code di atas bila path kosong maka akan redirect ke localhost/login
4. Membuat desain UI halaman utama
### buka file app.component.html hapus semua kode yang ada kemudian tambahkan sebuah toolbar.
### ![8](https://user-images.githubusercontent.com/62328072/88662737-99491780-d104-11ea-9a36-13428c4c4671.JPG)
### Lanjut ke file login.component.html kita akan membuat tampilan form login sederhana, kodenya adalah berikut.
### ![9](https://user-images.githubusercontent.com/62328072/88663181-5dfb1880-d105-11ea-84d4-aabf9ef765c6.JPG)
### lalu bagian css login.component.css kodenya sebagai berikut.
### ![10](https://user-images.githubusercontent.com/62328072/88663422-c944ea80-d105-11ea-8b60-c6b078fd6feb.JPG)
### selanjutnya kita tambahkan form module ke dalam app.module.ts agar bisa memproses inputan pada form.
### ![11](https://user-images.githubusercontent.com/62328072/88663893-761f6780-d106-11ea-967e-3853561ec3a5.JPG)
### buka file login.component.ts disini kita akan menambahkan data dan fungsi untuk login ke aplikasi todo. tindakan ini bersifat sementara karena nantinya kita masuk ke bagain backend dan database.
### ![12](https://user-images.githubusercontent.com/62328072/88664431-4329a380-d107-11ea-8743-9672ce1f9b31.JPG)
### hasilnya
### ![13](https://user-images.githubusercontent.com/62328072/88666475-50945d00-d10a-11ea-8fb6-0ed503a35efb.JPG)
### Selanjutnya kita akan mengatur tampilan halaman todo, buka todo.component.html. kemudian ketikkan kode berikut.
### ![14](https://user-images.githubusercontent.com/62328072/88667031-0cee2300-d10b-11ea-861a-ac21d75c19e0.JPG)
### lalu bagian CSS pada todo.component.css
### ![15](https://user-images.githubusercontent.com/62328072/88667277-5a6a9000-d10b-11ea-8341-fa4dae09df23.JPG)
### hasilnya
### ![16](https://user-images.githubusercontent.com/62328072/88668334-aec23f80-d10c-11ea-9681-db8eba67f832.JPG)
### Selanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. Kita akan menggunakan komponen dialog material desain.Namun sebelum itu  kita buat dulu komponen baru untuk tambah data, dengan mengetikkan perintah berikut.
### `ng g c tambah-data`
### ![17](https://user-images.githubusercontent.com/62328072/88668964-7f600280-d10d-11ea-9bd5-b1e77551e1c7.JPG)
### setelah file nya terbentuk, kita atur tampilannya pada file tambah-data.component.html
### ![18](https://user-images.githubusercontent.com/62328072/88669515-2fce0680-d10e-11ea-8164-7b2cf9ef4bab.JPG)
### Untuk menampilkan dialog, maka kita tambahkan entryComponents pada app.module.ts dengan mengetik kode berikut.
### ![19](https://user-images.githubusercontent.com/62328072/88670404-3610b280-d10f-11ea-9b79-abcad8543df3.JPG)
### pada file todo.component.ts kita tambahkan kode berikut.
### ![20](https://user-images.githubusercontent.com/62328072/88670898-d961c780-d10f-11ea-9e86-2e0a5ac1a516.JPG)
### Sehingga tampilannya menjadi seperti ini.Fungsi buatKegiatan() memungkinkan untuk menampilkan dialog tambah-data yang sudah kita buat.
### ![21](https://user-images.githubusercontent.com/62328072/88671438-80defa00-d110-11ea-8a89-cc0688a09798.JPG)
## Tahap 2 membuat back end (codeigniter 4)
### pada tahap ini kita akan membuat back end dari aplikasi yang akan memuat CRUD
5. Install codeigniter 4
### Pertama download dulu coigniter 4 di https://codeigniter.com/download
### Kemudian extract hasil download tersebut dan ganti nama foldernya menjadi ci4_restApi
### Silahkan buka project rest api tersebut ke dalam kode editor favorit kalian. Untuk menjalankan project codeigniter, masuk dulu ke folder projectnya lalu klik kanan open terminal or cmd dan ketikkan perintah php spark serve
### Jangan lupa untuk mengganti CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development pada file .env (jika namanya env ubah menjadi .env)
### ![35](https://user-images.githubusercontent.com/62328072/88688815-eee0ec80-d123-11ea-9b44-4f8632eb7a00.JPG)
6. Koneksi ke database
### Sebelumnya silahkan buat databasenya terlebih dahulu, disini saya membuat database dengan nama rest_ci4 lalu di dalamnya saya buat sebuah tabel dengan nama todo yang memiliki 4 kolom(id[auto increment], judul, deskripsi, jadwal_selesai) jangan lupa juga untuk isi datanya.
### ![22](https://user-images.githubusercontent.com/62328072/88680914-34e58280-d11b-11ea-980c-4e7a0d95dd73.JPG)
### Kemudian buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti ini.
### ![23](https://user-images.githubusercontent.com/62328072/88683402-f3a2a200-d11d-11ea-8b6e-737cd6b83649.JPG)
7. Membuat Model
### Pada folder Models yang berlokasi di ci4_restApi\app\Models kita buat file baru dengan nama Mtodo.php kemudian isi dengan kode berikut.
### ![24](https://user-images.githubusercontent.com/62328072/88684206-cb677300-d11e-11ea-82b3-6706ebd6e1ba.JPG)
### Fungsi getTodo akan kita gunakan untuk mengambil data di dalam tabel, jika id nya kosong maka semua data akan ditampilkan, namun jika id nya ada maka akan ditampilkan data berdasarkan id.
8. Membuat controller
### Pada folder Controllers buat sebuah file dengan nama Todo.php yang akan kita jadikan sebagai controllernya. Setelah itu sesuaikan kodenya menjadi seperti berikut.
### ![25](https://user-images.githubusercontent.com/62328072/88684906-8d1e8380-d11f-11ea-8505-d13c551b676b.JPG)
### Disini kita menggunakan ResourceController sebagai parent dari controller yang memuat berbagai macam fungsi seperti edit, delete, dll. yang akan mempermudah kita dalam membuat CRUD.
### Kemudian variabel $format bertugas untuk mengatur format data yang ditampilkan dalam hal ini adalaj JSON. Saya juga membuat objek $mtodo agar bisa mengakses fungsi yang ada di dalam model Mtodo.php.
9. Mengatur resources todo
### Buka file Routes.php yang terletak di ci4_restApi\app\Config kemdudian tambahkan kode berikut ini dibawah `$routes->get('/', 'Home::index');` sehingga menjadi seperti berikut.
### ![26](https://user-images.githubusercontent.com/62328072/88685718-70cf1680-d120-11ea-8c2a-c12a19b4f95a.JPG)
### Kode diatas berfungsi untuk menangani resource controller.
10. Membuat fungsi tambah data
### Buka file Mtodo.php dan tambahkan fungsi berikut ini.
### ![27](https://user-images.githubusercontent.com/62328072/88686015-cd323600-d120-11ea-9d6c-a946a11b6295.JPG)
### Fungsi insertData berfungsi untuk melakukan insert/menambah data ke dalam database.
### Kemudian buka controller Todo.php yang berlokasi di ci4_restApi\app\Controllers dan tambahkan juga fungsi create untuk memanggil fungsi yang ada pada model sehingga bisa menambah data.
### ![28](https://user-images.githubusercontent.com/62328072/88686409-40d44300-d121-11ea-9957-e731a4c7993b.JPG)
11. Menambahkan fungsi show dan edit
### Masih di controller Todo.php tambahkan kode berikut.
### ![29](https://user-images.githubusercontent.com/62328072/88687071-ff906300-d121-11ea-8a07-395fbc829998.JPG)
### ![30](https://user-images.githubusercontent.com/62328072/88687084-01f2bd00-d122-11ea-9ec1-8583c8ed9751.JPG)
### Kode diatas bergungsi untuk manampilkan detail dari data berdasarkan id.
12. Menambah fungsi update
### Buka file model Mtodo.php kemudian tambahkan fungsi updateTodo untuk melakukan update pada data.
### ![31](https://user-images.githubusercontent.com/62328072/88687470-7fb6c880-d122-11ea-9c32-2a72e42201ae.JPG)
### Kemudian bukan file Todo.php dan tambahkan fungsi update berikut.
### ![32](https://user-images.githubusercontent.com/62328072/88687478-82b1b900-d122-11ea-96a2-028210ade4db.JPG)
13. Menambahkan fungsi delete
### Terakhir kita tambahkan fungsi untuk menghapus data, buka Mtodo.php dan tambahkan fungsi deleteTodo berikut.
### ![33](https://user-images.githubusercontent.com/62328072/88687968-1c796600-d123-11ea-88b9-09cd148d6fe9.JPG)
### Kemudian pada controllernya tambahkan fungsi delete.
### ![34](https://user-images.githubusercontent.com/62328072/88687978-1edbc000-d123-11ea-8f2f-8806c7ee5812.JPG)
## Tahap 3 integrasi angular dan codeigniter
### Setelah sebelumnya kita sudah membuat front end angular untuk tampilan dan backend codeigniter untuk rest apinya. Sekarang kita akan melakukan integrasi atau menggabungkan keduanya sehingga menghasilkan aplikasi todo yang memuat operasi CRUD dengan data yang disimpan pada database.
15. Koneksi ke rest api
### Sekarang kita akan coba untuk melakukan koneksi antara angular dengan rest api yang sudah kita buat.
### Karena kita masih menggunakan local server, maka perlu disediakan web server lokal dan yang akan kita gunakan adalah xampp.
### Kemudian pindahkan projek rest api yang sudah dibuat ke dalam folder htdocs di xampp kalian dan ganti namanya menjadi rest-api sehingga menjadi seperti ini.
### ![36](https://user-images.githubusercontent.com/62328072/88691111-9fe88680-d126-11ea-8bb9-7d7842e30c00.JPG)
### Lalu tambahkan module http client ke dalam app.module.ts.
### ![37](https://user-images.githubusercontent.com/62328072/88691532-2b621780-d127-11ea-82a8-e20327fbb60c.JPG)
### ![38](https://user-images.githubusercontent.com/62328072/88691544-2d2bdb00-d127-11ea-925f-ca4560789ec3.JPG)
### Selanjutnya buat api service pada angular dengan perintah berikut.
### `ng g service api`
### Maka akan terbentuk dua file yaitu api.service.ts dan api.service.spec.ts. Di dalam file api.service.ts tambahkan dan sesuaikan kodenya sehingga menjadi seperti ini.
### ![39](https://user-images.githubusercontent.com/62328072/88691948-b17e5e00-d127-11ea-86ee-5e55e1ff3133.JPG)
### apiUrl merupakan base url dari rest api yang sudah kita buat yang di dalamnya bisa mengakses fungsi CRUD, sedangkan fungsi baca() merupakan sebuah fungsi yang akan kita gunakan untuk membaca data dari api.
### Kemudian buka file todo.component.ts dan tambah dan sesauikan kodenya menjadi seperti ini.
### ![40](https://user-images.githubusercontent.com/62328072/88692467-484b1a80-d128-11ea-84ea-3dbd4e3680aa.JPG)
### fungsi getData() kita gunakan untuk mengambil atau membaca data dari api ke aplikasi angular yang kita buat.
16. Menampilkan data ke user interface
### Setelah front end dan backend berhasil kita integrasikan, sekarang kita tinggal menampilkan datanya ke dalam user interface yang sudah kita buat.
### Buka file todo.component.html dan sesuaikan kode yang ada menjadi seperti berikut.
### ![41](https://user-images.githubusercontent.com/62328072/88692798-af68cf00-d128-11ea-81a1-3fc80b2f013e.JPG)
17. Membuat fungsi insert data
### Buka file api.service.ts kemudian tambahkan fungsi simpan() dengan method http post untuk membuat data baru, sehingga fungsinya seperti berikut.
### ![42](https://user-images.githubusercontent.com/62328072/88693477-87c63680-d129-11ea-9459-f1e3b52a1045.JPG)
### Fungsi diatas akan memanggil method create yang sudah dibuat pada codeigniter 4 karena menggunakan ResourceController sebagai parent dari controller dalam pembuatan rest. Ada juga method show, edit, dan delete.
### Lalu buka `tambah-data.component.ts dan sesuaikan kodenya menjadi seperti berikut.
### ![43](https://user-images.githubusercontent.com/62328072/88693485-88f76380-d129-11ea-8d81-1ab66922db0b.JPG)
### Kita tambahkan fungsi insert untuk memanggil api dan melakukan penambahan data sesaui method pada api.
### Sekarang buka tambah-data.component.html kemudian tambahkan ngModel dan juga onclick sehingga menjadi seperti ini.
### ![44](https://user-images.githubusercontent.com/62328072/88693923-13d85e00-d12a-11ea-891f-0d1957dd3ce2.JPG)
18. Membuat fungsi edit data
### Buka kembali file api.service.ts dan tambahkan fungsi ubah seperti berikut.
### ![45](https://user-images.githubusercontent.com/62328072/88694491-d2947e00-d12a-11ea-9c6b-b019bbdf35ff.JPG)
### Fungsi diatas akan melakukan edit data sesuai dengan id data dan kita menggunakan method put.
### Lalu tambahkan fungsi editTodo pada file todo.component.ts untuk memunculkan dialog edit.
### ![46](https://user-images.githubusercontent.com/62328072/88694497-d3c5ab00-d12a-11ea-8ba9-9462bff42cc8.JPG)
### Dan jangan lupa di todo.component.html tambahkan trigger click pada button edit seperti ini.
### ![47](https://user-images.githubusercontent.com/62328072/88694498-d45e4180-d12a-11ea-8c58-ccb5dbc353e1.JPG)
### Selanjutnya buka tambah-data.component.ts dan sesuaikan fungsi insert menjadi seperti berikut.
### ![48](https://user-images.githubusercontent.com/62328072/88694500-d4f6d800-d12a-11ea-91e9-2ec521470cc0.JPG)
### ketika id nya kosong maka insert data baru, namun ketika idnya ada maka akan di update sesaui id.
19. Membuat fungsi hapus data
### Buka lagi file api.service.ts dan tambahkan fungs hapus dengan method delete by id seperti berikut.
### ![49](https://user-images.githubusercontent.com/62328072/88695166-b9400180-d12b-11ea-891e-61d35aaf2b5e.JPG)
### Terakhir di todo.component.ts tambahkan fungsi hapusTodo dengan paramter id sehingga seperti ini.
### ![50](https://user-images.githubusercontent.com/62328072/88695169-ba712e80-d12b-11ea-979f-143149600e84.JPG)
### Dan tambahkan trigger onclick pada button hapus di file todo.component.html
### ![51](https://user-images.githubusercontent.com/62328072/88695170-bb09c500-d12b-11ea-917b-fdb9808fb183.JPG)
### Kode diatas berfungsi untuk menghapus data berdasarkan id nya.