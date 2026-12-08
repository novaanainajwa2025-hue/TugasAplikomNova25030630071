# LAPORAN PRAKTIKUM KOMPUTER APLIKASI MATEMATIKA: KALKULUS DENGAN EULER MATH TOOLBOX (EMT) DAN MAXIMA
Judul Kegiatan : Penyelesaian Masalah Kalkulus (Fungsi, Limit, Turunan, Integral, Barisan &amp; Deret, dan Fungsi Multivariabel)
Nama           : Nova Anainajwa
NIM            : 25030630071
Kelas          : Matematika E 2025
Program Studi  : Matematika — FMIPA Universitas Negeri Yogyakarta (UNY)


Pengantar:
Pada kegiatan belajar pekan 9-10 ini, perangkat lunak Euler Math Toolbox (EMT) bersama sistem aljabar komputer Maxima
digunakan untuk menyelesaikan berbagai permasalahan Kalkulus, baik secara numerik (hampiran desimal) maupun
secara simbolik/analitik (eksak). Topik yang dibahas meliputi:
1. Fungsi (aljabar, trigonometri, eksponensial, logaritma, dan komposisi fungsi)
2. Limit Fungsi (limit kiri, limit kanan, limit di titik, limit tak hingga, dan visualisasi)
3. Turunan Fungsi (definisi limit, turunan simbolik &amp; numerik, kurva turunan, dan titik ekstrem)
4. Integral Tak Tentu (antiderivatif dan rumus-rumus dasar integrasi)
5. Integral Tentu dan Aplikasinya (luas daerah antar kurva, volume benda putar, panjang kurva, dan kurvatur)
6. Barisan dan Deret (iterasi, rekursi, kekonvergenan, deret berhingga &amp; tak hingga, serta deret Taylor)
7. Fungsi Multivariabel (permukaan 3D, turunan parsial, dan integral lipat dua)
==============================================================================


## BAB I: FUNGSI DAN MENDEFINISIKAN FUNGSI PADA EMT

==============================================================================


*** 1.1 Uraian Teori Fungsi
Fungsi f dari himpunan A (daerah asal/domain) ke himpunan B (daerah kawan/kodomain) adalah aturan yang memasangkan
setiap anggota x di A dengan tepat satu anggota y = f(x) di B. Jenis fungsi yang dikaji mencakup fungsi aljabar
(polinomial, rasional, akar), fungsi trigonometri, fungsi eksponensial, fungsi logaritma, fungsi sepotong-sepotong
(piecewise), serta komposisi fungsi (f o g)(x) = f(g(x)).


*** 1.2 Cara Mendefinisikan Fungsi di EMT
Terdapat empat cara utama mendefinisikan fungsi pada EMT:
- nama_fungsi := rumus_fungsi (mendefinisikan fungsi numerik),
- nama_fungsi &amp;= rumus_fungsi (mendefinisikan fungsi simbolik yang tetap dapat dihitung secara numerik),
- nama_fungsi &amp;&amp;= rumus_fungsi (mendefinisikan fungsi simbolik murni),
- Blok program function ... endfunction (untuk fungsi bersyarat atau fungsi dengan atribut 'map').


\>function f(x) := 2\*x^2+exp(sin(x)) // definisi fungsi numerik f(x)

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

Penjelasan Output:
Perintah di atas menghitung nilai fungsi numerik f(x) = 2x^2 + exp(sin(x)) di tiga titik:
f(0) = 1, f(1) = 4,31977682472, dan f(pi) = 20,7392088022.


\>aspect(1.5); plot2d("2\*x^2+exp(sin(x))", -2, 2):


![images/TugasAplikom6Nova25030630071-001.png](images/TugasAplikom6Nova25030630071-001.png)

Penjelasan Output:
Grafik kurva f(x) pada selang [-2, 2] berbentuk menyerupai parabola terbuka ke atas dengan sedikit lengkungan
akibat suku eksponensial-trigonometri exp(sin(x)).


\>function g(x) := sqrt(x^2-3\*x)/(x+1) // definisi fungsi rasional-akar g(x)

\>g(3), g(0)


    0
    0

