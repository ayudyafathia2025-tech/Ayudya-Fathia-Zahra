# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagai kurva dan grafik 2D dengan
software EMT. EMT menyediakan fungsi plot2d() untuk menggambar berbagai kurva dan grafik
dua dimensi (2D).


## Plot Dasar

Terdapat fungsi-fungsi dasar untuk membuat plot. Koordinat layar selalu
berada pada rentang 0 sampai 1024 di setiap sumbu, baik layar berbentuk persegi maupun tidak. Sementara itu,
koordinat plot dapat diatur menggunakan setplot(). Pemetaan antara
koordinat bergantung pada jendela plot yang sedang digunakan. Contohnya, shrinkwindow() bawaan menyediakan
ruang untuk label sumbu dan judul grafik.


Pada contoh ini, kita menggambar beberapa garis acak dengan berbagai warna. Untuk rincian fungsi-fungsi tersebut,
pelajari fungsi inti EMT.


\>clg; // membersihkan layar

\>window(0,0,1024,1024); // menggunakan seluruh jendela

\>setplot(0,1,0,1); // mengatur koordinat plot

\>hold on; // memulai mode penimpaan

\>n=100; X=random(n,2); Y=random(n,2);  // mengambil titik acak

\>colors=rgb(random(n),random(n),random(n)); // mengambil warna acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // menggambar plot

\>hold off; // end overwrite mode

\>insimg; // menyisipkan ke notebook

\>reset;


Grafik perlu dipertahankan (hold), karena perintah plot() akan menghapus jendela plot
grafik.


Untuk mengembalikan keadaan grafik seperti semula, gunakan reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah plot2d() dapat diakhiri
dengan titik dua (:). Cara lain adalah perintah plot2d() diakhiri dengan titik koma (;),
kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil plot.


Contoh lain adalah membuat plot kecil yang disisipkan ke dalam plot lain. Hal ini dilakukan dengan


     % mendefinisikan jendela plot yang lebih kecil. Jendela ini tidak menyediakan ruang untuk label sumbu

di luar area plot, sehingga margin perlu ditambahkan bila diperlukan. Perhatikan bahwa
kita menyimpan dan mengembalikan jendela penuh, serta mempertahankan plot saat membuat plot sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):

\>hold off;

\>window(ow);


Beberapa grafik dalam satu jendela dapat dibuat dengan cara serupa. Fungsi bantuan figure()
dapat digunakan untuk tujuan ini.


## Rasio Tampilan Plot

Secara bawaan, plot menggunakan area berbentuk persegi. Bentuk ini dapat diubah dengan fungsi


     % aspect(). Jangan lupa mengembalikan rasio setelahnya. Pengaturan bawaan ini juga dapat diubah melalui
     % menu "Set Aspect" untuk menentukan rasio tertentu atau mengikuti ukuran

jendela grafik saat ini.


Rasio juga dapat diubah hanya untuk satu plot. Dalam hal ini, ukuran area plot
disesuaikan dan jendela diatur agar label memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):

\>aspect();

\>reset;


Fungsi reset() mengembalikan pengaturan plot ke nilai bawaan, termasuk rasio tampilannya.


# Plot 2D di Euler

EMT Math Toolbox menyediakan plot 2D untuk data maupun fungsi. EMT menggunakan fungsi
plot2d() untuk menggambarkan fungsi dan data.


Plot juga dapat dibuat menggunakan Maxima melalui Gnuplot atau Python melalui Matplotlib.


Euler dapat menggambar plot 2D berupa


* 
ekspresi

* 
functions, variables, or parameterized curves,

* 
vectors of x-y-values,

* 
kumpulan titik pada bidang,

* 
kurva implisit dengan level atau daerah level.

* 
fungsi kompleks


Gaya plot mencakup berbagai jenis garis dan titik, diagram batang, serta plot dengan area berwarna.


# Plot Ekspresi atau Variabel

Satu ekspresi dalam variabel x (misalnya "4*x^2") atau nama fungsi (misalnya "f") akan menghasilkan
grafik fungsi tersebut.


     % Berikut contoh paling sederhana, menggunakan rentang bawaan dan menentukan rentang y yang sesuai

agar grafik fungsi dapat ditampilkan dengan baik.


Catatan: Jika baris perintah diakhiri tanda titik dua ":", plot akan dimasukkan ke dalam
jendela teks/notebook. Jika tidak, tekan TAB untuk melihat plot apabila jendelanya tertutup.


\>plot2d("x^2"):

\>aspect(1.5); plot2d("x^3-x"):

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot
menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah
rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di
belakang ekspresi yang digambar.


Rentang plot dapat diatur melalui parameter berikut:


* 
a,b: rentang x (bawaan -2 sampai 2)

* 
c,d: rentang sumbu y (bawaan: disesuaikan dengan nilai data)

* 
r: alternatif berupa jari-jari di sekitar pusat plot

* 
cx,cy: koordinat pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):

\>plot2d("sin(x)",-2\*pi,2\*pi): // menggambar plot sin(x) pada interval [-2pi, 2pi]

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


     % Alternatif tanda titik dua adalah perintah insimg(lines), yang menyisipkan plot

dengan tinggi sejumlah baris teks yang ditentukan.


Melalui opsi, plot dapat ditampilkan


     % - pada jendela terpisah yang ukurannya dapat diubah,

* 
di dalam jendela notebook.


Gaya plot lainnya dapat dibuat menggunakan perintah plot khusus.


Jika plot tersembunyi, tekan tombol TAB untuk menampilkannya.


     % Untuk membagi jendela menjadi beberapa plot, gunakan perintah figure(). Pada contoh ini,

grafik x^1 sampai x^4 ditampilkan pada empat bagian jendela. figure(0) mengembalikan jendela bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


