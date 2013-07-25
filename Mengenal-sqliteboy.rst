Mengenal SQLiteBoy
======================================================================

Apa yang Anda lakukan apabila membutuhkan data entri sederhana? 
Sebagai contoh, apabila mengelola keluar masuk barang gudang,
pada saat masuk barang, Anda mungkin ingin mencatatkan kode barang, 
nomor surat jalan dari supplier, jumlah barang masuk dan berbagai 
informasi lainnya. 

Cara yang cepat barangkali menggunakan spreadsheet seperti Microsoft 
Excel atau Apache OpenOffice Calc. Anda dapat membuat tabel master barang, 
kemudian tabel keluar masuk barang. Untuk setiap aktifitas, Anda cukup 
menambahkan ke tabel yang sesuai. Walau demikian, ketika data sudah 
membesar, butuh diolah, atau pencatatan perlu diserahkan ke pihak lain 
(yang tidak perlu mengetahui semua data), kesulitan mulai datang. Data 
yang besar akan menjadikan operasional menjadi lebih lambat dan 
tampilan menjadi rumit (dan mudah terjadi kecelakaan seperti tanpa 
sengaja menghapus baris/kolom/sel). Pengolahan mungkin membutuhkan 
fungsi yang rumit atau bahkan macro. Proteksi data juga tidaklah mudah 
untuk diterapkan. 

Anda mungkin dapat berpindah ke solusi lain seperti Microsoft Access 
atau Apache OpenOffice Base, yang lebih cocok. Tabel master dan keluar masuk 
barang dapat dibuat. Form untuk data entri juga dapat dibangun. 
Anda juga dapat mengimplementasikan proteksi data tertentu. 
Operasional tidak lagi lambat dan tampilan tidak lagi rumit, karena 
tidak semua data perlu ditampilkan sekaligus. Pengolahan data juga dapat 
dipermudah menggunakan berbagai fungsi yang telah disediakan. Walau 
demikian, ketika Anda membutuhkan akses data entri dari web 
(menggunakan komputer, tablet, atau ponsel), maka sekali lagi, 
kesulitan mulai datang. Microsoft Access atau Apache OpenOffice Base perlu 
diinstall ke komputer, agar solusi data entri bisa digunakan. 

Membangun sendiri program data entri berbasis web atau menggunakan 
paket program  ERP juga tentu bisa menjadi solusi. Tapi, Anda bisa bayangkan 
kerepotan dan biaya yang diperlukan. 

Maka, di sinilah SQLiteBoy hadir. Tentu saja, program ini jauh lebih 
sederhana dan tidak ada apa-apanya dibandingkan dengan spreadsheet dan 
program database yang dibahas sebelumnya, yang sejujurnya, telah 
menginspirasi hadirnya SQLiteBoy. Program ini juga lebih terbatas 
apabila dibandingkan dengan program yang dibangun sendiri ataupun 
paket program ERP, dimana Anda lebih bebas menyesuaikan dengan 
kebutuhan yang spesifik. 

Tapi, barangkali Anda ingin memberikan kesempatan kepada SQLiteBoy. 
Apabila Anda menggunakan Microsoft Windows, Anda bisa gunakan aplikasi 
standalone / portable / yang dapat dijalankan dari USB Flash Disk: 
http://tedut.com/sqliteboy.exe (satu file program +/- 4 MB; tidak ada 
instalasi apapun yang perlu dilakukan di sistem Anda; dapat dijalankan 
oleh user biasa). Cara pakainya juga sangat mudah: cukup klik ganda 
sqliteboy.exe dari Windows Explorer dan dialog untuk memilih file 
database akan ditampilkan (Anda dapat membuat database baru). Tidak 
perlu mengetikkan perintah di command prompt/terminal. 

Ketika dijalankan, SQLiteBoy akan membuat database baru (atau membuka 
database yang sudah ada), kemudian menjalankan fungsi web server (port 
11738 secara default), di mana selanjutnya, Anda cukup bekerja menggunakan 
web browser (komputer, tablet, ponsel) dari manapun Anda terhubung.

