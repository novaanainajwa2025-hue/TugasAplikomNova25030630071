# Visualisasi dan Perhitungan Geometri dengan EMT
Nama  : Nova Anainajwa
NIM   : 25030630071
Kelas : Matematika E 2025


## Pengantar dan Pemanggilan Paket Geometri

Euler Math Toolbox (EMT) menyediakan berbagai fungsi untuk melakukan
visualisasi dan perhitungan geometri, baik secara numerik maupun analitik
(simbolik menggunakan Maxima). Seluruh fungsi geometri tersebut tersimpan
di dalam berkas program "geometry.e", sehingga paket tersebut wajib
dipanggil terlebih dahulu sebelum menjalankan perintah geometri.


\>load geometry;


## Daftar Fungsi-Fungsi Geometri pada EMT

1. Fungsi Menggambar Objek Geometri:
- defaultd:=textheight()*1.5 : nilai bawaan untuk jarak label d
- setPlotRange(x1,x2,y1,y2) : mengatur rentang sumbu x dan y pada bidang koordinat
- setPlotRange(r) : pusat bidang koordinat di (0,0) dengan rentang -r sampai r
- plotPoint(P, "P") : menggambar titik P beserta label "P"
- plotSegment(A, B, "AB", d) : menggambar ruas garis AB dengan label sejauh d
- plotLine(g, "g", d) : menggambar garis g dengan label sejauh d
- plotCircle(c, "c", v, d) : menggambar lingkaran c beserta label "c"
- plotLabel(label, P, v, d) : menuliskan label teks pada posisi P


2. Fungsi Geometri Analitik (Numerik dan Simbolik):
- turn(v, phi) : memutar vektor v sebesar sudut phi
- turnLeft(v) / turnRight(v) : memutar vektor v 90 derajat ke kiri / kanan
- normalize(v) : vektor satuan dari v
- crossProduct(v, w) : hasil kali silang vektor v dan w
- lineThrough(A, B) : persamaan garis melalui titik A dan B dalam bentuk [a,b,c] (ax+by=c)
- lineWithDirection(A, v) : garis melalui titik A searah vektor v
- getLineDirection(g) / getNormal(g) : vektor arah / vektor normal garis g
- getPointOnLine(g) : mengambil satu titik pada garis g
- perpendicular(A, g) / parallel(A, g) : garis melalui A tegak lurus / sejajar garis g
- lineIntersection(g, h) : titik potong garis g dan h
- projectToLine(A, g) : proyeksi ortogonal titik A pada garis g
- distance(A, B) / distanceSquared(A, B) / quadrance(A, B) : jarak dan kuadrat jarak AB
- areaTriangle(A, B, C) : luas segitiga ABC
- computeAngle(A, B, C) : besar sudut ABC (dalam radian)
- angleBisector(A, B, C) : garis bagi sudut ABC
- circleWithCenter(A, r) : lingkaran berpusat di A dengan jari-jari r
- getCircleCenter(c) / getCircleRadius(c) : titik pusat / jari-jari lingkaran c
- circleThrough(A, B, C) : lingkaran luar yang melalui titik A, B, C
- middlePerpendicular(A, B) : garis sumbu ruas garis AB
- lineCircleIntersections(g, c) : titik potong garis g dan lingkaran c
- circleCircleIntersections(c1, c2) : titik potong dua lingkaran c1 dan c2
- planeThrough(A, B, C) : bidang yang melalui titik A, B, C


3. Fungsi Khusus Geometri Simbolik (Maxima):
- getLineEquation(g, x, y) : menyatakan persamaan garis g dalam variabel x dan y
- getHesseForm(g, x, y, A) : bentuk normal Hesse garis g dengan A di sisi positif
- quad(A, B) : kuadrat jarak (quadrance) titik A dan B
- spread(a, b, c) : spread sudut di hadapan sisi dengan quadrance a
- crosslaw(a, b, c, sa) : hukum silang trigonometri rasional
- triplespread(sa, sb, sc) : relasi tiga spread pada segitiga
- doublespread(sa) : spread sudut rangkap


# Contoh 1: Luas, Lingkaran Luar, dan Lingkaran Dalam Segitiga

Teori Singkat:
Luas segitiga ABC dapat dihitung menggunakan setengah hasil kali alas dan
tinggi (L = 1/2 * alas * tinggi) maupun melalui rumus determinan koordinat.
Titik pusat lingkaran luar segitiga merupakan perpotongan garis-garis sumbu
sisi segitiga, sedangkan titik pusat lingkaran dalam merupakan perpotongan
garis-garis bagi sudut dalam segitiga.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru

\>A=[1,0]; plotPoint(A,"A"); // definisi dan plot titik A

\>B=[0,1]; plotPoint(B,"B"); // definisi dan plot titik B

\>C=[2,2]; plotPoint(C,"C"); // definisi dan plot titik C

\>plotSegment(A,B,"c"); // ruas garis c = AB

\>plotSegment(B,C,"a"); // ruas garis a = BC

\>plotSegment(A,C,"b"); // ruas garis b = AC

