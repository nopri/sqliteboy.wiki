Mengenal SQLiteBoy
=====

Apa yang Anda lakukan apabila membutuhkan data entri sederhana? 
Sebagai contoh, apabila mengelola keluar masuk barang dari gudang, 
Anda mungkin ingin mencatatkan kode barang, nomor surat jalan dari 
supplier, jumlah barang masuk dan berbagai informasi lainnya. 

Cara yang mudah barangkali menggunakan spreadsheet seperti Microsoft 
Excel atau OpenOffice Calc. Anda dapat membuat tabel master barang, 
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
atau OpenOffice Base, yang lebih cocok. Tabel master dan keluar masuk 
barang dapat dibuat. Form untuk data entri juga dapat dibangun. 
Anda juga dapat mengimplementasikan proteksi data tertentu. 
Operasional tidak lagi lambat dan tampilan tidak lagi rumit, karena 
tidak semua data perlu ditampilkan sekaligus. Pengolahan data juga dapat 
dipermudah menggunakan berbagai fungsi yang telah disediakan. Walau 
demikian, ketika Anda membutuhkan akses data entri dari web 
(menggunakan komputer, tablet, atau ponsel), maka sekali lagi, 
kesulitan mulai datang. Microsoft Access atau OpenOffice Base perlu 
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
Apabila Anda menggunakan Windows, Anda bisa gunakan aplikasi 
standalone / portable / yang dapat dijalankan dari USB Flash Disk: 
http://tedut.com/sqliteboy.exe (satu file program +/- 4 MB; tidak ada 
instalasi apapun yang perlu dilakukan di sistem Anda; dapat dijalankan 
oleh user biasa). Cara pakainya juga sangat mudah: cukup klik ganda 
sqliteboy.exe dari Windows Explorer dan dialog untuk memilih file 
database akan ditampilkan (Anda dapat membuat database baru). Tidak 
perlu mengetikkan perintah di terminal. 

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


