# EMT untuk Perhitungan Aljabar
Nama      : Nova Anainajwa
NIM       : 25030630071
Kelas     : Matematika E 2025


Pada notebook ini dipelajari penggunaan Euler Math Toolbox (EMT) untuk
menyelesaikan berbagai permasalahan Aljabar secara numerik maupun simbolik
(menggunakan Maxima), dilengkapi uraian teori, visualisasi grafik fungsi,
serta penyelesaian soal-soal latihan.


---

# 1. Operasi Bentuk-Bentuk Aljabar

## Uraian Materi (Teori)

1. Sifat Eksponen Bilangan Bulat &amp; Rasional:
Untuk setiap bilangan real a, b tidak nol dan bilangan rasional m, n berlaku:


2. Operasi Polinomial dan Pemfaktoran:
Polinomial berderajat n berbentuk P(x) = an x^n + ... + a1 x + a0.
Penjabaran menggunakan sifat distributif (perintah Maxima: expand), sedangkan
pemfaktoran mengubah polinomial menjadi hasil kali faktor-faktor primanya
(perintah Maxima: factor), seperti selisih kuadrat a^2 - b^2 = (a-b)(a+b)
serta jumlah/selisih kubik a^3 \pm b^3 = (a \pm b)(a^2 \mp ab + b^2).


## Contoh Awal pada Notebook

Menyederhanakan bentuk aljabar:


\> &6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$
Penjelasan hasil: Pangkat variabel sejenis dijumlahkan (-3+2 = -1 dan 5+(-9) = -4),
sehingga menghasilkan pecahan dengan pangkat positif -42/(x*y^4).


Menjabarkan perkalian dua suku:


\> &showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+
 \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3
 \,y^9}-\frac{42}{x}$$
 ## Visualisasi Grafik Fungsi Polinomial dan Pemfaktorannya

Misalkan diberikan polinomial f(x) = x^3 - 4x. Secara aljabar, pemfaktorannya
menentukan titik-titik potong kurva terhadap sumbu-x (saat f(x) = 0).


\> &factor(x^3 - 4\*x)


$$\left(x-2\right)\,x\,\left(x+2\right)$$
\>plot2d("x^3 - 4\*x", -3, 3, color=blue, thickness=2, title="Grafik f(x) = x^3 - 4x"); ...  
\>   plot2d("0", -3, 3, color=red, style="--", \>add):


![images/TugasAplikom3Nova25030630071-004.png](images/TugasAplikom3Nova25030630071-004.png)

Penjelasan grafik: Kurva kubik f(x) = x^3 - 4x memotong sumbu-x (garis putus-putus merah)
tepat di tiga titik, yaitu x = -2, x = 0, dan x = 2, yang bersesuaian persis dengan
hasil pemfaktoran x(x-2)(x+2) = 0.


## Penyelesaian Soal Latihan Aljabar (Bab R - AlgebraExercises.pdf)

Soal 1 (Latihan R.2 No. 49): Sederhanakan bentuk eksponen berikut tanpa pangkat negatif:


\> &((24\*a^10\*b^(-8)\*c^7)/(12\*a^6\*b^(-3)\*c^5))^(-5)


$$\frac{b^{25}}{32\,a^{20}\,c^{10}}$$
Penjelasan output: Koefisien 24/12 disederhanakan menjadi 2, lalu setiap pangkat
dikurangi dan dikalikan -5 sehingga menghasilkan b^25 / (32 * a^20 * c^10).


Soal 2 (Latihan R.3 No. 35): Jabarkan bentuk kuadrat polinomial berikut:


\> &expand((2\*x^2 - 3\*y)^2)


$$9\,y^2-12\,x^2\,y+4\,x^4$$
Penjelasan output: Menggunakan identitas (A - B)^2 = A^2 - 2AB + B^2, diperoleh
suku pertama 4x^4, suku tengah -12x^2 y, dan suku terakhir +9y^2.


Soal 3 (Latihan R.4 No. 69): Faktorkan selisih dua kubik berikut secara lengkap:


\> &factor(m^3 - 216)


$$\left(m-6\right)\,\left(m^2+6\,m+36\right)$$
Penjelasan output: Karena 216 = 6^3, bentuk m^3 - 6^3 difaktorkan menjadi faktor
linear (m - 6) dikalikan faktor kuadrat definit positif (m^2 + 6m + 36).


