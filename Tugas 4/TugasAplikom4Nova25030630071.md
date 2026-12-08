# Menggambar Grafik 2D dengan EMT (Pekan 5-6)
Nama  : Nova Anainajwa
NIM   : 25030630071
Kelas : Matematika E 2025


Notebook ini membahas secara sistematis cara menggambar berbagai kurva dan grafik dua dimensi (2D) menggunakan perangkat lunak Euler Math Toolbox (EMT) melalui fungsi utama plot2d() beserta fungsi pendukung lainnya.


## Uraian Materi (Teori Dasar Grafik 2D)

Dalam matematika (Aljabar, Trigonometri, dan Kalkulus), grafik dua dimensi merupakan representasi visual dari himpunan pasangan terurut (x, y) pada bidang koordinat Kartesius R^2. Secara umum, kurva 2D diklasifikasikan menjadi beberapa bentuk representasi:
1. Fungsi Eksplisit: Dinyatakan dalam bentuk y = f(x), di mana setiap nilai x pada daerah asal (domain) dipetakan secara tunggal ke nilai y pada daerah hasil (range). Contohnya meliputi fungsi polinomial (aljabar), fungsi trigonometri (sinus, kosinus, tangen), fungsi eksponensial, dan fungsi logaritma.
2. Kurva Parametrik: Dinyatakan melalui sepasang persamaan x = x(t) dan y = y(t) dengan t sebagai parameter pada selang [a, b]. Bentuk ini sangat berguna untuk menggambar kurva tertutup seperti lingkaran, elips, atau spiral yang tidak lulus uji garis vertikal.
3. Kurva Implisit: Dinyatakan dalam bentuk persamaan F(x, y) = c (kurva ketinggian atau level curve), seperti persamaan lingkaran x^2 + y^2 = r^2 atau irisan kerucut lainnya.
4. Kurva Kompleks: Memetakan bilangan kompleks z = x + iy ke bidang kompleks (bidang Argand), dengan sumbu mendatar sebagai bagian real Re(z) dan sumbu tegak sebagai bagian imajiner Im(z).


Dalam EMT, tampilan grafik diatur menggunakan sistem koordinat layar (0 sampai 1024 pada tiap sumbu) dan koordinat plot yang dapat diatur melalui setplot(). Untuk menampilkan hasil gambar langsung ke dalam jendela notebook, akhiri perintah plot2d() dengan tanda titik dua (:), atau akhiri dengan titik koma (;) lalu diikuti perintah insimg().


## Dasar-Dasar Plotting dan Rasio Aspek (Basic Plots & Plot Aspect)

Sebelum masuk ke 15 topik utama, berikut adalah pengaturan dasar jendela grafik di EMT, seperti menggambar garis acak pada koordinat layar, membuat grafik sisipan (inset), dan mengatur rasio aspek jendela grafik menggunakan aspect().


\>clg; // membersihkan layar grafik

\>window(0,0,1024,1024); // menggunakan seluruh area jendela layar

\>setplot(0,1,0,1); // menetapkan batas koordinat plot [0,1] x [0,1]

\>hold on; // mengaktifkan mode menimpa grafik agar garis tidak saling menghapus

\>n=100; X=random(n,2); Y=random(n,2); // membangkitkan 100 pasang titik acak

\>colors=rgb(random(n),random(n),random(n)); // membangkitkan warna RGB acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // menggambar 100 segmen garis acak

\>hold off; // menonaktifkan mode menimpa

\>insimg; // menyisipkan hasil grafik ke notebook


![images/TugasAplikom4Nova25030630071-001.png](images/TugasAplikom4Nova25030630071-001.png)

\>reset; // mengembalikan pengaturan grafik ke kondisi standar (default)


Catatan Hasil: Perintah di atas menghasilkan 100 ruas garis lurus dengan posisi dan warna RGB acak yang memenuhi seluruh kanvas persegi (1024x1024). Perintah reset() wajib dipanggil setelahnya agar pengaturan koordinat layar kembali normal.


Selanjutnya adalah contoh pembuatan grafik sisipan (inset), yaitu menampilkan grafik kecil di dalam area grafik utama dengan menyimpan jendela awal menggunakan ow=window().


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/TugasAplikom4Nova25030630071-002.png](images/TugasAplikom4Nova25030630071-002.png)

\>hold off;

\>window(ow);

\>reset;


Catatan Hasil: Terlihat kurva utama f(x) = x^3 - x pada jendela penuh, sementara di sudut kiri atas terdapat kotak sisipan yang menampilkan grafik f(x) = x^4 - x dengan gaya kisi grid=6.