Pada plot2d(), tersedia beberapa gaya tampilan melalui grid=x. Untuk melihat ringkasannya,
berbagai gaya grid ditampilkan dalam satu gambar (lihat perintah figure() di atas). Gaya
grid=0 tidak disertakan karena tidak menampilkan grid maupun bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


Jika argumen plot2d() berupa ekspresi yang diikuti empat bilangan, bilangan-bilangan tersebut
menentukan rentang sumbu x dan y pada plot.


Rentang tersebut juga dapat ditentukan melalui parameter bernama a=..., b=..., c=..., dan d=....


Pada contoh berikut, gaya grid diubah, label ditambahkan, dan label sumbu y dibuat vertikal.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


Gambar yang disisipkan ke jendela teks disimpan pada direktori yang sama dengan notebook,


     % secara bawaan di subdirektori bernama "images". Gambar tersebut juga digunakan

ketika notebook diekspor ke HTML.


Gambar dapat dipilih lalu disalin ke clipboard menggunakan Ctrl-C. Anda juga
dapat mengekspor grafik melalui pilihan pada menu File.


     % Fungsi atau ekspresi pada plot2d dievaluasi secara adaptif. Agar lebih cepat, nonaktifkan
     % evaluasi adaptif menggunakan &lt;adaptive dan tentukan jumlah subinterval dengan n=.... Hal ini

biasanya hanya diperlukan pada kasus tertentu.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):

\>plot2d("x^x",r=1.2,cx=1,cy=1):


     % Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. plot2d menangani kondisi ini dan
     % mulai menggambar ketika fungsi sudah terdefinisi. Hal ini berlaku untuk fungsi yang

menghasilkan NAN di luar daerah definisinya.


\>plot2d("log(x)",-0.1,2):


     % Parameter square=true (atau &gt;square) mengatur rentang y secara otomatis agar
     % area plot berbentuk persegi. Secara bawaan, Euler menggunakan area persegi di dalam

jendela plot.


\>plot2d("x^3-x",\>square):

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // menggambar plot integral


     % Jika membutuhkan ruang lebih untuk label y, gunakan shrinkwindow() dengan parameter lebih kecil,

atau tentukan nilai positif untuk "smaller" pada plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


Ekspresi simbolik juga dapat digunakan karena disimpan sebagai ekspresi string sederhana
expressions.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // menggambar plot from -2 to 2

\>plot2d(expr,r=1,thickness=2): // menggambar plot in a square around (0,0)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // menambahkan plot lain

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // menggambar plot in rectangle

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // mempertahankan area plot persegi

\>plot2d("x^2",0,1,steps=1,color=red,n=10):

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


# Fungsi dengan Satu Parameter

     % Fungsi terpenting untuk menggambar grafik bidang adalah plot2d(). Fungsi ini
     % diimplementasikan dalam bahasa Euler pada file "plot.e", yang dimuat saat

program dimulai.


Berikut beberapa contoh penggunaan fungsi. Seperti fungsi lain di EMT, fungsi yang


     % menerima fungsi atau ekspresi dapat diberi parameter tambahan selain x, yang bukan