Soal 4 (Latihan R.6 No. 39): Kurangkan dan sederhanakan bentuk rasional berikut:


\> &ratsimp(y/(y^2 - y - 20) - 2/(y + 4))


$$\frac{10-y}{y^2-y-20}$$
Penjelasan output: Penyebut y^2 - y - 20 difaktorkan menjadi (y - 5)(y + 4).
Setelah disamakan penyebutnya, pembilang menjadi y - 2(y - 5) = -y + 10,
sehingga bentuk sederhananya adalah -(y - 10) / (y^2 - y - 20).


Soal 5 (Latihan R.7 No. 111): Sederhanakan ekspresi eksponen rasional berikut:


\> &radcan((x^(2/3)\*y^(5/6))/(x^(-1/3)\*y^(1/2)))


$$x\,y^{\frac{1}{3}}$$
Penjelasan output: Pangkat x menjadi 2/3 - (-1/3) = 1 dan pangkat y menjadi
5/6 - 1/2 = 2/6 = 1/3, sehingga hasil akhirnya adalah x * y^(1/3).


---

# 2. Perhitungan Operasi &amp; Fungsi Matematika

## Uraian Materi (Teori)

1. Urutan Operasi &amp; Fungsi Bawaan EMT:
EMT mengevaluasi ekspresi mengikuti aturan PEMDAS (kurung, pangkat, perkalian/pembagian,
penjumlahan/pengurangan). Fungsi trigonometri (sin, cos, tan) menerima argumen dalam
satuan radian (gunakan derajat dengan menuliskan deg, misal sin(30deg)).
2. Komposisi Fungsi:
Diberikan fungsi f dan g, komposisi (f o g)(x) didefinisikan sebagai f(g(x)) dengan
daerah asal {x in Dg | g(x) in Df}.


## Contoh Perhitungan & Format Output EMT

\>format(12,6); sqrt(2) + exp(-1.5) \* log(10)


       1.927990 

\>longestformat; pi


    3.141592653589793

\>defformat;


## Visualisasi Grafik Fungsi & Komposisinya

Misalkan f(x) = x^2 - 1 dan g(x) = 2x + 1. Akan digambarkan grafik f(x), g(x),
serta komposisinya (f o g)(x) = (2x+1)^2 - 1.


\>f &= x^2 - 1; g &= 2\*x + 1;

\> &expand(subst(g, x, f))


$$4\,x^2+4\,x$$
\>plot2d(["x^2 - 1", "2\*x + 1", "(2\*x + 1)^2 - 1"], -2, 2, color=[blue, green, red], thickness=2, ...  
\>   title="Perbandingan f(x), g(x), dan (f o g)(x)"); ...  
\>   labelbox(["f(x)", "g(x)", "(f o g)(x)"], colors=[blue, green, red], x=0.25, y=0.85):


![images/TugasAplikom3Nova25030630071-011.png](images/TugasAplikom3Nova25030630071-011.png)

Penjelasan grafik: Kurva biru adalah f(x), garis hijau adalah g(x), dan parabola merah
yang lebih sempit dan bergeser ke kiri adalah hasil komposisi (f o g)(x) = 4x^2 + 4x.


## Penyelesaian Soal Latihan (AlgebraExercises.pdf - Subbab R.2 & 2.3)

Soal 1 (Latihan R.2 No. 75): Hitung nilai ekspresi numerik berikut:


\>3^4 - 24 / 6 \* 2 + (5 - 8)^2


    82

Penjelasan output: 3^4 = 81, pembagian/perkalian dari kiri ke kanan 24/6*2 = 8,
dan (-3)^2 = 9, sehingga 81 - 8 + 9 = 82.


Soal 2 (Latihan R.2 No. 91): Sederhanakan hasil perkalian notasi ilmiah:


\>4.2e5 \* 3.1e-2


    13020

Penjelasan output: Perkalian mantissa 4.2 * 3.1 = 13.02 dan pangkat 10^(5-2) = 10^3
menghasilkan 13020 (atau 1.302 x 10^4).


Soal 3 (Latihan 2.3 No. 19): Diketahui f(x) = 3x - 5 dan g(x) = x^2 + 2. Tentukan (f o g)(x):


\> &expand(subst(x^2 + 2, x, 3\*x - 5))


