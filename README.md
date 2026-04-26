# Laporan Praktikum 1 Otomata
## Token dan Lexical Analyzer Berbasis Python

### Anggota Kelompok 9
| No | Nama                | NRP        |
|----|---------------------|------------|
| 1  | Naufal Daffa Alfa Zain            | 5025241066   |
| 2  | Muhamad Aziz Romdhoni             | 5025241071   |
| 3  | Anak Agung Putu Arda Nareswara    | 5025241074   |
---

## 1. Pendahuluan

### 1.1 Latar Belakang

Dalam dunia pemrograman, sebelum sebuah kode program bisa dieksekusi oleh komputer, ia harus terlebih dahulu melewati serangkaian proses penerjemahan yang disebut *kompilasi*. Salah satu tahap paling awal dan fundamental dari proses kompilasi adalah **analisis leksikal** (*lexical analysis*). Pada tahap inilah, rangkaian karakter dalam kode sumber dipecah menjadi satuan-satuan terkecil yang bermakna, yang kemudian disebut **token**.

Konsep analisis leksikal sangat erat kaitannya dengan materi teori bahasa dan otomata, khususnya pada pembahasan **grammar** dan **finite automata**. Sebuah lexical analyzer pada dasarnya berperilaku seperti finite automaton, yaitu membaca karakter masukan satu per satu, berpindah dari satu *state* ke *state* berikutnya berdasarkan karakter yang dibaca, dan akhirnya memutuskan apakah rangkaian karakter tersebut membentuk token yang valid.

Praktikum ini dilatarbelakangi oleh kebutuhan untuk memahami secara praktis bagaimana sebuah program dapat "membaca" program lain, mengenali pola-pola tertentu sesuai dengan aturan grammar yang telah didefinisikan, lalu mengklasifikasikannya ke dalam kategori-kategori token yang bermakna.

### 1.2 Tujuan

Tujuan dari praktikum ini adalah membangun sebuah program yang mampu membaca kode sumber dari program lain sebagai masukan, lalu menghasilkan daftar token lengkap beserta klasifikasinya. Token-token tersebut dikelompokkan ke dalam empat kategori utama sesuai dengan spesifikasi soal, antara lain *reserve words*, simbol dan tanda baca, variabel, serta kalimat matematika. Selain itu, program juga dirancang dengan antarmuka grafis yang mudah digunakan sehingga pengguna dapat memasukkan kode secara langsung, memuat file eksternal, dan melihat hasil analisis secara terstruktur.

---

## 2. Dasar Teori

### 2.1 Lexical Analysis

Lexical analysis atau analisis leksikal adalah fase pertama dari proses kompilasi. Tugasnya adalah membaca teks program karakter demi karakter dari kiri ke kanan, lalu mengelompokkan urutan karakter tersebut menjadi unit-unit yang bermakna. Proses ini juga sering disebut sebagai *scanning* atau *tokenizing*. Komponen yang menjalankan tugas ini disebut **lexical analyzer** atau **lexer**.

Dalam arsitektur compiler modern, lexer bertugas menyederhanakan input bagi fase berikutnya (parser). Lexer membuang elemen-elemen yang tidak relevan secara semantik seperti spasi dan komentar, sehingga parser hanya perlu bekerja dengan token-token yang bermakna.

### 2.2 Token

Token adalah pasangan (lexeme, kategori). **Lexeme** adalah string aktual yang terbaca dari kode sumber, sedangkan **kategori** adalah label yang menjelaskan jenis atau peran dari string tersebut dalam bahasa pemrograman. Sebagai contoh, string `if` adalah sebuah lexeme dengan kategori *reserve word*, sementara string `123` adalah lexeme dengan kategori *literal angka*.

Dalam program ini, token direpresentasikan menggunakan struktur data `@dataclass` sebagai berikut:

```python
@dataclass
class Token:
    lexeme: str
    category: str
    line: int
    column: int
```

Atribut `lexeme` menyimpan string yang terbaca, `category` menyimpan jenis tokennya, sedangkan `line` dan `column` menyimpan posisi token tersebut dalam kode sumber yang merupakan informasi yang sangat berguna untuk keperluan debugging.

### 2.3 Kategori Token

Program ini mendukung pengelompokan token ke dalam kategori-kategori berikut:

- **Reserve word**: Kata-kata yang sudah memiliki makna khusus dalam bahasa pemrograman dan tidak bisa digunakan sebagai nama variabel, seperti `if`, `while`, `def`, `return`, dan sebagainya.
- **Variabel**: Identifier yang digunakan oleh programmer untuk menamai data, yang bukan merupakan keyword dan tidak diikuti tanda kurung buka.
- **Fungsi**: Identifier yang diikuti tanda kurung buka `(`, yang menandakan pemanggilan fungsi.
- **Fungsi bawaan**: Fungsi-fungsi bawaan bahasa yang sudah didefinisikan di dalam program, seperti `print`, `input`, `len`, `printf`, dan sebagainya.
- **Operator matematika**: Operator untuk operasi aritmatika seperti `+`, `-`, `*`, `/`, `%`, `**`, dan operator assignment gabungan seperti `+=`, `-=`.
- **Operator relasional**: Operator perbandingan seperti `==`, `!=`, `<=`, `>=`, `<`, `>`.
- **Simbol / tanda baca**: Karakter-karakter struktural seperti kurung `()`, kurung kurawal `{}`, titik koma `;`, koma `,`, dan sebagainya.
- **Literal angka**: Nilai numerik berupa bilangan bulat, desimal, maupun ilmiah (seperti `1e10`).
- **Literal string**: Nilai teks yang diapit tanda kutip.
- **Komentar**: Baris atau blok yang berfungsi sebagai penjelasan dan diabaikan saat eksekusi.