variabel global, melalui parameter bertanda titik koma atau kumpulan pemanggilan (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // mendefinisikan fungsi

\>a=0.3; plot2d("f",0,1;a): // menggambar plot with a=0.3

\>plot2d("f",0,1;0.4): // menggambar plot with a=0.4

\>plot2d({{"f",0.2}},0,1): // menggambar plot with a=0.2

\>plot2d({{"f(x,b)",b=0.1}},0,1): // menggambar plot with 0.1

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


Berikut ringkasan bentuk yang dapat diterima:


* 
ekspresi biasa atau ekspresi simbolik dalam x

* 
fungsi atau fungsi simbolik yang dipanggil dengan nama, misalnya "f"

* 
fungsi simbolik cukup dengan nama f


plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik, cukup gunakan nama
fungsinya.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


     % Untuk ekspresi atau ekspresi simbolik, nama variabel saja sudah cukup untuk

membuat plot.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


Terdapat beberapa pilihan gaya garis.


* 
style="...": pilih "-", "--", "-.", ".", ".-.", atau "-.-".

* 
color: lihat daftar warna di bawah.

* 
thickness: ketebalan bawaan adalah 1.


     % Warna dapat dipilih dari warna bawaan atau ditentukan menggunakan format RGB.

* 
0..15: indeks warna bawaan.

* 
konstanta warna: white, black, red, green, blue, cyan, olive,


     % lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,

lightorange, yellow


- rgb(red,green,blue): setiap parameter berupa bilangan real pada [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


Berikut tampilan warna yang telah disediakan EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


Anda juga dapat menggunakan warna apa pun.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Beberapa fungsi dapat ditampilkan dalam satu jendela dengan beberapa cara.


     % Salah satunya dengan menggunakan &gt;add pada pemanggilan plot2d berikutnya, kecuali

pemanggilan pertama. Cara ini telah digunakan pada contoh sebelumnya.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


Titik perpotongan ditambahkan beserta label pada posisi "cl" (tengah-kiri), lalu
hasilnya dimasukkan ke notebook. Judul grafik juga ditambahkan.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


Pada contoh berikut, grafik sinc(x)=sin(x)/x ditampilkan bersama pendekatan Taylor
orde ke-8 dan ke-16. Ekspansi dihitung melalui Maxima menggunakan ekspresi simbolik.


Grafik dibuat melalui perintah beberapa baris dengan tiga pemanggilan plot2d().


     % Pemanggilan kedua dan ketiga memakai tanda &gt;add sehingga rentang plot mengikuti

rentang plot sebelumnya.


Kotak label ditambahkan untuk menjelaskan masing-masing kurva.


\>$taylor(sin(x)/x,x,0,4)

\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


Pada contoh berikut, kita membentuk polinomial Bernstein.


\>plot2d("(1-x)^10",0,1); // menggambar plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


     % Metode kedua menggunakan pasangan matriks nilai x dan matriks

nilai y dengan ukuran yang sama.


Kita membuat matriks nilai dengan satu polinomial Bernstein pada setiap baris. Untuk itu,


     % digunakan vektor kolom i. Lihat pengantar bahasa matriks untuk

penjelasan lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


     % Parameter color dapat berupa vektor; setiap warna digunakan untuk satu baris

matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


Cara lain adalah menggunakan vektor ekspresi (string). Selanjutnya, dapat digunakan
vektor warna, gaya, dan ketebalan yang panjangnya sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 

\>plot2d(["sin(x)","cos(x)"],0,2pi): // menggambar plot vector of expressions


Vektor tersebut dapat dibuat dari Maxima menggunakan makelist() dan mxm2str().  


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // membuat daftar


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // mengambil vektor string dari vektor simbolik


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // menggambar plot functions


Alternatif lain adalah menggunakan bahasa matriks Euler.


     % Jika suatu ekspresi menghasilkan matriks fungsi, dengan satu fungsi pada setiap baris, semua

fungsi tersebut akan digambar dalam satu plot.


     % Gunakan vektor parameter dalam bentuk vektor kolom. Jika vektor warna ditambahkan,

setiap warna digunakan untuk baris plot yang sesuai.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


Ekspresi dan fungsi satu baris dapat mengakses variabel global.


     % Jika variabel global tidak dapat digunakan, definisikan fungsi dengan parameter tambahan

dan kirim parameter tersebut setelah tanda titik koma.


     % Pastikan seluruh parameter yang ditetapkan diletakkan di bagian akhir perintah plot2d().

Pada contoh, nilai a=5 diberikan ke fungsi f yang digambar pada rentang -10 sampai 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


     % Alternatifnya, gunakan kumpulan (collection) yang berisi nama fungsi dan semua parameter tambahan.
     % Daftar khusus ini disebut call collection dan merupakan cara yang disarankan untuk meneruskan

argumen ke fungsi yang diberikan sebagai argumen bagi fungsi lain.


Contoh berikut menggunakan perulangan untuk menggambar beberapa fungsi (lihat tutorial
pemrograman tentang perulangan).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


Hasil yang sama dapat diperoleh dengan bahasa matriks EMT seperti berikut.
Setiap baris matriks f(x,a) merupakan satu fungsi. Warna juga dapat ditentukan untuk setiap baris
matriks. Klik dua kali pada fungsi getspectral() untuk melihat penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


## Text Labels

Hiasan sederhana pada plot dapat berupa


* 
judul menggunakan title="..."

* 
label sumbu x dan y menggunakan xl="..." dan yl="..."

* 
label teks lain menggunakan label("...",x,y)


Perintah label menempatkan teks pada koordinat plot (x,y). Posisi teks dapat
diatur dengan argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


Fungsi labelbox() juga dapat menampilkan keterangan fungsi dan teks. Fungsi ini menerima
vektor string dan warna, satu elemen untuk setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


Secara bawaan kotak berada di kanan atas; opsi &gt;left memindahkannya ke kiri atas.
Kotak dapat ditempatkan di lokasi lain. Titik acuannya adalah sudut kanan atas kotak,
dan nilai koordinat merupakan pecahan ukuran jendela grafik. Lebar kotak
ditentukan otomatis.


     % labelbox() juga dapat digunakan untuk plot titik. Tambahkan opsi &gt;points atau vektor penanda

untuk setiap label.


Pada contoh berikut hanya ada satu fungsi, sehingga string tunggal dapat digunakan
alih-alih vektor string. Warna teks dibuat hitam.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


Gaya plot ini juga tersedia pada statplot(). Seperti plot2d(), warna dapat diatur
untuk setiap baris. Tersedia pula plot khusus statistik (lihat tutorial
mengenai statistika).


\>statplot(1:10,random(2,10),color=[red,blue]):


Fungsi textbox() menyediakan fitur serupa.


Secara bawaan, lebar kotak mengikuti baris teks terpanjang, tetapi dapat ditentukan
sendiri oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


Label, judul, kotak label, dan teks lainnya dapat menggunakan karakter Unicode (lihat
sintaks EMT untuk informasi tentang string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


Label sumbu x dan y dapat dibuat vertikal, begitu pula tampilan sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


## LaTeX

Rumus LaTeX dapat ditampilkan pada plot jika sistem LaTeX sudah terpasang. Disarankan


     % menggunakan MiKTeX. Lokasi program "latex" dan "dvipng" harus tersedia dalam PATH sistem, atau

LaTeX perlu diatur melalui menu Options.


Perlu diketahui, pemrosesan LaTeX cukup lambat. Untuk plot animasi, sebaiknya
panggil latex() sekali sebelum perulangan dan gunakan hasilnya (gambar dalam matriks RGB).


Pada plot berikut, LaTeX digunakan untuk label sumbu x dan y, label tambahan, kotak label, serta
judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


Terkadang diperlukan jarak sumbu yang tidak seragam dan label teks pada sumbu x. Kita dapat menggunakan xaxis()
dan yaxis(), seperti ditunjukkan pada contoh selanjutnya.


Cara termudah adalah membuat plot kosong dengan bingkai menggunakan grid=4, kemudian menambahkan


     % grid dengan ygrid() dan xgrid(). Pada contoh berikut, tiga string LaTeX digunakan sebagai

label sumbu x melalui xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


Fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
     % Parameter "map" membantu fungsi menerima vektor. Untuk membuat



plot, sebenarnya parameter ini tidak diperlukan. Namun, untuk menunjukkan manfaat vektorisasi,


beberapa titik penting pada x=-1, x=0, dan x=1 ditambahkan ke plot.


Pada plot berikut, kode LaTeX juga digunakan untuk


dua label dan kotak teks. LaTeX hanya dapat digunakan jika


sistem LaTeX terpasang dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


## Interaksi Pengguna

Saat menggambar fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna memperbesar


     % dan menggeser plot menggunakan tombol panah atau mouse. Pengguna dapat

* 
memperbesar atau memperkecil menggunakan + atau -

* 
menggeser plot dengan tombol panah

* 
memilih area plot menggunakan mouse

* 
mengembalikan tampilan dengan tombol spasi

* 
keluar dengan tombol Enter


Tombol spasi mengembalikan plot ke jendela tampilan awal.


Untuk plot data, opsi &gt;user hanya menunggu tombol ditekan.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


Berikut contoh interaksi pengguna tingkat lanjut (lihat tutorial
pemrograman untuk detailnya).


     % Fungsi bawaan mousedrag() menunggu peristiwa mouse atau keyboard, seperti mouse
     % ditekan, mouse bergerak atau dilepas, serta tombol keyboard. Fungsi dragpoints() memanfaatkan

fitur ini sehingga pengguna dapat menggeser titik pada plot.


     % Kita perlu membuat fungsi plot terlebih dahulu. Contohnya, interpolasi polinomial dibuat dari lima titik

dan fungsi tersebut menggambarkan grafik pada area plot tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter setelah titik koma pada plot2d (d dan xp), yang diteruskan saat mengevaluasi


     % fungsi interp(). Tanpa cara ini, kita harus terlebih dahulu membuat fungsi plotinterp()

yang mengakses nilai secara global.


Selanjutnya, nilai acak dibuat dan pengguna dapat menggeser titik-titiknya.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


Terdapat pula fungsi yang menggambar fungsi berdasarkan vektor
parameter dan memungkinkan pengguna mengubah parameter tersebut.


Pertama, definisikan fungsi plot.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


     % Kemudian tentukan nama parameter, nilai awal, dan matriks rentang berukuran n x 2,

serta judul jika diperlukan.


Slider interaktif memungkinkan pengguna mengatur nilai. Fungsi
dragvalues() provides this.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


Nilai yang digeser dapat dibatasi menjadi bilangan bulat. Sebagai contoh, dibuat fungsi
plot untuk menggambarkan polinomial Taylor berderajat n dari fungsi cosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Derajat n kemudian dapat diubah dari 0 hingga 20 dalam 20 langkah. Nilai hasil dragvalues()
digunakan untuk menggambar sketsa dengan derajat tersebut dan memasukkan grafik ke notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


Berikut demonstrasi sederhana fungsi tersebut. Pengguna dapat menggambar pada jendela plot
sehingga membentuk jejak titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara bawaan, EMT menentukan tanda skala sumbu secara otomatis dan memberi label pada setiap tanda. Hal ini


     % dapat diubah melalui parameter grid. Gaya sumbu dan label bawaan juga dapat
     % diubah. Label dan judul dapat ditambahkan secara manual. Untuk mengembalikan pengaturan

gaya bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // tanpa grid, bingkai, atau sumbu

\> figure(2); plot2d("x^3-x",grid=1); ... // sumbu x-y

\> figure(3); plot2d("x^3-x",grid=2); ... // tanda skala bawaan

\> figure(4); plot2d("x^3-x",grid=3); ... // sumbu x-y dengan label di dalam

\> figure(5); plot2d("x^3-x",grid=4); ... // tanpa tanda skala, hanya label

\> figure(6); plot2d("x^3-x",grid=5); ... // bawaan tanpa margin

\> figure(7); plot2d("x^3-x",grid=6); ... // hanya sumbu

\> figure(8); plot2d("x^3-x",grid=7); ... // hanya sumbu, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // hanya sumbu, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // bawaan dengan tanda skala kecil di dalam

\> figure(11); plot2d("x^3-x",grid=10); ...// tanpa tanda skala, hanya sumbu

\> figure(0):


Parameter &lt;frame menonaktifkan bingkai, sedangkan framecolor=blue mengatur bingkai menjadi
berwarna biru.


Untuk menentukan tanda skala sendiri, gunakan style=0 lalu tambahkan elemen yang diperlukan.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // menggambar plot

\>frame; xgrid([-1,0,1]); ygrid(0): // menambahkan bingkai dan grid


Contoh berikut menunjukkan cara menambahkan judul dan label sumbu.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // mengatur warna teks menjadi hitam

\>title(latex("y=e^x")); // judul di atas plot

\>xlabel(latex("x")); // label sumbu x

\>ylabel(latex("y"),\>vertical); // label sumbu y vertikal

\>label(latex("(0,1)"),0,1,color=blue): // memberi label titik


Sumbu dapat digambar secara terpisah menggunakan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


     % Teks pada plot dapat ditambahkan menggunakan label(). Pada contoh berikut, "lc" berarti

tengah-bawah. Posisi label ditentukan relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // menghitung titik minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // menambahkan label pada titik tersebut


Kotak teks juga dapat digunakan.


\>plot2d(&f(x),-1,1,-2,2); // fungsi

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // turunan

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


Untuk kontrol lebih lanjut, sumbu x dan y dapat dibuat secara manual.


     % Perintah fullwindow() memperluas jendela plot karena tidak lagi
     % diperlukan ruang untuk label di luar area plot. Gunakan shrinkwindow() atau

reset() untuk mengembalikan pengaturan bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


Contoh berikut menggunakan string Unicode dan sumbu
yang diletakkan di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


# Menggambar Data 2D

Jika x dan y berupa vektor data, nilainya digunakan sebagai koordinat x dan y untuk


     % kurva. Rentang a,b,c,d atau jari-jari r dapat ditentukan; jika tidak,
     % jendela plot akan menyesuaikan data secara otomatis. Opsi &gt;square dapat digunakan untuk

mempertahankan rasio area plot berbentuk persegi.


Menggambar ekspresi merupakan bentuk singkat dari plot data. Untuk plot data,


     % diperlukan satu atau lebih baris nilai x dan nilai y. Dari rentang dan nilai x,
     % plot2d menghitung data yang akan digambar, secara bawaan menggunakan
     % evaluasi adaptif. Gunakan &gt;points untuk plot titik dan &gt;addpoints untuk menggabungkan garis

dengan titik.


Data juga dapat dimasukkan secara langsung.


* 
Gunakan vektor baris x dan y untuk satu fungsi.

* 
Matriks x dan y digambar baris demi baris.


Berikut contoh dengan satu baris nilai x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


Data juga dapat ditampilkan sebagai titik. Gunakan points=true. Plot bekerja seperti
poligon, tetapi hanya menggambar titik sudutnya.


* 
style="...": Select from "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]#", "&lt;&gt;#", "o#",
* "..#", "#", "|".


Untuk menggambar kumpulan titik, gunakan &gt;points. Jika color berupa vektor warna, setiap titik


akan mendapat warna berbeda. Untuk matriks koordinat dan vektor kolom warna, warna
diterapkan pada baris matriks.


Parameter &gt;addpoints menambahkan titik pada segmen garis plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // menambahkan titik

\>p=polyfit(xdata,ydata,1); // menghitung garis regresi

\>plot2d("polyval(p,x)",\>add,color=red): // menambahkan grafik garis


# Menggambar Daerah Yang Dibatasi Kurva

Plot data pada dasarnya berupa poligon. Kurva atau kurva berisi (filled) juga dapat digambar.


* 
filled=true mengisi area plot.

* 
style="...": pilih "#", "/", "\", atau "\/".

* 
fillcolor: lihat daftar warna di atas.


Warna isi ditentukan oleh argumen fillcolor. Opsi &lt;outline dapat digunakan untuk
meniadakan garis batas untuk semua gaya selain gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // menggambar plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // mengisi area kurva

\>figure(0):


Pada contoh berikut, elips berisi dan dua segi enam berisi digambar menggunakan
kurva tertutup dengan enam titik dan gaya pengisian berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


Contoh lain adalah segi tujuh, yang dibuat menggunakan tujuh titik pada lingkaran satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


Berikut adalah daerah yang memenuhi nilai maksimum dari empat syarat linear kurang dari atau


     % sama dengan 3. Artinya A[k].v&lt;=3 untuk semua baris A. Agar sudut daerah tampak baik, digunakan n yang cukup

besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


Kegunaan utama bahasa matriks adalah memudahkan pembuatan tabel
fungsi.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);




Sekarang tersedia vektor nilai x dan y. plot2d() dapat menggambar nilai tersebut


sebagai kurva yang menghubungkan titik-titik. Area kurva juga dapat diisi. Dalam kasus ini,


hasilnya baik karena aturan winding yang digunakan dalam proses


pengisian area.


\>plot2d(x,y,<grid,<frame,\>filled):


Vektor interval terhadap nilai x digambarkan sebagai daerah terisi


area di antara batas bawah dan batas atas interval.


Hal ini berguna untuk menggambarkan galat perhitungan, dan juga dapat


digunakan untuk menampilkan galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


Jika x berupa vektor terurut dan y berupa vektor interval, plot2d akan menggambar
rentang interval yang terisi pada bidang. Gaya isian sama dengan gaya
of polygons.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


Daerah nilai suatu fungsi juga dapat diisi. Untuk


untuk itu, level harus berupa matriks 2xn. Baris pertama berisi batas bawah


dan baris kedua berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1




Rentang nilai juga dapat diisi seperti


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


# Grafik Fungsi Parametrik

     % Nilai x tidak harus terurut. Pasangan (x,y) mendeskripsikan kurva. Jika x terurut,

kurva merupakan grafik suatu fungsi.


Pada contoh berikut, kita menggambar spiral.


Agar kurva tampak halus, gunakan banyak titik atau fungsi adaptive() untuk
mengevaluasi ekspresi (lihat fungsi adaptive() untuk penjelasan lebih lanjut).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


     % Alternatifnya, kurva dapat dibuat menggunakan dua ekspresi. Kedua

perintah berikut menggambar kurva yang sama seperti sebelumnya.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


Pada contoh selanjutnya, kurva digambar.


with


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


# Menggambar Grafik Bilangan Kompleks

Larik bilangan kompleks juga dapat digambar. Titik-titik grid kemudian
terhubung. Jika jumlah garis grid ditentukan (atau vektor 1x2 jumlah garis) pada
argumen cgrid, hanya garis grid tersebut yang ditampilkan.


Matriks bilangan kompleks otomatis digambarkan sebagai grid pada bidang kompleks.


Pada contoh berikut, citra lingkaran satuan di bawah fungsi eksponensial
digambarkan. Parameter cgrid menyembunyikan sebagian garis grid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


     % Vektor bilangan kompleks otomatis digambarkan sebagai kurva pada bidang kompleks

dengan bagian real dan bagian imajiner.


     % Pada contoh ini, lingkaran satuan digambar menggunakan

\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


# Grafik Statistika

     % Terdapat banyak fungsi khusus untuk grafik statistika. Salah satu yang sering

plot kolom.


Jumlah kumulatif nilai berdistribusi normal menghasilkan lintasan acak (random walk).


\>plot2d(cumsum(randnormal(1,1000))):


Dua baris data menunjukkan lintasan acak dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):

\>columnsplot(cumsum(random(10)),style="/",color=blue):


String juga dapat ditampilkan sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):

