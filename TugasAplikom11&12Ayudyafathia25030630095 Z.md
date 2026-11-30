# Visualisasi dan Perhitungan Geometri dengan EMT
Euler Math Tools menyediakan beberapa fungsi untuk visualisasi dan perhitungan geometri, baik
secara numerik maupun analitik (menggunakan Maxima).
Fungsi-fungsi visualisasi dan perhitungan geometri tersebut disimpan dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum menggunakan
fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Geometri numerik dan simbolik.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk menggambar objek geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r  
  plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"  
  plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi geometri analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh. ax+by=c.  
  lineWithDirection(A,v): garis melalui A searah vektor v  
  getLineDirection(g): vektor arah (gradien) garis g  
  getNormal(g): vektor normal (tegak lurus) garis g  
  getPointOnLine(g):  titik pada garis g  
  perpendicular(A, g):  garis melalui A tegak lurus garis g  
  parallel (A, g):  garis melalui A sejajar garis g  
  lineIntersection(g, h):  titik potong garis g dan h  
  projectToLine(A, g):   proyeksi titik A pada garis g  
  distance(A, B):  jarak titik A dan B  
  distanceSquared(A, B):  kuadrat jarak A dan B  
  quadrance(A, B): kuadrat jarak A dan B  
  areaTriangle(A, B, C):  luas segitiga ABC  
  computeAngle(A, B, C):   besar sudut &lt;ABC  
  angleBisector(A, B, C): garis bagi sudut &lt;ABC  
  circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r  
  getCircleCenter(c):  pusat lingkaran c  
  getCircleRadius(c):  jari-jari lingkaran c  
  circleThrough(A,B,C):  lingkaran melalui A, B, C  
  middlePerpendicular(A, B): titik tengah AB  
  lineCircleIntersections(g, c): titik potong garis g dan lingkran c  
  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
  planeThrough(A, B, C):  bidang melalui titik A, B, C  

Fungsi-fungsi khusus untuk geometri simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada  
  sisi positif (kanan/atas) garis  
  quad(A,B): kuadrat jarak AB  
  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)^2 dengan  
  alpha sudut yang menghadap sisi a.  
  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi a, b, c.  
  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk suatu segitiga  
  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, dan Lingkaran Dalam Segitiga

Untuk menggambar objek geometri, langkah pertama adalah menentukan rentang sumbu koordinat.
Semua objek geometri akan digambar pada satu bidang koordinat hingga didefinisikan
bidang koordinat baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Selanjutnya, tentukan tiga titik dan gambarkan.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Kemudian gambar ketiga ruas garis.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi geometri juga dapat digunakan untuk membuat garis dan lingkaran.
Format garis adalah [a,b,c], yang menyatakan garis dengan
persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis tegak lurus BC yang melalui A.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Tentukan titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambarkan hasilnya.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain untuk menghitung luas segitiga ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Sudut di titik C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Selanjutnya, lingkaran luar segitiga.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


Tampilkan koordinat pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16666666667,  1.16666666667]
    1.17851130198

Selanjutnya, gambar lingkaran dalam segitiga ABC. Pusat lingkaran dalam merupakan
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.860379610028,  0.860379610028]

Tambahkan semua objek ke gambar.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC. Adakah hubungan antara luas kedua lingkaran tersebut
dengan luas segitiga ABC?


## Penyelesaian Latihan (Contoh 1)

Segitiga yang digunakan: A(1,0), B(0,1), C(2,2). Pusat lingkaran dalam
P=(0.860379610028,0.860379610028), dan jari-jari r=0.509653732104.
1. Titik singgung lingkaran dalam dengan sisi AB, BC, dan CA diperoleh
   dengan memproyeksikan P ke masing-masing garis sisi.


\>tAB=projectToLine(P,lineThrough(A,B));

\>tBC=projectToLine(P,lineThrough(B,C));

\>tCA=projectToLine(P,lineThrough(C,A));

\>tAB,tBC,tCA


Output: T_AB=(0.5,0.5), T_BC=(0.632455532,1.316227766),
        T_CA=(1.316227766,0.632455532).
Penjelasan: projectToLine menghasilkan kaki proyeksi tegak lurus dari P
ke garis sisi, yaitu titik singgung lingkaran dalam.
2. Gambar segitiga yang titik sudutnya ketiga titik singgung tersebut.


\>setPlotRange(-0.5,2.5,-0.5,2.5);

\>plotPoint(tAB,"T\_AB"); plotPoint(tBC,"T\_BC"); plotPoint(tCA,"T\_CA");

\>plotSegment(tAB,tBC); plotSegment(tBC,tCA); plotSegment(tCA,tAB);

\>aspect(1):


Output: segitiga dengan ketiga titik sudut T_AB, T_BC, T_CA.
Penjelasan: segitiga ini merupakan segitiga singgung (contact triangle),
bukan segitiga sama sisi; dua sisi yang berdekatan dengan T_AB dan T_CA
memiliki panjang sama, sekitar 0.826905.
3. Hitung luas segitiga singgung.


\>areaTriangle(tAB,tBC,tCA)


Output: sekitar 0.32434165.
Penjelasan: areaTriangle menghitung luas dari koordinat ketiga titik.
4. Periksa bahwa garis bagi sudut ketiga juga melalui pusat lingkaran dalam.


\>l3=angleBisector(A,B,C);

\>distance(P,projectToLine(P,l3))


