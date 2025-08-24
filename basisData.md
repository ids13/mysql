-basis data
basis di artikan tempat,gudang atau penyimpanan
data adalah representasi fakta dari duni nyata
CRUD(create,read,update,delete) ini adalah oprasi yang biasanya ada di dalam basis data

tujuan
speed : kecepatan mengambil data
space : efisien dalam ruang penyimpanan
accuracy : data yang akurat
availability : ketersediaan data
completeness : kelengkapan data
security : keamanan data
shareability : kemudahan berbagi data

bahasa basis data
sistem basis data merupakan prantara basis data dan pengguna
secara garis besar , dalam bahasa basis data terdapat dua jenis :

DDL(Data Definition Language) 
perintah perintah dalam bahasa basis data untuk membuat struktur bentuk dari basis data yang akan di buat

DML(Data Manipulation Language)
merupakan perintah dalam basis data untuk memanipulasi data setelah kita buat struktur basis datanya menggunakan DDL

jadi tahapanya kita menggunakan DDL dulu untuk membuat strukturnya, kemudian DML untuk mengolah datanya

Model data
merupakan konseptual untuk menggambarkan data,hubungan data , dan batasan data
ERD(entity Relationship Diagram) ini yang paling populer dalam model data

entity : merupakan individu yang mewakili data(fakta) yang nyata dan bisa di bedakan dari sesuatu yang lainnya
(untuk menentukan data entity harus lihat ruang lingkup nya)
contohnya data orang jika dalam ruang lingkup rumah sakit berarti ada pasien, perawat, dan dokter
attribute : karakter yang mendefinisikan data(entity)
contohnya data pasien yang memiliki attribute nomor pasien,nama pasien,alamat pasien. harus dalam ruang linkup rumah sakit. tidak perlu hobby,harta, kesukaan
relationshop : merupakan hubungan antar entity
contohnya dalam ruang lingkup rumah sakit relation entity pasien dan entity dokter adalah merawat

diagram
kotak : entity
oval : attribute
ketupat : relationsip
garis : link

contoh kasus toko online
entity : penjual,pembeli,barang

setiap entity perlu menentukan attribut key
pembeli : email
penjual : email
barang : SKU (nomor barang)

attribute,harus yang masuk ke ruang lingkup
pembeli : email,nama,alamat
penjual : email,nama
barang : SKU,nama,harga

tipe data
text : data karakter
number : angka
date,time,timestamp : tanggal,waktu,gabungan tanggal dan waktu
boolean : berisi benar(true) atau salah(false)

kardnalitas / derajat relasi
menunjukan jumlah entity yang dapat berelasi dengan entity lainnya
contoh satu penjula bisa berelasi dengan satu entity barang atau lebih,atau bahkan tidak ada
-one to one
entity A hanya bisa berhubungan dengan entity B dengan satu relasi, begitu pun sebaliknya
-one to many
entity A bisa berhubungan banyak dengan entity B. tapi tidak sebalik nya
-many to one
kebalikan dari one to many,entity A hanya bisa berhubungan dengan satu entity B,tapi tidak sebaliknya.entity B bisa berelasi banyak ke entity A.
-many to many 
entity A bisa berelasi dengan banyak entity B,begitu pun sebalik nya

contoh:
penjual : email,nama,alamat
pembeli : email,nama
barang : SKU,nama,Harga
relasi pembeli ke barang adalah membeli
relasi penjual ke barang adalah menjual

menentukan attribute foreign key
attribute key(primary key) adalah attribute kunci yang merepresentasikan entity.
sedangkan foreign key adalah attribute key yang digunakan sebagai lookup(melihat) ke entity pemilik relasi.
sederhananya adalah kunci asing yang di gunakan sebagai penghubung antar tabel

menentukan derajat relasi.
pada kasus pembeli relasinya many to many. satu pembeli bisa membeli banyak barang dan satu barang bisa di beli oleh banyak pembeli
pada kasus penjula one to many. satu barang hanya boleh di jual oleh satu penjual, dan satu penjual bisa menjual banyak barang

melengkapi attribut tambahan 
bukan hanya entity yang memiliki attribute. Relasi pun bisa memiliki attribut.
misalnya di relasi membeli bisa di tambah attribut jumlah

implementasi one to one
- jika entity menggunakan attribute key dengan nilai sama, bisa gunakan attribute key di tiap entity sebagai acuan relasi
- entity memiliki attribute key yang berbeda,perlu attribute foreign key di entity yang lebih "lemah",foreign key ini harus bersifat unik
(lebih lemah maksudnya dia tidak bisa ada jikan entiti kuatnya tidak ada , contohnya dompet tidak bisna ada jika pembeli tidak ada, berarti dompet lebih lemah dari pembeli)
contoh 
pembeli : email,nama,alamat
dompet  : email,saldo
email pada dompet ini (sama) bisa di gunakan sebagai acuan saling berelasi
pembeli : email,nama,alamat
dompet  : id,saldo,email pembeli
jika di dompet,hanya ada id dan saldo,kita tambahkan attribute email pembeli untuk berelasi(ini harus bersifat unik)