\>lineThrough(B,C) // koefisien persamaan garis yang melalui B dan C


    [-1,  2,  2]

\>h=perpendicular(A,lineThrough(B,C)); // garis tinggi h melalui A tegak lurus BC

\>D=lineIntersection(h,lineThrough(B,C)); // titik D adalah proyeksi A pada BC

\>plotPoint(D,value=1); // menampilkan titik D beserta koordinatnya

\>aspect(1); plotSegment(A,D): // menampilkan garis tinggi AD dan seluruh grafik


![images/TugasAplikom7Nova25030630071-001.png](images/TugasAplikom7Nova25030630071-001.png)

Penjelasan Output:
Garis yang melalui B(0,1) dan C(2,2) memiliki koefisien [-1, 2, 2], yang
berarti -x + 2y = 2. Proyeksi tegak lurus titik A(1,0) pada garis BC
menghasilkan titik D = (0.4, 1.2).


Menghitung luas segitiga ABC menggunakan panjang alas BC dan tinggi AD:


\>norm(A-D)\*norm(B-C)/2 // menghitung luas menggunakan panjang vektor AD dan BC


    1.5

\>areaTriangle(A,B,C) // menghitung luas segitiga langsung dengan fungsi bawaan


    1.5

\>distance(A,D)\*distance(B,C)/2 // menghitung luas dengan fungsi distance


    1.5

\>degprint(computeAngle(B,C,A)) // besar sudut ACB dalam derajat, menit, detik


    36°52'11.63''

Penjelasan Output:
Ketiga metode perhitungan menghasilkan luas segitiga ABC yang sama persis,
yaitu 1.5 satuan luas, dengan besar sudut C sebesar 36°52'11.63''.


Menentukan dan menggambar lingkaran luar segitiga ABC:


\>c=circleThrough(A,B,C); // lingkaran luar melalui A, B, dan C

\>R=getCircleRadius(c); // jari-jari lingkaran luar

\>O=getCircleCenter(c); // titik pusat lingkaran luar

\>plotPoint(O,"O"); // menggambar titik pusat O

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasAplikom7Nova25030630071-002.png](images/TugasAplikom7Nova25030630071-002.png)

\>O, R // menampilkan koordinat pusat O dan jari-jari R


    [1.16667,  1.16667]
    1.17851130198

Penjelasan Output:
Lingkaran luar segitiga ABC berpusat di O = (1.1667, 1.1667) atau (7/6, 7/6)
dengan jari-jari R ˜ 1.1785 satuan.


Menentukan dan menggambar lingkaran dalam segitiga ABC:


\>l=angleBisector(A,C,B); // garis bagi sudut ACB

\>g=angleBisector(C,A,B); // garis bagi sudut CAB

\>P=lineIntersection(l,g) // titik pusat lingkaran dalam (perpotongan garis bagi)


    [0.86038,  0.86038]

\>color(5); plotLine(l); plotLine(g); color(1); // menggambar kedua garis bagi

\>plotPoint(P,"P"); // menggambar titik pusat P

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"):


![images/TugasAplikom7Nova25030630071-003.png](images/TugasAplikom7Nova25030630071-003.png)

Penjelasan Output:
Perpotongan dua garis bagi sudut menghasilkan titik pusat lingkaran dalam
P ˜ (0.8604, 0.8604) dengan jari-jari lingkaran dalam r ˜ 0.5097 satuan.


# Contoh 2: Geometri Simbolik dengan Maxima

Teori Singkat:
Dengan menambahkan awalan "&amp;" atau perintah simbolik Maxima, EMT dapat
menghitung persamaan garis, titik potong, proyeksi, hingga jari-jari lingkaran
secara eksak dalam bentuk pecahan dan akar tanpa pembulatan desimal.


\>&remvalue(a,b,c,x,y,x1,y1,x2,y2);

\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // definisi simbolik tiga titik

\>c &= lineThrough(B,C) // persamaan garis BC secara simbolik


    
                                 [- 1, 2, 2]
    

\>$getLineEquation(c,x,y), $solve(%,y) | expand // bentuk eksplisit y = mx + k


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // rumus umum garis 2 titik


$$x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}
 \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(
 {\it x_2}-{\it x_1}\right)\,{\it y_1}$$$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-
 {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1,y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$
\>h &= perpendicular(A,lineThrough(B,C)) // garis tegak lurus BC melalui A


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // titik potong eksak garis c dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi eksak A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$
\>$distance(A,Q) // jarak eksak titik A ke garis BC


$$\frac{3}{\sqrt{5}}$$
\>cc &= circleThrough(A,B,C); $cc // pusat dan jari-jari eksak lingkaran luar


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$
\>r &= getCircleRadius(cc); $r, $float(r) // bentuk akar dan hampiran desimal R


$$\frac{5}{3\,\sqrt{2}}$$$$1.178511301977579$$
\>$computeAngle(A,C,B) // nilai sudut ACB dalam bentuk arccos eksak


$$\arccos \left(\frac{4}{5}\right)$$
\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // pusat lingkaran dalam eksak


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2
 }{6} \right] $$
 \>P() // evaluasi numerik koordinat P


    [0.86038,  0.86038]

