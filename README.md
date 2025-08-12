<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Perpustakaan Sekolah</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>📚 Perpustakaan Sekolah</h1>
        <p>Sistem Peminjaman Buku Online</p>
    </header>

    <main>
        <section class="buku-list">
            <h2>Daftar Buku</h2>
            <table>
                <thead>
                    <tr>
                        <th>Judul Buku</th>
                        <th>Pengarang</th>
                        <th>Stok</th>
                    </tr>
                </thead>
                <tbody id="daftarBuku">
                    <tr>
                        <td>Matematika Kelas 8</td>
                        <td>Budi Santoso</td>
                        <td>5</td>
                    </tr>
                    <tr>
                        <td>Bahasa Indonesia Kelas 9</td>
                        <td>Siti Aminah</td>
                        <td>3</td>
                    </tr>
                    <tr>
                        <td>IPA Fisika Kelas 7</td>
                        <td>Rudi Hartono</td>
                        <td>4</td>
                    </tr>
                </tbody>
            </table>
        </section>

        <section class="form-pinjam">
            <h2>Form Peminjaman Buku</h2>
            <form id="pinjamForm">
                <label>Nama Siswa:</label>
                <input type="text" id="nama" required>

                <label>Kelas:</label>
                <input type="text" id="kelas" required>

                <label>Judul Buku:</label>
                <input type="text" id="judulBuku" required>

                <label>Tanggal Pinjam:</label>
                <input type="date" id="tanggalPinjam" required>

                <button type="submit">Pinjam</button>
            </form>
        </section>
    </main>

    <footer>
        <p>© 2025 Perpustakaan Sekolah</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