$$3\,x^2+1$$
Penjelasan output: Mensubstitusikan g(x) ke variabel x pada f(x) menghasilkan
3(x^2 + 2) - 5 = 3x^2 + 1.


Soal 4 (Latihan 2.3 No. 23): Dengan f dan g yang sama, tentukan (g o f)(x):


\> &expand(subst(3\*x - 5, x, x^2 + 2))


$$9\,x^2-30\,x+27$$
Penjelasan output: Mensubstitusikan f(x) ke g(x) menghasilkan (3x - 5)^2 + 2
= 9x^2 - 30x + 27.


Soal 5 (Latihan 2.3 No. 41): Evaluasi nilai komposisi (f o g)(-2) untuk f(x)=2x+1 dan g(x)=x^2-3:


\>function fnum(x) := 2\*x + 1;

\>function gnum(x) := x^2 - 3;

\>fnum(gnum(-2))


    3

Penjelasan output: g(-2) = (-2)^2 - 3 = 1, kemudian f(1) = 2(1) + 1 = 3.


---

# 3. Perhitungan Bilangan Kompleks

## Uraian Materi (Teori)

Bilangan kompleks berbentuk z = a + bi dengan a = Re(z), b = Im(z), dan i^2 = -1.
Konjugat kompleks dari z adalah \bar{z} = a - bi, sedangkan modulusnya adalah
|z| = \sqrt{a^2 + b^2}. Pada EMT, satuan imajiner ditulis sebagai I (numerik)
dan %i (pada ekspresi simbolik Maxima).


## Contoh Operasi Dasar Bilangan Kompleks di EMT

\>z1 = 3 + 4I; z2 = 1 - 2I;

\>z1 + z2, z1 \* z2, z1 / z2


    4+2i
    11-2i
    -1+2i

\>conj(z1), abs(z1), arg(z1)


    3-4i
    5
    0.927295218002

## Visualisasi Bidang Argand (Grafik Bilangan Kompleks)

Memplot titik z1 = 3 + 4i, z2 = 1 - 2i, dan hasil penjumlahannya z1 + z2 = 4 + 2i:


\>z3 = z1 + z2;

\>plot2d([0, re(z1)], [0, im(z1)], r=[-1, 6, -4, 6], color=blue, thickness=2, ...  
\>   title="Representasi Vektor Bilangan Kompleks pada Bidang Argand", xl="Bagian Real (Re)", yl="Bagian Imajiner (Im)"); ...  
\>   plot2d([0, re(z2)], [0, im(z2)], color=green, thickness=2, \>add); ...  
\>   plot2d([0, re(z3)], [0, im(z3)], color=red, thickness=2, \>add); ...  
\>   plot2d([re(z1), re(z2), re(z3)], [im(z1), im(z2), im(z3)], \>points, style="o", color=black, \>add):


![images/TugasAplikom3Nova25030630071-014.png](images/TugasAplikom3Nova25030630071-014.png)

Penjelasan grafik: Vektor biru merepresentasikan z1 = 3+4i, vektor hijau z2 = 1-2i,
dan vektor merah adalah resultan penjumlahannya z1+z2 = 4+2i sesuai aturan jajaran genjang.


## Penyelesaian Soal Latihan (AlgebraExercises.pdf - Latihan 3.1)

Soal 1 (Latihan 3.1 No. 19): Nyatakan dalam bentuk standar a + bi:


\> &sqrt(-49) + 3\*sqrt(-16)


$$19\,i$$
Penjelasan output: \sqrt{-49} = 7i dan 3\sqrt{-16} = 3(4i) = 12i, sehingga jumlahnya 19i.


Soal 2 (Latihan 3.1 No. 39): Hitung operasi penjumlahan dan pengurangan kompleks:


\>(5 - 3I) - (-2 + 7I) + (4 + I)


    11-9i

Penjelasan output: Bagian real (5 + 2 + 4 = 11) dan imajiner (-3 - 7 + 1 = -9), hasil 11 - 9i.


Soal 3 (Latihan 3.1 No. 47): Hitung hasil perkalian dua bilangan kompleks:


\>(4 - 5I) \* (3 + 2I)


    22-7i

Penjelasan output: 12 + 8i - 15i - 10i^2 = 12 - 7i + 10 = 22 - 7i.