### 2.4 Hubungan dengan Finite Automata

Secara konseptual, lexer yang dibangun dalam program ini bekerja menggunakan prinsip **Deterministic Finite Automaton (DFA)**. Setiap karakter yang dibaca memengaruhi transisi *state* dalam proses penentuan token. Misalnya, ketika program membaca karakter `<`, ia akan memeriksa karakter berikutnya. Jika karakter berikutnya adalah `=`, maka token yang terbentuk adalah `<=` (operator relasional). Jika bukan, maka `<` sendiri yang menjadi token. Pendekatan seperti ini mencerminkan mekanisme transisi state dalam DFA.

---

## 3. Analisis dan Perancangan Sistem

### 3.1 Alur Program

Secara keseluruhan, alur kerja program dapat digambarkan sebagai berikut:

```
[Input Kode Sumber]
        |
        v
[Tokenizing: Baca karakter per karakter]
        |
        v
[Klasifikasi: Tentukan kategori tiap token]
        |
        v
[Ekstraksi Ekspresi: Deteksi baris matematika & logika]
        |
        v
[Output: Tampilkan token di tabel + tab kategori]
```

Pengguna akan memasukkan kode melalui area teks atau memuat dari file. Setelah tombol **Analisis** ditekan, program memanggil metode `analyze()` di class `LexerAnalyzer`, yang akan memproses setiap karakter dari kode sumber dan menghasilkan daftar objek `Token`. Hasil ini kemudian ditampilkan di tabel dan di tab-tab kategori pada antarmuka grafis.

### 3.2 Desain Token

Struktur data `Token` menggunakan decorator `@dataclass` dari Python, yang secara otomatis menghasilkan constructor dan representasi objek. Empat atribut yang dimiliki setiap token adalah:

- `lexeme`: String aktual yang terbaca, misalnya `"if"`, `"x"`, `"123"`, `"+"`.
- `category`: Label kategori token, misalnya `"Reserve word"`, `"Variabel"`, `"Literal angka"`.
- `line`: Nomor baris di mana token ditemukan, dihitung dari baris 1.
- `column`: Nomor kolom di mana token dimulai dalam baris tersebut.

Informasi posisi (baris dan kolom) sangat berguna bagi pengguna untuk menelusuri kembali token tertentu dalam kode sumber aslinya.

### 3.3 Kategori Token dan Aturan Deteksinya

Setiap kategori token memiliki aturan deteksi yang spesifik. *Reserve words* dideteksi dengan mencocokkan lexeme terhadap daftar keyword yang sesuai dengan mode bahasa yang dipilih. Variabel diidentifikasi sebagai identifier yang tidak termasuk keyword dan tidak diikuti tanda kurung. Fungsi adalah identifier yang diikuti tanda kurung buka, sedangkan fungsi bawaan adalah subset dari fungsi yang nama-namanya sudah terdaftar dalam `BUILTIN_FUNCTIONS`. Operator dideteksi dengan prioritas bahwa operator multi-karakter dicek lebih dulu sebelum operator satu karakter, sehingga `<=` tidak salah terbaca sebagai `<` diikuti `=`. Literal angka mencakup integer, desimal, dan notasi ilmiah. Komentar bisa berupa komentar satu baris (diawali `#` atau `//`) maupun komentar blok (diapit `/*` dan `*/`).

---

## 4. Implementasi Program

### 4.1 Struktur Kode Secara Keseluruhan

Program terdiri dari dua class utama. Pertama adalah `LexerAnalyzer`, yang berisi seluruh logika analisis leksikal. Kedua adalah `TokenApp`, yang merupakan class antarmuka grafis berbasis Tkinter dan mewarisi dari `tk.Tk`. Selain itu, di bagian paling atas file terdapat sejumlah konstanta global yang mendefinisikan daftar keyword, operator, dan tanda baca yang digunakan sebagai referensi selama analisis berlangsung.

### 4.2 Konstanta Global

Sebelum masuk ke dalam class, program mendefinisikan beberapa konstanta yang menjadi "kamus" referensi untuk proses tokenizing. Konstanta-konstanta ini ditulis di level modul agar bisa diakses oleh seluruh bagian program.

