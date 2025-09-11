
# MYSQL

> database client -> database management--->database file

**database client** adalah aplikasi untuk berkomunikasi dengan dbms,biasanya dbms sudah menyediakan database client sederhana.
mayoritas DBMS menyimpan data di file,walau ada juga yang menyimpan di RAM.  

**sql (structured query languange)** merupakan bahasa yang di gunakan untuk mengirim perintah DBMS.  

**MySql** adalah DBMS relational opensource, enterprise yang berbayar dan community yg gratis.perbedaannya hanya versi enterprise adalah versi improvment dari versi community dengan penambahan support dan monitoring
MariaDB sebenarnya adalah fork dari Mysql.

Menyalakan service Mysql di windows :

 > run -> services.msc -> cari mysql -> start
setting environtment
edit environtment variable -> path (system variable) -> new -> tambahakan path mysql

**mysql client** adalah aplikasi berbasis terminal yg di sediakan mysql untuk berkomunikasi dengan mysql server. namanya "*mysql.exe*"  
**mysql workbench** adalah aplikasi mysql client berbasis desktop.  

single quote : ini untuk string value
contoh
select * from murids where nama = 'alice'
double quote : ini untuk string objek database seperti table,colom,database
contoh select * from "murids" where "nama" = 'alice'

## TIPE DATA
### Data NUMBER  
#### Integer : bilangan bulat
| Type      | Storage (Bytes) | Minimum Value Signed       | Minimum Value Unsigned | Maximum Value Signed      | Maximum Value Unsigned     |
| --------- | --------------- | -------------------------- | ---------------------- | ------------------------- | -------------------------- |
| TINYINT   | 1               | -128                       | 0                      | 127                       | 255                        |
| SMALLINT  | 2               | -32,768                    | 0                      | 32,767                    | 65,535                     |
| MEDIUMINT | 3               | -8,388,608                 | 0                      | 8,388,607                 | 16,777,215                 |
| INT       | 4               | -2,147,483,648             | 0                      | 2,147,483,647             | 4,294,967,295              |
| BIGINT    | 8               | -9,223,372,036,854,775,808 | 0                      | 9,223,372,036,854,775,807 | 18,446,744,073,709,551,615 |

*"gunakan unsign jika datanya tidak ingin -(minus)"*  
#### Floating point : bilangan pecahan

| Type   | Length in Bytes | Minimum Value (Signed)   | Maximum Value (Signed)   | Minimum Value (Unsigned) | Maximum Value (Unsigned) |
| ------ | --------------- | ------------------------ | ------------------------ | ------------------------ | ------------------------ |
| FLOAT  | 4               | -3.402823466E+38         | -1.175494351E-38         | 1.175494351E-38          | 3.402823466E+38          |
| DOUBLE | 8               | -1.7976931348623157E+308 | -2.2250738585072014E-308 | 0                        | 1.7976931348623157E+308  |
#### Decimal : bilangan bulat
ini data number tipe khusus yang bisa di tentukan julah prescision dan scalenya
| DECIMAL      | MIN     | MAX    |
| ------------ | ------- | ------ |
| DECIMAL(5,2) | -999.99 | 999.99 |
| DECIMAL(5,0) | -99999  | 99999  |
| DECIMAL(3,1) | -99.9   | 99.9   |
| DECIMAL(3)   | -999    | 999    |

*pada record pertama 5 adalah panjangnya dan 2 adalah komanya*
#### Number attribute
Attribut|penjelasan
-|-
TYPE(N)|dimana "TYPE" adalah tipe data dan "N" adalah panjang data contoh INT(3) datanya 555
ZEROFILE|artinya jika data yang dimasukan tidak maksimal maka sisanya akan di ganti angkan 0, contoh INT(3) ZEROFILL di datanya 7 maka akan jadi 007  
### Data String
#### Char dan Varchar
tipe data string di mysql CHAR dan VARCHAR
panjang maksimalnya 65535 karakter.
| VALUE      | CHAR(4) | STORAGE REQUIRED | VARCHAR(4) | STORAGE REQUIRED |
| ---------- | ------- | ---------------- | ---------- | ---------------- |
| ''         | '    '  | 4 bytes          | ''         | 1 bytes          |
| 'ab'       | 'ab  '  | 4 bytes          | 'ab'       | 3 bytes          |
| 'abcd'     | 'abcd'  | 4 bytes          | 'abcd'     | 5 bytes          |
| 'abcdefgh' | 'abcd'  | 4 bytes          | 'abcd'     | 5 bytes          |

varchar lebih sering di gunakan karenan bisa menyeseuaikan ukurannya.varchar 1 bytes lebih besar karena butuh data informasi untuk di gunakna internal penggunaan si "varchar"nya.
contoh
untuk nama varchar(100),karenan akan menyesuaikan ukurannya
#### Text
Berbeda dengan CHAR dan VARCHAR yang maksismunya bisa di tentukan,TEXT sudah memiliki maksimum panjangnya
| TYPE       | MAXIMUM                     |
| ---------- | --------------------------- |
| TINYTEXT   | 255 karakter(~ 256 bytes)   |
| TEXT       | 65535 karakter (~ 64 kb)    |
| MEDIUMTEXT | 16777215 karakter(~ 16 mb)  |
| LONGTEXT   | 4294967295 karakter(~ 4 gb) |
#### Enum
enum adalah tipe data string yang bisa kita tentukan pilihannya
contoh :
| contoh                | penjelasan                                            |
| --------------------- | ----------------------------------------------------- |
| ENUM('Pria','Wanita') | artinya kita hanya bisa menerima data pria dan wanita |
### Date and Time
sebenarnya kita bisa menggunakan tipe data string untuk menyimpan waktu dan tanggal,namun akan menyulitkan ketika kita butuh melakukan manipulasi waktu.

| TIPE      | FORMAT              | CONTOH              |
| --------- | ------------------- | ------------------- |
| DATE      | YYYY-MM-DD          | 2020-10-10          |
| DATETIME  | YYYY-MM-DD HH:MM:SS | 2020-10-10 10:10:10 |
| TIMESTAMP | YYYY-MM-DD HH:MM:SS | 2020-10-10 10:10:10 |
| TIME      | HH:MM:SS            | 10:10:10            |
| YEAR      | YYYY                | 2020                |
### Boolean
  adalah tipe data kebenaran, isinya TRUE(benar) dan FALSE(salah)
## STORAGE ENGINES
mysql memiliki berbagai cara melakukan pengolahan data.yang populer "**InnoDB**". InnoDB adalah settingan default dari mysql.  
* ```sql
  SHOW ENGINES;
  ```
* output
  ```
    mysql> show engines;
  +--------------------+---------+----------------------------------------------------------------+--------------+------+------------+
  | Engine             | Support | Comment                                                        | Transactions | XA   | Savepoints |
  +--------------------+---------+----------------------------------------------------------------+--------------+------+------------+
  | MEMORY             | YES     | Hash based, stored in memory, useful for temporary tables      | NO           | NO   | NO         |
  | MRG_MYISAM         | YES     | Collection of identical MyISAM tables                          | NO           | NO   | NO         |
  | CSV                | YES     | CSV storage engine                                             | NO           | NO   | NO         |
  | FEDERATED          | NO      | Federated MySQL storage engine                                 | NULL         | NULL | NULL       |
  | PERFORMANCE_SCHEMA | YES     | Performance Schema                                             | NO           | NO   | NO         |
  | MyISAM             | YES     | MyISAM storage engine                                          | NO           | NO   | NO         |
  | InnoDB             | DEFAULT | Supports transactions, row-level locking, and foreign keys     | YES          | YES  | YES        |
  | ndbinfo            | NO      | MySQL Cluster system information storage engine                | NULL         | NULL | NULL       |
  | BLACKHOLE          | YES     | /dev/null storage engine (anything you write to it disappears) | NO           | NO   | NO         |
  | ARCHIVE            | YES     | Archive storage engine                                         | NO           | NO   | NO         |
  | ndbcluster         | NO      | Clustered, fault-tolerant tables                               | NULL         | NULL | NULL       |
  +--------------------+---------+----------------------------------------------------------------+--------------+------+------------+
  11 rows in set (0.00 sec)
  ```
## DATABASE

**Database** adalah tempat menyinpan data tabel di mysql, ibaratnya database itu foldernya dan tabel adalah filenya. biasanya satu aplikasi itu satu database meskipun bisa lebih. lumrahnya satu aplikasi menggunakan satu database.  

### Membuat database
* ```sql 
  CREATE DATABASE nama_database;
  ```

* output :
  ```
  mysql> create database belajar_db;
  Query OK, 1 row affected (0.02 sec)
  ```  

### Melihat semua database
* ```sql 
  SHOW DATABASES;
  ```

* output:
  ```
  mysql> show databases;
  +--------------------+
  | Database           |
  +--------------------+
  | belajar_db         |
  | information_schema |
  | mysql              |
  | performance_schema |
  | sys                |
  +--------------------+
  5 rows in set (0.00 sec)
  ```

### Menghapus database
* ```sql 
  DROP DATABASE nama_database;
  ```

* output :
  ```
  mysql> drop database belajar_db;
  Query OK, 0 rows affected (0.01 sec)

  mysql> show databases;
  +--------------------+
  | Database           |
  +--------------------+
  | information_schema |
  | mysql              |
  | performance_schema |
  | sys                |
  +--------------------+
  4 rows in set (0.00 sec)
  ```

### Memilih database
* ```sql 
  USE nama_database;
  ```

* output
  ```
  mysql> use belajar_db;
  Database changed
  ```
## TABLE
Data di mysql di simpan dalam bentuk table,tiap tabel yang kita buat wajib di tentukan kolom dan tipenya.bisa juga merubah tabel yang sudah terlanjur kita buat.
### Membuat Table
* ```sql 
  CREATE TABLE nama_table(nama_kolom1  tipe_data1,nama_kolom2  tipe_data2,nama_kolom3  tipe_data3,)ENGINE = InnoDB;
  ```
  *" untuk "ENGINE" sebenarnya bisa untuk kita tidak sebutkan karena secara default mysql akan menggunakan **InnoDB*** "
   
* output :
  ```
  create table barang(id varchar(10),nama varchar(20),jenis varchar(20),harga int(10));
  Query OK, 0 rows affected, 1 warning (0.04 sec)
  ```
### Melihat Table
* ```sql 
  SHOW TABLES;
  ```

* output :
  ```
  mysql> show tables;
  +----------------------+
  | Tables_in_belajar_db |
  +----------------------+
  | barang               |
  +----------------------+
  1 row in set (0.00 sec)
  ```
### Melihat Struktur Table
* ```sql 
  DESCRIBE nama_table;
  ```

  atau

* ```sql 
  DESC nama_table
  ```
  * output:
  ```
  mysql> desc barang;
  +-------+-------------+------+-----+---------+-------+
  | Field | Type        | Null | Key | Default | Extra |
  +-------+-------------+------+-----+---------+-------+
  | id    | varchar(10) | YES  |     | NULL    |       |
  | nama  | varchar(20) | YES  |     | NULL    |       |
  | jenis | varchar(20) | YES  |     | NULL    |       |
  | harga | int         | YES  |     | NULL    |       |
  +-------+-------------+------+-----+---------+-------+
  4 rows in set (0.01 sec)
  ```
### Melihat syntax pembuatan table
* ```sql 
  SHOW CREATE TABLE nama_table
  ```
* output
  ```
    mysql> show create table barang;
  +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  | Table  | Create Table
                                                                                      |
  +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  | barang | CREATE TABLE `barang` (
    `id` varchar(10) DEFAULT NULL,
    `nama` varchar(20) DEFAULT NULL,
    `jenis` varchar(20) DEFAULT NULL,
    `harga` int DEFAULT NULL
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
  +--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  1 row in set (0.01 sec)
  ```
### Merubah Table
* ```sql
  ALTER TABLE nama_table
    -- bisa di tambahkan after/first juga
    ADD COLUMN nama_column tipe_data; (menambah kolom)

    DROP COLUMN nama_column; (menghapus kolom)
      
    RENAME COLUMN nama_column TO nama_column_baru; (merubah nama kolom)
      
    MODIFY nama_column tipe_data; (merubah tipe kolom)
      
    MODIFY nama_column tipe_data AFTER nama_column_yg_ada; (merubah tipe data dan memindahkan ke posisi sesudah kolom tertentu)
      
    MODIFY nama_column tipe_data FIRST; (merubah tipe data dan memindahkan jadi kolom pertama)
  ```
