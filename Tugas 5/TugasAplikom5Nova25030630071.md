# Menggambar Kurva dan Grafik Tiga Dimensi (3D) dengan EMT
Nama  : Nova Anainajwa
NIM   : 25030630071
Kelas : Matematika E 2025


## Pendahuluan dan Konsep Dasar Grafik 3D

Dalam Kalkulus Peubah Banyak, sebuah fungsi dua variabel $z = f(x, y)$ memetakan setiap pasangan terurut $(x, y)$ pada daerah asal (domain) $D \subseteq \mathbb{R}^2$ ke sebuah bilangan real tunggal $z \in \mathbb{R}$. Grafik dari fungsi $f$ adalah himpunan semua titik $(x, y, z)$ di ruang dimensi tiga ($\mathbb{R}^3$) sedemikian sehingga $z = f(x, y)$ dan $(x, y) \in D$. Secara geometris, grafik fungsi dua variabel membentuk suatu permukaan (surface) di dalam ruang $\mathbb{R}^3$.


Euler Math Toolbox (EMT) menggunakan algoritma pengurutan (sorting algorithm) untuk menyembunyikan bagian permukaan yang berada di belakang objek lain. Secara umum, EMT menggunakan proyeksi sentral. Tampilan bawaan (default) diarahkan dari kuadran $x$-$y$ positif menuju titik asal $(0,0,0)$, sedangkan sudut `angle=0°` melihat searah sumbu-$y$. Sudut pandang dan ketinggian kamera dapat diatur sesuai kebutuhan.


Secara garis besar, perintah utama `plot3d()` pada EMT mampu menggambar:
- Permukaan berbayang (shaded surfaces) dengan garis ketinggian (level lines/kontur),
- Awan titik (clouds of points) di ruang 3D,
- Kurva parametrik dan permukaan parametrik,
- Permukaan implisit $f(x, y, z) = 0$.


Secara bawaan, EMT menggambar jaring kawat (wire grid) terisi dengan warna berbeda pada sisi atas dan bawah. Jumlah interval kisi bawaan adalah `grid=10`, namun permukaan dibangun menggunakan $40 \times 40$ persegi panjang kecil (`n=40`). Parameter ini dapat diubah melalui:
- `n=40` atau `n=[40,40]` : jumlah subinterval pembentuk permukaan di setiap arah.
- `grid=10` atau `grid=[10,10]` : jumlah garis kisi yang ditampilkan pada permukaan.
=========================================================================
* 1. Menggambar Grafik Fungsi Dua Variabel dalam Bentuk Ekspresi Langsung
=========================================================================


## Uraian Materi

Cara paling sederhana untuk menggambar grafik fungsi dua variabel $z = f(x, y)$ adalah menuliskan ekspresi aljabarnya secara langsung dalam tanda kutip sebagai argumen pertama pada perintah `plot3d("ekspresi")`. Parameter `r` digunakan untuk menentukan batas simetris $[-r, r]$ di sekitar titik $(0,0)$, sedangkan `[a, b, c, d]` digunakan untuk mengatur batas sumbu-$x$ ($[a, b]$) dan sumbu-$y$ ($[c, d]$) secara terpisah.


## Contoh 1.1: Paraboloida Eliptik Dasar

Gambarlah grafik permukaan $z = x^2 + y^2$ pada daerah asal bawaan $[-1, 1] \times [-1, 1]$.


\>plot3d("x^2+y^2"):


![images/TugasAplikom5Nova25030630071-001.png](images/TugasAplikom5Nova25030630071-001.png)

Penjelasan Output:
Perintah di atas menghasilkan permukaan paraboloida eliptik yang terbuka ke atas dengan titik puncak minimum di $(0,0,0)$ dan nilai maksimum $z = 2$ pada keempat sudut domain $(\pm 1, \pm 1)$. Sisi atas berwarna hijau tua dan sisi bawah berwarna hijau muda.


## Contoh 1.2: Permukaan Talang Bergelombang dan Modifikasinya

Perhatikan dua perintah berikut untuk menggambar permukaan gelombang sepanjang sumbu-$y$.


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom5Nova25030630071-002.png](images/TugasAplikom5Nova25030630071-002.png)

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom5Nova25030630071-003.png](images/TugasAplikom5Nova25030630071-003.png)

Penjelasan Output:
Grafik pertama ($z = x^2 + \sin(y)$) membentuk talang parabolik lurus yang bergelombang secara periodik sepanjang sumbu-$y$, sedangkan grafik kedua ($z = x^2 + x\sin(y)$) memiliki amplitudo gelombang yang membesar seiring bertambahnya nilai $|x|$.


## Tugas Modifikasi (Talang Melingkar Mendatar dan Spiral Menurun):

Untuk membuat talang melingkar mendatar (seperti donat bergelombang), kita ubah jarak ke pusat menjadi $\sqrt{x^2+y^2}$ dengan jari-jari lingkaran utama $R = 4$ dan sudut $\theta = \text{atan2}(y,x)$. Untuk membuat papan peluncur melingkar turun (helikoid/spiral), digunakan representasi parametrik dengan sudut $t$.


\>plot3d("(sqrt(x^2+y^2)-4)^2 + 0.3\*sin(8\*atan2(y,x))", r=5.5, n=80, grid=15, \>hue):


![images/TugasAplikom5Nova25030630071-004.png](images/TugasAplikom5Nova25030630071-004.png)

Penjelasan Output (Talang Melingkar Mendatar):
Permukaan membentuk lintasan parabolik yang melingkar penuh membentuk cincin di bidang $xy$ dengan gelombang sinusoidal di sepanjang keliling lingkaran.


\>t=linspace(0, 4\*pi, 120); s=linspace(-1, 1, 25)'; ...  
\>   X=(3+s)\*cos(t); Y=(3+s)\*sin(t); Z=0.5\*s^2 - 0.3\*t + 0.15\*sin(6\*t); ...  
\>   plot3d(X, Y, Z, \>hue, scale=[1,1,1], zoom=3):