```python
COMMON_KEYWORDS = set('if else elif while for do switch case default break continue return '
                      'function def class try except finally import from as include using '
                      'namespace public private protected static void int float double char '
                      'string bool boolean true false null nil none var const let begin end '
                      'then repeat until struct enum new delete goto and or not in is '
                      'lambda yield with pass global nonlocal this self extends implements '
                      'interface package throws throw catch final abstract'.split())

PYTHON_KEYWORDS = set('False None True and as assert async await break class continue def '
                      'del elif else except finally for from global if import in is lambda '
                      'nonlocal not or pass raise return try while with yield'.split())

C_LIKE_KEYWORDS = set('auto break case char const continue default do double else enum extern '
                      'float for goto if inline int long register restrict return short signed '
                      'sizeof static struct switch typedef union unsigned void volatile while '
                      'class public private protected namespace using new delete try catch '
                      'throw include define'.split())

JAVA_JS_KEYWORDS = set('abstract arguments await boolean break byte case catch char class '
                       'const continue debugger default delete do double else enum eval export '
                       'extends false final finally float for function goto if implements '
                       'import in instanceof int interface let long native new null package '
                       'private protected public return short static super switch synchronized '
                       'this throw throws transient true try typeof var void volatile while '
                       'with yield'.split())
```

Program menyediakan empat set keyword yang berbeda untuk mendukung berbagai bahasa pemrograman. `COMMON_KEYWORDS` adalah gabungan umum yang digunakan ketika mode bahasa diatur ke "Umum", sementara tiga lainnya bersifat spesifik. Pemisahan ini penting karena keyword di satu bahasa belum tentu keyword di bahasa lain. Misalnya `lambda` adalah keyword di Python, tapi tidak ada di C.

Selain keyword, program juga mendefinisikan konstanta untuk operator dan tanda baca:

```python
BUILTIN_FUNCTIONS = set('print input len range str int float bool list dict set tuple '
                        'open read write printf scanf cout cin println console log main'.split())

MULTI_CHAR_OPERATORS = ['===','!==','==','!=','<=','>=','+=','-=','*=','/=','%=',
                        '++','--','&&','||','->','::',':=','<<','>>','**','//','=>',
                        '&=','|=','^=','<<=','>>=']

SINGLE_CHAR_OPERATORS  = set('+-*/%=<>!&|^~?:')
SINGLE_CHAR_PUNCTUATION = set('()[]{};,.@')

MATH_OPERATORS     = {'+','-','*','/','%','**','=','+=','-=','*=','/=','%='}
RELATIONAL_OPERATORS = {'==','!=','<=','>=','<','>'}
```

`MULTI_CHAR_OPERATORS` sengaja dibuat sebagai *list* (bukan set) karena urutan tidak dijaga dalam set, sedangkan pada proses tokenizing nanti, list ini akan diurutkan berdasarkan panjang karakter dari yang terpanjang ke terpendek. `BUILTIN_FUNCTIONS` digunakan untuk membedakan antara fungsi bawaan bahasa dengan fungsi yang dibuat sendiri oleh programmer.

### 4.3 Class `LexerAnalyzer`

Class ini adalah inti dari seluruh program, di mana semua logika analisis leksikal berada.

#### 4.3.1 Inisialisasi dan Pemilihan Mode Bahasa

```python
class LexerAnalyzer:
    def __init__(self, language="Umum"):
        self.language = language

    def set_language(self, language):
        self.language = language

    def _keyword_set(self):
        if self.language == "Python":
            return PYTHON_KEYWORDS
        if self.language == "C/C++":
            return C_LIKE_KEYWORDS
        if self.language == "Java/JavaScript":
            return JAVA_JS_KEYWORDS
        return COMMON_KEYWORDS
```

Class ini menyimpan satu atribut yaitu `self.language`, yang nilainya bisa diubah kapan saja melalui `set_language()`. Metode `_keyword_set()` bertugas mengembalikan set keyword yang sesuai berdasarkan mode bahasa yang aktif. Desain ini membuat program mudah untuk diperluas. Jika ingin menambahkan dukungan bahasa baru, cukup tambahkan satu blok `if` baru dan definisikan set keyword-nya.

#### 4.3.2 Metode `_is_keyword()` untuk Pengecekan Keyword

```python
def _is_keyword(self, lexeme):
    keywords = self._keyword_set()
    if self.language == "Python":
        return lexeme in keywords
    return lexeme.lower() in {word.lower() for word in keywords}
```

Metode ini menerima sebuah lexeme dan mengembalikan `True` jika lexeme tersebut adalah keyword. Ada perbedaan penting dalam cara pencocokan berdasarkan mode bahasa. Untuk mode Python, pencocokan bersifat *case-sensitive* yang sesuai dengan kenyataan bahwa Python memang membedakan huruf besar dan kecil, misalnya `True` adalah keyword tapi `true` bukan. Untuk mode lain seperti C/C++ dan Java/JavaScript, pencocokan dilakukan secara *case-insensitive* menggunakan `lexeme.lower()`, sehingga `IF`, `If`, dan `if` semuanya tetap dikenali sebagai keyword.

#### 4.3.3 Metode `_peek_next_non_space()` untuk Mengintip Karakter Berikutnya

```python
@staticmethod
def _peek_next_non_space(text, index):
    j = index
    while j < len(text) and text[j] in " \t\r":
        j += 1
    return text[j] if j < len(text) else ""
```