Untuk mengubah perbandingan panjang dan lebar bidang gambar, digunakan perintah aspect().


\>aspect(2); // mengatur rasio lebar terhadap tinggi menjadi 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasAplikom4Nova25030630071-003.png](images/TugasAplikom4Nova25030630071-003.png)

\>aspect(); // mengembalikan rasio aspek ke standar (1:1)

\>reset;


Catatan Hasil: Grafik fungsi sin(x) dan cos(x) pada selang [0, 2pi] ditampilkan dalam bingkai persegi panjang mendatar (rasio 2:1) sehingga gelombang trigonometri terlihat lebih proporsional.


## 1. Menggambar Grafik Fungsi Satu Variabel dalam Bentuk Ekspresi Langsung

Cara paling sederhana untuk menggambar grafik y = f(x) di EMT adalah menuliskan ekspresi matematika dalam variabel x langsung sebagai string di dalam fungsi plot2d("ekspresi"). Secara bawaan (default), rentang sumbu X adalah [-2, 2], namun dapat diubah dengan menambahkan batas [a, b] atau [a, b, c, d].


\>plot2d("x^2"): // menggambar parabola y = x^2 pada rentang bawaan [-2, 2]


![images/TugasAplikom4Nova25030630071-004.png](images/TugasAplikom4Nova25030630071-004.png)

\>aspect(1.5); plot2d("x^3-x"): // menggambar kurva kubik dengan rasio 1.5


![images/TugasAplikom4Nova25030630071-005.png](images/TugasAplikom4Nova25030630071-005.png)

\>plot2d("x^3-x",-1,2): // membatasi domain sumbu X pada selang [-1, 2]