Penjelasan Output:
Pada x = 3 dan x = 0, bentuk di dalam akar (x^2 - 3x) bernilai nol sedangkan penyebut tidak nol, sehingga g(3) = 0 dan g(0) = 0.


\>f(g(5)) // komposisi fungsi f(g(5))


    2.20920171961

\>g(f(5)) // komposisi fungsi g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // mendefinisikan komposisi fungsi h(x) = (f o g)(x)

\>h(5) // hasilnya sama dengan f(g(5))


    2.20920171961

Penjelasan Output:
Hasil f(g(5)) = 2,2092 berbeda dengan g(f(5)) = 0,9509, yang menunjukkan bahwa komposisi fungsi tidak bersifat komutatif.


\>f(0:10) // menghitung nilai f(x) untuk input vektor x = 0, 1, ..., 10


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

Penjelasan Output:
Fungsi numerik inline menerima input vektor 0:10 dan langsung mengembalikan baris berisi 11 nilai hasil evaluasi.
*** 1.3 Fungsi Sepotong-sepotong (Piecewise)


\>function map fpiece(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>fpiece(-2), fpiece(2), fpiece(-4:4)


    4
    8
    [16,  9,  4,  1,  0,  1,  8,  27,  64]

\>aspect(1.5); plot2d("fpiece(x)", -4, 4):


![images/TugasAplikom6Nova25030630071-002.png](images/TugasAplikom6Nova25030630071-002.png)

Penjelasan Output:
Kata kunci 'map' membuat fungsi program dapat memproses vektor sekaligus. Kurva mengikuti parabola x^2 di kiri sumbu-y
dan kurva kubik x^3 di kanan sumbu-y.
*** 1.4 Fungsi Simbolik dan Komposisinya


\>function fs(x) &= 2\*E^x


    
                                        x
                                     2 E
    

\>function gs(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function hs(x) &= fs(gs(x))


    
                                     3 x + 1
                                  2 E
    

\>$hs(x)


$$2\,e^{3\,x+1}$$
Penjelasan Output:
Maxima menyusun bentuk simbolik komposisi h(x) = 2*e^(3x+1) secara eksak.
*** 1.5 Latihan Bab I: Fungsi, Komposisi, dan Fungsi Dua Variabel


\>function u1(x) := x^3 - 4\*x + 1;        // fungsi polinomial

\>function u2(x) := sin(2\*x) + 0.5\*cos(x); // fungsi trigonometri

\>function u3(x) := exp(-0.4\*x);           // fungsi eksponensial

\>function u4(x) := log(x+2);              // fungsi logaritma

\>function u5(x) := u1(u2(x));             // komposisi fungsi (u1 o u2)(x)

\>u1(-1:2), u2(0:0.5:2), u3(0:3), u4([-1,0,2,7]), u5([0, 0.5, 1])


    [4,  1,  -2,  1]
    [0.5,  1.28026,  1.17945,  0.176489,  -0.964876]
    [1,  0.67032,  0.449329,  0.301194]
    [0,  0.693147,  1.38629,  2.19722]
    [-0.875,  -2.02261,  -2.07706]

\>plot2d(["u1(x)", "u2(x)", "u3(x)", "u4(x)"], -1, 3, color=[blue, green, red, orange]):


![images/TugasAplikom6Nova25030630071-004.png](images/TugasAplikom6Nova25030630071-004.png)

Penjelasan Output:
Kelima jenis fungsi telah didefinisikan, dihitung nilainya pada skalar maupun vektor, serta digambar pada satu bidang koordinat.
Fungsi Dua Variabel:


\>function f2v(x,y) := sin(x)\*cos(y) + 0.1\*(x^2+y^2);

\>f2v(0,0), f2v(pi/2, 0), f2v(1, -1)


    0
    1.24674011003
    0.654648713413

\>plot3d("sin(x)\*cos(y) + 0.1\*(x^2+y^2)", -3, 3, -3, 3, \>hue, \>grid):


![images/TugasAplikom6Nova25030630071-005.png](images/TugasAplikom6Nova25030630071-005.png)

Penjelasan Output:
Permukaan 3D menampilkan gelombang sinusoidal yang melengkung naik di sekeliling tepi akibat suku kuadratik 0,1(x^2 + y^2).
==============================================================================


## BAB II: LIMIT FUNGSI

==============================================================================


*** 2.1 Uraian Teori Limit Fungsi
Limit f(x) untuk x mendekati c sama dengan L (ditulis \lim_{x \to c} f(x) = L) apabila nilai f(x) dapat dibuat
sedekat mungkin ke L dengan mengambil x cukup dekat ke c (x != c). Limit dua sisi ada jika dan hanya jika
limit kiri (x -&gt; c^-) dan limit kanan (x -&gt; c^+) sama. Di EMT, fungsi Maxima 'limit' mendukung opsi 'plus', 'minus',
'inf', dan 'minf'.
*** 2.2 Contoh Perhitungan Limit dan Visualisasinya


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1$$
\>$showev('limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3))


$$\lim_{x\rightarrow 3}{\frac{x^3-13\,x^2+51\,x-63}{x^3-4\,x^2-3\,x+
 18}}=-\frac{4}{5}$$
 \>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasAplikom6Nova25030630071-008.png](images/TugasAplikom6Nova25030630071-008.png)

Penjelasan Output:
Meski fungsi memiliki lubang diskontinuitas di x = 3 (ditandai lingkaran kosong), nilai limitnya ada dan bernilai -4/5.


\>$showev('limit(2\*x\*sin(x)/(1-cos(x)),x,0))


$$2\,\left(\lim_{x\rightarrow 0}{\frac{x\,\sin x}{1-\cos x}}\right)=4$$
\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/TugasAplikom6Nova25030630071-010.png](images/TugasAplikom6Nova25030630071-010.png)

\>$showev('limit(cot(7\*h)/cot(5\*h),h,0))


$$\lim_{h\rightarrow 0}{\frac{\cot \left(7\,h\right)}{\cot \left(5\,h
 \right)}}=\frac{5}{7}$$
 \>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/TugasAplikom6Nova25030630071-012.png](images/TugasAplikom6Nova25030630071-012.png)

Penjelasan Output:
Kedua limit trigonometri tersebut masing-masing menghasilkan nilai eksak 4 (di x -&gt; 0) dan 5/7 (di h -&gt; 0).


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$
\>$showev('limit(abs(x-1)/(x-1),x,1,plus))


$$\lim_{x\downarrow 1}{\frac{\left| x-1\right| }{x-1}}=1$$
Penjelasan Output:
Limit kiri di x = 1 adalah -1 sedangkan limit kanan adalah 1, sehingga limit dua sisi di x = 1 tidak ada.


\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$
\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/TugasAplikom6Nova25030630071-016.png](images/TugasAplikom6Nova25030630071-016.png)

\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$
\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$
\>plot2d("sin(1/x)",-0.5,0.5):


![images/TugasAplikom6Nova25030630071-019.png](images/TugasAplikom6Nova25030630071-019.png)

Penjelasan Output:
Limit sin(x)/x saat x -&gt; 0 adalah 1. Sementara itu, sin(1/x) berosilasi tak hingga kali di dekat x = 0 ('ind'),
tetapi mendekati 0 saat x -&gt; infinity.
*** 2.3 Latihan Bab II: Limit pada Berbagai Jenis Fungsi


\>$showev('limit((x^2-4)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{x^2-4}{x-2}}=4$$
\>$showev('limit((x^2-4)/(x-2),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{x^2-4}{x-2}}=\infty $$
\>plot2d("(x^2-4)/(x-2)",-2,6); plot2d(2,4,\>points,style="ow",\>add):


![images/TugasAplikom6Nova25030630071-022.png](images/TugasAplikom6Nova25030630071-022.png)

\>$showev('limit(exp(-x),x,inf))


$$\lim_{x\rightarrow \infty }{e^ {- x }}=0$$
\>$showev('limit(exp(-x),x,minf))


$$\lim_{x\rightarrow  -\infty }{e^ {- x }}=\infty $$
\>plot2d("exp(-x)",-2,5):


![images/TugasAplikom6Nova25030630071-025.png](images/TugasAplikom6Nova25030630071-025.png)

\>$showev('limit(log(x),x,0,plus))


$$\lim_{x\downarrow 0}{\log x}= -\infty $$
\>$showev('limit(log(x),x,inf))


$$\lim_{x\rightarrow \infty }{\log x}=\infty $$
\>plot2d("log(x)",0.01,6):


![images/TugasAplikom6Nova25030630071-028.png](images/TugasAplikom6Nova25030630071-028.png)

\>$showev('limit((1-cos(3\*x))/x^2,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos \left(3\,x\right)}{x^2}}=\frac{9
 }{2}$$
 \>plot2d("(1-cos(3\*x))/x^2",-2,2); plot2d(0,9/2,\>points,style="ow",\>add):


![images/TugasAplikom6Nova25030630071-030.png](images/TugasAplikom6Nova25030630071-030.png)

\>$showev('limit((3\*x^2+5\*x-1)/(2\*x^2-x+7),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{3\,x^2+5\,x-1}{2\,x^2-x+7}}=
 \frac{3}{2}$$\>plot2d("(3\*x^2+5\*x-1)/(2\*x^2-x+7)",-10,10):


![images/TugasAplikom6Nova25030630071-032.png](images/TugasAplikom6Nova25030630071-032.png)

Penjelasan Output:
Nilai limit pada fungsi rasional, eksponensial, logaritma, trigonometri, dan rasional di tak hingga seluruhnya
terkonfirmasi oleh perilaku kurva pada grafik masing-masing.
==============================================================================


## BAB III: TURUNAN FUNGSI

==============================================================================


*** 3.1 Uraian Teori Turunan Fungsi
Turunan fungsi f di titik x didefinisikan melalui limit hasil bagi selisih:


Secara geometris, f'(x) menyatakan kemiringan (gradien) garis singgung kurva y = f(x) di titik (x, f(x)).
*** 3.2 Penurunan Rumus Turunan Menggunakan Definisi Limit


\>$showev('limit(((x+h)^2-x^2)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x$$
\>p &= expand((x+h)^2-x^2)|simplify; $p


$$2\,h\,x+h^2$$
\>q &= ratsimp(p/h); $q


$$2\,x+h$$
\>$limit(q,h,0)


$$2\,x$$
Penjelasan Output:
Penjabaran (x+h)^2 - x^2 = 2xh + h^2 dibagi h menghasilkan 2x + h, yang limitnya saat h -&gt; 0 adalah 2x.


\>$showev('limit(((x+h)^n-x^n)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n
 -1}$$
 Penjelasan Output:
Dengan teorema binomial, suku pertama ekspansi (x+h)^n saling menghilangkan dengan -x^n, menyisakan n*x^(n-1)*h + O(h^2),
sehingga setelah dibagi h dan dilimitkan h -&gt; 0 diperoleh n*x^(n-1).


\>$showev('limit((sin(x+h)-sin(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos x$$
 \>$showev('limit((log(x+h)-log(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=
 \frac{1}{x}$$
 \>$showev('limit((1/(x+h)-1/x)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1
 }{x^2}$$
 \>$showev('limit(factor((E^(x+h)-E^x)/h),h,0))


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$
\>function fxx(x) &= x^x


    
                                       x
                                      x
    

\>&assume(x\>0); $showev('limit((fxx(x+h)-fxx(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}
 \,\left(\log x+1\right)$$\>&forget(x\>0)


    
                                   [x &gt; 0]
    

Penjelasan Output:
Maxima mengevaluasi turunan sin(x) -&gt; cos(x), log(x) -&gt; 1/x, 1/x -&gt; -1/x^2, e^x -&gt; e^x (dengan pemfaktoran),
serta x^x -&gt; x^x (log(x) + 1) pada domain x &gt; 0.
*** 3.3 Visualisasi Kurva Fungsi dan Turunannya serta Titik Ekstrem


\>function ftr(x) &= 5\*cos(2\*x)-2\*x\*sin(2\*x)


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function dftr(x) &= diff(ftr(x),x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>xp=solve("dftr(x)",1,2,0)


    1.35822987384

\>dftr(xp), ftr(xp)


    0
    -5.67530133759

\>plot2d(["ftr(x)","dftr(x)"],0,2\*pi,color=[blue,red]):


![images/TugasAplikom6Nova25030630071-043.png](images/TugasAplikom6Nova25030630071-043.png)

Penjelasan Output:
Pada saat kurva f(x) (biru) mencapai titik puncak atau lembah lokal (misalnya di x ˜ 1,3582),
grafik fungsi turunannya f'(x) (merah) memotong sumbu datar di nilai 0.
*** 3.4 Latihan Bab III: Turunan Fungsi dengan Limit dan diff


\>function t1(x) &= x^3 - 3\*x;

\>function dt1(x) &= diff(t1(x),x);

\>$showev('limit((t1(x+h)-t1(x))/h,h,0)), $showev('diff(t1(x),x))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-x^3-3\,\left(x+h
 \right)+3\,x}{h}}=3\,x^2-3$$
 $$\frac{d}{d\,x}\,\left(x^3-3\,x\right)=3\,x^2-3$$
 \>plot2d(["t1(x)","dt1(x)"],-3,3,color=[blue,red]):


![images/TugasAplikom6Nova25030630071-046.png](images/TugasAplikom6Nova25030630071-046.png)

\>function t2(x) &= sin(2\*x);

\>function dt2(x) &= diff(t2(x),x);

\>$showev('limit((t2(x+h)-t2(x))/h,h,0)), $showev('diff(t2(x),x))


$$\lim_{h\rightarrow 0}{\frac{\sin \left(2\,\left(x+h\right)\right)-
 \sin \left(2\,x\right)}{h}}=2\,\cos \left(2\,x\right)$$
 $$\frac{d}{d\,x}\,\sin \left(2\,x\right)=2\,\cos \left(2\,x\right)$$
 \>plot2d(["t2(x)","dt2(x)"],-pi,pi,color=[blue,red]):


![images/TugasAplikom6Nova25030630071-049.png](images/TugasAplikom6Nova25030630071-049.png)

\>function t3(x) &= exp(2\*x);

\>function dt3(x) &= diff(t3(x),x);

\>$showev('limit(factor((t3(x+h)-t3(x))/h),h,0)), $showev('diff(t3(x),x))


$$\left(\lim_{h\rightarrow 0}{\frac{\left(e^{h}-1\right)\,\left(e^{h}
 +1\right)}{h}}\right)\,e^{2\,x}=2\,e^{2\,x}$$
 $$\frac{d}{d\,x}\,e^{2\,x}=2\,e^{2\,x}$$
 \>plot2d(["t3(x)","dt3(x)"],-2,2,color=[blue,red]):


![images/TugasAplikom6Nova25030630071-052.png](images/TugasAplikom6Nova25030630071-052.png)

\>function t4(x) &= log(x^2+1);

\>function dt4(x) &= diff(t4(x),x);

\>$showev('limit((t4(x+h)-t4(x))/h,h,0)), $showev('diff(t4(x),x))


$$\lim_{h\rightarrow 0}{\frac{\log \left(\left(x+h\right)^2+1\right)-
 \log \left(x^2+1\right)}{h}}=\frac{2\,x}{x^2+1}$$
 $$\frac{d}{d\,x}\,\log \left(x^2+1\right)=\frac{2\,x}{x^2+1}$$
 \>plot2d(["t4(x)","dt4(x)"],-3,3,color=[blue,red]):


![images/TugasAplikom6Nova25030630071-055.png](images/TugasAplikom6Nova25030630071-055.png)

\>function t5(x) &= x\*cos(x);

\>function dt5(x) &= diff(t5(x),x);

\>$showev('limit((t5(x+h)-t5(x))/h,h,0)), $showev('diff(t5(x),x))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)\,\cos \left(x+h\right)
 -x\,\cos x}{h}}=\cos x-x\,\sin x$$
 $$\frac{d}{d\,x}\,\left(x\,\cos x\right)=\cos x-x\,\sin x$$
 \>plot2d(["t5(x)","dt5(x)"],-pi,pi,color=[blue,red]):


![images/TugasAplikom6Nova25030630071-058.png](images/TugasAplikom6Nova25030630071-058.png)

Penjelasan Output:
Hasil turunan dengan definisi limit dan perintah 'diff' identik untuk kelima fungsi, dan grafik turunannya
(kurva merah) mencerminkan kemiringan kurva asal (kurva biru) di setiap titik.
==============================================================================


## BAB IV: INTEGRAL TAK TENTU DAN INTEGRAL TENTU

==============================================================================


*** 4.1 Uraian Teori Integral dan Teorema Dasar Kalkulus
Antiderivatif (integral tak tentu) dari f(x) adalah fungsi F(x) + C yang memenuhi F'(x) = f(x).
Berdasarkan Teorema Dasar Kalkulus (TDK), jika f kontinu pada [a, b] dan F adalah antiderivatifnya, maka:


*** 4.2 Integral Tak Tentu dan Tentu (Eksak &amp; Numerik)


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$
\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$
\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$
\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$
\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$
\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2)), $ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-
 \frac{2}{105}$$
 $$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{
 105}$$
 \>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2)), $factor(%)


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\sin a+\left(e^{\pi}+1
 \right)\,\cos a$$
 $$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\left(\sin a-\cos a\right)$$
 Penjelasan Output:
Maxima menghitung antiderivatif dasar maupun nilai integral tentu eksak menggunakan Teorema Dasar Kalkulus.


\>function map fgaus(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(fgaus(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
\right)}{2}$$
 \>$showev('integrate(fgaus(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$
\>x=0:0.1:pi-0.1; plot2d(x,fgaus(x+0.1),\>bar); plot2d("fgaus(x)",0,pi,\>add):


![images/TugasAplikom6Nova25030630071-070.png](images/TugasAplikom6Nova25030630071-070.png)

\>0.1\*sum(fgaus(x+0.1))


    0.836219610253

Penjelasan Output:
Fungsi exp(-x^2) tidak memiliki antiderivatif elementer (memuat fungsi galat erf(x)), sehingga pada batas [0, pi]
dihampiri dengan jumlah Riemann persegi panjang (~0,8362), sedangkan pada [0, inf) bernilai eksak sqrt(pi)/2.
==============================================================================


## BAB V: APLIKASI INTEGRAL TENTU (LUAS, VOLUME BENDA PUTAR, PANJANG KURVA, & KURVATUR)

==============================================================================


*** 5.1 Luas Daerah di Antara Dua Kurva


\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);

\>b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x);

\>plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add):


![images/TugasAplikom6Nova25030630071-071.png](images/TugasAplikom6Nova25030630071-071.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1)


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b)


    0.0758191713542

\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)), $float(%)


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3
 }{2}}}{24}$$
 $$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=
 0.07581917135421037$$Penjelasan Output:
Kedua kurva berpotongan di x = 0 dan x = (sqrt(5)-1)/2 ˜ 0,6180, membatasi daerah terarsir seluas ˜ 0,0758.
*** 5.2 Panjang Kurva dan Kurvatur (Kelengkungan)


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1)


    2.95788571509

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Penjelasan Output:
Panjang busur parabola y = x^2 pada [-1, 1] sekitar 2,9579 dan panjang spiral Archimedes pada [0, 2*pi] sekitar 21,2563.
*** 5.3 Latihan Bab IV–V: Integral, Volume Benda Putar, Panjang Kurva, &amp; Kurvatur


\>function il1(x) &= x^3 + 2\*x; $showev('integrate(il1(x),x)), $showev('integrate(il1(x),x,0,2))


$$\int {x^3+2\,x}{\;dx}=\frac{x^4}{4}+x^2$$
$$
\int_{0}^{2}{x^3+2\,x\;dx}=8$$
\>function il2(x) &= cos(2\*x);  $showev('integrate(il2(x),x)), $showev('integrate(il2(x),x,0,pi/4))


$$\int {\cos \left(2\,x\right)}{\;dx}=\frac{\sin \left(2\,x\right)}{2
 }$$
 $$\int_{0}^{\frac{\pi}{4}}{\cos \left(2\,x\right)\;dx}=\frac{1}{2}$$
 \>function il3(x) &= exp(3\*x);  $showev('integrate(il3(x),x)), $showev('integrate(il3(x),x,0,1))