Metode statis ini digunakan untuk melihat karakter non-spasi pertama yang ada setelah posisi `index`, tanpa menggerakkan posisi pembacaan utama. Fungsinya adalah untuk menentukan apakah sebuah identifier diikuti tanda kurung buka `(` atau tidak, yang menjadi dasar pembeda antara variabel dan fungsi. Spasi di antara nama fungsi dan kurung buka (seperti `print ("hello")`) tetap bisa ditangani dengan benar berkat metode ini.

#### 4.3.4 Metode `analyze()` untuk Proses Tokenizing Utama

Metode ini adalah metode terpanjang dan terpenting dalam seluruh program. Metode ini membaca teks kode sumber karakter per karakter menggunakan loop `while`, dan untuk setiap karakter memutuskan jenis token apa yang sedang terbaca.

```python
def analyze(self, text):
    tokens = []
    i = 0
    line = 1
    col  = 1
    n    = len(text)

    def add_token(lexeme, category, start_line, start_col):
        tokens.append(Token(lexeme, category, start_line, start_col))

    while i < n:
        ch = text[i]
        ...
    math_lines, logic_lines = self._extract_expression_lines(text)
    return tokens, math_lines, logic_lines
```

Variabel `i` adalah indeks posisi pembacaan saat ini. Variabel `line` dan `col` melacak posisi baris dan kolom untuk setiap token yang akan dibuat. Fungsi lokal `add_token()` dibuat di dalam `analyze()` sebagai *closure* sehingga bisa mengakses list `tokens` tanpa perlu meneruskannya sebagai argumen setiap kali dipanggil.

**Langkah 1: Lewati spasi dan newline**

```python
if ch in " \t\r":
    i += 1
    col += 1
    continue

if ch == "\n":
    i += 1
    line += 1
    col = 1
    continue
```

Spasi, tab, dan carriage return dilewati begitu saja tanpa membuat token. Ketika menemukan newline, nomor baris bertambah satu dan nomor kolom direset ke 1. Hal ini memastikan pelacakan posisi selalu akurat.

**Langkah 2: Deteksi komentar satu baris**

```python
if ch == "#" or (ch == "/" and i + 1 < n and text[i + 1] == "/"):
    start_line, start_col = line, col
    lex = ""
    while i < n and text[i] != "\n":
        lex += text[i]
        i += 1
        col += 1
    add_token(lex, "Komentar", start_line, start_col)
    continue
```

Komentar satu baris dideteksi dengan memeriksa apakah karakter saat ini adalah `#` (gaya Python) atau `//` (gaya C/Java). Begitu salah satu pola ini ditemukan, semua karakter hingga akhir baris dikumpulkan menjadi satu token berkategori `"Komentar"`. Perhatikan bahwa kondisi `i + 1 < n` diperiksa terlebih dahulu sebelum mengakses `text[i + 1]` untuk mencegah *index out of range* di akhir file.

**Langkah 3: Deteksi komentar blok**

```python
if ch == "/" and i + 1 < n and text[i + 1] == "*":
    start_line, start_col = line, col
    lex = "/*"
    i += 2
    col += 2
    closed = False
    while i < n:
        if text[i] == "*" and i + 1 < n and text[i + 1] == "/":
            lex += "*/"
            i += 2
            col += 2
            closed = True
            break
        c = text[i]
        lex += c
        i += 1
        if c == "\n":
            line += 1
            col = 1
        else:
            col += 1
    add_token(lex, "Komentar" if closed else "Komentar belum ditutup", start_line, start_col)
    continue
```

Komentar blok dimulai dengan `/*` dan diakhiri dengan `*/`. Program membaca semua karakter di antara keduanya, termasuk yang melewati baris baru (sehingga `line` dan `col` tetap diperbarui di dalam loop dalam). Flag `closed` digunakan untuk menentukan apakah penutup `*/` berhasil ditemukan. Jika tidak, token diberi kategori `"Komentar belum ditutup"` sebagai indikasi error leksikal.

**Langkah 4: Deteksi literal string**

```python
if ch in ("'", '"'):
    quote = ch
    start_line, start_col = line, col
    lex = ch
    i += 1
    col += 1
    escaped = False
    closed  = False
    while i < n:
        c = text[i]
        lex += c
        i += 1
        if c == "\n":
            line += 1
            col = 1
            break
        else:
            col += 1
        if escaped:
            escaped = False
        elif c == "\\":
            escaped = True
        elif c == quote:
            closed = True
            break
    add_token(lex, "Literal string" if closed else "String belum ditutup", start_line, start_col)
    continue
```