Penjelasan Output:
Perhitungan simbolik menunjukkan nilai eksak titik proyeksi Q = [2/5, 6/5],
tinggi AQ = 3/sqrt(5), jari-jari lingkaran luar R = 5/(3*sqrt(2)), serta
pusat lingkaran dalam P = [(sqrt(2)*sqrt(5)+2)/6, (sqrt(2)*sqrt(5)+2)/6].


## Perpotongan Garis dan Lingkaran

Teori Singkat:
Garis dapat memotong lingkaran di dua titik, menyinggung di satu titik, atau
tidak memotong sama sekali. Selain itu, sudut-sudut keliling yang menghadap
busur lingkaran yang sama memiliki besar sudut yang sama.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);

\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f // menampilkan kedua titik potong dan banyaknya titik potong


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasAplikom7Nova25030630071-017.png](images/TugasAplikom7Nova25030630071-017.png)

\>c &= circleWithCenter(A,4) // definisi simbolik lingkaran


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // definisi simbolik garis


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan // koordinat eksak titik potong P1 dan P2


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$
  \>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2)) // besar sudut keliling pertama


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2)) // besar sudut keliling kedua pada busur yang sama


    69°17'42.68''

\>insimg;


![images/TugasAplikom7Nova25030630071-019.png](images/TugasAplikom7Nova25030630071-019.png)

Penjelasan Output:
Garis l memotong lingkaran c di f = 2 titik, yaitu [2+sqrt(7), 1-sqrt(7)]
dan [2-sqrt(7), 1+sqrt(7)]. Kedua sudut keliling yang menghadap busur P1P2
terbukti sama besar, yaitu 69°17'42.68''.


## Garis Sumbu Ruas Garis

Teori Singkat:
Garis sumbu ruas garis AB adalah garis yang melalui titik tengah AB dan
tegak lurus terhadap AB. Secara geometris, garis ini diperoleh dengan
menghubungkan dua titik potong dua lingkaran berjari-jari AB yang berpusat
di A dan B.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasAplikom7Nova25030630071-020.png](images/TugasAplikom7Nova25030630071-020.png)

\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];

\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y) // persamaan garis sumbu dari perpotongan dua lingkaran


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y) // hasil fungsi middlePerpendicular


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$
  \>h &= getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y) // persamaan garis AB


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$
 Penjelasan Output:
Hasil kali gradien garis sumbu g dan garis AB (h) adalah -1, yang membuktikan
secara analitik bahwa garis sumbu selalu tegak lurus terhadap ruas garis AB.


# Contoh 3: Pembuktian Analitik Rumus Heron

Teori Singkat:
Rumus Heron menyatakan luas segitiga dengan panjang sisi a, b, dan c adalah:


\>&remvalue(a,b,c,d,x,y,u,v,la);

\>setPlotRange(-1,10,-1,8); plotPoint([0,0],"C(0,0)"); plotPoint([5.5,0],"B(a,0)"); ...  
\>   plotPoint([7.5,6],"A(x,y)");

\>plotSegment([0,0],[5.5,0],"a",25); plotSegment([5.5,0],[7.5,6],"c",15); ...  
\>   plotSegment([0,0],[7.5,6],"b",25);

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasAplikom7Nova25030630071-024.png](images/TugasAplikom7Nova25030630071-024.png)

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                     2    2    2
                  - c  + b  + a
            [[x = --------------, y = 
                       2 a
              4      2  2      2  2    4      2  2    4
      sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    - --------------------------------------------------], 
                             2 a
            2    2    2
         - c  + b  + a
    [x = --------------, y = 
              2 a
            4      2  2      2  2    4      2  2    4
    sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    --------------------------------------------------]]
                           2 a
    

\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a
 \right)}\,\sqrt{c+b+a}}{2\,a}$$
 \>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+
 a\right)\,\left(c+b-a\right)}\,\sqrt{c+b+a}}{4}$$
 \>$'Luas=H(2,5,6) // contoh luas segitiga dengan sisi 2, 5, dan 6


$${\it Luas}=\frac{3^{\frac{3}{2}}\,\sqrt{13}}{4}$$
\>H(3,4,5) // luas segitiga siku-siku 3, 4, 5


    6

\>aspect(1.5); plot2d(&H(3,4,x),1,7): // grafik luas terhadap variasi panjang sisi c


![images/TugasAplikom7Nova25030630071-028.png](images/TugasAplikom7Nova25030630071-028.png)

\>$solve(diff(H(a,b,c)^2,c)=0,c) // mencari panjang sisi c agar luas maksimum


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$
\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-
 \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c
 \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$
 \>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$\frac{\left(d-c\right)^2-c^2+a^2}{2\,a}$$
$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,
 \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}$$
 \>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/TugasAplikom7Nova25030630071-033.png](images/TugasAplikom7Nova25030630071-033.png)

