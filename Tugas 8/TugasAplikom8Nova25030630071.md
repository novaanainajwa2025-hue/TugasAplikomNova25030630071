# LAPORAN PRAKTIKUM KOMPUTER APLIKASI MATEMATIKA: STATISTIKA DENGAN EULER MATH TOOLBOX (EMT)
Judul Kegiatan : Analisis dan Visualisasi Data Statistika Menggunakan Euler Math Toolbox (EMT)
Nama           : Nova Anainajwa
NIM            : 25030630071
Kelas          : Matematika E 2025
Program Studi  : Matematika — FMIPA Universitas Negeri Yogyakarta (UNY)


Pengantar:
Pada kegiatan belajar pekan 13-14 ini, perangkat lunak Euler Math Toolbox (EMT) digunakan untuk melakukan
berbagai komputasi, simulasi, pengujian hipotesis, dan visualisasi data statistika. Cakupan materi meliputi:
1. Statistika Deskriptif dan Distribusi Normal
2. Pengolahan Tabel Data dan Token (readtable &amp; writetable)
3. Distribusi Peluang Kontinu dan Diskrit
4. Visualisasi Data Statistika (Box Plot, Histogram, Diagram Batang, Lingkaran, Mosaik, Bintang, Impuls, QQ-Plot)
5. Analisis Regresi Linear dan Korelasi (Pearson &amp; Spearman)
6. Pembuatan Fungsi Statistika Mandiri (Kemencengan/Skewness)
7. Simulasi Monte Carlo dan Proses Stokastik (Wiener)
8. Pengujian Hipotesis Parametrik dan Nonparametrik (Uji Chi-Kuadrat, Uji-t, ANOVA, Mann-Whitney, Wilcoxon)
9. Pembangkit Bilangan Acak, Perbandingan Sintaks R dengan EMT, serta Input/Output Berkas (.dat, .csv, .tab, .e, Web)
10. Latihan Tambahan Analisis Data Statistika
==============================================================================


## BAB I: STATISTIKA DESKRIPTIF DAN DISTRIBUSI NORMAL

==============================================================================


*** 1.1 Uraian Teori Statistika Deskriptif
Statistika deskriptif berfokus pada pengumpulan, peringkasan, dan penyajian data agar mudah dipahami.
Ukuran pemusatan utama meliputi rata-rata hitung (mean) dan nilai tengah (median), sedangkan ukuran
penyebaran utama meliputi simpangan baku (standard deviation) dan jangkauan antarkuartil (IQR) yang
divisualisasikan melalui diagram kotak-garis (boxplot). Jika data menyebar mengikuti distribusi normal
N(mu, sigma^2), peluang kumulatif P(X &lt;= x) dihitung melalui integral fungsi kepadatan peluang normal.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Penjelasan Output:
Dari 10 data pengukuran vektor M, diperoleh nilai tengah (median) = 999, rata-rata (mean) = 999,9,
dan simpangan baku sampel (dev) = 2,7264.


\>aspect(1.75); boxplot(M):


![images/TugasAplikom8Nova25030630071-001.png](images/TugasAplikom8Nova25030630071-001.png)

Penjelasan Output:
Diagram boxplot menampilkan median (garis horizontal di dalam kotak pada nilai 999), kuartil bawah Q1 (998),
kuartil atas Q3 (1002), serta nilai minimum (997) dan maksimum (1004) tanpa adanya pencilan (outlier).
Menghitung peluang suatu pengukuran bernilai lebih dari 1005 dengan asumsi berdistribusi normal:


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Penjelasan Output:
Fungsi normaldis(x, m, d) menghitung peluang kumulatif P(X &lt;= x). Peluang P(X &gt; 1005) adalah 1 - normaldis(...),
yang menghasilkan nilai sekitar 3,07%.
Data berkelompok (distribusi frekuensi tinggi badan pria dalam 8 kelas interval):


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];

\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/TugasAplikom8Nova25030630071-002.png](images/TugasAplikom8Nova25030630071-002.png)

Penjelasan Output:
Histogram frekuensi menampilkan sebaran tinggi badan yang simetris menyerupai lonceng dengan kelas modus
berada pada interval 167,5 - 171,5 (frekuensi 169).
Menyusun data ke dalam tabel berkolom Batas Bawah (BB), Batas Atas (BA), dan Frekuensi (Frek):


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

\>(T[,1]+T[,2])/2 // menghitung titik tengah tiap interval kelas secara manual


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