Output: 0 (atau sangat mendekati 0 secara numerik).
Penjelasan: P merupakan perpotongan garis bagi sudut dari dua sudut,
dan garis bagi sudut ketiga juga melewati P berdasarkan sifat incenter.
5. Gambar jari-jari lingkaran dalam dari P ke sisi AB.


\>U=projectToLine(P,lineThrough(A,B));

\>plotPoint(P,"P"); plotPoint(U,"U"); plotSegment(P,U,"r");

\>distance(P,U)


Output: r sekitar 0.509653732104.
Penjelasan: ruas PU tegak lurus AB dan panjangnya sama dengan jari-jari.
6. Luas lingkaran luar dan lingkaran dalam, lalu bandingkan dengan luas ABC.


\>R=getCircleRadius(circleThrough(A,B,C));

\>r=getCircleRadius(circleWithCenter(P,distance(P,projectToLine(P,lineThrough(A,B)))));

\>pi\*R^2, pi\*r^2, areaTriangle(A,B,C)


Output: luas lingkaran luar sekitar 4.36332313, luas lingkaran dalam sekitar
0.816, dan luas segitiga ABC=1.5.
Penjelasan: luas lingkaran luar lebih besar daripada luas segitiga,
sedangkan luas lingkaran dalam lebih kecil. Hubungan luas segitiga dengan
lingkaran dalam adalah L= r*s, dengan s setengah keliling segitiga.
Pada segitiga ini, s=(AB+BC+CA)/2.


# Contoh 2: Geometri Simbolik

Kita dapat melakukan perhitungan geometri eksak dan simbolik menggunakan Maxima.


File geometry.e menyediakan fungsi yang sama (dan lebih banyak lagi) di Maxima. Pada bagian ini kita menggunakan perhitungan simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi garis dan lingkaran bekerja seperti fungsi Euler,
tetapi menghasilkan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                            [- 1, 2, 2]
    

Persamaan garis dapat diperoleh dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c

\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)

\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)

\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                             [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                                2  6
                                               [-, -]
                                                5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC

\>$distance(A,Q) // jarak AQ

\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C

\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari

\>$computeAngle(A,C,B) // nilai <ACB

\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB

\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut

\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.860379610028,  0.860379610028]

## Titik Potong Garis dan Lingkaran

Tentu saja, kita juga dapat menentukan titik potong garis dengan lingkaran, serta lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Titik potong garis dengan lingkaran menghasilkan dua titik dan
jumlah titik potong.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


Hal yang sama dilakukan di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                             [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                             [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


Selanjutnya, kita melakukan hal yang sama di Maxima dengan koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan titik-titik potong cukup rumit. Namun, kita dapat
menyederhanakannya dengan menyelesaikan persamaan terhadap y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


Hasil ini sama dengan persamaan garis sumbu, yang dihitung
dengan cara yang berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)

\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


Perhatikan bahwa hasil kali gradien garis g dan h adalah:


Artinya, kedua garis tersebut saling tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi a, b, dan c adalah:


Rumus tersebut juga dapat ditulis dalam bentuk lain:


Untuk membuktikannya, misalkan C(0,0), B(a,0), dan A(x,y), dengan b=AC dan c=AB. Luas segitiga
ABC adalah


Nilai y diperoleh dengan menyelesaikan sistem persamaan:


\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                    2    2    2                4      2  2      2  2    4      2  2    4
                 - c  + b  + a         sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
           [[x = --------------, y = - --------------------------------------------------], 
                      2 a                                     2 a
                               2    2    2              4      2  2      2  2    4      2  2    4
                            - c  + b  + a       sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
                       [x = --------------, y = --------------------------------------------------]]
                                 2 a                                   2 a
    

Extract the solution y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)

\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


Segitiga siku-siku merupakan kasus yang sudah dikenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Terlihat bahwa segitiga ini memiliki luas maksimum
dengan dua sisi 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


Kasus umum juga berlaku.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


Sekarang kita cari himpunan titik yang memenuhi b+c=d, untuk suatu konstanta d.
Himpunan tersebut diketahui berbentuk elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


Bentuk fungsi dari hasil tersebut.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


Sekarang kita dapat menggambar himpunan tersebut. Sisi b berubah dari 1 sampai 4. Hasilnya
adalah elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


Kita dapat memeriksa persamaan umum elips tersebut, yaitu


where (xm,ym) is the center, and u and v are the half axes.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


Dapat dilihat bahwa tinggi, sehingga luas segitiga, maksimum
ketika x=0. Jadi, luas segitiga dengan a+b+c=d maksimum jika segitiga tersebut
sama sisi. Kita akan membuktikannya secara analitik.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


Diperoleh beberapa nilai minimum yang berkaitan dengan segitiga yang salah satu sisinya 0, serta
solusi a=b=c=d/3.


\>$solve(eqns,[a,b])


Metode Lagrange juga dapat digunakan untuk memaksimumkan H(a,b,c)^2 dengan syarat a+b+c=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                         d      d                d             d
            [[a = 0, b = -, c = -, la = 0], [a = -, b = 0, c = -, la = 0], 
                         2      2                2             2
                                                                                            3
                                      d      d                       d      d      d       d
                                 [a = -, b = -, c = 0, la = 0], [a = -, b = -, c = -, la = ---]]
                                      2      2                       3      3      3       108
    

Kita dapat membuat plot dari situasi tersebut. 


Pertama, tentukan titik-titik dalam Maxima.


\>A &= at([x,y],sol[2]); $A

\>B &= [0,0]; $B, C &= [a,0]; $C