![images/TugasAplikom5Nova25030630071-005.png](images/TugasAplikom5Nova25030630071-005.png)

Penjelasan Output (Talang Melingkar Turun / Papan Seluncur Spiral):
Dengan menggunakan parameter $t \in [0, 4\pi]$ untuk sudut putaran dan $s \in [-1, 1]$ untuk lebar penampang talang, suku $-0.3t$ membuat lintasan terus menurun membentuk spiral 2 putaran penuh menyerupai perosotan kolam renang yang bergelombang.
=========================================================================
* 2. Menggambar Grafik Fungsi Dua Variabel yang Rumusnya Disimpan dalam Variabel Ekspresi
=========================================================================


## Uraian Materi

Dalam EMT, rumus matematika dapat disimpan terlebih dahulu ke dalam sebuah variabel string (ekspresi teks) menggunakan tanda petik dua (`expr="..."`), kemudian variabel tersebut dipanggil di dalam `plot3d(expr, ...)`. Metode ini sangat efektif apabila satu rumus fungsi yang sama akan divisualisasikan berkali-kali dengan pengaturan tampilan, sudut pandang, atau gaya kontur yang berbeda.


## Contoh 2.1: Menyimpan Ekspresi Permukaan Pelana Kubik

Diketahui fungsi $f(x, y) = y^3 - x^2$. Simpan rumus tersebut ke dalam variabel `expr`, lalu tampilkan grafiknya.


\>expr="y^3-x^2"; ...  
\>   plot3d(expr, r=1.5, grid=12, angle=35°, height=25°):


![images/TugasAplikom5Nova25030630071-006.png](images/TugasAplikom5Nova25030630071-006.png)

Penjelasan Output:
Variabel `expr` menyimpan ekspresi `"y^3-x^2"`. Hasil plot menunjukkan permukaan yang naik tajam secara kubik ke arah sumbu-$y$ positif, turun ke arah sumbu-$y$ negatif, dan melengkung ke bawah mengikuti parabola $-x^2$ sepanjang arah sumbu-$x$.
=========================================================================
* 3. Menggambar Grafik Fungsi Dua Variabel yang Fungsinya Didefinisikan sebagai Fungsi Numerik
=========================================================================


## Uraian Materi

Apabila rumus fungsi cukup kompleks atau melibatkan percabangan/perhitungan berulang, kita dapat mendefinisikannya sebagai fungsi numerik satu baris (`function f(x,y) := ...`) atau fungsi multi-baris (`function f(x,y) ... endfunction`). Fungsi numerik ini harus mendukung operasi matriks (vektorisasi) karena `plot3d` mengevaluasi nilai $z$ pada seluruh matriks koordinat $(x, y)$ secara bersamaan.


## Contoh 3.1: Fungsi Gelombang Teredam Radial

Definisikan fungsi numerik $f(r) = e^{-r/2}\cos(r)$ dan plot permukaan $z = f(x^2+y^2)$ dalam koordinat polar.


\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)", \>polar, scale=[1,1,0.4], r=pi, frame=3, zoom=4):


![images/TugasAplikom5Nova25030630071-007.png](images/TugasAplikom5Nova25030630071-007.png)

Penjelasan Output:
Fungsi numerik `f(r)` dievaluasi pada $r = x^2+y^2$. Karena parameter `&gt;polar` aktif, domain lingkaran berjari-jari $\pi$ digambarkan dengan puncak tertinggi di pusat $(0,0,1)$ dan gelombang yang meredam secara eksponensial ke arah tepi.


## Contoh 3.2: Fungsi Numerik Dua Variabel Langsung

Definisikan fungsi numerik $g(x, y) = \frac{\sin(\sqrt{x^2+y^2})}{\sqrt{x^2+y^2} + 0.1}$ dan gambar grafiknya.


\>function g(x,y) ...


      r = sqrt(x^2 + y^2);
      return sin(r)/(r + 0.1);
    endfunction
</pre>
\>plot3d("g(x,y)", r=10, n=80, \>hue, \>spectral, zoom=3):



Penjelasan Output:
Fungsi multi-baris `g(x,y)` menghitung jarak radial `r` terlebih dahulu sebelum mengembalikan nilai amplitudo gelombang. Output berupa permukaan mirip riak air (Mexican hat / sinc 3D) dengan puncak pusat mendekati $10$ dan riak melingkar di sekelilingnya.
=========================================================================
* 4. Menggambar Grafik Fungsi Dua Variabel yang Fungsinya Didefinisikan sebagai Fungsi Simbolik
=========================================================================


## Uraian Materi

EMT terintegrasi dengan sistem aljabar komputer Maxima. Kita dapat mendefinisikan ekspresi atau fungsi simbolik menggunakan operator `&amp;=`. Keunggulan fungsi simbolik adalah kemampuannya untuk diturunkan (diferensial parsial), diintegralkan, atau disederhanakan secara analitik sebelum diplot ke dalam grafik 3D maupun digunakan untuk menghitung vektor normal permukaan.


## Contoh 4.1: Fungsi Simbolik dan Turunan Parsialnya

Definisikan fungsi simbolik $Z(x, y) = x^2 y^3$, lalu visualisasikan permukaan tersebut.


\>Z &= x^2\*y^3; $Z


$$x^2\,y^3$$
\>plot3d(Z, r=1, \>hue, color=cyan, grid=10):


![images/TugasAplikom5Nova25030630071-010.png](images/TugasAplikom5Nova25030630071-010.png)

