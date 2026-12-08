# Pendahuluan dan Pengenalan Cara Kerja EMT
Nama  : Nova Anainajwa 


NIM   : 25030630071 


Kelas : Matematika E 2025


Panduan ini ditulis dengan Euler dalam bentuk notebook Euler, yang berisi teks
(deskriptif), baris-baris perintah, tampilan hasil perintah (numerik, ekspresi
matematika, atau gambar/plot), dan gambar yang disisipkan dari file gambar.


Untuk menambah jendela EMT, Anda dapat menekan [F11]. EMT akan menampilkan
jendela grafik di layar desktop Anda. Tekan [F11] lagi untuk kembali ke tata
letak favorit Anda. Tata letak disimpan untuk sesi berikutnya.


Anda juga dapat menggunakan [Ctrl]+[G] untuk menyembunyikan jendela grafik.
Selanjutnya Anda dapat beralih antara grafik dan teks dengan tombol [TAB].


Seperti yang Anda baca, notebook ini berisi tulisan (teks) berwarna hijau, yang
dapat Anda edit dengan mengklik kanan teks atau tekan menu Edit -&gt; Edit Comment
atau tekan [F5], dan juga baris perintah EMT yang ditandai dengan "&gt;" dan
berwarna merah. Anda dapat menyisipkan baris perintah baru dengan cara menekan
tiga tombol bersamaan: [Shift]+[Ctrl]+[Enter].


## Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan sintaks
sebagai berikut.


   - * Judul  
    - ** Sub-Judul  
    - latex: F (x) = \int_a^x f (t) \, dt  
    - mathjax: \frac{x^2-1}{x-1} = x + 1  
    - maxima: 'integrate(x^3,x) = integrate(x^3,x) + C  
    - http://www.euler-math-toolbox.de  
    - See: http://www.google.de | Google  
    - image: hati.png  
    - ---  

Hasil sintaks-sintaks di atas (tanpa diawali tanda strip) adalah sebagai berikut.


# Judul

## Sub-Judul

 mathjax: \frac{x^2-1}{x-1} = x + 1  
 maxima: 'integrate(x^3,x) = integrate(x^3,x) + C  
 http://www.euler-math-toolbox.de  
 See: http://www.google.de | Google  
 image: hati.png  
 ---  

Gambar diambil dari folder images di tempat file notebook berada dan tidak dapat
dibaca dari Web. Untuk "See:", tautan (URL) web lokal dapat digunakan.


Paragraf terdiri atas satu baris panjang di editor. Pergantian baris akan memulai
baris baru. Paragraf harus dipisahkan dengan baris kosong.


\>// baris perintah diawali dengan \>, komentar (keterangan) diawali dengan //


# Baris Perintah

Mari kita tunjukkan cara menggunakan EMT sebagai kalkulator yang sangat
canggih.


EMT berorientasi pada baris perintah. Anda dapat menuliskan satu atau lebih
perintah dalam satu baris perintah. Setiap perintah harus diakhiri dengan koma
atau titik koma.


* 
Titik koma menyembunyikan output (hasil) dari perintah.
*  - Sebuah koma mencetak hasilnya.
*  - Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh tidak
* ditulis).


Dalam contoh berikut, kita mendefinisikan variabel r yang diberi nilai 1,25.
Output dari definisi ini adalah nilai variabel. Tetapi karena tanda titik koma,
nilai ini tidak ditampilkan. Pada kedua perintah di belakangnya, hasil kedua
perhitungan tersebut ditampilkan.


\>r=1.25; pi\*r^2, 2\*pi\*r


    4.90873852123
    7.85398163397

## Latihan untuk Anda (Bagian 1: Baris Perintah dan Variabel)

* 
Sisipkan beberapa baris perintah baru.
*  - Tulis perintah-perintah baru untuk melakukan suatu perhitungan yang Anda
* inginkan, boleh menggunakan variabel, boleh tanpa variabel.


Penyelesaian Latihan 1:
Pada bagian ini dipraktikkan penggunaan variabel untuk menghitung luas permukaan dan volume bangun ruang (tabung dan bola), perhitungan tanpa variabel, serta aturan prioritas operasi pemangkatan (^) yang dievaluasi dari kanan ke kiri.


\>rtab := 4.5; ttab := 12; // mendefinisikan jari-jari dan tinggi tabung