![images/TugasAplikom4Nova25030630071-006.png](images/TugasAplikom4Nova25030630071-006.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // menggambar fungsi sinus pada selang [-2pi, 2pi]


![images/TugasAplikom4Nova25030630071-007.png](images/TugasAplikom4Nova25030630071-007.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasAplikom4Nova25030630071-008.png](images/TugasAplikom4Nova25030630071-008.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1): // menggambar dengan pusat (1,1) dan radius 1.2


![images/TugasAplikom4Nova25030630071-009.png](images/TugasAplikom4Nova25030630071-009.png)

\>plot2d("log(x)",-0.1,2): // EMT otomatis melewati domain x <= 0 yang tidak terdefinisi


![images/TugasAplikom4Nova25030630071-010.png](images/TugasAplikom4Nova25030630071-010.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // menggambar grafik fungsi integral tentu


![images/TugasAplikom4Nova25030630071-011.png](images/TugasAplikom4Nova25030630071-011.png)

Catatan Hasil: EMT secara adaptif menyesuaikan skala sumbu Y agar seluruh kurva terlihat. Pada fungsi log(x) dan x^x yang bernilai tak terdefinisi (NaN) untuk x &lt;= 0, EMT secara cerdas mengabaikan bagian tersebut dan hanya menggambar kurva pada daerah asalnya.


## 2. Menggambar Grafik Fungsi Satu Variabel yang Rumusnya Disimpan dalam Variabel Ekspresi

Ekspresi matematika dapat disimpan terlebih dahulu ke dalam sebuah variabel (baik variabel biasa maupun variabel simbolik dengan operator &amp;=) sebelum dipanggil oleh plot2d(). Hal ini memudahkan proses penurunan atau manipulasi aljabar lanjutan.


\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menggunakan parameter global a di dalam ekspresi


![images/TugasAplikom4Nova25030630071-012.png](images/TugasAplikom4Nova25030630071-012.png)

\>expr &= exp(-a\*x^2)/a; // menyimpan rumus ke dalam variabel ekspresi simbolik expr

\>plot2d(expr,-2,2): // menggambar grafik dari variabel expr pada [-2, 2]


![images/TugasAplikom4Nova25030630071-013.png](images/TugasAplikom4Nova25030630071-013.png)

\>plot2d(expr,r=1,thickness=2): // menggambar expr pada radius r=1 dengan ketebalan garis 2


![images/TugasAplikom4Nova25030630071-014.png](images/TugasAplikom4Nova25030630071-014.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // menambahkan grafik turunan pertamanya


![images/TugasAplikom4Nova25030630071-015.png](images/TugasAplikom4Nova25030630071-015.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // menggambar grafik turunan kedua dari expr


![images/TugasAplikom4Nova25030630071-016.png](images/TugasAplikom4Nova25030630071-016.png)

Catatan Hasil: Dengan menyimpan rumus ke dalam variabel expr, kita dapat langsung memanggil &amp;diff(expr,x) untuk menggambar turunan pertama maupun turunan kedua tanpa harus mengetik ulang rumus fungsinya.


## 3. Menggambar Grafik Fungsi Satu Variabel yang Fungsinya Didefinisikan sebagai Fungsi Numerik

Fungsi numerik didefinisikan menggunakan kata kunci function nama(x) := ... dan dipanggil di dalam plot2d() dengan menuliskan nama fungsinya dalam tanda petik ("f"). Jika fungsi memiliki parameter tambahan selain x, nilainya dapat dilewatkan menggunakan titik koma (;a) atau koleksi pemanggilan {{"f", nilai}}.


\>function f(x,a) := x^2/a+a\*x^2-x; // mendefinisikan fungsi numerik dengan parameter a

\>a=0.3; plot2d("f",0,1;a): // menggambar grafik f pada [0,1] dengan parameter a = 0.3


![images/TugasAplikom4Nova25030630071-017.png](images/TugasAplikom4Nova25030630071-017.png)

\>plot2d("f",0,1;0.4): // menggambar grafik f dengan parameter a = 0.4


![images/TugasAplikom4Nova25030630071-018.png](images/TugasAplikom4Nova25030630071-018.png)

\>plot2d({{"f",0.2}},0,1): // melewatkan parameter a = 0.2 menggunakan call collection


![images/TugasAplikom4Nova25030630071-019.png](images/TugasAplikom4Nova25030630071-019.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/TugasAplikom4Nova25030630071-020.png](images/TugasAplikom4Nova25030630071-020.png)

Kita juga dapat mendefinisikan fungsi sepotong-sepotong (piecewise) menggunakan struktur percabangan if-else dan kata kunci map agar fungsi dapat dievaluasi pada vektor.


\>function map fpiece(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
\>plot2d("fpiece",-1,1,xl="x",yl="f(x)",grid=6):


![images/TugasAplikom4Nova25030630071-021.png](images/TugasAplikom4Nova25030630071-021.png)

Catatan Hasil: Fungsi numerik memungkinkan perhitungan evaluasi titik demi titik secara cepat, termasuk untuk fungsi bersyarat (piecewise) seperti fpiece(x) yang memadukan kurva x^2 untuk x &lt;= 0 dan x^4 untuk x &gt; 0.


## 4. Menggambar Grafik Fungsi Satu Variabel yang Fungsinya Didefinisikan sebagai Fungsi Simbolik

Fungsi simbolik didefinisikan menggunakan operator &amp;= (misalnya function f(x) &amp;= ...). Berbeda dengan fungsi numerik, nama fungsi simbolik dapat langsung dimasukkan ke plot2d(f, ...) tanpa tanda petik dan dapat langsung dioperasikan secara kalkulus oleh Maxima.


\>function f(x) &= diff(x^x,x) // mendefinisikan f(x) sebagai hasil turunan simbolik dari x^x


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2): // memanggil fungsi simbolik f secara langsung


![images/TugasAplikom4Nova25030630071-022.png](images/TugasAplikom4Nova25030630071-022.png)

\>function g(x) &= x^x;

\>plot2d(g,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(g(x),x),\>add,color=red,style="-.-"):


![images/TugasAplikom4Nova25030630071-023.png](images/TugasAplikom4Nova25030630071-023.png)

Catatan Hasil: Maxima menghitung turunan eksak d/dx(x^x) = x^x (log(x) + 1), kemudian plot2d(f,0,2) langsung memvisualisasikannya pada selang (0, 2] dengan kurva biru untuk fungsi asli dan garis putus-titik merah untuk turunannya.


## 5. Menggambar Beberapa Kurva Sekaligus

Untuk menampilkan beberapa grafik dalam panel terpisah (multi-panel) secara bersamaan dalam satu gambar, digunakan perintah figure(baris, kolom) untuk membagi jendela dan figure(indeks) untuk memilih panel aktif, lalu diakhiri dengan figure(0).


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0): // menampilkan 4 grafik fungsi pangkat x^1 sampai x^4 dalam kisi 2x2


![images/TugasAplikom4Nova25030630071-024.png](images/TugasAplikom4Nova25030630071-024.png)

\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0): // membandingkan 9 variasi gaya kisi (grid=1 sampai grid=9) sekaligus


![images/TugasAplikom4Nova25030630071-025.png](images/TugasAplikom4Nova25030630071-025.png)

Catatan Hasil: Perintah figure(2,2) membagi kanvas menjadi 4 sub-plot yang rapi untuk membandingkan bentuk kurva linear (x^1), kuadrat (x^2), kubik (x^3), dan kuartik (x^4) secara berdampingan.


## 6. Menggambar Beberapa Kurva dalam Satu Bidang Koordinat

Menggabungkan dua atau lebih kurva dalam satu bidang koordinat yang sama dapat dilakukan dengan menambahkan parameter &gt;add pada perintah plot2d() kedua dan seterusnya, atau dengan memasukkan vektor string ekspresi ["f1", "f2"].


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasAplikom4Nova25030630071-026.png](images/TugasAplikom4Nova25030630071-026.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasAplikom4Nova25030630071-027.png](images/TugasAplikom4Nova25030630071-027.png)

\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add): // menandai titik (2, sin(2)) pada kurva


