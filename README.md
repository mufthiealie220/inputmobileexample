# Input Data Mahasiswa - Flutter Application

Aplikasi ini mendemonstrasikan proses passing data antar halaman dalam Flutter menggunakan mekanisme Constructor.

## Proses Passing Data

1. **Input Data (form_data.dart)**
   - Data diinput melalui `TextFormField` untuk nama, NIM, dan tahun lahir
   - Setiap field memiliki validasi untuk memastikan data tidak kosong
   - Data disimpan dalam `TextEditingController` untuk masing-masing field

2. **Pengiriman Data**
   - Ketika tombol "Tampilkan Data" ditekan, data dikirim ke halaman `TampilData`
   - Pengiriman data dilakukan melalui constructor `TampilData`
   - Kode pengiriman data:
   ```dart
   Navigator.push(
     context,
     MaterialPageRoute(
       builder: (context) => TampilData(
         nama: _namaController.text,
         nim: _nimController.text,
         tahunLahir: _tahunLahirController.text,
       ),
     ),
   );
   ```

3. **Penerimaan Data (tampil_data.dart)**
   - Data diterima melalui constructor class `TampilData`
   - Parameter constructor dibuat required untuk memastikan data terisi:
   ```dart
   const TampilData({
     Key? key,
     required this.nama,
     required this.nim,
     required this.tahunLahir,
   }) : super(key: key);
   ```
   - Data yang diterima disimpan dalam variable final dan dapat langsung digunakan dalam widget

4. **Tampilan Data**
   - Data yang diterima ditampilkan dalam format yang terstruktur
   - Umur dihitung otomatis berdasarkan tahun lahir yang diinput
   - Terdapat tombol kembali untuk navigasi ke halaman form

## Keunggulan Pendekatan Ini

1. **Type Safety**: Data yang dikirim terjamin tipenya karena menggunakan parameter yang explicitly typed
2. **Required Parameters**: Memastikan semua data yang diperlukan tersedia saat pembuatan widget
3. **Immutability**: Data bersifat final sehingga tidak dapat diubah setelah diterima
4. **Clean Architecture**: Pemisahan antara form input dan tampilan data membuat kode lebih terorganisir