Literal string dimulai ketika ditemukan tanda kutip tunggal `'` atau ganda `"`. Program kemudian membaca karakter demi karakter sambil memperhatikan karakter escape `\`. Jika ditemukan `\`, flag `escaped` diaktifkan sehingga karakter berikutnya (apapun itu, termasuk tanda kutip) tidak dianggap sebagai penutup string. Jika program menemukan newline sebelum penutup string ditemukan, loop berhenti dan string dikategorikan sebagai `"String belum ditutup"`.

**Langkah 5: Deteksi literal angka**

```python
if ch.isdigit() or (ch == "." and i + 1 < n and text[i + 1].isdigit()):
    start_line, start_col = line, col
    lex = ""
    has_digit = False
    while i < n and text[i].isdigit():
        has_digit = True
        lex += text[i]
        i += 1
        col += 1
    if i < n and text[i] == ".":
        lex += "."
        i += 1
        col += 1
        while i < n and text[i].isdigit():
            has_digit = True
            lex += text[i]
            i += 1
            col += 1
    if has_digit and i < n and text[i] in "eE":
        j = i + 1
        exp = text[i]
        if j < n and text[j] in "+-":
            exp += text[j]
            j += 1
        digits = ""
        while j < n and text[j].isdigit():
            digits += text[j]
            j += 1
        if digits:
            lex += exp + digits
            col += (j - i)
            i = j
    add_token(lex, "Literal angka", start_line, start_col)
    continue
```

Deteksi angka terbagi menjadi tiga fase. Fase pertama membaca digit-digit awal (bilangan bulat). Fase kedua memeriksa apakah ada titik desimal, dan jika ada, membaca digit di belakangnya (bilangan float). Fase ketiga memeriksa apakah ada notasi ilmiah dengan karakter `e` atau `E` seperti pada `1.5e-10` atau `2E8`. Pendekatan bertahap ini memastikan berbagai format angka dapat dikenali dengan benar dalam satu token.

**Langkah 6: Deteksi identifier (keyword, variabel, dan fungsi)**

```python
if ch.isalpha() or ch == "_":
    start_line, start_col = line, col
    lex = ""
    while i < n and (text[i].isalnum() or text[i] == "_"):
        lex += text[i]
        i += 1
        col += 1
    next_char = self._peek_next_non_space(text, i)
    lex_lower = lex.lower()
    if self._is_keyword(lex):
        add_token(lex, "Reserve word", start_line, start_col)
    elif lex_lower in {item.lower() for item in BUILTIN_FUNCTIONS} and next_char == "(":
        add_token(lex, "Fungsi bawaan", start_line, start_col)
    elif next_char == "(":
        add_token(lex, "Fungsi", start_line, start_col)
    else:
        add_token(lex, "Variabel", start_line, start_col)
    continue