Kemudian tentukan rentang plot dan gambarkan titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


Gambarkan ruas-ruas garis.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


Hitung garis sumbu dalam Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Kemudian tentukan pusat lingkaran.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


Tambahkan hasil tersebut ke plot.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


Dengan geometri, kita memperoleh rumus sederhana


untuk jari-jari. Kita dapat memeriksanya menggunakan Maxima. Maxima akan memfaktorkan hasil
tersebut jika dikuadratkan.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari segitiga yang bukan segitiga sama sisi. Garis ini
merupakan garis penting yang melalui beberapa titik khusus pada segitiga, antara lain
triangle, including the orthocenter, the circumcenter, the centroid, the Exeter point and
pusat lingkaran sembilan titik pada segitiga.


Sebagai demonstrasi, kita hitung dan gambar garis Euler pada sebuah segitiga.


Pertama, definisikan titik sudut segitiga di Euler menggunakan definisi yang dapat ditampilkan
dalam ekspresi simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek geometri, siapkan area plot dan tambahkan titik-titik ke dalamnya.
Semua objek geometri ditambahkan ke plot yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


Berikut luas segitiga menggunakan rumus determinan. Hasilnya
harus diambil nilai mutlaknya.


\>$areaTriangle(A,B,C)


Kita dapat menghitung koefisien garis sisi c.


\>c &= lineThrough(A,B)


    
                                           [- 1, 3, - 2]
    

Persamaan garis tersebut juga dapat diperoleh.


\>$getLineEquation(c,x,y)


Untuk bentuk Hesse, kita perlu menentukan titik yang
berada pada sisi positif garis. Substitusi titik tersebut menghasilkan
jarak positif ke garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


Sekarang hitung lingkaran luar ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)

\>O &= getCircleCenter(LL); $O


Gambarkan lingkaran dan pusatnya. Cu dan U bersifat simbolik. Kita menghitung nilainya
these expressions for Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


Kita dapat menghitung titik potong garis tinggi segitiga ABC (yaitu
titik ortosenter) secara numerik menggunakan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


Sekarang kita dapat menghitung garis Euler segitiga.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


Add it to our plot.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


Titik berat seharusnya terletak pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]

\>plotPoint(M(),"M"): // titik berat


Teori menyatakan MH=2*MO. Gunakan radcan untuk menyederhanakan dan memeriksanya.


\>$distance(M,H)/distance(M,O)|radcan


Fungsi geometri juga mencakup perhitungan sudut.


\>$computeAngle(A,C,B), degprint(%())


    60°15'18.43''

Persamaan pusat lingkaran dalam cukup rumit.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


Selanjutnya, hitung ekspresi jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r

\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Tambahkan hasil tersebut ke plot.


\>color(5); plotCircle(LD()):


## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


Persamaan ini seharusnya dapat dinyatakan sebagai fungsi, tetapi solver bawaan Maxima
hanya dapat menemukan solusi jika persamaan dikuadratkan. Akibatnya,
diperoleh satu solusi palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah


maxima: akar[1]


Jika solusi pertama ditambahkan ke plot, terlihat bahwa kurva tersebut merupakan tempat kedudukan yang dicari.
Secara teori, kurva tersebut adalah parabola yang diputar.


\>plot2d(&rhs(akar[1]),add=1):

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas

\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C

\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 

\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


Ternyata jarak T ke C sama dengan jarak T ke AB. Pilih titik T lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Materi ini terinspirasi dari ceramah N.J. Wildberger. Dalam bukunya "Divine Proportions", Wildberger
mengusulkan penggantian konsep jarak dan sudut klasik dengan quadrance dan spread.
Dengan konsep tersebut, fungsi trigonometri dapat dihindari pada banyak contoh sehingga
perhitungan tetap "rasional".


Berikut diperkenalkan konsep tersebut dan beberapa masalah diselesaikan. Perhitungan simbolik
dilakukan dengan Maxima, meskipun keunggulan utama trigonometri rasional adalah bahwa
perhitungannya dapat dilakukan dengan kertas dan pensil. Anda dapat memeriksa hasilnya
tanpa komputer.


Perhitungan simbolik rasional sering menghasilkan bentuk sederhana. Sebaliknya,
trigonometri klasik dapat menghasilkan ekspresi rumit yang hanya dapat dievaluasi menjadi
nilai pendekatan numerik.


\>load geometry;


Untuk pengantar, digunakan segitiga siku-siku dengan perbandingan
sisi 3, 4, dan 5 yang terkenal. Perintah berikut merupakan
perintah Euler untuk menggambar geometri bidang yang terdapat pada file Euler
"geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


Tentu saja,


dengan wa merupakan sudut di A. Cara biasa untuk menghitung sudut ini adalah menggunakan
fungsi invers sinus. Hasilnya berupa sudut yang sulit dituliskan secara eksak dan hanya dapat
ditampilkan dalam bentuk pendekatan.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal tersebut.


Konsep pertama dalam trigonometri rasional adalah quadrance, yang
menggantikan jarak. Sebenarnya, nilai tersebut adalah kuadrat jarak. Dalam
the bagian ini, a, b, dan c menyatakan quadrance sisi-sisi segitiga.


Dengan demikian, teorema Pythagoras menjadi a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                              25 = 25
    

Konsep kedua adalah spread. Spread mengukur besar bukaan
antara garis. Nilainya 0 jika garis sejajar dan 1 jika garis tegak lurus. Spread merupakan
kuadrat sinus sudut antara dua garis.