![images/TugasAplikom4Nova25030630071-028.png](images/TugasAplikom4Nova25030630071-028.png)

Contoh berikut mencari titik potong persamaan cos(x) = x menggunakan solve() lalu menampilkannya bersama kedua kurva:


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5,color=[black,blue],style=["-","."],grid=1);

\>x0=solve("cos(x)-x",1); ...  
\>     plot2d(x0,x0,\>points,\>add,title="Titik Potong cos(x) = x"); ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/TugasAplikom4Nova25030630071-029.png](images/TugasAplikom4Nova25030630071-029.png)

Contoh berikut membandingkan fungsi sinc(x) = sin(x)/x dengan hampiran deret Taylor orde ke-8 dan ke-16:


\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"],colors=[green,blue,red]):


![images/TugasAplikom4Nova25030630071-030.png](images/TugasAplikom4Nova25030630071-030.png)

Catatan Hasil: Dengan parameter &gt;add, beberapa kurva berada pada skala sumbu yang sama sehingga perpotongan kurva maupun tingkat akurasi hampiran deret Taylor dapat diamati secara langsung.


## 7. Menuliskan Label Sumbu Koordinat, Label Kurva, dan Keterangan Kurva (Legend)

Kelengkapan informasi pada grafik ditambahkan menggunakan parameter title="..." (judul), xl="..." dan yl="..." (label sumbu), fungsi label("teks", x, y) (label titik/kurva), textbox(...) (kotak teks/rumus LaTeX), serta labelbox(...) (legenda kurva).


\>plot2d("x^3-x",-1,2,title="y = x^3 - x",yl="y",xl="x"):


![images/TugasAplikom4Nova25030630071-031.png](images/TugasAplikom4Nova25030630071-031.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y = "+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Maksimum (e, 1/e)",E,expr(E),pos="lc"):


![images/TugasAplikom4Nova25030630071-032.png](images/TugasAplikom4Nova25030630071-032.png)

\>function f(x) &= x^2\*exp(-x^2); ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1); ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["Fungsi f(x)","Turunan f'(x)"],styles=["-","--"],colors=[black,blue],w=0.45):


![images/TugasAplikom4Nova25030630071-033.png](images/TugasAplikom4Nova25030630071-033.png)

Kita juga dapat menyisipkan rumus berformat LaTeX pada judul, label sumbu, maupun kotak keterangan menggunakan fungsi latex("..."):


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Fungsi }\\Phi(\\phi)"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox(latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/TugasAplikom4Nova25030630071-034.png](images/TugasAplikom4Nova25030630071-034.png)

\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6); ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex): // label sumbu X dengan simbol pi LaTeX


![images/TugasAplikom4Nova25030630071-035.png](images/TugasAplikom4Nova25030630071-035.png)

Catatan Hasil: Penggunaan labelbox(), label(), dan latex() membuat grafik tampil informatif seperti ilustrasi pada buku teks matematika.


## 8. Mengatur Ukuran Gambar, Format (Style), dan Warna Kurva

Tampilan visual kurva dapat dikustomisasi menggunakan parameter thickness (ketebalan garis), style (gaya garis seperti "-", "--", "-.", ".", ".-.", "-.-" atau gaya titik seperti "o", "[]", "*", "+"), color (indeks warna 0..15, konstanta nama warna, atau rgb(r,g,b)), serta ukuran tinggi gambar pada insimg(baris).


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasAplikom4Nova25030630071-036.png](images/TugasAplikom4Nova25030630071-036.png)

\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15): // daftar 16 warna standar EMT


![images/TugasAplikom4Nova25030630071-037.png](images/TugasAplikom4Nova25030630071-037.png)

\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))): // gradasi warna biru RGB


![images/TugasAplikom4Nova25030630071-038.png](images/TugasAplikom4Nova25030630071-038.png)

\>aspect(); reset;


Contoh pengaturan gaya sumbu panah kustom dan bingkai grafik:


\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray); ...  
\>     plot2d("x^3-x",grid=1); ...  
\>     settitle("y = x^3 - x",color=black); ...  
\>     label("x",2,0,pos="bc",color=gray); ...  
\>     label("y",0,6,pos="cl",color=gray); ...  
\>     reset():


![images/TugasAplikom4Nova25030630071-039.png](images/TugasAplikom4Nova25030630071-039.png)

Contoh grafik skala logaritmik menggunakan parameter logplot (1 = logaritmik sumbu Y, 2 = logaritmik sumbu X dan Y, 3 = logaritmik sumbu X):


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1): // skala logaritmik pada sumbu Y


![images/TugasAplikom4Nova25030630071-040.png](images/TugasAplikom4Nova25030630071-040.png)

Catatan Hasil: Parameter color, thickness, dan style sangat membantu membedakan karakteristik tiap kurva, sementara logplot=1 menormalkan pertumbuhan eksponensial yang sangat curam menjadi lebih terbaca.


## 9. Menggambar Sekumpulan Kurva dengan Satu Perintah plot2d

Dengan memanfaatkan bahasa matriks pada EMT, sekumpulan kurva dapat digambar sekaligus dalam satu perintah plot2d() tanpa perulangan (loop). Caranya adalah dengan mendefinisikan vektor parameter kolom (misalnya n=(1:10)') atau matriks nilai Y di mana setiap baris merepresentasikan satu kurva.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // k adalah vektor kolom 0 sampai 10

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // menghasilkan matriks 11 baris untuk polinomial Bernstein

\>plot2d(x,y):


![images/TugasAplikom4Nova25030630071-041.png](images/TugasAplikom4Nova25030630071-041.png)

\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10): // 10 kurva pangkat berbeda warna


![images/TugasAplikom4Nova25030630071-042.png](images/TugasAplikom4Nova25030630071-042.png)

\>n=(1:10)'; plot2d("x^n",0,1,color=1:10): // cara ringkas menggunakan vektor kolom n


![images/TugasAplikom4Nova25030630071-043.png](images/TugasAplikom4Nova25030630071-043.png)

\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasAplikom4Nova25030630071-044.png](images/TugasAplikom4Nova25030630071-044.png)

Catatan Hasil: Satu baris perintah plot2d(x,y) mampu menggambar 10 hingga 11 kurva sekaligus dengan gradasi warna spektral otomatis untuk setiap baris matriks.


## 10. Membuat Gambar Kurva yang Bersifat Interaktif

EMT menyediakan fitur interaktif agar pengguna dapat melakukan zoom, menggeser bidang pandang, menyeret titik interpolasi, maupun mengubah nilai parameter kurva secara langsung menggunakan mouse atau tombol panah:
- Parameter &gt;user (atau user=true): memungkinkan pengguna memperbesar/memperkecil grafik dengan tombol +/-, menggeser dengan tombol panah, menekan Spasi untuk reset, dan Enter untuk keluar.
- dragpoints(): menyeret titik-titik kontrol kurva interpolasi secara langsung dengan mouse.
- dragvalues(): memunculkan slider interaktif untuk mengubah nilai parameter fungsi secara real-time.


Catatan: Saat dijalankan, jendela grafik interaktif akan menunggu input keyboard/mouse Anda (tekan Enter atau Esc pada jendela grafik untuk melanjutkan ke perintah berikutnya).


\>plot2d("exp(x)\*sin(x)",user=true,title="Gunakan +/- atau panah (Enter untuk keluar)"):


![images/TugasAplikom4Nova25030630071-045.png](images/TugasAplikom4Nova25030630071-045.png)

\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Geser salah satu titik, lalu tekan Enter!");
    endfunction
</pre>
\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/TugasAplikom4Nova25030630071-046.png](images/TugasAplikom4Nova25030630071-046.png)

\>function plotslider([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);

\>dragvalues("plotslider",["a","b"],[-1,2],[[-2,2];[1,10]],heading="Geser nilai parameter:",hcolor=black):


![images/TugasAplikom4Nova25030630071-047.png](images/TugasAplikom4Nova25030630071-047.png)

Catatan Hasil: Fitur user=true, dragpoints(), dan dragvalues() sangat efektif untuk mengeksplorasi perubahan bentuk kurva secara dinamis saat nilai koefisien atau posisi titik diubah.


## 11. Menggambar Kurva Fungsi Parametrik

Untuk menggambar kurva parametrik (x(t), y(t)), kita dapat memberikan dua vektor koordinat plot2d(x, y) yang dihitung dari vektor parameter t = linspace(a, b, N), atau menuliskan dua ekspresi string plot2d("x(t)", "y(t)", xmin=a, xmax=b).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1): // spiral Archimedes