\>plot2d(normal(1,1000),\>distribution,style="O"):

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


Untuk menggambar distribusi statistik hasil pengamatan, gunakan distribution=n dengan
plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


Distribusi juga dapat dihitung dari data, kemudian hasilnya digambar menggunakan &gt;bar pada
plot3d atau plot kolom.


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


Fungsi statplot() mengatur gaya plot melalui string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


     % Data juga dapat digambar sebagai batang. Dalam hal ini, x harus terurut dan memiliki satu
     % elemen lebih banyak daripada y. Batang membentang dari x[i] ke x[i+1] dengan tinggi y[i]. Jika x

memiliki ukuran yang sama dengan y, x akan diperpanjang satu elemen menggunakan jarak terakhir.


Gaya isian dapat digunakan seperti contoh sebelumnya.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


Data untuk diagram batang (bar=1) dan histogram (histogram=1) dapat ditentukan secara
langsung pada xv dan yv, atau dihitung dari distribusi empiris xv menggunakan


     % &gt;distribution (atau distribution=n). Histogram nilai xv dapat dihitung
     % otomatis dengan &gt;histogram. Jika &gt;even diaktifkan, nilai xv dihitung pada

interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):

\>columnsplot(m,k):

\>plot2d(random(600)\*6,histogram=6):