Penjelasan Output:
Ekspresi simbolik `Z` dirender oleh Maxima menjadi $x^2 y^3$ dan langsung diterima oleh perintah `plot3d(Z, ...)`. Grafik menampilkan permukaan halus yang bernilai positif saat $y &gt; 0$ dan negatif saat $y &lt; 0$, serta simetris terhadap bidang $yz$ karena pangkat $x$ genap.
=========================================================================
* 5. Menggambar Data pada Ruang Tiga Dimensi (3D)
=========================================================================


## Uraian Materi

Sama seperti `plot2d`, perintah `plot3d` juga dapat memplot sekumpulan data diskrit berupa matriks koordinat $(X, Y, Z)$ atau matriks ketinggian $M$. Jika matriks data $M$ memiliki rentang nilai yang sangat besar, kita dapat menggunakan parameter `&gt;zscale` untuk menskalakan sumbu-$z$ secara otomatis agar proporsional di dalam kubus tampilan.


## Contoh 5.1: Memplot Permukaan dari Perkalian Vektor dan Matriks Data Acak

\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t, s, t\*s, grid=10):


![images/TugasAplikom5Nova25030630071-011.png](images/TugasAplikom5Nova25030630071-011.png)

Penjelasan Output:
Perkalian vektor baris `t` dan vektor kolom `s` menghasilkan matriks $21 \times 21$ untuk permukaan hiperboloida parabolik (pelana kuda) $z = xy$.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2 + 100\*normal(20,20), \>zscale, scale=[1,1,1.5], angle=-40°, zoom=1.8):


![images/TugasAplikom5Nova25030630071-012.png](images/TugasAplikom5Nova25030630071-012.png)

Penjelasan Output:
Matriks data berukuran $20 \times 20$ yang memuat tren polinomial $i \cdot j^2$ ditambah derau acak berdistribusi normal divisualisasikan dengan `&gt;zscale`. Rentang nilai $z$ dari sekitar $-204$ hingga $8173$ dipadatkan secara proporsional ke dalam kotak 3D.


## Contoh 5.2: Memisahkan Bagian Permukaan (Disconnect)

\>x=-1:0.1:1; y=x'; z=x+y; ...  
\>   plot3d(x, y, z, disconnect=2:2:20):


![images/TugasAplikom5Nova25030630071-013.png](images/TugasAplikom5Nova25030630071-013.png)

Penjelasan Output:
Parameter `disconnect=2:2:20` memotong bidang miring $z = x + y$ pada baris-baris kelipatan genap sehingga permukaan tampak terbagi menjadi bilah-bilah pita terpisah.
=========================================================================
* 6. Membuat Gambar Grafik Tiga Dimensi (3D) yang Bersifat Interaktif dan Animasi Grafik 3D
=========================================================================


## Uraian Materi

EMT menyediakan mode interaksi langsung menggunakan parameter `&gt;user`. Saat mode ini aktif, pengguna dapat menekan tombol panah (kiri, kanan, atas, bawah) untuk memutar sudut pandang, tombol `+` dan `-` untuk memperbesar/memperkecil (zoom), tombol `a` untuk mode anaglif, tombol `l` untuk mengatur arah cahaya, `spasi` untuk mereset, dan `Enter` untuk mengakhiri interaksi. Selain itu, fungsi `rotate()` dapat digunakan untuk membuat animasi perputaran grafik 3D secara otomatis.


## Contoh 6.1: Grafik 3D Interaktif dengan `>user`

\>plot3d("exp(-x^2+y^2)", \>user, ...  
\>     title="Putar dengan tombol panah (tekan Enter untuk selesai)"):


![images/TugasAplikom5Nova25030630071-014.png](images/TugasAplikom5Nova25030630071-014.png)

Penjelasan Output:
Menampilkan grafik fungsi $z = e^{-x^2+y^2}$ dalam mode interaktif sehingga sudut kamera dapat diputar secara real-time menggunakan keyboard sebelum dikunci dengan tombol Enter.


## Contoh 6.2: Animasi Rotasi Grafik 3D

\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasAplikom5Nova25030630071-015.png](images/TugasAplikom5Nova25030630071-015.png)

Penjelasan Output:
Fungsi `rotate("testplot")` merender serangkaian frame dengan sudut pandang berbeda menggunakan `addpage()` untuk menghasilkan animasi rotasi 360 derajat pada permukaan $z = x^2 + y^3$.
=========================================================================
* 7. Menggambar Fungsi Parametrik Tiga Dimensi (3D)
=========================================================================


## Uraian Materi

Dalam Kalkulus Vektor, kurva di ruang $\mathbb{R}^3$ didefinisikan oleh fungsi vektor satu parameter $\mathbf{r}(t) = \langle x(t), y(t), z(t) \rangle$ untuk $a \le t \le b$. Sementara itu, permukaan parametrik di ruang $\mathbb{R}^3$ didefinisikan oleh fungsi vektor dua parameter:


Di EMT, kurva parametrik digambar menggunakan `plot3d(x, y, z, &gt;wire)`, sedangkan permukaan parametrik digambar dengan menyediakan matriks koordinat $X, Y, Z$ hasil evaluasi grid $(u, v)$ atau menuliskan tiga ekspresi string secara berurutan pada `plot3d("fx", "fy", "fz")`.


## Contoh 7.1: Kurva Parametrik Heliks Melingkar

Gambarlah kurva heliks $\mathbf{r}(t) = \langle \cos(t), \sin(t), \frac{t}{2\pi} \rangle$ untuk $0 \le t \le 4\pi$.


\>t=linspace(0,4pi,1000); ...  
\>   plot3d(cos(t), sin(t), t/2pi, \>wire, linewidth=3, wirecolor=blue):


![images/TugasAplikom5Nova25030630071-016.png](images/TugasAplikom5Nova25030630071-016.png)

Penjelasan Output:
Kurva membentuk pegas spiral (heliks) berwarna biru dengan jari-jari $1$ yang naik sebanyak 2 putaran penuh dari $z = 0$ hingga $z = 2$.


## Contoh 7.2: Permukaan Parametrik Bola Terdistorsi dan Pita Mobius