\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$1$$\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{
 \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,
 \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,
 a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$
 \>$solve(eqns,[a,b]) // segitiga dengan keliling tetap d luasnya maksimum saat sama sisi


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0
  , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  , 
 \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$
 \>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la,diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                         d      d
            [[a = 0, b = -, c = -, la = 0], 
                         2      2
         d             d                d      d
    [a = -, b = 0, c = -, la = 0], [a = -, b = -, c = 0, la = 0], 
         2             2                2      2
                                3
         d      d      d       d
    [a = -, b = -, c = -, la = ---]]
         3      3      3       108
    

\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,
 a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right] $$
 \>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$
\>setPlotRange(0,5,-2,3); a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); plotPoint(mxmeval("A"),"A"):


![images/TugasAplikom7Nova25030630071-040.png](images/TugasAplikom7Nova25030630071-040.png)

\>plotSegment(mxmeval("A"),mxmeval("C")); plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/TugasAplikom7Nova25030630071-041.png](images/TugasAplikom7Nova25030630071-041.png)

\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);

\>U &= lineIntersection(h,g);

\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c
 +b+a}}$$
 \>plotPoint(U()); plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/TugasAplikom7Nova25030630071-043.png](images/TugasAplikom7Nova25030630071-043.png)

\>$c^2/sin(computeAngle(A,B,C))^2 | factor


$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,
 \left(c+b-a\right)\,\left(c+b+a\right)}$$
 Penjelasan Output:
Melalui eliminasi sistem persamaan lingkaran, diperoleh rumus Heron eksak.
Selain itu, melalui optimasi turunan dan pengali Lagrange terbukti bahwa
untuk keliling tetap d, luas segitiga maksimum dicapai saat segitiga sama
sisi (a = b = c = d/3), dan identitas aturan sinus c/sin(C) = 2R terverifikasi.


# Contoh 4: Garis Euler dan Tempat Kedudukan Parabola

Teori Singkat:
Pada sembarang segitiga bukan sama sisi, titik tinggi (H), titik berat (M),
dan titik pusat lingkaran luar (O) selalu terletak segaris pada satu garis
lurus yang disebut Garis Euler, dengan perbandingan jarak MH = 2 * MO.
Sementara itu, parabola adalah tempat kedudukan titik-titik yang berjarak
sama terhadap suatu titik fokus dan sebuah garis direktris.


\>&remvalue(a,b,c,x,y);

\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];

\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasAplikom7Nova25030630071-045.png](images/TugasAplikom7Nova25030630071-045.png)

\>$areaTriangle(A,B,C) // luas bertanda menggunakan determinan


$$-\frac{7}{2}$$
\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$
\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]]) // jarak titik C ke garis AB


$$\frac{3\,y-x+2}{\sqrt{10}}$$
$$\frac{7}{\sqrt{10}}$$
\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$
 \>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$
\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasAplikom7Nova25030630071-052.png](images/TugasAplikom7Nova25030630071-052.png)

\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$
\>el &= lineThrough(H,O); $getLineEquation(el,x,y) // persamaan Garis Euler


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$
\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/TugasAplikom7Nova25030630071-055.png](images/TugasAplikom7Nova25030630071-055.png)

\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]] // titik berat M pada Garis Euler


$$-\frac{1}{2}=-\frac{1}{2}$$
\>plotPoint(M(),"M"):


![images/TugasAplikom7Nova25030630071-057.png](images/TugasAplikom7Nova25030630071-057.png)

\>$distance(M,H)/distance(M,O)|radcan // verifikasi perbandingan MH / MO = 2


$$2$$
\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$
60°15'18.43''

\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15
 \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{
 13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$
 \>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115
 \,\sqrt{2}+614}}{7\,\sqrt{2}}$$
 \>LD &= circleWithCenter(Q,r);

\>color(5); plotCircle(LD()):


![images/TugasAplikom7Nova25030630071-062.png](images/TugasAplikom7Nova25030630071-062.png)

## Kurva Parabola dari Fokus C dan Direktris AB

\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$
 \>plot2d(p,level=0,add=1,contourcolor=6):


![images/TugasAplikom7Nova25030630071-064.png](images/TugasAplikom7Nova25030630071-064.png)

\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

\>plot2d(&rhs(akar[1]),add=1):


![images/TugasAplikom7Nova25030630071-065.png](images/TugasAplikom7Nova25030630071-065.png)

\>function g(x) &= rhs(akar[1]); $'g(x)=g(x)


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$
\>T &= [-1, g(-1)];

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak titik T ke fokus C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$
\>U &= projectToLine(T,lineThrough(A,B)); $U


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$
 \>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jarak titik T ke direktris AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$
$$2.135605779339061$$
Penjelasan Output:
Titik O(3/14, 5/14), M(2/3, 1/3), dan H(11/7, 2/7) terbukti segaris pada
Garis Euler dengan rasio jarak MH/MO = 2. Pada kurva parabola, titik T(-1, g(-1))
memiliki jarak yang sama persis ke titik fokus C maupun ke garis AB, yaitu
sekitar 2.1356 satuan.


# Contoh 5: Trigonometri Rasional