Pada distribusi, parameter distribution=n menghitung nilai
secara otomatis dan menampilkan distribusi relatif pada n subinterval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


Parameter even=true menggunakan interval bilangan bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


     % Terdapat banyak jenis grafik statistik yang berguna. Silakan lihat

tutorial statistika.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


     % Tersedia pula grafik khusus statistika. Boxplot menampilkan kuartil

distribusi dan pencilan. Secara definisi, pencilan dalam boxplot adalah data
yang berada lebih dari 1,5 kali rentang 50% data tengah.


\>M=normal(5,1000); boxplot(quartiles(M)):


# Fungsi Implisit

     % Plot implisit menampilkan garis level yang memenuhi f(x,y)=level. Nilai level dapat berupa
     % satu nilai atau vektor nilai. Jika level="auto", dibuat nc garis level yang
     % tersebar merata antara nilai minimum dan maksimum fungsi. Warna lebih gelap atau terang
     % dapat ditambahkan melalui &gt;hue untuk menunjukkan nilai fungsi. Untuk fungsi implisit,
     % xv harus berupa fungsi atau ekspresi dalam x dan y, atau

xv dapat berupa matriks nilai.


Euler dapat menandai garis level


untuk fungsi apa pun.


Untuk menggambar himpunan f(x,y)=c bagi satu atau beberapa konstanta c, gunakan plot2d() dengan
pada plot implisit bidang. Parameter c ditentukan melalui level=c, dan c dapat berupa vektor


     % garis level. Skema warna latar juga dapat menunjukkan
     % nilai fungsi di setiap titik plot. Parameter n menentukan