\>luaspermukaantabung := 2\*pi\*rtab\*(rtab + ttab), volumetabung := pi\*rtab^2\*ttab


    466.526509058
    763.407014822

\>rbola := 6; // mendefinisikan jari-jari bola

\>luasbola := 4\*pi\*rbola^2, volumebola := (4/3)\*pi\*rbola^3


    452.389342117
    904.778684234

\>(15 + 25) \* 3 / 4 - 2^3 // perhitungan aritmatika langsung tanpa variabel


    22

\>2^3^2, (2^3)^2 // membuktikan pangkat berantai dievaluasi dari kanan ke kiri


    512
    64

---

Beberapa catatan yang harus Anda perhatikan tentang penulisan sintaks perintah
EMT.


* 
Pastikan untuk menggunakan titik desimal, bukan koma desimal untuk bilangan!
*  - Gunakan * untuk perkalian dan ^ untuk eksponen (pangkat).
*  - Seperti biasa, * dan / bersifat lebih kuat daripada + atau -.
*  - ^ mengikat lebih kuat dari *, sehingga pi * r ^ 2 merupakan rumus luas
* lingkaran.
*  - Jika perlu, Anda harus menambahkan tanda kurung, seperti pada 2 ^ (2 ^ 3).


Perintah r = 1.25 adalah menyimpan nilai ke variabel di EMT. Anda juga dapat
menulis r := 1.25 jika mau. Anda dapat menggunakan spasi sesuka Anda.