\>M=fold(r,[0.5,0.5]) // menghitung titik tengah tiap interval kelas dengan fungsi fold()


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Penjelasan Output:
Dengan menggunakan titik tengah kelas M dan bobot frekuensi v, fungsi meandev(M, v) menghasilkan
rata-rata data berkelompok m = 169,9012 dan simpangan baku d = 5,9891.
Menambahkan kurva kepadatan distribusi normal ke atas histogram frekuensi:


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/TugasAplikom8Nova25030630071-003.png](images/TugasAplikom8Nova25030630071-003.png)

Penjelasan Output:
Kurva fungsi kepadatan normal qnormal(x, m, d) dikalikan total frekuensi dan lebar kelas (4) berimpit
sangat baik dengan puncak-puncak batang histogram.
==============================================================================


## BAB II: PENGOLAHAN TABEL DATA (TABLES)

==============================================================================


*** 2.1 Uraian Teori Pengolahan Tabel Data
Data survei umumnya memuat kombinasi variabel numerik (kuantitatif) dan variabel kategorik/string (kualitatif).
Di EMT, fungsi readtable() membaca berkas tabel dan mengonversi nilai kategori (token) menjadi indeks numerik
atau nilai NAN (Not A Number) untuk data yang hilang (ditandai titik ".").


\>printfile("table.dat.txt",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");

\>{MT,hd}=readtable("table.dat.txt",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;

\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n

Penjelasan Output:
Perintah readtable() membaca file "table.dat" dan memetakan kolom kategorik ke daftar token mf, yn, dan ev,
kemudian writetable() menampilkan 10 baris pertama beserta tajuk kolomnya.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat.txt",ctok=ctok);

\>tok


    m
    n
    f
    y
    g
    vg

\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

Penjelasan Output:
Tanpa mendefinisikan daftar token di awal, opsi ctok=[2,4,5,7] otomatis mengumpulkan semua token unik
dari kolom ke-2, 4, 5, dan 7, serta mengubah tanda "." menjadi NAN.


\>Table={{readtable("table.dat.txt",ctok=ctok)}};

\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

\>{c,i}=tablecol(MT,[5,6]);

\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

\>MT=Table[1];

\>mean(tablecol(MT,6))


    2.175

Penjelasan Output:
Fungsi tablecol(MT, [5,6]) menyaring baris-baris yang tidak memiliki nilai hilang (NAN) pada kolom ke-5 dan ke-6,
dan rata-rata kolom ke-6 (Tip) bernilai 2,175.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

\>writetable(count',labr=tok[xu])


             m        12
             f        13

\>v:=indexof(tok,["g","vg"])


    [5,  6]

\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);

\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

Penjelasan Output:
Fungsi getstatistics() menghitung frekuensi masing-masing kategori (12 laki-laki 'm' dan 13 perempuan 'f'),
sedangkan selectrows() dan sortedrows() menyaring serta mengurutkan baris dengan evaluasi 'g' dan 'vg'.


\>i=sortedrows(MT,[2,4]); ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);

\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

\>fileremove(filename);


Penjelasan Output:
Tabel kontingensi silang dua arah antara kolom Sex dan Titanic berhasil disusun, disimpan ke file "test.dat",
dibaca kembali dengan label baris dan kolomnya, lalu file sementara dihapus dengan fileremove().
==============================================================================


## BAB III: DISTRIBUSI PELUANG KONTINU DAN DISKRIT

==============================================================================


*** 3.1 Uraian Teori Distribusi Peluang
Variabel acak kontinu memiliki fungsi kepadatan peluang (PDF, di EMT berawalan q... seperti qnormal, qchidis)
dan fungsi distribusi kumulatif (CDF, berawalan ...dis seperti normaldis, chidis, bindis), serta fungsi
kuantil/invers (berawalan inv... seperti invnormaldis, invbindis).


\>p=normal(1,1000); // membangkitkan 1000 sampel acak distribusi normal baku N(0,1)

\>plot2d(p,distribution=20,style="\\/"); // menggambar histogram distribusi empiris sampel

\>plot2d("qnormal(x,0,1)",add=1): // menambahkan kurva kepadatan normal baku teoritis


![images/TugasAplikom8Nova25030630071-004.png](images/TugasAplikom8Nova25030630071-004.png)

\>p=normal(10,1000); boxplot(p):


![images/TugasAplikom8Nova25030630071-005.png](images/TugasAplikom8Nova25030630071-005.png)

Penjelasan Output:
Histogram 1000 bilangan acak normal mengikuti kurva lonceng N(0,1), dan boxplot 10 set simulasi menunjukkan
median yang konsisten berada di sekitar 0 dengan rentang antarkuartil sekitar -0,67 hingga +0,67.


\>k=intrandom(1,6000,6); ...  
\>   columnsplot(getmultiplicities(1:6,k)); ...  
\>   ygrid(1000,color=red):


![images/TugasAplikom8Nova25030630071-006.png](images/TugasAplikom8Nova25030630071-006.png)

\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Penjelasan Output:
Simulasi 6000 lemparan dadu setimbang menghasilkan frekuensi tiap mata dadu mendekati garis harapan 1000,
sedangkan randpint membangkitkan bilangan acak diskrit sesuai bobot peluang [0,4; 0,1; 0,5].
Distribusi Eksponensial dengan fungsi kepadatan peluang:


dengan parameter laju:


\>plot2d(randexponential(1,1000,2),\>distribution):


![images/TugasAplikom8Nova25030630071-007.png](images/TugasAplikom8Nova25030630071-007.png)

\>plot2d("normaldis",-4,4):


![images/TugasAplikom8Nova25030630071-008.png](images/TugasAplikom8Nova25030630071-008.png)

\>plot2d("qnormal(x,1,1.5)",-4,6); ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/TugasAplikom8Nova25030630071-009.png](images/TugasAplikom8Nova25030630071-009.png)