tingkat kehalusan plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


Cara ini juga berlaku untuk plot data, tetapi rentang


sumbu harus ditentukan.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


Himpunan tersebut juga dapat diisi.


berdasarkan rentang level.


Daerah nilai fungsi tertentu dapat diisi. Untuk itu, level harus
berupa matriks 2xn. Baris pertama menyatakan batas bawah dan baris kedua menyatakan
batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


Plot implisit juga dapat menampilkan rentang level. Dalam hal ini level berupa matriks 2xn yang memuat
interval level; baris pertama berisi awal interval dan baris kedua berisi akhir
setiap interval. Alternatifnya, level dapat berupa vektor baris dan
parameter dl memperluas nilai level menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


Daerah tertentu juga dapat ditandai.


Hal ini dilakukan dengan menambahkan level yang memiliki dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


Level tertentu dapat ditentukan secara khusus. Misalnya, kita dapat menggambar solusi
persamaan seperti


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):

\>function starplot1 (v, style="/", color=green, lab=none) ...  
\>  
<pre class="udf">      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Pada contoh ini tidak ada grid atau tanda skala sumbu. Area plot menggunakan seluruh jendela.


     % reset dipanggil sebelum mencoba plot untuk mengembalikan pengaturan grafik. Hal ini tidak

diperlukan jika Anda yakin plot dapat berjalan dengan baik.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


Terkadang Anda ingin menggambar sesuatu yang tidak dapat dilakukan plot2d secara langsung, tetapi hampir dapat dilakukan.


Pada fungsi berikut, dibuat grafik impuls logaritmik. plot2d dapat membuat plot logaritmik
plot, tetapi tidak untuk batang impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji dengan nilai yang berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


Mari membuat animasi kurva 2D menggunakan plot langsung. Perintah plot(x,y)


     % menggambar kurva pada jendela plot. setplot(a,b,c,d) mengatur

grafik.


     % Fungsi wait(0) memaksa plot muncul pada jendela grafik

jendela tersebut. Jika tidak, pembaruan gambar dilakukan pada interval waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan tombol apa pun untuk menghentikan animasi.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Grafik Logaritmik

EMT menggunakan parameter logplot untuk mengatur skala logaritmik.


Plot logaritmik dapat dibuat menggunakan skala logaritmik pada sumbu y dengan logplot=1,
atau skala logaritmik pada x dan y melalui logplot=2, atau pada x saja melalui logplot=3.


* 
logplot=1: skala logaritmik pada y

* 
logplot=2: skala logaritmik pada x dan y

* 
logplot=3: skala logaritmik pada x


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):

\>plot2d("exp(x+sin(x))",0,100,logplot=1):

\>plot2d("exp(x+sin(x))",10,100,logplot=2):

\>plot2d("gamma(x)",1,10,logplot=1):

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


Pengaturan ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


# Referensi Lengkap Fungsi plot2d()

  fungsi plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

     % Fungsi plot serbaguna untuk grafik bidang (plot 2D). Fungsi ini dapat menggambar
     % fungsi satu variabel, data, kurva bidang, diagram batang, grid

bilangan kompleks, dan plot implisit fungsi dua variabel.


Parameters




x,y       : persamaan, fungsi, atau vektor data


a,b,c,d   : area plot (bawaan a=-2,b=2)


r         : jika r ditentukan, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r dapat berupa vektor [rx,ry] atau [rx1,rx2,ry1,ry2].


xmin,xmax : rentang parameter untuk kurva


auto      : menentukan rentang y secara otomatis (bawaan)


square    : jika true, berusaha mempertahankan rentang x-y yang seimbang


n         : jumlah interval (bawaan adaptif)