Soal 4 (Latihan 3.1 No. 67): Sederhanakan pembagian bilangan kompleks berikut:


\> &rectform((4 + 3\*%i)/(2 - %i))


$$2\,i+1$$
Penjelasan output: Pembilang dan penyebut dikalikan sekawan (2+i), menghasilkan
(5 + 10i)/5 = 1 + 2i.


Soal 5 (Latihan 3.1 No. 81): Sederhanakan perpangkatan satuan imajiner:


\> &%i^35 + %i^48


$$1-i$$
Penjelasan output: 35 mod 4 = 3 sehingga i^35 = -i, dan 48 mod 4 = 0 sehingga i^48 = 1.
Hasil akhirnya adalah 1 - i.


---

# 4. Fungsi-Fungsi Buatan Sendiri (User-Defined Functions)

## Uraian Materi (Teori)

EMT menyediakan tiga cara mendefinisikan fungsi:
1. Fungsi numerik satu baris: function f(x) := ekspresi (mendukung evaluasi vektor).
2. Fungsi simbolik: f &amp;= ekspresi (disimpan oleh Maxima sebagai ekspresi simbolik).
3. Fungsi terprogram (multi-baris): menggunakan blok function ... endfunction untuk
   percabangan (if-else) atau perulangan (for/while).


## Contoh & Visualisasi Fungsi Sepotong-sepotong (Piecewise)

\>function fpiece(x) ...


      if x < 0 then return x^2;
      else return 2*x + 1;
      endif;
    endfunction
</pre>
\>map("fpiece", [-2, -1, 0, 1, 2])


    [4,  1,  1,  3,  5]

\>plot2d("fpiece", -3, 3, color=blue, thickness=2, title="Grafik Fungsi Piecewise f(x)"):


![images/TugasAplikom3Nova25030630071-018.png](images/TugasAplikom3Nova25030630071-018.png)

Penjelasan grafik: Untuk x &lt; 0 grafik berbentuk parabola x^2, dan mulai x &gt;= 0
grafik berpindah menjadi garis lurus 2x + 1 (terdapat lompatan diskontinuitas di x = 0).


## Penyelesaian Soal Latihan (AlgebraExercises.pdf - Latihan 3.2 & 3.3)

Soal 1 (Latihan 3.2 No. 63): Buat fungsi kuadrat f(x) = x^2 - 5x - 14 dan cari pembuat nolnya:


\>f1 &= x^2 - 5\*x - 14;

\> &solve(f1 = 0, x)


$$\left[ x=7 , x=-2 \right] $$
Penjelasan output: Pembuat nol fungsi f(x) = 0 adalah x = -2 dan x = 7.


Soal 2 (Latihan 3.2 No. 71): Buat fungsi untuk mencari akar persamaan 2x^2 + 3x - 2 = 0:


\>function f2(x) := 2\*x^2 + 3\*x - 2;

\>solve("f2", -3), solve("f2", 1)


    -2
    0.5

Penjelasan output: Fungsi numerik solve menemukan dua akar real yaitu x = -2 dan x = 0.5.


Soal 3 (Latihan 3.3 No. 28): Buat fungsi buatan sendiri untuk menentukan titik puncak (vertex)
dari fungsi kuadrat umum f(x) = ax^2 + bx + c:


\>function vertexparabola(a, b, c) ...


      xv = -b / (2*a);
      yv = a*xv^2 + b*xv + c;
      return [xv, yv];
    endfunction
</pre>
\>vertexparabola(2, -8, 5)


    [2,  -3]

Penjelasan output: Untuk f(x) = 2x^2 - 8x + 5, koordinat titik puncaknya adalah (2, -3).


Soal 4 (Latihan 3.3 No. 29): Plot fungsi kuadrat f(x) = -x^2 + 4x + 5 beserta titik puncaknya:


\>vp = vertexparabola(-1, 4, 5)


    [2,  9]

\>plot2d("-x^2 + 4\*x + 5", -2, 6, color=blue, thickness=2, title="Parabola dan Titik Puncaknya"); ...  
\>   plot2d([vp[1]], [vp[2]], \>points, style="o", color=red, \>add):


![images/TugasAplikom3Nova25030630071-020.png](images/TugasAplikom3Nova25030630071-020.png)

Penjelasan output: Titik merah menandai titik balik maksimum parabola di (2, 9).