SQLite dan SQLiteBoy
=====
Sesuai namanya, SQLiteBoy (https://github.com/nopri/sqliteboy) 
bekerja dengan database SQLite (http://www.sqlite.org), sebuah database 
satu file (tidak membutuhkan server) yang kaya fitur dan cepat. 
Kunjungilah situs SQLite untuk informasi selengkapnya. Pustaka python 
untuk SQLite telah disertakan ke dalam python versi 2.5. 

SQLiteBoy juga dapat berfungsi sebagai manager atau client berbasis 
web untuk database SQLite Anda. Apabila menggunakan SQLiteBoy sebagai 
manager untuk database SQLite, Anda akan mendapatkan bonus berupa 
berbagai user-defined function (UDF) tambahan, di luar yang telah 
disediakan oleh SQLite. Hadirnya UDF ini, tidak akan memodifikasi 
database yang telah ada sebelumnya. SQLiteBoy tidak akan memodifikasi 
atau menambahkan apapun ke dalam database, tanpa sepengetahuan Anda.    


Keamanan file database
=====
Karena berbasis web, maka pengguna tidak memiliki akses langsung ke 
file database SQLite yang digunakan. 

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
level standard dan pengaturan komputer/host mana saja yang boleh 
mengakses web SQLiteBoy. 

Aktifasi Extended Feature juga akan menambahkan fitur form (data 
entri), report dan lainnya yang akan kita bahas berikut. 


Extended feature
=====
Extended feature sepenuhnya optional dan dapat diaktifkan atau 
dinonaktifkan oleh Anda. Apabila diaktifkan, maka SATU tabel tambahan 
akan dibuat: \_sqliteboy\_. Anda dapat menghapus tabel ini, dan extended 
feature akan dinonaktifkan. 

Semua pengaturan user, host yang diijinkan untuk akses, form, report 
dan lainnya disimpan pada tabel \_sqliteboy\_ ini. Oleh karena itu, 
backuplah seperlunya, apabila extended feature ingin dinonaktifkan. 

Apabila extended feature diaktifkan, maka user harus selalu login 
untuk bekerja dengan SQLiteBoy. Username dan password default untuk 
admin adalah: admin. 


Pengaturan database
=====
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
download (raw data). 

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

- Rename: mengubah nama tabel. 

- Drop: menghapus tabel

- Create: membuat tabel dengan cara mudah. Untuk setiap kolom, Anda 
bisa menentukan tipe, nilai default dan apakah merupakan primary key. 
Nilai default bisa konstan ataupun non-konstan (seperti current_time, 
current_timestamp). Jumlah primary key bisa lebih dari satu.  

- Query: menjalankan perintah SQL. Output dari perintah akan 
ditampilkan secara otomatis dalam format yang bersesuaian. Sebagai 
contoh, output dari perintah select akan ditampilkan dalam bentuk 
tabel. Sementara, output dari perintah insert akan ditampilkan sebagai 
bilangan apa adanya. Tentu saja, apabila terdapat kesalahan dalam 
perintah, pesan kesalahan juga akan ditampilkan. 

Beberapa screenshot:
[[shot/home.png|frame|width=750px|alt=Home]]
[[shot/query.png|frame|width=750px|alt=Query]]
[[shot/browse.png|frame|width=750px|alt=Browse]]
[[shot/create.png|frame|width=750px|alt=Create Table]]
[[shot/insert.png|frame|width=750px|alt=Insert]]
[[shot/edit.png|frame|width=750px|alt=Edit]]


User-defined function
=====
Untuk mempermudah bekerja dengan query, berbagai user-defined function 
(UDF) ditambahkan sebagai bonus, tanpa extended feature perlu 
diaktifkan. Untuk membedakan dengan fungsi-fungsi yang hadir bersama 
SQLite, nama UDF diawali dengan sqliteboy_. 

Berbagai UDF ini dapat digunakan di Query, Form ataupun Report. 
Referensi UDF dapat dibaca di website SQLiteBoy, dan Anda dapat pula 
merequest apabila membutuhkan fungsi tertentu (walaupun tidak dapat 
dijanjikan bahwa request akan selalu dipenuhi).  

Contoh-contoh UDF yang telah diimplementasikan pada versi 0.17: 
sqliteboy_strs(s), sqliteboy_as_integer(s), sqliteboy_as_float(s), 
sqliteboy_len(s), sqliteboy_md5(s), sqliteboy_sha1(s), 
sqliteboy_sha224(s), sqliteboy_sha256(s), sqliteboy_sha384(s), 
sqliteboy_sha512(s), sqliteboy_b64encode(s), sqliteboy_b64decode(s), 
sqliteboy_randrange(a, b), sqliteboy_time(), sqliteboy_lower(s), 
sqliteboy_upper(s), sqliteboy_is_valid_email(s), 
sqliteboy_normalize_separator(s, separator, remove_space, unique), 
sqliteboy_x_user(). 


Extended feature: Form
=====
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

Sebelum data disimpan, kita dapat menuliskan constraint, 
tentang nilai yang dianggap valid. Constraint dapat pula melibatkan 
pemanggilan fungsi. 

Tentu saja, kita bisa membatasi user mana saja yang boleh menjalankan 
suatu form, dengan pengaturan keamanan sederhana. 

Field pada form juga mendukung event onsave, yang memungkinkan kita untuk 
menjalankan SQL query dan menggunakan nilainya, sebelum data form 
disimpan. Query tersebut dapat sangat kompleks dan mengandung 
pemanggilan fungsi bertingkat. Sebagai contoh, Anda ingin melakukan 
kalkulasi tertentu atas input dari user dan menyimpan hasil 
kalkulasinya.

Ingin menulis ke berbagai table atau menjalankan query yang rumit 
setelah form disimpan? Jangan khawatir karena fitur tersebut juga 
didukung.

Untuk referensi tentang kode form, kunjungilah situs web SQLiteBoy. 
Namun, sebagai gambaran, berikut adalah dua contoh sintaks form:

Contoh sederhana:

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

Contoh yang lebih kompleks:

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

Contoh screenshot dari form yang kedua adalah:
[[shot/x_form_run.png|frame|width=750px|alt=Form Run (Extended)]]


Extended feature: Report
=====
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

Sebelum laporan dikerjakan, kita juga dapat menuliskan constraint, 
agar laporan dapat dikerjakan dengan input/parameter yang dianggap 
valid. Sama seperti pada form, constraint juga dapat melibatkan 
pemanggilan fungsi. 

Berbeda dengan form, query melibatkan sintaks SQL, dapat sangat 
kompleks, yang memiliki relasi dengan kolom/field yang tersedia untuk 
diinput oleh user. 

Hasil dari query merupakan isi laporan. Dan, kita bebas untuk 
menentukan urutan kolom dalam laporan. 

Seperti pada form, kita bisa membatasi user mana saja yang boleh 
menjalankan suatu report, dengan pengaturan keamanan sederhana. 

Saat ini, format output report adalah HTML. Namun, di masa depan, mari 
kita tambahkan format seperti PDF, CSV dan lainnya. 

Untuk referensi tentang kode report, kunjungilah situs web SQLiteBoy. 
Namun, sebagai gambaran, berikut adalah contoh sintaks report:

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
      "security" : {
                     "run" : ""
                   }
    }

Contoh screenshot dari report tersebut adalah:
[[shot/x_report_run_1.png|frame|width=750px|alt=Report Run Wizard (Extended)]]
[[shot/x_report_run_2.png|frame|width=750px|alt=Report Run Result (Extended)]]


Extended feature: User account
=====
User account akan tersedia apabila extended feature diaktifkan. 
Terdapat dua level user: admin (akses penuh) dan standard (akses 
terbatas). Anda dapat pula membuat lebih dari satu user dengan level 
admin. 

Setiap user yang login dapat mengganti password mereka sendiri. 

[[shot/x_users.png|frame|width=750px|alt=Users (Extended)]]


Extended feature: host allowed
=====
Apabila extended feature diaktifkan, maka kita bisa mengatur 
komputer/host mana saja yang diijinkan untuk akses ke web SQLiteBoy. 
Tanpa extended feature, maka hanya komputer yang menjalankan SQLiteBoy 
saja (local), yang diijinkan untuk akses. 

[[shot/x_hosts.png|frame|width=750px|alt=Hosts (Extended)]]


Lain-lain
=====
SQLiteBoy mencoba untuk datang sesederhana mungkin, di mana program 
akan selalu merupakan satu file script python (sejauh mata bisa 
memandang :). 

Tampilan/theme builtin juga diusahakan agar dapat berjalan di berbagai 
browser. Theme tersebut menggunakan HTML5 dan minim JavaScript, yang 
hanya digunakan untuk toggle select all dan konfirmasi penghapusan 
baris terpilih. Anda, tentu saja bisa membangun theme sendiri, dengan 
membuat file sqliteboy.html di direktori aktif (contoh theme bisa 
dimulai dari variabel T_BASE). 

Sedikit pernak-pernik ditambahkan, diantaranya adalah ukuran file 
database yang ditampilkan dalam format human readable (GB, MB, KB, B), 
dengan presisi tertentu. Load time juga ditampilkan, sebagai informasi 
semata. 

Port default untuk SQLiteBoy adalah 11738. Anda bisa menjalankan di 
port lain, sesuai pola berikut:

    sqliteboy.exe <database_file> [port]
    
    atau
    
    python sqliteboy.py <database_file> [port]

Contoh:

    sqliteboy.exe a.db
    sqliteboy.exe a.db 8000
    
    atau 
    
    python sqliteboy.py a.db
    python sqliteboy.py a.db 8000


Open Source
=====
SQLiteBoy merupakan program yang dilisensikan GPL dan oleh karenanya 
merupakan program free/open source. Anda dapat berkontribusi dalam 
bentuk apapun, termasuk kode, dokumentasi, translasi, ide, permintaan 
atau dana. 


Dukungan Komersial
=====
Dukungan komersial (kustomisasi, integrasi, training) disediakan oleh 
www.tedut.com. 


Terima kasih :)
