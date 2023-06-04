eFilingAPI

>> Persiapan
API ini berfungsi sebagai one database penyimpanan file. Beberapa hal yang perlu dipersiapkan sebelum menggunakan API ini yaitu :
1. Pastikan anda sudah memiliki database sql server dengan nama "eFilingAPI"
2. Atur connection string pada file "appsettings.json"

>> Daftar semua metode yang diekspos oleh API :
1. FileInfo/{id}
berfungsi untuk melihat detail informasi pada sebuah file berdasarkan "id"

2. ListFile
berfungsi untuk melihat semua file yang ada pada one database

3. UploadFileAttachment
berfungsi untuk menambahkan dan melakukan upload file baru pada one database

4. DownloadFile/{id}
berfungsi untuk melakukan download pada file yang sudah terupload di one database

5. UpdateFileAttachment
berfungsi untuk melakukan update informasi dan juga file yang sudah terupload di one database

6. DeleteFile/{id}
berfungsi untuk melakukan delete file yang sudah terupload di one database

API ini masih banyak yang harus dikembangkan seperti :
- Menambahkan hak akses untuk proses transaksinya
- Menambahkan service create folder untuk membedakan path file (keperluan antar department)
- Menambahkan service view document
- Menambahkan fitur email reminder apabila dibutuhkan untuk dokumen Legal
- Dan masih banyak hal lagi yang bisa ditambahkan untuk mengembangkan API ini