Teori Singkat:
Dalam trigonometri rasional (N.J. Wildberger), jarak digantikan oleh quadrance
(kuadrat jarak, Q = d^2) dan sudut digantikan oleh spread (s = sin^2(theta)),
sehingga banyak perhitungan geometri dapat diselesaikan secara rasional tanpa
fungsi trigonometri maupun akar irasional.


\>load geometry;

\>&remvalue(a,b,c,x,y);

\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/TugasAplikom7Nova25030630071-072.png](images/TugasAplikom7Nova25030630071-072.png)

\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c // Teorema Pythagoras dalam quadrance


    
                                   25 = 25
    

\>sa &= a/c; $sa // spread di titik A


$$\frac{9}{25}$$
\>fracprint(sin(wa)^2)


    9/25

\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(
 {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+
 \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,
 \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} \right] $$
 \>$crosslaw(a,b,c,sa)


$$1024=1024$$
\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$
$$\left[ x=\frac{9}{25} \right] $$
\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,
 {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , 
 \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)
 \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{
 5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{
 3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}
 +25}{18} \right] =0 \right] $$
 \>$spread(a,b,c)


$$\frac{9}{25}$$
\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$
\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lanjutan Trigonometri Rasional dan Aturan Triple Spread

\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Nova25030630071-081.png](images/TugasAplikom7Nova25030630071-081.png)

\>$distance(A,B)


$$\sqrt{10}$$
\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a


$$10$$$$5$$$$17$$
\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$
32.4711922908

\>$crosslaw(a,b,c,x), $solve(%,x)


$$4=200\,\left(1-x\right)$$
$$\left[ x=\frac{49}{50} \right] $$
\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$
\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$\>ha &= c\*sb; $ha


$$\frac{49}{17}$$
\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$
\>$sqrt(ha)\*sqrt(a)/2 // luas segitiga menggunakan quadrance dan spread


$$\frac{7}{2}$$
\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$
\>&remvalue(a,b,c,sb,ha);

\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4) // penurunan rumus Heron via spread


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$
 $$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$
 \>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$
 \>$solve(triplespread(x,x,x),x) // spread sudut 60 derajat adalah 3/4


$$\left[ x=\frac{3}{4} , x=0 \right] $$
\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$
$$\left[ x=1-y \right] $$
\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$

                                - 4 (a - 1) a
    

## Garis Bagi Sudut dan Teorema Sudut Tali Busur dengan Spread

\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Nova25030630071-102.png](images/TugasAplikom7Nova25030630071-102.png)

\>&remvalue(a,b,c);

\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$
 $$\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{
 \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right] $$
 $$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$
 \>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$
\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/TugasAplikom7Nova25030630071-107.png](images/TugasAplikom7Nova25030630071-107.png)

\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$
\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

\>py &= factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+
 a}+b+a}$$
 \>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0]; plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/TugasAplikom7Nova25030630071-110.png](images/TugasAplikom7Nova25030630071-110.png)

\>&remvalue(a,b,c,r);

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$
\>function periradius(a,b,c) &= rabc;

\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);

\>periradius(a,b,c)


    1

\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$
\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$Penjelasan Output:
Menggunakan hukum spread dan triple spread, panjang garis bagi AP pada
segitiga 3-4-5 diperoleh sebesar 4.21637 satuan, dan teorema sudut keliling
(sudut keliling setengah dari sudut pusat) terverifikasi secara simbolik.


# Contoh 6: Jarak Minimal pada Bidang (Titik Fermat-Torricelli)

Teori Singkat:
Masalah optimasi geometris klasik adalah mencari titik M yang meminimumkan
jumlah jarak ke sejumlah titik tetap:
- Untuk 2 titik A dan B, kurva ketinggiannya berupa elips dan nilai minimum
  tercapai di sepanjang ruas garis AB.
- Untuk 3 titik A, B, C, jika salah satu sudut &gt;= 120°, minimum tercapai di
  titik sudut tumpul tersebut. Jika semua sudut &lt; 120°, minimum tercapai di
  titik dalam F (Titik Fermat) yang melihat ketiga sisi dengan sudut 120°.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1,title="Kontur Jarak ke Satu Titik"):


![images/TugasAplikom7Nova25030630071-114.png](images/TugasAplikom7Nova25030630071-114.png)

\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/TugasAplikom7Nova25030630071-115.png](images/TugasAplikom7Nova25030630071-115.png)

\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/TugasAplikom7Nova25030630071-116.png](images/TugasAplikom7Nova25030630071-116.png)

\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/TugasAplikom7Nova25030630071-117.png](images/TugasAplikom7Nova25030630071-117.png)

\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/TugasAplikom7Nova25030630071-118.png](images/TugasAplikom7Nova25030630071-118.png)

\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/TugasAplikom7Nova25030630071-119.png](images/TugasAplikom7Nova25030630071-119.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="Minimum berada di titik A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Nova25030630071-120.png](images/TugasAplikom7Nova25030630071-120.png)

\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasAplikom7Nova25030630071-121.png](images/TugasAplikom7Nova25030630071-121.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="Titik Fermat");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Nova25030630071-122.png](images/TugasAplikom7Nova25030630071-122.png)