Spread garis AB dan AC pada gambar di atas didefinisikan sebagai


dengan a dan c merupakan quadrance sisi-sisi segitiga siku-siku yang salah satu sudutnya di A..


\>sa &= a/c; $sa


Nilai ini lebih mudah dihitung daripada sudut. Namun,
sifat penjumlahan sudut tidak dapat digunakan secara langsung.


Tentu saja, kita dapat mengubah nilai pendekatan sudut wa menjadi
spread dan ditampilkan sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum cosinus dalam trigonometri klasik diterjemahkan menjadi "cross law" berikut.


Di sini a, b, dan c adalah quadrance sisi segitiga, sedangkan sa merupakan spread di
sudut A. Sisi a berhadapan dengan sudut A.


Hukum ini telah diimplementasikan dalam file geometry.e yang dimuat ke Euler.


\>$crosslaw(aa,bb,cc,saa)


Untuk kasus ini, diperoleh


\>$crosslaw(a,b,c,sa)


Gunakan cross law untuk mencari spread di A. Caranya,
susun cross law menggunakan quadrance a, b, dan c, lalu selesaikan terhadap
spread sa yang belum diketahui.


You can do this by hand easily, but I use Maxima. Tentu saja, we get
sama dengan hasil sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


Kita telah mengetahui hal ini. Definisi spread merupakan kasus khusus
dari crosslaw.


Kita juga dapat menyelesaikan untuk a, b, dan c umum. Hasilnya adalah rumus
untuk menghitung spread sudut segitiga berdasarkan
quadrance ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


Hasil tersebut dapat dijadikan fungsi. Fungsi ini telah didefinisikan dalam file geometry.e
Euler.


\>$spread(a,b,c)


Sebagai contoh, gunakan fungsi ini untuk menghitung sudut segitiga dengan sisi


Hasilnya rasional dan tidak mudah diperoleh menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


Berikut nilai sudut dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang kita coba contoh yang lebih lanjut.


Tentukan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Dengan teorema Pythagoras, jarak antara dua titik mudah dihitung.
titik. Pertama, saya menggunakan fungsi distance dari berkas Euler untuk
geometri. Fungsi distance menggunakan geometri klasik.


\>$distance(A,B)


Euler juga menyediakan fungsi quadrance antara dua
titik.


Pada contoh berikut, karena c+b tidak sama dengan a, segitiga tersebut bukan
segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


Pertama, hitung sudut tradisional. Fungsi computeAngle menggunakan metode biasa
berdasarkan hasil kali titik dua vektor. Hasilnya berupa pendekatan desimal.


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


    32.4711922908

Dengan kertas dan pensil, perhitungan yang sama dapat dilakukan menggunakan cross law. Kita
masukkan quadrance a, b, dan c ke cross law, lalu selesaikan terhadap x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


Inilah yang dilakukan fungsi spread pada file "geometry.e".


\>sb &= spread(b,a,c); $sb


Maxima memperoleh hasil yang sama dengan trigonometri biasa jika kita meminta
Maxima menyederhanakan sin(arccos(...)) menjadi pecahan.
Penyederhanaan ini sulit dilakukan secara manual.


\>$sin(computeAngle(A,B,C))^2


Setelah spread di B diperoleh, tinggi ha pada sisi a dapat dihitung. Ingat bahwa


berdasarkan definisi.


\>ha &= c\*sb; $ha


Gambar berikut dihasilkan menggunakan program geometri
C.a.R., which can draw quadrances and spreads.


image: (20) Rational_Geometry_CaR.png


By definition the length of ha is the square root of its quadrance.


\>$sqrt(ha)


Sekarang luas segitiga dapat dihitung. Jangan lupa bahwa
yang digunakan adalah quadrance!


\>$sqrt(ha)\*sqrt(a)/2


Rumus determinan biasa menghasilkan nilai yang sama.


\>$areaTriangle(B,A,C)


## Rumus Heron

Sekarang, selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama, hitung spread di B untuk segitiga dengan sisi a, b, dan
c. Kemudian kita menghitung kuadrat luas ("quadrea"?), lalu memfaktorkannya dengan
Maxima, dan diperoleh rumus Heron yang terkenal.


Perhitungan ini cukup sulit dilakukan hanya dengan kertas dan pensil.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


## Aturan Triple Spread

Kelemahan spread adalah nilainya tidak lagi dijumlahkan secara sederhana seperti sudut.


Namun, tiga spread pada segitiga memenuhi aturan "triple spread" berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


Aturan ini berlaku untuk sembarang tiga sudut yang jumlahnya 180°.


Since the spreads of


are equal, the triple spread rule is also true, if


Karena spread sudut negatif sama, aturan triple spread juga berlaku jika


Sebagai contoh, kita dapat menghitung spread sudut 60°. Nilainya 3/4. Persamaan tersebut memiliki
second solution, however, where all spreads are 0.


\>$solve(triplespread(x,x,x),x)


Spread sudut 90° jelas bernilai 1. Jika dua sudut berjumlah 90°,
spread solves the triple spread equation with a,b,1. By the following
computation we get a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


Karena spread 180°-t sama dengan spread t, aturan triple
spread formula also holds, if one angle is the sum or difference of
the two other angles.


Maka kita dapat menentukan spread sudut ganda. Perhatikan bahwa terdapat
dua solusi lagi. Kita jadikan hal ini sebagai fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


    
                                           - 4 (a - 1) a
    

## Garis Bagi Sudut