grid      : 0 = no grid and labels,


            1 = hanya sumbu,


            2 = grid normal (jumlah garis grid dijelaskan di bawah)


            3 = inside axis


            4 = no grid


            5 = full grid including margin


            6 = tanda skala pada bingkai


            7 = hanya sumbu


            8 = hanya sumbu dengan tanda skala kecil


frame     : 0 = no frame


framecolor: warna bingkai dan grid


margin    : nilai 0 hingga 0,4 untuk margin di sekitar plot


color     : warna kurva. Jika berupa vektor warna,


            warna digunakan untuk setiap baris matriks plot. Untuk


            plot titik, sebaiknya berupa vektor kolom. Jika vektor baris atau


            matriks warna penuh digunakan pada plot titik, warna diterapkan untuk


            setiap titik data.


thickness : ketebalan garis kurva


            Nilai ini dapat kurang dari 1 untuk garis yang sangat tipis.


style     : gaya garis, penanda titik, dan area isian.


            Untuk titik, gunakan


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (filled shapes)


            "[]w", "&lt;&gt;w", "ow" (non-transparent)


            Untuk garis, gunakan


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            Untuk poligon berisi atau diagram batang, gunakan


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : menggambar titik-titik saja, bukan segmen garis


addpoints : jika aktif, menggambar segmen garis sekaligus titik


add       : menambahkan kurva ke plot yang sudah ada


user      : mengaktifkan interaksi pengguna pada fungsi


delta     : ukuran langkah interaksi pengguna


bar       : diagram batang (x adalah batas interval, y adalah nilai interval)


histogram : menggambar frekuensi x pada n subinterval


distribution=n : menggambar distribusi x dengan n subinterval


even      : menggunakan interval sama untuk histogram otomatis.


steps     : menggambar fungsi sebagai fungsi tangga (steps=1,2)


adaptive  : menggunakan plot adaptif (n adalah jumlah langkah minimum)


level     : menggambar garis level fungsi implisit dua variabel


outline   : menggambar batas rentang level.




Jika level berupa matriks 2xn, rentang level akan digambar


menggunakan warna dan gaya isian yang ditentukan. Jika outline aktif,


batas digambar menggunakan warna kontur. Fitur ini dapat digunakan untuk menandai daerah


f(x,y) yang berada di antara batas tertentu.




hue       : menambahkan gradasi warna pada plot level untuk menunjukkan nilai fungsi


            fungsi


contour   : menggunakan plot level dengan level otomatis


nc        : jumlah garis level otomatis


title     : judul plot (bawaan "")


xl, yl    : label sumbu x dan y


smaller   : jika &gt;0, ruang di sebelah kiri untuk label diperbesar.


vertical  :


  Mengaktifkan atau menonaktifkan label vertikal. Opsi ini mengubah variabel global


  verticallabels secara lokal untuk satu plot. Nilai 1 membuat teks


  vertikal, nilai 2 membuat angka pada sumbu y vertikal.


filled    : mengisi area kurva


fillcolor : warna isian diagram batang dan kurva berisi


outline   : garis batas poligon berisi


logplot   : mengatur plot logaritmik


            1 = logaritmik pada y,


            2 = logaritmik pada x dan y,


            3 = logaritmik pada x


own       :


  String yang menunjuk ke rutin plot khusus. Dengan &gt;user, interaksi pengguna


  sama seperti pada plot2d tersedia. Rentang diatur


  sebelum setiap pemanggilan fungsi.


maps      : memetakan ekspresi (0 lebih cepat); fungsi selalu dipetakan.


contourcolor : warna garis kontur


contourwidth : ketebalan garis kontur


clipping  : mengaktifkan/menonaktifkan pemotongan area (bawaan true)


title     :


  Digunakan untuk memberi keterangan plot. Judul tampil di atas


  plot. Label sumbu x dan y dapat ditambahkan dengan


  xl="string" atau yl="string". Label lain dapat ditambahkan menggunakan


  fungsi label() atau labelbox(). Judul dapat berupa teks Unicode


  atau gambar rumus LaTeX.


cgrid     :


  Menentukan jumlah garis grid untuk plot grid kompleks.


  Nilainya sebaiknya merupakan pembagi ukuran matriks dikurangi 1 (jumlah


  subinterval). cgrid dapat berupa vektor [cx,cy].


Ringkasan


Fungsi ini dapat menggambar


* 
ekspresi, call collection, atau fungsi satu variabel,

* 
kurva parametrik,

* 
data x terhadap data y,

* 
fungsi implisit,

* 
diagram batang,

* 
grid kompleks,

* 
poligon.


Jika fungsi atau ekspresi untuk xv diberikan, plot2d() menghitung


nilai pada rentang yang ditentukan menggunakan fungsi atau ekspresi tersebut. Ekspresi


harus menggunakan variabel x. Rentang harus
% ditentukan melalui parameter a dan b, kecuali jika rentang bawaan
% [-2,2] digunakan. Rentang y dihitung otomatis,
% kecuali c dan d ditentukan, atau radius r digunakan untuk memberikan rentang
% [-r,r] untuk x dan y. Untuk plot fungsi, plot2d menggunakan


evaluasi fungsi secara adaptif sebagai pengaturan bawaan. Untuk mempercepat


plot fungsi rumit, nonaktifkan fitur ini dengan &lt;adaptive dan
% kurangi jumlah interval n jika diperlukan. plot2d() juga
% menggunakan pemetaan secara bawaan, yaitu menghitung elemen plot
% satu per satu. Jika ekspresi atau fungsi dapat menerima
% vektor x, pemetaan dapat dinonaktifkan dengan &lt;maps agar evaluasi lebih cepat.


Plot adaptif selalu dihitung satu elemen demi satu elemen. 


Jika fungsi atau ekspresi xv dan yv ditentukan sekaligus,


plot2d() membuat kurva dengan nilai xv sebagai koordinat x