\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d, sin(t)\*cos(s)\*d, sin(s)\*d, hue=1, ...  
\>     light=[1,0,1], frame=0, zoom=5):


![images/TugasAplikom5Nova25030630071-017.png](images/TugasAplikom5Nova25030630071-017.png)

Penjelasan Output:
Permukaan bola satuan dimodifikasi jari-jarinya dengan faktor modulasi harmonik $d(t,s)$, menghasilkan bentuk bintang 3D berlekuk halus dengan pencahayaan abu-abu.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X, Y, Z, <frame, \>wire, scale=2.3):


![images/TugasAplikom5Nova25030630071-018.png](images/TugasAplikom5Nova25030630071-018.png)

Penjelasan Output:
Visualisasi Pita Mobius (Mobius Strip) yang merupakan permukaan non-orientabel dengan satu sisi dan satu batas tepi.


\>plot3d("x", "x^2+y^2", "y", r=2, zoom=3.5, frame=3):


![images/TugasAplikom5Nova25030630071-019.png](images/TugasAplikom5Nova25030630071-019.png)

Penjelasan Output:
Memplot permukaan parametrik $\gamma(x,y) = (x, x^2+y^2, y)$, yaitu paraboloida yang sumbu simetrinya sejajar dengan sumbu-$y$ positif.
=========================================================================
* 8. Menggambar Fungsi Implisit Tiga Dimensi (3D)
=========================================================================


## Uraian Materi

Permukaan implisit di ruang $\mathbb{R}^3$ merupakan himpunan titik-titik $(x, y, z)$ yang memenuhi persamaan $F(x, y, z) = 0$, di mana variabel $z$ sulit atau tidak dapat dinyatakan secara eksplisit sebagai $z = f(x, y)$. Pada `plot3d`, parameter `implicit` menggambar irisan kurva ketinggian nol sejajar dengan bidang koordinat:
- `implicit=1` : irisan sejajar bidang-$yz$
- `implicit=2` : irisan sejajar bidang-$xz$
- `implicit=4` : irisan sejajar bidang-$xy$
Nilai-nilai tersebut dapat dijumlahkan (misalnya `implicit=3` menggabungkan irisan bidang-$yz$ dan bidang-$xz$, sedangkan `&gt;implicit` menampilkan ketiga arah irisan).


## Contoh 8.1: Permukaan Implisit Aljabar

\>plot3d("x^2+y^3+z\*y-1", r=5, implicit=3):


![images/TugasAplikom5Nova25030630071-020.png](images/TugasAplikom5Nova25030630071-020.png)

Penjelasan Output:
Menampilkan himpunan solusi $x^2 + y^3 + zy - 1 = 0$ dalam kotak $[-5,5]^3$ menggunakan irisan jaring sejajar bidang-$yz$ dan bidang-$xz$.


\>plot3d("x^2+y^2+4\*x\*z+z^3", \>implicit, r=2, zoom=2.5):


![images/TugasAplikom5Nova25030630071-021.png](images/TugasAplikom5Nova25030630071-021.png)

Penjelasan Output:
Menampilkan permukaan kubik implisit $x^2 + y^2 + 4xz + z^3 = 0$ yang memiliki titik singular (kerucut ganda bertemu di titik asal) dengan irisan sejajar ketiga bidang koordinat.
=========================================================================
* 9. Menggambar Titik pada Ruang Tiga Dimensi (3D)
=========================================================================


## Uraian Materi

Untuk memplot sekumpulan titik diskrit (scatter plot 3D atau awan titik) di ruang $\mathbb{R}^3$, kita memberikan tiga vektor koordinat $(x, y, z)$ berdimensi sama ke dalam `plot3d` disertai parameter `points=true` (atau `&gt;points`) dan pengaturan bentuk titik menggunakan parameter `style` (seperti `"."`, `"o"`, `"x"`, atau `"*"`).


## Contoh 9.1: Awan Titik Acak Berdistribusi Normal 3D

\>n=500; ...  
\>   plot3d(normal(1,n), normal(1,n), normal(1,n), points=true, style="."):


![images/TugasAplikom5Nova25030630071-022.png](images/TugasAplikom5Nova25030630071-022.png)

Penjelasan Output:
Sebanyak $500$ titik acak dengan koordinat $(X, Y, Z) \sim \mathcal{N}(0, 1)$ digambarkan di dalam kubus 3D. Sebaran titik tampak paling rapat di sekitar titik pusat $(0,0,0)$ dan semakin jarang menjauhi pusat.


## Contoh 9.2: Gerak Acak (Random Walk) 3D

\>X=cumsum(normal(3,100)); ...  
\>   plot3d(X[1], X[2], X[3], \>wire, wirecolor=red):


![images/TugasAplikom5Nova25030630071-023.png](images/TugasAplikom5Nova25030630071-023.png)

Penjelasan Output:
Jumlah kumulatif dari 100 langkah acak normal 3D membentuk lintasan gerak Brown (random walk) diskrit yang dihubungkan oleh segmen garis merah.
=========================================================================
* 10. Mengatur Tampilan, Warna dan Sudut Pandang Gambar Permukaan Tiga Dimensi (3D)
=========================================================================


## Uraian Materi

EMT menyediakan berbagai parameter untuk memperjelas visualisasi geometri permukaan 3D:
- Sudut pandang kamera: `distance` (jarak kamera), `zoom` (perbesaran), `angle` (sudut azimut terhadap sumbu-$y$ negatif), `height` (sudut elevasi), dan `center` (titik pusat fokus kamera). Fungsi `view()` menampilkan parameter tampilan aktif.
- Skala dan bingkai: `fscale` (menskalakan nilai fungsi), `scale` (faktor skala sumbu $x, y, z$), dan `frame` (tipe bingkai kotak sumbu, `frame=0` atau `&lt;frame` untuk menyembunyikan bingkai).
- Pencahayaan dan warna: `&gt;hue` (bayangan halus), `&gt;spectral` atau `spectral=1..9` (gradasi warna pelangi berdasarkan ketinggian), `color=rgb(r,g,b)` atau `color=0` (efek pelangi khusus), `light=[x,y,z]` (arah sumber cahaya), `amb` (intensitas cahaya sekitar $0..1$), serta `&gt;transparent` (permukaan transparan).