Apabila Anda memilih untuk menjalankan dari source code, maka Anda 
hanya membutuhkan python 2.x (versi 2.6 atau yang lebih baru), dan 
satu pustaka tambahan (web.py, python murni, http://webpy.org) terinstall 
di sistem. SQLiteBoy hanya terdiri dari satu file script python. Python 
sendiri tersedia untuk Windows, Mac dan Linux. Bahkan, di kedua sistem 
yang disebutkan terakhir, python umumnya telah tersedia secara default.

[[shot/home.png|frame|alt=Home]]


SQLite dan SQLiteBoy
======================================================================
Sesuai namanya, SQLiteBoy (http://www.sqliteboy.com) 
bekerja dengan database SQLite (http://www.sqlite.org), sebuah database 
satu file (tidak membutuhkan server) yang kaya fitur dan cepat. 
Kunjungilah situs SQLite untuk informasi selengkapnya. Pustaka python 
untuk SQLite telah disertakan ke dalam python versi 2.5. 

SQLiteBoy juga dapat berfungsi sebagai manager berbasis 
web untuk database SQLite Anda. Apabila menggunakan SQLiteBoy sebagai 
manager untuk database SQLite, Anda akan mendapatkan bonus berupa 
berbagai user-defined function (UDF) tambahan, di luar fungsi yang telah 
disediakan oleh SQLite. Hadirnya UDF ini, tidak akan memodifikasi 
database yang telah ada sebelumnya. SQLiteBoy tidak akan memodifikasi 
atau menambahkan apapun ke dalam database, tanpa sepengetahuan Anda.    


Keamanan file database
======================================================================
Karena berbasis web, maka pengguna tidak memiliki akses langsung ke 
file database SQLite yang digunakan (akses langsung ke file sistem server
tidak disediakan). 

Walau demikian, tersedia fitur Query, di mana perintah SQL dapat 
diberikan. Oleh karenanya, data, secara default, bisa diakses. Selain 
itu, SQLiteBoy juga bisa diakses lewat web browser (walaupun secara 
default hanya dari komputer yang menjalankan), tanpa adanya proteksi 
berupa user/password (SQLite tidak mengenal konsep user/password karena 
tidak bekerja menggunakan server). 

Untuk mengatasi kedua hal tersebut, SQLiteBoy menyediakan Extended 
Feature, yang ketika diaktifkan oleh Anda, akan menambahkan fitur user 
account (dengan level standard dan admin), proteksi berupa 
pembatasan hak query dan akses langsung ke tabel oleh user dengan 
level standard dan pengaturan komputer/hosts mana saja yang boleh 
mengakses web SQLiteBoy. 


Extended feature
======================================================================
Extended feature sepenuhnya opsional dan dapat diaktifkan atau 
dinonaktifkan oleh Anda. Apabila diaktifkan, maka SATU tabel tambahan 
akan dibuat
::

    _sqliteboy_ 
    
Anda dapat menghapus atau mengganti nama tabel ini, dan extended feature 
akan dinonaktifkan. Backuplah seperlunya, karena SEMUA data dari extended
feature disimpan pada tabel ini.

Selain fitur user account dan pengaturan hosts/akses, aktifasi 
Extended Feature juga akan menambahkan fitur form (data entri), report, 
files, notes, calculator, page, scripts dan lainnya yang akan kita bahas. 

Apabila extended feature diaktifkan, maka user harus selalu login 
untuk bekerja dengan SQLiteBoy. Username dan password default untuk 
admin adalah: admin. 


Pengaturan database
======================================================================
SQLiteBoy mendukung berbagai operasi pengaturan database berikut, 
tanpa perlu mengaktifkan extended feature. 

- Browse: menampilkan isi tabel dengan dukungan sorting pada nama 
  kolom (asc/desc), dengan limit pada jumlah baris yang ingin 
  ditampilkan. Anda dapat memilih lebih dari satu baris (multiple 
  selection), di mana baris-baris terpilih dapat dihapus atau diedit 
  sekaligus. Baris-baris yang terpilih akan dimaintain dalam session, 
  sehingga Anda tidak harus memilih ulang apabila Anda perlu melakukan 
  operasi lain terlebih dahulu. Bagaimana kalau terdapat data BLOB dalam 
  tabel? SQLiteBoy akan coba untuk mendeteksi, dan menyediakan link 
  download (raw data). Isi table dapat pula ditampilkan dalam halaman-halaman
  agar tidak diload sekaligus (jumlah baris per halaman dapat diatur).

- Create: membuat tabel dengan cara mudah. Untuk setiap kolom, Anda 
  bisa menentukan tipe, nilai default dan apakah merupakan primary key. 
  Nilai default bisa konstan ataupun non-konstan (seperti current_time, 
  current_timestamp). Jumlah primary key bisa lebih dari satu.  

- Query: menjalankan perintah SQL. Output dari perintah akan 
  ditampilkan secara otomatis dalam format yang bersesuaian. Sebagai 
  contoh, output dari perintah select akan ditampilkan dalam bentuk 
  tabel. Sementara, output dari perintah insert akan ditampilkan sebagai 
  bilangan apa adanya. Tentu saja, apabila terdapat kesalahan dalam 
  perintah, pesan kesalahan juga akan ditampilkan. Hasil dari query,
  apabila memungkinkan, dapat pula diekspor ke file CSV.

- Insert: menambahkan data ke dalam tabel. Apabila suatu kolom 
  memiliki nilai default, maka informasi ini akan ditampilkan (Anda 
  dapat memasukkan nilai sendiri, atau menggunakan default value 
  tersebut). Khusus untuk kolom bertipe BLOB, maka secara otomatis, 
  input berupa file upload akan ditampilkan. 

- Edit/Update: mengedit atau mengupdate data dalam tabel. Ini berlaku 
  untuk satu atau banyak baris. Sama seperti pada insert, edit/update 
  dapat pula bekerja dengan nilai default dan kolom bertipe BLOB (upload 
  dan download).

- Column: menambahkan kolom pada tabel, lengkap dengan tipe dan nilai 
  default. Anda dapat menambahkan beberapa kolom sekaligus. SQLite tidak 
  mendukung penghapusan/modifikasi kolom (setidaknya, pada saat program 
  ini dikembangkan). 

- Rename: mengubah nama 
  tabel 

- Empty: mengosongkan isi tabel, 
  tanpa menghapus tabel

- Drop: menghapus tabel dan 
  isinya

- Export: ekspor tabel ke file CSV, yang nantinya dapat dibuka, diantaranya
  dengan spreadsheet seperti Microsoft Excel atau Apache OpenOffice Calc

- Import: impor tabel dari file CSV, yang sebelumnya dibuat, diantaranya
  dengan spreadsheet seperti Microsoft Excel atau Apache OpenOffice Calc,
  atau dari file hasil ekspor

- Schema: menampilkan perintah sql yang digunakan untuk membuat table.
  Dapat pula digunakan untuk membuat tabel baru berdasarkan perintah tersebut.

- Copy: mengopi isi tabel satu ke tabel lainnya, apabila terdapat kolom
  yang identik (nama dan tipe). Apabila diperlukan, Anda dapat mengosongkan
  isi tabel tujuan terlebih dahulu (empty). 

- Vacuum: melakukan operasi vacuum pada database, yang akan membangun 
  ulang keseluruhan database. 


Beberapa screenshot:
[[shot/browse.png|frame|alt=Browse]]
[[shot/query.png|frame|alt=Query]]
[[shot/create.png|frame|alt=Create Table]]
[[shot/insert.png|frame|alt=Insert]]
[[shot/edit.png|frame|alt=Edit]]


User-defined function
======================================================================
Untuk mempermudah bekerja dengan query, berbagai user-defined function 
(UDF) ditambahkan sebagai bonus, tanpa extended feature perlu 
diaktifkan. Untuk membedakan dengan fungsi-fungsi yang hadir bersama 
SQLite, nama UDF diawali dengan
::

    sqliteboy_ 

Berbagai UDF ini dapat digunakan di Query, Form ataupun Report. 
Referensi dan daftar UDF dapat ditemukan di website SQLiteBoy, dan Anda 
dapat pula merequest apabila membutuhkan fungsi tertentu (walaupun tidak 
dapat dijanjikan bahwa request akan selalu dipenuhi).  

Semua UDF yang disediakan dapat dikategorikan sebagai berikut:
terbilang (dalam berbagai bahasa), pemformatan bilangan (dengan pemisah
ribuan dan desimal yang bisa diatur), lookup tabel dengan mudah, hash
(md5, sha1 dan lainnya), base64 (encoding dan decoding), acak, tambahan
fungsi tanggal/waktu, tambahan fungsi string, regular expression, dan 
berbagai utilitas. 


Extended feature: Form
======================================================================
Form merupakan data entri sederhana, yang akan tersedia apabila 
extended feature diaktifkan. Form dapat dibuat dengan sintaks berupa 
JSON (http://www.json.org). Subform sederhana juga didukung oleh 
SQLiteBoy.

Sebagaimana data entri pada umumnya, form dibangun dengan konsep 
berupa kolom/field yang terlibat, di mana kolom/field bisa diatur agar 
harus diisi (required), dapat dibaca saja (readonly), telah terisi 
nilai tertentu (default), bebas diisi atau user harus memilih (dalam 
bentuk combo box) dan lainnya. 

Apabila user harus memilih, maka sumber data dapat berupa nilai statik 
(python list) ataupun berupa hasil query. 

Sementara, nilai default, dapat berupa nilai statik ataupun hasil dari 
pemanggilan fungsi. 

Field pada form juga mendukung event onsave, yang memungkinkan kita untuk 
menjalankan SQL query dan menggunakan nilainya, sebelum data form 
diproses. Query tersebut dapat sangat kompleks dan mengandung 
pemanggilan fungsi bertingkat. Sebagai contoh, Anda ingin melakukan 
kalkulasi tertentu atas input dari user dan menggunakan hasil 
kalkulasinya.

Sebelum input dapat diproses lebih lanjut, kita dapat menentukan constraint, 
tentang nilai yang dianggap valid. Constraint dapat pula melibatkan 
pemanggilan fungsi. 

Anda dapat mengatur agar form digunakan untuk menambahkan, mengupdate, 
menghapus data, ataupun aksi lainnya. Seperti menulis ke berbagai table 
atau menjalankan berbagai query yang rumit setelah form diproses.

Tentu saja, kita bisa membatasi user mana saja yang boleh menjalankan 
suatu form, dengan pengaturan keamanan sederhana. 

Kita bisa membuat shortcut untuk form-form yang sering diakses, agar tidak 
perlu memilih dari daftar form. Cukup sekali klik saja pada shortcut. 

Form mendukung python handler, yang akan secara otomatis dipanggil, 
apabila tersedia untuk form tersebut. Python handler memudahkan integrasi
dengan sistem eksternal (sebagai contoh: sistem ERP). Selain itu, python
handler dapat pula berguna, sebagai contoh, dalam operasi database yang
kompleks, membaca dari/menulis ke device eksternal, dan lain sebagainya. 

Untuk referensi tentang kode form, kunjungilah situs web SQLiteBoy. 
Namun, sebagai gambaran, berikut adalah dua contoh sintaks form:

Contoh sederhana:
```json
{
  "title" : "My Form (Simple)",
  "info"  : "Form Information", 
  "data"  : [
              {
                "table"     : "table1",
                "column"    : "a"
              },
              {
                "table"     : "table1",
                "column"    : "d"
              },
              {
                "table"     : "table1",
                "column"    : "f"
              }
            ],
  "security" : {
                 "run" : ""
               }
    }
```

Contoh yang lebih kompleks:
```json
{
  "title" : "My Form 1",
  "info"  : "Form Information",
  "sub"   : [
              "table2",
              "a",
              [5,3],
              [
                ["b", "Column B", [ ["0", "NO"], ["1", "YES"] ], "1"],
                ["c", "Column C", "select a, b from table1", ""]
              ],
              "My Subform"
            ],
  "sql2"  : [
              "insert into table3(a, b, c, d, e) values($a, $b, $c, $d, $e)",
              "insert into table4(x) values($last_insert_rowid)"
            ],
  "data"  : [
              {
                "table"     : "table1",
                "column"    : "a",
                "label"     : "column a",
                "required"  : 1,
                "reference" : [ ["0", "NO"], ["1", "YES"] ],
                "default"   : "1"
              },
              {
                "table"     : "table1",
                "column"    : "b",
                "reference" : "select sqliteboy_randrange(1, 100000000000) as a, 'hello ' || sqliteboy_time() as b from _sqliteboy_"
              },
              {
                "table"     : "table1",
                "column"    : "c",
                "default"   : ["sqliteboy_md5", "hello"],
                "constraint": ["sqliteboy_len", 1, "= 32", ""],
                "onsave"    : "select sqliteboy_upper($value) as onsave"
              },
              {
                "table"     : "table1",
                "column"    : "d",
                "label"     : "d (incorrect larger than 100)",
                "required"  : 1,
                "constraint": ["", 0, "> 100", "must be larger than 100"]
              },
              {
                "table"     : "table1",
                "column"    : "e",
                "label"     : "e (correct larger than 100)",
                "required"  : 1,
                "constraint": ["sqliteboy_as_integer", 1, "> 100", "must be larger than 100"]
              },
              {
                "table"     : "table1",
                "column"    : "f"
              }
            ],
  "message"  : ["unknown result", "zero result", "success: $result"],
  "security" : {
                 "run" : ""
               }
}
```

Contoh screenshot dari form yang kedua adalah:
[[shot/x_form_run.png|frame|alt=Form Run (Extended)]]


Extended feature: Report
======================================================================
Report merupakan reporting/laporan sederhana, yang akan tersedia apabila 
extended feature diaktifkan. Report dapat dibuat dengan sintaks berupa 
JSON (http://www.json.org). 

Sebelum report dijalankan, user mungkin ingin memasukkan parameter 
tertentu, seperti tanggal awal, tanggal akhir atau kode barang. Agar 
hal ini dimungkinkan, report juga mendukung kolom/field sebagaimana 
halnya pada form, yang dibahas sebelumnya: dapat dibaca saja 
(readonly), telah terisi nilai tertentu (default), bebas diisi atau 
user harus memilih (dalam bentuk combo box) dan lainnya. 

Sama seperti pada form, apabila user harus memilih, maka sumber data 
dapat berupa nilai statik (python list) ataupun berupa hasil query. 
Nilai default juga dapat berupa nilai statik ataupun hasil dari 
pemanggilan fungsi.

Sebelum laporan dikerjakan, kita juga dapat menentukan constraint, 
agar laporan dapat dikerjakan dengan input/parameter yang dianggap 
valid. Sama seperti pada form, constraint juga dapat melibatkan 
pemanggilan fungsi. 

Berbeda dengan form, query melibatkan sintaks SQL, dapat sangat 
kompleks, yang memiliki relasi dengan kolom/field yang tersedia untuk 
diinput oleh user. 

Hasil dari query merupakan isi laporan. Dan, kita bebas untuk 
menentukan urutan kolom dalam laporan. 

Header dan footer juga dapat dibuat, yang masing-masing bisa lebih 
dari satu baris, dan untuk setiap barisnya, bisa lebih dari satu kolom. 
Header dan footer dapat berisikan teks statik, hasil dari query, gambar 
dan lainnya. 

Saat ini, format report yang didukung adalah HTML (default) dan CSV. 
Untuk HTML, tersedia pula versi printer friendly dari hasil laporan, 
yang siap diprint tanpa adanya menu program. Di masa depan, mari kita 
tambahkan format PDF.

Seperti pada form, kita bisa membatasi user mana saja yang boleh 
menjalankan suatu report, dengan pengaturan keamanan sederhana. 

Kita bisa membuat shortcut untuk report-report yang sering diakses, agar tidak 
perlu memilih dari daftar report. Cukup sekali klik saja pada shortcut. 

Report mendukung python handler, yang akan secara otomatis dipanggil, 
apabila tersedia untuk report tersebut. Python handler memudahkan integrasi
dengan sistem eksternal (sebagai contoh: sistem ERP). Selain itu, python
handler dapat pula berguna, sebagai contoh, dalam operasi database yang
kompleks, membaca dari/menulis ke device eksternal, dan lain sebagainya. 
Berbeda dengan form, nilai kembalian dari python handler akan menggantikan
hasil dari query. 

Untuk referensi tentang kode report, kunjungilah situs web SQLiteBoy. 
Namun, sebagai gambaran, berikut adalah contoh sintaks report:

```json
{
  "title" : "My Report",
  "info"  : "Report Information",
  "header": ["column a of table1", "e"],
  "sql"   : "select a.a as 'column a of table1', a.e from table1 a where a.a = $input_a_a and a.e > $a_e",
  "data"  : [
              {
                "key"       : "input_a_a",
                "label"     : "column a equals",
                "reference" : [ ["0", "NO"], ["1", "YES"] ],
                "default"   : "1"
              },
              {
                "key"       : "a_e",
                "label"     : "e (as integer) >",
                "constraint": ["sqliteboy_as_integer", 1, "> 0", "e must be integer"]
              }
            ],
  "headers"  : [
                  [
                      ["files.image", "31", {}],
                      ["", "My Report", {}]
                  ],
                  [
                      ["", "Date/Time", {}],
                      ["sql", "select sqliteboy_time3(sqliteboy_time()) as a", {}]
                  ],
                  [
                      ["", "User", {}],
                      ["sql", "select sqliteboy_x_user() as a", {}]
                  ],
                  [
                      ["", "column a equals", {}],
                      ["sql", "select $input_a_a as a", {}]
                  ],
                  [
                      ["", "e (as integer) >", {}],
                      ["sql", "select $a_e as a", {}]
                  ],
                  [
                      ["", "Rows", {}],
                      ["sql", "select $result_row_count as a", {}]
                  ]
               ],
  "security" : {
                 "run" : ""
               }
}
```

Contoh screenshot dari report tersebut adalah:
[[shot/x_report_run_1.png|frame|alt=Report Run Wizard (Extended)]]
[[shot/x_report_run_2.png|frame|alt=Report Run Result (Extended)]]
[[shot/x_report_run_3.png|frame|alt=Report Run Result Printer Friendly (Extended)]]


Extended feature: User account
======================================================================
User account akan tersedia apabila extended feature diaktifkan. 
Terdapat dua level user: admin (akses penuh) dan standard (akses 
terbatas). Anda dapat pula membuat lebih dari satu user dengan level 
admin. 

Setiap user yang login dapat mengganti password mereka sendiri. 

[[shot/x_users.png|frame|alt=Users (Extended)]]


Extended feature: Profile
======================================================================
Profile akan tersedia apabila extended feature diaktifkan. Dengan profile,
setiap user bisa mengatur profile masing-masing. 

Tersedia pula fitur user-defined profile, yang memungkinkan berbagai 
custom field pada profile user (ditentukan oleh admin atau script). 
Ini sangat berguna, sebagai contoh, apabila bekerja dalam lingkungan 
multi-company. 

[[shot/x_profile.png|frame|alt=Profile (Extended)]]


Extended feature: Files
======================================================================
Files akan tersedia apabila extended feature diaktifkan. Dengan files,
user dapat mengupload berbagai file yang dimiliki. Ukuran dan jumlah 
maksimum file untuk user standard bisa diatur oleh admin (admin sendiri
tidak dibatasi).  

Setelah file diupload, user dapat mengakses dengan melihat langsung 
di browser (apabila didukung) atau mendownload. Setiap file milik user 
satu tidak dapat diakses oleh user lainnya, kecuali telah dishare. 

Semua file yang telah diupload akan disimpan di dalam database. Tidak ada 
yang disimpan pada file sistem server. 

[[shot/x_files.png|frame|alt=Files (Extended)]]


Extended feature: Notes
======================================================================
Notes akan tersedia apabila extended feature diaktifkan. Dengan notes,
user dapat membuat aneka catatan sederhana, yang nantinya dapat digunakan 
sebagai SQL query (khusus admin), ataupun sebagai ekspresi calculator.

Jumlah notes per user tidak dibatasi. 

[[shot/x_notes.png|frame|alt=Notes (Extended)]]


Extended feature: Calculator
======================================================================
Calculator akan tersedia apabila extended feature diaktifkan. Dengan 
calculator, user dapat melakukan kalkulasi dengan ekspresi sederhana, 
dimana set karakter yang didukung adalah 0123456789.-+*/(), sepanjang
maksimal 36 karakter. 

[[shot/x_calculator.png|frame|alt=Calculator (Extended)]]


Extended feature: Page
======================================================================
Page akan tersedia apabila extended feature diaktifkan. Dengan page,
setiap user bisa memiliki satu halaman home page. Isi page dapat dibuat
dengan teks biasa, tanpa sintaks apapun. 

Pemformatan sederhana pada teks didukung. Kunjungilah situs web SQLiteBoy
untuk referensi page. 

[[shot/x_page.png|frame|alt=Page (Extended)]]


Extended feature: Hosts
======================================================================
Apabila extended feature diaktifkan, maka kita bisa mengatur 
komputer/host mana saja yang diijinkan untuk akses ke web SQLiteBoy. 
Tanpa extended feature, maka hanya komputer yang menjalankan SQLiteBoy 
saja (local), yang diijinkan untuk akses. 

[[shot/x_hosts.png|frame|alt=Hosts (Extended)]]


Extended feature: Scripts
======================================================================
Scripts akan tersedia apabila extended feature diaktifkan. Dengan scripts,
berbagai tabel (termasuk penambahan kolom-kolom untuk tabel yang telah ada), 
form, report atau profile dapat dibuat secara otomatis. 

Hal ini memungkinkan solusi berbasis SQLiteBoy dapat dideploy atau dishare
dalam bentuk script, yang dapat diupload dan dijalankan oleh admin. 

Script sendiri menggunakan kode berupa JSON (http://www.json.org) dan 
disimpan dalam satu file. 

[[shot/x_scripts_1.png|frame|alt=Scripts (Extended)]]
[[shot/x_scripts_2.png|frame|alt=Scripts Detail (Extended)]]


Extended feature: Backup
======================================================================
Backup akan tersedia apabila extended feature diaktifkan. Dengan backup,
seorang admin dapat mendownload keseluruhan file database, lengkap dengan
informasi tanggal/waktu dan nama database pada nama file backup, untuk
keperluan backup. 


Lain-lain
======================================================================
SQLiteBoy mencoba untuk datang sesederhana mungkin, di mana program 
akan selalu merupakan satu file python: sqliteboy.py.  

Tampilan/template builtin juga diusahakan agar dapat berjalan di berbagai 
browser. Template tersebut menggunakan HTML5 dan minim JavaScript, yang 
hanya digunakan untuk toggle select all dan konfirmasi penghapusan 
baris terpilih. Template ini datang dengan beberapa style (warna dan 
lainnya), yang dapat Anda pilih sesuai selera. 

Anda, tentu saja bisa membangun template sendiri, dengan 
membuat file sqliteboy.html di direktori aktif (contoh template bisa 
dimulai dari variabel T_BASE). 

Sedikit pernak-pernik ditambahkan, diantaranya adalah ukuran file 
database yang ditampilkan dalam format human readable (GB, MB, KB, B), 
dengan presisi tertentu. Load time juga ditampilkan, sebagai informasi 
semata. 

Seperti disebutkan sebelumnya, apabila Anda menggunakan Microsoft Windows
dan aplikasi standalone / portable sqliteboy.exe, Anda cukup klik ganda pada
sqliteboy.exe untuk menjalankan program. Akan tetapi, apabila Anda ingin 
mengatur port (default adalah 11738) atau lainnya, jalankanlah sesuai 
pola berikut
::

    sqliteboy.exe <database_file> [port]
    
    atau
    
    python sqliteboy.py <database_file> [port]
    (menggunakan source code)

    atau 
    
    python sqliteboy.py <database_file> [port] > LOGFILE 2>&1 &
    (menggunakan source code, pada Linux/Bash shell, dan ingin 
    menjalankan di background. Gunakanlah /dev/null sebagai LOGFILE
    apabila Anda tidak memerlukan log program.)

Contoh
::

    sqliteboy.exe a.db
    sqliteboy.exe a.db 8000
    
    atau 
    
    python sqliteboy.py a.db
    python sqliteboy.py a.db 8000


Open Source
======================================================================
SQLiteBoy merupakan program yang dilisensikan GPL dan oleh karenanya 
merupakan program free/open source. Anda dapat berkontribusi dalam 
bentuk apapun, termasuk kode, dokumentasi, translasi, ide, permintaan 
atau dana. 


Dukungan Komersial
======================================================================
Dukungan komersial (training, integrasi) disediakan oleh www.tedut.com. 


Terima kasih :)