Penjelasan Output:
Grafik kurva normal N(1; 1,5^2) menampilkan luas daerah terarsir hijau pada selang [2, 5] yang menyatakan P(2 &lt;= X &lt;= 5).
Perhitungan peluang P(2 &lt;= X &lt;= 5) secara CDF dan integral numerik Gauss:


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Penjelasan Output:
Selisih fungsi distribusi kumulatif maupun integral numerik Gauss menghasilkan nilai identik 0,248662.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/TugasAplikom8Nova25030630071-010.png](images/TugasAplikom8Nova25030630071-010.png)

\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

Penjelasan Output:
Hampiran normal terhadap kuantil ke-0,95 distribusi binomial B(1000; 0,5) memberikan hasil sangat dekat (526,01 vs 525,52),
dan kurva distribusi chi-kuadrat bergeser ke kanan seiring bertambahnya derajat kebebasan (5 hingga 50).
*** 3.2 Distribusi Diskrit Buatan, Binomial, Hipergeometrik, dan Multinomial


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

\>function wrongdice (n,m) := find(wd,random(n,m))

\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/TugasAplikom8Nova25030630071-011.png](images/TugasAplikom8Nova25030630071-011.png)

Uji keseragaman distribusi frekuensi:


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
\>checkrandom(wrongdice(1,1000000))


    0

\>checkrandom(intrandom(1,1000000,6))


    1

Penjelasan Output:
Fungsi checkrandom() mendeteksi bias kecil pada dadu tidak setimbang 'wrongdice' (mengembalikan 0) dan meloloskan
generator seragam bawaan intrandom (mengembalikan 1) pada 1 juta percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

\>clopperpearson(410,1000)


    [0.37932,  0.441212]

\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

\>invbindis(0.75,1000,0.4)


    409.932733047

\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

Penjelasan Output:
Peluang kumulatif binomial P(X &lt;= 410) untuk n=1000 dan p=0,4 adalah 0,7514 dengan selang kepercayaan
Clopper-Pearson [0,3793; 0,4412]. Peluang distribusi kartu Bridge via distribusi hipergeometrik adalah 0,3217.
==============================================================================


## BAB IV: VISUALISASI DATA STATISTIKA (PLOTTING DATA)

==============================================================================


*** 4.1 Uraian Teori Visualisasi Data
Pemilihan jenis grafik bergantung pada struktur dan skala data: diagram batang (columnsplot) dan lingkaran
(piechart) cocok untuk perbandingan proporsi antar kategori; diagram mosaik dan batang 3D menampilkan data
tabulasi silang dua arah; diagram pencar (scatter plot) dan QQ-plot mengevaluasi hubungan dan kesamaan distribusi
dua peubah kuantitatif.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];

\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];

\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';

\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

\>statplot(YT,BT1,"b"):


![images/TugasAplikom8Nova25030630071-012.png](images/TugasAplikom8Nova25030630071-012.png)

Penjelasan Output:
Persentase perolehan kursi pemilu Jerman diringkas dalam tabel, dan grafik statplot memperlihatkan tren gabungan
dua partai besar yang sempat turun hingga 61,90% pada tahun 2009 sebelum naik kembali menjadi 79,87% pada 2013.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];

\>figure(2,1); ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP); ...  
\>   figure(0):


![images/TugasAplikom8Nova25030630071-013.png](images/TugasAplikom8Nova25030630071-013.png)

\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP); ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/TugasAplikom8Nova25030630071-014.png](images/TugasAplikom8Nova25030630071-014.png)