![images/TugasAplikom4Nova25030630071-048.png](images/TugasAplikom4Nova25030630071-048.png)

\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1): // spiral dengan dua ekspresi


![images/TugasAplikom4Nova25030630071-049.png](images/TugasAplikom4Nova25030630071-049.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t); ...  
\>   plot2d(x,y,r=1): // spiral logaritmik


![images/TugasAplikom4Nova25030630071-050.png](images/TugasAplikom4Nova25030630071-050.png)

\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // kurva polar berarsir


![images/TugasAplikom4Nova25030630071-051.png](images/TugasAplikom4Nova25030630071-051.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi): // kurva Lissajous (1:3)


![images/TugasAplikom4Nova25030630071-052.png](images/TugasAplikom4Nova25030630071-052.png)

Catatan Hasil: Representasi parametrik memungkinkan penggambaran kurva tertutup dan berpotongan diri seperti spiral maupun kurva Lissajous dengan mulus menggunakan 1000 titik diskritisasi.


## 12. Menggambar Kurva Fungsi Implisit

Kurva implisit berbentuk F(x, y) = c digambar dengan memberikan ekspresi dua peubah (x dan y) pada plot2d() disertai parameter level=c. Jika level berupa vektor nilai, EMT menggambar garis-garis kontur, dan dapat diperjelas dengan pewarnaan latar &gt;hue serta &gt;spectral.


\>aspect(1.5);

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red): // elips miring x^2 + y^2 - xy - x = 0


![images/TugasAplikom4Nova25030630071-053.png](images/TugasAplikom4Nova25030630071-053.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; ...  
\>   plot2d(expr,level=0): // kurva solusi f(x,y) = 0


![images/TugasAplikom4Nova25030630071-054.png](images/TugasAplikom4Nova25030630071-054.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // peta kontur spektral


![images/TugasAplikom4Nova25030630071-055.png](images/TugasAplikom4Nova25030630071-055.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral); ...  
\>   plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red): // kurva kubik semikubikal


![images/TugasAplikom4Nova25030630071-056.png](images/TugasAplikom4Nova25030630071-056.png)

\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=6,n=100): // kurva implisit x^3 - xy + x^2\*y^2 = 6


![images/TugasAplikom4Nova25030630071-057.png](images/TugasAplikom4Nova25030630071-057.png)

\>aspect(); reset;


Catatan Hasil: Parameter level=0 mengekstrak himpunan titik (x, y) yang memenuhi persamaan implisit secara akurat tanpa perlu mengubah persamaan ke bentuk eksplisit y = f(x).


## 13. Menggambar Kurva Fungsi Kompleks

Jika plot2d() diberi argumen berupa vektor atau matriks bilangan kompleks z = x + iy, EMT secara otomatis memetakan bagian real Re(z) pada sumbu X dan bagian imajiner Im(z) pada sumbu Y. Matriks bilangan kompleks digambar sebagai jaring koordinat (grid) pada bidang kompleks dengan parameter cgrid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a); ...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10): // cakram satuan pada bidang kompleks


![images/TugasAplikom4Nova25030630071-058.png](images/TugasAplikom4Nova25030630071-058.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a); ...  
\>   plot2d(exp(z),cgrid=[40,10]): // pemetaan cakram satuan oleh fungsi eksponensial w = exp(z)


![images/TugasAplikom4Nova25030630071-059.png](images/TugasAplikom4Nova25030630071-059.png)

\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2): // kurva epitrokoid kompleks z(t) = e^(it) + e^(4it)


![images/TugasAplikom4Nova25030630071-060.png](images/TugasAplikom4Nova25030630071-060.png)

\>aspect(); reset;


Catatan Hasil: Visualisasi ini memperlihatkan transformasi konformal fungsi kompleks w = exp(z) yang memetakan garis-garis radial dan lingkaran konsentris pada bidang Z menjadi jaring kurva lengkung pada bidang W.


## 14. Menggambar Daerah yang Dibatasi oleh Beberapa Kurva

Untuk mengarsir daerah di dalam kurva tertutup atau daerah pertidaksamaan a &lt;= f(x, y) &lt;= b, digunakan parameter &gt;filled dengan pilihan gaya arsiran style ("#", "/", "\", "\/") dan warna fillcolor, atau menggunakan matriks batas dua baris level=[a; b] pada plot implisit.


\>t=linspace(0,2pi,1000); ...  
\>   x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); ...  
\>   figure(1,2); aspect(16/9); ...  
\>   figure(1); plot2d(x,y,r=10); ...  
\>   figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); ...  
\>   figure(0):