Anda juga dapat mengakhiri baris perintah dengan komentar yang diawali dengan dua
garis miring (//).


\>r := 1.25 // Komentar: Menggunakan := sebagai ganti =


    1.25

Argumen atau input untuk fungsi ditulis di dalam tanda kurung.


\>sin(45°), cos(pi), log(sqrt(E))


    0.707106781187
    -1
    0.5

Seperti yang Anda lihat, fungsi trigonometri bekerja dengan radian, dan derajat
dapat diubah dengan °. Jika keyboard Anda tidak memiliki karakter derajat tekan
[F7], atau gunakan fungsi deg() untuk mengonversi.


EMT menyediakan banyak sekali fungsi dan operator matematika. Hampir semua fungsi
matematika sudah tersedia di EMT. Anda dapat melihat daftar lengkap fungsi-fungsi
matematika di EMT pada berkas Referensi (klik menu Help -&gt; Reference).


Untuk membuat rangkaian komputasi lebih mudah, Anda dapat merujuk ke hasil
sebelumnya dengan "%". Cara ini sebaiknya hanya digunakan untuk merujuk hasil
perhitungan dalam baris perintah yang sama.


\>(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0


    1.61803398875
    2

## Latihan untuk Anda (Bagian 2: Fungsi Matematika EMT)

* 
Buka berkas Reference dan baca fungsi-fungsi matematika yang tersedia di EMT.
*  - Sisipkan beberapa baris perintah baru.
*  - Lakukan contoh-contoh perhitungan menggunakan fungsi-fungsi matematika di EMT.


Penyelesaian Latihan 2:
Berdasarkan eksplorasi pada menu Help -&gt; Reference, berikut adalah praktik berbagai fungsi matematika bawaan EMT meliputi trigonometri (sin, cos, tan, deg, rad), logaritma natural (log), logaritma basis 10 (log10), fungsi eksponensial (exp), pembulatan (round, floor, ceil), kombinatorika (fak, bin), serta rujukan hasil berantai (%).


\>sin(30°)^2 + cos(30°)^2 // pembuktian identitas trigonometri dasar


    1

\>tan(rad(60)), sqrt(3) // membandingkan nilai eksak dan numerik tan(60 derajat)


    1.73205080757
    1.73205080757

\>log(E^5), log10(10000), exp(2) // fungsi logaritma natural, logaritma basis 10, dan eksponensial


    5
    4
    7.38905609893

\>round(pi, 4), floor(pi), ceil(pi) // fungsi pembulatan bilangan desimal


    3.1416
    3
    4

\>fac(6), bin(10, 3) // menghitung nilai 6! dan kombinasi C(10,3)


    720
    120

\>a := 2; b := -7; c := 3; b^2 - 4\*a\*c, (-b + sqrt(%))/(2\*a) // menghitung diskriminan lalu akar persamaan kuadrat dengan operator %


    25
    3

---

* Satuan


EMT dapat mengubah unit satuan menjadi sistem standar internasional (SI).
Tambahkan satuan di belakang angka untuk konversi sederhana.


\>1miles  // 1 mil = 1609,344 m


    1609.344

Untuk konversi ke dan antar unit, EMT menggunakan operator khusus, yakni -&gt;.


\>4km -\> miles, 4inch -\> " mm"


    2.48548476895
    101.6 mm

\>120km/h -\> "m/sec"


    33.3333333333m/sec

# Format Tampilan Nilai

Akurasi internal untuk nilai bilangan di EMT adalah standar IEEE, sekitar 16 digit desimal.


\>pi


    3.14159265359

\>longest pi


          3.141592653589793 

\>long pi


    3.14159265359

\>short pi


    3.1416

\>shortest pi


       3.1 

\>fraction pi


    312689/99532

\>short 1200\*1.03^10, long E, longest pi


    1612.7
    2.71828182846
          3.141592653589793 

\>longestformat; pi, defformat; pi


    3.141592653589793
    3.14159265359

\>1/7+1/4, fraction %


    0.392857142857
    11/28

# Perintah Multibaris

Perintah multi-baris membentang di beberapa baris yang terhubung dengan "..." di setiap akhir baris, kecuali baris terakhir.


\>a=4; b=15; c=2; // menyelesaikan a\*x^2+b\*x+c=0 secara manual ...  
\>   D=sqrt(b^2/(a^2\*4)-c/a); ...  
\>   -b/(2\*a) + D, ...  
\>   -b/(2\*a) - D


    -0.138444501319
    -3.61155549868

# Menampilkan Daftar Variabel

Untuk menampilkan semua variabel yang sudah pernah Anda definisikan sebelumnya, gunakan perintah "listvar".


\>listvar


    rtab                4.5
    ttab                12
    r                   1.25
    luaspermukaantabung 466.526509058084
    volumetabung        763.40701482232
    rbola               6
    luasbola            452.38934211693
    volumebola          904.77868423386
    a                   4
    b                   15
    c                   2
    D                   1.73655549868123

\>listvar m$


    km$                 1000
    cm$                 0.01
    mm$                 0.001
    nm$                 1853.24496
    gram$               0.001
    m$                  1
    hquantum$           6.62606957e-34
    atm$                101325

\>remvalue a,b,c,D


# Menampilkan Panduan

Untuk mendapatkan panduan tentang penggunaan perintah atau fungsi di EMT, buka jendela panduan dengan menekan [F1] dan cari fungsinya.


\>intrandom(10,6)


    [4,  2,  6,  2,  4,  2,  3,  2,  2,  6]

\>random(10)


    [0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,
    0.193585,  0.463387,  0.095153,  0.595017]

\>normal(10)


    [-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,
    -0.733427,  -0.526167,  1.10018,  0.108453]

# Matriks dan Vektor

EMT merupakan suatu aplikasi matematika yang mengerti "bahasa matriks".


\>v=[4,5,6,3,2,1]


    [4,  5,  6,  3,  2,  1]

\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

\>c=1:5


    [1,  2,  3,  4,  5]

\>w=0:0.1:1


    [0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]

\>mean(w^2)


    0.35

# Bilangan Kompleks

EMT juga dapat menggunakan bilangan kompleks. Bilangan imaginer i = sqrt(-1) dituliskan dengan huruf I (huruf besar I), namun ditampilkan dengan huruf i.


\>z=2+3\*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))


    2+3i
    2
    3
    2-3i
    0.982793723247
    56.309932474
    56.309932474

\>deg(arg(I)) // 90°


    90

\>sqrt(complex(-1))


    0+1i

\>complex(-1), sqrt(%)


    -1+0i 
    0+1i

# Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolis (eksak) dengan bantuan software Maxima. Awali perintah Maxima dengan tanda "&amp;".


\>&(a+b)^2


    
                                          2
                                   (b + a)
    

\>&expand((a+b)^2), &factor(x^2+5\*x+6)


    
                                2            2
                               b  + 2 a b + a
    
    
                               (x + 2) (x + 3)
    

\>&solve(a\*x^2+b\*x+c,x) // rumus abc


    
                         2                         2
                 - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
            [x = ----------------------, x = --------------------]
                          2 a                        2 a
    

\>&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan


    
                                    2    2
                                   a  - b
                                   -------
                                    b + a
    
    
                                    a - b
    

\>10! // nilai faktorial (modus EMT)


    3628800

\>&10! // nilai faktorial (simbolik dengan Maxima)


    
                                   3628800
    

