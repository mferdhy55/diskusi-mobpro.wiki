1.Theme, Style, Attributes memiliki perbedaan diantaranya adalah :

Theme digunakan untuk mengubah keseluruhan gaya pada tampilan aplikasi. Mulai dari warna, dan text.
Style digunakan untuk membuat reusable styling information, seperti font dan warna. Baik untuk mendeklarasikan set kecil desain umum yang digunakan di seluruh aplikasi.
Attributes digunakan untuk pendeklarasian margin padding.
2.Karena sp akan menyesuaikan screen density pengguna, menghindari perbedaan pixel pada perangkat penggunan agar tetap konsisten.

3.Material Design adalah bahasa visual yang dikembangkan oleh Google yang menggunakan prinsip classic design yang baik untuk membangun sistem yang memungkinkan untuk pengalaman terpadu di seluruh platform dan ukuran perangkat.

4.Style berisi theme
Dimens berisi nilai untuk padding, margin agar menjaga konsistensi
Colors berisi nilai kode warna.
5.Untuk membuat aplikasi support RTL kita harus menambahkan kode
<application ... android:supportsRtl="true"> pada file manifest.

6.Untuk memenuhi pengguna yang memiliki kebutuhan khusus pada saat menggunakan aplikasi. kita perlu menambahkan kode android:contentDescription= pada setiap component yang ada di aplikasi yang berguna untuk fitur Talk Back.

7.Untuk mengaktifkan Dark Theme pada aplikasi kita perlu mengganti theme pada style.xml dari parent theme Light ke DayNight seperti ini <style name="AppTheme" parent="Theme.MaterialComponents.DayNight.NoActionBar"> lalu pada MainActivity tambahkan kode AppCompatDelegate.setDefaultNightMode(AppCompatDelegate.MODE_NIGHT_YES)