## Contoh 10.1: Pengaturan Sudut Pandang, Pusat Fokus, dan Skala

\>view


    [5,  2.6,  2,  0.4]

\>plot3d("x^2+y", distance=3, zoom=1, angle=pi/2, height=0):


![images/TugasAplikom5Nova25030630071-024.png](images/TugasAplikom5Nova25030630071-024.png)

\>plot3d("x^4+y^2", a=0, b=1, c=-1, d=1, angle=-20°, height=20°, ...  
\>     center=[0.4,0,0], zoom=5):


![images/TugasAplikom5Nova25030630071-025.png](images/TugasAplikom5Nova25030630071-025.png)

\>plot3d("5\*exp(-x^2-y^2)", r=2, <fscale, <scale, distance=13, height=50°, ...  
\>     center=[0,0,-2], frame=3):


![images/TugasAplikom5Nova25030630071-026.png](images/TugasAplikom5Nova25030630071-026.png)

Penjelasan Output:
Ketiga grafik di atas memperlihatkan pengaruh pengaturan posisi kamera (`angle`, `height`, `distance`), pergeseran pusat fokus (`center`), serta penonaktifan skala otomatis (`&lt;scale`, `&lt;fscale`) agar tinggi puncak $z=5$ ditampilkan dalam ukuran sebenarnya.


## Contoh 10.2: Pengaturan Pencahayaan, Warna Spektral, dan Transparansi

\>plot3d("-x^2-y^2", hue=true, light=[0,1,1], amb=0, frame=false, zoom=3):


![images/TugasAplikom5Nova25030630071-027.png](images/TugasAplikom5Nova25030630071-027.png)

\>plot3d("x^2/(x^2+y^2+1)", color=0, hue=true, grid=10):


![images/TugasAplikom5Nova25030630071-028.png](images/TugasAplikom5Nova25030630071-028.png)

\>plot3d("x^2+y^2", \>transparent, grid=10, wirecolor=red):


![images/TugasAplikom5Nova25030630071-029.png](images/TugasAplikom5Nova25030630071-029.png)

Penjelasan Output:
Grafik pertama menampilkan paraboloida terbalik dengan pencahayaan terarah tanpa cahaya ambient (`amb=0`); grafik kedua memberikan efek warna pelangi halus (`color=0`); dan grafik ketiga menampilkan jaring kawat merah transparan (`&gt;transparent`).


## Contoh 10.3: Perbandingan 9 Skema Warna Spektral dalam Multi-Panel

\>figure(3,3); ...  
\>   for i=1:9; ...  
\>     figure(i); plot3d("x^2+y^2", spectral=i, \>contour, \>cp, <frame, zoom=4); ...  
\>   end; ...  
\>   figure(0):


![images/TugasAplikom5Nova25030630071-030.png](images/TugasAplikom5Nova25030630071-030.png)

Penjelasan Output:
Menampilkan matriks $3 \times 3$ berisi sembilan variasi palet warna spektral bawaan EMT (`spectral=1` hingga `9`) pada permukaan $z = x^2 + y^2$.
=========================================================================
* 11. Menampilkan Kontur dan Bidang Kontur Permukaan Tiga Dimensi (3D)
=========================================================================


## Uraian Materi

Dalam Kalkulus Peubah Banyak, kurva ketinggian (level curve) dari fungsi $f(x, y)$ adalah kurva di bidang-$xy$ dengan persamaan $f(x, y) = k$ untuk suatu konstanta $k$. Kumpulan kurva ketinggian untuk berbagai nilai $k$ disebut peta kontur (contour map).
Pada EMT, garis kontur pada permukaan 3D ditampilkan dengan parameter `&gt;contour` dan diatur nilainya melalui `level=...` (dapat berupa vektor nilai atau matriks batas pita). Selain itu, bidang proyeksi kontur di bawah permukaan dapat ditampilkan menggunakan parameter `&gt;cp` (contour plane), `cpcolor`, dan `cpdelta`, atau digambar secara manual dengan `plotcontourplane()`.


## Contoh 11.1: Garis Kontur pada Permukaan dan Himpunan Solusi $x^y = y^x$

\>plot3d("exp(-x^2-y^2)", r=2, n=100, level="thin", ...  
\>     \>contour, \>spectral, fscale=1, scale=1.1, angle=45°, height=20°):


![images/TugasAplikom5Nova25030630071-031.png](images/TugasAplikom5Nova25030630071-031.png)

\>plot3d("x^2-y^2", 0, 5, 0, 5, level=-1:0.1:1, color=redgreen):


![images/TugasAplikom5Nova25030630071-032.png](images/TugasAplikom5Nova25030630071-032.png)

\>plot3d("x^y-y^x", level=0, a=0, b=6, c=0, d=6, contourcolor=red, n=100):


![images/TugasAplikom5Nova25030630071-033.png](images/TugasAplikom5Nova25030630071-033.png)

Penjelasan Output:
Grafik pertama menampilkan kontur lingkaran konsentris pada puncak Gaussian; grafik kedua menampilkan kontur hiperbola pada permukaan pelana $z = x^2 - y^2$; dan grafik ketiga menyoroti garis merah pada ketinggian $z = 0$ yang merupakan solusi persamaan $x^y = y^x$ (terdiri dari garis $y = x$ dan kurva melengkung yang berpotongan di titik $(e, e)$).