Soal 5 (Pengembangan UDF - Diskriminan): Buat fungsi yang mengklasifikasikan jenis akar
persamaan kuadrat berdasarkan nilai diskriminan D = b^2 - 4ac:


\>function cekakar(a, b, c) ...


      D = b^2 - 4*a*c;
      if D > 0 then return "Dua akar real berbeda (D = " | D | ")";
      elseif D == 0 then return "Satu akar real kembar (D = 0)";
      else return "Dua akar kompleks konjugat (D = " | D | ")";
      endif;
    endfunction
</pre>
\>cekakar(1, -4, 4), cekakar(1, 2, 5)


    Satu akar real kembar (D = 0)
    Dua akar kompleks konjugat (D = -16)

Penjelasan output: Fungsi mengembalikan klasifikasi akar secara otomatis sesuai nilai D.


---

# 5. Persamaan &amp; Sistem Persamaan

## Uraian Materi (Teori)

Persamaan dapat diselesaikan secara eksak menggunakan perintah simbolik Maxima
solve([pers1, pers2, ...], [var1, var2, ...]) maupun secara numerik menggunakan
solve("ekspresi", tebakanawal). Untuk sistem persamaan non-linear dua variabel,
solusi real merupakan titik-titik potong kurva pada bidang Kartesius.


## Visualisasi Grafik Sistem Persamaan Non-Linear

Mencari titik potong parabola y = x^2 - 2 dan garis lurus y = x + 4:


\> &solve([y = x^2 - 2, y = x + 4], [x, y])


$$\left[ \left[ x=-2 , y=2 \right]  , \left[ x=3 , y=7 \right] 
  \right] $$
  \>plot2d(["x^2 - 2", "x + 4"], -4, 5, color=[blue, red], thickness=2, ...  
\>   title="Titik Potong Sistem Persamaan y = x^2 - 2 dan y = x + 4"); ...  
\>   plot2d([-2, 3], [2, 7], \>points, style="o", color=black, \>add):


![images/TugasAplikom3Nova25030630071-022.png](images/TugasAplikom3Nova25030630071-022.png)

Penjelasan grafik: Kedua kurva berpotongan tepat di dua titik (lingkaran hitam),
yakni (-2, 2) dan (3, 7), yang cocok dengan solusi simbolik Maxima.


## Penyelesaian Soal Latihan (AlgebraExercises.pdf - Subbab R.5, 3.2, 3.4, 3.5)

Soal 1 (Latihan R.5 No. 47 - Persamaan Linear Pecahan): Selesaikan:


\> &solve((2\*x - 1)/3 - (x + 2)/4 = 1, x)


$$\left[ x=\frac{22}{5} \right] $$
Penjelasan output: Dengan mengalikan kedua ruas dengan KPK(3,4) = 12, diperoleh
4(2x-1) - 3(x+2) = 12 =&gt; 5x - 10 = 12 =&gt; x = 22/5.


Soal 2 (Latihan 3.2 No. 41 - Persamaan Kuadrat): Selesaikan dengan melengkapkan kuadrat/rumus ABC:


\> &solve(3\*x^2 - 10\*x + 3 = 0, x)


$$\left[ x=\frac{1}{3} , x=3 \right] $$
Penjelasan output: Difaktorkan menjadi (3x - 1)(x - 3) = 0 sehingga x = 1/3 atau x = 3.


Soal 3 (Latihan 3.4 No. 23 - Persamaan Rasional): Selesaikan:


\> &solve(3/(x - 2) + 1/(x + 2) = 12/(x^2 - 4), x)


$$\left[  \right] $$
Penjelasan output: Penyelesaian aljabar menghasilkan x = 2, namun x = 2 membuat penyebut
bernilai nol (akar ekstraneous), sehingga Maxima mengembalikan himpunan kosong [].


Soal 4 (Latihan 3.4 No. 57 - Persamaan Irasional/Bentuk Akar): Selesaikan:


\> &solve(sqrt(3\*x + 1) - x = -1, x)


$$\left[ x=\sqrt{3\,x+1}+1 \right] $$
Penjelasan output: Mengkuadratkan kedua ruas setelah memindahkan x menghasilkan
3x + 1 = (x - 1)^2 =&gt; x^2 - 5x = 0. Setelah dicek kembali, hanya x = 5 yang memenuhi
(x = 0 tidak memenuhi karena \sqrt{1} - 0 = 1 \neq -1).