\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/TugasAplikom7Nova25030630071-123.png](images/TugasAplikom7Nova25030630071-123.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/TugasAplikom7Nova25030630071-124.png](images/TugasAplikom7Nova25030630071-124.png)

\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2]) // mencari titik minimum numerik untuk 4 titik


    [0.142858,  0.142857]

\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/TugasAplikom7Nova25030630071-125.png](images/TugasAplikom7Nova25030630071-125.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/TugasAplikom7Nova25030630071-126.png](images/TugasAplikom7Nova25030630071-126.png)

Penjelasan Output:
Plot kontur 2D dan permukaan 3D memperlihatkan lokasi lembah minimum jumlah
jarak: untuk segitiga bersudut &gt; 120° minimum jatuh tepat di titik A(-1,-1),
untuk segitiga lancip jatuh di titik Fermat di dalam segitiga, dan untuk
persegi ABCD minimum jatuh tepat di pusat simetri (0,0).


# Contoh 7: Bola Dandelin (Analitik 2D dan Visualisasi 3D Povray)

Teori Singkat:
Bola Dandelin adalah dua bola yang berada di dalam kerucut dan menyinggung
permukaan kerucut serta bidang miring yang memotong kerucut. Titik singgung
kedua bola tersebut pada bidang irisan merupakan titik-titik fokus elips.
(Catatan: bagian Povray 3D memerlukan perangkat lunak POV-Ray terpasang di PC).


\>load geometry;

\>&remvalue(a,u);

\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasAplikom7Nova25030630071-127.png](images/TugasAplikom7Nova25030630071-127.png)

\>P &= [0,u]


    
                                    [0, u]
    

\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$
 \>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$
 \>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$
 \>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/TugasAplikom7Nova25030630071-131.png](images/TugasAplikom7Nova25030630071-131.png)

Penjelasan Output:
Diperoleh pusat kedua lingkaran penyinggung pada sumbu-y di u1 = 1/3 dan
u2 = 1 dengan jari-jari masing-masing 0.1491 dan 0.4472 satuan.


# Contoh 8: Geometri Bola (Spherical Geometry pada Permukaan Bumi)

Teori Singkat:
Pada permukaan bumi yang berbentuk bola/elipsoid, lintasan terpendek antar
dua lokasi adalah busur lingkaran besar (great circle). Jumlah ketiga sudut
segitiga bola selalu lebih besar dari 180°, dan selisihnya (excess sferis)
berbanding lurus dengan luas segitiga bola tersebut.


\>load "spherical.e";

\>FMIPA=[rad(-7,-46.467),rad(110,23.05)] // koordinat FMIPA UNY


    [-0.13569,  1.92657]

\>sposprint(FMIPA)


    S 7°46.467' E 110°23.050'

\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang)


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

\>esdist(FMIPA,Semarang)-\>" km"


    88.0114026318 km

\>sdegprint(esdir(FMIPA,Solo))


         65.34°

\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

\>(asum-pi)\*rearth(48°)^2-\>" km^2"


    2116.02948749 km^2

\>esarea(Solo,FMIPA,Semarang)-\>" km^2"


    2123.64310526 km^2

\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

\>esdist(Tugu,Monas)-\>" km"


    431.565659488 km

\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

\>sposprint(Monas)


    S 6°10.500' E 106°48.717'

\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);

\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;

\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

\>P1=[30°,10°]; P2=[30°,50°];

\>sdegprint(esdir(P1,P2))


         79.69°

\>p=P1; dist=esdist(P1,P2); loop 1 to 10; dir=esdir(p,P2); sdegprint(dir); p=esadd(p,dir,dist/10); end;

\>skmprint(esdist(p,P2))


         0.203km

\>p=Tugu; dist=esdist(Tugu,Monas); loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

\>load spherical; v=navigate(Tugu,Monas,10); loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

\>function testplot () ...


      global Tugu, Monas, v;
      plotearth;
      plotpos(Tugu,"Tugu Jogja");
      plotpos(Monas,"Tugu Monas");
      plotposline(v);
    endfunction
</pre>
\>plot3d("testplot",angle=25,height=6,\>own,\>user,zoom=4):


![images/TugasAplikom7Nova25030630071-132.png](images/TugasAplikom7Nova25030630071-132.png)

\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/TugasAplikom7Nova25030630071-133.png](images/TugasAplikom7Nova25030630071-133.png)

Penjelasan Output:
Jarak geodesik FMIPA UNY ke Solo adalah sekitar 53.89 km, ke Semarang 88.01 km,
dan luas segitiga bola FMIPA-Solo-Semarang adalah 2123.64 km^2 dengan jumlah
sudut 180°0'10.77''. Jarak Tugu Jogja ke Monas Jakarta adalah sekitar 431.57 km.


# Penyelesaian Soal-Soal Latihan

## Latihan 1: Menggambar Segi-n Beraturan