```

Identifier dimulai ketika ditemukan huruf alfabet atau underscore `_`. Program kemudian terus membaca selama karakter berikutnya masih berupa huruf, angka, atau underscore, sesuai dengan aturan penamaan identifier di hampir semua bahasa pemrograman. Setelah identifier selesai terbaca, program menggunakan urutan prioritas berikut untuk menentukan kategorinya. Pertama dicek apakah ia keyword, lalu apakah ia fungsi bawaan (yang diikuti `(`), lalu apakah ia fungsi biasa (yang juga diikuti `(`), dan terakhir jika tidak ada yang cocok ia dikategorikan sebagai variabel.

**Langkah 7: Deteksi operator multi-karakter**

```python
matched = None
for op in sorted(MULTI_CHAR_OPERATORS, key=len, reverse=True):
    if text.startswith(op, i):
        matched = op
        break
if matched:
    category = ("Operator relasional" if matched in RELATIONAL_OPERATORS
                else "Operator matematika" if matched in MATH_OPERATORS
                else "Simbol / operator")
    add_token(matched, category, line, col)
    i   += len(matched)
    col += len(matched)
    continue
```

Sebelum memeriksa operator satu karakter, program terlebih dahulu mencoba mencocokkan operator multi-karakter. Kunci dari algoritma ini adalah pengurutan dari yang terpanjang ke terpendek menggunakan `sorted(..., key=len, reverse=True)`. Dengan begitu, `===` akan dicoba sebelum `==`, dan `<<=` akan dicoba sebelum `<<` atau `<=`. Hal ini penting untuk memastikan operator panjang tidak salah terpotong menjadi dua token yang lebih pendek. Metode `text.startswith(op, i)` digunakan untuk memeriksa apakah teks mulai dari posisi `i` cocok dengan operator yang sedang dicoba, tanpa perlu membuat substring baru.

**Langkah 8: Deteksi operator satu karakter**

```python
if ch in SINGLE_CHAR_OPERATORS:
    category = ("Operator relasional" if ch in RELATIONAL_OPERATORS
                else "Operator matematika" if ch in MATH_OPERATORS
                else "Simbol / operator")
    add_token(ch, category, line, col)
    i   += 1
    col += 1
    continue
```

Jika tidak ada operator multi-karakter yang cocok, program memeriksa apakah karakter saat ini adalah operator satu karakter. Kategori ditentukan berdasarkan keanggotaannya di `RELATIONAL_OPERATORS` atau `MATH_OPERATORS`. Jika tidak termasuk keduanya, ia dikategorikan sebagai `"Simbol / operator"` (misalnya `&`, `|`, `~`).

**Langkah 9: Deteksi tanda baca**

```python
if ch in SINGLE_CHAR_PUNCTUATION:
    add_token(ch, "Simbol / tanda baca", line, col)
    i   += 1
    col += 1
    continue
```

Karakter-karakter struktural seperti kurung `()`, `[]`, `{}`, titik koma `;`, koma `,`, titik `.`, dan `@` dikelompokkan sebagai tanda baca. Mereka tidak memiliki nilai matematika atau relasional, melainkan berfungsi sebagai pembatas struktur kode.

**Langkah 10: Karakter tidak dikenal**

```python
add_token(ch, "Tidak dikenal", line, col)
i   += 1
col += 1
```

Jika karakter tidak cocok dengan kondisi manapun di atas, ia diberi kategori `"Tidak dikenal"`. Hal ini adalah *fallback* yang memastikan program tidak crash saat menemui karakter yang tidak terduga.

### 4.4 Metode `_remove_inline_strings()` dan `_strip_inline_comment()`

Kedua metode ini adalah metode pembantu yang digunakan sebelum proses ekstraksi ekspresi. Tujuannya adalah membersihkan baris dari konten string literal dan komentar agar pola regex tidak memberikan hasil yang salah.

```python
def _remove_inline_strings(self, line):
    result  = []
    i       = 0
    quote   = None
    escaped = False
    while i < len(line):
        c = line[i]
        if quote:
            if escaped:
                escaped = False
            elif c == "\\":
                escaped = True
            elif c == quote:
                quote = None
            result.append(" ")   # ganti isi string dengan spasi
        else:
            if c in ("'", '"'):
                quote = c
                result.append(" ")
            else:
                result.append(c)
        i += 1
    return "".join(result)
```

Metode ini menelusuri baris karakter per karakter. Jika sedang di dalam string (ditandai dengan `quote` yang tidak `None`), setiap karakter diganti dengan spasi. Dengan cara ini, pola seperti `"x = 5"` dalam sebuah string tidak akan salah terdeteksi sebagai ekspresi matematika.

```python
def _strip_inline_comment(self, line):
    quote   = None
    escaped = False
    i       = 0
    while i < len(line):
        c = line[i]
        if quote:
            if escaped:
                escaped = False
            elif c == "\\":
                escaped = True
            elif c == quote:
                quote = None
        else:
            if c in ("'", '"'):
                quote = c
            elif line.startswith("#", i) or line.startswith("//", i):
                return line[:i]   # potong mulai dari sini
        i += 1
    return line
```

Metode ini memotong bagian komentar dari akhir baris. Metode ini juga akan menyadari string. Tanda `#` atau `//` yang ada di dalam string tidak dianggap sebagai penanda komentar. Misalnya, pada baris `url = "http://example.com"  # ini komentar`, bagian `# ini komentar` akan dipotong, tapi `//` dalam URL tidak akan ikut memotong.

### 4.5 Metode `_extract_expression_lines()` untuk Deteksi Ekspresi Matematika dan Logika

Metode ini memproses teks kode sumber baris per baris untuk mengidentifikasi baris yang mengandung ekspresi matematika atau ekspresi kondisional.

```python
def _extract_expression_lines(self, text):
    math_lines  = []
    logic_lines = []

    assignment_pattern       = re.compile(r"\b[A-Za-z_]\w*\s*(=|\+=|-=|\*=|/=|%=)\s*.+")
    math_op_pattern          = re.compile(r"(\d+(\.\d+)?|[A-Za-z_]\w*|\))\s*(\+|-|\*|/|%|\*\*)\s*"
                                           r"(\d+(\.\d+)?|[A-Za-z_]\w*|\()")
    numeric_assignment_pattern = re.compile(r"=\s*[+-]?\d+(\.\d+)?\b")
    relational_pattern       = re.compile(r"(\b[A-Za-z_]\w*\b|\d)\s*(==|!=|<=|>=|<|>)\s*"
                                           r"(\b[A-Za-z_]\w*\b|\d)")

    in_block_comment = False
    ...
```

Empat pola regex yang digunakan memiliki peran masing-masing. `assignment_pattern` menangkap baris yang berisi assignment seperti `x = 5` atau `total += 10`, dengan cara mencocokkan nama identifier yang diikuti operator assignment. `math_op_pattern` menangkap operasi aritmatika dua operand seperti `a + b` atau `x * 2.5`. `numeric_assignment_pattern` menangkap assignment nilai numerik langsung seperti `pi = 3.14`. `relational_pattern` menangkap ekspresi perbandingan seperti `a == b` atau `x >= 100`.

```python
    for idx, raw in enumerate(text.splitlines(), start=1):
        line_work = raw

        # hapus komentar blok dari baris
        while True:
            if in_block_comment:
                end = line_work.find("*/")
                if end == -1:
                    line_work = ""
                    break
                line_work = line_work[end + 2:]
                in_block_comment = False
                continue
            start = line_work.find("/*")
            if start == -1:
                break
            end = line_work.find("*/", start + 2)
            if end == -1:
                line_work = line_work[:start]
                in_block_comment = True
                break
            line_work = line_work[:start] + " " + line_work[end + 2:]

        line = self._strip_inline_comment(line_work).strip()
        if not line:
            continue

        check_line = self._remove_inline_strings(line)

        if relational_pattern.search(check_line):
            logic_lines.append((idx, line))
            continue

        has_assignment       = assignment_pattern.search(check_line) is not None
        has_arithmetic       = math_op_pattern.search(check_line) is not None
        has_numeric_assign   = numeric_assignment_pattern.search(check_line) is not None

        if has_assignment and (has_arithmetic or has_numeric_assign):
            math_lines.append((idx, line))
            continue
        if has_arithmetic:
            math_lines.append((idx, line))

    return math_lines, logic_lines
```

Proses berlangsung baris per baris. Untuk setiap baris, program pertama-tama membersihkan komentar blok yang mungkin mencakup beberapa baris menggunakan flag `in_block_comment`. Setelah itu, komentar satu baris dan isi string dihapus menggunakan dua metode pembantu yang telah dijelaskan sebelumnya.

Prioritas pengecekan menggunakan operator relasional (`==`, `!=`, `>=`, `<=`, `<`, `>`) diletakkan lebih dulu. Jika ditemukan pola relasional, baris langsung dimasukkan ke `logic_lines` dan baris berikutnya mulai diproses (berkat `continue`). Baris yang tidak mengandung relasional kemudian dicek apakah memiliki kombinasi assignment dan operasi aritmatika atau nilai numerik. Jika ya, baris tersebut masuk ke `math_lines`. Hasilnya, setiap baris hanya masuk ke satu kategori saja dan tidak terjadi duplikasi.

---

## 5. User Interface (UI)

Program menggunakan library **Tkinter** bawaan Python untuk membangun antarmuka grafis. Antarmuka dirancang agar pengguna dapat langsung menggunakannya tanpa perlu memahami cara kerja internal program.

Bagian atas antarmuka menampilkan area input berupa `ScrolledText`, yaitu kotak teks dengan scrollbar yang memudahkan pengguna menempelkan atau mengetik kode sumber secara langsung. Di atas area input terdapat pilihan **mode bahasa** berupa dropdown (*Combobox*) dengan opsi Umum, Python, C/C++, dan Java/JavaScript. Pemilihan mode ini memengaruhi daftar keyword yang digunakan saat analisis. Juga tersedia kotak pencarian token yang memungkinkan pengguna menyaring hasil berdasarkan lexeme atau kategori tertentu.

Deretan tombol aksi yang tersedia adalah:
- **Analisis**: menjalankan proses tokenizing dan menampilkan hasil.
- **Muat File**: membuka dialog untuk memuat file kode sumber dari disk (mendukung berbagai ekstensi seperti `.py`, `.c`, `.cpp`, `.java`, `.js`, dan lainnya).
- **Contoh**: mengisi area input dengan kode contoh bawaan program.
- **Bersihkan**: mereset seluruh area input dan output.
- **Salin Hasil**: menyalin seluruh hasil analisis ke clipboard.
- **Simpan TXT**: menyimpan hasil analisis dalam format teks.
- **Simpan CSV**: menyimpan daftar token dalam format spreadsheet-friendly (`.csv`).
- **Keluar**: menutup aplikasi.

Hasil analisis ditampilkan dalam dua area. Sebelah kiri berupa **tabel token** dengan kolom No, Baris, Kolom, Token, dan Kategori. Token yang cocok dengan hasil pencarian akan disorot dengan warna kuning. Sebelah kanan berupa **tab-tab kategori**, masing-masing menampilkan token yang termasuk dalam kategori Ringkasan, Reserve Words, Simbol/Operator/Tanda Baca, Variabel, Fungsi, Ekspresi Matematika, Ekspresi Logika, dan Token Lain. Di bagian bawah terdapat *status bar* yang menampilkan informasi total token dan jumlah ekspresi yang terdeteksi.

Desain ini memudahkan pengguna karena semua informasi terorganisir dengan baik. Pengguna bisa langsung melihat ringkasan di tab pertama, atau menggali detail per kategori di tab lainnya, tanpa harus menyaring data secara manual.

---

## 6. Hasil dan Pengujian

### 6.1 Contoh Input

Berikut adalah contoh program Python yang digunakan sebagai input pengujian (kode ini juga merupakan program contoh bawaan aplikasi):

```python
# Contoh program Python
/* Ini contoh komentar multi-line
   jika mode bahasa C-like digunakan */
def hitung_luas(p, l):
    luas = p * l
    return luas
x = 10
y = 20
z = hitung_luas(x, y) + 5
if z >= 50:
    print("Besar")
else:
    print("Kecil")
```

### 6.2 Hasil Output

Dari input di atas, program menghasilkan token-token yang dapat dikategorikan sebagai berikut (dalam mode bahasa Python):

<img width="2559" height="1517" alt="Screenshot 2026-04-26 193527" src="https://github.com/user-attachments/assets/1687f169-2f49-4442-8597-d87685ee3e15" />

<br>

**Reserve words yang terdeteksi:** `def`, `return`, `if`, `else`

**Fungsi yang terdeteksi:** `hitung_luas` (fungsi pengguna), `print` (fungsi bawaan)

**Variabel yang terdeteksi:** `p`, `l`, `luas`, `x`, `y`, `z`

**Operator matematika:** `*`, `=`, `+`

**Operator relasional:** `>=`

**Simbol / tanda baca:** `(`, `)`, `:`, `,`

**Literal angka:** `10`, `20`, `5`, `50`

**Literal string:** `"Besar"`, `"Kecil"`

**Komentar:** Baris `# Contoh program Python` dan blok `/* Ini contoh komentar multi-line ... */`

**Ekspresi matematika yang terdeteksi:**
- `luas = p * l`
- `x = 10`
- `y = 20`
- `z = hitung_luas(x, y) + 5`

**Ekspresi logika/kondisi yang terdeteksi:**
- `if z >= 50:`

Status bar menampilkan ringkasan seperti: `Selesai. Total token: [n] | Ekspresi matematika: 4 | Ekspresi logika: 1`

### 6.3 Pengujian Kasus Khusus

Program juga diuji dengan beberapa kasus khusus untuk memastikan robustness-nya. Ketika diberikan string yang tidak ditutup seperti `x = "hello`, program berhasil mendeteksinya dan mengategorikannya sebagai `"String belum ditutup"`. Begitu pula dengan komentar blok yang tidak ditutup. Program akan menandainya sebagai `"Komentar belum ditutup"`. Saat kotak input kosong dan tombol Analisis ditekan, program menampilkan dialog peringatan tanpa crash. Fitur-fitur penanganan error sederhana ini membuat program lebih andal dalam kondisi input yang tidak ideal.

<img width="2559" height="1505" alt="Screenshot 2026-04-26 193744" src="https://github.com/user-attachments/assets/6c9532a7-1fb6-4d79-8c70-012a6331c7e2" />
<br>
<img width="2559" height="1515" alt="Screenshot 2026-04-26 193843" src="https://github.com/user-attachments/assets/bb26d522-650a-48e4-9fbc-2b439ef9cb27" />
<br>
<img width="2559" height="1509" alt="Screenshot 2026-04-26 193903" src="https://github.com/user-attachments/assets/bdd8a198-9141-4365-a923-68298d90484d" />

---

## 7. Analisis Hasil

Program berhasil menjalankan fungsi utamanya, yaitu membaca kode sumber dari program lain dan menghasilkan daftar token yang terklasifikasi dengan benar. Algoritma tokenizing berjalan sesuai dengan prinsip analisis leksikal formal, di mana karakter dibaca satu per satu, dan setiap pola dikenali berdasarkan aturan yang telah didefinisikan.

Beberapa kelebihan yang dimiliki program ini cukup signifikan. Pertama, program mendukung **multi-bahasa pemrograman** dengan set keyword yang berbeda-beda, sehingga fleksibel digunakan untuk menganalisis kode Python, C/C++, maupun Java/JavaScript. Kedua, kemampuan **mendeteksi ekspresi matematika dan logika** secara otomatis per baris menggunakan regex merupakan fitur tambahan yang melampaui spesifikasi minimum soal. Ketiga, fitur **simpan CSV** memungkinkan hasil analisis diolah lebih lanjut menggunakan spreadsheet. Keempat, deteksi **error sederhana** seperti string dan komentar yang tidak ditutup memberikan nilai tambah dari sisi kualitas output.

Di sisi lain, program ini juga memiliki beberapa keterbatasan yang perlu diakui. Analisis yang dilakukan hanya sebatas **lexical analysis**. Program belum mampu melakukan *parsing* (analisis sintaksis) maupun analisis semantik. Artinya, program tidak dapat mendeteksi kesalahan logika atau struktur kode yang lebih dalam. Selain itu, deteksi ekspresi matematika berbasis regex masih bersifat **heuristik**. Terdapat kemungkinan false positive untuk baris-baris tertentu yang memiliki pola serupa tetapi bukan ekspresi matematika secara semantik. Terakhir, masih belum ada dukungan untuk literal string multi-baris seperti triple-quoted string pada Python (`"""..."""`).

---

## 8. Kesimpulan

Program Token Analyzer yang dibangun dalam praktikum ini berhasil memenuhi seluruh spesifikasi yang diminta. Program mampu membaca kode sumber dari program lain dan menghasilkan token-token yang terklasifikasi ke dalam kategori reserve words, simbol dan tanda baca, variabel, serta kalimat matematika. Selain itu, program juga dilengkapi berbagai fitur tambahan seperti dukungan multi-bahasa, deteksi ekspresi logika, ekspor hasil ke CSV dan TXT, pencarian token, serta fitur muat file dari disk.

Dari sisi teori, program ini merupakan implementasi nyata dari konsep analisis leksikal yang merupakan bagian dari mata kuliah Otomata. Mekanisme pembacaan karakter per karakter dan penentuan token berdasarkan pola mencerminkan cara kerja Deterministic Finite Automaton (DFA) yang menjadi fondasi dari setiap lexer modern.

Program ini dapat dijadikan sebagai alat bantu edukasi untuk memahami bagaimana compiler "membaca" kode, sekaligus sebagai dasar pengembangan lebih lanjut menuju parser yang lebih lengkap di masa mendatang.

---