![images/TugasAplikom4Nova25030630071-061.png](images/TugasAplikom4Nova25030630071-061.png)

\>A=[2,1;1,2;-1,0;0,-1]; ...  
\>   function flin(x,y) := max([x,y].A'); ...  
\>   plot2d("flin",r=4,level=[0;3],color=green,n=111): // daerah himpunan penyelesaian sistem pertidaksamaan linear


![images/TugasAplikom4Nova25030630071-062.png](images/TugasAplikom4Nova25030630071-062.png)

\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"): // daerah lemniskat -1 <= f(x,y) <= 0


![images/TugasAplikom4Nova25030630071-063.png](images/TugasAplikom4Nova25030630071-063.png)

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3,style="#",color=red,<outline,level=[-2;0],n=100): // daerah kurva hati


![images/TugasAplikom4Nova25030630071-064.png](images/TugasAplikom4Nova25030630071-064.png)

\>aspect(); reset;


Catatan Hasil: Daerah penyelesaian pertidaksamaan maupun interior kurva tertutup dapat diarsir dengan berbagai pola (garis miring "/" atau blok penuh "#") untuk memperjelas batas-batas wilayahnya.


## 15. Menggambar Segi Banyak

Segi banyak (poligon) beraturan maupun tak beraturan dapat digambar di EMT dengan menentukan koordinat titik-titik sudutnya pada lingkaran satuan menggunakan t = linspace(0, 2pi, N+1) (di mana N adalah jumlah sisi segi banyak) atau menggunakan fungsi polygon().


\>t=linspace(0,2pi,4); // 4 titik (awal = akhir) membentuk segitiga sama sisi

\>plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=blue,r=1.2,title="Segitiga Beraturan"):


![images/TugasAplikom4Nova25030630071-065.png](images/TugasAplikom4Nova25030630071-065.png)

\>t=linspace(0,2pi,6); // 6 titik membentuk segi lima beraturan (pentagon)

\>plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2,title="Segi Lima Beraturan"):


![images/TugasAplikom4Nova25030630071-066.png](images/TugasAplikom4Nova25030630071-066.png)

\>t=linspace(0,2pi,7); // 7 titik membentuk segi enam beraturan (heksagon)

\>plot2d(cos(t),sin(t),\>filled,style="#",fillcolor=lightgreen,r=1.2,title="Segi Enam Beraturan"):


![images/TugasAplikom4Nova25030630071-067.png](images/TugasAplikom4Nova25030630071-067.png)

\>t=linspace(0,2pi,8); // 8 titik membentuk segi tujuh beraturan (heptagon)

\>plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=orange,title="Segi Tujuh Beraturan"):


![images/TugasAplikom4Nova25030630071-068.png](images/TugasAplikom4Nova25030630071-068.png)

Catatan Hasil: Dengan membagi sudut penuh 2*pi menjadi N bagian yang sama menggunakan linspace(0, 2pi, N+1), titik awal dan titik akhir berimpit sehingga membentuk poligon tertutup beraturan yang diarsir penuh.


## Latihan dan Penyelesaian Masalah (Aljabar, Kalkulus, dan Trigonometri)

Berikut adalah penyelesaian empat soal pilihan dari buku teks Aljabar, Kalkulus, dan Trigonometri menggunakan fitur grafik 2D EMT beserta analisis hasil outputnya.


*** Soal 1 (Aljabar - Irisan Kerucut dan Sistem Pertidaksamaan)


\>aspect(1.5);

\>plot2d("x^2/16 + y^2/9 - 1",-5,5,-4,4,level=0,contourcolor=blue,contourwidth=2,title="Perpotongan Elips dan Garis Linear",xl="x",yl="y");

\>plot2d("0.75\*x",color=red,style="--",thickness=2,\>add);

\>xp1 := 2\*sqrt(2); yp1 := 0.75\*xp1;

\>xp2 := -2\*sqrt(2); yp2 := 0.75\*xp2;

\>plot2d([xp1,xp2],[yp1,yp2],\>points,style="o#",color=black,\>add);

\>label("(2.83, 2.12)",xp1,yp1,pos="ul",offset=10);

\>label("(-2.83, -2.12)",xp2,yp2,pos="lr",offset=10);

\>labelbox(["Elips x^2/16 + y^2/9 = 1","Garis y = 3/4 x"],colors=[blue,red],styles=["-","--"]):


![images/TugasAplikom4Nova25030630071-069.png](images/TugasAplikom4Nova25030630071-069.png)