\>factor(1000) // mencari semua faktor 1000 (EMT)


    [2,  2,  2,  5,  5,  5]

\>:: factor(1000) // faktorisasi prima 1000 (dengan Maxima)


    
                                     3  3
                                    2  5
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

\>::: binomial(5,2); // nilai C(5,2)


    
                                      10
    

\>::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)


    
                          (m - 3) (m - 2) (m - 1) m
                          -------------------------
                                     24
    

\>::: trigexpand(cos(x+y)); // rumus cos(x+y)=cos(x) cos(y)-sin(x)sin(y)


    
                        cos(x) cos(y) - sin(x) sin(y)
    

\>::: trigexpand(sin(x+y));


    
                        cos(x) sin(y) + sin(x) cos(y)
    

\>::: trigsimp(((1-sin(x)^2)\*cos(x))/cos(x)^2+tan(x)\*sec(x)^2) // menyederhanakan fungsi trigonometri


    
                                           4
                               sin(x) + cos (x)
                               ----------------
                                      3
                                   cos (x)
    

\>p1 &= (x^3+1)/(x+1)


    
                                     3
                                    x  + 1
                                    ------
                                    x + 1
    

\>&ratsimp(p1)


    
                                   2
                                  x  - x + 1
    

\>&p1 with x=3 // (3^3+1)/(3+1)


    
                                      7
    

\>&p1 with x=a+b, &ratsimp(%) // substitusi dengan variabel baru


    
                                        3
                                 (b + a)  + 1
                                 ------------
                                  b + a + 1
    
    
                         2                  2
                        b  + (2 a - 1) b + a  - a + 1
    

\>&diff(p1,x) // turunan p1 terhadap x


    
                                  2      3
                               3 x      x  + 1
                               ----- - --------
                               x + 1          2
                                       (x + 1)
    

\>&integrate(p1,x) // integral p1 terhadap x


    
                                 3      2
                              2 x  - 3 x  + 6 x
                              -----------------
                                      6
    

# Tampilan Matematika Simbolik dengan LaTeX

Tambahkan tanda dolar ($) di depan tanda &amp; pada setiap perintah Maxima untuk merender tampilan rumus LaTeX (jika LaTeX terpasang).


\>$&(a+b)^2


$$\left(b+a\right)^2$$\>$&expand((a+b)^2), $&factor(x^2+5\*x+6)


$$b^2+2\,a\,b+a^2$$$$\left(x+2\right)\,\left(x+3\right)$$\>$&solve(a\*x^2+b\*x+c,x) // rumus abc


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$\>$&(a^2-b^2)/(a+b), $&ratsimp(%)


$$\frac{a^2-b^2}{b+a}$$$$a-b$$# Eksplorasi Tutorial dan Fitur Visualisasi Grafik EMT

Berdasarkan eksplorasi pada menu File -&gt; Open Tutorials and Examples serta panduan referensi EMT (euler_en.pdf), EMT juga memiliki kemampuan unggul untuk membuat grafik 2 dimensi (plot2d) dan grafik permukaan 3 dimensi (plot3d), serta menyelesaikan persamaan non-linear secara numerik (solve/bisect).


## 1. Visualisasi Grafik 2D (Fungsi dan Turunannya)

Berikut adalah plot fungsi kubik f(x) = x^3 - 3x beserta garis singgung/turunannya f'(x) = 3x^2 - 3 dalam satu bidang koordinat.


\>plot2d("x^3 - 3\*x", -2.5, 2.5, color=blue, thickness=2, title="Grafik Fungsi Kubik dan Turunannya", xl="x", yl="y");

\>plot2d("3\*x^2 - 3", color=red, style="--", thickness=2, \>add);

\>labelbox(["f(x) = x^3 - 3x", "f'(x) = 3x^2 - 3"], colors=[blue, red], styles=["-", "--"]):


![images/TugasAplikom1Nova25030630071-007.png](images/TugasAplikom1Nova25030630071-007.png)

## 2. Visualisasi Grafik Permukaan 3D (Plot3d)

Berikut adalah plot permukaan 3D dari fungsi dua peubah f(x,y) = sin(x)*cos(y) dengan pewarnaan spektral dan garis kontur.


\>plot3d("sin(x)\*cos(y)", r=pi, \>hue, \>spectral, \>contour, title="Permukaan 3D f(x,y) = sin(x)cos(y)"):