$$\int {e^{3\,x}}{\;dx}=\frac{e^{3\,x}}{3}$$
$$\int_{0}^{1}{e^{3\,x}\;dx}=\frac{e^3}{3}-\frac{1}{3}$$
\>function il4(x) &= 1/x;       $showev('integrate(il4(x),x)), $showev('integrate(il4(x),x,1,exp(1)))


$$\int {\frac{1}{x}}{\;dx}=\log x$$
$$\int_{1}^{e}{\frac{1}{x}\;dx}=1$$
\>function il5(x) &= x\*exp(x);  $showev('integrate(il5(x),x)), $showev('integrate(il5(x),x,0,1))


$$\int {x\,e^{x}}{\;dx}=\left(x-1\right)\,e^{x}$$
$$\int_{0}^{1}{x\,e^{x}\;dx}=1$$
Tiga fungsi yang tidak dapat diintegralkan secara elementer (dihitung numerik):


\>integrate("sin(x^2)", 0, 2)


    0.804776489344

\>integrate("cos(x)/x", 1, 3)


    -0.217774136893

\>integrate("exp(-x^3)", 0, 1)


    0.80751118214

Volume benda putar y = sqrt(x) mengelilingi sumbu-x pada [0, 4]:


\>$showev('integrate(pi\*(sqrt(x))^2, x, 0, 4)), $float(%)


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$$$3.141592653589793\,\int_{0.0}^{4.0}{x\;dx}=25.13274122871834$$\>plot3d("sqrt(x^2+y^2)", 0, 4, -2, 2, \>hue, \>grid):


![images/TugasAplikom6Nova25030630071-086.png](images/TugasAplikom6Nova25030630071-086.png)

Kurvatur kurva kubik y = x^3 pada representasi eksplisit dan implisit:


\>function fcub(x) &= x^3;

\>function kcubkart(x) &= diff(fcub(x),x,2)/(1+diff(fcub(x),x)^2)^(3/2); $'kcubkart(x)=kcubkart(x)


$${\it kcubkart}\left(x\right)=\frac{6\,x}{\left(9\,x^4+1\right)^{
 \frac{3}{2}}}$$
 \>function Fcub(x,y) &= x^3 - y;

\>Fxc &= diff(Fcub(x,y),x); Fxxc &= diff(Fcub(x,y),x,2);

\>Fyc &= diff(Fcub(x,y),y); Fxyc &= diff(diff(Fcub(x,y),x),y); Fyyc &= diff(Fcub(x,y),y,2);

\>function kcubimp(x,y) &= (Fyc^2\*Fxxc - 2\*Fxc\*Fyc\*Fxyc + Fxc^2\*Fyyc)/(Fxc^2+Fyc^2)^(3/2);

\>$kcubimp(x, x^3)


$$\frac{6\,x}{\left(9\,x^4+1\right)^{\frac{3}{2}}}$$
\>plot2d(["fcub(x)", "kcubkart(x)"], -1.5, 1.5, color=[blue, red]):


![images/TugasAplikom6Nova25030630071-089.png](images/TugasAplikom6Nova25030630071-089.png)

Penjelasan Output:
Volume benda putar bernilai eksak 8*pi ˜ 25,1327, dan kurvatur kurva y = x^3 baik dari bentuk eksplisit maupun
implisit menghasilkan rumus yang identik, yaitu 6x / (1 + 9x^4)^(3/2).
==============================================================================


## BAB VI: BARISAN DAN DERET

==============================================================================


*** 6.1 Uraian Teori Barisan dan Deret
Barisan adalah fungsi dengan domain bilangan asli n. Deret adalah penjumlahan suku-suku barisan.
Deret tak hingga \sum_{k=1}^\infty a_k konvergen ke S jika limit barisan jumlah parsial S_n menuju S saat n -&gt; inf.
*** 6.2 Iterasi, Rekursi, dan Kekonvergenan


\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)