Penjelasan Hasil Soal 1:
Secara analitik, substitusi y = (3/4)x ke persamaan elips menghasilkan x^2/16 + x^2/16 = 1 sehingga x^2 = 8 atau x = +- 2*sqrt(2) (sekitar +- 2.828). Grafik di atas menampilkan kurva elips biru berpusat di (0,0) dengan sumbu semi-mayor a = 4 dan semi-minor b = 3 yang berpotongan tepat pada dua titik hitam (2.83, 2.12) dan (-2.83, -2.12) dengan garis putus-titik merah.


*** Soal 2 (Kalkulus - Luas Daerah di Antara Dua Kurva)


\>aspect(1.2);

\>xarsir := linspace(-2,1,200);

\>yatas := 4 - xarsir^2;

\>ybawah := xarsir + 2;

\>plot2d([xarsir, flipx(xarsir)], [yatas, flipx(ybawah)], \>filled, fillcolor=lightblue, style="/", a=-3, b=2, c=-1, d=5, title="Daerah Antara y = 4 - x^2 dan y = x + 2", xl="x", yl="y");

\>plot2d("4 - x^2",-3,2,color=blue,thickness=2,\>add);

\>plot2d("x + 2",-3,2,color=red,thickness=2,\>add);

\>labelbox(["y = 4 - x^2","y = x + 2"],colors=[blue,red],styles=["-","-"]):


![images/TugasAplikom4Nova25030630071-070.png](images/TugasAplikom4Nova25030630071-070.png)

\>&integrate((4 - x^2) - (x + 2), x, -2, 1) // menghitung luas eksak dengan Maxima


    
                                      9
                                      -
                                      2
    

Penjelasan Hasil Soal 2:
Titik potong kedua kurva diperoleh dari 4 - x^2 = x + 2 =&gt; x^2 + x - 2 = 0, yakni pada x = -2 dan x = 1. Grafik memperlihatkan daerah tertutup yang diarsir biru muda di antara kurva parabola biru (batas atas) dan garis merah (batas bawah), dengan luas eksak hasil integral Maxima sebesar 9/2 atau 4.5 satuan luas.


*** Soal 3 (Trigonometri - Superposisi Gelombang)


\>aspect(1.6);

\>plot2d("2\*sin(x) + cos(2\*x)",0,2\*pi,-3.5,3.5,color=black,thickness=2.5,title="Superposisi Gelombang f(x) = 2sin(x) + cos(2x)",xl="x (radian)",yl="y");

\>plot2d("2\*sin(x)",color=blue,style="--",\>add);

\>plot2d("cos(2\*x)",color=green,style="-.",\>add);

\>xminval := 3\*pi/2; yminval := 2\*sin(xminval) + cos(2\*xminval);

\>plot2d(xminval,yminval,\>points,style="o#",color=red,\>add);

\>label("Min (3pi/2, -3)",xminval,yminval,pos="uc",offset=12);

\>labelbox(["2sin(x) + cos(2x)","2sin(x)","cos(2x)"],colors=[black,blue,green],styles=["-","--","-."]):


![images/TugasAplikom4Nova25030630071-071.png](images/TugasAplikom4Nova25030630071-071.png)

Penjelasan Hasil Soal 3:
Grafik menunjukkan hasil superposisi (penjumlahan) gelombang sinus beramplitudo 2 (garis putus-putus biru) dan gelombang kosinus berfrekuensi ganda (garis titik-strip hijau) menjadi kurva hitam tebal. Terlihat bahwa nilai minimum mutlak terjadi pada x = 3*pi/2 (sekitar 4.71 radian) dengan nilai f(3*pi/2) = 2(-1) + (-1) = -3.


*** Soal 4 (Kurva Parametrik Trigonometri - Kurva Mawar / Rose Curve)


\>aspect();

\>theta := linspace(0,2\*pi,1000);

\>rrose := 3\*cos(2\*theta);

\>plot2d(rrose\*cos(theta),rrose\*sin(theta),r=3.5,color=red,thickness=2,grid=6,title="Kurva Mawar 4 Kelopak r = 3cos(2\*theta)",xl="x",yl="y"):


![images/TugasAplikom4Nova25030630071-072.png](images/TugasAplikom4Nova25030630071-072.png)

\>reset;


Penjelasan Hasil Soal 4:
Karena koefisien sudut pada r = 3*cos(2*theta) adalah bilangan genap n = 2, grafik menghasilkan kurva mawar simetris dengan 2n = 4 kelopak yang masing-masing memiliki panjang jari-jari maksimum 3 satuan ke arah sumbu X positif, sumbu X negatif, sumbu Y positif, dan sumbu Y negatif.