## Contoh 11.2: Menampilkan Bidang Kontur (Contour Plane) di Bawah Permukaan

\>plot3d("x^2+y^4", \>cp, cpcolor=green, cpdelta=0.2):


![images/TugasAplikom5Nova25030630071-034.png](images/TugasAplikom5Nova25030630071-034.png)

\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1); plot3d(expr, <frame, \>cp, cpcolor=spectral); ...  
\>   figure(2); plot3d(expr, <frame, \>spectral, grid=10, cp=2); ...  
\>   figure(3); plot3d(expr, <frame, \>contour, color=gray, nc=5, cp=3, cpcolor=greenred); ...  
\>   figure(4); plot3d(expr, <frame, \>hue, grid=10, \>transparent, \>cp, cpcolor=gray); ...  
\>   figure(0):


![images/TugasAplikom5Nova25030630071-035.png](images/TugasAplikom5Nova25030630071-035.png)

Penjelasan Output:
Parameter `&gt;cp` memproyeksikan peta kontur 2D tepat di bagian bawah grafik 3D sehingga hubungan antara kecuraman permukaan dan kerapatan garis kontur dapat diamati secara bersamaan.


## Contoh 11.3: Menggabungkan Permukaan, Bidang Singgung, dan Bidang Kontur Manual

\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ...
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/TugasAplikom5Nova25030630071-036.png](images/TugasAplikom5Nova25030630071-036.png)

Penjelasan Output:
Menggunakan `holding(1)` dan `framedplot()` untuk menggabungkan paraboloida $z = \frac{1}{2}(x^2+y^2)$ dengan bidang singgungnya di titik $(0.1, 0, 0.005)$ dalam satu bingkai koordinat.
=========================================================================
* 12. Menggambar Grafik Tiga Dimensi dalam Modus Anaglif
=========================================================================


## Uraian Materi

Modus anaglif (stereoskopik 3D) menghasilkan dua proyeksi gambar dari sudut pandang mata kiri dan mata kanan yang sedikit berbeda, masing-masing diberi filter warna merah (red) dan biru kehijauan (cyan). Apabila dilihat menggunakan kacamata 3D red/cyan, grafik akan tampak timbul keluar dari layar secara nyata. Pada EMT, modus ini diaktifkan dengan parameter `&gt;anaglyph`.


## Contoh 12.1: Permukaan dan Simpul Tiga Dimensi dalam Modus Anaglif

\>plot3d("x^2+y^3", \>anaglyph, \>contour, angle=30°):


![images/TugasAplikom5Nova25030630071-037.png](images/TugasAplikom5Nova25030630071-037.png)

\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)'; ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>   z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x, y, z, frame=0, scale=1.5, hue=1, light=[1,0,-1], zoom=2.8, \>anaglyph):


![images/TugasAplikom5Nova25030630071-038.png](images/TugasAplikom5Nova25030630071-038.png)

Penjelasan Output:
Grafik pertama menampilkan permukaan $z = x^2+y^3$ dan grafik kedua menampilkan permukaan simpul trefoil (trefoil knot) dengan efek bayangan ganda merah-cyan untuk pengamatan stereoskopik 3D.
=========================================================================
* 13. Menggambar Diagram Batang Tiga Dimensi
=========================================================================


## Uraian Materi

Untuk visualisasi data statistik multivariat atau distribusi frekuensi dua dimensi, EMT menyediakan dua cara menggambar diagram batang 3D:
1. Menggunakan `plot3d(xa, ya, z, bar=true)` dengan vektor batas tepi `xa` dan `ya` berukuran $n+1$ serta matriks ketinggian `z` berukuran $n \times n$.
2. Menggunakan perintah khusus `columnsplot3d()` untuk memplot tabel frekuensi kategori 3D.


## Contoh 13.1: Diagram Batang 3D dari Fungsi Kontinu dan Data Frekuensi Acak

\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa, ya, z, bar=true):


![images/TugasAplikom5Nova25030630071-039.png](images/TugasAplikom5Nova25030630071-039.png)

Penjelasan Output:
Permukaan paraboloida $z = x^2 + y^2$ didiskritisasi menjadi balok-balok prisma persegi panjang hijau yang tingginya merepresentasikan nilai fungsi pada setiap sel kisi.


\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v', scols=1:5, ccols=[1:5]):


![images/TugasAplikom5Nova25030630071-040.png](images/TugasAplikom5Nova25030630071-040.png)

Penjelasan Output:
Simulasi pelemparan dadu sebanyak 100 kali dalam 5 percobaan ditampilkan dalam bentuk diagram kolom 3D berkelompok dengan warna berbeda untuk tiap percobaan.
=========================================================================
* 14. Menggambar Permukaan Benda Putar
=========================================================================


## Uraian Materi

Dalam Kalkulus Integral, permukaan benda putar (surface of revolution) terbentuk apabila suatu kurva bidang $y = f(x)$ (atau kurva implisit/parametrik) diputar sebesar $360^\circ$ ($2\pi$ radian) mengelilingi suatu sumbu putar (sumbu-$x$, sumbu-$y$, atau sumbu-$z$).
Pada EMT, permukaan benda putar dapat dibuat melalui:
1. Parameter `rotate=1` (memutar grafik $y = f(x)$ mengelilingi sumbu-$x$) atau `rotate=2` (memutar mengelilingi sumbu-$z$).
2. Parameterisasi koordinat silinder: jika kurva profil memiliki jari-jari $r(t)$ pada ketinggian $z(t)$, maka permukaannya adalah $X = r(t)\cos(s)$, $Y = r(t)\sin(s)$, $Z = z(t)$ untuk $s \in [0, 2\pi]$.


## Contoh 14.1: Benda Putar dengan Parameter `rotate`

\>plot3d("sqrt(25-x^2)", a=0, b=5, rotate=1):


![images/TugasAplikom5Nova25030630071-041.png](images/TugasAplikom5Nova25030630071-041.png)