Ini adalah situasi yang telah kita ketahui.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Mari kita hitung panjang garis bagi sudut di A. Namun, kita ingin
solve that for general a,b,c.


\>&remvalue(a,b,c);


Jadi, pertama-tama kita menghitung spread sudut di A yang dibagi dua, menggunakan
triple spread formula.


Masalah pada rumus ini kembali muncul. Rumus tersebut memiliki dua solusi. Kita
harus memilih solusi yang benar. Solusi lainnya mengacu pada
bisected angle 180°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


Mari kita periksa pada persegi panjang Mesir.


\>$sa2 with [a=3^2,b=4^2]


Kita dapat menampilkan sudut di Euler setelah mengubah spread menjadi
radians.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P merupakan perpotongan garis bagi sudut dengan sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


Mari kita periksa sudut-sudut pada contoh khusus kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita menghitung panjang garis bagi AP.


Kita menggunakan aturan sinus pada segitiga APC. Aturan ini menyatakan bahwa


holds in any triangle. Square it, it translates into the so-called "spread law"


where a,b,c denote qudrances.


Since the spread CPA is 1-sa2, we get from it bisa/1=b/(1-sa2) and can compute bisa
(quadrance dari garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P menggunakan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


Nilainya sama dengan yang diperoleh menggunakan rumus trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur

Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


Kita dapat menggunakan Maxima untuk menyelesaikan rumus triple spread terhadap sudut-sudut di
pusat O untuk r. Dengan demikian, kita memperoleh rumus kuadrat jari-jari
lingkaran luar berdasarkan quadrance sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa akar kompleks yang kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


Kita dapat menjadikannya fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik A, B, dan C.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang bernilai 1.


\>periradius(a,b,c)


    1

Faktanya, spread CBA hanya bergantung pada b dan c. Ini merupakan
chord angle theorem.


\>$spread(b,a,c)\*rabc | ratsimp


Spread tersebut sebenarnya b/(4r), dan kita melihat bahwa sudut tali busur
chord b is half the center angle.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


# Contoh 6: Jarak Minimum pada Bidang

## Catatan Pendahuluan

Fungsi yang memetakan titik M pada bidang ke jarak AM dari titik tetap
A and M, has rather simple level lines: circles centered in A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="Jika tampilan elips, atur jendela plot agar berbentuk persegi"):


dan grafiknya juga cukup sederhana: bagian atas sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


Tentu saja, nilai minimum 0 dicapai di titik A.


## Dua Titik

Sekarang kita melihat fungsi MA+MB, dengan A dan B merupakan dua titik tetap. Ini adalah fakta yang "dikenal luas
bahwa" kurva levelnya berbentuk elips, dengan titik fokus A dan B; kecuali
nilai minimum AB yang konstan pada ruas [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


Pembatasan pada garis (AB) lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


## Tiga Titik

Sekarang situasinya tidak sesederhana itu: sedikit lebih jarang diketahui bahwa MA+MB+MC mencapai nilai minimum
di satu titik pada bidang, tetapi menentukan titik tersebut tidak mudah:


1) Jika salah satu sudut segitiga ABC lebih dari 120° (misalnya sudut A), maka nilai minimum
dicapai tepat di titik tersebut (misalnya AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="Nilai minimum berada di A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


2) Namun, jika semua sudut segitiga ABC kurang dari 120°,
nilai minimum berada di titik F di bagian dalam segitiga, yaitu titik yang
satu-satunya titik yang melihat sisi-sisi ABC dengan sudut sama (yaitu 120°
masing-masing):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="Titik Fermat");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


Menarik untuk membuat gambar di atas menggunakan perangkat lunak geometri; sebagai
contoh, saya mengetahui perangkat lunak yang ditulis dalam Java dan memiliki perintah "garis kontur"...


Semua hal di atas ditemukan oleh hakim Prancis bernama Pierre de Fermat; ia menulis
surat kepada para peminat matematika lainnya, seperti pendeta Marin Mersenne dan Blaise Pascal yang bekerja dalam bidang
perpajakan. Maka, titik tunggal F yang membuat FA+FB+FC minimum disebut titik Fermat
titik pada segitiga. Namun, tampaknya beberapa tahun sebelumnya, Torricelli dari Italia telah
menemukan titik ini sebelum Fermat! Bagaimanapun, titik ini biasanya diberi nama F...


## Empat Titik

Langkah selanjutnya adalah menambahkan titik keempat D dan mencoba meminimumkan MA+MB+MC+MD; misalkan Anda adalah seorang
operator televisi kabel dan ingin menentukan lokasi pemasangan antena agar dapat
menghubungkan empat desa dengan panjang kabel seminimal mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


Nilai minimum tetap ada dan tidak dicapai pada salah satu titik sudut A,
B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya dalam kasus ini, koordinat titik optimal adalah
rasional atau mendekati rasional...


Jika ABCD merupakan persegi, kita memperkirakan titik optimal adalah
pusat ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini jika Povray telah terpasang dan pvengine.exe berada di
program path. 


Pertama, kita menghitung jari-jari bola.


Jika Anda melihat gambar di bawah, tampak bahwa kita memerlukan dua lingkaran yang menyinggung kedua garis
which form the cone, and one line which forms the plane cutting the cone.


Untuk ini, kita menggunakan berkas geometry.e dari Euler.


\>load geometry;