* output :
  * ADD
  ```
  mysql> ALTER TABLE barang ADD COLUMN kolom_tambahan int;
  Query OK, 0 rows affected (0.03 sec)
  Records: 0  Duplicates: 0  Warnings: 0
  mysql> show create table barang;
  +--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  | Table  | Create Table

                                          |
  +--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  | barang | CREATE TABLE `barang` (
    `id` varchar(10) NOT NULL,
    `nama` varchar(20) DEFAULT NULL,
    `jenis` varchar(20) DEFAULT NULL,
    `harga` int NOT NULL DEFAULT '0',
    `waktu_dibuat` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `kolom_tambahan` int DEFAULT NULL
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
  +--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  ```
  * DROP
    ```
    mysql> ALTER TABLE barang DROP COLUMN kolom_tambahan;
    Query OK, 0 rows affected (0.03 sec)
    Records: 0  Duplicates: 0  Warnings: 0

    mysql> show create table barang;
    +--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table  | Create Table

        |
    +--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | barang | CREATE TABLE `barang` (
      `id` varchar(10) NOT NULL,
      `nama` varchar(20) DEFAULT NULL,
      `jenis` varchar(20) DEFAULT NULL,
      `harga` int NOT NULL DEFAULT '0',
      `waktu_dibuat` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    ```
  * RENAME
    ```
    mysql> ALTER TABLE barang RENAME COLUMN kolom_tambahan TO kolom_tambahan_rename;
    Query OK, 0 rows affected (0.03 sec)
    Records: 0  Duplicates: 0  Warnings: 0

    mysql> show create table barang;
    +--------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table  | Create Table

                                                    |
    +--------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | barang | CREATE TABLE `barang` (
      `id` varchar(10) NOT NULL,
      `nama` varchar(20) DEFAULT NULL,
      `jenis` varchar(20) DEFAULT NULL,
      `harga` int NOT NULL DEFAULT '0',
      `waktu_dibuat` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `kolom_tambahan_rename` int DEFAULT NULL
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +--------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
  * MODIFY 
    ```
    mysql> ALTER TABLE barang MODIFY kolom_tambahan_rename float;
    Query OK, 4 rows affected (0.09 sec)
    Records: 4  Duplicates: 0  Warnings: 0

    mysql> show create table barang;
    +--------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table  | Create Table

                                                                                                              |
    +--------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | barang | CREATE TABLE `barang` (
      `id` varchar(10) NOT NULL,
      `nama` varchar(20) DEFAULT NULL,
      `jenis` varchar(20) DEFAULT NULL,
      `harga` int NOT NULL DEFAULT '0',
      `waktu_dibuat` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `kolom_tambahan_rename` float DEFAULT NULL
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +--------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
  * MODIFY AFTER
    ```
    mysql> show create table barang;
    +--------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table  | Create Table

                                                                                                              |
    +--------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | barang | CREATE TABLE `barang` (
      `id` varchar(10) NOT NULL,
      `kolom_tambahan_rename` float DEFAULT NULL,
      `nama` varchar(20) DEFAULT NULL,
      `jenis` varchar(20) DEFAULT NULL,
      `harga` int NOT NULL DEFAULT '0',
      `waktu_dibuat` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +--------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
  * MODIFY FIRST
    ```
    mysql> show create table barang;
    +--------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table  | Create Table

                                                                                                              |
    +--------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | barang | CREATE TABLE `barang` (
      `kolom_tambahan_rename` float DEFAULT NULL,
      `id` varchar(10) NOT NULL,
      `nama` varchar(20) DEFAULT NULL,
      `jenis` varchar(20) DEFAULT NULL,
      `harga` int NOT NULL DEFAULT '0',
      `waktu_dibuat` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +--------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
### Membuat ulang table (Reset)
Semua data pada table akan di hapus. namun, table akan tetap ada
* ```sql
  TRUNCATE nama_table
  ```
  * output :
    ```
    mysql> select * from coba;
    +------+------+
    | id   | nama |
    +------+------+
    |    1 | a    |
    |    2 | b    |
    |    3 | c    |
    +------+------+
    3 rows in set (0.00 sec)

    mysql> truncate coba;
    Query OK, 0 rows affected (0.06 sec)

    mysql> select * from coba;
    Empty set (0.00 sec)
    ```
### Menghapus table
semua data dan table akan di hapus.
* ```sql
  DROP TABLE nama_table
  ```
  * output :
    ```
    mysql> drop table coba;
    Query OK, 0 rows affected (0.03 sec)
    ```
## NOT NULL
**Null** adalah nilai ketika kita tidak mengisi data ke dalam kolom. secara default saat kita membuat kolom, kolom tersebut bisa bernilai Null , jika tidak ingin menerinam nilai null bisa tambahkan `NOT NULL` ketika pembuatan table
* Create
  ```sql
  CREATE TABLE nama_table (
  id INT NOT NULL
  );
  ```
  * output :
    ```
    mysql> create table null_tb (id int not null);
    Query OK, 0 rows affected (0.06 sec)

    mysql> show create table null_tb;
    +---------+-----------------------------------------------------------------------------------------------------------------+
    | Table   | Create Table
        |
    +---------+-----------------------------------------------------------------------------------------------------------------+
    | null_tb | CREATE TABLE `null_tb` (
      `id` int NOT NULL
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +---------+-----------------------------------------------------------------------------------------------------------------+
    1 row 
    ```
* Alter
  ```sql
  ALTER TABLE nama_table MODIFY nama_column tipe_data NOT NULL;
  ```
  * Output(Desc)
    ```
    mysql> show create table barang;
    +--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table  | Create Table
                                                                                    |
    +--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | barang | CREATE TABLE `barang` (
      `id` varchar(10) NOT NULL,
      `nama` varchar(20) DEFAULT NULL,
      `jenis` varchar(20) DEFAULT NULL,
      `harga` int DEFAULT NULL
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
* Drop  
  Untuk menghapus NOT NULL, gunakan alter dan modify tanpa menambahkan NOT NULL.
  ```sql
  ALTER TABLE nama_table MODIFY nama_column tipe_data;
  ```
## DEFAULT 
saat menyimpan data ke dalam tabel dan kita hanya menyimpan ke beberapa kolom saja ,data yang kolom nya tidak di isi secara default akan bernilai NULL. untuk merubah nilai default nya kita bisa menggunakan `DEFAULT nilai_defaultnya`.
khusus DATETIME dan TIMESTAMP . jika ingin default nya adalah waktu sekarang dunakan `CURRENT_TIMESTAMP`
contoh:
* Default
  ```sql
  ALTER TABLE nama_table MODIFY nama_column tipe_data NOT NULL DEFAULT nilai_default;
  ```
  * output :
  ```
  mysql> show create table barang;
  +--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  | Table  | Create Table
                                                                                          |
  +--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  | barang | CREATE TABLE `barang` (
    `id` varchar(10) NOT NULL,
    `nama` varchar(20) DEFAULT NULL,
    `jenis` varchar(20) DEFAULT NULL,
    `harga` int NOT NULL DEFAULT '0'
  ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
  +--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
  1 row in set (0.00 sec)
  ```
* Datetime / Timestamp
    ```sql
    ALTER TABLE nama_tabel ADD waktu_dibuat TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
    ```
    * output :
    ```
    mysql> ALTER TABLE barang ADD waktu_dibuat TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
    Query OK, 0 rows affected (0.03 sec)
    Records: 0  Duplicates: 0  Warnings: 0

    mysql> show create table barang;
    +--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table  | Create Table

        |
    +--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | barang | CREATE TABLE `barang` (
      `id` varchar(10) NOT NULL,
      `nama` varchar(20) DEFAULT NULL,
      `jenis` varchar(20) DEFAULT NULL,
      `harga` int NOT NULL DEFAULT '0',
      `waktu_dibuat` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
* Drop  
  modify tanpa menambahkan DEFAULT nya.
  ```sql
  ALTER TABLE nama_table MODIFY nama_column tipe_data;
  ```
## INSERT
sebelum memasukan data ke dalam tabel data,tabel harus di buat terlebih dahulu.kita bisa menyebutkan kolom mana yang akan di isi data. jika tidak menyebutkan kolomnya kolom tidak akan di isi dan secara otomatis akan di ini nilai NULL kecuali memiliki DEFAULT VALUE. untuk memasukan data gunakan perintah `INSERT`
contoh:
* single
  ```sql
  INSERT INTO nama_tabel (kolom1,kolom2,kolom3) VALUES ('data1','data2','data3');
  ```
  * output:
    ```
    mysql> insert into barang(id,nama,jenis,harga)
        -> values('P001','mie ayama','makanan',15000);
    Query OK, 1 row affected (0.01 sec)

    mysql> select * from barang;
    +------+-----------+---------+-------+
    | id   | nama      | jenis   | harga |
    +------+-----------+---------+-------+
    | P001 | mie ayama | makanan | 15000 |
    +------+-----------+---------+-------+
    1 row in set (0.00 sec)
    ```
* Multi
  ```sql
    INSERT INTO nama_tabel (kolom1,kolom2,kolom3) 
    VALUES ('data1','data2','data3'),
            ('data1','data2','data3'),
            ('data1','data2','data3');
  ```
  * output:
    ```
    mysql> insert into barang(id,nama,jenis,harga)
      -> values('P002','mie bakso','makanan',18000),
      -> ('P003','jus jeruk','minuman',10000),
      -> ('P004','kerupuk','lain-lain',2000);
    Query OK, 3 rows affected (0.01 sec)
    Records: 3  Duplicates: 0  Warnings: 0

    mysql> select * from barang;
    +------+-----------+-----------+-------+
    | id   | nama      | jenis     | harga |
    +------+-----------+-----------+-------+
    | P001 | mie ayama | makanan   | 15000 |
    | P002 | mie bakso | makanan   | 18000 |
    | P003 | jus jeruk | minuman   | 10000 |
    | P004 | kerupuk   | lain-lain |  2000 |
    +------+-----------+-----------+-------+
    4 rows in set (0.00 sec)
    ```
## SELECT
menggambil data di table menggunakan sql dengan kata kunci "SELECT". jika ingin ambil semua kolom gunakan * (tanda bintang),jika ingin ambil beberapa kolom,sebutkan nama kolom kolomnya
* Semua kolom 
  ```sql
  SELECT * FROM produk;`
  ```
  * output :
    ```
    mysql> select * from barang;
    +------+-----------+-----------+-------+---------------------+
    | id   | nama      | jenis     | harga | waktu_dibuat        |
    +------+-----------+-----------+-------+---------------------+
    | P001 | mie ayama | makanan   | 15000 | 2024-06-13 00:02:30 |
    | P002 | mie bakso | makanan   | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman   | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | lain-lain |  2000 | 2024-06-13 00:02:30 |
    +------+-----------+-----------+-------+---------------------+
    4 rows in set (0.00 sec)
    ```
* Beberapa kolom 
  ```sql
  SELECT id,nama,harga FROM produk;
  ```
  * output :
    ```
    mysql> select id,nama,harga from barang;
    +------+-----------+-------+
    | id   | nama      | harga |
    +------+-----------+-------+
    | P001 | mie ayama | 15000 |
    | P002 | mie bakso | 18000 |
    | P003 | jus jeruk | 10000 |
    | P004 | kerupuk   |  2000 |
    +------+-----------+-------+
    4 rows in set (0.00 sec)
    ```
## PRIMARY KEY
idealnya tiap tabel memiliki primary key,kolom ini di tunjuk sebagai id dari sebuah tabel,primary key adalah identitan untuk tiap baris di tabel, ini harus bersifat **"unik"** (tidak boleh ada data yang memiliki primary key yang sama).
bisa membuat primary key dengan kombinasi beberapa kolom,namun di sarankan menggunakan satu kolom,kecuali kasus khusus contohnya membuat tabel yang berelasi MANY TO MANY
* Create 
  * ```sql
    CREATE TABLE produk
    (
      kolom1 tipe_data NOT NULL,
      PRIMARY KEY(kolom1)
    );
    ```
  * output :
    ```
    mysql> CREATE TABLE coba (id int, nama text ,PRIMARY KEY(id));
    Query OK, 0 rows affected (0.04 sec)

    mysql> desc coba;
    +-------+------+------+-----+---------+-------+
    | Field | Type | Null | Key | Default | Extra |
    +-------+------+------+-----+---------+-------+
    | id    | int  | NO   | PRI | NULL    |       |
    | nama  | text | YES  |     | NULL    |       |
    +-------+------+------+-----+---------+-------+
    2 rows in set (0.00 sec)
    ```
* Alter 
  * ```sql
    ALTER TABLE produk
      ADD PRIMARY KEY (kolom);
    ```
  * ouput :
    ```
    mysql> CREATE TABLE coba (id int, nama text);
    Query OK, 0 rows affected (0.04 sec)

    mysql> desc coba;
    +-------+------+------+-----+---------+-------+
    | Field | Type | Null | Key | Default | Extra |
    +-------+------+------+-----+---------+-------+
    | id    | int  | YES  |     | NULL    |       |
    | nama  | text | YES  |     | NULL    |       |
    +-------+------+------+-----+---------+-------+
    2 rows in set (0.00 sec)

    mysql> ALTER TABLE coba ADD PRIMARY KEY(id);
    Query OK, 0 rows affected (0.07 sec)
    Records: 0  Duplicates: 0  Warnings: 0

    mysql> desc coba;
    +-------+------+------+-----+---------+-------+
    | Field | Type | Null | Key | Default | Extra |
    +-------+------+------+-----+---------+-------+
    | id    | int  | NO   | PRI | NULL    |       |
    | nama  | text | YES  |     | NULL    |       |
    +-------+------+------+-----+---------+-------+
    2 rows in set (0.00 sec)
    ```
* Drop
  ```sql
  ALTER TABLE nama_table 
  DROP PRIMARY KEY;
  ```
## WHERE
saat menggunakan `SELECT` kita bisa juga melakukan pencarian data,contohnya yg harganya 1jt, jumlahnya 0,bisa dengan menambahkan `WHERE` setelah perintah `SELECT`.
* ```sql
  SELECT kolom1,kolom2,kolom3
  FROM produk
  WHERE kolom3 = 0;
  ```
  * output :
    ```
    mysql> select * from barang;
    +------+-----------+-----------+-------+---------------------+
    | id   | nama      | jenis     | harga | waktu_dibuat        |
    +------+-----------+-----------+-------+---------------------+
    | P001 | mie ayama | makanan   | 15000 | 2024-06-13 00:02:30 |
    | P002 | mie bakso | makanan   | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman   | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | lain-lain |  2000 | 2024-06-13 00:02:30 |
    +------+-----------+-----------+-------+---------------------+
    4 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE harga = 10000;
    +------+-----------+---------+-------+---------------------+
    | id   | nama      | jenis   | harga | waktu_dibuat        |
    +------+-----------+---------+-------+---------------------+
    | P003 | jus jeruk | minuman | 10000 | 2024-06-13 00:02:30 |
    +------+-----------+---------+-------+---------------------+
    1 row in set (0.00 sec)
    ```
## UPDATE
untuk merubah data menggunakan `UPDATE`,saat menggunakan sql update, kita harus membertahu data mana yang akan di update dengan menambahkan `WHERE`.jangan sampai where clause nya salah karena bisa bisa mengupdate semuanya. untuk update haru di beru tahu kolom mana yang akan di update. contoh:
* Single
  ```sql
  UPDATE nama_table
  SET kolom3  = 'val3'
  WHERE kolom1 = 'val1';
  ```
  * output :
    ```
    mysql> UPDATE barang SET harga = '2000' WHERE id = 'P001';
    Query OK, 1 row affected (0.01 sec)
    Rows matched: 1  Changed: 1  Warnings: 0

    mysql> select * from barang;
    +------+-----------+-----------+-------+---------------------+
    | id   | nama      | jenis     | harga | waktu_dibuat        |
    +------+-----------+-----------+-------+---------------------+
    | P001 | mie ayama | makanan   |  2000 | 2024-06-13 00:02:30 |
    | P002 | mie bakso | makanan   | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman   | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | lain-lain |  2000 | 2024-06-13 00:02:30 |
    +------+-----------+-----------+-------+---------------------+
    4 rows in set (0.00 sec)
    ```
* Multi
  ```sql
  UPDATE nama_table
  SET kolom2 = 'val2',
      kolom3 = 'va3'
  WHERE kolom1 = 'val1'
  ```
  *"gunakan koma sebagai pemisah"*
  * output :
    ```
    mysql> UPDATE barang SET harga = '2500',jenis = 'tambahan' WHERE id = 'P004';
    Query OK, 1 row affected (0.01 sec)
    Rows matched: 1  Changed: 1  Warnings: 0

    mysql> select * from barang;
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P001 | mie ayama | makanan  | 20000 | 2024-06-13 00:02:30 |
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    +------+-----------+----------+-------+---------------------+
    4 rows in set (0.00 sec)
    ```

* Value yg ada
  ```sql
  UPDATE nama_table
  SET kolom3  = 'val3' + 500
  WHERE kolom1 = 'val1';
  ```
  * output :
    ```
    mysql> select * from barang;
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P001 | mie ayama | makanan  | 20000 | 2024-06-13 00:02:30 |
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    +------+-----------+----------+-------+---------------------+
    4 rows in set (0.00 sec)

    mysql> UPDATE barang SET harga = harga + 500 WHERE id = 'P001';
    Query OK, 1 row affected (0.01 sec)
    Rows matched: 1  Changed: 1  Warnings: 0

    mysql> select * from barang;
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P001 | mie ayama | makanan  | 20500 | 2024-06-13 00:02:30 |
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    +------+-----------+----------+-------+---------------------+
    4 rows in set (0.00 sec)
    ```
## DELETE
**Delete** di gunakan untuk menghapus data yang ada di dalam table. sama seperti update, kita juga perlu memberi tahy data mana yang akan di hapus menggunakana "WHERE".
* ```sql
  DELETE
  FROM nama_table
  WHERE kolom1 = 'val'
  ```
  * output :
    ```
    mysql> select * from barang;
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P001 | mie ayama | makanan  | 20500 | 2024-06-13 00:02:30 |
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    +------+-----------+----------+-------+---------------------+
    4 rows in set (0.00 sec)

    mysql> delete from barang where id = 'P001';
    Query OK, 1 row affected (0.01 sec)

    mysql> select * from barang;
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    +------+-----------+----------+-------+---------------------+
    3 rows in set (0.00 sec)
    ```
## ALIAS
**Alias** berguna untuk mengubah nama kolom atau nama tabel saat melakukan "SELECT". ini akan saat berguna saat melakukan "JOIN".
* Alias untuk kolom
  * ```sql
    SELECT nama_kolom AS 'nama_Alias_kolom'
    FROM nama_tabel
    ```
    * output
      ```
      mysql> select * from barang;
      +------+-----------+----------+-------+---------------------+
      | id   | nama      | jenis    | harga | waktu_dibuat        |
      +------+-----------+----------+-------+---------------------+
      | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
      | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
      | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
      +------+-----------+----------+-------+---------------------+
      3 rows in set (0.00 sec)

      mysql> SELECT id AS 'kode',
          -> jenis AS 'tipe'
          -> FROM barang;
      +------+----------+
      | kode | tipe     |
      +------+----------+
      | P002 | makanan  |
      | P003 | minuman  |
      | P004 | tambahan |
      +------+----------+
      3 rows in set (0.00 sec)
      ```
* Alias untuk table
  * ```sql
    SELECT nama_alias_table.nama_kolom
    FROM nama_table AS nama_alias_table
    ```
    * ```
      mysql> select * from barang;
      +------+-----------+----------+-------+---------------------+
      | id   | nama      | jenis    | harga | waktu_dibuat        |
      +------+-----------+----------+-------+---------------------+
      | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
      | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
      | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
      +------+-----------+----------+-------+---------------------+
      3 rows in set (0.00 sec)

      mysql> SELECT b.id ,
          -> b.jenis
          -> FROM barang AS b;
      +------+----------+
      | id   | jenis    |
      +------+----------+
      | P002 | makanan  |
      | P003 | minuman  |
      | P004 | tambahan |
      +------+----------+
      3 rows in set (0.00 sec)
      ```
*tanda titik (.) di gunakan sebagai pemisah antara nama tabel dan nama kolom, ini akan berguna jika kita memiliki nama kolom yang sama tapi di table yang berbeda*
## Oprator Perbandingan
| Oprator    | Keterangan                   |
| ---------- | ---------------------------- |
| =          | sama dengan                  |
| <> atau != | tidak sama Dengan            |
| <          | kurang dari                  |
| >=         | kurang dari atau sama dengan |
| \>         | lebih dari                   |
| \<=        | lebih dari atau sama dengan  |

* ```sql
  SELECT * FROM nama_table WHERE kolom1 = val1;
  SELECT * FROM nama_table WHERE kolom1 != val1;
  SELECT * FROM nama_table WHERE kolom1 < val1;
  SELECT * FROM nama_table WHERE kolom1 <= val1;
  SELECT * FROM nama_table WHERE kolom1 > val1;
  SELECT * FROM nama_table WHERE kolom1 >= val1;
  ```
* output :
  * ```
    mysql> select * from barang;
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    +------+-----------+----------+-------+---------------------+
    3 rows in set (0.00 sec)

    mysql> select * from barang where id = 'P002';
    +------+-----------+---------+-------+---------------------+
    | id   | nama      | jenis   | harga | waktu_dibuat        |
    +------+-----------+---------+-------+---------------------+
    | P002 | mie bakso | makanan | 18000 | 2024-06-13 00:02:30 |
    +------+-----------+---------+-------+---------------------+
    1 row in set (0.00 sec)

    mysql> select * from barang where harga > 5000;
    +------+-----------+---------+-------+---------------------+
    | id   | nama      | jenis   | harga | waktu_dibuat        |
    +------+-----------+---------+-------+---------------------+
    | P002 | mie bakso | makanan | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman | 10000 | 2024-06-13 00:02:30 |
    +------+-----------+---------+-------+---------------------+
    2 rows in set (0.00 sec)

    mysql> select * from barang where harga >= 10000;
    +------+-----------+---------+-------+---------------------+
    | id   | nama      | jenis   | harga | waktu_dibuat        |
    +------+-----------+---------+-------+---------------------+
    | P002 | mie bakso | makanan | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman | 10000 | 2024-06-13 00:02:30 |
    +------+-----------+---------+-------+---------------------+
    2 rows in set (0.00 sec)

    mysql> select * from barang where harga < 10000;
    +------+---------+----------+-------+---------------------+
    | id   | nama    | jenis    | harga | waktu_dibuat        |
    +------+---------+----------+-------+---------------------+
    | P004 | kerupuk | tambahan |  2500 | 2024-06-13 00:02:30 |
    +------+---------+----------+-------+---------------------+
    1 row in set (0.00 sec)

    mysql> select * from barang where harga <= 10000;
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    +------+-----------+----------+-------+---------------------+
    2 rows in set (0.00 sec)
    mysql> select * from barang where jenis != 'minuman';
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    +------+-----------+----------+-------+---------------------+
    2 rows in set (0.00 sec)
    ```
## Oprator Logika
| Oprator | Keterangan                               |
| ------- | ---------------------------------------- |
| AND     | TRUE jika keduanya TRUE                  |
| OR      | TRUE jika salah satu nya TRUE            |
| NOT     | Hasil nya akan berlawanan dengan kondisi |

> *Oprator "NOT" di letakan di bagian belakang conditional statement*
* ```sql
  SELECT * FROM nama_table WHERE kondisi1 AND kondisi2;
  SELECT * FROM nama_table WHERE kondisi1 OR kondisi2;
  SELECT * FROM nama_table WHERE NOT kondisi1;
  ```
* output :
  * ```
    mysql> SELECT * FROM barang;
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam  | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus jeruk | minuman  |  5000 | 2024-06-14 20:52:03 |
    | P006 | batagor   | makanan  |  7000 | 2024-06-14 20:52:35 |
    +------+-----------+----------+-------+---------------------+
    6 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE jenis = 'makanan' AND harga < 10000;
    +------+----------+---------+-------+---------------------+
    | id   | nama     | jenis   | harga | waktu_dibuat        |
    +------+----------+---------+-------+---------------------+
    | P001 | mie ayam | makanan |  8000 | 2024-06-14 20:50:51 |
    | P006 | batagor  | makanan |  7000 | 2024-06-14 20:52:35 |
    +------+----------+---------+-------+---------------------+
    2 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE jenis = 'makanan' OR harga < 10000;
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam  | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus jeruk | minuman  |  5000 | 2024-06-14 20:52:03 |
    | P006 | batagor   | makanan  |  7000 | 2024-06-14 20:52:35 |
    +------+-----------+----------+-------+---------------------+
    5 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE NOT jenis = 'makanan';
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P003 | jus jeruk | minuman  | 10000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P005 | jus jeruk | minuman  |  5000 | 2024-06-14 20:52:03 |
    +------+-----------+----------+-------+---------------------+
    3 rows in set (0.00 sec)
    ```
## LIKE Oprator
**LIKE** di gunakan untuk mencari sebagian data dalam string. "LIKE" ini sangat lambat, oleh karena itu tidak di sarankan jika datanya "Besar". Oprasi like tida case sensitive, besar dan kecilnya tidak akan berpengaruh.
| Oprator        | Hasil                         |
| -------------- | ----------------------------- |
| LIKE 'b%'      | string dengan awalan b        |
| LIKE '%a'      | string dengan akhiran a       |
| LIKE '_a%      | string dengan char keduanya a |
| LIKE '%bakso%' | string yang berisi bakso      |
| NOT LIKE       | kebalikan                     |

>  *% wildchar nol atau lebih*  
> *_ wildchar satu karakter*
* ```sql
  SELECT * FROM nama_table kolom1 LIKE 'b%';
  SELECT * FROM nama_table kolom1 LIKE '%b';
  SELECT * FROM nama_table kolom1 LIKE '_b%';
  SELECT * FROM nama_table kolom1 LIKE '%bakso%';
  SELECT * FROM nama_table kolom1 NOT LIKE 'b%';
  ```
  * > untuk yang "dicari" bisa berupa string atau pun char (ini sifatnya conditional) 
* output
  * ```
    mysql> select * from barang;
    +------+----------------+----------+-------+---------------------+
    | id   | nama           | jenis    | harga | waktu_dibuat        |
    +------+----------------+----------+-------+---------------------+
    | P002 | mie bakso      | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk      | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk        | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam       | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor        | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok      | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea      | minumam  | 10000 | 2024-06-14 22:26:05 |
    +------+----------------+----------+-------+---------------------+
    8 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE nama LIKE 'm%';
    +------+-----------+---------+-------+---------------------+
    | id   | nama      | jenis   | harga | waktu_dibuat        |
    +------+-----------+---------+-------+---------------------+
    | P002 | mie bakso | makanan | 18000 | 2024-06-13 00:02:30 |
    | P001 | mie ayam  | makanan |  8000 | 2024-06-14 20:50:51 |
    | P007 | mie kocok | makanan | 20000 | 2024-06-14 22:25:33 |
    +------+-----------+---------+-------+---------------------+
    3 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE nama LIKE '%k';
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P003 | jus jeruk | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P007 | mie kocok | makanan  | 20000 | 2024-06-14 22:25:33 |
    +------+-----------+----------+-------+---------------------+
    3 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE nama LIKE '__s%';
    +------+----------------+---------+-------+---------------------+
    | id   | nama           | jenis   | harga | waktu_dibuat        |
    +------+----------------+---------+-------+---------------------+
    | P003 | jus jeruk      | minuman |  7000 | 2024-06-13 00:02:30 |
    | P005 | jus strawberry | minuman | 10000 | 2024-06-14 20:52:03 |
    +------+----------------+---------+-------+---------------------+
    2 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE nama LIKE '%bakso%';
    +------+-----------+---------+-------+---------------------+
    | id   | nama      | jenis   | harga | waktu_dibuat        |
    +------+-----------+---------+-------+---------------------+
    | P002 | mie bakso | makanan | 18000 | 2024-06-13 00:02:30 |
    +------+-----------+---------+-------+---------------------+
    1 row in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE nama NOT LIKE '%mie%';
    +------+----------------+----------+-------+---------------------+
    | id   | nama           | jenis    | harga | waktu_dibuat        |
    +------+----------------+----------+-------+---------------------+
    | P003 | jus jeruk      | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk        | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P005 | jus strawberry | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor        | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P008 | lemon tea      | minumam  | 10000 | 2024-06-14 22:26:05 |
    +------+----------------+----------+-------+---------------------+
    5 rows in set (0.00 sec)
    ```
## NULL Oprator
**IS NULL** di gunakan mencari data berisi null, kebalikannya adalah **IS NOT NULL**
* ```sql
  SELECT * FROM nama_table WHERE kolom1 IS NULL;
  SELECT * FROM nama_table WHERE kolom1 IS NOT NULL;
  ```
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minumam  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    +------+------------------+----------+-------+---------------------+
    9 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE jenis IS NULL;
    +------+------------------+-------+-------+---------------------+
    | id   | nama             | jenis | harga | waktu_dibuat        |
    +------+------------------+-------+-------+---------------------+
    | P009 | Sate Telor Puyuh | NULL  |     0 | 2024-06-14 22:54:23 |
    +------+------------------+-------+-------+---------------------+
    1 row in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE jenis IS NOT NULL;
    +------+----------------+----------+-------+---------------------+
    | id   | nama           | jenis    | harga | waktu_dibuat        |
    +------+----------------+----------+-------+---------------------+
    | P002 | mie bakso      | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk      | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk        | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam       | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor        | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok      | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea      | minumam  | 10000 | 2024-06-14 22:26:05 |
    +------+----------------+----------+-------+---------------------+
    8 rows in set (0.00 sec)

    mysql>
    ```
## BETWEEN Oprator
**Between** di gunakan untuk mencari data **"di Antara"**. kebalikannya adalah **NOT BETWEEN**.
* ```sql
  SELECT * FROM nama_table WHERE kolom1 BETWEEN val1 AND val2;
  SELECT * FROM nama_table WHERE kolom1 NOT BETWEEN val1 AND val2;
  ```
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minumam  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    +------+------------------+----------+-------+---------------------+
    9 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE harga BETWEEN 5000 AND 10000;
    +------+----------------+---------+-------+---------------------+
    | id   | nama           | jenis   | harga | waktu_dibuat        |
    +------+----------------+---------+-------+---------------------+
    | P003 | jus jeruk      | minuman |  7000 | 2024-06-13 00:02:30 |
    | P001 | mie ayam       | makanan |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry | minuman | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor        | makanan |  7000 | 2024-06-14 20:52:35 |
    | P008 | lemon tea      | minumam | 10000 | 2024-06-14 22:26:05 |
    +------+----------------+---------+-------+---------------------+
    5 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE harga NOT BETWEEN 5000 AND 10000;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    +------+------------------+----------+-------+---------------------+
    4 rows in set (0.00 sec)
    ```
## IN Oprator
**IN** di gunakna untuk melakukan pencarian sebuah kolom dengan beberapa nilai. kebalikannya adalah **NOT IN**.
* ```sql
  SELECT * FROM nama_table WHERE kolom1 IN (val1,val2,val3);
  SELECT * FROM nama_table WHERE kolom1 NOT IN (val1,val2,val3);
  ```
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    +------+------------------+----------+-------+---------------------+
    9 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE jenis IN ('makanan','tambahan');
    +------+-----------+----------+-------+---------------------+
    | id   | nama      | jenis    | harga | waktu_dibuat        |
    +------+-----------+----------+-------+---------------------+
    | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam  | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P006 | batagor   | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok | makanan  | 20000 | 2024-06-14 22:25:33 |
    +------+-----------+----------+-------+---------------------+
    5 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE jenis NOT IN ('makanan','tambahan');
    +------+----------------+---------+-------+---------------------+
    | id   | nama           | jenis   | harga | waktu_dibuat        |
    +------+----------------+---------+-------+---------------------+
    | P003 | jus jeruk      | minuman |  7000 | 2024-06-13 00:02:30 |
    | P005 | jus strawberry | minuman | 10000 | 2024-06-14 20:52:03 |
    | P008 | lemon tea      | minuman | 10000 | 2024-06-14 22:26:05 |
    +------+----------------+---------+-------+---------------------+
    3 rows in set (0.00 sec)
    ```
## ORDER BY Clause
**ORDER BY** di gunakan untuk mengurutkan data berdasarkan kolom tertentu. urutannya **ASC** (atas ke bawah ) atau **DESC**( bawah ke atas ). bisa juga untuk menurutkan berdasarkan beberapa kolom.
* ```sql
  SELECT kolom1,kolom2
  FROM nama_table
  ORDER BY kolom1,kolom2 ASC|DESC; 
  ```
  * output :
    * ```
      mysql> select * from barang;
      +------+------------------+----------+-------+---------------------+
      | id   | nama             | jenis    | harga | waktu_dibuat        |
      +------+------------------+----------+-------+---------------------+
      | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
      | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
      | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
      | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
      | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
      | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
      | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
      | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
      | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
      +------+------------------+----------+-------+---------------------+
      9 rows in set (0.00 sec)

      mysql> SELECT * FROM barang ORDER BY jenis ASC, harga DESC;
      +------+------------------+----------+-------+---------------------+
      | id   | nama             | jenis    | harga | waktu_dibuat        |
      +------+------------------+----------+-------+---------------------+
      | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
      | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
      | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
      | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
      | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
      | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
      | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
      | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
      | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
      +------+------------------+----------+-------+---------------------+
      9 rows in set (0.00 sec)
      ```
## LIMIT Clause
**Limit** di gunakan untuk mambatasi jumlah data yang di ambil di dalam "SELECT", Selain membatasi jumlah juga bisa men-SKIP data.
* ```sql
  SELECT * FROM nama_table LIMIT OFFSET
  ```
> Untuk OFFSET (jarak antar datanya) bisa n atau n1,n2  
> n = di mulai dari offset ke 0 di ambil sebanyak n data  
> n1,n2 =  di mulai dari offset n1 di ambil sebanyak n2 data 
>  
> *untuk offset di mulai dari 0 sama seperti menghitung array*

  * output :
    * ```
      mysql> select * from barang;
      +------+------------------+----------+-------+---------------------+
      | id   | nama             | jenis    | harga | waktu_dibuat        |
      +------+------------------+----------+-------+---------------------+
      | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
      | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
      | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
      | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
      | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
      | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
      | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
      | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
      | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
      +------+------------------+----------+-------+---------------------+
      9 rows in set (0.00 sec)

      mysql> SELECT * FROM barang LIMIT 3;
      +------+-----------+----------+-------+---------------------+
      | id   | nama      | jenis    | harga | waktu_dibuat        |
      +------+-----------+----------+-------+---------------------+
      | P002 | mie bakso | makanan  | 18000 | 2024-06-13 00:02:30 |
      | P003 | jus jeruk | minuman  |  7000 | 2024-06-13 00:02:30 |
      | P004 | kerupuk   | tambahan |  2500 | 2024-06-13 00:02:30 |
      +------+-----------+----------+-------+---------------------+
      3 rows in set (0.00 sec)

      mysql> SELECT * FROM barang LIMIT 2,3;
      +------+----------------+----------+-------+---------------------+
      | id   | nama           | jenis    | harga | waktu_dibuat        |
      +------+----------------+----------+-------+---------------------+
      | P004 | kerupuk        | tambahan |  2500 | 2024-06-13 00:02:30 |
      | P001 | mie ayam       | makanan  |  8000 | 2024-06-14 20:50:51 |
      | P005 | jus strawberry | minuman  | 10000 | 2024-06-14 20:52:03 |
      +------+----------------+----------+-------+---------------------+
      3 rows in set (0.00 sec)
      ```
## SELECT DISTINCT
**Select Distinct** di gunakan untuk menghilangkan data yang duplikasi
* ```sql
  SELECT DISTINCT kolom1 FROM nama_table
  ```
  * Output
    * ```
      # mengambil ada berapa macam jenis
      mysql> select * from barang;
      +------+------------------+----------+-------+---------------------+
      | id   | nama             | jenis    | harga | waktu_dibuat        |
      +------+------------------+----------+-------+---------------------+
      | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
      | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
      | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
      | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
      | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
      | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
      | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
      | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
      | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
      +------+------------------+----------+-------+---------------------+
      9 rows in set (0.00 sec)

      mysql> SELECT DISTINCT jenis FROM barang;
      +----------+
      | jenis    |
      +----------+
      | makanan  |
      | minuman  |
      | tambahan |
      | NULL     |
      +----------+
      4 rows in set (0.00 sec)
      ```
## AUTO INCREMENT
**auto increment** adalah fitur yang di gunakan untuk angka yang bertambah secara otomatis dari **data terakhir +1** ketika melakukan **"INSERT"** data. untuk membuat auto_increment kolom harus bertipe number dan constraints nya **PRIMARY KEY**. untuk memulai dari angka tertentu gunakan **AUTO_INCREMENT=(angka_tertentu)**. ketika ada record yang di hapus, auto_increment tidak akan mengisi data yang di hapus, tapi akan melanjutkan ke angka berikutnya.  
Untuk mengambil data yang paling terakhir gunakan **LAST_INSERT_ID**. ini di ambil dari nilai terakhir yang di hasilkan secara otomatis oleh auto_increment dan dalam satu koneksi (jika disconnect akan di reset ke 0).ini **bersifat global** tidak hanya berlaku kepada table tertentu.
* Create
  * ```sql
    CREATE TABLE nama_table(
      nama_kolom tipe_number AUTO_INCREMENT
      PRIMARY KEY(nama_kolom)
    );
    ```
  * Output
    * ```
      mysql> create table auto(id int auto_increment,primary key(id));
      Query OK, 0 rows affected (0.04 sec)

      mysql> show create table auto;
      +-------+---------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                          |
      +-------+---------------------------------------------------------------------------------------------------------------------------------------------------+
      | auto  | CREATE TABLE `auto` (
        `id` int NOT NULL AUTO_INCREMENT,
        PRIMARY KEY (`id`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+---------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
* Alter
  * ```sql
    ALTER TABLE nama_table MODIFY nama_kolom tipe_number AUTO_INCREMENT
    ```
    *ingat harus memiliki constraints primary key, jadi tambahkan*
    ```sql
    ADD PRIMARY KEY(nama_kolom)
    ```
  * Output :
    * ```
      mysql> alter table auto modify id int auto_increment,add primary key(id);
      Query OK, 0 rows affected (0.11 sec)
      Records: 0  Duplicates: 0  Warnings: 0

      mysql> show create table auto;
      +-------+---------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                          |
      +-------+---------------------------------------------------------------------------------------------------------------------------------------------------+
      | auto  | CREATE TABLE `auto` (
        `id` int NOT NULL AUTO_INCREMENT,
        PRIMARY KEY (`id`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+---------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
* Last_insert_id
  * ```sql
    SELECT LAST_INSERT_ID();
    ```
  * Output :
    * ```
      mysql> select * from auto;
      +----+------+
      | id | nama |
      +----+------+
      |  1 | a    |
      |  2 | b    |
      |  3 | c    |
      |  4 | d    |
      +----+------+
      4 rows in set (0.00 sec)

      mysql> select LAST_INSERT_ID();
      +------------------+
      | LAST_INSERT_ID() |
      +------------------+
      |                4 |
      +------------------+
      1 row in set (0.00 sec)
      ```
* Drop  
   modify tanpa tambahkan auto_incement
  ```sql
    ALTER TABLE nama_table MODIFY nama_column tipe_data;
  ```
## NUMERIC Function
Fungsi numerik SQL digunakan untuk melakukan operasi pada tipe data numerik seperti integer, desimal, dan float .biasanya digunakan dalam pernyataan SELECT, UPDATE, DELETE dan INSERT.
### Arithmetic Operator
*   symbol|keterangan
    -|-
    %,MOD|Modulo / sisa bagi
    *|Perkalian
    +|penjumlahan
    -|Pengurangan
    -|Minus di depan angka (jadi negative)
    /|Devision / Pembagian Hasilnya floating point
    DIV|Integer Division /  Pembagian Hasilnya floating point (di bulatkan)
    * Output :
      ```
      mysql> select * from barang;
      +------+------------------+----------+-------+---------------------+
      | id   | nama             | jenis    | harga | waktu_dibuat        |
      +------+------------------+----------+-------+---------------------+
      | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
      | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
      | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
      | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
      | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
      | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
      | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
      | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
      | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
      +------+------------------+----------+-------+---------------------+
      9 rows in set (0.00 sec)

      mysql> select harga%1000 from barang;
      +------------+
      | harga%1000 |
      +------------+
      |          0 |
      |          0 |
      |        500 |
      |          0 |
      |          0 |
      |          0 |
      |          0 |
      |          0 |
      |          0 |
      +------------+
      9 rows in set (0.00 sec)

      mysql> select harga mod 1000 from barang;
      +----------------+
      | harga mod 1000 |
      +----------------+
      |              0 |
      |              0 |
      |            500 |
      |              0 |
      |              0 |
      |              0 |
      |              0 |
      |              0 |
      |              0 |
      +----------------+
      9 rows in set (0.00 sec)

      mysql> select harga*1000 from barang;
      +------------+
      | harga*1000 |
      +------------+
      |   18000000 |
      |    7000000 |
      |    2500000 |
      |    8000000 |
      |   10000000 |
      |    7000000 |
      |   20000000 |
      |   10000000 |
      |          0 |
      +------------+
      9 rows in set (0.00 sec)

      mysql> select harga+1000 from barang;
      +------------+
      | harga+1000 |
      +------------+
      |      19000 |
      |       8000 |
      |       3500 |
      |       9000 |
      |      11000 |
      |       8000 |
      |      21000 |
      |      11000 |
      |       1000 |
      +------------+
      9 rows in set (0.00 sec)

      mysql> select harga-1000 from barang;
      +------------+
      | harga-1000 |
      +------------+
      |      17000 |
      |       6000 |
      |       1500 |
      |       7000 |
      |       9000 |
      |       6000 |
      |      19000 |
      |       9000 |
      |      -1000 |
      +------------+
      9 rows in set (0.00 sec)

      mysql> select -harga from barang;
      +--------+
      | -harga |
      +--------+
      | -18000 |
      |  -7000 |
      |  -2500 |
      |  -8000 |
      | -10000 |
      |  -7000 |
      | -20000 |
      | -10000 |
      |      0 |
      +--------+
      9 rows in set (0.00 sec)

      mysql> select harga/1000 from barang;
      +------------+
      | harga/1000 |
      +------------+
      |    18.0000 |
      |     7.0000 |
      |     2.5000 |
      |     8.0000 |
      |    10.0000 |
      |     7.0000 |
      |    20.0000 |
      |    10.0000 |
      |     0.0000 |
      +------------+
      9 rows in set (0.00 sec)

      mysql> select harga div 1000 from barang;
      +----------------+
      | harga div 1000 |
      +----------------+
      |             18 |
      |              7 |
      |              2 |
      |              8 |
      |             10 |
      |              7 |
      |             20 |
      |             10 |
      |              0 |
      +----------------+
      9 rows in set (0.00 sec)
      ```
### ABS
* Output :
  * ```
    mysql> SELECT ABS(-20);
    +----------+
    | ABS(-20) |
    +----------+
    |       20 |
    +----------+
    1 row in set (0.00 sec)
    ```
Menghasilkan nilai positif
### ROUND
Membulatkan angka ke yang terdekat (bisa ke atas bisa ke bawah)
* Output :
  * ```
    mysql> SELECT ROUND(20.4);
    +-------------+
    | ROUND(20.4) |
    +-------------+
    |          20 |
    +-------------+
    1 row in set (0.00 sec)

    mysql> SELECT ROUND(20.6);
    +-------------+
    | ROUND(20.6) |
    +-------------+
    |          21 |
    +-------------+
    1 row in set (0.00 sec)
    ```
### FLOOR dan CEILING
**Floor** : Membulatkan angka ke bawah  
**Ceiling**: Membulatkan angka ke atas
* Output :
  * ```
    mysql> SELECT FLOOR(20.6);
    +-------------+
    | FLOOR(20.6) |
    +-------------+
    |          20 |
    +-------------+
    1 row in set (0.00 sec)

    mysql> SELECT CEILING(20.4);
    +---------------+
    | CEILING(20.4) |
    +---------------+
    |            21 |
    +---------------+
    1 row in set (0.00 sec)
    ```
## STRING Function
Di SQL, Anda dapat melakukan berbagai operasi pada string, termasuk mengekstraksi string, menggabungkan dua string atau lebih, dan mengonversi kasus string.
### LENGTH
Mengetahui panjang string
* ```sql
  LENGTH(string);
  ```
* Output :
  * ```
    mysql> SELECT LENGTH('mysql');
    +-----------------+
    | LENGTH('mysql') |
    +-----------------+
    |               5 |
    +-----------------+
    1 row in set (0.00 sec)
    ```
### CONCAT
Menggabungkan dua string atau lebih.

* ```sql
  CONCAT(string1, string2, ..., string_n);
  ```
* Output :
  * ```
    mysql> select concat('mie ','ayam');
    +-----------------------+
    | concat('mie ','ayam') |
    +-----------------------+
    | mie ayam              |
    +-----------------------+
    1 row in set (0.00 sec)
    ```
### SUBSTRING
Fungsi SQL SUBSTRING digunakan untuk mengekstrak bagian string, di mana Anda dapat menentukan posisi awal dan panjang teks.
* ```sql
  SUBSTRING(string, awal, panjang);
  ```
* Output :
  * ```
    mysql> SELECT SUBSTRING('Mie Ayam',2,4);
    +---------------------------+
    | SUBSTRING('Mie Ayam',2,4) |
    +---------------------------+
    | ie A                      |
    +---------------------------+
    1 row in set (0.00 sec)
    ```
#### LEFT dan RIGHT
LEFT : mengekstrak bagian kiri string  
RIGHT : mengekstrak bagian kanan string  
* Left
  * ```sql
    LEFT(string,panjang);
    ```
  * Output :
    * ```
      mysql> SELECT LEFT('Mie Ayam',2);
      +--------------------+
      | LEFT('Mie Ayam',2) |
      +--------------------+
      | Mi                 |
      +--------------------+
      1 row in set (0.00 sec)
      ``` 
* Right
  * ```sql
    RIGHT(string,panjang);
    ```
  * Output :
    * ```
      mysql> SELECT RIGHT('Mie Ayam',2);
      +---------------------+
      | RIGHT('Mie Ayam',2) |
      +---------------------+
      | am                  |
      +---------------------+
      1 row in set (0.00 sec)
      ``` 
### TRIM
menghilangkan spasi di awal dan akhir suatu string. bisa juga menghapus karakter tertentu.trim memiliki 3 mode. **leading,trailing,dan both**. secara default trim menggunakan mode both(trim kiri kanan).
* ```sql
  TRIM(string);
  TRIM(BOTH|LEADING|TRAILING FROM string);
  ```
  * Output :
    * ```
      mysql> SELECT TRIM('  mysql  ');
      +-------------------+
      | TRIM('  mysql  ') |
      +-------------------+
      | mysql             |
      +-------------------+
      1 row in set (0.00 sec)

      mysql> SELECT LENGTH(TRIM('  mysql  '));
      +---------------------------+
      | LENGTH(TRIM('  mysql  ')) |
      +---------------------------+
      |                         5 |
      +---------------------------+
      1 row in set (0.00 sec)

      mysql> SELECT TRIM(LEADING FROM '  mysql  ');
      +--------------------------------+
      | TRIM(LEADING FROM '  mysql  ') |
      +--------------------------------+
      | mysql                          |
      +--------------------------------+
      1 row in set (0.00 sec)

      mysql> SELECT LENGTH(TRIM(LEADING FROM '  mysql  '));
      +----------------------------------------+
      | LENGTH(TRIM(LEADING FROM '  mysql  ')) |
      +----------------------------------------+
      |                                      7 |
      +----------------------------------------+
      1 row in set (0.00 sec)

      mysql> SELECT TRIM(TRAILING FROM '  mysql  ');
      +---------------------------------+
      | TRIM(TRAILING FROM '  mysql  ') |
      +---------------------------------+
      |   mysql                         |
      +---------------------------------+
      1 row in set (0.00 sec)

      mysql> SELECT LENGTH(TRIM(TRAILING FROM '  mysql  '));
      +-----------------------------------------+
      | LENGTH(TRIM(TRAILING FROM '  mysql  ')) |
      +-----------------------------------------+
      |                                       7 |
      +-----------------------------------------+
      1 row in set (0.00 sec)
      ``` 
#### LTRIM dan RTRIM
LTRIM : sama dengan trim dengan mode **leading**, untuk melakukan pemotongan bagian **kiri**.  
RTRIM : sama dengan trim dengan mode **trailing**, untuk melakukan pemotongan bagian **kanan**.
* Ltrim
  * ```sql
    LTRIM(string);
    ```
  * Output
    * ```
      mysql> SELECT LTRIM('  mysql  ');
      +--------------------+
      | LTRIM('  mysql  ') |
      +--------------------+
      | mysql              |
      +--------------------+
      1 row in set (0.00 sec)

      mysql> SELECT LENGTH(LTRIM('  mysql  '));
      +----------------------------+
      | LENGTH(LTRIM('  mysql  ')) |
      +----------------------------+
      |                          7 |
      +----------------------------+
      1 row in set (0.00 sec)
      ```
* Rtrim
  * ```sql
    RTRIM(string);
    ```
  * Output
    * ```
      mysql> SELECT RTRIM('  mysql  ');
      +--------------------+
      | RTRIM('  mysql  ') |
      +--------------------+
      |   mysql            |
      +--------------------+
      1 row in set (0.00 sec)

      mysql> SELECT LENGTH(RTRIM('  mysql  '));
      +----------------------------+
      | LENGTH(RTRIM('  mysql  ')) |
      +----------------------------+
      |                          7 |
      +----------------------------+
      1 row in set (0.00 sec)
      ```
### UPPER dan LOWER
UPPER : merubah string jadi uppercase (huruf besar).  
LOWER : merubah string jadi lowercase (huruf kecil).
* Upper 
  * ```sql
    UPPER(string);
    ```
  * Output :
    * ```
      mysql> SELECT UPPER('mysql');
      +----------------+
      | UPPER('mysql') |
      +----------------+
      | MYSQL          |
      +----------------+
      1 row in set (0.00 sec)
      ```
* Lower
  * ```sql
    LOWER(string)
    ```
  * Output :
    * ```
      mysql> SELECT LOWER('MYSQL');
      +----------------+
      | LOWER('MYSQL') |
      +----------------+
      | mysql          |
      +----------------+
      1 row in set (0.00 sec)
      ```
### REPLACE
mengganti string tertentu dengan string baru.
* ```
  REPLACE(string,string_lama,string_baru);
  ```
* Output :
  * ```
    mysql> SELECT REPLACE('mie ayam','ayam','bakso');
    +------------------------------------+
    | REPLACE('mie ayam','ayam','bakso') |
    +------------------------------------+
    | mie bakso                          |
    +------------------------------------+
    1 row in set (0.00 sec)
    ```
## DATE AND TIME Function
digunakan untuk bekerja dengan tanggal dan waktu. SQL Server hadir dengan banyak fungsi untuk memproses tanggal dan waktu.
| **unit Value**     | **Expected expr Format**                  |
|---------------------|-------------------------------------------|
| MICROSECOND         | MICROSECONDS                              |
| SECOND              | SECONDS                                   |
| MINUTE              | MINUTES                                   |
| HOUR                | HOURS                                     |
| DAY                 | DAYS                                      |
| WEEK                | WEEKS                                     |
| MONTH               | MONTHS                                    |
| QUARTER             | QUARTERS                                  |
| YEAR                | YEARS                                     |
| SECOND_MICROSECOND  | 'SECONDS.MICROSECONDS'                    |
| MINUTE_MICROSECOND  | 'MINUTES:SECONDS.MICROSECONDS'            |
| MINUTE_SECOND       | 'MINUTES:SECONDS'                         |
| HOUR_MICROSECOND    | 'HOURS:MINUTES:SECONDS.MICROSECONDS'      |
| HOUR_SECOND         | 'HOURS:MINUTES:SECONDS'                   |
| HOUR_MINUTE         | 'HOURS:MINUTES'                           |
| DAY_MICROSECOND     | 'DAYS HOURS:MINUTES:SECONDS.MICROSECONDS' |
| DAY_SECOND          | 'DAYS HOURS:MINUTES:SECONDS'              |
| DAY_MINUTE          | 'DAYS HOURS:MINUTES'                      |
| DAY_HOUR            | 'DAYS HOURS'                              |
| YEAR_MONTH          | 'YEARS-MONTHS'                            |

### CURDATE,CURTIME, dan NOW
Now : Mendapatkan waktu saat ini (date dan time).  
Curdate : Mendapatkan date saat ini.  
Curtime : Mendapatkan time saat ini.  
* NOW
  * ```sql
    NOW();
    ```
  * Output :
    * ```
      mysql> SELECT NOW();
      +---------------------+
      | NOW()               |
      +---------------------+
      | 2024-06-17 11:01:54 |
      +---------------------+
      1 row in set (0.00 sec)
      ```
* CURDATE
  * ```sql
    CURDATE();
    ```
  * Output :
    * ```
      mysql> SELECT CURDATE();
      +------------+
      | CURDATE()  |
      +------------+
      | 2024-06-17 |
      +------------+
      1 row in set (0.00 sec)
      ```
* CURTIME
  * ```sql
    CURTIME();
    ```
  * Output :
    * ```
      mysql> SELECT CURTIME();
      +-----------+
      | CURTIME() |
      +-----------+
      | 11:02:07  |
      +-----------+
      1 row in set (0.00 sec)
      ```
### EXTRACT
mengextract bagian tertentu dari DATE/TIME.
* ```sql
  EXTRACT(unit FROM date);
  ``` 
* Output :
  * ```
    mysql> SELECT EXTRACT(YEAR FROM '2020-10-12 11:12:13');
    +------------------------------------------+
    | EXTRACT(YEAR FROM '2020-10-12 11:12:13') |
    +------------------------------------------+
    |                                     2020 |
    +------------------------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT EXTRACT(HOUR FROM '2020-10-12 11:12:13');
    +------------------------------------------+
    | EXTRACT(HOUR FROM '2020-10-12 11:12:13') |
    +------------------------------------------+
    |                                       11 |
    +------------------------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT EXTRACT(HOUR_SECOND FROM '2020-10-12 11:12:13');
    +-------------------------------------------------+
    | EXTRACT(HOUR_SECOND FROM '2020-10-12 11:12:13') |
    +-------------------------------------------------+
    |                                          111213 |
    +-------------------------------------------------+
    1 row in set (0.00 sec)
    ```
### DATE,TIME,SECOND,MINUTE,HOUR,DAY,MONTH, dan YEAR
| fungsi | keterangan           |
| ------ | -------------------- |
| Date   | Mengekstrak tanggal. |
| Time   | Mengekstrak waktu.   |
| Second | Mengekstrak detik.   |
| Minute | Mengekstrak menit.   |
| Hour   | Mengekstrak jam.     |
| Day    | Mengekstrak hari.    |
| Month  | Mengekstrak bulan.   |
| Year   | Mengekstrak tahun.   |
* ```sql
  DATE(date);
  TIME(date);
  SECOND(date);
  MINUTE(date);
  HOUR(date);
  DAY(date);
  MONTH(date);
  YEAR(date);
  ```
* Output :
  * ```
    mysql> SELECT DATE('2020-10-12 11:12:13');
    +-----------------------------+
    | DATE('2020-10-12 11:12:13') |
    +-----------------------------+
    | 2020-10-12                  |
    +-----------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT TIME('2020-10-12 11:12:13');
    +-----------------------------+
    | TIME('2020-10-12 11:12:13') |
    +-----------------------------+
    | 11:12:13                    |
    +-----------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT SECOND('2020-10-12 11:12:13');
    +-------------------------------+
    | SECOND('2020-10-12 11:12:13') |
    +-------------------------------+
    |                            13 |
    +-------------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT MINUTE('2020-10-12 11:12:13');
    +-------------------------------+
    | MINUTE('2020-10-12 11:12:13') |
    +-------------------------------+
    |                            12 |
    +-------------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT HOUR('2020-10-12 11:12:13');
    +-----------------------------+
    | HOUR('2020-10-12 11:12:13') |
    +-----------------------------+
    |                          11 |
    +-----------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT DAY('2020-10-12 11:12:13');
    +----------------------------+
    | DAY('2020-10-12 11:12:13') |
    +----------------------------+
    |                         12 |
    +----------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT MONTH('2020-10-12 11:12:13');
    +------------------------------+
    | MONTH('2020-10-12 11:12:13') |
    +------------------------------+
    |                           10 |
    +------------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT YEAR('2020-10-12 11:12:13');
    +-----------------------------+
    | YEAR('2020-10-12 11:12:13') |
    +-----------------------------+
    |                        2020 |
    +-----------------------------+
    1 row in set (0.00 sec)
    ```
### DATE_ADD
Melakukan oprasi perhitungan pada date.  
* ```sql
  DATE_ADD(date,INTERVAL expr unit)
  ```
  > jika date tipenya DATE unit yang di perbolehkan DAY,MOUNT,YEAR.

  > jika date tipenya TIME unit yang di perbolehkan SECOND,MINUTE,HOUR.

  > jika date tipenya DATETIME/TIMESTAMP di perbolehkan MICROSECOND,SECOND,MINUTE,HOUR,DAY,MOUNT,YEAR.
* Output :
  * ```
    mysql>  SELECT NOW() as 'date 1',DATE_ADD(NOW(), INTERVAL 1 DAY) as 'date 2';
    +---------------------+---------------------+
    | date 1              | date 2              |
    +---------------------+---------------------+
    | 2024-06-17 12:20:32 | 2024-06-18 12:20:32 |
    +---------------------+---------------------+
    1 row in set (0.00 sec)

    mysql>  SELECT NOW() as 'date 1',DATE_ADD(NOW(), INTERVAL 1 HOUR) as 'date 2';
    +---------------------+---------------------+
    | date 1              | date 2              |
    +---------------------+---------------------+
    | 2024-06-17 12:20:38 | 2024-06-17 13:20:38 |
    +---------------------+---------------------+
    1 row in set (0.00 sec)
    ```
* Catatan : fungsi ini memerlukan tanggal dan waktu sebagai parameter date. contohnya jika kita menggunakan string waktu sebagai parameter tanpa menentukan tanggalnya. ini tidak akan berjalan sesuai yang kita inginkan. untuk membuat tipe data date/time bisa menggunakan fungsi MAKEDATE/MAKETIME/TIMESTAMP atau mengextract dari data date/time yang sudah ada di dalam table.
  * contoh error :
    * ```
      mysql>  SELECT DATE_ADD('10:10:10',INTERVAL '1' HOUR);
      +----------------------------------------+
      | DATE_ADD('10:10:10',INTERVAL '1' HOUR) |
      +----------------------------------------+
      | 2010-10-10 01:00:00                    |
      +----------------------------------------+
      1 row in set, 1 warning (0.00 sec)
      ```
### TIMESTAMP 
Membuat timestamp berdasarkan data yang di berikan dan mengembalikan datetime.  
* ```sql
  TIMESTAMP(date);
  ```
* Output :
  * ```
    mysql> SELECT TIMESTAMP('2020-10-12');
    +-------------------------+
    | TIMESTAMP('2020-10-12') |
    +-------------------------+
    | 2020-10-12 00:00:00     |
    +-------------------------+
    1 row in set (0.00 sec)
    ```
### TIMESTAMPADD
Melakukan oprasi perhitungan pada timestamp.
* ```sql
  TIMESTAMPADD(unit,interval,date);
  ```
* Output :
  * ```
    mysql> SELECT TIMESTAMPADD(HOUR,1,'2020-10-12 11:12:13');
    +--------------------------------------------+
    | TIMESTAMPADD(HOUR,1,'2020-10-12 11:12:13') |
    +--------------------------------------------+
    | 2020-10-12 12:12:13                        |
    +--------------------------------------------+
    1 row in set (0.00 sec)

    mysql> SELECT TIMESTAMPADD(YEAR,1,'2020-10-12 11:12:13');
    +--------------------------------------------+
    | TIMESTAMPADD(YEAR,1,'2020-10-12 11:12:13') |
    +--------------------------------------------+
    | 2021-10-12 11:12:13                        |
    +--------------------------------------------+
    1 row in set (0.00 sec)
    ```
### DATEDIFF,TIMEDIFF,dan TIMESTAMPDIFF.
Datediff : rentang tanggal.  
Timediff : rentang waktu.  
Timestamp : rentang timestamp.  

* DATEDIFF
  * ```sql
    DATEDIFF(date1,date2)
    ```
  * Output :
    ```
    mysql> SELECT DATEDIFF('2020-10-12 02:02:02','2020-10-15 11:12:13');
    +-------------------------------------------------------+
    | DATEDIFF('2020-10-12 02:02:02','2020-10-15 11:12:13') |
    +-------------------------------------------------------+
    |                                                    -3 |
    +-------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
* TIMEDIFF
  * ```sql
    TIMEDIFF(date1,date2)
    ```
  * Output :
    ```
    mysql> SELECT TIMEDIFF('2020-10-12 02:02:02','2020-10-15 11:12:13');
    +-------------------------------------------------------+
    | TIMEDIFF('2020-10-12 02:02:02','2020-10-15 11:12:13') |
    +-------------------------------------------------------+
    | -81:10:11                                             |
    +-------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
* TIMESTAMP
  * ```sql
    TIMESTAMPDIFF(unit,date1,date2)
    ```
  * Output :
    ```
    mysql> SELECT TIMESTAMPDIFF(DAY,'2020-10-12 02:02:02','2020-10-15 11:12:13');
    +----------------------------------------------------------------+
    | TIMESTAMPDIFF(DAY,'2020-10-12 02:02:02','2020-10-15 11:12:13') |
    +----------------------------------------------------------------+
    |                                                              3 |
    +----------------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
## FLOW CONTROL Function
MySQL mendukung konstruksi IF, CASE, ITERATE, LEAVE LOOP, WHILE, dan REPEAT untuk kontrol aliran dalam program yang disimpan. Ini juga mendukung RETURN dalam fungsi yang disimpan.
### ELSE
sama dengan percabangan if else.
* ```sql
  CASE value
   WHEN value1 THEN result1
   WHEN value2 THEN result2
   …
   [ELSE else_result]
  END
  ```
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    | P010 | somay            | makanan  |  9000 | 2024-06-16 03:10:42 |
    +------+------------------+----------+-------+---------------------+
    10 rows in set (0.02 sec)
    mysql> SELECT nama,
    -> CASE jenis
    -> WHEN 'makanan' THEN 'enak'
    -> WHEN 'minuman' THEN 'segar'
    -> ELSE 'apa?'
    -> END AS 'kategori'
    -> FROM barang;
    +------------------+----------+
    | nama             | kategori |
    +------------------+----------+
    | mie bakso        | enak     |
    | jus jeruk        | segar    |
    | kerupuk          | apa?     |
    | mie ayam         | enak     |
    | jus strawberry   | segar    |
    | batagor          | enak     |
    | mie kocok        | enak     |
    | lemon tea        | segar    |
    | Sate Telor Puyuh | apa?     |
    | somay            | enak     |
    +------------------+----------+
    10 rows in set (0.00 sec)
    ```
*"Menggunakan AS agar namanya tidak kepanjangan."*
### IF
Percabangan if.
* ```sql
  IF(expr,if_true_expr,if_false_expr);
  ```
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    | P010 | somay            | makanan  |  9000 | 2024-06-16 03:10:42 |
    +------+------------------+----------+-------+---------------------+
    10 rows in set (0.00 sec)

    mysql> SELECT nama,IF(harga>10000,'Mahal','Boleh lah') AS 'status' FROM barang;
    +------------------+-----------+
    | nama             | status    |
    +------------------+-----------+
    | mie bakso        | Mahal     |
    | jus jeruk        | Boleh lah |
    | kerupuk          | Boleh lah |
    | mie ayam         | Boleh lah |
    | jus strawberry   | Boleh lah |
    | batagor          | Boleh lah |
    | mie kocok        | Mahal     |
    | lemon tea        | Boleh lah |
    | Sate Telor Puyuh | Boleh lah |
    | somay            | Boleh lah |
    +------------------+-----------+
    10 rows in set (0.01 sec)
    ```

### IFNULL
Menghasilkan argumen_1 jika expresi_1 nilainya tidak null, dan akan menghasilkan expresi_2 jika sebaliknya.  
* ```sql
  IFNULL(expression_1,expression_2);
  ```
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    | P010 | somay            | makanan  |  9000 | 2024-06-16 03:10:42 |
    +------+------------------+----------+-------+---------------------+
    10 rows in set (0.00 sec)

    mysql> SELECT nama,IFNULL(jenis,'Belum di definisikan') FROM barang;
    +------------------+--------------------------------------+
    | nama             | IFNULL(jenis,'Belum di definisikan') |
    +------------------+--------------------------------------+
    | mie bakso        | makanan                              |
    | jus jeruk        | minuman                              |
    | kerupuk          | tambahan                             |
    | mie ayam         | makanan                              |
    | jus strawberry   | minuman                              |
    | batagor          | makanan                              |
    | mie kocok        | makanan                              |
    | lemon tea        | minuman                              |
    | Sate Telor Puyuh | Belum di definisikan                 |
    | somay            | makanan                              |
    +------------------+--------------------------------------+
    10 rows in set (0.00 sec)
    ```

### NULLIFF
menghasilkan NULL jika expresi_1 sama dengan expresi_2.  
* ```sql
  NULLIF(expression_1,expression_2);
  ```
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    | P010 | somay            | makanan  |  9000 | 2024-06-16 03:10:42 |
    +------+------------------+----------+-------+---------------------+
    10 rows in set (0.00 sec)

    mysql> SELECT nama,NULLIF(jenis,'makanan') FROM barang;
    +------------------+-------------------------+
    | nama             | NULLIF(jenis,'makanan') |
    +------------------+-------------------------+
    | mie bakso        | NULL                    |
    | jus jeruk        | minuman                 |
    | kerupuk          | tambahan                |
    | mie ayam         | NULL                    |
    | jus strawberry   | minuman                 |
    | batagor          | NULL                    |
    | mie kocok        | NULL                    |
    | lemon tea        | minuman                 |
    | Sate Telor Puyuh | NULL                    |
    | somay            | NULL                    |
    +------------------+-------------------------+
    10 rows in set (0.00 sec)
    ```
## AGGREGATE Function 
fungsi untuk melakukan beberapa perhitungan pada data dan mengembalikan nilai tunggal.
### COUNT
Menghitung jumlah data 
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    +------+------------------+----------+-------+---------------------+
    9 rows in set (0.00 sec)
    mysql> SELECT COUNT(harga) FROM barang;
    +--------------+
    | COUNT(harga) |
    +--------------+
    |            9 |
    +--------------+
    1 row in set (0.00 sec)
    ```
### SUM
Menjumlahkan data
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    +------+------------------+----------+-------+---------------------+
    9 rows in set (0.00 sec)
    mysql> SELECT SUM(harga) FROM barang;
    +------------+
    | SUM(harga) |
    +------------+
    |      82500 |
    +------------+
    1 row in set (0.00 sec)
    ```
### AVG
Mencari rata-rata
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    +------+------------------+----------+-------+---------------------+
    9 rows in set (0.00 sec)
    mysql> SELECT AVG(harga) FROM barang;
    +------------+
    | AVG(harga) |
    +------------+
    |  9166.6667 |
    +------------+
    1 row in set (0.00 sec)
    ```
### MIN dan MAX
**Min** : mencari yang terbesar  
**Max**: mencari yang terbesar
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    +------+------------------+----------+-------+---------------------+
    9 rows in set (0.00 sec)

    mysql> SELECT MIN(harga) FROM barang;
    +------------+
    | MIN(harga) |
    +------------+
    |          0 |
    +------------+
    1 row in set (0.00 sec)

    mysql> SELECT MAX(harga) FROM barang;
    +------------+
    | MAX(harga) |
    +------------+
    |      20000 |
    +------------+
    1 row in set (0.00 sec)
    ```
### GROUP BY
mengatur data identik ke dalam kelompok. Ini sering digunakan dengan fungsi agregat (COUNT, MAX, MIN, SUM, AVG) untuk mengelompokkan kumpulan hasil berdasarkan satu atau beberapa kolom.
* ```sql
  SELECT kolom1, kolom2, ..., aggregate_function(column_name)
  FROM nama_table
  GROUP BY kolom1, kolom2, ...;
  ```
* Output :
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    | P010 | somay            | makanan  |  9000 | 2024-06-16 03:10:42 |
    +------+------------------+----------+-------+---------------------+
    10 rows in set (0.00 sec)

    mysql> SELECT jenis,COUNT(id) AS jumlah FROM barang GROUP BY jenis;
    +----------+--------+
    | jenis    | jumlah |
    +----------+--------+
    | makanan  |      5 |
    | minuman  |      3 |
    | tambahan |      1 |
    | NULL     |      1 |
    +----------+--------+
    4 rows in set (0.00 sec)
    ```
### HAVING Clause
Melakukan filter terhadap data yang sudah di grouping
* ```sql
  SELECT kolom1, kolom2, ..., aggregat_fungsi(column_name)
  FROM nama_table
  GROUP BY kolom1, kolom2, ...
  HAVING condition;
  ```
* Output
  * ```
    mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    | P010 | somay            | makanan  |  9000 | 2024-06-16 03:10:42 |
    +------+------------------+----------+-------+---------------------+
    10 rows in set (0.00 sec)

    mysql> SELECT jenis,COUNT(id) AS jumlah FROM barang GROUP BY jenis HAVING jumlah > 3;
    +---------+--------+
    | jenis   | jumlah |
    +---------+--------+
    | makanan |      5 |
    +---------+--------+
    1 row in set (0.00 sec)
    ```
## INDEX
Secara default MYSQL menyimpan data seperti table biasanya. menyebabkan ketika mencari data, pencarian datanya dari baris pertama samap terakhir, semakin banyak datanya semakin lambar prosesnya. INDEX akan menyimpan data dalam bentuk struktur data B-Tree. INDEX juga mempermudah pengurutan menggunakan ORDER BY. 

kita bisa membuat lebih dari satu index di table. contohnya col1,col2,col3.  
kemampuan index untuk mencari ketika menggunakan kombinasi (col1),(col1,col2),(col1,col2,col3). jika pake col2,col3 ketika query ini tidak akan terindex

index mempercepat proses pencarian query data. tapi, memperlambat manipulasi data. jadi harus bijak membuat index.

PRIMARY KEY dan UNIQUE constraint. sudah secara otomatis di tambahkan index oleh MYSQL.

untuk membust di sarankan menggunakan create karena bisa di atur unique.
* Create
  * ```sql
    -- boleh ada data duplikat
    CREATE INDEX index_name
    ON table_name (column1, column2, ...); 

    -- tidak boleh ada data duplikat
    CREATE UNIQUE INDEX index_name
    ON table_name (column1, column2, ...);
    ```
  * Output :
    * ```
      mysql> CREATE INDEX angka_index ON coba (angka);
      Query OK, 0 rows affected (0.03 sec)
      Records: 0  Duplicates: 0  Warnings: 0

      mysql> show create table coba;
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                        |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | coba  | CREATE TABLE `coba` (
        `id` int NOT NULL,
        `nama` text,
        `angka` int DEFAULT NULL,
        PRIMARY KEY (`id`),
        KEY `angka_index` (`angka`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
* Alter
  * ```sql
    # boleh ada data duplikat
    ALTER TABLE nama_table ADD INDEX nama_index (kolom);
    # tidak boleh ada data duplikat
    ALTER TABLE nama_table ADD UNIQUE INDEX nama_index (kolom);
    ```
  * Output :
    * ```
      mysql> show create table coba;
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                          |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | coba  | CREATE TABLE `coba` (
        `id` int NOT NULL,
        `nama` text,
        `angka` int DEFAULT NULL,
        PRIMARY KEY (`id`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)

      mysql> ALTER TABLE coba ADD INDEX angka_index ( angka );
      Query OK, 0 rows affected (0.03 sec)
      Records: 0  Duplicates: 0  Warnings: 0

      mysql> show create table coba;
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                        |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | coba  | CREATE TABLE `coba` (
        `id` int NOT NULL,
        `nama` text,
        `angka` int DEFAULT NULL,
        PRIMARY KEY (`id`),
        KEY `angka_index` (`angka`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
> untuk membuat INDEX bisa menggunakan CREATE atau ALTER. ini hasilnya sama saja
* Drop
  * ```sql
    ALTER TABLE nama_table DROP INDEX nama_index;
    ```
  * Output :
    * ```
      mysql> show create table coba;
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                        |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | coba  | CREATE TABLE `coba` (
        `id` int NOT NULL,
        `nama` text,
        `angka` int DEFAULT NULL,
        PRIMARY KEY (`id`),
        KEY `angka_index` (`angka`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)

      mysql> ALTER TABLE coba DROP INDEX angka_index;
      Query OK, 0 rows affected (0.02 sec)
      Records: 0  Duplicates: 0  Warnings: 0

      mysql> show create table coba;
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                          |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | coba  | CREATE TABLE `coba` (
        `id` int NOT NULL,
        `nama` text,
        `angka` int DEFAULT NULL,
        PRIMARY KEY (`id`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
* Check
  * ```sql
    SHOW INDEX FROM nama_table;
    ```
  * ```
    mysql> show index from unik;
    +-------+------------+------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
    | Table | Non_unique | Key_name   | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment | Visible | Expression |
    +-------+------------+------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
    | unik  |          1 | nama_index |            1 | nama        | A         |           0 |     NULL |   NULL | YES  | BTREE      |         |               | YES     | NULL       |
    +-------+------------+------------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+---------+------------+
    1 row in set (0.01 sec)
    ```
## FULL-TEXT search Function
kadang kita mencari data didalam table menggunakan like, Like oprator mencari data dari data pertama sampa data terakhir. ini membuat LIKe sangat lambat.MYSQL menyediakan fitur FULL-TEXT search. ini di gunakan untuk mencari data di kolom menggunakan tipe data string. ini cocok untuk mencari data yang tidak hanya sekedar oprasi = (sama dengan). FULLTEXT ini termasuk index.
* Create
  * ```sql
    -- menggunakan create table
    CREATE TABLE table_name(
      column tipe_data,
      .....
      FULLTEXT (column1, column2,...)
    );
    -- menggunakan create index
    CREATE FULLTEXT INDEX index_name ON table_name (column1,column2, ...); 
    ```
  * Output :
    * ```
      mysql> show create table teks;
      +-------+------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                            |
      +-------+------------------------------------------------------------------------------------------------------------------------------------------------------+
      | teks  | CREATE TABLE `teks` (
        `id` int DEFAULT NULL,
        `nama` text,
        `penjelasan` text
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)

      mysql> CREATE FULLTEXT INDEX cari_ftx ON teks (nama,penjelasan);
      Query OK, 0 rows affected, 1 warning (0.52 sec)
      Records: 0  Duplicates: 0  Warnings: 1

      mysql> show create table teks;
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                                              |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | teks  | CREATE TABLE `teks` (
        `id` int DEFAULT NULL,
        `nama` text,
        `penjelasan` text,
        FULLTEXT KEY `cari_ftx` (`nama`,`penjelasan`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
* Alter
  * ```sql
    ALTER TABLE table_name ADD FULLTEXT INDEX name_index (column1, column2, ...);
    ```
  * Output :
    * ```
      mysql> show create table teks;
      +-------+------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                            |
      +-------+------------------------------------------------------------------------------------------------------------------------------------------------------+
      | teks  | CREATE TABLE `teks` (
        `id` int DEFAULT NULL,
        `nama` text,
        `penjelasan` text
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)

      mysql> ALTER TABLE teks ADD FULLTEXT INDEX cari_ftx (nama,penjelasan);
      Query OK, 0 rows affected (0.17 sec)
      Records: 0  Duplicates: 0  Warnings: 0

      mysql> show create table teks;
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                                              |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | teks  | CREATE TABLE `teks` (
        `id` int DEFAULT NULL,
        `nama` text,
        `penjelasan` text,
        FULLTEXT KEY `cari_ftx` (`nama`,`penjelasan`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
* Drop
  * ```sql
    ALTER TABLE table_name DROP INDEX index_name;
    ```
  * Output :
    * ```
      mysql> show create table teks;
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                                              |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | teks  | CREATE TABLE `teks` (
        `id` int DEFAULT NULL,
        `nama` text,
        `penjelasan` text,
        FULLTEXT KEY `cari_ftx` (`nama`,`penjelasan`)
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)

      mysql> ALTER TABLE teks DROP INDEX cari_ftx;
      Query OK, 0 rows affected (0.05 sec)
      Records: 0  Duplicates: 0  Warnings: 0

      mysql> show create table teks;
      +-------+------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                            |
      +-------+------------------------------------------------------------------------------------------------------------------------------------------------------+
      | teks  | CREATE TABLE `teks` (
        `id` int DEFAULT NULL,
        `nama` text,
        `penjelasan` text
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
### Mode FULLTEXT
**FULLTEXT** memiliki beberapa mode. fungsi **MATCH()** di gunakan untuk menentukan kolom tempat penjarian akan dilakukan, dan fungsi **AGAINST()** untuk menentukan "mode" dan string yang akan di cari.  
Secara default fulltext ini bekerja secara incase-sensitive
* **Natural language** : mencari seperti bahasa natural (per kata).ini adalah mode defualt. jika MATCH() di gunakan di dalam WHERE clause makan nila returnnya akan otomatis di urutkan mulai dari tingkat kecocokan teringgi.jika MATCH() di tempatkan sebagai kolom.tidak di urutkan otomatis, jadi jika ingin berurut harus menggunana ORDER BY
  * ```sql
    SELECT * FROM nama_table WHERE MATCH (kolom_fulltext) AGAINST ('string');  
    -- atau
    SELECT * FROM nama_table WHERE MATCH (kolom_fulltext) AGAINST ('string' IN NATURAL LANGUAGE MODE);
    
    -- mencari jumlah
    SELECT COUNT(*) FROM nama_table WHERE MATCH (kolom_fulltext) AGAINST ('string' IN NATURAL LANGUAGE MODE);

    -- di tempatkan sebagai kolom
    SELECT kolom,MATCH (kolom_fulltext) AGAINST ('string' IN NATURAL LANGUAGE MODE) AS nama_alias FROM nama_table;
    ```
  * Output :
    ```
     mysql> select * from barang;
    +------+------------------+----------+-------+---------------------+
    | id   | nama             | jenis    | harga | waktu_dibuat        |
    +------+------------------+----------+-------+---------------------+
    | P002 | mie bakso        | makanan  | 18000 | 2024-06-13 00:02:30 |
    | P003 | jus jeruk        | minuman  |  7000 | 2024-06-13 00:02:30 |
    | P004 | kerupuk          | tambahan |  2500 | 2024-06-13 00:02:30 |
    | P001 | mie ayam         | makanan  |  8000 | 2024-06-14 20:50:51 |
    | P005 | jus strawberry   | minuman  | 10000 | 2024-06-14 20:52:03 |
    | P006 | batagor          | makanan  |  7000 | 2024-06-14 20:52:35 |
    | P007 | mie kocok        | makanan  | 20000 | 2024-06-14 22:25:33 |
    | P008 | lemon tea        | minuman  | 10000 | 2024-06-14 22:26:05 |
    | P009 | Sate Telor Puyuh | NULL     |     0 | 2024-06-14 22:54:23 |
    | P010 | somay            | makanan  |  9000 | 2024-06-16 03:10:42 |
    +------+------------------+----------+-------+---------------------+
    10 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE MATCH(nama,jenis) AGAINST('mie');
    +------+-----------+---------+-------+---------------------+
    | id   | nama      | jenis   | harga | waktu_dibuat        |
    +------+-----------+---------+-------+---------------------+
    | P002 | mie bakso | makanan | 18000 | 2024-06-13 00:02:30 |
    | P001 | mie ayam  | makanan |  8000 | 2024-06-14 20:50:51 |
    | P007 | mie kocok | makanan | 20000 | 2024-06-14 22:25:33 |
    +------+-----------+---------+-------+---------------------+
    3 rows in set (0.00 sec) 

    mysql> SELECT * FROM barang WHERE MATCH(nama,jenis) AGAINST('mie' IN NATURAL LANGUAGE MODE); 
    +------+-----------+---------+-------+---------------------+
    | id   | nama      | jenis   | harga | waktu_dibuat        |
    +------+-----------+---------+-------+---------------------+
    | P002 | mie bakso | makanan | 18000 | 2024-06-13 00:02:30 |
    | P001 | mie ayam  | makanan |  8000 | 2024-06-14 20:50:51 |
    | P007 | mie kocok | makanan | 20000 | 2024-06-14 22:25:33 |
    +------+-----------+---------+-------+---------------------+
    3 rows in set (0.00 sec)

    mysql> SELECT COUNT(*) FROM barang WHERE MATCH(nama,jenis) AGAINST('mie' IN NATURAL LANGUAGE MODE); 
    +----------+
    | COUNT(*) |
    +----------+
    |        3 |
    +----------+
    1 row in set (0.00 sec)
    mysql> SELECT nama,MATCH(nama,jenis)AGAINST('mie' IN NATURAL LANGUAGE MODE) as Score from barang;
    +------------------+--------------------+
    | nama             | Score              |
    +------------------+--------------------+
    | mie bakso        | 0.2734021842479706 |
    | jus jeruk        |                  0 |
    | kerupuk          |                  0 |
    | mie ayam         | 0.2734021842479706 |
    | jus strawberry   |                  0 |
    | batagor          |                  0 |
    | mie kocok        | 0.2734021842479706 |
    | lemon tea        |                  0 |
    | Sate Telor Puyuh |                  0 |
    | somay            |                  0 |
    +------------------+--------------------+
    10 rows in set (0.02 sec)
    ```
* **Boolean** : pencarian menggunakan aturan query khusus  
* 
| contoh                     | keterangan                                                                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| (mysql data)               | mencari kata 'mysql' atau 'data'                                                                                                                                          |
| (+mysql +data)             | harus yang ada kata 'mysql' dan 'data'                                                                                                                                    |
| (+mysql -data)             | mencari kata 'mysql' tapi tidak boleh ada kata 'data'                                                                                                                     |
| (mysql ~data)              | mencari kata 'mysql' jika ada kata 'data' rate nya di turunkan (tidak seperti - yang datanya tidak akan di tampilkan) effek ini akan di batalkan jika terdapa oprator +   |
| ('mysql*')                 | mencari yang mengandung kata mysql(seperti mysqlDB,mysqlengine,mysqlquery)                                                                                                |
| ('+mysql +(>query <data)') | mencari kata 'mysql' dan 'query' atau 'mysql' dan 'data', rate 'mysql' 'query' ratenya lebih tinggi dari 'mysql' 'data'. tanda () di gunakan untuk membuat sub expression |
| ('"mysql query"')          | mencari kata "mysql query" (contohnya "mysql query effective" bukan "mysql effective query")                                                                              |
  
  * ```sql
    SELECT * FROM nama_table WHERE MATCH(kolom_fulltext)AGAINST('string|string_dengan_oprator' IN BOOLEAN MODE)
    ```
  * Output :
    ```
    mysql> select * from barang;
    +------+---------------------+----------+-------+------------+---------------------+
    | id   | nama                | jenis    | harga | keterangan | waktu_dibuat        |
    +------+---------------------+----------+-------+------------+---------------------+
    | P001 | mie ayam            | makanan  |  8000 | NULL       | 2024-06-14 20:50:51 |
    | P002 | mie bakso           | makanan  | 18000 | NULL       | 2024-06-13 00:02:30 |
    | P003 | jus jeruk           | minuman  |  7000 | NULL       | 2024-06-13 00:02:30 |
    | P004 | kerupuk             | tambahan |  2500 | NULL       | 2024-06-13 00:02:30 |
    | P005 | jus strawberry      | minuman  | 10000 | NULL       | 2024-06-14 20:52:03 |
    | P006 | batagor             | makanan  |  7000 | NULL       | 2024-06-14 20:52:35 |
    | P007 | mie kocok           | makanan  | 20000 | NULL       | 2024-06-14 22:25:33 |
    | P008 | lemon tea           | minuman  | 10000 | NULL       | 2024-06-14 22:26:05 |
    | P009 | batagor kuah kering | makanan  |     0 | NULL       | 2024-06-14 22:54:23 |
    | P010 | somay               | makanan  |  9000 | NULL       | 2024-06-16 03:10:42 |
    +------+---------------------+----------+-------+------------+---------------------+
    10 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE MATCH(nama,jenis)AGAINST('mie jus' IN BOOLEAN MODE);   
    +------+----------------+---------+-------+------------+---------------------+
    | id   | nama           | jenis   | harga | keterangan | waktu_dibuat        |
    +------+----------------+---------+-------+------------+---------------------+
    | P003 | jus jeruk      | minuman |  7000 | NULL       | 2024-06-13 00:02:30 |
    | P005 | jus strawberry | minuman | 10000 | NULL       | 2024-06-14 20:52:03 |
    | P001 | mie ayam       | makanan |  8000 | NULL       | 2024-06-14 20:50:51 |
    | P002 | mie bakso      | makanan | 18000 | NULL       | 2024-06-13 00:02:30 |
    | P007 | mie kocok      | makanan | 20000 | NULL       | 2024-06-14 22:25:33 |
    +------+----------------+---------+-------+------------+---------------------+
    5 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE MATCH(nama,jenis)AGAINST('+mie +bakso' IN BOOLEAN MODE);
    +------+-----------+---------+-------+------------+---------------------+
    | id   | nama      | jenis   | harga | keterangan | waktu_dibuat        |
    +------+-----------+---------+-------+------------+---------------------+
    | P002 | mie bakso | makanan | 18000 | NULL       | 2024-06-13 00:02:30 |
    +------+-----------+---------+-------+------------+---------------------+
    1 row in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE MATCH(nama,jenis)AGAINST('+mie -bakso' IN BOOLEAN MODE); 
    +------+-----------+---------+-------+------------+---------------------+
    | id   | nama      | jenis   | harga | keterangan | waktu_dibuat        |
    +------+-----------+---------+-------+------------+---------------------+
    | P001 | mie ayam  | makanan |  8000 | NULL       | 2024-06-14 20:50:51 |
    | P007 | mie kocok | makanan | 20000 | NULL       | 2024-06-14 22:25:33 |
    +------+-----------+---------+-------+------------+---------------------+

    mysql> SELECT * FROM barang WHERE MATCH(nama,jenis)AGAINST('mie*' IN BOOLEAN MODE);       
    +------+-----------+---------+-------+------------+---------------------+
    | id   | nama      | jenis   | harga | keterangan | waktu_dibuat        |
    +------+-----------+---------+-------+------------+---------------------+
    | P001 | mie ayam  | makanan |  8000 | NULL       | 2024-06-14 20:50:51 |
    | P002 | mie bakso | makanan | 18000 | NULL       | 2024-06-13 00:02:30 |
    | P007 | mie kocok | makanan | 20000 | NULL       | 2024-06-14 22:25:33 |
    +------+-----------+---------+-------+------------+---------------------+
    3 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE MATCH(nama,jenis)AGAINST('+mie +(>kocok <ayam)' IN BOOLEAN MODE);
    +------+-----------+---------+-------+------------+---------------------+
    | id   | nama      | jenis   | harga | keterangan | waktu_dibuat        |
    +------+-----------+---------+-------+------------+---------------------+
    | P007 | mie kocok | makanan | 20000 | NULL       | 2024-06-14 22:25:33 |
    | P001 | mie ayam  | makanan |  8000 | NULL       | 2024-06-14 20:50:51 |
    +------+-----------+---------+-------+------------+---------------------+
    2 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE MATCH(nama,jenis)AGAINST('"mie"' IN BOOLEAN MODE);                
    +------+-----------+---------+-------+------------+---------------------+
    | id   | nama      | jenis   | harga | keterangan | waktu_dibuat        |
    +------+-----------+---------+-------+------------+---------------------+
    | P001 | mie ayam  | makanan |  8000 | NULL       | 2024-06-14 20:50:51 |
    | P002 | mie bakso | makanan | 18000 | NULL       | 2024-06-13 00:02:30 |
    | P007 | mie kocok | makanan | 20000 | NULL       | 2024-06-14 22:25:33 |
    +------+-----------+---------+-------+------------+---------------------+
    3 rows in set (0.00 sec)

    ```
  >catatan:   

  >oprator ~ akan akan berjalan jika tidak ada oprator +.
  >dari beberapa percobaan oprator ~ kadang tidak berhasil membuat score nya menjadi negatif.
  >Kadang efeknya tidak terlihat → karena stopwords, panjang kata, atau dominan di dokumen.

  >oprator > < berjalan dengan baik jika ada oprator +. 
* **Query expension** : mencari seperti natural language , namun melakukan dua kali pencarian. pencarian pertama menggunakan natural language, pencarian kedua menggunakan kedekatan hasil pertama contohnya mencari kata "database" ternyata di dalam database ada kata "mysql" maka pencarian kedua akan mencari kata "mysql" mesikpun tidak ada kata "database" nya.
  * ```sql
    SELECT * FROM nama_table WHERE MATCH(kolom_fulltext)AGAINST('string' WITH QUERY EXPANSION)
    ```
  * Output :
    ```
    mysql> SELECT * FROM barang WHERE MATCH(nama,jenis)AGAINST('mie' WITH QUERY EXPANSION); 
    +------+---------------------+---------+-------+------------+---------------------+
    | id   | nama                | jenis   | harga | keterangan | waktu_dibuat        |
    +------+---------------------+---------+-------+------------+---------------------+
    | P001 | mie ayam            | makanan |  8000 | NULL       | 2024-06-14 20:50:51 |
    | P002 | mie bakso           | makanan | 18000 | NULL       | 2024-06-13 00:02:30 |
    | P007 | mie kocok           | makanan | 20000 | NULL       | 2024-06-14 22:25:33 |
    | P006 | batagor             | makanan |  7000 | NULL       | 2024-06-14 20:52:35 |
    | P010 | somay               | makanan |  9000 | NULL       | 2024-06-16 03:10:42 |
    | P009 | batagor kuah kering | makanan |     0 | NULL       | 2024-06-14 22:54:23 |
    +------+---------------------+---------+-------+------------+---------------------+
    6 rows in set (0.00 sec)

    mysql> SELECT * FROM barang WHERE jenis = 'makanan';                                    
    +------+---------------------+---------+-------+------------+---------------------+
    | id   | nama                | jenis   | harga | keterangan | waktu_dibuat        |
    +------+---------------------+---------+-------+------------+---------------------+
    | P001 | mie ayam            | makanan |  8000 | NULL       | 2024-06-14 20:50:51 |
    | P002 | mie bakso           | makanan | 18000 | NULL       | 2024-06-13 00:02:30 |
    | P006 | batagor             | makanan |  7000 | NULL       | 2024-06-14 20:52:35 |
    | P007 | mie kocok           | makanan | 20000 | NULL       | 2024-06-14 22:25:33 |
    | P009 | batagor kuah kering | makanan |     0 | NULL       | 2024-06-14 22:54:23 |
    | P010 | somay               | makanan |  9000 | NULL       | 2024-06-16 03:10:42 |
    +------+---------------------+---------+-------+------------+---------------------+
    6 rows in set (0.00 sec) 
    ```
    >catatan : 
    >katika mencari kata 'mie' di kolom yang memiliki fulltext. kata 'makanan' juga terdapat di kolom jenis. jadi dia juga akan menampilkan semua yang mengandung kata 'makanan'.  
## CONSTRAINT
digunakan untuk menentukan aturan data dalam tabel. Batasan digunakan untuk membatasi jenis data yang dapat dimasukkan ke dalam tabel. Hal ini memastikan keakuratan dan keandalan data dalam tabel. penulisan kata "CONSTRAINT" di perintah pembuatan/perubahan bertujuan untuk memberi nama constraint, karena pada sekala yang lebih besar untuk mempermudah perubahan pengaturan.di sebelumnya kita sudah belajar constraint PRIMARY KEY,NOT NULL, dan DEFAULT. ketiganya tidak peru kata constriant ketika membuatnya.
### UNIQUE
Memastikan data di dalam kolom tidak sama (duplikat).
* create
  ```sql
  CREATE TABLE nama_table
  (
    kolom1 tipe_data
    CONSTRAINT nama_unique UNIQUE (kolom1,kolom2)
  );
  ```
* alter
  ```sql
  ALTER TABLE nama_table 
  ADD CONSTRAINT nama_unique UNIQUE (kolom1,kolom2);
  ```
* drop
  * ```sql
    ALTER TABLE nama_table DROP CONSTRAINT nama_unique;
    ```
  > untuk nama_unique sebenarnya bebas,tapi untuk mempermudah sebaiknya gunakan nama kolom ditambah _unique*
  * Output :
    ```
    mysql> show create table unik;
    +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table | Create Table
                                                                          |
    +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | unik  | CREATE TABLE `unik` (
      `id` int DEFAULT NULL,
      `nama` varchar(10) DEFAULT NULL,
      UNIQUE KEY `id_unique` (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)

    mysql> ALTER TABLE unik DROP CONSTRAINT id_unique;
    Query OK, 0 rows affected (0.05 sec)
    Records: 0  Duplicates: 0  Warnings: 0

    mysql> show create table unik;
    +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table | Create Table
                                          |
    +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------+
    | unik  | CREATE TABLE `unik` (
      `id` int DEFAULT NULL,
      `nama` varchar(10) DEFAULT NULL
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)

    mysql> ALTER TABLE unik ADD CONSTRAINT id_unique UNIQUE (id);
    Query OK, 0 rows affected (0.03 sec)
    Records: 0  Duplicates: 0  Warnings: 0

    mysql> show create table unik;
    +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table | Create Table
                                                                          |
    +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | unik  | CREATE TABLE `unik` (
      `id` int DEFAULT NULL,
      `nama` varchar(10) DEFAULT NULL,
      UNIQUE KEY `id_unique` (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)
    ```
### CHECK
batasan yang membatasi rentang nilai yang dapat ditempatkan ke dalam kolom.
* Create
  * ```sql
    CREATE TABLE nama_table
    (
      kolom1 tipe_data
      CONSTRAINT nama_check CHECK (kondisi)
    );
    ```
  * Output :
    * ```
      mysql> CREATE TABLE cek
          -> (
          -> id int,
          -> nama varchar(10),
          -> angka int,
          -> CONSTRAINT angka_check CHECK ( angka > 10 )
          -> );
      Query OK, 0 rows affected (0.07 sec)

      mysql> show create table cek;
      +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                                                                          |
      +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | cek   | CREATE TABLE `cek` (
        `id` int DEFAULT NULL,
        `nama` varchar(10) DEFAULT NULL,
        `angka` int DEFAULT NULL,
        CONSTRAINT `angka_check` CHECK ((`angka` > 10))
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
* Alter
  * ```sql
    ALTER TABLE nama_table ADD CONSTRAINT nama_check CHECK ( kondisi );
    ```
  * Output :
    * ```
      mysql> show create table cek;
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                      |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | cek   | CREATE TABLE `cek` (
        `id` int DEFAULT NULL,
        `nama` varchar(10) DEFAULT NULL,
        `angka` int DEFAULT NULL
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)

      mysql> alter table cek add constraint angka_check check( angka > 10 );
      Query OK, 2 rows affected (0.06 sec)
      Records: 2  Duplicates: 0  Warnings: 0

      mysql> show create table cek;
      +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                                                                          |
      +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | cek   | CREATE TABLE `cek` (
        `id` int DEFAULT NULL,
        `nama` varchar(10) DEFAULT NULL,
        `angka` int DEFAULT NULL,
        CONSTRAINT `angka_check` CHECK ((`angka` > 10))
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
* Drop
  * ```sql
    ALTER TABLE nama_table DROP CONSTRAINT nama_check;
    ```
  * Output :
    * ```
      mysql> show create table cek;
      +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                                                                          |
      +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | cek   | CREATE TABLE `cek` (
        `id` int DEFAULT NULL,
        `nama` varchar(10) DEFAULT NULL,
        `angka` int DEFAULT NULL,
        CONSTRAINT `angka_check` CHECK ((`angka` > 10))
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)

      mysql> alter table cek drop constraint angka_check;
      Query OK, 0 rows affected (0.01 sec)
      Records: 0  Duplicates: 0  Warnings: 0

      mysql> show create table cek;
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Table | Create Table
                                                                      |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | cek   | CREATE TABLE `cek` (
        `id` int DEFAULT NULL,
        `nama` varchar(10) DEFAULT NULL,
        `angka` int DEFAULT NULL
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
      +-------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      1 row in set (0.00 sec)
      ```
### FOREIGN KEY
FOREIGN KEY adalah field (atau kumpulan field) dalam satu tabel, yang mengacu pada PRIMARY KEY di tabel lain.
* Create
  * ```sql
    CREATE TABLE nama_table
    (
      kolom tipe_data
      CONSRAINT nama_constraint FOREIGN KEY (kolom_target) REFERENCES table_sumber(kolom_sumber)
    );
    ```
  * Output :
    ```
    mysql> CREATE TABLE pembeli (id int,nama text,PRIMARY KEY(id));
    Query OK, 0 rows affected (0.04 sec)

    mysql> show create table pembeli;
    +---------+------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table   | Create Table                                                                                                                                      
      |
    +---------+------------------------------------------------------------------------------------------------------------------------------------------------------+
    | pembeli | CREATE TABLE `pembeli` (
      `id` int NOT NULL,
      `nama` text,
      PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +---------+------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)

    mysql> CREATE TABLE dompet (id_dompet int,saldo int,CONSTRAINT fk_IdDompet FOREIGN KEY(id_dompet) REFERENCES pembeli(id)); 
    Query OK, 0 rows affected (0.06 sec)

    mysql> show create table dompet;  
    +--------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table  | Create Table                                                                                                                                       
                                                                                                                            |
    +--------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | dompet | CREATE TABLE `dompet` (
      `id_dompet` int DEFAULT NULL,
      `saldo` int DEFAULT NULL,
      KEY `fk_IdDompet` (`id_dompet`),
      CONSTRAINT `fk_IdDompet` FOREIGN KEY (`id_dompet`) REFERENCES `pembeli` (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +--------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)
    mysql> insert into pembeli values(1,'andi'),(2,'angga');
    Query OK, 2 rows affected (0.01 sec)
    Records: 2  Duplicates: 0  Warnings: 0

    mysql> select * from pembeli;  
    +----+-------+
    | id | nama  |
    +----+-------+
    |  1 | andi  |
    |  2 | angga |
    +----+-------+
    2 rows in set (0.00 sec)

    mysql> insert into dompet values(1,'2000');              
    Query OK, 1 row affected (0.01 sec)

    mysql> select * from dompet;
    +-----------+-------+
    | id_dompet | saldo |
    +-----------+-------+
    |         1 |  2000 |
    +-----------+-------+
    1 row in set (0.00 sec)

    mysql> insert into dompet values(3,'5000'); 
    ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`belajar_db`.`dompet`, CONSTRAINT `fk_IdDompet` FOREIGN KEY (`id_dompet`) REFERENCES `pembeli` (`id`))
    ```
    > catatan :  
    > akan terjadi error jika memasukan 'data' yang tidak ada di sumbernya.
* Alter
  * ```sql
    ALTER TABLE nama_table ADD CONSTRAINT nama_constraint FOREIGN KEY(kolom_target) REFERENCES table_target(kolom_sumber);
    ```
  * Output :
    ```
    mysql> ALTER TABLE dompet ADD CONSTRAINT fk_IdDompet FOREIGN KEY(id_dompet) REFERENCES pembeli(id);
    Query OK, 1 row affected (0.11 sec)
    Records: 1  Duplicates: 0  Warnings: 0

    mysql> show create table dompet;
    +--------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | Table  | Create Table                                                                                                                                       
                                                                                                                            |
    +--------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    | dompet | CREATE TABLE `dompet` (
      `id_dompet` int DEFAULT NULL,
      `saldo` int DEFAULT NULL,
      KEY `fk_IdDompet` (`id_dompet`),
      CONSTRAINT `fk_IdDompet` FOREIGN KEY (`id_dompet`) REFERENCES `pembeli` (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
    +--------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    1 row in set (0.00 sec)
        ```
* Drop
  * ```sql
    ALTER TABLE nama_table DROP CONSTRAINT nama_constraint;
    ```
  * Output :
    ```
    mysql> ALTER TABLE dompet DROP CONSTRAINT fk_IdDompet;
    Query OK, 0 rows affected (0.02 sec)
    Records: 0  Duplicates: 0  Warnings: 0

    mysql> select * from dompet;
    +-----------+-------+
    | id_dompet | saldo |
    +-----------+-------+
    |         1 |  2000 |
    +-----------+-------+
    1 row in set (0.00 sec)
    ```
FOREIGN KEY memastikan data yang di masukan harus tersedia di tabel reference.ketika menghapus data yang berelasi maka secara otomatis mysql menolak oprasi delete.kita bisa mengubah fitur ini. secara default nilainya RESTRICT.  
| Behavior  | keterangan                 |
| --------- | -------------------------- |
| RESTRICT  | Hapus/Update Ditolak       |
| CASCADE   | Data akan dihapus/diupdate |
| NO ACTION | Data di biarkan            |
| SET NULL  | Di ubah jadi NULL          |  
* Create
  * ```sql
    CREATE TABLE nama_table
    (
      kolom tipe_data
      --Delete
      CONSRAINT nama_constraint FOREIGN KEY (kolom_target) REFERENCES table_sumber(kolom_sumber) ON DELETE Behavior
      --Update 
      CONSRAINT nama_constraint FOREIGN KEY (kolom_target) REFERENCES table_sumber(kolom_sumber) ON UPDATE Behavior
    );
    ```
* Alter
  * ```sql
    --Delete
    ALTER TABLE nama_table ADD CONSTRAINT nama_constraint FOREIGN KEY(kolom_target) REFERENCES table_target(kolom_sumber) ON DELETE Behavior;
    --Update
    ALTER TABLE nama_table ADD CONSTRAINT nama_constraint FOREIGN KEY(kolom_target) REFERENCES table_target(kolom_sumber) ON UPDATE Behavior;
    ```  
## JOIN
MYSQL  mendukung select ke beberapa tabel sekaligus. tapi semakin banyak join semakin berat dan lambat,JOIN jangan lebih dari 5 tabel. tidak ada aturan JOIN harus ada foreign key nya.
* ```sql
  --Dua kolom
  SELECT nama_kolom FROM table_ke_1 
  JOIN table_ke_2 ON (table_ke_1.kolom = table_ke_2.kolom); 
  --Multi kolom
  SELECT nama_kolom FROM table_ke_1 
  JOIN table_ke_2 ON (table_ke_1.kolom = table_ke_2.kolom)
  JOIN table_ke_n ON (table_ke_n.kolom = table_ke_n.kolom);
  ```
* Output
  ```
  mysql> select * from akun;
  +---------+----------------+----------------------------+
  | id_akun | nama           | email                      |
  +---------+----------------+----------------------------+
  |       1 | Ahmad Fauzi    | ahmad.fauzi@example.com    |
  |       2 | Budi Santoso   | budi.santoso@example.com   |
  |       3 | Citra Lestari  | citra.lestari@example.com  |
  |       4 | Dewi Anggraini | dewi.anggraini@example.com |
  |       5 | Eka Putri      | eka.putri@example.com      |
  |       6 | Fahmi Rizki    | fahmi.rizki@example.com    |
  |       7 | Gita Andini    | gita.andini@example.com    |
  |       8 | Hendra Wijaya  | hendra.wijaya@example.com  |
  |       9 | Intan Pratiwi  | intan.pratiwi@example.com  |
  |      10 | Joko Susilo    | joko.susilo@example.com    |
  +---------+----------------+----------------------------+
  10 rows in set (0.00 sec)

  mysql> select * from dompet; 
  +-----------+---------+------------+
  | id_dompet | id_akun | saldo      |
  +-----------+---------+------------+
  |         1 |       1 |  100000.00 |
  |         2 |       2 |  250000.50 |
  |         3 |       3 |  150000.75 |
  |         4 |       4 |  500000.00 |
  |         5 |       5 |  750000.25 |
  |         6 |       6 |  200000.00 |
  |         7 |       7 |  300000.50 |
  |         8 |       8 | 1000000.00 |
  |         9 |       9 |  120000.75 |
  |        10 |      10 |  850000.00 |
  +-----------+---------+------------+
  10 rows in set (0.00 sec)

  mysql> select * from pembelian; 
  +--------------+---------+------------+-----------+
  | id_pembelian | id_akun | tanggal    | jumlah    |
  +--------------+---------+------------+-----------+
  |            1 |       1 | 2024-01-01 |  50000.00 |
  |            2 |       2 | 2024-01-02 | 100000.00 |
  |            3 |       3 | 2024-01-03 |  75000.00 |
  |            4 |       1 | 2024-01-04 |  50000.00 |
  |            5 |       2 | 2024-01-05 | 100000.00 |
  |            6 |       3 | 2024-01-06 |  75000.00 |
  |            7 |       4 | 2024-01-07 |  50000.00 |
  |            8 |       5 | 2024-01-08 | 100000.00 |
  |            9 |       6 | 2024-01-09 |  75000.00 |
  |           10 |       7 | 2024-01-10 |  50000.00 |
  +--------------+---------+------------+-----------+
  10 rows in set (0.00 sec)

  mysql> SELECT akun.nama,dompet.saldo FROM akun    
    -> JOIN dompet ON (akun.id_akun = dompet.id_akun); 
  +----------------+------------+
  | nama           | saldo      |
  +----------------+------------+
  | Ahmad Fauzi    |  100000.00 |
  | Budi Santoso   |  250000.50 |
  | Citra Lestari  |  150000.75 |
  | Dewi Anggraini |  500000.00 |
  | Eka Putri      |  750000.25 |
  | Fahmi Rizki    |  200000.00 |
  | Gita Andini    |  300000.50 |
  | Hendra Wijaya  | 1000000.00 |
  | Intan Pratiwi  |  120000.75 |
  | Joko Susilo    |  850000.00 |
  +----------------+------------+
  10 rows in set (0.00 sec)

  mysql> SELECT akun.nama,dompet.saldo,pembelian.tanggal,pembelian.jumlah FROM akun 
    -> JOIN dompet ON (akun.id_akun = dompet.id_akun) 
    -> JOIN pembelian ON (pembelian.id_akun = akun.id_akun);
  +----------------+-----------+------------+-----------+
  | nama           | saldo     | tanggal    | jumlah    |
  +----------------+-----------+------------+-----------+
  | Ahmad Fauzi    | 100000.00 | 2024-01-01 |  50000.00 |
  | Ahmad Fauzi    | 100000.00 | 2024-01-04 |  50000.00 |
  | Budi Santoso   | 250000.50 | 2024-01-02 | 100000.00 |
  | Budi Santoso   | 250000.50 | 2024-01-05 | 100000.00 |
  | Citra Lestari  | 150000.75 | 2024-01-03 |  75000.00 |
  | Citra Lestari  | 150000.75 | 2024-01-06 |  75000.00 |
  | Dewi Anggraini | 500000.00 | 2024-01-07 |  50000.00 |
  | Eka Putri      | 750000.25 | 2024-01-08 | 100000.00 |
  | Fahmi Rizki    | 200000.00 | 2024-01-09 |  75000.00 |
  | Gita Andini    | 300000.50 | 2024-01-10 |  50000.00 |
  +----------------+-----------+------------+-----------+
  10 rows in set (0.00 sec)

  ```
#### INNER JOIN
jika ada data di table pertama yang "tidak memiliki relasi" di table kedua ataupun sebaliknya ,maka hasil INNER JOIN  tidak akan di tampilkan. ini adalah default JOIN di MYSQL.
* ```sql
  SELECT
    kolom
  FROM table_1
  INNER JOIN table_2 ON table_1.kolom = table_2.kolom
  ```
* Output
  ```
  mysql> select * from kategori;                                                                                                 
  +-------------+---------------+
  | id_kategori | nama_kategori |
  +-------------+---------------+
  |           1 | Elektronik    |
  |           2 | Pakaian       |
  |           3 | Makanan       |
  |           4 | Buku          |
  |           5 | Perabotan     |
  +-------------+---------------+
  5 rows in set (0.00 sec)

  mysql> select * from item;                                                                                                     
  +-----------+-----------------+---------+------------+
  | id_barang | nama_barang     | harga   | kategori   |
  +-----------+-----------------+---------+------------+
  |         1 | Televisi        | 2500000 | Elektronik |
  |         2 | Smartphone      | 3000000 | Elektronik |
  |         3 | Kemeja          |  150000 | Pakaian    |
  |         4 | Celana Jeans    |  200000 | Pakaian    |
  |         5 | Keripik Kentang |   20000 | Makanan    |
  |         6 | Cokelat         |   25000 | Makanan    |
  |         7 | Novel           |   80000 | Buku       |
  |         8 | Ensiklopedia    |  150000 | Buku       |
  |         9 | Meja Belajar    |  450000 | Perabotan  |
  |        10 | Kursi           |  300000 | Perabotan  |
  |        11 | Resident Evil   |  200000 | games      |
  +-----------+-----------------+---------+------------+
  11 rows in set (0.00 sec)

  mysql> SELECT kategori.id_kategori,item.nama_barang FROM kategori INNER JOIN item ON (kategori.nama_kategori = item.kategori);                       
  +-------------+-----------------+                                                                                                                    
  | id_kategori | nama_barang     |                                                                                                                    
  +-------------+-----------------+
  |           1 | Televisi        |
  |           1 | Smartphone      |
  |           2 | Kemeja          |
  |           2 | Celana Jeans    |
  |           3 | Keripik Kentang |
  |           3 | Cokelat         |
  |           4 | Novel           |
  |           4 | Ensiklopedia    |
  |           5 | Meja Belajar    |
  |           5 | Kursi           |
  +-------------+-----------------+
  10 rows in set (0.00 sec)
  ```
  > 'Resident evil' dengan id 12 pada table item tidak di tampilkan karena tidak ada kategori game di table kategori.
#### LEFT JOIN
Semua data di table pertama akan di ambil, jika tidak memiliki relasi dengan table ke dua maka hasilnya akan NULL
* ```sql
  SELECT
    kolom
  FROM table_1
  LEFT JOIN table_2 ON table_1.kolom = table_2.kolom
  ```
* Output
  ```
  mysql> select * from kategori;                                                                                                 
  +-------------+---------------+
  | id_kategori | nama_kategori |
  +-------------+---------------+
  |           1 | Elektronik    |
  |           2 | Pakaian       |
  |           3 | Makanan       |
  |           4 | Buku          |
  |           5 | Perabotan     |
  +-------------+---------------+
  5 rows in set (0.00 sec)

  mysql> select * from item;                                                                                                     
  +-----------+-----------------+---------+------------+
  | id_barang | nama_barang     | harga   | kategori   |
  +-----------+-----------------+---------+------------+
  |         1 | Televisi        | 2500000 | Elektronik |
  |         2 | Smartphone      | 3000000 | Elektronik |
  |         3 | Kemeja          |  150000 | Pakaian    |
  |         4 | Celana Jeans    |  200000 | Pakaian    |
  |         5 | Keripik Kentang |   20000 | Makanan    |
  |         6 | Cokelat         |   25000 | Makanan    |
  |         7 | Novel           |   80000 | Buku       |
  |         8 | Ensiklopedia    |  150000 | Buku       |
  |         9 | Meja Belajar    |  450000 | Perabotan  |
  |        10 | Kursi           |  300000 | Perabotan  |
  |        11 | Resident Evil   |  200000 | games      |
  +-----------+-----------------+---------+------------+
  11 rows in set (0.00 sec)

  mysql> SELECT kategori.id_kategori,item.nama_barang,item.harga FROM item LEFT JOIN kategori ON (kategori.nama_kategori = item.kategori);  
  +-------------+-----------------+---------+
  | id_kategori | nama_barang     | harga   |
  +-------------+-----------------+---------+
  |           1 | Televisi        | 2500000 |
  |           1 | Smartphone      | 3000000 |
  |           2 | Kemeja          |  150000 |
  |           2 | Kemeja          |  150000 |
  |           2 | Celana Jeans    |  200000 |
  |           3 | Keripik Kentang |   20000 |
  |           3 | Cokelat         |   25000 |
  |           4 | Novel           |   80000 |
  |           4 | Ensiklopedia    |  150000 |
  |           5 | Meja Belajar    |  450000 |
  |           5 | Kursi           |  300000 |
  |        NULL | Resident Evil   |  200000 |
  +-------------+-----------------+---------+
  11 rows in set (0.00 sec)
  ```  
#### RIGHT JOIN
semua data di table ke dua,jika tidak memiliki relasi ke table perama maka hasilnya akan NULL 
* ```sql
  SELECT
    kolom
  FROM table_1
  RIGHT JOIN table_2 ON table_1.kolom = table_2.kolom
  ```
* Output
  ```
  mysql> select * from kategori;                                                                                                 
  +-------------+---------------+
  | id_kategori | nama_kategori |
  +-------------+---------------+
  |           1 | Elektronik    |
  |           2 | Pakaian       |
  |           3 | Makanan       |
  |           4 | Buku          |
  |           5 | Perabotan     |
  +-------------+---------------+
  5 rows in set (0.00 sec)

  mysql> select * from item;                                                                                                     
  +-----------+-----------------+---------+------------+
  | id_barang | nama_barang     | harga   | kategori   |
  +-----------+-----------------+---------+------------+
  |         1 | Televisi        | 2500000 | Elektronik |
  |         2 | Smartphone      | 3000000 | Elektronik |
  |         3 | Kemeja          |  150000 | Pakaian    |
  |         4 | Celana Jeans    |  200000 | Pakaian    |
  |         5 | Keripik Kentang |   20000 | Makanan    |
  |         6 | Cokelat         |   25000 | Makanan    |
  |         7 | Novel           |   80000 | Buku       |
  |         8 | Ensiklopedia    |  150000 | Buku       |
  |         9 | Meja Belajar    |  450000 | Perabotan  |
  |        10 | Kursi           |  300000 | Perabotan  |
  |        11 | Resident Evil   |  200000 | games      |
  +-----------+-----------------+---------+------------+
  11 rows in set (0.00 sec)

  mysql> SELECT kategori.id_kategori,item.nama_barang,item.harga FROM item RIGHT JOIN kategori ON (kategori.nama_kategori = item.kategori);
  +-------------+-----------------+---------+
  | id_kategori | nama_barang     | harga   |
  +-------------+-----------------+---------+
  |           1 | Smartphone      | 3000000 |
  |           1 | Televisi        | 2500000 |
  |           2 | Celana Jeans    |  200000 |
  |           2 | Kemeja          |  150000 |
  |           3 | Cokelat         |   25000 |
  |           3 | Keripik Kentang |   20000 |
  |           4 | Ensiklopedia    |  150000 |
  |           4 | Novel           |   80000 |
  |           5 | Kursi           |  300000 |
  |           5 | Meja Belajar    |  450000 |
  |           6 | NULL            |    NULL |
  +-------------+-----------------+---------+
  11 rows in set (0.00 sec)

  ```  
#### CROSS JOIN
ini jarang di gunakan,join ini mengkalikan(kombinasi) data table pertama dengan data di table ke dua. contohnya jika ada 5 data di table pertama dan 5 data di table ke dua, maka akan menghasilkan 25 data hasil kombinasi
* ```sql
  SELECT
    kolom
  FROM table_1
  CROSS JOIN table_2
  ```
* Output
  ```
  mysql> select * from ranks;
  +---------+-----------+
  | rank_id | rank_name |
  +---------+-----------+
  |       1 | Ace       |
  |       2 | 2         |
  |       3 | 3         |
  |       4 | 4         |
  |       5 | 5         |
  |       6 | 6         |
  |       7 | 7         |
  |       8 | 8         |
  |       9 | 9         |
  |      10 | 10        |
  |      11 | Jack      |
  |      12 | Queen     |
  |      13 | King      |
  +---------+-----------+
  13 rows in set (0.00 sec)

  mysql> select * from suits;  
  +---------+-----------+
  | suit_id | suit_name |
  +---------+-----------+
  |       1 | Hearts    |
  |       2 | Diamonds  |
  |       3 | Clubs     |
  |       4 | Spades    |
  +---------+-----------+
  4 rows in set (0.00 sec)
  mysql> select suits.suit_name,ranks.rank_name from suits cross join ranks order by suit_name,rank_name ASC; 
  +-----------+-----------+
  | suit_name | rank_name |
  +-----------+-----------+
  | Clubs     | 10        |
  | Clubs     | 2         |
  | Clubs     | 3         |
  | Clubs     | 4         |
  | Clubs     | 5         |
  | Clubs     | 6         |
  | Clubs     | 7         |
  | Clubs     | 8         |
  | Clubs     | 9         |
  | Clubs     | Ace       |
  | Clubs     | Jack      |
  | Clubs     | King      |
  | Clubs     | Queen     |
  | Diamonds  | 10        |
  | Diamonds  | 2         |
  | Diamonds  | 3         |
  | Diamonds  | 4         |
  | Diamonds  | 5         |
  | Diamonds  | 6         |
  | Diamonds  | 7         |
  | Diamonds  | 8         |
  | Diamonds  | 9         |
  | Diamonds  | Ace       |
  | Diamonds  | Jack      |
  | Diamonds  | King      |
  | Diamonds  | Queen     |
  | Hearts    | 10        |
  | Hearts    | 2         |
  | Hearts    | 3         |
  | Hearts    | 4         |
  | Hearts    | 5         |
  | Hearts    | 5         |
  | Hearts    | 6         |
  | Hearts    | 6         |
  | Hearts    | 7         |
  | Hearts    | 7         |
  | Hearts    | 8         |
  | Hearts    | 9         |
  | Hearts    | 8         |
  | Hearts    | 9         |
  | Hearts    | Ace       |
  | Hearts    | Ace       |
  | Hearts    | Jack      |
  | Hearts    | Jack      |
  | Hearts    | King      |
  | Hearts    | Queen     |
  | Hearts    | King      |
  | Hearts    | Queen     |
  | Spades    | 10        |
  | Spades    | 10        |
  | Spades    | 2         |
  | Spades    | 3         |
  | Spades    | 2         |
  | Spades    | 3         |
  | Spades    | 3         |
  | Spades    | 4         |
  | Spades    | 5         |
  | Spades    | 4         |
  | Spades    | 5         |
  | Spades    | 5         |
  | Spades    | 6         |
  | Spades    | 6         |
  | Spades    | 7         |
  | Spades    | 8         |
  | Spades    | 9         |
  | Spades    | Ace       |
  | Spades    | Jack      |
  | Spades    | King      |
  | Spades    | Queen     |
  +-----------+-----------+
  52 rows in set (0.00 sec)

  ```  
## RELASI TABLE
melakukan relasi tabel menggunakan FOREIGN KEY, dan melakukan SELECT beberapa table menggunakan JOIN.
### One to One
setiap data di tabel hanya boleh berelasi maksimal 1 data di tabel lainnya. cara membuatnya dengan membuat kolom FOREIGN KEY ,lalu set kolom tersebut mengugnakan UNIQUE KEY.atau bisa dengan membuat tabel dengan PRIMARY KEY(ini sudah di pastikan unik).
* ```sql
  CREATE TABLE `akun` (
  `id_akun` int ,
  `nama` varchar(50),
  `email` varchar(50),
  PRIMARY KEY (`id_akun`)
  );

  CREATE TABLE `dompet` (
  `id_dompet` int,
  `id_akun` int,
  `saldo` decimal(10,2),
  PRIMARY KEY (`id_dompet`),
  --id_akun di dalam tabel dompet di beri constraint unique
  CONSTRAINT `id_akun` UNIQUE (`id_akun`),
  --id_akun yang ada di tabel dompet di referensikan ke id_akun yang ada di table akun
  CONSTRAINT `fk_DompetAkun` FOREIGN KEY (`id_akun`) REFERENCES `akun` (`id_akun`)
  )
  ```
### One to Many
relasi antar table di mana satu data bisa berelasi dengan banyak data di table lain.contohnya kategori dan produk. satu kategori bisa memiliki banyak produk.pembuatannya sama seperti relasi one to one hanya saja kita tidak perlu menggunakan UNIQUE KEY, karena datanya memang bisa berkali kali.
* ```sql
  CREATE TABLE kategori (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama_kategori VARCHAR(100),
    PRIMARY KEY (id)
  );

  -- Membuat tabel barang
  CREATE TABLE barang (
      id INT AUTO_INCREMENT,
      nama_barang VARCHAR(100),
      harga DECIMAL(10, 2),
      kategori_id INT,
      PRIMARY KEY (id),
      --kategori_id di referensikan ke id di table kategori dan tidak di beri constraint unique.
      CONSTRAINT 'fk_BarangKategori' FOREIGN KEY (kategori_id) REFERENCES kategori(id) ON DELETE CASCADE
  );
  ```
### Many to Many
relasi di mana data antar tabel bisa berelasi lebih dari satu antar datanya. contohnya tabel barang dan pembeli.satu barang bisa di beli banyak pembeli dan satu pembeli bisa membeli banyak barang. untuk membuatnya tambahkan table order sebagai table penghubung antara table barang dan table pembeli.
* ```sql
  -- Membuat tabel pembeli
  CREATE TABLE pembeli (
      id INT AUTO_INCREMENT,
      nama_pembeli VARCHAR(100),
      alamat VARCHAR(255),
      PRIMARY KEY (id)
  );

  -- Membuat tabel barang
  CREATE TABLE barang (
      id INT AUTO_INCREMENT PRIMARY KEY,
      nama_barang VARCHAR(100),
      harga DECIMAL(10, 2),
      PRIMARY KEY (id)
  );

  -- Membuat tabel order
  CREATE TABLE detail_order (
      id INT AUTO_INCREMENT,
      pembeli_id INT,
      barang_id INT,
      kuantitas INT,
      tanggal_order DATE,
      total DECIMAL(10, 2),
      PRIMARY KEY (id),
      FOREIGN KEY (pembeli_id) REFERENCES pembeli(id) ON DELETE CASCADE,
      FOREIGN KEY (barang_id) REFERENCES barang(id) ON DELETE CASCADE
  );
  ```
## SUBQUERY
merupakan query yang terletak di dalam query utama.kita bisa melakukan pencarian data berdasarkan hasil dari query lain.
### where
contohnya untuk mencari data harga barang di atas rata rata
* ```sql
  SELECT nama,harga from barang WHERE harga > (SELECT AVG(harga) FROM barang);
  ```
* Output :
```
mysql> SELECT nama,harga FROM barang;
+---------------------+-------+
| nama                | harga |
+---------------------+-------+
| mie ayam            |  8000 |
| mie bakso           | 18000 |
| jus jeruk           |  7000 |
| kerupuk             |  2500 |
| jus strawberry      | 10000 |
| batagor             |  7000 |
| mie kocok           | 20000 |
| lemon tea           | 10000 |
| batagor kuah kering |     0 |
| somay               |  9000 |
+---------------------+-------+
10 rows in set (0.00 sec)

mysql> SELECT avg(harga) FROM barang;
+------------+
| avg(harga) |
+------------+
|  9150.0000 |
+------------+
1 row in set (0.00 sec)

mysql> SELECT nama,harga from barang WHERE harga > (SELECT AVG(harga) FROM barang);
+----------------+-------+
| nama           | harga |
+----------------+-------+
| mie bakso      | 18000 |
| jus strawberry | 10000 |
| mie kocok      | 20000 |
| lemon tea      | 10000 |
+----------------+-------+
4 rows in set (0.00 sec)
```
### from
selain di "where" subquery juga bisa di lakukan di "from"
contohnya ingin mencari harga tertinggi dari table hasil query join.
untuk sub query sebaiknya menggunakan AS (alias) untuk mempermudah.
* ```sql
  SELECT MAX(hp.harga) FROM ( SELECT harga FROM item JOIN kategori ON (item.kategori = kategori.nama_kategori)) as hp;
  ```
* Output :
```
mysql> select * from item;                                                                                                  
+-----------+-----------------+---------+------------+
| id_barang | nama_barang     | harga   | kategori   |
+-----------+-----------------+---------+------------+
|         1 | Televisi        | 2500000 | Elektronik |
|         2 | Smartphone      | 3000000 | Elektronik |
|         3 | Kemeja          |  150000 | Pakaian    |
|         4 | Celana Jeans    |  200000 | Pakaian    |
|         5 | Keripik Kentang |   20000 | Makanan    |
|         6 | Cokelat         |   25000 | Makanan    |
|         7 | Novel           |   80000 | Buku       |
|         8 | Ensiklopedia    |  150000 | Buku       |
|         9 | Meja Belajar    |  450000 | Perabotan  |
|        10 | Kursi           |  300000 | Perabotan  |
|        11 | Resident Evil   |  200000 | games      |
+-----------+-----------------+---------+------------+
11 rows in set (0.00 sec)

mysql> select * from kategori;
+-------------+---------------+
| id_kategori | nama_kategori |
+-------------+---------------+
|           1 | Elektronik    |
|           2 | Pakaian       |
|           3 | Makanan       |
|           4 | Buku          |
|           5 | Perabotan     |
|           6 | asesoris      |
+-------------+---------------+
6 rows in set (0.00 sec)

mysql> SELECT MAX(hp.harga) FROM ( SELECT harga FROM item JOIN kategori ON (item.kategori = kategori.nama_kategori)) as hp;
+---------------+
| MAX(hp.harga) |
+---------------+
|       3000000 |
+---------------+
1 row in set (0.00 sec)
```

## SET OPRATOR
SET operator di SQL dipakai untuk menggabungkan hasil query (bukan menggabungkan tabel seperti JOIN).
Artinya, kamu bisa jalankan beberapa SELECT lalu satukan hasilnya jadi satu kumpulan data.
### UNION
Menggabungkan hasil dari dua atau lebih query dan akan Menghapus menghapus data duplikat.
* ```sql
  SELECT name FROM customers UNION SELECT name FROM employees;
  ```
* Output :
```
  mysql> select * from customers;
+----+-------+
| id | name  |
+----+-------+
|  1 | Andi  |
|  2 | Budi  |
|  3 | Citra |
|  4 | Dewi  |
+----+-------+
4 rows in set (0.00 sec)

mysql> select * from employees;
+----+-------+
| id | name  |
+----+-------+
|  1 | Budi  |
|  2 | Citra |
|  3 | Eko   |
|  4 | Fajar |
+----+-------+
4 rows in set (0.00 sec)
mysql> SELECT name FROM customers UNION SELECT name FROM employees;
+-------+
| name  |
+-------+
| Andi  |
| Budi  |
| Citra |
| Dewi  |
| Eko   |
| Fajar |
+-------+
6 rows in set (0.00 sec)
```
### UNION ALL
Sama dengan UNION, tapi tidak menghapus duplikat.
* ```sql
  SELECT name FROM customers UNION ALL SELECT name FROM employees;
  ```
* Output :
```
  mysql> select * from customers;
+----+-------+
| id | name  |
+----+-------+
|  1 | Andi  |
|  2 | Budi  |
|  3 | Citra |
|  4 | Dewi  |
+----+-------+
4 rows in set (0.00 sec)

mysql> select * from employees;
+----+-------+
| id | name  |
+----+-------+
|  1 | Budi  |
|  2 | Citra |
|  3 | Eko   |
|  4 | Fajar |
+----+-------+
4 rows in set (0.00 sec)
mysql> SELECT name FROM customers UNION ALL SELECT name FROM employees;
+-------+
| name  |
+-------+
| Andi  |
| Budi  |
| Citra |
| Dewi  |
| Budi  |
| Citra |
| Eko   |
| Fajar |
+-------+
8 rows in set (0.00 sec)
```
### INTERSECT
untuk ambil baris yang muncul di kedua query,Karena MySQL tidak mendukung langsung, biasanya disimulasikan pakai INNER JOIN atau IN
* ```sql
  SELECT name FROM customers WHERE name IN (SELECT name FROM employees);
  # atau
  SELECT customers.name FROM customers INNER JOIN employees ON (customers.name = employees.name);
  ```
* Output :
```
  mysql> select * from customers;
+----+-------+
| id | name  |
+----+-------+
|  1 | Andi  |
|  2 | Budi  |
|  3 | Citra |
|  4 | Dewi  |
+----+-------+
4 rows in set (0.00 sec)

mysql> select * from employees;
+----+-------+
| id | name  |
+----+-------+
|  1 | Budi  |
|  2 | Citra |
|  3 | Eko   |
|  4 | Fajar |
+----+-------+
4 rows in set (0.00 sec)

mysql> SELECT name FROM customers WHERE name IN (SELECT name FROM employees);
+-------+
| name  |
+-------+
| Budi  |
| Citra |
+-------+
2 rows in set (0.00 sec)

mysql> SELECT customers.name FROM customers INNER JOIN employees ON (customers.name = employees.name);
+-------+
| name  |
+-------+
| Budi  |
| Citra |
+-------+
2 rows in set (0.00 sec)

```
### MINUS
untuk ambil baris yang ada di query pertama tapi tidak ada di query kedua.
Bisa disimulasikan pakai LEFT JOIN ... IS NULL atau NOT IN.
* ```sql
  SELECT name FROM customers WHERE name NOT IN (SELECT name FROM employees);
  #atau
  SELECT * FROM customers LEFT JOIN employees ON (customers.name = employees.name) WHERE employees.name IS NULL;
  ```
* Output :
```
  mysql> select * from customers;
+----+-------+
| id | name  |
+----+-------+
|  1 | Andi  |
|  2 | Budi  |
|  3 | Citra |
|  4 | Dewi  |
+----+-------+
4 rows in set (0.00 sec)

mysql> select * from employees;
+----+-------+
| id | name  |
+----+-------+
|  1 | Budi  |
|  2 | Citra |
|  3 | Eko   |
|  4 | Fajar |
+----+-------+
4 rows in set (0.00 sec)

mysql> SELECT * FROM customers LEFT JOIN employees ON (customers.name = employees.name) WHERE employees.name IS NULL;
+----+------+------+------+
| id | name | id   | name |
+----+------+------+------+
|  1 | Andi | NULL | NULL |
|  4 | Dewi | NULL | NULL |
+----+------+------+------+
2 rows in set (0.00 sec)

mysql> SELECT name FROM customers WHERE name NOT IN (SELECT name FROM employees);
+------+
| name |
+------+
| Andi |
| Dewi |
+------+
2 rows in set (0.00 sec)

```

## TRANSACTION
Transaction adalah sekumpulan operasi SQL yang diperlakukan sebagai satu kesatuan.
Artinya, semua query di dalamnya harus berhasil semua, atau kalau ada yang gagal → semuanya dibatalkan (rollback).

### Aturan Transaction: ACID**
- Atomicity → semua atau tidak sama sekali.
- Consistency → data tetap konsisten.
- Isolation → tiap transaksi terpisah.
- Durability → perubahan yang sudah commit tidak hilang.

### Perintah Utama Transaksi di MySQL
- `START TRANSACTION `atau `BEGIN`: Memulai transaksi baru ( lebih di sarang kan menggunakan START TRANSACTION supaya tidak ambigu dengan BEGIN...END)
- `COMMIT`: Menyimpan semua perubahan dalam transaksi ke database secara permanen.
- `ROLLBACK`: Membatalkan semua perubahan dalam transaksi jika terjadi kesalahan.
- `SAVEPOINT`: Menandai titik dalam transaksi untuk rollback parsial
- `ROLLBACK TO SAVEPOINT`: Mengembalikan transaksi ke savepoint tertentu tanpa membatalkan

Contoh :
```sql
-- Membuat tabel users dengan engine InnoDB untuk mendukung transaksi
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(50),
    saldo INT
) ENGINE=InnoDB;

-- Memulai transaksi
START TRANSACTION;

-- Menambahkan data pertama (user bernama Ali dengan saldo 1000)
INSERT INTO users (nama, saldo) VALUES ('Ali', 1000);

-- Membuat savepoint setelah insert pertama
SAVEPOINT savepoint_ali;

-- Menambahkan data kedua (user bernama Budi dengan saldo 500)
INSERT INTO users (nama, saldo) VALUES ('Budi', 500);

-- Mengembalikan ke savepoint_ali (menghapus insert Budi, tapi Ali tetap ada)
ROLLBACK TO savepoint_ali;

-- Menyimpan perubahan (hanya data Ali yang tersimpan)
COMMIT;

-- Memulai transaksi baru
START TRANSACTION;

-- Menambahkan data lain (user bernama Citra dengan saldo 750)
INSERT INTO users (nama, saldo) VALUES ('Citra', 750);

-- Membatalkan transaksi (data Citra tidak akan tersimpan)
ROLLBACK;

-- Menampilkan isi tabel untuk verifikasi
SELECT * FROM users;
```

Note : 
- transaction tidak mendukung DDL (Data Definiton Language) seperti merubah struktur,membuat tabel,menambah kolom,menghapus tabel,menghapus database dll.
- transaction hanya Mendukung DML (Data Manipulation language) seperti insert,update,delete.
- 
## LOCKING
ketikan menggunakan transaction, secara otomatis data kita di LOCK, hal ini membuat data kita jadi aman. locking ini membuat pihak lain yang akan melakukan perubahan data di paksa menunggu.
selain secara otomatis kita juga bisa melakukannya secara manual. locking manual kadang bisa menyebabkan deadlock. gunakan `SHOW ENGINE INNODB STATUS`
### Row Locking
karena kadang ketika update data kita biasanya melakukan select terlebih dahulu untuk memastikan keberadaan data. kita juga bisa melakukan locking dengan perintah
```sql
SELECT ... FOR UPDATE
```
contoh:
```sql
START TRANSACTION;

SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;
UPDATE accounts SET balance = balance - 200 WHERE id = 1;

COMMIT;
```
### Table Locking
ada dua jenis table lock
#### READ
- Banyak session bisa membaca tabel bersamaan.
- Tidak ada session yang boleh menulis (INSERT, UPDATE, DELETE) sampai lock dilepas.
- Dipakai kalau kita ingin memastikan data tidak berubah saat dibaca.
```sql
LOCK TABLES nama_table READ;
```
```sql
LOCK TABLES accounts READ;

SELECT * FROM accounts;   -- ✅ boleh
UPDATE accounts SET balance = 200 WHERE id = 1;  -- ❌ error / menunggu

UNLOCK TABLES;
```
#### WRITE
- Hanya satu session yang boleh membaca dan menulis tabel.
- Session lain tidak bisa baca/tulis sampai lock dilepas.
- Dipakai kalau programmer mau update banyak data sekaligus dan tidak ingin ada orang lain mengganggu.

```sql
LOCK TABLES nama_table WRITE;
```

```sql
LOCK TABLES accounts WRITE;

UPDATE accounts SET balance = balance + 100;  -- ✅ boleh
SELECT * FROM accounts;                      -- ✅ boleh
-- session lain: SELECT / UPDATE akan ❌ menunggu

UNLOCK TABLES;
```
### Lock instance
Perintah MySQL (mulai versi 8.0.22) untuk mengunci instance database supaya bisa dilakukan backup konsisten.menjamin semua data freeze dalam keadaan konsisten, sehingga dump/snapshot tidak menghasilkan data campur aduk.

- Operasi DDL (ubah struktur tabel, create/drop index, dll) diblokir.
- Operasi DML (INSERT, UPDATE, DELETE) masih bisa jalan dalam banyak kasus, jadi tidak terlalu mengganggu aplikasi.
- Backup tool (seperti mysqldump atau xtrabackup) bisa membaca data dengan kondisi aman.

Dalam lock ini DML masih bisa di lakukan tapi yang di backup adalah snapshoot dari keadaan di titik tertentu.

```sql
LOCK INSTANCE FOR BACKUP;
# jika sudah di backup gunakan
UNLOCK INSTANCE;
```

## USER MANAGEMENT
- Buat user khusus per aplikasi → lebih aman daripada pakai root.
- Batasi akses sesuai kebutuhan → misalnya aplikasi cuma butuh SELECT → jangan dikasih DROP.
- Pakai host restriction → 'user'@'localhost' untuk mencegah akses dari luar.
- Gunakan password kuat → untuk mencegah brute force.
### Membuat User Baru
```sql
CREATE USER 'nama_user'@'localhost' IDENTIFIED BY 'password';
```
- 'nama_user'@'localhost' → user hanya bisa login dari mesin lokal.
- Bisa diganti jadi 'nama_user'@'%' kalau user boleh login dari host mana saja (lebih fleksibel tapi kurang aman).
### Memberikan Hak Akses (Privileges)
```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON nama_database.* TO 'nama_user'@'localhost';
```
- Sebelum memberikan hak akses sebaiknya buat databasenya terlebih dahulu.
- Aplikasi biasanya cuma dikasih hak SELECT, INSERT, UPDATE, DELETE.
- Admin dev bisa dikasih hak lebih luas (misalnya ALL PRIVILEGES). 
  
Contoh full access:
```sql
GRANT ALL PRIVILEGES ON nama_database.* TO 'nama_user'@'localhost';
```
Gunakan `flush` untuk menerapkan perubahan hak akses :
```sql
FLUSH PRIVILEGES;
```
### Mencabut Hak Akses User
```sql
REVOKE privilege_list ON database_name.table_name FROM 'username'@'host';
```
Contoh :

Untuk mencabut hak akses UPDATE
```sql
REVOKE UPDATE ON appku.* FROM 'appuser'@'localhost';
```
Untuk mencabut semua hak akses
```sql
REVOKE ALL PRIVILEGES ON appku.* FROM 'appuser'@'localhost';
```
Untuk mencabut semua hak akses secara global
```sql
REVOKE ALL PRIVILEGES ON *.* FROM 'appuser'@'%';
```
### Melihat Hak Akses User
```sql
SHOW GRANTS FOR 'nama_user'@'localhost';
```
### Mengubah Password User
```sql
ALTER USER 'nama_user'@'localhost' IDENTIFIED BY 'password_baru';
```
### Menghapus User
```sql
DROP USER 'nama_user'@'localhost';
```

## BACKUP DAN RESTORE

### BACKUP
Backup artinya kita menyimpan data (biasanya dalam bentuk file SQL) supaya bisa dipulihkan lagi nanti.
```bash
mysqldump -u username -p nama_database > backup.sql
```
-  -u username → user MySQL (biasanya root atau user admin).
-  -p → minta password.
-  nama_database → database yang mau dibackup.
-  backup.sql → file hasil backup.

#### Backup Semua database
```bash
mysqldump -u username -p --all-databases > alldb_backup.sql
```
#### Backup tabel tertentu
```bash
mysqldump -u username -p nama_database nama_tabel > tabel_backup.sql
```
#### Backup hanya strukturnya saja
```bash
mysqldump -u username -p --no-data nama_database > struktur.sql
```
### RESTORE
Restore artinya kita memulihkan database dari file hasil backup.
#### Restore ke Database Baru
Buat dulu database kosong:
```sql
CREATE DATABASE appku_restore;
```
Lalu jalankan:
```bash
mysql -u username -p appku_restore < backup.sql
```
#### Restore ke Database yang Sama
Hati-hati karena bisa menimpa data lama.
```bash
mysql -u username -p nama_database < backup.sql
```
#### Import Langsung dari MySQL CLI
Kalau sudah login ke MySQL:
```sql
USE nama_database;
SOURCE /path/backup.sql;
```

## QUOTE
Dalam MySQL, ada beberapa jenis quote yang digunakan untuk tujuan berbeda:
### Single Quote (`'...'`)
Digunakan untuk **string value** (nilai data di dalam query).

Contoh:
```sql
SELECT * FROM murids WHERE nama = 'alice';
```
### Double Quote (`"..."`)
Digunakan untuk identifier (nama objek database seperti tabel, kolom, atau database).
⚠️ Catatan: Di MySQL, double quote bisa dipakai jika mode ANSI_QUOTES aktif.
Kalau tidak, double quote akan dianggap sebagai string value, sama seperti single quote.

contoh :
```sql
SELECT * FROM "murids" WHERE "nama" = 'alice';
```
### Backtick (\`...\`)
Backtick adalah cara default di MySQL untuk menandai identifier (nama tabel, kolom, atau database), terutama jika:

- Nama tabel/kolom sama dengan keyword MySQL (misalnya order, select).

- Nama tabel/kolom mengandung spasi atau karakter khusus.

ini paling mana di gunakan karena sudah default mysql

contoh:
```sql
SELECT * FROM `murids` WHERE `nama` = 'alice';
```