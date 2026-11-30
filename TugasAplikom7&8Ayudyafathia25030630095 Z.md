# Menggambar Plot 3D dengan EMT
Ini adalah pengantar mengenai plot 3D di Euler. Kita memerlukan plot 3D untuk memvisualisasikan fungsi dua variabel.


Euler menggambar fungsi semacam ini dengan algoritma pengurutan untuk menyembunyikan bagian yang berada di belakang. Secara umum, Euler menggunakan proyeksi pusat.
Secara bawaan, sudut pandang berasal dari kuadran x-y positif menuju titik asal x=y=z=0, sedangkan angle=0° menunjukkan pandangan
ke arah sumbu y. Sudut dan ketinggian pandang dapat diubah.


Euler dapat menggambar


* 
permukaan dengan bayangan warna serta garis atau rentang kontur,

* 
kumpulan titik,

* 
kurva parametrik,

* 
permukaan implisit.


Plot 3D suatu fungsi menggunakan plot3d. Cara termudah ialah menggambar ekspresi dalam x dan y. Parameter r menentukan rentang
plot di sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut tidak lurus melainkan melengkung/melingkar, baik
melingkar secara mendatar maupun melingkar turun/naik (seperti papan peluncur pada kolam renang. Temukan rumusnya.


# Fungsi Dua Variabel

Untuk menggambar grafik suatu fungsi, gunakan


* 
ekspresi sederhana dalam x dan y,

* 
nama fungsi yang memiliki dua variabel,

* 
atau matriks data.


Secara bawaan digunakan kisi kawat berisi dengan warna berbeda pada kedua sisi. Perhatikan bahwa jumlah interval kisi bawaan adalah
10, tetapi plot menggunakan 40x40 persegi panjang secara bawaan untuk membentuk permukaan. Pengaturan ini dapat diubah.


* 
n=40, n=[40,40]: jumlah garis kisi pada setiap arah

* 
grid=10, grid=[10,10]: jumlah garis kisi pada setiap arah.


Kita menggunakan nilai bawaan n=40 dan grid=10.


\>plot3d("x^2+y^2"):


Interaksi pengguna dapat dilakukan dengan parameter &gt;user. Pengguna dapat menekan tombol berikut.


* 
left,right,up,down: mengubah sudut pandang

* 
+,-: memperbesar atau memperkecil tampilan

* 
a: membuat anaglif (lihat di bawah)

* 
l: mengaktifkan atau menonaktifkan pengaturan arah sumber cahaya (lihat di bawah)

* 
space: mengembalikan pengaturan bawaan

* 
return: mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Putar dengan tombol arah (tekan Enter untuk selesai)"):


Rentang plot untuk fungsi dapat ditentukan menggunakan


* 
a,b: rentang x

* 
c,d: rentang y

* 
r: persegi simetris di sekitar (0,0).

* 
n: jumlah subinterval untuk plot.


Terdapat beberapa parameter untuk mengatur skala fungsi atau mengubah tampilan grafik.


fscale: mengatur skala nilai fungsi (bawaannya &lt;fscale).


scale: bilangan atau vektor 1x2 untuk mengatur skala arah x dan y.


frame: jenis bingkai (bawaan 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


Sudut pandang dapat diubah dengan berbagai cara.


* 
distance: jarak pandang terhadap plot.

* 
zoom: tingkat pembesaran.

* 
angle: sudut terhadap sumbu y negatif dalam radian.

* 
height: ketinggian sudut pandang dalam radian.


Nilai bawaan dapat diperiksa atau diubah dengan fungsi view(). Fungsi ini mengembalikan parameter sesuai urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak pandang yang lebih dekat memerlukan pembesaran lebih kecil. Efeknya menyerupai lensa
sudut lebar.


Dalam contoh berikut, angle=0 dan height=0 memberikan pandangan dari arah sumbu
y negatif. Label sumbu y disembunyikan dalam keadaan ini.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


Plot selalu diarahkan ke pusat kubus plot. Anda dapat memindahkan pusatnya dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


Plot diskalakan agar sesuai dengan kubus satuan saat ditampilkan. Jadi, jarak atau pembesaran tidak perlu diubah berdasarkan
ukuran plot. Namun, label tetap mengacu pada ukuran sebenarnya.


Jika pengaturan ini dimatikan dengan scale=false, Anda harus memastikan plot tetap berada dalam jendela gambar dengan
mengubah jarak pandang atau pembesaran dan memindahkan titik pusat.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


Plot polar juga tersedia. Parameter polar=true menggambar plot polar. Fungsinya tetap harus berupa fungsi x dan y. Parameter
"fscale" mengatur skala fungsi secara tersendiri. Jika tidak, fungsi diskalakan agar masuk ke dalam kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


Parameter rotate memutar fungsi dalam x mengelilingi sumbu x.


* 
rotate=1: menggunakan sumbu x

* 
rotate=2: menggunakan sumbu z


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


Berikut adalah plot dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


# Plot Kontur

Dalam plot, Euler menambahkan garis kisi. Sebagai alternatif, kita dapat menggunakan garis kontur dengan
satu corak warna atau spektrum warna. Euler dapat memperlihatkan ketinggian fungsi pada
plot menggunakan bayangan warna. Semua plot 3D di Euler dapat menghasilkan anaglif merah/sian.


* 
&gt;hue: menampilkan gradasi pencahayaan alih-alih kisi kawat.

* 
&gt;contour: menggambar garis kontur otomatis pada plot.

* 
level=... (atau levels): vektor nilai untuk garis kontur.


Pengaturan bawaan adalah level="auto", yang menghitung sejumlah garis kontur secara otomatis. Seperti
terlihat pada plot, tingkatan tersebut sebenarnya berupa rentang nilai kontur.


Gaya bawaan dapat diubah. Untuk plot kontur berikut, kita menggunakan kisi lebih rapat
berukuran 100x100 titik, mengatur skala fungsi dan plot, serta menggunakan sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


Bayangan warna bawaan menggunakan warna abu-abu. Namun, tersedia pula rentang warna spektral.


* 
&gt;spectral: menggunakan skema spektral bawaan

* 
color=...: menggunakan warna tertentu atau skema spektral


Pada plot berikut, kita menggunakan skema spektral bawaan dan menambah jumlah titik agar tampilannya sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


Selain garis kontur otomatis, kita juga dapat menentukan nilai garis kontur. Ini menghasilkan garis kontur tipis
alih-alih rentang tingkat kontur.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


Pada plot berikut, kita menggunakan dua pita tingkat kontur yang sangat lebar, dari -0.1 sampai 1 dan dari 0.9 sampai 1. Nilainya dimasukkan sebagai matriks
dengan batas tingkat kontur pada setiap kolom.


Selain itu, kita menambahkan kisi dengan 10 interval di setiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


Pada contoh berikut, kita menggambar himpunan yang memenuhi


Kita menggunakan satu garis tipis untuk garis kontur tersebut.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


Kita juga dapat menampilkan bidang kontur di bawah plot. Warna dan
jaraknya terhadap plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


Berikut beberapa gaya lainnya. Kita selalu menonaktifkan bingkai dan menggunakan
berbagai skema warna untuk plot serta kisi.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


Tersedia beberapa skema spektral lain, bernomor 1 sampai 9. Anda juga dapat menggunakan color=value, dengan pilihan value


* 
spectral: untuk rentang warna biru sampai merah

* 
white: untuk rentang warna yang lebih lembut

* 
yellowblue,purplegreen,blueyellow,greenred

* 
blueyellow, greenpurple,yellowblue,redgreen


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


Sumber cahaya dapat diubah dengan tombol l dan tombol arah ketika pengguna berinteraksi. Pengaturannya juga bisa dilakukan melalui
parameter.


* 
light: arah sumber cahaya

* 
amb: intensitas cahaya sekitar antara 0 dan 1


Perhatikan bahwa program tidak membedakan kedua sisi plot. Tidak ada bayangan jatuh. Untuk membuatnya,
Anda memerlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Tekan l dan tombol arah (Enter untuk keluar)"):


Parameter color mengubah warna permukaan. Warna garis kontur juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


Warna 0 memberikan efek pelangi khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


Permukaan juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


# Plot Implisit

Ada juga plot implisit dalam tiga dimensi. Euler membuat irisan yang melintasi objek. Fitur plot3d
mencakup plot implisit. Plot ini memperlihatkan himpunan titik nol dari fungsi tiga variabel.


Solusi dari


dapat divisualisasikan dalam irisan yang sejajar dengan bidang x-y, x-z, dan y-z.


* 
implicit=1: irisan sejajar bidang y-z

* 
implicit=2: irisan sejajar bidang x-z

* 
implicit=4: irisan sejajar bidang x-y


Jumlahkan nilai-nilai tersebut jika diperlukan. Pada contoh ini, kita menggambar


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


    Cannot combine a 41x41 and a 1x81 matrix for +!
    Error in expression: ((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)-d
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        z=f(x,y;args());

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


# Menggambar Data 3D

Sama seperti plot2d, plot3d juga menerima data. Untuk objek 3D, Anda perlu menyediakan matriks nilai x, y, dan z, atau tiga
fungsi atau ekspresi fx(x,y), fy(x,y), fz(x,y).


Karena x,y,z merupakan matriks, kita menganggap (t,s) melintasi kisi berbentuk persegi. Dengan demikian, Anda dapat menggambar hasil pemetaan persegi panjang
di dalam ruang.


Anda dapat menggunakan bahasa matriks Euler untuk menghasilkan koordinat secara efisien.


Pada contoh berikut, kita menggunakan vektor nilai t dan vektor kolom nilai s untuk membuat parameterisasi permukaan
bola. Pada gambar, kita dapat menandai wilayah tertentu, dalam hal ini wilayah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


Berikut contoh yang merupakan grafik sebuah fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


Namun, kita dapat membuat berbagai macam permukaan. Berikut adalah permukaan yang sama
sebagai fungsi


\>plot3d(t\*s,t,s,angle=180°,grid=10):


Dengan sedikit usaha tambahan, kita dapat menghasilkan banyak jenis permukaan.


Pada contoh berikut, kita membuat tampilan permukaan bola terdistorsi dengan gradasi warna. Koordinat bola yang umum adalah


dengan


Kita mendistorsinya dengan faktor


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


Tentu saja, kumpulan titik juga dapat digambar. Untuk menggambar data titik dalam ruang, kita membutuhkan tiga vektor koordinat
titik-titik tersebut.


Gaya tampilannya sama seperti pada plot2d dengan points=true;


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


Kurva 3D juga dapat digambar. Dalam hal ini, lebih mudah untuk menghitung terlebih dahulu
titik-titik pada kurva. Untuk kurva pada bidang, kita menggunakan urutan koordinat dan
parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


EMT juga dapat menggambar dalam mode anaglif. Untuk melihat plot semacam ini, Anda memerlukan kacamata merah/sian.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


Skema warna spektral sering digunakan pada plot. Skema ini memperjelas perbedaan ketinggian
fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


Euler juga dapat menggambar permukaan berparameter ketika parameternya berupa nilai x, y, dan
z hasil pemetaan kisi persegi panjang dalam ruang.


Untuk demonstrasi berikut, kita menetapkan parameter u dan v, lalu membuat koordinat ruang
dari parameter tersebut.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


Berikut adalah contoh yang lebih rumit dan terlihat mengesankan jika menggunakan kacamata merah/sian.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


# Plot Statistik

Diagram batang juga dapat dibuat. Untuk itu, kita harus menyediakan


* 
x: vektor baris dengan n+1 elemen

* 
y: vektor kolom dengan n+1 elemen

* 
z: matriks nilai berukuran nxn.


Ukuran z boleh lebih besar, tetapi hanya nilai-nilai nxn yang digunakan.


Pada contoh ini, kita menghitung nilai terlebih dahulu. Kemudian, x dan y disesuaikan agar vektor-vektornya berpusat pada nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


Plot suatu permukaan dapat dibagi menjadi dua bagian atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


Jika Anda memuat atau menghasilkan matriks data M dari sebuah file dan ingin menggambarnya dalam
3D, Anda dapat menskalakan matriks ke [-1,1] menggunakan scale(M), atau mengatur
skalanya dengan &gt;zscale. Ini dapat dikombinasikan dengan faktor skala tersendiri
yang diterapkan sebagai pengaturan tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


Kita ingin memutar kurva hati mengelilingi sumbu y. Berikut adalah ekspresi yang
mendefinisikan bentuk hati tersebut:


Selanjutnya kita menetapkan


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


Dengan ini, kita dapat mendefinisikan fungsi numerik untuk mencari r jika a diketahui. Dengan
fungsi tersebut, kita dapat menggambar bentuk hati hasil putaran sebagai permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


Berikut adalah plot 3D dari bentuk di atas yang diputar mengelilingi sumbu z. Kita mendefinisikan
fungsi yang menggambarkan objek tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


# Plot 3D Khusus

Fungsi plot3d sangat berguna, tetapi tidak memenuhi semua kebutuhan. Selain sejumlah prosedur dasar, kita juga dapat membuat
plot dengan bingkai untuk objek apa pun yang diinginkan.


Walaupun Euler bukan program pemodelan 3D, Euler dapat menggabungkan beberapa objek dasar. Kita mencoba memvisualisasikan paraboloid beserta bidang singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang framedplot() menyediakan bingkai dan mengatur sudut pandang.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


Dengan cara serupa, Anda dapat menggambar bidang kontur secara manual. Perhatikan bahwa plot3d() secara bawaan mengatur jendela ke fullwindow(), sedangkan
plotcontourplane() menganggap pengaturan itu telah digunakan.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


# Animasi

Euler dapat menggunakan rangkaian bingkai untuk menghitung animasi terlebih dahulu.


Salah satu fungsi yang memanfaatkan teknik ini adalah rotate. Fungsi tersebut dapat
mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi ini memanggil
addpage() untuk setiap plot baru. Terakhir, fungsi tersebut menganimasikan plot-plotnya.


Silakan pelajari kode sumber rotate untuk mengetahui detail lebih lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


# Menggambar dengan Povray

Dengan bantuan berkas Euler povray.e, Euler dapat menghasilkan berkas Povray. Hasil gambarnya sangat menarik.


Anda perlu memasang Povray (32-bit atau 64-bit) dari http://www.povray.org/, lalu menambahkan subdirektori "bin" Povray ke
path lingkungan sistem, atau mengatur variabel "defaultpovray" dengan path lengkap yang mengarah ke "pvengine.exe".


Antarmuka Povray pada Euler membuat berkas Povray di direktori utama pengguna dan memanggil Povray untuk memproses
berkas tersebut. Nama berkas bawaan adalah current.pov dan direktori bawaannya eulerhome(), biasanya c:\Users\Username\Euler.
Povray menghasilkan berkas PNG yang dapat dimuat Euler ke dalam notebook. Gunakan povclear() untuk membersihkan berkas-berkas ini.


Fungsi pov3d memiliki kegunaan yang mirip dengan plot3d. Fungsi tersebut dapat menghasilkan grafik fungsi f(x,y) atau permukaan dengan
koordinat X,Y,Z dalam matriks, termasuk garis kontur opsional. Fungsi ini menjalankan perender sinar (raytracer) secara otomatis dan
memuat hasil tampilan ke dalam notebook Euler.


Selain pov3d(), terdapat banyak fungsi untuk menghasilkan objek Povray. Fungsi-fungsi ini mengembalikan string berisi
kode Povray untuk objek tersebut. Untuk menggunakannya, mulai berkas Povray dengan povstart(). Kemudian gunakan writeln(...) untuk
menuliskan objek ke berkas adegan. Terakhir, akhiri berkas dengan povend(). Secara bawaan, perender sinar akan dijalankan dan
gambar PNG dimasukkan ke dalam notebook Euler.


Fungsi objek mempunyai parameter bernama "look", yang membutuhkan string berisi kode Povray untuk tekstur dan hasil akhir
permukaan objek. Fungsi povlook() dapat digunakan untuk menghasilkan string ini. Parameternya mencakup warna,
transparansi, pencahayaan Phong, dan sebagainya.


Perhatikan bahwa lingkungan Povray memiliki sistem koordinat yang berbeda. Antarmuka ini mengonversi semua koordinat ke sistem
Povray. Jadi, Anda tetap dapat menggunakan sistem koordinat Euler dengan z mengarah vertikal ke atas dan sumbu x,y,z mengikuti
kaidah tangan kanan.


Anda perlu memuat berkas povray.


\>load povray;


Pastikan direktori bin Povray sudah ada dalam path. Jika belum, ubah variabel berikut agar memuat path
menuju berkas yang dapat dijalankan (executable) dari Povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Sebagai percobaan awal, kita menggambar fungsi sederhana. Perintah berikut membuat berkas Povray di direktori pengguna
dan menjalankan Povray untuk merender berkas tersebut dengan teknik penelusuran sinar.


Jika menjalankan perintah berikut, antarmuka Povray seharusnya terbuka, memproses berkas, kemudian tertutup secara otomatis. Demi keamanan,
Anda akan ditanya apakah berkas executable diizinkan berjalan. Anda dapat menekan Cancel untuk menghentikan pertanyaan berikutnya. Anda
mungkin perlu menekan OK pada jendela Povray untuk mengonfirmasi dialog awal Povray.


\>plot3d("x^2+y^2",zoom=2):

\>pov3d("x^2+y^2",zoom=3);


Kita dapat membuat fungsi menjadi transparan dan menambahkan efek akhir permukaan lainnya. Kita juga
dapat menambahkan garis kontur ke plot fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


Terkadang kita perlu menonaktifkan penskalaan fungsi secara otomatis dan mengatur skalanya secara manual.


Kita menggambar himpunan titik pada bidang kompleks yang hasil kali jaraknya ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


# Menggambar dengan Koordinat

Selain menggunakan fungsi, kita dapat menggambar dengan koordinat. Seperti pada plot3d, kita memerlukan tiga matriks untuk mendefinisikan objek.


Pada contoh ini, kita memutar suatu fungsi mengelilingi sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


Pada contoh berikut, kita menggambar gelombang teredam. Kita menghasilkan gelombang menggunakan bahasa matriks Euler.


Kita juga memperlihatkan cara menambahkan objek lain ke sebuah adegan pov3d. Untuk pembuatan objek, lihat
contoh-contoh berikut. Perhatikan bahwa plot3d menskalakan plot agar sesuai dengan kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


Dengan metode pewarnaan permukaan Povray yang lebih canggih, jumlah titik yang sangat sedikit pun dapat
menghasilkan permukaan yang sangat halus. Hanya pada bagian tepi dan bayangan
cara ini mungkin terlihat jelas.


Untuk melakukannya, kita perlu menambahkan vektor normal di setiap titik matriks.


\>Z &= x^2\*y^3


    
                                                               2  3
                                                              x  y
    

Persamaan permukaannya adalah [x,y,Z]. Kita menghitung dua turunan
terhadap x dan y, lalu mengambil perkalian silang keduanya sebagai vektor normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita mendefinisikan vektor normal sebagai perkalian silang kedua turunan tersebut, lalu
mendefinisikan fungsi koordinat.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                                            3       2  2
                                                    [- 2 x y , - 3 x  y , 1]
    

Kita hanya menggunakan 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


Berikut adalah simpul trefoil yang dibuat oleh A. Busser dalam Povray. Terdapat
versi yang telah ditingkatkan pada bagian contoh.


Lihat: Examples\Trefoil Knot | Trefoil Knot


Agar tampil bagus tanpa terlalu banyak titik, kita menambahkan vektor normal di sini.
Kita menggunakan Maxima untuk menghitung vektor normal. Pertama, tiga
fungsi koordinat sebagai ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Selanjutnya, dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang kita menghitung vektor normal, yaitu perkalian silang kedua turunan tersebut.


\>dn &= crossproduct(dx,dy);


Kemudian kita mengevaluasi semuanya secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor-vektor normal merupakan hasil evaluasi ekspresi simbolik dn[i]
untuk i=1,2,3. Sintaksnya adalah &amp;"expression"(parameters). Ini
merupakan alternatif metode pada contoh sebelumnya, ketika kita mendefinisikan
ekspresi simbolik NX, NY, NZ terlebih dahulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


Kita juga dapat membuat kisi dalam ruang 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


Dengan povgrid(), kita dapat membuat kurva.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


# Objek Povray

Di atas, kita menggunakan pov3d untuk menggambar permukaan. Antarmuka Povray pada Euler juga dapat membuat objek Povray. Objek-objek ini
disimpan sebagai string dalam Euler dan perlu dituliskan ke sebuah berkas Povray.


Kita memulai keluaran dengan povstart().


\>povstart(zoom=4);


Pertama, kita mendefinisikan tiga tabung (silinder) dan menyimpannya sebagai string di Euler.


Fungsi povx() dan fungsi sejenisnya cukup mengembalikan vektor [1,0,0], yang juga dapat digunakan sebagai pengganti.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray yang belum perlu kita pahami
pada tahap ini.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti terlihat, kita telah menambahkan tekstur dengan tiga warna berbeda pada objek-objek tersebut.


Hal ini dilakukan oleh povlook(), yang mengembalikan string berisi
kode Povray yang diperlukan. Kita dapat menggunakan warna bawaan Euler atau menentukan
warna sendiri. Kita juga dapat menambahkan transparansi atau mengubah pencahayaan sekitar.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek hasil irisan dan menuliskan hasilnya ke
berkas.


\>writeln(povintersection([c1,c2,c3]));


Irisan tiga silinder sulit dibayangkan jika Anda belum pernah
melihatnya.


\>povend;


Fungsi-fungsi berikut menghasilkan fraktal secara rekursif.


Fungsi pertama menunjukkan cara Euler menangani objek Povray sederhana. Fungsi
povbox() mengembalikan string berisi koordinat kotak,
tekstur, dan hasil akhir permukaan.


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


Operasi selisih memungkinkan suatu objek dipotong oleh objek lain. Seperti
operasi irisan, keduanya termasuk objek CSG pada Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kita mendefinisikan objek di dalam Povray, bukan
menggunakan string pada Euler. Definisi dituliskan ke berkas
secara langsung.


Koordinat kotak -1 berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat menggunakan objek ini dalam povobject(), yang seperti biasa mengembalikan
string.


\>c1=povobject("mycube",povlook(red));


Kita membuat kubus kedua, kemudian sedikit memutar dan mengubah skalanya.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Selanjutnya kita mengambil selisih kedua objek.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


# Fungsi Implisit

Povray dapat menggambar himpunan dengan f(x,y,z)=0, seperti parameter implicit pada plot3d. Namun, hasilnya
terlihat jauh lebih baik.


Sintaks fungsi-fungsi tersebut sedikit berbeda. Anda tidak dapat menggunakan keluaran Maxima ataupun ekspresi Euler.


\>povstart(angle=70°,height=50°,zoom=4);

\>c=0.1; d=0.1; ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>   povend();


    Error : Povray error!
    
    Error generated by error() command
    
    povray:
        error("Povray error!");
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit. Perhatikan perbedaan sintaks dalam
ekspresinya.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


# Objek Mesh (Jala)

Pada contoh ini, kita menunjukkan cara membuat objek mesh dan menggambarnya dengan informasi tambahan.


Kita ingin memaksimumkan xy dengan syarat x+y=1 dan memperlihatkan persinggungan garis-garis kontur.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek sebagai string seperti sebelumnya karena ukurannya terlalu besar. Jadi, kita mendefinisikan objek dalam berkas Povray menggunakan
#declare. Fungsi povtriangle() melakukan hal ini secara otomatis. Fungsi tersebut juga menerima vektor normal seperti pov3d().


Perintah berikut mendefinisikan objek mesh dan langsung menuliskannya ke dalam berkas.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram yang akan diiris dengan permukaan.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tulis permukaan setelah dikurangi kedua cakram.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tulis kedua hasil irisan.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tandai sebuah titik pada nilai maksimum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu lalu selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


# Anaglif pada Povray

Untuk menghasilkan anaglif yang dilihat menggunakan kacamata merah/sian, Povray harus dijalankan dua kali
dari posisi kamera yang berbeda. Proses ini menghasilkan dua berkas Povray dan dua
berkas PNG, yang dimuat menggunakan fungsi loadanaglyph().


Tentu saja, Anda memerlukan kacamata merah/sian untuk melihat contoh-contoh berikut
dengan baik.


Fungsi pov3d() memiliki opsi sederhana untuk menghasilkan anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


Jika Anda membuat adegan dengan objek, masukkan proses pembuatan
adegan ke dalam sebuah fungsi, lalu jalankan dua kali dengan nilai
parameter anaglyph yang berbeda.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi povanaglyph() melakukan semua proses tersebut. Parameternya sama seperti gabungan
parameter povstart() dan povend().


\>povanaglyph("myscene",zoom=4.5);


# Mendefinisikan Objek Sendiri

Antarmuka Povray pada Euler menyediakan banyak objek. Namun, Anda
tidak terbatas pada objek-objek tersebut. Anda dapat membuat objek sendiri yang menggabungkan
objek lain atau bahkan benar-benar baru.


Kita akan mencontohkan sebuah torus. Perintah Povray untuk objek ini adalah "torus". Jadi, kita
mengembalikan string yang berisi perintah dan parameternya. Perhatikan bahwa
pusat torus selalu berada di titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Berikut adalah torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari gunakan objek ini untuk membuat torus kedua yang digeser dan
diputar.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita menempatkan objek-objek ini di dalam adegan. Untuk tampilan permukaannya, kita menggunakan pencahayaan
Phong.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
 &gt;povend();  

memanggil program Povray. Namun, jika terjadi kesalahan, perintah ini tidak
menampilkan pesan kesalahan. Oleh karena itu, Anda sebaiknya menggunakan


 &gt;povend(&lt;exit);  

jika ada yang tidak berjalan dengan baik. Perintah ini akan membiarkan jendela Povray tetap terbuka.


\>povend(h=320,w=480);


    Function povstart not found.
    Try list ... to find functions!
    Error in:
    povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); writeln(povobject(t1,povlook(green,phong=1))); writeln(povobj ...
                                                           ^

Berikut adalah contoh yang lebih kompleks. Kita menyelesaikan


dan menampilkan titik-titik yang memenuhi kendala serta solusi optimal dalam plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini memiliki solusi.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, contoh ini memiliki solusi.


Selanjutnya kita mendefinisikan dua objek. Objek pertama adalah bidang


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian, kita mendefinisikan irisan semua setengah-ruang dan sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita dapat menggambar adegan tersebut.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut adalah lingkaran di sekitar titik optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Dan sebuah galat pada arah titik optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita menambahkan teks ke layar. Teks merupakan objek 3D. Kita perlu menempatkan
dan memutarnya agar sesuai dengan sudut pandang kita.


\>writeln(povtext("Masalah Program Linear",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


# Contoh Lainnya

Anda dapat menemukan beberapa contoh Povray lainnya di Euler dalam
berkas-berkas berikut.


Contoh Soal Menggambar Permukaan Paraboloid




z= x^2 + y^2


dengan (x) dan (y) berada pada interval (-3,3). Tentukan bentuk
permukaan grafik dan titik minimum dari fungsi tersebut.


\>plot3d("x^2+y^2",a=-3,b=3,c=-3,d=3,\>contour,n=50):


Contoh menggambar permukaan bola


 x^2+y^2+z^2=9  

tentukan jari jari bola serta pusatnya, kemudian 


isualisasikan menggunakan plot 3D


\>plot3d("x^2+y^2+z^2-9",r=3,implicit=7):


Contoh soal Menggambar permukaan gelombang


z = sing (x)+cos(y)


pada interval x,y [-2pi,2pi]. Amati pola gelombang, titik maksimum,
titik minimum, dan perubahan nilai fungsi.


\>plot3d("sin(x)\*cos(y)",a=-2\*pi,b=2\*pi,c=-2\*pi,d=2\*pi,n=80,title="Gelombang z=sin(x)cos(y)"):