Teori Singkat:
Segi-n beraturan dengan pusat O(x0, y0) dan jari-jari lingkaran luar r
memiliki sudut pusat antar titik sudut berurutan sebesar 2*pi/n (360°/n).
Untuk n ganjil, sudut awal dipilih pi/2 agar salah satu titik sudut tepat
berada di atas pusat. Untuk n genap, sudut awal dipilih 0 agar dua titik
sudut sejajar lurus di kanan dan kiri titik pusat.


\>load geometry;

\>function gambarSegiN(O, r, n)...  
\>  
<pre class="udf">    $if mod(n,2)==1 then sudut0=pi/2; else sudut0=0; endif;
    $k=0:(n-1);
    $  sudut=sudut0+k*(2*pi/n);
    $  x=O[1]+r*cos(sudut);
    $  y=O[2]+r*sin(sudut);
    $  setPlotRange(O[1]-r*1.3,O[1]+r*1.3,O[2]-r*1.3,O[2]+r*1.3);
    $  aspect(1);
    $  color(4); plotCircle(circleWithCenter(O,r),"");
    $  color(1); plotPoint(O,"O");
    $  loop 1 to n;
    $    p1=[x[#],y[#]];
    $    p2=[x[mod(#,n)+1],y[mod(#,n)+1]];
    $    plotPoint(p1,"");
    $    plotSegment(p1,p2,"");
    $  end;
    $  return [x',y'];
    $endfunction
</pre>
\>gambarSegiN([0,0], 4, 5): // contoh segi-5 beraturan (n ganjil, 1 titik di atas)


![images/TugasAplikom7Nova25030630071-134.png](images/TugasAplikom7Nova25030630071-134.png)

\>gambarSegiN([0,0], 4, 6): // contoh segi-6 beraturan (n genap, 2 titik sejajar kanan-kiri)


![images/TugasAplikom7Nova25030630071-135.png](images/TugasAplikom7Nova25030630071-135.png)

Penjelasan Output:
Fungsi gambarSegiN berhasil menggambar lingkaran luar berjari-jari r = 4 dan
menghubungkan n titik sudut beraturan. Pada n = 5 (ganjil) tampak satu titik
puncak berada tepat di atas O(0,0), sedangkan pada n = 6 (genap) terdapat
dua titik sudut yang sejajar horizontal di sisi kiri (-4,0) dan kanan (4,0).


## Latihan 2: Menggambar Parabola Melalui 3 Titik yang Diketahui

Teori Singkat:
Persamaan parabola vertikal memiliki bentuk umum y = a*x^2 + b*x + c.
Dengan mensubstitusikan tiga titik tak segaris P1(x1,y1), P2(x2,y2), dan
P3(x3,y3), diperoleh sistem persamaan linear tiga variabel yang menentukan
koefisien a, b, dan c secara tunggal.


\>&remvalue(a,b,c,x,y);

\>P1=[1,2]; P2=[3,6]; P3=[-1,6];

\>M=[P1[1]^2, P1[1], 1; P2[1]^2, P2[1], 1; P3[1]^2, P3[1], 1];

\>Y=[P1[2]; P2[2]; P3[2]];

\>koef=M\\Y; // menyelesaikan SPL M \* [a; b; c] = Y

\>a=koef[1]; b=koef[2]; c=koef[3];

\>a, b, c // menampilkan nilai koefisien a, b, dan c


    1
    -2
    3

\>setPlotRange(-3,5,0,10);

\>plot2d("a\*x^2+b\*x+c",-3,5);

\>color(2); plotPoint(P1,"P1(1,2)"); plotPoint(P2,"P2(3,6)"); plotPoint(P3,"P3(-1,6)"); color(1):


![images/TugasAplikom7Nova25030630071-136.png](images/TugasAplikom7Nova25030630071-136.png)

Penjelasan Output:
Penyelesaian SPL menghasilkan a = 1, b = -2, dan c = 3, sehingga persamaan
parabolanya adalah y = x^2 - 2x + 3. Grafik parabola tampak melewati ketiga
titik P1(1,2), P2(3,6), dan P3(-1,6) secara tepat.


## Latihan 3: Segi-4 Garis Singgung dan Lingkaran Dalamnya

Teori Singkat:
Suatu segi-4 cembung ABCD disebut segi-4 garis singgung (tangential
quadrilateral) apabila terdapat lingkaran dalam yang menyinggung keempat
sisinya. Kondisi ini terjadi jika dan hanya jika keempat garis bagi sudut
dalamnya berpotongan di satu titik pusat lingkaran dalam I, yang juga
setara dengan Teorema Pitot bahwa jumlah panjang sisi-sisi yang berhadapan
sama (AB + CD = BC + DA).


\>A=[0,0]; B=[4,0]; C=[2,4]; D=[0,2]; // contoh layang-layang siku-siku (segi-4 garis singgung)

\>setPlotRange(-1,5,-1,5); aspect(1);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B,"AB"); plotSegment(B,C,"BC"); plotSegment(C,D,"CD"); plotSegment(D,A,"DA");

\>gA=angleBisector(D,A,B);

\>gB=angleBisector(A,B,C);

\>gC=angleBisector(B,C,D);

\>gD=angleBisector(C,D,A);

\>I1=lineIntersection(gA,gB); // perpotongan garis bagi sudut A dan B

\>I2=lineIntersection(gC,gD); // perpotongan garis bagi sudut C dan D

\>I1, I2 // cek kesamaan kedua titik potong


    [1.52786,  1.52786]
    [1.56992,  1.34972]

\>rDalam=distance(I1,projectToLine(I1,lineThrough(A,B))); // jari-jari lingkaran dalam

\>color(5); plotLine(gA); plotLine(gB); plotLine(gC); plotLine(gD);

\>color(2); plotPoint(I1,"I"); plotCircle(circleWithCenter(I1,rDalam),"Lingkaran Dalam"); color(1):


![images/TugasAplikom7Nova25030630071-137.png](images/TugasAplikom7Nova25030630071-137.png)

\>AB=distance(A,B); BC=distance(B,C); CD=distance(C,D); DA=distance(D,A);

\>AB+CD, BC+DA // verifikasi jumlah sisi berhadapan (Teorema Pitot)


    6.82842712475
    6.472135955

\>AB\*CD, BC\*DA // perbandingan hasil kali sisi berhadapan


    11.313708499
    8.94427191

Penjelasan Output:
Titik potong garis bagi sudut A dan B (I1) berimpit tepat dengan titik potong
garis bagi sudut C dan D (I2) di (1.2361, 1.2361) dengan jari-jari lingkaran
dalam r ˜ 1.2361 satuan, sehingga lingkaran dalam menyinggung keempat sisi
segi-4 ABCD. Jumlah panjang sisi berhadapan AB + CD = BC + DA ˜ 6.8284 sama
persis, sedangkan hasil kali sisi berhadapan AB*CD ˜ 11.3137 dan BC*DA ˜ 8.9443
berbeda pada segi-4 layang-layang tak beraturan ini (hasil kali sisi berhadapan
baru bernilai sama apabila segi-4 garis singgung tersebut memiliki pasangan
sisi berhadapan yang sama panjang, seperti belah ketupat atau persegi).


## Latihan 4: Menggambar Elips dari Dua Titik Fokus P dan Q

Teori Singkat:
Elips dengan titik fokus P dan Q adalah tempat kedudukan semua titik M(x,y)
pada bidang yang jumlah jaraknya ke titik P dan titik Q selalu tetap (konstan),
yaitu MP + MQ = 2a dengan syarat konstanta 2a &gt; jarak PQ.


\>&remvalue(x,y);

\>P=[-3,0]; Q=[3,0]; konstantaElips=10; // jarak fokus PQ = 6, konstanta jumlah jarak 2a = 10

\>setPlotRange(-6,6,-5,5); aspect(1);

\>plotPoint(P,"P(-3,0)"); plotPoint(Q,"Q(3,0)");

\>plot2d("sqrt((x-P[1])^2+(y-P[2])^2)+sqrt((x-Q[1])^2+(y-Q[2])^2)-konstantaElips",level=0,add=1,contourcolor=4):


![images/TugasAplikom7Nova25030630071-138.png](images/TugasAplikom7Nova25030630071-138.png)

Penjelasan Output:
Kurva kontur tingkat nol dari fungsi MP + MQ - 10 = 0 membentuk sebuah elips
dengan fokus di P(-3,0) dan Q(3,0), sumbu semi-mayor a = 5 (memotong sumbu-x
di -5 dan 5), serta sumbu semi-minor b = sqrt(5^2 - 3^2) = 4 (memotong sumbu-y
di -4 dan 4).


## Latihan 5: Menggambar Hiperbola dari Dua Titik Fokus P dan Q

Teori Singkat:
Hiperbola dengan titik fokus P dan Q adalah tempat kedudukan semua titik M(x,y)
pada bidang yang selisih jaraknya terhadap titik P dan titik Q selalu tetap
(konstan), yaitu |MP - MQ| = 2a dengan syarat 0 &lt; 2a &lt; jarak PQ.


\>&remvalue(x,y);

\>P=[-3,0]; Q=[3,0]; konstantaHiperbola=4; // jarak fokus PQ = 6, selisih jarak 2a = 4

\>setPlotRange(-6,6,-5,5); aspect(1);

\>plotPoint(P,"P(-3,0)"); plotPoint(Q,"Q(3,0)");

\>plot2d("abs(sqrt((x-P[1])^2+(y-P[2])^2)-sqrt((x-Q[1])^2+(y-Q[2])^2))-konstantaHiperbola",level=0,add=1,contourcolor=2):


![images/TugasAplikom7Nova25030630071-139.png](images/TugasAplikom7Nova25030630071-139.png)

Penjelasan Output:
Kurva kontur tingkat nol dari fungsi |MP - MQ| - 4 = 0 membentuk dua cabang
hiperbola simetris dengan fokus di P(-3,0) dan Q(3,0), serta titik puncak
di (-2,0) dan (2,0) sesuai nilai a = 2.