implementasi one to many/many to one.
implementasinya tergantung relasinya,
- jika terdapat attribute deskriptif perlu tabel baru
- jika tidak ada attribute deskriptif, tidak perlu tabel baru.hanya butuh attribute foreign key di entity yang bersifat many
contoh
barang  :sku,nama,harga
penjual :email,nama
menjual(ini relasi) :sku,email,jumlah 
jumlah adalah attribut deksriptif di relasi menjual, jadi harus di buat tabel baru
barang  :sku,nama,harga,email penjual
penjual :email,nama
"email penjual" adalah attribut foreign key yang di tambahkan ke entity yang bersifat many(karena beberapa barang bisa memiliki email yang sama)bedanya jika di one to one emailnya harus bersifat unik

implementasi many to many
ini di implementasikan dalam bentuk relasi antar tabel,di tabel tersebut terdapat semua attribute foreign key dari semua entity yang berelasi.
pembeli :email,nama,alamat
membeli :email,sku,jumlah
barang  :sku,nama,harga,email penjual
email dan sku di relasi membeli adalah foreign key dari tabel pembeli dan barang

weak entity 
adalah entity yang tidak bisa berdiri sendiri,contohnya entity dompet,tidak bisa berdiri tanpa adanya pembeli,atau jika alamat di pisahkan menjadi table baru, ini adalah weak entity. di gambarkan dengan dua kali kotak
dompet  :email,saldo
alamat  :kode,jalan,kota,provinsi,email
pembeli :email,nama,alamat
"email" di tabel alamat bersifat one to many, karena satu pemeli bisa memiliki banyak alamat

sub entity
bisa terjadi karena adanya beberapa entity yang lebih detail,contohnya entity barang.
entity barang laptop dan baju memiliki kesamaan yaitu barang namun terdapat perbedaan di bagian detailnya
laptop  : ram,cpu,hdd
baju    : ukuran,warna,bahan
digambarkan dengan segitiga terbalik ISA = "is a ..."
contoh
barang          :sku,nama,harga,email penjual
barang laptop   :sku,cpu,ram,hdd 
barang baju     :sku,ukuran,nama
attribut sku sifat relasinya one to one

unary relationship
relasi antara entitas dengan entitas dirinya sendiri
misalnya fitur referal(member get member). ini biasanya bersifat one to many
contoh
pembeli : email,nama,alamat,email referal
karena relasinya one to many,cukup tambahkan foreign key(email referal)

multi entity relationshop
relasi yang terjadi  terhadap lebih dari dua entitas
misalnya menambahkan bank di relasi "pembeli membeli barang"
contoh
pembeli :email,nama,alamat
membeli :email,sku,kode bank,jumlah
barang  :sku,nama,harga,email penjual
bank    :kode bank,nama
bagian relasi di buat table tersendiri dan menyimpan semua foreign key(pembeli,barang,bank)
jumlah pada relasi membeli merupakan attribut tambahan


redundant relationship (relasi ganda)
relasi antar entitas yg lebih dari satu.contohnya relasi pembeli dan barang. misal kita tambahkan menyukai barang
artinya tidak hanya membeli dan menyukai.relasinya harus di buat tabel karena many to many.
contoh:
pembeli     :email,nama,alamat
membeli     :email,sku,jumlah
menyukai    :email,sku
barang      :sku,nama,harga,email penjual

diagram relationship
zero or one     : |o--
one             : ||--
zero or many    : }o--
one or many     : }|--

attribute key
nilai yang digunakan sebagai identitas baris,yang sifatnya unik(biasanya di sebut juga primary key)
attribute key milik entitas lain yang di simpan sebagai attribut entitas lain di sebut "foreign key"

simple attribute
attribute yang tidak bisa di uraikan
composite attribute
attribut yang masih bisa di uraikan
contohnya jika kolom alamat berisikan kombinasi jalan,kota,provinsi,negara.ini bisa di bilang composite attribute,karena masih bisa di uraikan jadi beberapa attribute
contoh
"jalan bangka no 10 kota bandung jawabarat indonesia"

single value
attribute yang memiliki satu nilai
multi value
attribute yang memiliki lebih dari satu nilai
contohnya jika kode barang, semua di gabung dalam satu kolom
"p001,p002,p003"

mandatory attribute
attribute yang wajibn diisi/tidak boleh kosong (NULL)

derived attribute
derived attribute (attribute turunan) adalah attribute yang nilainya di peroleh dari hasil pengolahan atribute lain
contohnya total harga,total berat.

