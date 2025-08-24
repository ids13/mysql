-- Buat tabel akun terlebih dahulu
CREATE TABLE akun (
    id_akun INT PRIMARY KEY,
    nama VARCHAR(50),
    email VARCHAR(50)
);

-- Isi tabel akun dengan data
INSERT INTO akun (id_akun, nama, email) VALUES
(1, 'Ahmad Fauzi', 'ahmad.fauzi@example.com'),
(2, 'Budi Santoso', 'budi.santoso@example.com'),
(3, 'Citra Lestari', 'citra.lestari@example.com'),
(4, 'Dewi Anggraini', 'dewi.anggraini@example.com'),
(5, 'Eka Putri', 'eka.putri@example.com'),
(6, 'Fahmi Rizki', 'fahmi.rizki@example.com'),
(7, 'Gita Andini', 'gita.andini@example.com'),
(8, 'Hendra Wijaya', 'hendra.wijaya@example.com'),
(9, 'Intan Pratiwi', 'intan.pratiwi@example.com'),
(10, 'Joko Susilo', 'joko.susilo@example.com');

-- Buat tabel dompet yang merujuk ke tabel akun
CREATE TABLE dompet (
    id_dompet INT PRIMARY KEY,
    id_akun INT,
    saldo DECIMAL(10, 2),
    FOREIGN KEY (id_akun) REFERENCES akun(id_akun)
);

-- Isi tabel dompet dengan data
INSERT INTO dompet (id_dompet, id_akun, saldo) VALUES
(1, 1, 100000.00),
(2, 2, 250000.50),
(3, 3, 150000.75),
(4, 4, 500000.00),
(5, 5, 750000.25),
(6, 6, 200000.00),
(7, 7, 300000.50),
(8, 8, 1000000.00),
(9, 9, 120000.75),
(10, 10, 850000.00);

-- Buat tabel pembelian yang merujuk ke tabel akun
CREATE TABLE pembelian (
    id_pembelian INT PRIMARY KEY,
    id_akun INT,
    tanggal DATE,
    jumlah DECIMAL(10, 2),
    FOREIGN KEY (id_akun) REFERENCES akun(id_akun)
);

-- Isi tabel pembelian dengan data, beberapa data yang sama
INSERT INTO pembelian (id_pembelian, id_akun, tanggal, jumlah) VALUES
(1, 1, '2024-01-01', 50000.00),
(2, 2, '2024-01-02', 100000.00),
(3, 3, '2024-01-03', 75000.00),
(4, 1, '2024-01-04', 50000.00),
(5, 2, '2024-01-05', 100000.00),
(6, 3, '2024-01-06', 75000.00),
(7, 4, '2024-01-07', 50000.00),
(8, 5, '2024-01-08', 100000.00),
(9, 6, '2024-01-09', 75000.00),
(10, 7, '2024-01-10', 50000.00);