$$\frac{\sqrt{5}+1}{2}=1.618033988749895$$\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/TugasAplikom6Nova25030630071-091.png](images/TugasAplikom6Nova25030630071-091.png)

\>iterate("cos(x)",1)


    0.739085133216

\>iterate("(x+2/x)/2",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

Penjelasan Output:
Akar pangkat ke-n suku ke-n barisan Fibonacci konvergen ke rasio emas ˜ 1,6180, iterasi cos(x) konvergen ke
titik tetap ˜ 0,7391, dan percepatan Steffenson mempercepat konvergensi akar berulang.
*** 6.3 Deret Simbolik dan Deret Taylor


\>&powerdisp:true


    
                                     true
    

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret


$$\left[ 1+x , 1+x+\frac{x^2}{2} , 1+x+\frac{x^2}{2}+\frac{x^3}{6}
  \right] $$
  \>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


![images/TugasAplikom6Nova25030630071-093.png](images/TugasAplikom6Nova25030630071-093.png)

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true))


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(1+n\right)}{2}$$
\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true); &forget(abs(x)<1);

\>$'e^x =taylor(exp(x),x,0,10)


$$
e^{x}=1+x+\frac{x^2}{2}+\frac{x^3}{6}+\frac{x^4}{24}+\frac{x^5}{120
 }+\frac{x^6}{720}+\frac{x^7}{5040}+\frac{x^8}{40320}+\frac{x^9}{
 362880}+\frac{x^{10}}{3628800}
 $$
 \>$'log(x)=taylor(log(x),x,1,10)