Pertama, dua garis yang membentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                            [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                           [- a, - 1, 0]
    

Thenm a third line.


\>g &= lineThrough([-1,0],[1,1])


    
                                            [- 1, 2, 1]
    

Kita gambar semua objek yang telah dibuat sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


Sekarang kita mengambil titik umum pada sumbu-y.


\>P &= [0,u]


    
                                               [0, u]
    

Hitung jarak ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


Hitung jarak ke g.


\>d &= distance(P,projectToLine(P,g)); $d


Kemudian tentukan pusat kedua lingkaran, dengan jarak
equal.


\>sol &= solve(d1^2=d^2,u); $sol


Terdapat dua solusi.


Kita menghitung nilai solusi simbolik dan memperoleh kedua pusat serta kedua
distances.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambarkan lingkaran-lingkaran tersebut pada gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


## Membuat Plot dengan Povray

Selanjutnya, kita membuat plot semua objek menggunakan Povray. Perhatikan bahwa jika Anda mengubah perintah apa pun berikut ini
sequence of Povray commands, and rerun all commands with Shift-Return.


Pertama, kita memuat fungsi-fungsi Povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita mengatur adegan dengan sesuai.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya, kita menuliskan kedua bola ke berkas Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


And the cone, transparent.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita membuat bidang yang dibatasi oleh kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita membuat dua titik pada lingkaran, tempat bola menyentuh
cone.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita membuat dua titik tempat bola menyentuh bidang.
Kedua titik ini merupakan fokus elips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya, kita menghitung perpotongan P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita menghubungkan titik-titik tersebut dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita membuat pita berwarna abu-abu pada tempat bola menyentuh kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Start the Povray program.


\>povend();


Untuk membuat anaglif dari gambar ini, kita perlu memasukkan semuanya ke dalam fungsi adegan
scene. Fungsi ini akan digunakan dua kali pada bagian selanjutnya.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Untuk melihat efek berikut dengan jelas, diperlukan kacamata merah-sian.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


# Contoh 8: Geometri Bumi

Pada bagian ini, kita akan melakukan beberapa perhitungan geometri bola. Fungsi-fungsinya terdapat di
dalam file "spherical.e" di folder examples. File tersebut harus dimuat terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan vektor dengan dua koordinat dalam radian (lintang utara dan
bujur timur; nilai negatif untuk lintang selatan dan bujur barat). Berikut koordinat Kampus
FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Posisi ini dapat ditampilkan menggunakan sposprint (spherical position print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, yaitu Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama, kita menghitung vektor dari satu titik ke titik lainnya pada bola ideal. Vektor ini berupa
[arah perjalanan, jarak] dalam radian. Untuk menghitung jarak di bumi, kita mengalikannya dengan
jari-jari bumi pada lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini merupakan pendekatan yang cukup baik. Fungsi-fungsi berikut menggunakan pendekatan yang lebih baik


     % lagi. Untuk jarak yang pendek seperti ini, hasilnya hampir

sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    88.0114026318 km

Terdapat fungsi untuk arah perjalanan yang memperhitungkan bentuk elips
bumi. Sekali lagi, kita menampilkan hasilnya dengan format lanjutan.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut segitiga pada permukaan bola melebihi 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat digunakan untuk menghitung luas segitiga. Catatan: Untuk segitiga kecil,
hasilnya tidak akurat karena kesalahan pengurangan pada
asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    2123.67056312 km^2

Terdapat fungsi untuk hal ini, yang menggunakan lintang rata-rata segitiga
untuk menghitung jari-jari bumi serta menangani kesalahan pembulatan
pada segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke posisi. Vektor berisi arah
and dan jarak, keduanya dalam radian. Untuk memperoleh vektor, kita menggunakan svector. Untuk
menambahkan vektor ke posisi, kita menggunakan saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bumi berbentuk bola ideal. Hal yang sama berlaku untuk perhitungan di bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita beralih ke contoh yang lebih besar, Tugu Jogja dan Monas Jakarta (menggunakan Google Earth
untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya 429,66 km. Kita memperoleh pendekatan yang cukup
baik.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    431.565659488 km

Arah perjalanan sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi memperoleh posisi tujuan yang tepat jika kita menambahkan
arah perjalanan dan jarak ke posisi awal. Hal ini terjadi karena kita
tidak menghitung fungsi invers secara tepat, melainkan menggunakan pendekatan
jari-jari bumi sepanjang jalur.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun, kesalahannya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat bergerak dengan arah yang sama dari satu tujuan
ke tujuan lain jika ingin menempuh jalur terpendek. Bayangkan Anda terbang ke arah timur laut
dari titik mana pun di bumi. Anda akan bergerak berpilin menuju kutub utara
bumi. Lingkaran besar tidak mengikuti arah perjalanan yang konstan!


Perhitungan berikut menunjukkan bahwa posisi kita jauh dari
tujuan jika kita menggunakan arah perjalanan yang sama sepanjang perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita menambahkan jarak sebanyak 10 kali, masing-masing sepersepuluh jarak, menggunakan arah ke Monas yang diperoleh dari Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya jauh meleset.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, kita ambil dua titik di bumi pada
lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Jalur terpendek dari P1 ke P2 bukanlah lingkaran lintang 30°,
melainkan jalur yang lebih pendek, yang dimulai 10° lebih ke utara dari P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita mengikuti arah kompas ini, kita akan bergerak berpilin menuju kutub utara
bumi! Karena itu, kita harus menyesuaikan arah perjalanan sepanjang jalur. Untuk pendekatan kasar,
kita menyesuaikan arah setiap 1/10 dari total jarak.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jarak yang diperoleh tidak tepat karena kesalahan akan bertambah jika kita
mengikuti arah yang sama terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh pendekatan yang baik jika arah perjalanan disesuaikan setiap 1/100 dari total jarak
dari Tugu ke Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk navigasi, kita dapat memperoleh rangkaian posisi GPS sepanjang lingkaran besar menuju
Monas menggunakan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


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

Kita menulis fungsi yang menggambarkan bumi, kedua posisi, dan
posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambarkan semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


Atau gunakan plot3d untuk memperoleh tampilan anaglif. Tampilan ini sangat bagus
jika dilihat menggunakan kacamata merah-sian.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


    
    

## Latihan Tambahan: Konstruksi Geometri dengan Euler Math Tools

Latihan berikut menggunakan kode Euler Math Tools (EMT). Pastikan file
geometry.e telah dimuat terlebih dahulu dengan perintah &gt;load geometry.
Kode dapat dijalankan satu per satu pada konsol EMT. Perintah plot akan
menampilkan gambar pada jendela grafik.


## Latihan 1: Menggambar Segi-n Beraturan

Soal:
Gambarlah segi-n beraturan jika diketahui pusat O=(0,0), banyak sisi n,
dan jari-jari lingkaran luar r. Sudut pusat antara dua titik sudut
berurutan adalah 360/n derajat. Untuk contoh ini digunakan n=5 dan r=3.


Penyelesaian:
Titik sudut segi-n terletak pada lingkaran berjari-jari r. Koordinat
titik sudut dapat dihitung menggunakan x=r cos(theta) dan y=r sin(theta).
Untuk n ganjil, titik pertama diletakkan di bagian atas lingkaran.
EMT menggunakan sudut dalam radian pada fungsi sin dan cos.


\>n=5; r=3; O=[0,0];

\>theta0=pi/2; // titik awal berada di atas untuk n ganjil

\>V=[]; // tempat menyimpan koordinat titik-titik sudut

\>for i=1:n;

\>  theta=theta0+2\*pi\*(i-1)/n;

\>  V=V|[r\*cos(theta),r\*sin(theta)];

\>end;

\>V // tampilkan koordinat semua titik sudut

\>setPlotRange(-4,4,-4,4); plotPoint(O,"O");

\>for i=1:n;

\>  plotPoint(V[i],["V",i]);

\>end;

\>for i=1:n;

\>  j=mod(i,n)+1;

\>  plotSegment(V[i],V[j]);

\>end;

\>plotCircle(circleWithCenter(O,r),"Lingkaran luar"); aspect(1):


Output:
Gambar segi lima beraturan di dalam lingkaran berjari-jari 3.
Titik-titik sudut terletak pada lingkaran dan sisi-sisinya sama panjang.
Penjelasan:
Setiap titik sudut dipisahkan oleh sudut pusat 360/5=72 derajat.
Jika nilai n diubah menjadi 3, 4, 6, 7, dan seterusnya, kode dapat
digunakan untuk menggambar segi-n beraturan lainnya. Untuk n genap,
posisi awal dapat diubah menjadi theta0=0 agar dua titik berada pada
arah kanan dan kiri pusat.


## Latihan 2: Parabola melalui Tiga Titik

Soal:
Gambarlah parabola yang melalui tiga titik A=(0,1), B=(1,2), dan C=(2,5).
Gunakan bentuk y=ax^2+bx+c dan tentukan nilai a, b, dan c.


Penyelesaian:
Substitusikan ketiga titik ke persamaan y=ax^2+bx+c.
Dari A=(0,1), diperoleh c=1.
Dari B=(1,2), diperoleh a+b+c=2.
Dari C=(2,5), diperoleh 4a+2b+c=5.
Sistem persamaan tersebut menghasilkan a=1, b=0, c=1.


\> A=[0,1]; B=[1,2]; C=[2,5];

\>sol=solve([a\*0^2+b\*0+c=1,a\*1^2+b\*1+c=2,a\*2^2+b\*2+c=5],[a,b,c])

\>sol


Output: a=1, b=0, c=1.
Persamaan parabola adalah y=x^2+1.


\>f &= x^2+1;

\>plot2d(&f,-1,3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"):


Output:
Grafik parabola y=x^2+1 melalui ketiga titik A, B, dan C.
Penjelasan:
Nilai a=1 membuat parabola terbuka ke atas. Nilai b=0 membuat sumbu
simetri parabola berada pada x=0, sedangkan c=1 menunjukkan titik potong
dengan sumbu-y adalah (0,1). Ketiga titik yang diberikan berada pada grafik.


## Latihan 3: Segi-4 Garis Singgung dan Lingkaran Dalam

Soal:
Gambarlah segi-4 garis singgung berupa persegi A=(0,0), B=(2,0),
C=(2,2), D=(0,2). Periksa bahwa keempat garis bagi sudut bertemu
di satu titik dan gambarkan lingkaran dalam. Periksa juga apakah hasil
kali panjang sisi-sisi yang berhadapan sama.


Penyelesaian:
Persegi adalah segi-4 garis singgung karena lingkaran berpusat di
(1,1) dengan jari-jari 1 menyinggung keempat sisinya.


\>A=[0,0]; B=[2,0]; C=[2,2]; D=[0,2];

\>setPlotRange(-1,3,-1,3);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B,"AB"); plotSegment(B,C,"BC");

\>plotSegment(C,D,"CD"); plotSegment(D,A,"DA"):

\>AB=distance(A,B); BC=distance(B,C); CD=distance(C,D); DA=distance(D,A);

\>AB,BC,CD,DA


Output: semua sisi panjangnya 2.


\>AB+CD,BC+DA


Output: 4 dan 4. Jumlah sisi yang berhadapan sama.


\>AB\*CD,BC\*DA


Output: 4 dan 4. Pada persegi, hasil kali sisi berhadapan juga sama.
Namun, kesamaan hasil kali bukan syarat umum yang cukup.


Garis bagi keempat sudut:


\>gA=angleBisector(D,A,B); gB=angleBisector(A,B,C);

\>gC=angleBisector(B,C,D); gD=angleBisector(C,D,A);

\>P=lineIntersection(gA,gB);

\>distance(P,projectToLine(P,lineThrough(A,B)))

\>distance(P,projectToLine(P,lineThrough(B,C)))

\>plotLine(gA); plotLine(gB); plotPoint(P,"P");

\>plotCircle(circleWithCenter(P,1),"Lingkaran dalam"):


Output: P=(1,1), jarak P ke sisi AB dan BC sama-sama 1.
Garis bagi sudut C dan D juga melalui P=(1,1), sehingga keempat garis
bagi sudut bertemu di titik yang sama. Lingkaran berpusat P berjari-jari
1 menyinggung keempat sisi.


Pemeriksaan bahwa hasil kali saja tidak cukup:
Gunakan persegi panjang 4x2. Hasil kali sisi berhadapan sama (4*4=2*2
tidak benar; hasilnya 16 dan 4), sehingga ini bukan contoh kesamaan.
Sebagai counterexample yang tepat untuk hasil kali, persegi panjang 3x2:
sisi berhadapan 3 dan 3, serta 2 dan 2, produknya 9 dan 4, berbeda.
Kesimpulan matematis yang benar untuk segi-4 garis singgung adalah
jumlah panjang sisi berhadapan sama: AB+CD=BC+DA (teorema Pitot).
Kesamaan hasil kali bukan kriterianya.


## Latihan 4: Menggambar Elips dari Dua Fokus

Soal:
Gambarlah elips dengan fokus P=(-2,0) dan Q=(2,0). Elips merupakan
tempat kedudukan titik yang jumlah jaraknya ke kedua fokus tetap.
Untuk contoh ini, jumlah jarak ditetapkan 6.


Penyelesaian:
Misalkan P dan Q adalah fokus, serta jumlah jarak ke kedua fokus 2a=6,
sehingga a=3. Jarak fokus dari pusat adalah c=2. Hubungan elips adalah
b^2=a^2-c^2=9-4=5, sehingga b=sqrt(5).
Parametrisasi elips: x=a cos(t), y=b sin(t).


\>P=[-2,0]; Q=[2,0]; a=3; c=2; b=sqrt(a^2-c^2);

\>ellipseX &= a\*cos(t); ellipseY &= b\*sin(t);

\>plot2d(&ellipseX,&ellipseY,0,2\*pi); plotPoint(P,"P"); plotPoint(Q,"Q");

\>aspect(1):


Output:
Grafik elips berpusat di (0,0), dengan fokus P dan Q, sumbu semi-mayor
a=3 dan sumbu semi-minor b=sqrt(5) sekitar 2.2361.
Penjelasan:
Untuk setiap titik pada elips, jumlah jarak ke P dan Q adalah 6.
Fokus berada di dalam elips pada (-2,0) dan (2,0).


## Latihan 5: Menggambar Hiperbola dari Dua Fokus

Soal:
Gambarlah hiperbola dengan fokus P=(-3,0) dan Q=(3,0). Hiperbola
merupakan tempat kedudukan titik yang selisih jaraknya ke kedua fokus
memiliki nilai tetap. Untuk contoh ini, selisih jarak ditetapkan 4.


Penyelesaian:
Selisih jarak tetap 2a=4, sehingga a=2. Jarak fokus dari pusat c=3.
Untuk hiperbola berlaku c^2=a^2+b^2, sehingga b^2=c^2-a^2=9-4=5
dan b=sqrt(5). Persamaan hiperbola berpusat di (0,0) adalah
x^2/a^2-y^2/b^2=1. Bentuk parametrik untuk kedua cabang:
x= +/- a cosh(t), y=b sinh(t).


\>P=[-3,0]; Q=[3,0]; a=2; c=3; b=sqrt(c^2-a^2);

\>hyperX1 &= a\*cosh(t); hyperY1 &= b\*sinh(t);

\>hyperX2 &= -a\*cosh(t); hyperY2 &= b\*sinh(t);

\>plot2d(&hyperX1,&hyperY1,-2,2);

\>plot2d(&hyperX2,&hyperY2,-2,2);

\>plotPoint(P,"P"); plotPoint(Q,"Q"); aspect(1):


Output:
Grafik hiperbola memiliki dua cabang, berpusat di (0,0), dengan fokus
P=(-3,0) dan Q=(3,0), serta titik puncak (-2,0) dan (2,0).
Penjelasan:
Untuk setiap titik pada hiperbola, nilai absolut selisih jarak ke fokus
sama dengan 4. Cabang kanan dan kiri simetris terhadap sumbu-y.


Catatan: Perintah parametris plot2d dan sintaks perulangan dapat berbeda
sedikit menurut versi EMT. Jika perintah tidak dikenali, jalankan kode
secara bertahap dan gunakan bantuan fungsi plot2d pada EMT yang digunakan.