![images/TugasAplikom1Nova25030630071-008.png](images/TugasAplikom1Nova25030630071-008.png)

# Selamat Belajar dan Berlatih! (Penyelesaian Soal-Soal Matematika)

Sebagai latihan pemantapan dari berbagai materi di atas, berikut adalah penyelesaian enam soal matematika dari topik Aljabar Linear, Bilangan Kompleks, Kalkulus (Limit, Turunan, Integral), dan Persamaan Diferensial menggunakan EMT dan Maxima.


## Soal 1 (Aljabar Linear): Sistem Persamaan Linear (SPL) 3 Variabel

Tentukan himpunan penyelesaian (x, y, z) dari sistem persamaan linear berikut:
  3x + 2y -  z = 11
  2x - 3y + 2z = -2
   x +  y + 3z = 12


\>Aspl := [3, 2, -1; 2, -3, 2; 1, 1, 3];

\>Bspl := [11; -2; 12];

\>Xspl := Aspl \\ Bspl // menyelesaikan A\*X = B dengan operator backslash


          2.06522 
          3.47826 
          2.15217 

\>Aspl.Xspl - Bspl // membuktikan bahwa hasil substitusi menghasilkan vektor nol


                0 
                0 
                0 

## Soal 2 (Bilangan Kompleks): Operasi Aljabar dan Bentuk Polar

Diketahui dua bilangan kompleks z1 = 4 + 3i dan z2 = 2 - 5i.
Tentukan hasil dari z1 + z2, z1 * z2, z1 / z2, modulus |z1|, serta sudut argumen z1 dalam derajat.


\>z1 := 4 + 3\*I; z2 := 2 - 5\*I;

\>z1 + z2, z1 \* z2, z1 / z2


    6-2i
    23-14i
    -0.241379+0.896552i

\>modulusz1 := abs(z1), argumenz1derajat := deg(arg(z1))


    5
    36.8698976458

## Soal 3 (Aljabar Simbolik): Pemfaktoran dan Penyederhanaan Pecahan Aljabar

Faktorkan bentuk polinomial x^4 - 16 secara lengkap dan sederhanakan bentuk pecahan rasional (x^3 - 27)/(x - 3).


\>&factor(x^4 - 16)


    
                                             2
                           (x - 2) (x + 2) (x  + 4)
    

\>&ratsimp((x^3 - 27)/(x - 3))


    
                                  2
                                 x  + 3 x + 9
    

## Soal 4 (Kalkulus - Limit dan Turunan):

a) Hitung nilai limit fungsi trigonometri lim (x -&gt; 0) sin(5x)/(2x).
b) Tentukan turunan pertama dan turunan kedua dari f(x) = x^3 * exp(2x).


\>&limit(sin(5\*x)/(2\*x), x, 0)


    
                                      5
                                      -
                                      2
    

\>fkalk &= x^3 \* exp(2\*x)


    
                                    3  2 x
                                   x  E
    

\>&diff(fkalk, x) // turunan pertama f'(x)


    
                               3  2 x      2  2 x
                            2 x  E    + 3 x  E
    

\>&diff(fkalk, x, 2) // turunan kedua f''(x)


    
                         3  2 x       2  2 x        2 x
                      4 x  E    + 12 x  E    + 6 x E
    

## Soal 5 (Kalkulus - Integral Tak Tentu dan Integral Tentu):

a) Tentukan hasil integral tak tentu dari (3x^2 + 4x - 5) dx.
b) Hitung luas daerah di bawah kurva y = sin(x) pada selang [0, pi].


\>&integrate(3\*x^2 + 4\*x - 5, x)


    
                                3      2
                               x  + 2 x  - 5 x
    

\>&integrate(sin(x), x, 0, pi)


    
                                      2
    

## Soal 6 (Persamaan Diferensial Biasa - Maxima):

Tentukan solusi umum dari persamaan diferensial orde satu: dy/dx + 2y = 4x.


\>&ode2('diff(y, x) + 2\*y = 4\*x, y, x)


    
                            - 2 x             2 x
                       y = E      ((2 x - 1) E    + %c)
    

## Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan
sintaks sebagai berikut.


   - * Judul  
    - ** Sub-Judul  
    - latex: F (x) = \int_a^x f (t) \, dt  
    - mathjax: \frac{x^2-1}{x-1} = x + 1  
    - maxima: 'integrate(x^3,x) = integrate(x  