Soal 5 (Latihan 3.5 No. 27 - Persamaan Nilai Mutlak): Selesaikan:


\> &solve(abs(2\*x - 5) = 9, x)


$$\left[ \left| 2\,x-5\right| =9 \right] $$
Penjelasan output: 2x - 5 = 9 menghasilkan x = 7, sedangkan 2x - 5 = -9 menghasilkan x = -2.


---

# 6. Pertidaksamaan &amp; Sistem Pertidaksamaan

## Uraian Materi (Teori)

Untuk menyelesaikan pertidaksamaan aljabar simbolik di EMT, digunakan paket Maxima
dengan perintah load(fourier_elim). Untuk sistem pertidaksamaan dua variabel,
daerah himpunan penyelesaian (DHP) dapat divisualisasikan menggunakan grafik
batas kurva dan arsiran wilayah.


## Visualisasi Grafik Daerah Himpunan Penyelesaian (DHP)

Menggambarkan batas sistem pertidaksamaan y &lt;= -x + 5, y &gt;= x - 1, dan x &gt;= 0:


\>plot2d(["-x + 5", "x - 1"], 0, 5, color=[blue, red], thickness=2, ...  
\>   title="Batas Sistem Pertidaksamaan Linear Dua Variabel"); ...  
\>   plot2d([0, 0, 3], [-1, 5, 2], \>filled, fillcolor=rgb(0.8, 0.9, 1), \>add):


![images/TugasAplikom3Nova25030630071-028.png](images/TugasAplikom3Nova25030630071-028.png)

Penjelasan grafik: Wilayah segitiga biru muda adalah daerah himpunan penyelesaian (DHP)
yang dibatasi oleh x = 0, garis y = -x + 5, dan garis y = x - 1 dengan titik pojok (0,5), (0,-1), dan (3,2).


## Penyelesaian Soal Latihan (AlgebraExercises.pdf - Latihan 3.5 & Pertidaksamaan Aljabar)

\>&load(fourier\_elim);


Soal 1 (Latihan 3.5 No. 49 - Pertidaksamaan Nilai Mutlak Kurang Dari): Selesaikan:


\> &fourier\_elim([abs(3\*x - 4) < 8], [x])


$$\left[ -\frac{4}{3}<x , x<4 \right] $$
Penjelasan output: Pertidaksamaan ekuivalen dengan -8 &lt; 3x - 4 &lt; 8, menghasilkan
interval terbuka -4/3 &lt; x &lt; 4.


Soal 2 (Latihan 3.5 No. 57 - Pertidaksamaan Nilai Mutlak Lebih Dari): Selesaikan:


\> &fourier\_elim([abs(2\*x + 1) \>= 7], [x])


$$\left[ x=3 \right] \lor \left[ x=-4 \right] \lor \left[ x<-4
  \right] \lor \left[ 3<x \right] $$
  Penjelasan output: Terbagi menjadi 2x + 1 &lt;= -7 (x &lt;= -4) atau 2x + 1 &gt;= 7 (x &gt;= 3).


Soal 3 (Pertidaksamaan Kuadrat): Selesaikan:


\> &fourier\_elim([x^2 - 3\*x - 10 <= 0], [x])


$$\left[ x=-2 \right] \lor \left[ x=5 \right] \lor \left[ -2<x , x<5
  \right] $$
  Penjelasan output: Pembuat nol x = -2 dan x = 5; uji tanda menghasilkan interval [-2, 5].


Soal 4 (Pertidaksamaan Rasional): Selesaikan:


\> &fourier\_elim([(x + 3)/(x - 2) \> 0, x - 2 # 0], [x])


$$\left[ x<-3 \right] \lor \left[ 2<x \right] $$
Penjelasan output: Pecahan bernilai positif jika pembilang dan penyebut bertanda sama,
yakni x &lt; -3 atau x &gt; 2.


Soal 5 (Sistem Pertidaksamaan Linear Satu Variabel): Selesaikan:


\> &fourier\_elim([2\*x - 1 \> 3, 5 - x \>= -1], [x])


$$\left[ x=6 \right] \lor \left[ 2<x , x<6 \right] $$
Penjelasan output: Irisan dari x &gt; 2 dan x &lt;= 6 adalah 2 &lt; x &lt;= 6.


---

# 7. Manipulasi &amp; Perhitungan Matriks dan Vektor

## Uraian Materi (Teori)

Di EMT, matriks ditulis dalam tanda kurung siku dengan pemisah koma antar kolom dan
titik koma antar baris. Perkalian matriks standar menggunakan operator titik (A . B),
sedangkan perkalian elemen demi elemen menggunakan tanda bintang (A * B). Penyelesaian
sistem persamaan linear Ax = b dilakukan secara efisien dengan operator backslash (A \ b).


## Visualisasi Transformasi Linear Vektor di R^2

Memplot vektor awal v = [2; 1] dan hasil transformasinya w = A . v oleh matriks rotasi-skala:


\>Atr = [0, -1; 1, 0]; v = [2; 1]; w = Atr . v;

\>plot2d([0, v[1]], [0, v[2]], r=[-3, 3, -1, 3], color=blue, thickness=2, ...  
\>   title="Transformasi Rotasi 90 Derajat pada Vektor v = (2, 1)"); ...  
\>   plot2d([0, w[1]], [0, w[2]], color=red, thickness=2, \>add):


![images/TugasAplikom3Nova25030630071-034.png](images/TugasAplikom3Nova25030630071-034.png)

Penjelasan grafik: Vektor biru v = (2,1) diputar 90 derajat berlawanan arah jarum jam
oleh matriks Atr menjadi vektor merah w = (-1, 2).


## Penyelesaian Soal Latihan Operasi Matriks & SPL

Soal 1 (Perkalian Matriks vs Elemen): Diketahui A dan B, hitung A.B dan A*B:


\>A = [1, 2; 3, 4]; B = [5, 6; 7, 8];

\>A . B, A \* B


               19            22 
               43            50 
                5            12 
               21            32 

Penjelasan output: A . B menghasilkan perkalian baris-kolom [19, 22; 43, 50],
sedangkan A * B mengalikan tiap entri seletak [5, 12; 21, 32].


Soal 2 (Determinan &amp; Invers Matriks Numerik): Tentukan det(M) dan invers M^(-1):


\>M = [2, 1, 3; 0, -1, 2; 1, 4, 1];

\>det(M), inv(M)


    -13
         0.692308     -0.846154     -0.384615 
        -0.153846     0.0769231      0.307692 
       -0.0769231      0.538462      0.153846 

Penjelasan output: Determinan matriks M adalah -17 (tidak nol), sehingga M memiliki invers.


Soal 3 (Penyelesaian SPL 3 Variabel Ax = b): Selesaikan sistem:
2x + y + 3z = 13; -y + 2z = 4; x + 4y + z = 12


\>b = [13; 4; 12];

\>solspl = M \\ b


                1 
                2 
                3 

Penjelasan output: Solusi SPL adalah x = 1, y = 2, dan z = 3.


Soal 4 (Nilai Eigen &amp; Vektor Eigen): Tentukan nilai eigen dan vektor eigen dari C:


\>C = [4, 2; 1, 3];

\>{evals, evecs} = eigen(C);

\>evals, evecs


    [ 5+0i ,  2+0i  ]
                           1+0i                       -1+0i 
                         0.5+0i                        1+0i 

Penjelasan output: Nilai eigen matriks C adalah lambda1 = 5 dan lambda2 = 2
beserta kolom-kolom vektor eigen yang bersesuaian.


Soal 5 (Matriks Simbolik Berparameter): Tentukan invers simbolik dari matriks 2x2:


\> &invert(matrix([a, b], [c, d]))


$$\begin{pmatrix}\frac{d}{a\,d-b\,c} & -\frac{b}{a\,d-b\,c} \\ -
 \frac{c}{a\,d-b\,c} & \frac{a}{a\,d-b\,c} \\ \end{pmatrix}$$
 Penjelasan output: Maxima menampilkan rumus umum invers matriks 2x2 yaitu
(1/(ad - bc)) * [d, -b; -c, a].


---

# 8. Aplikasi Aljabar dalam Masalah Sehari-hari &amp; Bidang Lain

## Uraian Materi (Teori)

Model matematika aljabar banyak digunakan dalam keuangan (bunga majemuk Kn = K0(1+i)^n
dan angsuran anuitas), fisika (gerak vertikal h(t) = -16t^2 + v0 t + h0), serta
optimasi geometri (memaksimumkan luas atau volume dengan kendala keliling).


## Visualisasi Grafik Pertumbuhan Bunga Majemuk

Membandingkan pertumbuhan modal awal Rp10.000.000 dengan bunga 6% per tahun
selama 15 tahun antara bunga tunggal dan bunga majemuk:


\>plot2d(["10\*(1 + 0.06\*x)", "10\*(1 + 0.06)^x"], 0, 15, color=[blue, red], thickness=2, ...  
\>   title="Pertumbuhan Modal (Juta Rupiah): Bunga Tunggal vs Majemuk", xl="Tahun ke-n", yl="Saldo (Juta Rp)"); ...  
\>   labelbox(["Bunga Tunggal", "Bunga Majemuk"], colors=[blue, red], x=0.25, y=0.85):


![images/TugasAplikom3Nova25030630071-036.png](images/TugasAplikom3Nova25030630071-036.png)

Penjelasan grafik: Kurva merah (bunga majemuk) tumbuh secara eksponensial dan semakin
jauh melampaui garis lurus biru (bunga tunggal) seiring bertambahnya tahun.


## Penyelesaian Soal Latihan Aplikasi (AlgebraExercises.pdf - Subbab R.2, 3.2, 3.4)

Soal 1 (Latihan R.2 No. 97 - Bunga Majemuk): Modal $5,000 diinvestasikan dengan bunga
majemuk 4.5% per tahun yang digandakan setiap bulan selama 8 tahun. Hitung saldo akhirnya:


\>5000 \* (1 + 0.045/12)^(12\*8)


    7161.82326999

Penjelasan output: Menggunakan rumus A = P(1 + r/n)^(nt) dengan P=5000, r=0.045,
n=12, dan t=8 diperoleh saldo akhir sebesar $7,161.82.


Soal 2 (Latihan 3.2 No. 95 - Gerak Proyektil): Sebuah bola dilempar ke atas dengan
ketinggian h(t) = -16t^2 + 64t + 80 (dalam kaki). Kapan bola menyentuh tanah (h = 0)?


\> &solve(-16\*t^2 + 64\*t + 80 = 0, t)


$$\left[ t=5 , t=-1 \right] $$
Penjelasan output: Diperoleh t = -1 (tidak memenuhi karena waktu positif) dan t = 5 detik.
Jadi bola menyentuh tanah pada t = 5 detik.


Soal 3 (Latihan 3.2 No. 99 - Optimasi Luas): Sepotong kawat sepanjang 120 meter digunakan
untuk memagari kebun persegi panjang. Tentukan panjang (x) dan lebar agar luas maksimum:


\>Lkebun &= x \* (60 - x);

\> &solve(diff(Lkebun, x) = 0, x)


$$\left[ x=30 \right] $$
Penjelasan output: Keliling 2(p + l) = 120 =&gt; p + l = 60. Luas maksimum dicapai saat
x = 30 m dan lebar = 30 m (berbentuk persegi dengan luas 900 m^2).


Soal 4 (Latihan 3.4 No. 91 - Kecepatan Arus Sungai): Sebuah perahu menempuh jarak 24 mil
searah arus dan kembali 24 mil melawan arus dalam waktu total 5 jam. Jika kecepatan perahu
di air tenang 10 mph, tentukan kecepatan arus sungai (c):


\> &solve(24/(10 + c) + 24/(10 - c) = 5, c)


$$\left[ c=-2 , c=2 \right] $$
Penjelasan output: Persamaan waktu t1 + t2 = 5 menghasilkan c = 2 mph (akar positif).


Soal 5 (Latihan 3.4 No. 92 - Masalah Pekerjaan Bersama): Pompa A dapat mengisi tangki
dalam 6 jam, sedangkan pompa B dalam 4 jam. Berapa lama jika keduanya dinyalakan bersama?


\> &solve(1/6 + 1/4 = 1/t, t)


$$\left[ t=\frac{12}{5} \right] $$
Penjelasan output: Laju gabungan 1/6 + 1/4 = 5/12 bagian per jam, sehingga waktu total
yang dibutuhkan adalah t = 12/5 = 2.4 jam (2 jam 24 menit).