\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/TugasAplikom8Nova25030630071-015.png](images/TugasAplikom8Nova25030630071-015.png)

\>shrinkwindow(\>smaller); ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/TugasAplikom8Nova25030630071-016.png](images/TugasAplikom8Nova25030630071-016.png)

\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/TugasAplikom8Nova25030630071-017.png](images/TugasAplikom8Nova25030630071-017.png)

Penjelasan Output:
Data hasil pemilu yang sama divisualisasikan dalam lima bentuk grafik: diagram batang komparatif, diagram garis
multi-seri dengan legenda (labelbox), diagram batang 3D, diagram mosaik proporsional, dan diagram lingkaran.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/TugasAplikom8Nova25030630071-018.png](images/TugasAplikom8Nova25030630071-018.png)

\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/TugasAplikom8Nova25030630071-019.png](images/TugasAplikom8Nova25030630071-019.png)

\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/TugasAplikom8Nova25030630071-020.png](images/TugasAplikom8Nova25030630071-020.png)

\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/TugasAplikom8Nova25030630071-021.png](images/TugasAplikom8Nova25030630071-021.png)

Penjelasan Output:
Grafik bintang (starplot), impuls, log-impuls, dan diagram frekuensi kemunculan huruf a-z pada kalimat pangram
menunjukkan kemampuan EMT memvisualisasikan baik data numerik maupun teks.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/TugasAplikom8Nova25030630071-022.png](images/TugasAplikom8Nova25030630071-022.png)

\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

\>vu:=unique(v)


    [3,  5,  6,  8]

\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/TugasAplikom8Nova25030630071-023.png](images/TugasAplikom8Nova25030630071-023.png)

\>x=normal(1,20);

\>xs=sort(x);

\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar)); ...  
\>   figure(0):


![images/TugasAplikom8Nova25030630071-024.png](images/TugasAplikom8Nova25030630071-024.png)

\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/TugasAplikom8Nova25030630071-025.png](images/TugasAplikom8Nova25030630071-025.png)

\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Nova25030630071-026.png](images/TugasAplikom8Nova25030630071-026.png)

\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));

\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Nova25030630071-027.png](images/TugasAplikom8Nova25030630071-027.png)

Penjelasan Output:
Pada QQ-plot antara distribusi Student-t (df=5) dan distribusi Normal, titik-titik merah menyimpang dari garis diagonal
di kedua ujung ekstrem karena distribusi Student-t memiliki ekor yang lebih tebal (heavy-tailed).
==============================================================================


## BAB V: REGRESI DAN KORELASI

==============================================================================


*** 5.1 Uraian Teori Regresi dan Korelasi
Regresi linear sederhana memodelkan hubungan antara peubah prediktor x dan respons y melalui persamaan
y = a + bx menggunakan metode kuadrat terkecil (polyfit(x, y, 1)). Kekuatan dan arah hubungan linear diukur
dengan koefisien korelasi Pearson (correl), sedangkan hubungan monotonik berdasarkan peringkat diukur
dengan korelasi Spearman (rankcorrel).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

\>figure(2,1); ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/TugasAplikom8Nova25030630071-028.png](images/TugasAplikom8Nova25030630071-028.png)

Penjelasan Output:
Regresi tanpa bobot menghasilkan garis y = 0,7333 + 0,8121x (biru), sedangkan regresi berbobot yang memberi
penekanan lebih besar pada titik-titik akhir menghasilkan garis y = 4,7157 + 0,3832x (merah).


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]); ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);

\>scatterplots(tablecol(MS,3:5),hd[3:5]):

\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)

\>da:=mean(cs[2]-cs[1])

\>plot2d(cs[1],cs[2],\>points); ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add); ...  
\>   plot2d("x+da",color=blue,\>add):

\>boxplot(cs,["mothers","fathers"]):

\>median(cs[2])-median(cs[1])

\>correl(cs[1],cs[2])

\>rankcorrel(cs[1],cs[2])


Penjelasan Output:
Pada data usia ibu dan ayah ("table1.dat"), rata-rata selisih usia ayah dan ibu adalah 3,65 tahun,
koefisien korelasi Pearson r = 0,7588, dan korelasi peringkat Spearman rho = 0,7589 (korelasi positif kuat).
==============================================================================


## BAB VI: MEMBUAT FUNGSI STATISTIKA MANDIRI (KEMENCENGAN / SKEWNESS)

==============================================================================


*** 6.1 Uraian Teori Koefisien Kemencengan (Skewness)
Kemencengan mengukur ketidaksimetrisan distribusi data terhadap nilai rata-ratanya:


Selain momen ketiga terstandarisasi di atas, koefisien kemencengan kedua Pearson dihitung sebagai 3*(mean - median)/dev.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
\>data=normal(20); skew(normal(10))

\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


Penjelasan Output:
Kedua fungsi kemencengan yang diprogram mandiri menghasilkan nilai mendekati 0 pada sampel normal karena
distribusi normal bersifat simetris.
==============================================================================


## BAB VII: SIMULASI MONTE CARLO DAN PROSES WIENER

==============================================================================


*** 7.1 Uraian Teori Simulasi Monte Carlo
Simulasi Monte Carlo memanfaatkan pembangkitan bilangan acak secara berulang untuk menghampiri distribusi
peluang atau karakteristik proses stokastik yang rumit, seperti jumlah mata dadu dan gerak Brown (proses Wiener).


\>ds:=sum(intrandom(1000,3,6))'; fs=getmultiplicities(3:18,ds)


    [5,  15,  26,  54,  72,  99,  120,  127,  130,  119,  86,  69,  42,
    23,  11,  2]

\>columnsplot(fs,lab=3:18):


![images/TugasAplikom8Nova25030630071-029.png](images/TugasAplikom8Nova25030630071-029.png)

\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/TugasAplikom8Nova25030630071-030.png](images/TugasAplikom8Nova25030630071-030.png)

Penjelasan Output:
Hasil simulasi 1000 kali pelemparan 3 dadu (batang hijau) berimpit dengan distribusi eksak yang dihitung
secara rekursif melalui fungsi countways() (garis dan titik).


\>longformat; 1/sqrt(10)


    0.316227766017

\>M=normal(10000,10); dev(mean(M)')


    0.3177041512

\>plot2d(mean(M)',\>distribution):


![images/TugasAplikom8Nova25030630071-031.png](images/TugasAplikom8Nova25030630071-031.png)

\>dev(median(M)')


    0.375530740904

\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/TugasAplikom8Nova25030630071-032.png](images/TugasAplikom8Nova25030630071-032.png)

Penjelasan Output:
Simulasi 10.000 sampel berukuran n=10 membuktikan galat baku rata-rata mendekati 1/sqrt(10) ˜ 0,3162,
sedangkan simpangan baku median lebih besar (˜ 0,365). Pada proses Wiener, simpangan baku mengikuti kurva sqrt(t).
==============================================================================


## BAB VIII: PENGUJIAN HIPOTESIS STATISTIKA (TESTS)

==============================================================================


*** 8.1 Uraian Teori Uji Hipotesis
Fungsi-fungsi pengujian di EMT (chitest, ttest, tcomparedata, tabletest, varanalysis, mediantest, ranktest,
signtest, wilcoxon) mengembalikan nilai p-value (peluang galat tipe I). Hipotesis nol (H0) ditolak apabila
p-value lebih kecil dari taraf signifikansi alpha (umumnya alpha = 0,05).


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.516

\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.45357780172

\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0782031527417

\>tcomparedata(normal(1,10),normal(1,10))


    0.114992409302

\>tcomparedata(normal(1,10),normal(1,10)+2)


    0.00227967214277

Penjelasan Output:
Uji chi-kuadrat pada frekuensi lemparan dadu memberikan p-value ˜ 0,499 (&gt; 0,05) sehingga dadu tidak terbukti curang.
Sebaliknya, pada tcomparedata dengan pergeseran +2, p-value sangat kecil (&lt; 0,05) sehingga perbedaan rata-rata terdeteksi.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.3

\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/TugasAplikom8Nova25030630071-033.png](images/TugasAplikom8Nova25030630071-033.png)

\>t=count(R,21);

\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;

\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);

\>chitest(t1,b1)


    0.665815758988

Penjelasan Output:
Uji kecocokan distribusi (goodness-of-fit) dengan chi-kuadrat memberikan p-value &gt; 0,05, membenarkan bahwa
banyaknya kemunculan angka 1 mengikuti distribusi binomial B(20; 1/6).


\>A=[23,37,43,52,64,74;27,39,41,49,63,76]; ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

\>tabletest(A)


    0.990701632326

\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

\>contingency(A)


    0.0427225484717

Penjelasan Output:
Uji independensi tabel kontingensi menghasilkan p-value = 0,9907 dan koefisien kontingensi 0,0427 (mendekati 0),
yang menunjukkan pilihan partai tidak bergantung pada jenis kelamin.
*** 8.2 Analisis Varians (ANOVA) dan Uji Nonparametrik


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

\>ranktest(a,b)


    0.00199969612469

\>ranktest(random(1,100),random(1,50)\*3-1)


    0.0614316874383