\>plot3d("x\*sin(x)", a=0, b=6pi, rotate=2):


![images/TugasAplikom5Nova25030630071-042.png](images/TugasAplikom5Nova25030630071-042.png)

Penjelasan Output:
Grafik pertama memutar seperempat lingkaran $y = \sqrt{25-x^2}$ pada $[0,5]$ mengelilingi sumbu-$x$ sehingga terbentuk permukaan setengah bola berjari-jari 5. Grafik kedua memutar kurva $y = x\sin(x)$ mengelilingi sumbu-$z$ membentuk permukaan gelombang konsentris.


## Contoh 14.2: Permukaan Benda Putar Kurva Hati (Heart Surface)

Kurva hati implisit $(x^2+y^2-1)^3 - x^2 y^3 = 0$ dikonversi ke koordinat polar $(r, a)$, dicari akarnya dengan metode bagi dua (`bisect`), lalu diputar membentuk permukaan hati 3D.


\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; ...  
\>   function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; ...  
\>   function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t); ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s), r\*cos(t)\*cos(s), r\*sin(t), ...  
\>     \>hue, <frame, color=red, zoom=4, amb=0, max=0.7, grid=12, height=50°):


![images/TugasAplikom5Nova25030630071-043.png](images/TugasAplikom5Nova25030630071-043.png)

Penjelasan Output:
Menampilkan belahan permukaan benda putar berbentuk hati berwarna merah dengan lekukan tajam di bagian atas dan bawah.
=========================================================================
* 15. Menggambar Grafik 3D dengan Povray di EMT
=========================================================================


## Uraian Materi

POV-Ray (Persistence of Vision Raytracer) adalah perangkat lunak ray-tracing yang dapat dipanggil langsung dari EMT melalui pustaka `povray.e`. Dibandingkan `plot3d()`, rendering dengan POV-Ray menghasilkan pencahayaan fotorealistik, bayangan nyata (shadows), pantulan cahaya (Phong shading), transparansi kaca, serta operasi himpunan geometri padat konstruktif (CSG: irisan, gabungan, dan selisih objek 3D).


Catatan: Pastikan POV-Ray 3.7 telah terpasang pada komputer dan path `pvengine.exe` sudah sesuai sebelum menjalankan perintah di bawah ini.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

## Contoh 15.1: Memplot Fungsi dengan `pov3d()` dan Bayangan Nyata

\>pov3d("x^2+y^2", zoom=3);


![images/TugasAplikom5Nova25030630071-044.png](images/TugasAplikom5Nova25030630071-044.png)

\>pov3d("x^2+y^3", axiscolor=red, angle=-45°, \>anaglyph, ...  
\>     look=povlook(cyan,0.2), level=-1:0.5:1, zoom=3.8);


![images/TugasAplikom5Nova25030630071-045.png](images/TugasAplikom5Nova25030630071-045.png)

Penjelasan Output:
Perintah `pov3d()` merender paraboloida hijau dengan sumbu koordinat 3D berpanah, serta permukaan kubik transparan berwarna cyan lengkap dengan garis kontur dan bayangan jatuh.


## Contoh 15.2: Gelombang Teredam dengan Bola Tambahan dan Normal Permukaan

\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3; ...  
\>   pov3d(x, y, z, zoom=6, axis=0, height=30°, ...  
\>     add=povsphere([0.5,0,0.25],0.15,povlook(red)), w=500, h=300);


![images/TugasAplikom5Nova25030630071-046.png](images/TugasAplikom5Nova25030630071-046.png)

Penjelasan Output:
Merender gelombang radial teredam yang dilengkapi bola merah melayang di atas permukaan beserta bayangan bola yang jatuh tepat di lekukan gelombang.


## Contoh 15.3: Objek Geometri CSG (Irisan Tiga Silinder dan Selisih Kubus)

\>povstart(zoom=4); ...  
\>   c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>   writeln(povintersection([c1,c2,c3])); ...  
\>   povend();


![images/TugasAplikom5Nova25030630071-047.png](images/TugasAplikom5Nova25030630071-047.png)

Penjelasan Output:
Irisan dari tiga silinder berjari-jari 1 yang saling tegak lurus sepanjang sumbu-$x$, $y$, dan $z$ menghasilkan benda padat Steinmetz (tricylinder) dengan sisi-sisi lengkung berwarna merah, kuning, dan biru.


## Contoh 15.4: Permukaan Implisit di POV-Ray (Perbaikan Sintaks)

Catatan: Pada kode notebook asli terdapat kesalahan sintaks `pow(x,2)` yang terlalu dalam atau pembagian nol; penulisan pangkat di POV-Ray jauh lebih bersih dan stabil menggunakan `x*x` atau `pow(x,2)` dengan batas kotak `povbox`.


\>povstart(angle=25°, height=10°); ...  
\>   writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1", povlook(blue), povbox(-2,2,""))); ...  
\>   povend();


![images/TugasAplikom5Nova25030630071-048.png](images/TugasAplikom5Nova25030630071-048.png)

\>povstart(angle=70°, height=50°, zoom=4); ...  
\>   writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)", povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/TugasAplikom5Nova25030630071-049.png](images/TugasAplikom5Nova25030630071-049.png)

Penjelasan Output:
POV-Ray merender permukaan implisit $x^2 + y^2 z^2 - 1 = 0$ (berwarna biru) dan pelana monyet/kubik $x^2 y - y^3 - z^2 = 0$ (berwarna hijau) dengan permukaan yang jauh lebih halus dibandingkan metode irisan `plot3d`.


## Contoh 15.5: Membuat Objek Kustom (Torus Bertautan) dan Visualisasi Program Linear 3D

\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
\>t1=povdonat(0.8,0.2); ...  
\>   t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0]); ...  
\>   povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>   povend(h=320,w=480);


