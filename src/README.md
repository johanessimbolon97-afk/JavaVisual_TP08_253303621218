## TP8 - Implementasi GUI Swing dan MVC

### 1. Screenshot Tampilan Utama
**Sebelum (5 karakter — Rata-rata Level: 4.00):**
![Screenshot Sebelum](../Screenshot%202026-12-19%20225245.png)
**Sesudah (+Lancelot Lv.10 — Rata-rata Level: 5.00):**
![Screenshot Sesudah](../Screenshot%202026-12-19%20225301.png) 

### 2. Aliran Data (MVC)
Aliran data diawali dari `Main.java` yang menginisialisasi data karakter awal dan menyimpannya ke dalam objek `CharacterManager` (**Model**). Selanjutnya, `Main` menjalankan GUI di *Event Dispatch Thread* melalui `SwingUtilities.invokeLater()` serta meneruskan objek `CharacterManager` tersebut ke konstruktor `MainWindow` (**View**). Di dalam `MainWindow`, View memanggil `getAllCharacters()`, `getTotalCharacters()`, dan `getAverageLevel()` langsung dari Model untuk menampilkan daftar karakter secara dinamis menggunakan loop beserta statistik rata-rata level tanpa menaruh logika kalkulasi di dalam View.

### 3. Daftar Karakter Baru
- **Arwen (Type: HEALER, Level: 6)**: Ditambahkan untuk melengkapi keberagaman peran (*class*) pendukung dalam tim. Level 6 dipilih agar menjadi karakter dengan level tertinggi pada tim awal (5 karakter).
- **Frodo (Type: ARCHER, Level: 2)**: Ditambahkan sebagai karakter jarak jauh berlevel rendah untuk menguji variasi distribusi level dan sensitivitas perhitungan rata-rata.

### 4. Link Dokumen Analisis (Google Docs)
[JavaVisual_TP08_253303621218_JohannesNoelSimbolon](https://docs.google.com/document/d/1syxcy1OQiJscazuqWfPLM-i-lcLtojSy9JkoJzlrMng/edit?usp=sharing)