$$\log x=-1-\frac{\left(-1+x\right)^2}{2}+\frac{\left(-1+x\right)^3}{
 3}-\frac{\left(-1+x\right)^4}{4}+\frac{\left(-1+x\right)^5}{5}-
 \frac{\left(-1+x\right)^6}{6}+\frac{\left(-1+x\right)^7}{7}-\frac{
 \left(-1+x\right)^8}{8}+\frac{\left(-1+x\right)^9}{9}-\frac{\left(-1
 +x\right)^{10}}{10}+x$$
 Penjelasan Output:
Polinomial Taylor orde yang lebih tinggi menghampiri e^x semakin rapat, dan jumlah deret geometri tak hingga
konvergen ke a/(1-x) untuk |x| &lt; 1.
==============================================================================


## BAB VII: FUNGSI MULTIVARIABEL

==============================================================================


*** 7.1 Uraian Teori Fungsi Multivariabel
Fungsi dua variabel z = f(x, y) memetakan titik (x, y) pada bidang ke bilangan real z yang membentuk permukaan
di ruang dimensi tiga. Turunan parsial mengukur laju perubahan fungsi terhadap salah satu variabel dengan
mempertahankan variabel lainnya tetap konstan, sedangkan integral lipat dua menghitung volume di bawah permukaan.
*** 7.2 Grafik 3D, Turunan Parsial, dan Integral Lipat Dua


\>function fm(x,y) &= x^2\*y + sin(x\*y); $fm(x,y)


$$x^2\,y+\sin \left(x\,y\right)$$
\>plot3d("x^2\*y + sin(x\*y)", -2, 2, -2, 2, \>hue, \>grid):


![images/TugasAplikom6Nova25030630071-098.png](images/TugasAplikom6Nova25030630071-098.png)

\>dfx &= diff(fm(x,y),x); $dfx


$$2\,x\,y+y\,\cos \left(x\,y\right)$$
\>dfy &= diff(fm(x,y),y); $dfy


$$x^2+x\,\cos \left(x\,y\right)$$
\>$integrate(integrate(x^2\*y + sin(x\*y), x, 0, 1), y, 0, 1)


$$-\frac{\int_{0}^{1}{\frac{-3-y^2+3\,\cos y}{y}\;dy}}{3}$$
Penjelasan Output:
Maxima menurunkan secara parsial f(x,y) = x^2*y + sin(x*y) terhadap x menghasilkan 2xy + y*cos(xy),
terhadap y menghasilkan x^2 + x*cos(xy), serta menghitung integral lipat dua pada [0, 1] x [0, 1].