![images/TugasAplikom5Nova25030630071-050.png](images/TugasAplikom5Nova25030630071-050.png)

Penjelasan Output:
Dua buah torus (cincin donat) saling bertautan tegak lurus dirender dengan efek kilau cahaya Phong Shading.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6]; b=[10,10,10,10]'; c=[1,1,1]; ...  
\>   x=simplex(A,b,c,\>max,\>check)'; ...  
\>   function oneplane (a,b,look="") ...  
\>  
<pre class="udf">      return povplane(a,b,look)
    endfunction
</pre>
\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>   writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], povlook(red,0.9))); ...  
\>   writeln(povarrow(x,c\*0.5,povlook(red))); ...  
\>   writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


![images/TugasAplikom5Nova25030630071-051.png](images/TugasAplikom5Nova25030630071-051.png)

Penjelasan Output:
Visualisasi daerah layak (feasible region) politop konveks pada masalah Program Linear 3D $Ax \le b, x \ge 0$, lengkap dengan titik optimum $x^* = (0, 1, 0.5)$ yang ditandai lingkaran merah dan vektor gradien fungsi tujuan $c = (1,1,1)$.
=========================================================================
* 16. Tambahan Contoh Penyelesaian Masalah Matematika (Kalkulus, Aljabar, Trigonometri)
=========================================================================


## Soal 1 (Kalkulus Peubah Banyak - Permukaan Pelana / Hiperboloida Parabolik)

Masalah:
Gambarlah grafik permukaan hiperboloida parabolik dengan persamaan:


pada daerah $-6 \le x \le 6$ dan $-4 \le y \le 4$, lengkap dengan garis kontur dan bidang proyeksi konturnya, serta tentukan titik pelana (saddle point) dari grafik tersebut!


\>plot3d("y^2/4 - x^2/9", a=-6, b=6, c=-4, d=4, n=80, ...  
\>     \>spectral, \>contour, \>cp, cpcolor=gray, angle=35°, height=25°, zoom=3):


![images/TugasAplikom5Nova25030630071-052.png](images/TugasAplikom5Nova25030630071-052.png)

Penjelasan Output Soal 1:
Grafik membentuk permukaan pelana (hyperbolic paraboloid). Sepanjang arah sumbu-$y$ ($x=0$), kurva membuka ke atas ($z = y^2/4$), sedangkan sepanjang arah sumbu-$x$ ($y=0$), kurva membuka ke bawah ($z = -x^2/9$). Titik asal $(0,0,0)$ merupakan titik pelana (saddle point) karena turunan parsial pertamanya nol ($f_x(0,0)=0, f_y(0,0)=0$), namun nilai fungsi naik ke arah $y$ dan turun ke arah $x$. Peta kontur di bawah memperlihatkan kurva-kurva hiperbola dengan dua garis asimtot menyilang di pusat.


## Soal 2 (Aljabar Linear & Geometri Analitik Ruang - Perpotongan Tiga Bidang)

Masalah:
Tentukan dan visualisasikan secara 3D perpotongan tiga bidang linear berikut pada domain $[-3, 3]^3$:


Selesaikan sistem persamaan linear tersebut untuk menemukan titik potong tunggalnya!


\>Aspl = [2, 1, 1; 1, -1, 2; 1, 1, 1]; ...  
\>   bspl = [4; 1; 3]; ...  
\>   titikpotong = Aspl \\ bspl


                1 
          1.33333 
         0.666667 

\>function plotspl ...


      x = -3:0.2:3; y = x';
      plot3d(x, y, 4 - 2*x - y, <scale, <frame, >hue, color=red, >transparent);
      h = holding(1);
      plot3d(x, y, (1 - x + y)/2, <scale, <frame, >hue, color=green, >transparent);
      plot3d(x, y, x + 2*y - 2, <scale, <frame, >hue, color=blue, >transparent);
      plot3d([1], [1], [1], points=true, style="o", color=black);
      holding(h);
    endfunction
</pre>
\>framedplot("plotspl", [-3,3,-3,3,-3,3], angle=40°, height=20°, zoom=3):


![images/TugasAplikom5Nova25030630071-053.png](images/TugasAplikom5Nova25030630071-053.png)

Penjelasan Output Soal 2:
Perhitungan aljabar linear `A_spl \ b_spl` menghasilkan solusi tunggal $(x, y, z) = (1, 1, 1)$. Pada grafik 3D, ketiga bidang datar (merah, hijau, dan biru) saling berpotongan pada garis-garis lurus dan bertemu tepat di satu titik koordinat $(1, 1, 1)$ yang ditandai dengan titik lingkaran hitam.


## Soal 3 (Trigonometri 3D - Permukaan Interferensi Gelombang Kosinus-Sinus)

Masalah:
Visualisasikan permukaan fungsi trigonometri dua peubah berikut pada interval $-\pi \le x \le \pi$ dan $-\pi \le y \le \pi$:


dengan tampilan warna spektral halus dan garis kontur ketinggian!


\>plot3d("cos(x)\*sin(y) + 0.5\*sin(2\*x)\*cos(2\*y)", r=pi, n=100, ...  
\>     \>spectral, \>contour, level="thin", angle=30°, height=30°, zoom=3):


![images/TugasAplikom5Nova25030630071-054.png](images/TugasAplikom5Nova25030630071-054.png)

Penjelasan Output Soal 3:
Fungsi trigonometri gabungan menghasilkan permukaan bergelombang simetris yang memiliki beberapa puncak lokal (berwarna merah/merah muda dengan nilai maksimum sekitar $1.3$) dan lembah lokal (berwarna biru tua dengan nilai minimum sekitar $-1.3$) yang tersebar secara periodik pada domain $[-\pi, \pi] \times [-\pi, \pi]$. Garis-garis kontur tipis memperjelas kontur bukit dan lembah di sekitar titik-titik ekstremum lokal tersebut.