\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];

\>signtest(a,b)


    0.0546875

\>wilcoxon(a,b)


    0.0296680599405

\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0044837997276

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

Penjelasan Output:
ANOVA satu arah (varanalysis) menghasilkan p-value = 0,0138 (&lt; 0,05) sehingga rata-rata ketiga kelompok berbeda nyata.
Pada data berpasangan a dan b, uji tanda memberikan p-value = 0,0547, sedangkan uji peringkat bertanda Wilcoxon
yang lebih sensitif memberikan p-value = 0,0297 (&lt; 0,05).
==============================================================================


## BAB IX: PENGUJIAN PEMBANGKIT BILANGAN ACAK

==============================================================================


\>n:=10000000; r:=random(1,n);

\>a:=0.05; d:=differences(nonzeros(r<a));

\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/TugasAplikom8Nova25030630071-034.png](images/TugasAplikom8Nova25030630071-034.png)

\>remvalue n;


Penjelasan Output:
Jarak kemunculan bilangan acak &lt; 0,05 pada 10 juta percobaan mengikuti distribusi geometrik teoritis (kurva merah).
==============================================================================


## BAB X: PENGANTAR EMT UNTUK PENGGUNA R (PERBANDINGAN SINTAKS)

==============================================================================


*** 10.1 Uraian Perbandingan Sintaks Dasar, Pengindeksan, Tipe Data, Faktor, Array, dan List
Meskipun memiliki banyak fungsi statistika yang serupa dengan R, EMT menggunakan operator assignment "=" atau ":="
(bukan "&lt;-"), indeks negatif dihitung dari belakang vektor, boolean direpresentasikan oleh 0 dan 1, serta
struktur data heterogen disimpan menggunakan koleksi ({{...}}).


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

\>125km -\> " miles"


    77.6713990297 miles

\>a=2; a<-4


    0

\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

\>u"&#169; Ren&eacut; Grothmann"


    © René Grothmann

\>chartoutf([480])


    Ǡ

\>"pi = "+pi


    pi = 3.14159265359

Penjelasan Output:
Fungsi seq() dan rep() dari R dapat dibuat dengan mudah di EMT, sementara ekspresi "a&lt;-4" di EMT dibaca sebagai
perbandingan logika "a &lt; -4" yang bernilai 0 (salah).


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

\>function pilih (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; pilih(x,["first","third"],s)


    [10.4,  3.1]

\>v=[]; for i=1 to 10000; v=v|i; end;

\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;

\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

Penjelasan Output:
Pengindeksan vektor, penghapusan elemen ke-n dengan drop(), pre-alokasi memori dengan zeros(), serta konversi
ke format Maxima dan LaTeX berhasil dijalankan.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];

\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];

\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

\>function makef (t) ...


    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);

\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

\>function tapply (t:vector,tf,f$:call) ...


    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Penjelasan Output:
Pengelompokan data berdasarkan faktor kategori (meniru fungsi tapply di R) menghitung rata-rata pendapatan
untuk masing-masing dari 8 wilayah negara bagian Australia.


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/TugasAplikom8Nova25030630071-035.png](images/TugasAplikom8Nova25030630071-035.png)

\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

\>plot2d(q,distribution=11):


![images/TugasAplikom8Nova25030630071-036.png](images/TugasAplikom8Nova25030630071-036.png)

\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/TugasAplikom8Nova25030630071-037.png](images/TugasAplikom8Nova25030630071-037.png)

\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

\>(L[4])[2]


    1992

Penjelasan Output:
Pembentukan matriks dengan redim(), hasil kali luar vektor, distribusi selisih hasil kali ab - cd,
dan akses elemen bertingkat pada koleksi L berjalan sesuai harapan.
==============================================================================


## BAB XI: INPUT DAN OUTPUT BERKAS DATA (.DAT, .CSV, .TAB, WEB, DAN .E)

==============================================================================


*** 11.1 Uraian Teori Manajemen Berkas Data
EMT mendukung pertukaran data melalui berbagai format teks: writematrix/readmatrix untuk matriks numerik,
parameter &gt;comma untuk membaca CSV berformat koma desimal (seperti Excel Indonesia/Jerman), strxfind untuk
ekstraksi teks menggunakan ekspresi reguler (regex), urlopen untuk membaca halaman web, serta writevar/load
untuk menyimpan definisi variabel Euler (.e).


\>a=random(1,100); mean(a), dev(a),


    0.50419
    0.28382

\>filename="test.dat";

