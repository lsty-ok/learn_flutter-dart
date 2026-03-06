# 📱 Belajar Flutter & Dart dari Nol
### Laporan Belajar Mandiri | Flutter × Dart

> **Ditulis berdasarkan studi kode nyata:** `CreateTaskScreen` — sebuah form lengkap untuk membuat task di aplikasi Flutter.

---

## 📋 Daftar Isi

1. [Apa itu Dart?](#1-apa-itu-dart)
2. [Apa itu Flutter?](#2-apa-itu-flutter)
3. [Dart: Dasar-Dasar Bahasa](#3-dart-dasar-dasar-bahasa)
4. [Flutter: Konsep Widget](#4-flutter-konsep-widget)
5. [StatelessWidget vs StatefulWidget](#5-statelesswidget-vs-statefulwidget)
6. [Studi Kasus: CreateTaskScreen](#6-studi-kasus-createtaskscreen)
7. [Anatomi Kode Flutter](#7-anatomi-kode-flutter)
8. [Widget-Widget Penting yang Digunakan](#8-widget-widget-penting-yang-digunakan)
9. [Manajemen State dengan setState()](#9-manajemen-state-dengan-setstate)
10. [Layout: Column, Row, dan Wrap](#10-layout-column-row-dan-wrap)
11. [Input & Interaksi User](#11-input--interaksi-user)
12. [Tips & Best Practices](#12-tips--best-practices)
13. [Glosarium Istilah](#13-glosarium-istilah)
14. [Langkah Belajar Selanjutnya](#14-langkah-belajar-selanjutnya)

---

## 1. Apa itu Dart?

**Dart** adalah bahasa pemrograman buatan Google yang diluncurkan tahun 2011. Dart dirancang untuk membangun aplikasi cepat di berbagai platform.

### Karakteristik Dart:
| Fitur | Penjelasan |
|-------|-----------|
| **Typed** | Dart adalah bahasa dengan tipe data yang kuat (*strongly typed*), tapi juga bisa pakai `var` |
| **Object-Oriented** | Semua hal di Dart adalah objek, bahkan angka (int, double) |
| **Null Safety** | Sejak Dart 2.12, variabel tidak bisa bernilai `null` kecuali diberi tanda `?` |
| **Compiled** | Dart bisa dikompilasi ke native code (cepat!) atau JavaScript |
| **Async Native** | Dart punya dukungan bawaan untuk pemrograman asinkron (`async`/`await`) |

### Contoh Kode Dart Sederhana:

```dart
void main() {
  // Variabel dengan tipe eksplisit
  String nama = 'Budi';
  int umur = 20;
  double ipk = 3.85;
  
  // Variabel dengan tipe inferensi (Dart menebak tipenya sendiri)
  var kota = 'Jakarta'; // otomatis jadi String
  
  // Null safety: variabel yang bisa null diberi tanda ?
  String? alamat; // bisa null
  
  print('Halo, nama saya $nama, umur $umur tahun');
  print('IPK: $ipk');
}
```

### Tipe Data Utama Dart:
```dart
// Primitif
int angka = 42;
double desimal = 3.14;
bool benar = true;
String teks = 'Hello';

// Koleksi
List<String> daftar = ['apel', 'mangga', 'jeruk'];
Set<int> unik = {1, 2, 3, 3}; // → {1, 2, 3} (tidak ada duplikat)
Map<String, int> nilai = {'Matematika': 90, 'IPA': 85};
```

---

## 2. Apa itu Flutter?

**Flutter** adalah UI toolkit open-source buatan Google untuk membangun aplikasi **natively compiled** dari satu codebase untuk:
- 📱 Mobile: Android & iOS
- 💻 Desktop: Windows, macOS, Linux
- 🌐 Web: Browser

### Mengapa Flutter?
- **Satu kode, banyak platform** → hemat waktu & tenaga
- **Performa tinggi** → 60/120 FPS karena render langsung ke canvas Skia/Impeller
- **Hot Reload** → ubah kode, langsung tampil tanpa restart
- **Widget yang kaya** → ratusan komponen UI sudah tersedia
- **Komunitas besar** → banyak package di [pub.dev](https://pub.dev)

### Arsitektur Flutter:
```
┌─────────────────────────────────┐
│         Aplikasimu (Dart)       │  ← Kode yang kamu tulis
├─────────────────────────────────┤
│         Framework Flutter       │  ← Widgets, Material, Cupertino
├─────────────────────────────────┤
│         Engine (C++)            │  ← Skia/Impeller rendering
├─────────────────────────────────┤
│    Platform (Android/iOS/etc)   │  ← OS yang dijalankan
└─────────────────────────────────┘
```

---

## 3. Dart: Dasar-Dasar Bahasa

### 3.1 Fungsi (Function)

```dart
// Fungsi sederhana
void sapa() {
  print('Halo!');
}

// Fungsi dengan parameter dan return value
String buatSalam(String nama) {
  return 'Halo, $nama!';
}

// Arrow function (singkatan untuk fungsi satu baris)
String buatSalamSingkat(String nama) => 'Halo, $nama!';

// Fungsi dengan parameter opsional (pakai ?)
void cetakInfo(String nama, {int? umur}) {
  print('Nama: $nama, Umur: ${umur ?? "tidak diketahui"}');
}
```

### 3.2 Class (OOP)

```dart
class Mahasiswa {
  // Properties (atribut)
  String nama;
  String jurusan;
  double ipk;

  // Constructor
  Mahasiswa({
    required this.nama,
    required this.jurusan,
    this.ipk = 0.0, // nilai default
  });

  // Method
  void perkenalan() {
    print('Halo! Saya $nama dari jurusan $jurusan');
  }
}

// Cara pakainya:
void main() {
  var mhs = Mahasiswa(nama: 'Budi', jurusan: 'Informatika', ipk: 3.5);
  mhs.perkenalan();
}
```

### 3.3 Async & Await

```dart
// Future<T> = nilai yang akan tersedia di masa depan
// Mirip Promise di JavaScript

Future<String> ambilData() async {
  // Simulasi delay (misalnya ambil data dari internet)
  await Future.delayed(Duration(seconds: 2));
  return 'Data berhasil diambil!';
}

// Cara memanggilnya:
void main() async {
  print('Mulai mengambil data...');
  String hasil = await ambilData();
  print(hasil); // muncul setelah 2 detik
}
```

> **Kenapa ada `async`/`await` di Flutter?**
> Karena banyak operasi membutuhkan waktu: membuka date picker, mengambil data dari server, membuka file. Dengan `async/await`, aplikasi tidak "freeze" menunggu.

### 3.4 Null Safety

```dart
String nama = 'Budi';      // TIDAK bisa null
String? alamat = null;     // BISA null (pakai ?)

// Cara aman menggunakan variabel nullable:
print(alamat ?? 'Alamat tidak tersedia'); // ?? = nilai default jika null
print(alamat?.length);                    // ?. = akses aman (null jika alamat null)
print(alamat!.length);                    // ! = paksa non-null (BERBAHAYA jika null)
```

---

## 4. Flutter: Konsep Widget

Di Flutter, **segalanya adalah Widget**. Tombol? Widget. Teks? Widget. Padding? Widget. Bahkan seluruh halaman? Widget!

### Widget Tree (Pohon Widget)

Widget disusun seperti pohon — widget induk berisi widget anak:

```
Scaffold
├── AppBar
│   └── Text('Create New Task')
└── Body
    └── SingleChildScrollView
        └── Column
            ├── TextField (Title)
            ├── Row
            │   ├── DatePicker Container
            │   └── TimePicker Container
            ├── Switch (Remind me)
            └── ElevatedButton (Create Task)
```

### Cara Berpikir dalam Flutter:

> **"Compose, don't inherit"** — di Flutter kita menyusun widget-widget kecil menjadi UI yang kompleks, bukan mewarisi class besar.

```dart
// Contoh widget sederhana
Container(
  padding: EdgeInsets.all(16),
  decoration: BoxDecoration(
    color: Colors.yellow,
    borderRadius: BorderRadius.circular(12),
  ),
  child: Text('Ini adalah Container dengan teks di dalamnya'),
)
```

---

## 5. StatelessWidget vs StatefulWidget

Ini adalah salah satu konsep **paling penting** di Flutter!

### StatelessWidget — Widget Statis

```dart
class KartuProfil extends StatelessWidget {
  final String nama;
  final String foto;

  const KartuProfil({
    super.key,
    required this.nama,
    required this.foto,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Column(
        children: [
          Image.network(foto),
          Text(nama),
        ],
      ),
    );
  }
}
```

**Kapan pakai StatelessWidget?**
- Tampilan tidak berubah setelah dibuat
- Konten hanya bergantung pada data yang diberikan dari luar
- Contoh: kartu profil, header, footer, item list

### StatefulWidget — Widget Dinamis

```dart
class Penghitung extends StatefulWidget {
  const Penghitung({super.key});

  @override
  State<Penghitung> createState() => _PenghitungState();
}

class _PenghitungState extends State<Penghitung> {
  int angka = 0; // ← ini adalah STATE (data yang bisa berubah)

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Angka: $angka'),
        ElevatedButton(
          onPressed: () {
            setState(() {    // ← setState memberitahu Flutter: "gambar ulang!"
              angka++;
            });
          },
          child: Text('Tambah'),
        ),
      ],
    );
  }
}
```

**Kapan pakai StatefulWidget?**
- Ada data yang berubah → tampilan ikut berubah
- Toggle on/off
- Form input
- Animasi
- Countdown timer

### Perbandingan:

| Aspek | StatelessWidget | StatefulWidget |
|-------|----------------|----------------|
| Data berubah? | ❌ Tidak | ✅ Ya |
| setState() | ❌ Tidak ada | ✅ Ada |
| Performa | Lebih ringan | Sedikit lebih berat |
| Contoh | Icon, Text statis | Form, Toggle, Counter |

---

## 6. Studi Kasus: CreateTaskScreen

Kode `CreateTaskScreen` adalah contoh **StatefulWidget yang nyata** dengan banyak fitur interaktif. Mari kita bedah satu per satu!

### 6.1 Daftar State yang Dikelola

```dart
class _CreateTaskScreenState extends State<CreateTaskScreen> {
  // Controller untuk TextField
  final TextEditingController _titleController = TextEditingController();
  final TextEditingController _descController = TextEditingController();
  final TextEditingController _linkController = TextEditingController();

  // State 1: Priority yang dipilih
  String _selectedPriority = 'Medium';

  // State 2: Set kategori yang dipilih (bisa lebih dari satu)
  Set<String> _selectedCategories = {'Study'};

  // State 3: Status toggle reminder
  bool _remindMe = true;

  // State 4: Tanggal yang dipilih (nullable)
  DateTime? _selectedDate;

  // State 5 & 6: Waktu mulai dan selesai (nullable)
  TimeOfDay? _startTime;
  TimeOfDay? _endTime;
}
```

**Pelajaran:** Setiap hal yang bisa berubah di UI → simpan sebagai variabel state, dan gunakan `setState()` setiap kali mengubahnya.

### 6.2 Pola Pemilihan Tanggal & Waktu

```dart
// Fungsi async untuk memilih tanggal
Future<void> _pickDate() async {
  // showDatePicker mengembalikan Future<DateTime?>
  // → program menunggu user memilih tanggal
  final DateTime? picked = await showDatePicker(
    context: context,
    initialDate: _selectedDate ?? DateTime.now(),
    firstDate: DateTime(2024),
    lastDate: DateTime(2030),
  );

  // Hanya update state jika user tidak menekan Cancel
  if (picked != null) {
    setState(() {
      _selectedDate = picked; // update state → UI gambar ulang
    });
  }
}
```

**Pola yang umum dipakai:**
1. Tampilkan dialog/picker dengan `await`
2. Terima hasil (bisa null jika user cancel)
3. Cek apakah hasilnya tidak null
4. Panggil `setState()` untuk update tampilan

### 6.3 Pemilihan Banyak Kategori dengan Set

```dart
// Set<String> memastikan tidak ada kategori yang sama dipilih dua kali
Set<String> _selectedCategories = {'Study'};

// Toggle: jika sudah dipilih → hapus, jika belum → tambahkan
void toggleCategory(String category) {
  setState(() {
    if (_selectedCategories.contains(category)) {
      _selectedCategories.remove(category); // batalkan pilihan
    } else {
      _selectedCategories.add(category); // tambahkan pilihan
    }
  });
}
```

**Mengapa Set dan bukan List?**
- `Set` otomatis memastikan tidak ada duplikat
- `Set.contains()` lebih cepat dari `List.contains()`
- Secara semantik lebih tepat untuk "pilihan yang sudah dipilih"

### 6.4 Validasi Form Sederhana

```dart
void _onCreateTask() {
  // Cek apakah judul kosong
  if (_titleController.text.trim().isEmpty) {
    // Tampilkan pesan error
    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(
        content: Text('Judul task tidak boleh kosong!'),
        backgroundColor: Colors.redAccent,
      ),
    );
    return; // hentikan eksekusi
  }

  // Jika valid, lanjutkan...
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('Task berhasil dibuat!')),
  );
}
```

---

## 7. Anatomi Kode Flutter

### 7.1 Import

```dart
import 'package:flutter/material.dart';
// ↑ Mengimpor semua widget Material Design dari Flutter
// Wajib ada di hampir setiap file Flutter
```

### 7.2 Struktur Dasar StatefulWidget

```dart
// BAGIAN 1: Definisi Widget
class NamaWidget extends StatefulWidget {
  const NamaWidget({super.key}); // super.key untuk optimasi

  @override
  State<NamaWidget> createState() => _NamaWidgetState();
  // ↑ Membuat pasangan State untuk widget ini
}

// BAGIAN 2: State Class (di sinilah logika & data disimpan)
class _NamaWidgetState extends State<NamaWidget> {
  // Variabel-variabel state di sini...

  @override
  void dispose() {
    // Bersihkan resource di sini (controller, listener, dll)
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    // Kembalikan tampilan widget
    return Scaffold(/* ... */);
  }
}
```

### 7.3 Lifecycle StatefulWidget

```
initState()   → dipanggil sekali saat widget pertama dibuat
    ↓
build()       → dipanggil setiap kali setState() dipanggil
    ↓
...           → user berinteraksi, setState() dipanggil, build() lagi
    ↓
dispose()     → dipanggil saat widget dihapus dari pohon widget
```

```dart
@override
void initState() {
  super.initState(); // WAJIB dipanggil pertama
  // Inisialisasi data, mulai animasi, subscribe ke stream, dll
}

@override
void dispose() {
  _controller.dispose(); // Bersihkan controller
  super.dispose();       // WAJIB dipanggil terakhir
}
```

---

## 8. Widget-Widget Penting yang Digunakan

### 8.1 Scaffold

```dart
Scaffold(
  backgroundColor: Colors.white,
  appBar: AppBar(/* ... */),
  body: /* ... */,
  bottomNavigationBar: /* ... */,
  floatingActionButton: /* ... */,
)
```

`Scaffold` adalah "kerangka" halaman Flutter. Seperti skeleton HTML, ia menyediakan struktur dasar.

### 8.2 Container

```dart
Container(
  width: double.infinity,  // lebar penuh layar
  height: 100,
  padding: EdgeInsets.all(16),
  margin: EdgeInsets.symmetric(vertical: 8),
  decoration: BoxDecoration(
    color: Colors.yellow,
    borderRadius: BorderRadius.circular(12),  // sudut bulat
    border: Border.all(color: Colors.grey),   // border
    boxShadow: [BoxShadow(blurRadius: 8)],    // bayangan
  ),
  child: Text('Isi Container'),
)
```

### 8.3 GestureDetector

```dart
GestureDetector(
  onTap: () {
    // Kode yang dijalankan saat ditap
    print('Ditap!');
  },
  onLongPress: () {
    print('Ditahan!');
  },
  child: Container(/* tampilan yang bisa ditap */),
)
```

`GestureDetector` membungkus widget apapun agar bisa mendeteksi sentuhan user.

### 8.4 AnimatedContainer

```dart
AnimatedContainer(
  duration: Duration(milliseconds: 200), // durasi animasi
  curve: Curves.easeInOut,               // kurva animasi
  // Ketika nilai-nilai di bawah berubah, Flutter animasi secara otomatis!
  color: isSelected ? Colors.yellow : Colors.white,
  padding: EdgeInsets.all(isSelected ? 20 : 12),
  child: Text('Animated!'),
)
```

Seperti `Container` biasa, tapi perubahan tampilan dianimasikan secara otomatis!

### 8.5 TextField

```dart
final controller = TextEditingController();

TextField(
  controller: controller,  // untuk mengambil teks yang diketik
  maxLines: 1,             // jumlah baris (null = unlimited)
  keyboardType: TextInputType.emailAddress, // jenis keyboard
  decoration: InputDecoration(
    hintText: 'Masukkan email...',
    labelText: 'Email',
    prefixIcon: Icon(Icons.email),
    border: OutlineInputBorder(
      borderRadius: BorderRadius.circular(12),
    ),
  ),
  onChanged: (value) {
    print('Teks berubah: $value');
  },
)

// Membaca nilai dari controller:
String teks = controller.text;
```

### 8.6 Switch

```dart
bool isAktif = true;

Switch(
  value: isAktif,                  // nilai saat ini
  onChanged: (bool nilaiBaru) {    // dipanggil saat digeser
    setState(() {
      isAktif = nilaiBaru;
    });
  },
  activeColor: Colors.green,       // warna knob saat aktif
  activeTrackColor: Colors.lightGreen, // warna track saat aktif
)
```

### 8.7 ElevatedButton

```dart
ElevatedButton(
  onPressed: () {
    // Aksi saat ditekan
  },
  style: ElevatedButton.styleFrom(
    backgroundColor: Colors.yellow,
    foregroundColor: Colors.black,
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(30),
    ),
    elevation: 4,
    padding: EdgeInsets.symmetric(horizontal: 32, vertical: 16),
  ),
  child: Text('Tekan Saya'),
)
```

---

## 9. Manajemen State dengan setState()

`setState()` adalah cara paling sederhana untuk mengelola state di Flutter.

### Cara Kerja setState():

```
User tap tombol
      ↓
onPressed() dipanggil
      ↓
setState() dipanggil dengan perubahan data
      ↓
Flutter tandai widget sebagai "perlu di-rebuild"
      ↓
build() dipanggil ulang
      ↓
Flutter hitung perbedaan (diffing)
      ↓
Hanya bagian yang berubah yang digambar ulang (efisien!)
```

### Aturan setState():

```dart
// ✅ BENAR: ubah state di dalam setState()
setState(() {
  _counter++;
  _text = 'Baru';
});

// ❌ SALAH: ubah state di luar setState() (UI tidak update!)
_counter++;
setState(() {}); // tidak efisien

// ❌ SALAH: jangan panggil setState() di dalam build()
@override
Widget build(BuildContext context) {
  setState(() {}); // INI MENYEBABKAN INFINITE LOOP!
  return Container();
}
```

### setState() hanya berlaku untuk widget itu sendiri:

```dart
// Jika kamu punya ParentWidget dan ChildWidget,
// setState() di ChildWidget TIDAK mempengaruhi ParentWidget
// (dan sebaliknya untuk Parent → Child yang berbeda)

// Untuk berbagi state antar widget: gunakan
// - Provider
// - Riverpod  
// - Bloc/Cubit
// (Ini topik lanjutan — State Management)
```

---

## 10. Layout: Column, Row, dan Wrap

### Column — Susun Vertikal

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,      // alignment vertikal
  crossAxisAlignment: CrossAxisAlignment.start,     // alignment horizontal
  children: [
    Text('Item 1'),
    Text('Item 2'),
    Text('Item 3'),
  ],
)
```

### Row — Susun Horizontal

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceBetween, // alignment horizontal
  crossAxisAlignment: CrossAxisAlignment.center,     // alignment vertikal
  children: [
    Text('Kiri'),
    Spacer(), // mengisi ruang kosong di antara
    Text('Kanan'),
  ],
)
```

### Expanded — Isi Ruang yang Tersisa

```dart
Row(
  children: [
    Expanded(
      flex: 2,              // ambil 2 bagian
      child: Text('Lebar'),
    ),
    Expanded(
      flex: 1,              // ambil 1 bagian
      child: Text('Sempit'),
    ),
  ],
)
// Hasilnya: kolom pertama 2x lebih lebar dari kolom kedua
```

### Wrap — Pindah Baris Otomatis

```dart
Wrap(
  spacing: 8,    // jarak horizontal antar item
  runSpacing: 8, // jarak vertikal antar baris
  children: [
    Chip(label: Text('Flutter')),
    Chip(label: Text('Dart')),
    Chip(label: Text('Android')),
    Chip(label: Text('iOS')),
    // Jika tidak muat, otomatis pindah ke baris berikutnya
  ],
)
```

### Diagram Perbandingan:

```
Column:          Row:             Wrap:
┌───┐            ┌─┬─┬─┐         ┌─┬─┬─┐
│ 1 │            │1│2│3│         │1│2│3│
├───┤            └─┴─┴─┘         ├─┼─┘
│ 2 │                            │4│5│
├───┤                            └─┴─┘
│ 3 │
└───┘
```

---

## 11. Input & Interaksi User

### 11.1 TextEditingController

```dart
// 1. Buat controller (di dalam State class)
final TextEditingController _ctrl = TextEditingController();

// 2. Hubungkan ke TextField
TextField(controller: _ctrl)

// 3. Baca nilainya kapan saja
String nilai = _ctrl.text;
String trimmed = _ctrl.text.trim(); // hapus spasi di awal/akhir

// 4. Set nilai programmatically
_ctrl.text = 'Nilai baru';

// 5. Clear (kosongkan)
_ctrl.clear();

// 6. WAJIB dispose saat tidak dipakai
@override
void dispose() {
  _ctrl.dispose(); // mencegah memory leak!
  super.dispose();
}
```

### 11.2 showDatePicker & showTimePicker

```dart
// Date Picker
final DateTime? tanggal = await showDatePicker(
  context: context,
  initialDate: DateTime.now(),
  firstDate: DateTime(2020),
  lastDate: DateTime(2030),
);
if (tanggal != null) {
  // user memilih tanggal
}

// Time Picker
final TimeOfDay? waktu = await showTimePicker(
  context: context,
  initialTime: TimeOfDay.now(),
);
if (waktu != null) {
  // user memilih waktu
  int jam = waktu.hour;
  int menit = waktu.minute;
}
```

### 11.3 SnackBar — Pesan Singkat

```dart
ScaffoldMessenger.of(context).showSnackBar(
  SnackBar(
    content: Text('Berhasil disimpan!'),
    backgroundColor: Colors.green,
    duration: Duration(seconds: 3),
    action: SnackBarAction(
      label: 'UNDO',
      onPressed: () {
        // batalkan aksi
      },
    ),
  ),
);
```

### 11.4 Navigator — Navigasi Antar Halaman

```dart
// Buka halaman baru
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => HalamanBaru()),
);

// Kembali ke halaman sebelumnya
Navigator.pop(context);

// Buka halaman baru dan hapus halaman saat ini dari stack
Navigator.pushReplacement(
  context,
  MaterialPageRoute(builder: (context) => HalamanLogin()),
);
```

---

## 12. Tips & Best Practices

### 12.1 Penamaan Konvensi Dart/Flutter

```dart
// Class → PascalCase
class CreateTaskScreen {}
class UserProfile {}

// Variabel, fungsi, parameter → camelCase
String userName = 'Budi';
void pickDate() {}

// Konstanta → camelCase atau SCREAMING_SNAKE_CASE
const double kDefaultPadding = 16.0;
const String APP_NAME = 'MyApp';

// File → snake_case
// create_task_screen.dart
// user_profile.dart
```

### 12.2 Pisahkan Widget Besar Menjadi Kecil

```dart
// ❌ KURANG BAIK: satu build() yang sangat panjang
Widget build(BuildContext context) {
  return Column(
    children: [
      // ... 200 baris kode ...
    ],
  );
}

// ✅ LEBIH BAIK: pisahkan menjadi method helper
Widget build(BuildContext context) {
  return Column(
    children: [
      _buildHeaderSection(),
      _buildFormSection(),
      _buildSubmitButton(),
    ],
  );
}

Widget _buildHeaderSection() { /* ... */ }
Widget _buildFormSection() { /* ... */ }
Widget _buildSubmitButton() { /* ... */ }
```

### 12.3 Selalu dispose() Controller

```dart
// Setiap TextEditingController, AnimationController, ScrollController, dll
// HARUS di-dispose() saat widget dihancurkan
@override
void dispose() {
  _titleController.dispose();
  _descController.dispose();
  _animController.dispose();
  super.dispose(); // panggil super.dispose() di akhir
}
```

### 12.4 Gunakan const untuk Widget Statis

```dart
// ✅ BAIK: pakai const untuk widget yang tidak berubah
const SizedBox(height: 16)
const Text('Label', style: TextStyle(fontWeight: FontWeight.bold))

// Mengapa? → Flutter tidak perlu membuat objek baru setiap rebuild
// → performa lebih baik!
```

### 12.5 Hindari Logic di dalam build()

```dart
// ❌ KURANG BAIK: logic kompleks di build()
Widget build(BuildContext context) {
  final formattedDate = date == null
      ? 'Belum dipilih'
      : '${date!.day}/${date!.month}/${date!.year}';
  // ...
}

// ✅ LEBIH BAIK: pindahkan ke method terpisah
String _formatDate(DateTime? date) {
  if (date == null) return 'Belum dipilih';
  return '${date.day}/${date.month}/${date.year}';
}

Widget build(BuildContext context) {
  // build() menjadi lebih bersih
  Text(_formatDate(_selectedDate))
}
```

---

## 13. Glosarium Istilah

| Istilah | Penjelasan |
|---------|-----------|
| **Widget** | Komponen UI di Flutter, segalanya adalah widget |
| **StatelessWidget** | Widget yang tampilannya tidak berubah |
| **StatefulWidget** | Widget yang tampilannya bisa berubah |
| **State** | Data yang ketika berubah, menyebabkan UI berubah |
| **setState()** | Fungsi untuk memberitahu Flutter ada state yang berubah |
| **build()** | Method yang mengembalikan tampilan widget |
| **dispose()** | Method untuk membersihkan resource saat widget dihapus |
| **context** | Informasi tentang posisi widget dalam widget tree |
| **Scaffold** | Kerangka dasar halaman (AppBar + Body + FAB, dll) |
| **MaterialApp** | Root aplikasi yang menggunakan Material Design |
| **Navigator** | Sistem navigasi antar halaman |
| **Future\<T\>** | Nilai yang akan tersedia di masa depan (async) |
| **async/await** | Kata kunci untuk menunggu operasi async |
| **null safety** | Fitur Dart yang mencegah error null pointer |
| **TextEditingController** | Objek untuk mengontrol dan membaca TextField |
| **hot reload** | Fitur Flutter untuk update tampilan tanpa restart |
| **pub.dev** | Repositori package Flutter/Dart |
| **pubspec.yaml** | File konfigurasi project Flutter (dependencies, assets) |

---

## 14. Langkah Belajar Selanjutnya

### 🟢 Pemula (sudah dipelajari)
- [x] Dart dasar (variabel, fungsi, class)
- [x] Widget dasar (Text, Container, Row, Column)
- [x] StatefulWidget & setState()
- [x] Form input (TextField, Switch, Button)
- [x] Navigasi dasar (Navigator.push, pop)

### 🟡 Menengah (pelajari berikutnya)
- [ ] **State Management**: Provider, Riverpod, atau Bloc
- [ ] **HTTP & API**: package `http` atau `dio`
- [ ] **Local Database**: SQLite dengan `sqflite` atau Hive
- [ ] **Firebase**: Authentication, Firestore, Storage
- [ ] **Routing**: GoRouter untuk navigasi yang lebih kompleks
- [ ] **Animasi**: AnimationController, Tween, AnimatedBuilder

### 🔴 Lanjutan
- [ ] **Clean Architecture**: Repository pattern, Use Cases
- [ ] **Testing**: Unit test, Widget test, Integration test
- [ ] **Performance Optimization**: Profiling, ListView.builder
- [ ] **Custom Paint**: Menggambar grafis kustom
- [ ] **Platform Channels**: Komunikasi dengan kode native (Android/iOS)

### 📚 Sumber Belajar Rekomendasi

| Sumber | Link | Tipe |
|--------|------|------|
| Dokumentasi Resmi Flutter | [flutter.dev/docs](https://flutter.dev/docs) | Teks |
| Flutter YouTube Channel | [youtube.com/@flutterdev](https://youtube.com/@flutterdev) | Video |
| DartPad (coba kode online) | [dartpad.dev](https://dartpad.dev) | Interaktif |
| Flutter & Dart - The Complete Guide | Udemy | Kursus |
| pub.dev (package Flutter) | [pub.dev](https://pub.dev) | Package |
| FlutterFire (Firebase) | [firebase.flutter.dev](https://firebase.flutter.dev) | Dokumentasi |

---

## 🎯 Kesimpulan

Dari belajar kode `CreateTaskScreen`, kita sudah memahami:

1. **Dart** adalah bahasa yang mudah dipelajari dengan fitur modern seperti null safety dan async/await
2. **Flutter** membangun UI dengan menyusun widget-widget kecil
3. **StatefulWidget** adalah cara mengelola data yang berubah-ubah di Flutter
4. **setState()** adalah jembatan antara perubahan data dan perubahan tampilan
5. Widget layout seperti **Column, Row, Wrap, Expanded** adalah fondasi untuk menyusun UI
6. **TextEditingController** dan **GestureDetector** untuk menangani input user

> 💡 **Tips akhir**: Cara terbaik belajar Flutter adalah dengan **langsung praktik** — coba ubah kode yang sudah ada, tambahkan fitur baru, dan buat project kecil sendiri. Jangan takut error, karena dari error kita belajar paling banyak!

---

*📅 Dibuat: Maret 2025 | Flutter SDK: 3.x | Dart SDK: 3.x*

*🔗 Referensi utama: [flutter.dev](https://flutter.dev) | [dart.dev](https://dart.dev)*