attribute key
-super key
satu atau lebih attribut yang membedakan stiap baris secara unik
misalnya kode produk
-candidate key
kumpulan attribut MINIMAL yang dapat membedakan setiap baris secara unik
misalnya kode produk dan nama produk(nama produk,jika bisa di jamin tidak boleh di buat lebih dari satu kali(data sama))
-primary key
key utama yang merepresentasikan baris secara unik
contohnya kode produk

NORMALISASI 

Bentuk normal basis data ke 1
-tiap kolom tidak boleh menyimpan data lebih dari satu (tidak boleh multivalue attribute)
-tidak ada kolom duplikat/ganda (contohnya produk1,produk2,produk3)
-tidak ada baris duplikat/ganda (beberapa baris(ke samping)memiliki niat yang sama)
-tidak ada attribut turunan (contohnya total harga,total berat,total....)

Bentuk normal basis data ke 2
-harus sudah dalam bentuk normal basis data ke 1 
-buat tabel terpisah untuk nilai nilai yang berulang pada beberapa baris (contohnya id order dan id produk yang berulang)
-tambahkan "primary key" pada setiap tabel
-hubungkan menggunakan "foreign key"
nama penjual di tabel produk tidak bergantung pada id produk
nama pembeli dan alamat di tabel order tidak bergantung pada id order

ketergantungan fungsionalitas
jika attribute B ketergantungan fungsinalitas dengan attribut A, maka A --> B
biasanya A adalah attribute key dan B bukan.

Bentuk normal basis data ke 3
pindahkan kolom yang tidak tergantung ke key, menjadi tabel lain
gunanya jika terjadi perubahan pada kolom,tidak perlu melakukan perubahan banyak data (karena data bisa jadi tidak konsisten)
contohnya penjual, pembeli,alamat pengirim
bisa dengan cara "penambahan id",sebenarnya bisa saja kita tentukan dari nama kolomnya dengan catatan harus "unik"

DENORMALISASI

normalisasi data di gunakan untuk membbuat model basis data yang baik, sebenarnya ini hanyalah petunuj saja.
dalam keadaan tertentu kita bisa melanggar ini. pelanggaran normalisasi data di sebut denormalisasi data. tujuannya untuk mendapatkan "performa yang lebih baik".dengan konsekuiensi stiap terjadi perubahan data, makan semu data harus di oprasikan ulang

derived attribute(attribut turunan)
jika proses pencarian data harus melakukan terlebih dahulu kalkulasi ini akan merepotkan.contohnya jika ingin mencari data total belanja di atas 1 juta.
contoh 
menambahkan "produk total" di tabel relasi membeli
menambahkan "total harga,total berat,total belanja,total tagihan" di tabel oreder

attribut tambahan
untuk mempercepat proses pencarian
contoh jika ingin mencari semua order atas nama tertentu,di table order -> kode alamat -> tabel alamat ->kode pembeli -> tabel pembeli (ini akan memperlambat proses pencarian)
akan lebih mudah jika kita menambahkan kode penjual dan kode pembeli di tabel order

summary table
adalah tabel hasi dari pengolahan(rekapitulasi) data dari tabel master/detail/asli.
misalnya jika ada fitur laporan penjualan bulanan,ini akan memberatkan karena setiap di panggil. harus melakukan rekapitulasi terlebih dahulu.akan lebih mudah jika di buat summary table.
contoh
summary : kode penjual,bulan,total penjualan

attribute pencarian
melakukan pencarian menggunakan jenis kriteria.misalnya kita ingin mencari produk tanpa perduli huruf besar kecilnya. dalam kasus ini kita bisa menambahkan attribut "nama produk lower" di mana isinya adalah salinan dari nama produk dengan menggunakan huruf kecil.

immutable dan mutable tabel
rata rata data yang kita buat bersifat mutable(bisa di rubah).namun pada beberapa kasus kadang kita perlu memasukan data bersifat immutable(tidak bisa di rubah).misalnya pada tabel order idelanya ini bersifat immutable. karen jika ada perubahan harga atau nama itu berlaku di masa berikutnya jangan sampai berpengaruh ke orderan yang sudah di buat.
bentuk ummutable biasanya berupa duplikat dari data master.

APLIKASI BASIS DATA
cara paling sederhana menggunakan aplikasi spreadsheet seperti excel,google docs
ini hanya cocok jika menyimpan data kecildan hanya di gunakan pengguna(user)
jika menggunakan data besar dan bisa di akses non user ,kita perlu system basis data berbasis server
system basis data berbasis server
aplikasi yang hanya bertugas sebagai server(melayani permintaan klien)
jenis inin biasanya tidak memiliki tampilan user, untuk berinteraksi menggunakan bahasa intruksi.
sql(structur query language) adalah bahasa intruksi paling populer. berisikan
DDL(data definition language) membuat struktur basis data
DML(data manipulation language) mengelola basis data

DBMS(data base management system)
myslq, populer opensource
postgresql, banyak di gunakan perusahaan besar
oracle, berbayar
sqlserver , milik microsoft