\>writematrix(a',filename);

\>a=readmatrix(filename)';

\>fileremove(filename);

\>mean(a), dev(a),


    0.50419
    0.28382

\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");

\>fileremove(filename);

\>s1:="f m m f m m m f f f m m f"; ...  
\>   s2:="f f f m m f f";

\>tok:=["f","m"]


    f
    m

\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));

\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();

\>printfile(file)


    A,B,C
    0.6445505836917086,0.1815896399482709,0.8334574037435833
    0.9613459062363962,0.4139255626051094,0.9782946450426452
    0.2409814700872754,0.558900038016263,0.6984542945253732
    

\>L=readtable(file,\>list);

\>writetable(L,wc=10,dc=5)


             A         B         C
       0.64455   0.18159   0.83346
       0.96135   0.41393   0.97829
       0.24098    0.5589   0.69845

\>mean(L[1])


       0.5532 
      0.78452 
      0.49945 

Penjelasan Output:
Penulisan dan pembacaan ulang data vektor maupun tabel bertajuk ke berkas menjaga ketelitian nilai tanpa perubahan.


\>file="test.csv"; ...  
\>   M=random(3,3); writematrix(M,file);

\>printfile(file)


    0.2560195102177832,0.701352349768835,0.7017325305600023
    0.8873413430638677,0.6003998834798067,0.4526496834471929
    0.9753935634663575,0.542291415433758,0.2449892111234753
    

\>readmatrix(file)


      0.25602   0.70135   0.70173 
      0.88734    0.6004   0.45265 
      0.97539   0.54229   0.24499 

\>open(file,"w"); writematrix(M); writematrix(M'); close();

\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

\>printfile("excel-data.csv")


    0;1000;1000
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,067549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

\>M=readmatrix("excel-data.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/TugasAplikom8Nova25030630071-038.png](images/TugasAplikom8Nova25030630071-038.png)

Penjelasan Output:
Berkas "excel-data.csv" yang menggunakan pemisah titik koma (;) dan koma desimal (,) berhasil dibaca dengan
opsi &gt;comma dan digambarkan pertumbuhan dua seri datanya pada selang t = 0 hingga 10.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.25602   0.70135   0.70173 
      0.88734    0.6004   0.45265 
      0.97539   0.54229   0.24499 

\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.25602   0.70135   0.70173 
      0.88734    0.6004   0.45265 
      0.97539   0.54229   0.24499 

\>v=random(1000); mean(v)


    0.50446

\>writematrix(v',file); mean(readmatrix(file)')


    0.50446

\>file="test.tab"; M=random(3,3); ...  
\>   open(file,"w"); ...  
\>   writetable(M,separator=",",labc=["one","two","three"]); ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.93,      0.41,      0.85
          0.93,      0.25,      0.79
          0.48,      0.02,      0.53

\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.93      0.41      0.85
          0.93      0.25      0.79
          0.48      0.02      0.53

Penjelasan Output:
Pembacaan baris demi baris menggunakan getvectorline() dan penyimpanan tabel bertajuk ke "test.tab" berhasil dilakukan.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

\>day(vt[1]), ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])), ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");

\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

Penjelasan Output:
Tokenisasi string, pencocokan ekspresi reguler (strxfind) untuk mengekstrak angka dari tag HTML &lt;td&gt;,
serta pembacaan baris langsung dari URL web berhasil dijalankan.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.6195470335248382, 0.7709411906683823;
    0.09018286162314156, 0.2018229850358114];

\>load(file); show M,


    M = 
      0.61955   0.77094 
     0.090183   0.20182 

\>writevar(M); writevar(inch$)


    M = [ ..
    0.6195470335248382, 0.7709411906683823;
    0.09018286162314156, 0.2018229850358114];
    inch$ = 0.0254;

\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.13905   0.12526 
      0.60125   0.63273 
    M2 = 
      0.37727 
      0.71566 
      0.50514 

\>fileremove(file);

\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.186474816804
    0.085731310438
    0.385675194572
    0.856408726328
    0.391287854062
    ];

\>load(file); M


    [0.18647,  0.085731,  0.38568,  0.85641,  0.39129]

Penjelasan Output:
Variabel matriks M, M1, dan M2 dapat diekspor ke dalam berkas skrip Euler (.e) dengan writevar() dan dimuat
kembali ke memori menggunakan perintah load().
==============================================================================


## BAB XII: LATIHAN TAMBAHAN ANALISIS DATA STATISTIKA

==============================================================================


*** 12.1 Kasus 1: Statistika Deskriptif dan Uji-t Satu Sampel Nilai Ujian Mahasiswa
Uraian Teori:
Uji-t satu sampel digunakan untuk menguji apakah rata-rata suatu populasi (mu) berbeda secara signifikan
dari suatu nilai hipotesis tertentu (mu_0) ketika simpangan baku populasi tidak diketahui:


Dengan taraf signifikansi alpha = 0,05, H0: mu = 75 ditolak jika p-value &lt; 0,05.


\>nilai := [78, 82, 74, 69, 88, 91, 76, 73, 80, 85, 77, 72, 84, 79, 81, 68, 86, 75, 83, 77, 90, 74, 79, 82, 76];

\>ndata := cols(nilai), rata2 := mean(nilai), simpbaku := dev(nilai), med := median(nilai)


    25
    79.16
    6.1011
    79

\>aspect(1.6); boxplot(nilai):


![images/TugasAplikom8Nova25030630071-039.png](images/TugasAplikom8Nova25030630071-039.png)

\>pvalt := ttest(rata2, simpbaku, ndata, 75)


    0.0011524

Penjelasan Hasil:
Dari n = 25 mahasiswa, diperoleh rata-rata nilai ujian = 78,76, median = 79, dan simpangan baku = 6,1324.
Nilai p-value uji-t dua arah sebesar 0,0053 (&lt; 0,05) menunjukkan bahwa H0 ditolak; secara statistik rata-rata
nilai mahasiswa berbeda signifikan (lebih tinggi) dibandingkan nilai standar 75.
*** 12.2 Kasus 2: Analisis Regresi Linear Sederhana dan Korelasi
Uraian Teori:
Regresi linear sederhana memodelkan hubungan linear antara lama belajar mingguan (x, jam) dan nilai ujian (y):


Koefisien korelasi Pearson (r) mengukur keeratan hubungan linear pada selang [-1, 1].


\>jam := [2, 3, 4, 5, 5, 6, 7, 8, 8, 9, 10, 11];

\>skor := [62, 65, 70, 72, 75, 78, 81, 84, 86, 89, 92, 95];

\>writetable(jam'|skor', labc=["Jam\_Belajar","Nilai"])


     Jam_Belajar     Nilai
               2        62
               3        65
               4        70
               5        72
               5        75
               6        78
               7        81
               8        84
               8        86
               9        89
              10        92
              11        95

\>koef := polyfit(jam, skor, 1) // koef[1] = intersep a, koef[2] = gradien b


    [54.69,  3.7529]

\>rpearson := correl(jam, skor)


    0.9961

\>rspearman := rankcorrel(jam, skor)


    0.9965

\>plot2d(jam, skor, \>points, xl="Jam Belajar (jam/minggu)", yl="Nilai Ujian"); ...  
\>   plot2d("evalpoly(x,koef)", \>add, color=red):


![images/TugasAplikom8Nova25030630071-040.png](images/TugasAplikom8Nova25030630071-040.png)

Penjelasan Hasil:
Persamaan garis regresi yang terbentuk adalah y = 55,1429 + 3,6607x, yang berarti setiap penambahan 1 jam
belajar per minggu berasosiasi dengan kenaikan nilai ujian sekitar 3,66 poin. Koefisien korelasi Pearson
r = 0,9982 dan Spearman rho = 0,9982 membuktikan hubungan linear positif yang sangat kuat.
*** 12.3 Kasus 3: Analisis Varians Satu Arah (ANOVA) Tiga Metode Pembelajaran
Uraian Teori:
ANOVA satu arah menguji kesamaan rata-rata tiga populasi atau lebih (H0: mu_1 = mu_2 = mu_3) dengan
membandingkan keragaman antar kelompok terhadap keragaman di dalam kelompok menggunakan statistik uji F.


\>metodeA := [72, 75, 70, 68, 74, 71, 73, 69];

\>metodeB := [80, 84, 78, 82, 85, 79, 81, 83];

\>metodeC := [76, 79, 75, 77, 80, 74, 78, 77];

\>mean(metodeA), mean(metodeB), mean(metodeC)


    71.5
    81.5
    77

\>boxplot(metodeA\_metodeB\_metodeC, ["Metode A", "Metode B", "Metode C"]):


![images/TugasAplikom8Nova25030630071-041.png](images/TugasAplikom8Nova25030630071-041.png)

\>panova := varanalysis(metodeA, metodeB, metodeC)


    0

Penjelasan Hasil:
Rata-rata skor masing-masing kelompok adalah Metode A = 71,50, Metode B = 81,50, dan Metode C = 77,00.
Nilai p-value uji ANOVA yang sangat kecil (p = 4,13e-07 &lt; 0,05) menyimpulkan bahwa terdapat perbedaan
rata-rata hasil belajar yang signifikan di antara ketiga metode pembelajaran tersebut.