dan nilai yv sebagai koordinat y. Dalam kasus ini, rentang parameter


harus ditentukan melalui xmin dan xmax. Ekspresi di dalam string


harus menggunakan variabel parameter x.


    

# Latihan Tambahan: 5 Soal Plot 2D dan Penyelesaian dengan EMT

Latihan berikut diambil sebagai contoh aplikasi dari materi Aljabar, Kalkulus,
dan Trigonometri. Setiap soal mencantumkan langkah matematis, kode EMT,
gambaran output, dan uraian sederhana. Jalankan baris kode untuk melihat grafik.


    

## Soal 1 — Fungsi Kuadrat (Aljabar)

Soal:
Gambarkan f(x)=x^2-4x+3 pada rentang -1 sampai 5. Tentukan titik potong
sumbu-x, titik potong sumbu-y, dan titik puncak parabola.


Penyelesaian:
Faktorkan f(x)=(x-1)(x-3). Jadi, titik potong sumbu-x adalah (1,0) dan (3,0).
Untuk x=0, f(0)=3, sehingga titik potong sumbu-y adalah (0,3).
Titik puncak memiliki x=-b/(2a)=2. Nilai f(2)=-1, maka puncaknya (2,-1).


\>f(x):=x^2-4\*x+3;

\>plot2d("f(x)",-1,5,-2,8,grid=6,xl="x",yl="f(x)",title="Grafik Fungsi Kuadrat"):


Penjelasan output:
Grafik berbentuk parabola yang terbuka ke atas karena koefisien x^2 positif.
Kurva memotong sumbu-x pada x=1 dan x=3, sumbu-y pada y=3, dan mencapai
nilai minimum -1 pada x=2.


    

## Soal 2 — Fungsi Kubik dan Turunan (Kalkulus)

Soal:
Gambar g(x)=x^3-3x pada rentang -3 sampai 3. Tentukan akar serta titik
maksimum dan minimum lokalnya.


Penyelesaian:
g(x)=x(x^2-3), sehingga akar-akar: x=-sqrt(3), 0, dan sqrt(3).
Turunan g'(x)=3x^2-3. Dengan g'(x)=0 diperoleh x=-1 dan x=1.
g(-1)=2 (maksimum lokal), sedangkan g(1)=-2 (minimum lokal).


\>g(x):=x^3-3\*x;

\>plot2d("g(x)",-3,3,-8,8,grid=6,xl="x",yl="g(x)",title="Grafik Fungsi Kubik"):


Penjelasan output:
Kurva kubik memotong sumbu-x pada tiga akar. Kurva naik hingga maksimum lokal
(-1,2), kemudian turun hingga minimum lokal (1,-2), lalu naik kembali.


    

## Soal 3 — Fungsi Trigonometri (Trigonometri)

Soal:
Gambar h(x)=2sin(x)+cos(x), sin(x), dan cos(x) pada rentang -2pi sampai 2pi.
Tentukan amplitudo dan periode h(x).


Penyelesaian:
Bentuk 2sin(x)+cos(x) dapat ditulis sebagai sqrt(5)sin(x+phi), dengan
cos(phi)=2/sqrt(5) dan sin(phi)=1/sqrt(5). Amplitudo adalah sqrt(5),
sedangkan periodenya 2pi karena sin dan cos memiliki periode 2pi.


\>plot2d(["2\*sin(x)+cos(x)","sin(x)","cos(x)"],-2\*pi,2\*pi,-3,3,grid=6,color=[red,blue,green],title="Gabungan Sinus dan Cosinus"):


Penjelasan output:
Kurva pertama adalah 2sin(x)+cos(x); dua kurva lainnya merupakan sin(x) dan
cos(x). Kurva gabungan berayun antara -sqrt(5) dan sqrt(5), dan berulang
setelah interval 2pi. Sudut pada kode EMT menggunakan radian.


    

## Soal 4 — Fungsi Rasional dan Asimtot (Aljabar)

Soal:
Gambar r(x)=(x+1)/(x-2) pada rentang -5 sampai 5. Tentukan asimtot tegak,
asimtot mendatar, serta titik potong dengan kedua sumbu.


Penyelesaian:
Penyebut nol pada x=2, sehingga asimtot tegaknya x=2.
Derajat pembilang dan penyebut sama; perbandingan koefisien tertinggi 1/1,
maka asimtot mendatar y=1. Titik potong sumbu-x: x=-1.
Titik potong sumbu-y: r(0)=-1/2, yaitu (0,-1/2).


\>r(x):=(x+1)/(x-2);

\>plot2d("r(x)",-5,5,-5,5,grid=6,xl="x",yl="r(x)",title="Grafik Fungsi Rasional"):


Penjelasan output:
Grafik memiliki dua cabang yang terpisah di x=2. Ketika x mendekati 2,
fungsi tidak memiliki nilai hingga. Untuk x yang sangat besar atau sangat kecil,
kurva semakin mendekati garis y=1.


    

## Soal 5 — Lingkaran sebagai Kurva Implisit (Geometri Analitik)

Soal:
Gambar lingkaran x^2+y^2=9 menggunakan plot kurva implisit. Tentukan pusat
dan jari-jari lingkaran.


Penyelesaian:
Bentuk standar lingkaran adalah (x-a)^2+(y-b)^2=R^2.
Persamaan x^2+y^2=9 menunjukkan pusat (0,0) dan jari-jari R=3.
EMT menggambar kurva level dengan ekspresi x^2+y^2 pada level 9.


\>plot2d("x^2+y^2",level=9,a=-4,b=4,c=-4,d=4,grid=6,title="Lingkaran x^2+y^2=9"):


Penjelasan output:
Output berupa lingkaran berpusat di (0,0) dengan jari-jari 3. Setiap titik
pada lingkaran memiliki jarak 3 dari pusat. Bentuk kurva simetris terhadap
sumbu x dan sumbu y.


    
    

