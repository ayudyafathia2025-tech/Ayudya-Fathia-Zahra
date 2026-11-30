# Tugas 8 | Eksplorasi data, simulasi peluang, dan uji statistika
Aplikasi Komputer | Matematika S1, Universitas Negeri Yogyakarta
Praktikum pekan 13-14 menggunakan Euler Math Toolbox (EMT)


## Menyiapkan folder praktikum

Simpan notebook ini satu folder dengan table.dat, table1.dat, sample.csv,
GOOG.csv, excel-data.csv, test.csv, test.dat, dan test.e. Buka notebook di
EMT dan tekan Enter pada perintah bertanda &gt; secara berurutan. Ctrl+R
dari perintah pertama menjalankan blok-blok berikutnya. Baris dengan
tiga titik berlanjut ke baris selanjutnya dalam satu blok perintah.


Jalankan kembali blok yang memuat random(), normal(), atau intrandom()
untuk membandingkan hasil dari sampel yang berbeda. Perintah grafik
berakhiran titik dua menyisipkan grafik setelah blok itu dijalankan.
Keluaran angka yang sudah tercetak berfungsi sebagai acuan. Keluaran
acak dari modul dapat berbeda pada setiap kali eksekusi.


## Alur belajar

Bagian 01-05 menghubungkan pengukuran, tabel, peluang, dan pilihan grafik.
Bagian 06-09 membahas hubungan antarvariabel, simulasi, uji, dan sintaks
dasar. Bagian 10 mempraktikkan impor, pembersihan, dan ekspor data.
Bagian 11 memuat tiga penerapan dari buku statistika dan cara membaca
hasilnya.


# 01 | Ringkasan pengukuran dan frekuensi

Vektor satu baris dapat menyimpan satu variabel, sedangkan matriks dapat
menyimpan beberapa variabel. Untuk tabulasi data, setiap baris biasanya
mewakili satu pengamatan dan setiap kolom mewakili satu variabel. Fungsi
mean() dan dev() bekerja per baris, sehingga data pada satu kolom sering
perlu ditranspos atau diambil dengan tablecol().


Rata-rata diperoleh dari jumlah nilai dibagi banyaknya pengamatan. Median
adalah nilai tengah setelah pengurutan. Simpangan baku sampel mengukur
sebaran terhadap rata-rata dengan pembagi n-1 pada ragam sampel.


Dari sepuluh hasil pengukuran berikut, hitung median, rata-rata, dan
simpangan baku sampelnya.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Ringkasan lima angka di bawah memakai median dari masing-masing
separuh data. Jangkauan antarkuartil (IQR) adalah Q3 dikurangi Q1.


\>statLima=quartiles(M,outliers=none);

\>writetable(statLima,labc=["Min","Q1","Median","Q3","Maks"])


           Min        Q1    Median        Q3      Maks
           997       998       999      1002      1004

\>statLima[4]-statLima[2]


    4

Diagram kotak memperlihatkan median, kuartil, ujung kumis, dan pencilan.
Data ini tidak memiliki pencilan menurut aturan 1,5 kali jangkauan
antarkuartil.


\>aspect(1.75); boxplot(M,["Hasil pengukuran"]):


Dengan pendekatan distribusi normal, kita taksir peluang hasil pengukuran
melebihi 1005. Fungsi normaldis(x,m,d) memberikan peluang kumulatif P(X &lt;=
x) untuk rata-rata m dan simpangan baku d. Peluang ekor kanan adalah 1
dikurangi peluang kumulatif.


Fungsi print() menampilkan hasil dalam persen dengan dua angka desimal.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Contoh berikut memuat frekuensi tinggi badan pria dalam delapan kelas.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Gambar histogram frekuensi dengan batas kelas pada sumbu mendatar.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/", ...  
\>     title="Distribusi tinggi badan",xl="Tinggi badan",yl="Frekuensi"):


Susun tabel dengan tiga kolom yang memuat batas bawah, batas atas, dan
frekuensi tiap kelas. Judul kolom diberikan sebagai vektor teks.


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

Frekuensi relatif diperoleh dengan membagi frekuensi kelas dengan
total pengamatan. Kolom terakhir mengakumulasi persentase dari
kelas pertama sampai kelas berjalan.


\>statFrekRel=100\*v/sum(v); statFrekKum=cumsum(statFrekRel);

\>writetable(T|statFrekRel'|statFrekKum', ...  
\>     labc=["BB","BA","Frek","Relatif %","Kumulatif %"],wc=13,dc=2)


               BB           BA         Frek    Relatif %  Kumulatif %
            155.5        159.5           22          3.4          3.4
            159.5        163.5           71        10.96        14.35
            163.5        167.5          136        20.99        35.34
            167.5        171.5          169        26.08        61.42
            171.5        175.5          139        21.45        82.87
            175.5        179.5           71        10.96        93.83
            179.5        183.5           32         4.94        98.77
            183.5        187.5            8         1.23          100

Ada 648 pengamatan. Kelas dengan frekuensi terbesar adalah
167,5 sampai kurang dari 171,5, dengan 169 pengamatan.
Rata-rata data berkelompok dapat ditaksir dengan mengganti setiap
pengamatan di dalam kelas dengan titik tengah kelasnya. Gunakan rata-rata
dari dua batas kelas untuk memperoleh titik tengah.


Operator | menggabungkan kolom secara mendatar. Fungsi writetable()
menampilkan tabel dengan judul kolom yang diberikan melalui labc.


\>(T[,1]+T[,2])/2 // Titik tengah setiap kelas


            157.5
            161.5
            165.5
            169.5
            173.5
            177.5
            181.5
            185.5

Cara lain memperoleh titik tengah adalah memakai fold() dengan bobot
[0.5,0.5] pada dua batas yang bersebelahan.


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Hitung rata-rata dan simpangan baku dengan memasukkan frekuensi sebagai
bobot titik tengah. Kedua hasil merupakan taksiran untuk data berkelompok.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Tambahkan kurva normal di atas histogram. Fungsi kerapatan normal dengan
rata-rata m dan simpangan baku d adalah sebagai berikut.


Luas kurva kerapatan adalah 1. Untuk membandingkannya dengan histogram
frekuensi berlebar kelas sama, kalikan kerapatan dengan banyak pengamatan
dan lebar kelas, yaitu 4. Tinggi kurva yang terbentuk mendekati frekuensi
harapan per kelas di sekitar titik tersebut.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


# 02 | Pengodean kategori dan tabel silang

Berkas table.dat di folder notebook berisi hasil survei. Data diambil dari
buku Einfuhrung in die Statistik mit R karya A. Handl, sebagaimana
disebutkan di modul. Lihat empat baris awal, termasuk judul kolom.


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

Tabel berisi tujuh kolom angka atau token, yaitu kode kategori berbentuk
teks. Tetapkan daftar token untuk kolom kategoris. Fungsi strtokens()
memecah sebuah teks menjadi vektor token.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Saat membaca tabel, tok2, tok4, dan seterusnya menentukan pemetaan token
untuk kolom yang bersangkutan. Gunakan := pada argumen tambahan tersebut
karena nama-nama itu berada di luar daftar parameter formal readtable().


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Gunakan daftar token yang sama saat menampilkan sepuluh pengamatan awal.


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

Titik menandai data yang hilang. Jika daftar kategori belum diketahui,
cukup sebutkan nomor kolom kategoris dengan ctok. EMT akan mencari dan
memberi kode untuk token yang dijumpai.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() juga mengembalikan daftar token yang ditemukan.


\>tok


    m
    n
    f
    y
    g
    vg

Di dalam matriks, kategori disimpan sebagai kode numerik. Secara bawaan,
teks "." dibaca sebagai nilai hilang dan disimpan sebagai NAN. Parameter NA
dan NAval memungkinkan penanda atau nilai pengganti lain.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Tampilkan matriks kode tanpa memetakan kembali kategori ke label aslinya.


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

Hasil lengkap readtable() dapat disimpan dalam koleksi bernama Table.


\>Table={{readtable("table.dat",ctok=ctok)}};


Untuk menampilkan kembali label kategori, gunakan ctok dan tok yang sama.
Jika memakai koleksi Table, daftar token sudah tersimpan di dalamnya.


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

Fungsi tablecol() mengembalikan kolom yang dipilih sebagai baris serta
indeks pengamatan yang lengkap pada semua kolom tersebut. Baris dengan NAN
pada salah satu kolom pilihan dilewati.


\>{c,i}=tablecol(MT,[5,6]);


Gunakan indeks tersebut untuk menampilkan nomor responden, penilaian, dan
tip hanya pada baris yang lengkap.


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

Ambil matriks data dari elemen pertama koleksi Table.


\>MT=Table[1];


Rata-rata tip dihitung dari 24 nilai yang tersedia. Nilai yang hilang
dilewati dan hasil rata-ratanya 2,175 dalam satuan data.


\>mean(tablecol(MT,6))


    2.175

Fungsi getstatistics() mengembalikan kode unik dan banyak kemunculan tiap
kode. Terapkan pada kolom kedua yang berisi kategori m dan f.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Tampilkan frekuensi dengan label kategori semula sebagai judul baris.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selectrows() memilih indeks baris dengan kategori tertentu. Cari
dahulu kode untuk penilaian g dan vg di vektor token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Pilih pengamatan yang kode penilaiannya termasuk dalam v, lalu urutkan
berdasarkan kolom kelima.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Tampilkan hasil seleksi dengan label kategori aslinya.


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

Untuk membuat tabulasi silang, ambil kolom 2 dan 4. Urutkan dahulu menurut
kode pada kedua kolom itu untuk melihat pasangan kategori.


\>i=sortedrows(MT,[2,4]);  ...  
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

Gunakan getstatistics() dengan dua vektor untuk menghitung banyaknya
pengamatan pada setiap pasangan kategori.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Simpan tabel silang ke berkas keluaran khusus latihan.


\>filename="Tugas8V2\_silang.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Baca kembali tabel dengan judul kolom dan label baris.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Berkas latihan yang baru dibuat dapat dihapus dengan fileremove().


\>fileremove(filename);


# 03 | Dari sampel acak ke distribusi kontinu

Fungsi normal(1,1000) membuat sampel 1.000 nilai normal baku. Mode
distribution pada plot2d() menampilkan histogram dalam skala kerapatan.
Tambahkan kurva kerapatan normal baku sebagai pembanding.


\>p=normal(1,1000);

\>plot2d(p,distribution=20,style="\\/", ...  
\>     title="Sampel normal baku",xl="Nilai",yl="Kerapatan");

\>plot2d("qnormal(x,0,1)",color=red,thickness=2,\>add):


Tinggi batang berubah jika sampel diambil ulang, sedangkan kurva teoritis
tetap. Ulangi ketiga perintah dari pembangkitan sampel untuk membandingkan.


Berikut dua sampel baru, masing-masing berukuran 1.000. Rata-rata
sampel biasanya dekat 0 dan simpangan bakunya dekat 1. Nilai tepatnya
berubah pada setiap pengambilan, sedangkan parameter populasi tetap.


\>simNormal=normal(2,1000);

\>writetable(mean(simNormal)|dev(simNormal), ...  
\>     labc=["Rata-rata","Simpangan"],labr=["Sampel A","Sampel B"],dc=4)


Bandingkan sepuluh sampel normal, masing-masing berisi 1.000 nilai. Kotak
mencakup kuartil pertama sampai ketiga. Garis di dalam kotak adalah median.
Titik setelah ujung kumis menunjukkan pencilan menurut aturan yang
digunakan oleh boxplot().


\>p=normal(10,1000); boxplot(p):


Fungsi intrandom() membangkitkan bilangan bulat acak berpeluang sama.
Simulasikan 6.000 lemparan dadu bersisi enam. Fungsi getmultiplicities(v,x)
menghitung kemunculan tiap unsur v dalam x. Fungsi columnsplot()
menampilkan frekuensi dan garis merah menandai frekuensi harapan 1.000
untuk setiap sisi.


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


Untuk bilangan bulat dengan peluang yang ditetapkan sendiri, gunakan
randpint(). Di sini peluang untuk hasil 1, 2, dan 3 berturut-turut adalah
0,4, 0,1, dan 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [402,  90,  508]

EMT juga dapat membuat sampel dari distribusi eksponensial. Kerapatannya
untuk x &gt;= 0 ditentukan oleh laju positif lambda. Di luar daerah tersebut,
kerapatannya nol.


Fungsi randexponential() menerima rata-rata mu. Contoh memakai mu=2,
sehingga lajunya 0,5.


\>plot2d(randexponential(1,1000,2),\>distribution):


Fungsi distribusi kumulatif F(x) memberikan peluang P(X &lt;= x). Fungsi
inversnya memberikan kuantil pada peluang kumulatif tertentu.


\>plot2d("normaldis",-4,4, ...  
\>     title="Distribusi kumulatif normal baku",xl="x",yl="P(X <= x)"):


Gambar kerapatan normal dengan rata-rata 1 dan simpangan baku 1,5. Arsir
selang dari 2 hingga 5 untuk melihat daerah peluangnya.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


Hitung peluang daerah yang diarsir melalui selisih peluang kumulatif pada
kedua batas.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Peluang yang sama dapat dihitung dengan integral numerik kerapatan.


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Bandingkan kuantil 95% binomial dengan kuantil normal yang mempunyai
rata-rata dan simpangan baku sama. Fungsi invbindis() menginterpolasi nilai
antarbatas bulat. Kuantil binomial bulat terkecil dengan peluang kumulatif
sekurang-kurangnya 0,95 adalah 526.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qchidis() menghitung kerapatan khi-kuadrat. Vektor kolom derajat
bebas menghasilkan beberapa kurva sekaligus, untuk 5, 10, hingga 50.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


Bandingkan keluaran chidis() dengan integral numerik kerapatan qchidis().
Keduanya menghitung P(X &lt;= 1,5) pada derajat bebas 2.


Gunakan invchidis() untuk mencari kuantil dari peluang kumulatif dan
chicdis() untuk menghitung peluang ekor kanan.


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# 04 | Peluang diskret dan hitungan sukses

Pembangkitan dari distribusi diskret dapat dilakukan melalui peluang
kumulatif. Tentukan batas dari 0 sampai 1, lalu cari selang tempat nilai
acak seragam jatuh.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Peluang munculnya sisi i adalah selisih wd[i+1] dan wd[i]. Pada dadu ini,
peluang sisi kedua sedikit lebih tinggi dari 1/6. Fungsi find(v,x)
mengembalikan indeks selang tempat x jatuh pada v yang terurut. Argumen x
dapat berupa vektor.


\>function wrongdice (n,m) := find(wd,random(n,m))


Simulasi yang besar membantu memperlihatkan penyimpangan kecil itu.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


Aturan eksplorasi berikut menghitung selisih absolut terbesar antara
frekuensi relatif dan 1/K, dengan K jumlah sisi. Nilai 1 menunjukkan
selisih terbesar di bawah ambang delta/sqrt(n). Aturan ini dipakai untuk
ilustrasi dan belum dikalibrasi sebagai uji hipotesis pada taraf tertentu.


\>function checkrandom (v, K=6, delta=1) ...


      n=cols(v);
      fr=getmultiplicities(1:K,v);
      return max(abs(fr/n-1/K))<delta/sqrt(n);
      endfunction
</pre>
Dadu berbobot cenderung menghasilkan 0 pada simulasi ini.


\>checkrandom(wrongdice(1,1000000))


Bandingkan dengan dadu seragam bawaan. Hasil dapat berubah saat diulang.


\>checkrandom(intrandom(1,1000000,6))


Fungsi bindis(i,n,p) menghasilkan peluang paling banyak i sukses dalam n
percobaan Bernoulli independen dengan peluang sukses p.


\>bindis(410,1000,0.4)


    0.751401349654

Interval Clopper-Pearson untuk p diperoleh dengan membalik peluang ekor
binomial, yang berkaitan dengan kuantil distribusi beta. Untuk 410
keberhasilan dari 1.000 percobaan, interval 95% adalah sekitar [0,3793,
0,4412].


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Periksa peluang kumulatif dengan menjumlahkan peluang setiap nilai. Untuk n
besar, bindis() lebih efisien dan lebih stabil daripada penjumlahan
langsung.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Gunakan invbindis() untuk memperoleh kuantil binomial terinterpolasi.


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan bridge, lima kartu yang dicari tersebar di dua tangan lawan
(masing-masing 13 kartu). Hitung peluang pembagian 0 lawan 5 atau 1 lawan 4
beserta pasangan sebaliknya, memakai distribusi hipergeometrik.


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Fungsi randmultinomial() menyimulasikan tiga kategori sekaligus. Setiap
baris berikut memuat frekuensi kategori dari 1.000 percobaan.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              366           117           517
              400           109           491
              395            98           507
              395           103           502
              427           105           468
              414           114           472
              398           102           500
              387           102           511
              387            99           514
              423            98           479

# 05 | Membandingkan cara menampilkan data

Data jumlah kursi hasil pemilu parlemen Jerman sejak 1990 digunakan untuk
membandingkan bentuk penyajian yang berbeda.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Simpan singkatan lima kelompok partai sebagai vektor teks.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Kolom pertama berisi tahun. Kolom kedua berisi jumlah kursi parlemen. Kolom
ketiga sampai ketujuh berisi kursi lima kelompok yang ditampilkan. Fungsi
sum(BT) menghitung jumlah kursi kelima kelompok per tahun.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Tampilkan persentase dengan nama partai sebagai judul kolom dan tahun
sebagai label baris. Lebar kolom ditetapkan melalui wc. Kolom dapat
diperlebar secara otomatis agar label terbaca.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut menjumlahkan persentase CDU/CSU dan SPD. Pangsa
gabungan kedua kelompok pada 2009 lebih kecil daripada pada 1990.
Persentase pada tabel merujuk pada total lima kelompok yang ditampilkan.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Pakai statplot() untuk menampilkan titik dan garis sekaligus. Efek serupa
dapat dibuat dengan dua panggilan plot2d() dan opsi &gt;add.


\>statplot(YT,BT1,"b",xl="Tahun pemilu",yl="Pangsa kursi gabungan (%)"):


Tentukan satu warna untuk setiap kelompok partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Susun dua panel dengan figure(). Panel pertama menampilkan jumlah kursi
tahun 2009. Panel kedua menampilkan perubahan dari 2005 sampai 2009.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


Satukan beberapa deret persentase dalam satu grafik dan beri legenda.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


Diagram kolom tiga dimensi memakai label baris, label kolom, dan sudut
pandang yang diatur melalui angle.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=rad(30),ccols=CP):


Diagram mosaik memperlihatkan komposisi kursi dari beberapa tahun. Ukuran
tampilan disesuaikan di sekitar diagram agar label terbaca.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


Gunakan diagram lingkaran untuk komposisi 2009. Urutan irisan disusun agar
CDU/CSU dan FDP, dua kelompok koalisi, berdekatan.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


Diagram bintang memperlihatkan besarnya tiap nilai lewat panjang sinar.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


Diagram impuls dapat menggambarkan satu nilai pada tiap titik diskret.
Contoh memakai tinggi acak seragam dari 0 sampai 1.


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


Skala logaritmik memberi ruang bagi tinggi impuls yang berbeda jauh. Contoh
memakai sampel dari distribusi eksponensial.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


Fungsi columnsplot() memakai vektor nilai dan label yang dapat diatur.
Contoh berikut menghitung banyak kemunculan setiap huruf a sampai z dalam
satu kalimat yang memuat seluruh abjad.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


Sumbu dan teks grafik dapat diatur sendiri, seperti pada diagram fungsi
massa peluang binomial berikut.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Distribusi binomial","dengan p=0.4"]):


Bangkitkan sepuluh bilangan bulat dari 1 sampai 10. Frekuensi sampel dapat
dilihat dengan membuat diagram kolom.


\>v:=intrandom(1,10,10)


    [2,  3,  6,  4,  8,  8,  10,  10,  5,  10]

Ambil semua nilai yang unik dalam v.


\>vu:=unique(v)


    [2,  3,  4,  5,  6,  8,  10]

Hitung frekuensi dan beri batang label sesuai nilai yang muncul.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


Bandingkan dua cara menampilkan sebaran sampel yang sama.


\>x=normal(1,20);


Fungsi empdist(x,vs) membutuhkan vektor sampel vs yang sudah terurut.
Urutkan sampel sebelum menghitung distribusi empiris.


\>xs=sort(x);


Panel pertama menunjukkan proporsi pengamatan di bawah atau sama dengan x.
Panel kedua menunjukkan bentuk histogram melalui garis bergerigi.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


Diagram pencar dapat dibuat dengan opsi &gt;points pada plot2d(). Contoh ini
membandingkan x dan x ditambah versi x yang digeser. Keduanya cenderung
berkorelasi positif karena berbagi komponen x.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


Grafik kuantil-kuantil memasangkan nilai pada tingkat kuantil yang sama.
Contoh membandingkan sampel Student-t dengan 5 derajat bebas dan sampel
normal dengan rata-rata serta simpangan baku yang disamakan.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="Normal",xl="Student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


Kuantil ekstrem Student-t cenderung lebih jauh dari pusat. Penyimpangan di
kedua ujung grafik menunjukkan perbedaan ketebalan ekornya.


Jika ukuran kedua sampel berbeda, samakan banyaknya kuantil yang
dibandingkan. Fungsi berikut mengambil kuantil pada peluang yang tersebar
merata dari 0 hingga 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Bandingkan dua sampel berbeda dari distribusi seragam yang sama.
Titik-titik diharapkan berada dekat garis diagonal.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


# 06 | Hubungan linear dan selisih berpasangan

Regresi linear sederhana menaksir rata-rata respons y pada suatu x dengan
fungsi y taksiran = a + b*x. Metode kuadrat terkecil memilih garis yang
meminimumkan jumlah kuadrat selisih antara data dan taksiran. Fungsi
polyfit(x,y,1) memberikan koefisien [a,b].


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

Jadikan pemodelan tanpa bobot sebagai pembanding.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Berikan bobot yang lebih besar pada pengamatan di dekat x=10.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Bandingkan titik serta kedua garis regresi pada panel pertama. Panel kedua
memperlihatkan fungsi bobot yang digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regresi"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl="Bobot"); ...  
\>   figure(0):


Baca survei table1.dat yang memuat usia mahasiswa, usia orang tua, dan
banyak saudara kandung. Gunakan tok2 untuk menetapkan kode m dan f pada
kolom kedua.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

Plot pasangan usia untuk memeriksa pola hubungan antarkolom.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


Regresikan usia ayah (s) pada usia ibu (t) untuk merangkum hubungan linear
yang terlihat pada sampel.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Garis regresi bebas mempunyai kemiringan sekitar 0,74. Model lain
mempertahankan kemiringan 1 dan menaksir pergeseran d dari rata-rata
selisih berpasangan s-t. Kedua model menjawab pertanyaan yang berbeda.
Pergeseran d menaksir selisih usia rata-rata ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Tampilkan titik, regresi bebas, dan model pergeseran rata-rata pada diagram
pencar yang sama.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


Diagram kotak memperlihatkan perbedaan sebaran usia pada kedua kelompok.


\>boxplot(cs,["Ibu","Ayah"]):


Bandingkan selisih median masing-masing kelompok dengan rata-rata selisih
berpasangan. Kedua ukuran menjelaskan aspek yang berbeda.


\>median(cs[2])-median(cs[1])


    1.5

Untuk selisih dalam keluarga, kurangkan usia ibu dari usia ayah
pada setiap baris dahulu. Baru setelah itu ringkas selisihnya.


\>usiaSelisih=cs[2]-cs[1];

\>writetable([cols(usiaSelisih),mean(usiaSelisih),median(usiaSelisih), ...  
\>     min(usiaSelisih),max(usiaSelisih)], ...  
\>     labc=["Pasangan","Rata-rata","Median","Min","Maks"],wc=11,dc=2)


       Pasangan  Rata-rata     Median        Min       Maks
             20       3.65          3          0         12

Median selisih berpasangan adalah 3 tahun, sedangkan selisih antara
dua median usia marginal di atas adalah 1,5 tahun. Untuk merangkum
jarak usia dalam satu keluarga, gunakan selisih yang berpasangan.
Koefisien korelasi Pearson merangkum arah dan kekuatan hubungan linear.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat Spearman merangkum kecenderungan nilai pada kedua
variabel untuk naik bersama berdasarkan urutannya.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

## Fungsi kemencengan

Bahasa EMT memungkinkan kita mendefinisikan fungsi statistik sendiri.
Contoh berikut memakai koefisien momen ketiga terstandar, dengan m
rata-rata vektor x dan n banyaknya pengamatan.


Koefisien positif menunjukkan kecenderungan berekor ke kanan.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Bentuk vektor memungkinkan operasi pada seluruh pengamatan sekaligus.
Hitung koefisien untuk vektor data yang dibangkitkan.


\>data=normal(20); skew(data)


Pembandingnya adalah koefisien kemencengan Pearson kedua, yaitu tiga kali
selisih rata-rata dan median dibagi simpangan baku.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0512737797453

# 07 | Percobaan berulang dengan Monte Carlo

Simulasi Monte Carlo mengulang percobaan acak untuk menaksir peluang atau
besaran statistik. Pada contoh ini, simulasikan 1.000 percobaan. Pada
setiap percobaan, tiga dadu adil dilempar dan hasilnya dijumlahkan.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [2,  13,  33,  44,  61,  109,  126,  125,  118,  114,  92,  76,  41,  36,  9,  1]

Gambar frekuensi untuk setiap jumlah dari 3 sampai 18.


\>columnsplot(fs,lab=3:18):


Untuk mendapatkan pembanding teoretis, hitung banyaknya urutan yang
berjumlah k. Fungsi rekursif berikut memecah masalah menjadi jumlah k-j
pada n-1 dadu untuk setiap kemungkinan nilai j pada dadu terakhir. Satu
dadu mempunyai tepat satu cara jika k termasuk 1 sampai m.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0;
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Hitung banyak cara untuk lima dadu bersisi lima, lalu untuk kasus awal,
yaitu tiga dadu bersisi enam.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,  255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,  1]

Peluang setiap jumlah adalah banyaknya cara dibagi 6^3. Kalikan dengan
1.000 untuk memperoleh frekuensi harapan pada diagram.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


Jika n nilai normal baku saling bebas, simpangan baku rata-ratanya adalah
1/sqrt(n). Nilai teoretis untuk n=10 adalah sekitar 0,3162.


\>longformat; 1/sqrt(10)


    0.316227766017

Buat 10.000 sampel, masing-masing berisi 10 nilai. Bandingkan simpangan
baku rata-rata sampel antarsimulasi dengan nilai teoretis.


\>M=normal(10000,10); dev(mean(M)')


    0.312808356044

\>plot2d(mean(M)',\>distribution):


Pada simulasi ini, median sampel biasanya memiliki simpangan baku
antarsimulasi yang lebih besar daripada rata-rata sampel.


\>dev(median(M)')


    0.365189017877

Gerak Brown atau proses Wiener dapat didekati dengan menjumlahkan kenaikan
normal independen. Simulasikan 1.000 lintasan, masing-masing 1.000 langkah.
Bandingkan rata-rata dan simpangan baku antarlintasan dengan nilai teoretis
0 dan sqrt(t) yang ditandai merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:m)/m; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


# 08 | Menguji dugaan dengan data sampel

Tetapkan hipotesis nol H0, alternatif H1, dan taraf signifikansi sebelum
membandingkan hasil. Nilai p adalah peluang memperoleh statistik uji
setidaknya sama ekstrem dengan yang teramati jika H0 dan asumsi uji
berlaku. Untuk contoh ini gunakan alpha = 0,05 sebagai acuan keputusan.


Dari 600 lemparan dadu, uji apakah keenam sisi konsisten dengan peluang
yang sama. Frekuensi harapan setiap sisi adalah 100.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Opsi &gt;montecarlo menghitung nilai p dari simulasi di bawah H0. Opsi &gt;p
menandai argumen kedua sebagai peluang kategori. Nilai p simulasi berubah
ketika perintah dijalankan ulang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.529

Nilai p sekitar 0,50, sehingga data belum memberi bukti yang cukup untuk
menolak hipotesis peluang yang sama pada taraf 5%.


Selanjutnya bangkitkan 6.000 lemparan virtual. Fungsi count() membagi
bilangan acak seragam yang dikali 6 ke enam interval berlebar satu.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.471366391089

Gunakan uji t satu sampel untuk menguji H0 bahwa rata-rata populasi sama
dengan 200. Simulasikan 100 pengamatan normal di sekitar 200.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.226642848601

Fungsi ttest() menerima rata-rata sampel, simpangan baku sampel, banyak
pengamatan, dan rata-rata menurut H0.


Gunakan tcomparedata() untuk membandingkan rata-rata dua sampel normal yang
independen. Tolak H0 kesamaan rata-rata jika nilai p &lt; 0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.122700802664

Geser rata-rata salah satu populasi sebesar 2. Ulangi dua simulasi dan
bandingkan seberapa sering keduanya menghasilkan nilai p &lt; 0,05.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    6.05989394731e-06

Simulasikan 100 rangkaian, masing-masing berisi 20 lemparan dadu. Catat
banyaknya sisi 1 pada setiap rangkaian. Nilai harapan teoretisnya 20/6,
sekitar 3,33 per rangkaian.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.39

Jika lemparan independen dengan peluang sisi 1 sebesar 1/6, jumlahnya
berdistribusi binomial. Lihat bentuk frekuensi dari hasil simulasi.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/", ...  
\>     title="Banyaknya sisi 1 dari 20 lemparan",xl="Jumlah sisi 1"):

\>t=count(R,21);


Hitung frekuensi harapan untuk tiap nilai binomial dari 0 sampai 20.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Gabungkan nilai 0-1 dan 6-20. Dengan pembagian ini, setiap frekuensi
harapan melebihi 5, sesuai pedoman untuk pendekatan khi-kuadrat.


\>t1=sum(t[1:2])|t[3:6]|sum(t[7:21]); ...  
\>   b1=sum(b[1:2])|b[3:6]|sum(b[7:21]);

\>round(min(b1),4)


    10.184

Bandingkan frekuensi observasi dan harapan dengan chitest(). Nilai p
bergantung pada sampel yang dibangkitkan.


\>chitest(t1,b1)


Tabel berikut menunjukkan pilihan enam partai dari dua kelompok pemilih
dengan kode m dan f.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Uji independensi pilihan partai dan kelompok pemilih menggunakan
tabletest(). Nilai p yang tinggi menunjukkan data ini belum memberi bukti
hubungan pada taraf 5%.


\>tabletest(A)


    0.990701632326

Hitung frekuensi harapan dari hasil kali total baris dan total kolom dibagi
total pengamatan, sesuai H0 independensi.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Koefisien kontingensi meringkas kekuatan asosiasi kategoris. Nilai sekitar
0,043 menunjukkan asosiasi yang kecil pada tabel yang diamati.


\>contingency(A)


    0.0427225484717

## ANOVA, uji median, dan uji peringkat

ANOVA satu arah membandingkan rata-rata tiga kelompok atau lebih. Statistik
F membandingkan variasi antarkelompok dengan variasi di dalam kelompok.
Untuk ANOVA klasik, asumsikan sampel independen, galat mendekati normal,
dan ragam kelompok sebanding. Di EMT gunakan varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Nilai p sekitar 0,0138 memberi bukti bahwa setidaknya satu rata-rata
berbeda pada taraf 5%. Perbandingan lanjutan diperlukan untuk
mengidentifikasi pasangan kelompok yang berbeda.


Uji median memakai median gabungan untuk membandingkan proporsi pengamatan
dari tiap kelompok yang berada pada kedua sisinya.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji peringkat membandingkan urutan nilai antarkelompok. Penggunaan lebih
banyak informasi peringkat dapat meningkatkan kepekaan.


\>ranktest(a,b)


    0.00199969612469

Kedua distribusi seragam berikut memiliki rata-rata 0,5 dan lebar selang
yang berbeda. Uji peringkat mempertimbangkan susunan nilai dari kedua
sampel.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.153721132329

Dua vektor berikut memuat respons untuk dua perlakuan. Unsur dengan indeks
yang sama harus berasal dari orang atau unit yang sama.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda satu sisi menghitung apakah perlakuan a cenderung memberi respons
lebih tinggi daripada b, dengan membandingkan arah selisih.


\>signtest(a,b)


    0.0546875

Nilai p uji tanda sekitar 0,0547, sehingga H0 belum ditolak pada taraf 5%.
Uji Wilcoxon bertanda juga memperhitungkan urutan besar selisih absolut.
Untuk menafsirkan uji Wilcoxon sebagai uji pergeseran lokasi, distribusi
selisih pasangan diasumsikan simetris. Di EMT, wilcoxon(a,b) pada contoh
ini juga satu sisi. Nilai p sekitar 0,0297 memberi bukti pergeseran ke arah
a yang lebih tinggi jika asumsi uji Wilcoxon terpenuhi.


\>wilcoxon(a,b)


    0.0296680599405

Ulangi uji pada pasangan acak, dengan pergeseran lokasi sebesar 1 pada
contoh pertama dan tanpa pergeseran pada contoh kedua.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.000445901348481

\>wilcoxon(normal(1,20),normal(1,20))


    0.814869364774

## Jarak antarkejadian pada bilangan acak

Bangkitkan 1.000.000 bilangan seragam pada [0,1]. Jadikan nilai kurang dari
0,05 sebagai penanda sukses dan pelajari jarak antarsukses.


\>n:=1000000; r:=random(1,n);


Fungsi nonzeros() mengambil indeks yang memenuhi syarat. Fungsi
differences() mengambil selisih antara dua indeks berurutan.


\>a:=0.05; d:=differences(nonzeros(r<a));


Jarak antarsukses mempunyai peluang geometrik a*(1-a)^(x-1). Kurva merah
merupakan pendekatan frekuensi berdasarkan sekitar n*a jarak yang teramati.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


Bebaskan variabel penyimpan simulasi agar memori dapat dipakai kembali.


\>remvalue n,r,a,d,m;


# 09 | Vektor, indeks, dan pengelompokan di EMT

Bagian ini membahas vektor, indeks, pengelompokan, tabel dan koleksi untuk
pembaca yang sudah mengenal R. EMT menyediakan fungsi numerik, grafik dan
aljabar komputer. Contoh berikut menunjukkan cara menyesuaikan beberapa
operasi R ke bahasa matriks EMT.
Contoh perbandingan ini berfokus pada sintaks yang dipakai di notebook.


## Vektor, deret dan operator dasar

Operator : membentuk deret dengan format awal:langkah:akhir jika langkah
diberikan. Prioritas operator ini rendah, sehingga gunakan tanda kurung
bila menyisipkannya ke dalam ekspresi yang lebih panjang.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,  7,  7.5,  8,  8.5,  9]

Jadikan beberapa nilai atau vektor sebagai satu vektor baris memakai kurung
siku. Contoh diadaptasi dari panduan An Introduction to R.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Fungsi seq() di R dapat ditiru menggunakan deret dengan langkah di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Pengulangan vektor seperti rep() di R dapat dibuat melalui dup() dan
flatten() di EMT.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Gunakan = atau := untuk menetapkan nilai. Operator -&gt; melakukan konversi
satuan.


\>125km -\> " miles"


    77.6713990297 miles

Ekspresi a&lt;-4 di EMT dibaca sebagai perbandingan a &lt; -4. Nilai 0
menunjukkan hasil salah untuk a=2.


\>a=2; a<-4


    0

Di R, tanda &lt;- lazim digunakan untuk penugasan. Di EMT, ekspresi logika
menghasilkan 0 untuk salah dan 1 untuk benar. Hasil tersebut dapat dipakai
sebagai bilangan dalam operasi aritmetika.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

Perintah errors off dapat membuat operasi numerik tak terdefinisi
mengembalikan NAN. Setelah demonstrasi, aktifkan kembali errors on.


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

EMT mendukung teks biasa dan bentuk u"..." untuk teks Unicode. Bentuk ini
dapat memuat entitas HTML, misalnya tanda hak cipta. Tampilan karakter
bergantung pada pengodean dan jenis huruf.


\>u"&#169; Ren&#233; Grothmann"


Fungsi chartoutf() membentuk karakter dari kode Unicode. Tampilan karakter
bergantung pada jenis huruf yang tersedia.


\>chartoutf([480])


Operator + menggabungkan teks. Nilai bilangan yang digabungkan diubah ke
teks sesuai format angka yang sedang aktif.


\>"pi = "+pi


    pi = 3.14159265359

## Indeks vektor dan seleksi

Posisi pertama memakai indeks 1. Indeks negatif di EMT dihitung dari akhir
vektor. Contohnya, x[-2] mengambil unsur kedua dari kanan.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Untuk membuang posisi tertentu seperti pengindeksan negatif di R, pakai
drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Untuk memilih nilai berdasarkan kondisi, ubah vektor logika menjadi vektor
indeks memakai nonzeros().


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Vektor indeks boleh memuat posisi yang berulang.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Akses unsur berdasarkan nama dapat ditiru dengan dua vektor. Satu vektor
berisi nilai dan vektor lain berisi label yang sejajar. Fungsi indexof()
mencari posisi label yang diminta.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["pertama","kedua","ketiga","keempat"]; sel(x,["pertama","ketiga"],s)


    [10.4,  3.1]

## Tipe data dan konversi

Vektor numerik EMT berukuran tetap saat dibuat. Penggabungan vektor dapat
memperbesar ukurannya, dengan biaya penyalinan setiap kali suatu unsur
ditambahkan.


\>v=[]; for i=1 to 10000; v=v|i; end;


Cara yang lebih efisien adalah mengalokasikan vektor dengan panjang yang
dibutuhkan memakai zeros(), lalu mengisi elemennya.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Gunakan complex() untuk mengubah tipe bilangan riil menjadi kompleks.


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Penggabungan bilangan skalar dengan teks mengikuti format yang aktif.
Fungsi print() dan frac() memberi kendali atas cara penulisan. Fungsi
berikut menerapkan format yang sama ke setiap unsur vektor.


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

Fungsi convertmxm() membentuk representasi ekspresi yang dapat diteruskan
ke Maxima, termasuk untuk vektor.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Fungsi tex() menghasilkan kode LaTeX untuk ekspresi simbolik.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right]

## Faktor dan ringkasan menurut kelompok

Dalam panduan An Introduction to R, contoh faktor menggunakan kode negara
bagian dan teritori Australia untuk 30 pengamatan.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Vektor berikut menyimpan nilai pendapatan sesuai urutan kode wilayah.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Hitung rata-rata pendapatan per kode wilayah. Mula-mula ambil dan urutkan
daftar wilayah yang unik, lalu petakan setiap kode asli ke indeks di daftar
tersebut. Ini meniru langkah pengodean faktor dalam R.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,  8,  7,  4,  2,  2,  8,
    5,  1,  2,  7,  7,  1]

Fungsi berikut mengambil data untuk wilayah yang diminta dan menerapkan
fungsi ringkasan, misalnya mean().


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Daftar wilayah unik dicari kembali pada setiap pemanggilan. Untuk analisis
berulang, simpan daftar dan indeksnya sekali.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Argumen pertama dapat berisi beberapa wilayah pilihan sekaligus.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Tampilkan rata-rata dengan kode wilayah sebagai judul kolom. Fungsi
readtable() dan writetable() memungkinkan pertukaran tabel berlabel dengan
berkas lain.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Simpan data kategori, daftar kategori unik, dan indeks hasil pemetaan di
dalam satu koleksi agar dapat digunakan ulang.


\>function makef (t) ...


    ## Data kategori.
    ## Mengembalikan data asal, kategori unik, dan indeks kategori.
    ## Lihat fungsi tapply.
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Elemen ketiga koleksi berisi indeks kategori tiap pengamatan.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,  8,  7,  4,  2,  2,  8,
    5,  1,  2,  7,  7,  1]

Fungsi tapply() berikut meringkas nilai menurut kategori dan mengembalikan
koleksi berisi angka ringkasan serta judul kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Meringkas data berdasarkan kategori.
    ## tf adalah koleksi yang dihasilkan oleh makef().
    ## Lihat fungsi makef.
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
Kategori kosong diberi NAN. Vektor pengamatan dan kategori harus sejajar
dan sama panjang. Gunakan writetable() untuk menampilkan hasil koleksi
sebagai tabel berlabel.


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

## Matriks dan operasi pada larik

Larik numerik EMT berbentuk matriks dua dimensi. Vektor baris merupakan
matriks dengan satu baris. Fungsi redim() menyusun ulang unsur vektor
menjadi matriks. Di R, larik juga dapat memiliki lebih dari dua dimensi.


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5
            6         7         8         9        10
           11        12        13        14        15
           16        17        18        19        20

Ambil submatriks dengan menentukan rentang indeks baris atau kolom. Indeks
baris yang kosong berarti seluruh baris.


\>X[,2:3]


            2         3
            7         8
           12        13
           17        18

Untuk mengubah sejumlah sel berdasarkan pasangan indeks baris dan kolom,
gunakan perulangan pada pasangan tersebut.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Matriks dalam contoh ini diteruskan dengan referensi sehingga perubahan di
dalam fungsi terlihat pada matriks asal. Buat salinan terlebih dahulu saat
kedua versi dibutuhkan.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5
            6         0         8         9        10
            0        12        13        14        15
           16        17        18        19        20

Perkalian luar dilakukan dengan mengalikan vektor kolom dan vektor baris.
Hasilnya adalah semua kombinasi hasil kali unsur.


\>(1:5)\*(1:5)'


            1         2         3         4         5
            2         4         6         8        10
            3         6         9        12        15
            4         8        12        16        20
            5        10        15        20        25

Dalam panduan R, salah satu latihan meminta distribusi ab-cd, dengan a, b,
c, d dipilih secara independen dari 0 sampai 6. Susun seluruh hasil kali ab
dan cd dalam vektor, lalu gunakan pengurangan elemen dengan bentuk baris
dan kolom untuk menghitung semua selisih. Fungsi flatten() meratakan hasil
ke satu vektor.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


Hitung frekuensi nilai tepat dengan getmultiplicities() dan frekuensi
menurut interval dengan getfrequencies().


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Opsi distribution menampilkan gambaran sebaran secara langsung.


\>plot2d(q,distribution=11):


Fungsi histo() dapat menghitung frekuensi untuk batas kelas yang
ditentukan. Bagi frekuensi dengan jumlah pengamatan dan lebar kelas agar
luas batang keseluruhan sama dengan 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


## Daftar dan koleksi

Koleksi EMT dapat memuat elemen dari berbagai tipe, misalnya teks,
bilangan, dan vektor. Elemen koleksi diakses melalui indeks angka. Gunakan
tanda kurung kurawal ganda ketika membentuk koleksi.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Gunakan tanda kurung untuk mengakses unsur di dalam suatu elemen koleksi.
Contoh berikut mengambil unsur kedua dari vektor pada L[4].


\>(L[4])[2]


    1992

\>shortformat;


# 10 | Impor, pembersihan, dan ekspor data

## Masukan dan keluaran dasar

Fungsi writematrix() dan readmatrix() memindahkan data numerik
antara EMT dan berkas. Coba tulis vektor acak ke berkas teks, baca
kembali, lalu bandingkan statistiknya.


\>a=random(1,100); mean(a), dev(a),


    0.55269
    0.29344

Berkas latihan ditulis ke folder kerja notebook. Gunakan folder yang dapat
ditulisi agar perintah ekspor dapat dijalankan.


\>filename="Tugas8V2\_vektor.dat";


Transpos a' mengubah vektor baris menjadi kolom. Saat disimpan, setiap
nilai berada pada baris tersendiri.


\>writematrix(a',filename);


Gunakan readmatrix() untuk membaca data, lalu transpos kembali.


\>a=readmatrix(filename)';


Hapus berkas sementara setelah selesai membacanya.


\>fileremove(filename);

\>mean(a), dev(a),


    0.55269
    0.29344

Pilih tanda pemisah dan desimal sesuai format program tujuan. Contoh
berikut memakai pemisah titik koma dan opsi &gt;comma untuk memakai desimal
koma, sesuai pengaturan yang lazim pada lembar kerja di Indonesia.


\>filename="Tugas8V2\_desimal\_koma.csv"; ...  
\>   writematrix(random(5,3),file=filename,\>comma,separator=";");


Lihat tiga baris hasil untuk memeriksa format, lalu hapus berkas yang baru
dibuat.


\>printfile(filename,3); fileremove(filename);


Dua deret token berikut dijadikan contoh tabulasi sederhana.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Tetapkan daftar token yang akan dihitung.


\>tok:=["f","m"]


    f
    m

Hitung kemunculan setiap token di tiap deret dan gabungkan frekuensi
menjadi matriks dua baris.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Gunakan token sebagai judul kolom tabel.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Tulis tabel angka dengan judul A, B, dan C ke berkas baru.


\>file="Tugas8V2\_tabel.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Periksa isi berkas hasil ekspor.


\>printfile(file)


    A,B,C
    0.870270022178512,0.02481087162574944,0.466040156601655
    0.3026325231063014,0.6220889584522515,0.9367082489748491
    0.7466896392724567,0.7368844620115959,0.3419781863075429
    

Perintah readtable() dengan &gt;list menghasilkan koleksi berisi matriks data
dan informasi label.


\>L=readtable(file,\>list);


Koleksi tersebut dapat ditampilkan memakai writetable().


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.87027   0.02481   0.46604
       0.30263   0.62209   0.93671
       0.74669   0.73688   0.34198

Elemen pertama koleksi adalah matriks. Fungsi mean() pada matriks
menghitung rata-rata per baris. Untuk rata-rata tiap variabel, transpos
matriks agar variabel berada pada baris.


\>mean(L[1])


      0.45371
      0.62048
      0.60852

## Berkas CSV

Buat matriks acak 3 x 3 dan tulis ke CSV di folder kerja.


\>file="Tugas8V2\_matriks.csv"; ...  
\>   M=random(3,3); writematrix(M,file);


Tampilkan isi berkas untuk memeriksa tanda pemisahnya.


\>printfile(file)


    0.8644485191805866,0.823403481389068,0.790241662026635
    0.5906186300341895,0.1676904904906134,0.6263113968244143
    0.2579517401409792,0.8455384857350826,0.721718522415531
    

CSV berdesimal titik dapat diimpor ke Excel dengan pengaturan pemisah yang
sesuai. Pada EMT, tanda titik merupakan desimal bawaan. Berkas numerik
seperti ini dibaca dengan readmatrix().


\>readmatrix(file)


      0.86445    0.8234   0.79024
      0.59062   0.16769   0.62631
      0.25795   0.84554   0.72172

Mode "w" membuka berkas untuk ditulis. Tanpa mode tambahan, open()
membukanya untuk dibaca. Satu berkas dapat memuat beberapa matriks.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Baris kosong memisahkan matriks. Setelah satu kali open(), panggil
readmatrix() untuk setiap matriks secara berurutan. Bandingkan matriks
pertama dengan transpos dari matriks kedua.


\>open(file); A=readmatrix(); B=readmatrix(); close(); A==B',


            1         1         1
            1         1         1
            1         1         1

Pada Excel atau aplikasi lembar kerja lainnya, pilih format CSV saat
menyimpan tabel data. Periksa pemisah dan tanda desimal yang dihasilkan
sebelum membacanya di EMT.


Berkas excel-data.csv menunjukkan format dengan desimal koma.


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

Pada file ini, pemisah kolom adalah titik koma dan tanda desimal adalah
koma. Opsi &gt;comma membuat readmatrix() membaca koma sebagai tanda desimal.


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

Plot kedua kolom nilai terhadap kolom pertama. Warna hijau dan merah
membedakan kedua deret.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]', ...  
\>     title="Dua deret dari excel-data.csv",xl="Kolom 1",yl="Nilai"):


Periksa perubahan relatif setiap deret terhadap nilainya pada baris
awal. Baris terakhir mempunyai nilai kolom pertama 10.


\>excelAkhir=rows(M);

\>round(100\*(M[excelAkhir,2:3]/M[1,2:3]-1),4)


    [64.8721,  101.3753]

Dari baris awal ke akhir, deret kolom kedua bertambah 64,87% dan
deret kolom ketiga bertambah 101,38% terhadap nilai awal masing-masing.
Berkas juga dapat dibaca baris demi baris. Fungsi getvectorline() membaca
angka dari satu baris. Tanda desimal bawaannya titik. Fungsi
setdecimaldot(",") dapat dipakai jika formatnya desimal koma. Contoh
berikut membaca matriks pertama dari berkas CSV hasil ekspor dan menutup
berkas sebelum mengembalikan matriks. Pembacaan berhenti saat menjumpai
baris kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    close();
    return M;
    endfunction
</pre>
\>myload(file)


      0.86445    0.8234   0.79024
      0.59062   0.16769   0.62631
      0.25795   0.84554   0.72172

Sebagai pilihan lain, getvector() membaca deret angka. Gunakan sembilan
angka awal untuk membentuk kembali matriks 3 x 3.


\>open(file); v=getvector(9); close(); redim(v,3,3)


      0.86445    0.8234   0.79024
      0.59062   0.16769   0.62631
      0.25795   0.84554   0.72172

Vektor panjang dapat ditulis satu angka per baris. Setelah dibaca kembali,
rata-ratanya sama sampai batas presisi berkas.


\>v=random(1000); mean(v)


    0.51267

\>writematrix(v',"Tugas8V2\_deret\_acak.csv"); ...  
\>   mean(readmatrix("Tugas8V2\_deret\_acak.csv")')


    0.51267

## Tabel dengan judul kolom

Tulis matriks bersama tiga judul kolom dengan writetable(). Hasilnya berupa
tabel teks yang dipisahkan koma.


\>file="Tugas8V2\_tabel\_berlabel.tab"; M=random(3,3); ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["Satu","Dua","Tiga"]); ...  
\>   close(); ...  
\>   printfile(file)


    Satu,Dua,Tiga
          0.91,      0.19,      0.01
           0.9,      0.05,      0.94
          0.16,      0.81,      0.37

Berkas tersebut dapat diimpor ke aplikasi lembar kerja. Di EMT, readtable()
mengambil matriks dan judul kolomnya.


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


          Satu       Dua      Tiga
          0.91      0.19      0.01
           0.9      0.05      0.94
          0.16      0.81      0.37

## Membaca berkas asli test.dat, test.csv, dan test.e

Baik berkas asli maupun hasil ekspor dapat dibaca kembali. Tampilkan
tabel asli test.dat dan hitung rata-rata setiap kolom. File asli
test.csv berisi satu deret tanpa judul. Skrip test.e menetapkan M.


\>ujiTabel=readtable("test.dat",\>list); writetable(ujiTabel,wc=12,dc=5)


               A           B           C
         0.87027     0.02481     0.46604
         0.30263     0.62209     0.93671
         0.74669     0.73688     0.34198

\>round(mean(ujiTabel[1]'),6)


    [0.639864,  0.461261,  0.581576]

\>ujiVektor=readmatrix("test.csv")';

\>[cols(ujiVektor),round(mean(ujiVektor),6),round(dev(ujiVektor),6)]


    [1000,  0.512668,  0.291329]

\>load("test.e"); ujiSkrip=M; [cols(ujiSkrip),round(mean(ujiSkrip),6)]


    [5,  0.699824]

## Bingkai data dan selisih skor dalam sample.csv

Pertanyaan. Pada 200 pengamatan, bagaimana skor menulis dibandingkan
dengan skor membaca untuk orang yang sama?


Simpan matriks dan judul kolom dalam satu koleksi. Elemen pertama
menyimpan data numerik dan elemen kedua menyimpan judul kolom.
Tampilkan enam baris pertama sebagai contoh format bingkai data.


\>skorFrame=readtable("sample.csv",\>clabs,\>list,separator=",");

\>skorData=skorFrame[1]; size(skorData)


    [200,  6]

\>writetable(skorData[1:6],labc=skorFrame[2],wc=11,dc=0)


         female       read      write       math        hon femalexmath
              0         57         52         41          0           0
              1         68         59         53          0          53
              0         44         33         54          0           0
              0         63         44         47          0           0
              0         47         52         57          0           0
              0         44         52         51          0           0

Kurangkan kolom read dari write untuk setiap baris. Frekuensi
menurut tanda menunjukkan berapa pengamatan dengan skor menulis
lebih rendah, sama, atau lebih tinggi daripada skor membaca.


\>skorD=(skorData[,3]-skorData[,2])';

\>skorF=[sum(skorD<0),sum(skorD==0),sum(skorD\>0)];

\>writetable([mean(skorD),median(skorD),dev(skorD)], ...  
\>     labc=["Rata-rata","Median","S. baku"],wc=12,dc=3)


       Rata-rata      Median     S. baku
           0.545           0       8.887

\>writetable(skorF,labc=["Write < read","Sama","Write \> read"],wc=14,dc=0)


      Write &lt; read          Sama  Write &gt; read
                88            15            97

\>columnsplot(skorF,lab=["Menulis lebih rendah","Sama","Menulis lebih tinggi"], ...  
\>     color=blue):


Median selisih adalah nol dan rata-ratanya 0,545 poin. Sebanyak
97 pengamatan memiliki skor menulis lebih tinggi, 88 lebih rendah,
dan 15 sama. Simpangan baku 8,887 poin menunjukkan bahwa selisih
individual bervariasi meski pusat selisih dekat nol.


## Perubahan harga penutupan mingguan dalam GOOG.csv

Pertanyaan. Seberapa bervariasi perubahan harga dari satu pengamatan
mingguan ke pengamatan berikutnya dalam periode data lampiran?


Gunakan kolom Date dan Close. Parameter date=1 membaca tanggal
sebagai nomor hari. NA="null" menandai isian kosong sebagai NAN.
Fungsi tablecol() memakai hanya baris dengan tanggal dan harga
yang tersedia. Periksa dahulu bahwa jarak antartanggal adalah 7 hari.


\>hargaTabel=readtable("GOOG.csv",\>clabs,separator=",",NA="null",date=1);

\>hargaKolom=tablecol(hargaTabel,[1,5]);

\>hargaHari=hargaKolom[1]; hargaTutup=hargaKolom[2]; nHarga=cols(hargaTutup);

\>[rows(hargaTabel),nHarga], unique(differences(hargaHari)),


    [54,  53]
    7

Perubahan untuk minggu t adalah 100 kali selisih harga penutupan
dibagi penutupan minggu sebelumnya. Setiap nilai diberi posisi
tanggal pengamatan yang lebih akhir pada pasangan tersebut.


\>hargaPerubahan=100\*differences(hargaTutup)/hargaTutup[1:(nHarga-1)];

\>hargaAkhirHari=hargaHari[2:nHarga]; hargaMinggu=(hargaAkhirHari-hargaHari[1])/7;

\>hargaStat=[cols(hargaPerubahan),mean(hargaPerubahan),median(hargaPerubahan), ...  
\>     dev(hargaPerubahan),min(hargaPerubahan),max(hargaPerubahan)];

\>writetable(hargaStat,labc=["n","Rata-rata","Median","S. baku","Min","Maks"], ...  
\>     wc=12,dc=3)


               n   Rata-rata      Median     S. baku         Min        Maks
              52        0.51       0.703       4.035     -12.085      10.344

\>{hargaUrut,hargaUrutInd}=sort(hargaPerubahan);

\>printdate(date(hargaAkhirHari[hargaUrutInd[1]]),<time), ...  
\>   printdate(date(hargaAkhirHari[hargaUrutInd[-1]]),<time),


    2020-03-16
    2020-04-06

\>plot2d(hargaMinggu,hargaPerubahan,color=blue,thickness=2, ...  
\>     title="Perubahan harga mingguan GOOG",xl="Minggu sejak 4 November 2019", ...  
\>     yl="Perubahan penutupan (%)");

\>plot2d([min(hargaMinggu),max(hargaMinggu)],[0,0],color=red,style="--",\>add):


Sebanyak 53 harga yang terbaca membentuk 52 perubahan mingguan.
Perubahan terendah, -12,085%, tercatat pada 16 Maret 2020 dan
tertinggi, 10,344%, pada 6 April 2020. Rata-rata perubahan mingguan
pada periode lampiran adalah 0,510% dengan simpangan baku 4,035
poin persen.


## Memilah isi satu baris

Data teks campuran bisa diproses per baris. Contoh berikut memuat tanggal,
kode hari, dan bilangan dengan pemisah ribuan.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pisahkan ketiga isian menjadi token berdasarkan koma.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Ubah tanggal ke nomor hari internal EMT, cari indeks hari dalam pekan, lalu
hapus tanda petik pemisah ribuan sebelum mengubah isian terakhir ke
bilangan.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Ekspresi reguler dapat mengambil bagian tertentu dari satu baris. Contoh
ini memakai potongan HTML berisi nilai tabel.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\></tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;/tr&gt;

Pola mencari teks di antara karakter &gt; dan &lt;. Dua pasang tanda kurung
menangkap isi dua sel. Pengulangan .+? melewati markup di antaranya dengan
pencocokan terpendek yang memungkinkan.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasil strxfind() meliputi posisi, teks yang cocok, dan vektor isi subpola
yang tertangkap.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Fungsi berikut mengekstrak teks di dalam setiap pasangan tag &lt;td&gt; dan
&lt;/td&gt;, termasuk isi yang bukan bilangan.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s)-1;
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>bukan angka</td\>")


    1145.45
    5.6
    -4.5
    bukan angka

## Membaca data diameter roda gigi dari Internet

Pertanyaan. Bagaimana perbedaan pusat dan sebaran diameter pada
sepuluh lot pengamatan NIST? Setiap lot memuat sepuluh ukuran.


urlopen() membuka berkas teks daring. urlgetline() membaca satu
baris, urleof() mendeteksi akhir, dan urlclose() menutup koneksi.
Pola pencarian hanya mengambil baris dengan dua angka desimal,
yaitu diameter dan nomor lot. Baris awal yang berisi judul dilewati.
Sumber data mentah dan contoh perbandingan satu faktor tersedia di
  <a href="https://www.itl.nist.gov/div898/handbook/datasets/GEAR.DAT">https://www.itl.nist.gov/div898/handbook/datasets/GEAR.DAT</a>
  <a href="https://www.itl.nist.gov/div898/handbook/eda/section3/eda354.htm">https://www.itl.nist.gov/div898/handbook/eda/section3/eda354.htm</a>


\>function bacaGirWeb () ...


      urlopen("https://www.itl.nist.gov/div898/handbook/datasets/GEAR.DAT");
      data=[]; pola="^ *([0-9]+[.][0-9]{3}) +([0-9]+[.]000) *$";
      repeat
        until urleof();
        {pos,cocok,nilai}=strxfind(urlgetline(),pola);
        if pos>0 then data=data_[nilai[1](),nilai[2]()]; endif;
      end;
      urlclose();
      if rows(data)<>100 then error("Diperlukan 100 pengamatan diameter."); endif;
      G=zeros(10,10); lotData=data[,2]';
      for lot=1 to 10;
        i=nonzeros(lotData==lot);
        if cols(i)<>10 then error("Setiap lot harus berisi 10 ukuran."); endif;
        G[lot,]=data[i,1]';
      end;
      return G;
    endfunction
</pre>
Mode 1 mencoba membaca langsung dari Internet. Mode 0 memakai
salinan luring yang berisi angka yang sama dari sumber NIST. Salinan
juga dipakai apabila pembacaan daring gagal atau tidak lengkap.


\>girDaring=1;

\>girSalinan=[ ...  
\>     1.006,0.996,0.998,1.000,0.992,0.993,1.002,0.999,0.994,1.000; ...  
\>     0.998,1.006,1.000,1.002,0.997,0.998,0.996,1.000,1.006,0.988; ...  
\>     0.991,0.987,0.997,0.999,0.995,0.994,1.000,0.999,0.996,0.996; ...  
\>     1.005,1.002,0.994,1.000,0.995,0.994,0.998,0.996,1.002,0.996; ...  
\>     0.998,0.998,0.982,0.990,1.002,0.984,0.996,0.993,0.980,0.996; ...  
\>     1.009,1.013,1.009,0.997,0.988,1.002,0.995,0.998,0.981,0.996; ...  
\>     0.990,1.004,0.996,1.001,0.998,1.000,1.018,1.010,0.996,1.002; ...  
\>     0.998,1.000,1.006,1.000,1.002,0.996,0.998,0.996,1.002,1.006; ...  
\>     1.002,0.998,0.996,0.995,0.996,1.004,1.004,0.998,0.999,0.991; ...  
\>     0.991,0.995,0.984,0.994,0.997,0.997,0.991,0.998,1.004,0.997];

\>function sumberGir (daring,cadangan) ...  
\>  
<pre class="udf">      if daring==0 then return {cadangan,"Salinan NIST (luring)"}; endif;
      {kode,G}=errorlevel("bacaGirWeb()");
      if kode==0 then return {G,"GEAR.DAT dari NIST (daring)"}; endif;
      errorlevel("urlclose()");
      return {cadangan,"Salinan NIST (pembacaan daring gagal)"};
    endfunction
</pre>
\>{gir,girSumber}=sumberGir(girDaring,girSalinan); girSumber,


Dalam matriks gir, baris adalah lot dan kolom adalah pengukuran.
Fungsi mean() dan dev() merangkum setiap baris.


\>girMean=mean(gir); girSD=dev(gir);

\>girRingkas=(1:10)'|girMean|girSD;

\>writetable(girRingkas,labc=["Lot","Rata-rata","S. baku"],wc=12,dc=6,\>fixed)


             Lot   Rata-rata     S. baku
               1    0.998000    0.004346
               2    0.999100    0.005216
               3    0.995400    0.003978
               4    0.998200    0.003853
               5    0.991900    0.007578
               6    0.998800    0.009886
               7    1.001500    0.007878
               8    1.000400    0.003627
               9    0.998300    0.004138
              10    0.994800    0.005329

\>boxplot(gir,["1","2","3","4","5","6","7","8","9","10"]):


Lot 5 memiliki rata-rata diameter paling kecil, sedangkan lot 7
paling besar. Lot 6 mempunyai simpangan baku terbesar pada data ini.


ANOVA satu arah membandingkan variasi antarrata-rata lot dengan
variasi di dalam lot. Di sini jumlah ukuran per lot sama sehingga
jumlah kuadrat antarlot dihitung dari jarak tiap rata-rata lot ke
rata-rata keseluruhan, dengan bobot jumlah pengamatan per lot.


\>girN=cols(gir); girK=rows(gir); girPusat=mean(girMean');

\>girAntar=girN\*sum((girMean'-girPusat)^2);

\>girDalam=(girN-1)\*sum((girSD')^2);

\>girDbA=girK-1; girDbD=girK\*(girN-1);

\>girF=(girAntar/girDbA)/(girDalam/girDbD); girP=fcdis(girF,girDbA,girDbD);

\>round([girF,girDbA,girDbD,girP],5)


    [2.29691,  9,  90,  0.02266]

Nilai F cocok dengan contoh NIST. Nilai p sekitar 0,0227. Pada
taraf 5%, ANOVA memberi bukti perbedaan rata-rata antarlot jika
pengukuran independen serta asumsi sebaran galat dan ragam sebanding
terpenuhi. Uji ini hanya menentukan apakah ada perbedaan rata-rata.


## Menyimpan dan memuat variabel EMT

Fungsi writevar() menulis nilai sebagai perintah definisi variabel EMT ke
notebook atau ke berkas skrip.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Buat skrip .e untuk mendefinisikan sebuah matriks acak 2 x 2.


\>file="Tugas8V2\_variabel.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.106576066957305, 0.3792882958611032;
    0.7685505432667192, 0.8279275951785248];

Perintah load() menjalankan definisi di skrip .e sehingga matriks M
tersedia sebagai variabel.


\>load(file); show M,


    M =
      0.10658   0.37929
      0.76855   0.82793

Jika nama pengganti tidak ditentukan, writevar() dapat memakai nama
variabel yang diberikan sebagai argumen.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.106576066957305, 0.3792882958611032;
    0.7685505432667192, 0.8279275951785248];
    inch$ = 0.0254;

Mode "a" menambah isi di akhir berkas. Contoh ini menyimpan M1 dan M2
sebagai dua definisi tambahan di dalam skrip.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 =
      0.87558   0.40272
     0.010018   0.99217
    M2 =
      0.66841
      0.91819
       0.3323

Gunakan fileremove() untuk menghapus skrip keluaran contoh.


\>fileremove(file);


Penulisan angka satu per baris juga dapat dipakai untuk mendefinisikan
vektor. Gunakan writeln() untuk menulis kurung pembuka, setiap nilai, dan
kurung penutup.


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.699685893708
    0.56495656726
    0.566012751828
    0.913964584324
    0.75449923013
    ];

\>load(file); M


    [0.69969,  0.56496,  0.56601,  0.91396,  0.7545]

# 11 | Tiga penerapan dari buku statistika

## Soal 1 | Peluang banyak tembakan masuk

Skenario diadaptasi dari Illowsky dan Dean, Introductory Statistics 2e,
OpenStax, bagian 4.3, latihan 4.15.
  <a href="https://openstax.org/books/introductory-statistics-2e/pages/4-3-binomial-distribution">https://openstax.org/books/introductory-statistics-2e/pages/4-3-binomial-distribution</a>


Masalah. Dalam model dengan peluang masuk 0,613 pada setiap tembakan,
tentukan rata-rata dan simpangan baku jumlah tembakan masuk dalam 80
percobaan. Cari peluang tepat 60 dan peluang lebih dari 50.


Teori. Jika ada n percobaan independen dengan peluang masuk p yang
tetap, jumlah keberhasilan X berdistribusi binomial. Peluang tepat k
adalah bin(n,k)*p^k*(1-p)^(n-k). Rata-rata adalah n*p dan simpangan
baku adalah sqrt(n*p*(1-p)). Peluang lebih dari 50 sama dengan
1 dikurangi peluang X &lt;= 50.


Penyelesaian. Gunakan bentuk massa peluang untuk tepat 60 dan
fungsi distribusi kumulatif bindis() untuk peluang ekor kanan.


\>tembakN=80; tembakP=0.613; tembakQ=1-tembakP;

\>tembakRata=tembakN\*tembakP; tembakSD=sqrt(tembakN\*tembakP\*tembakQ);

\>tembakTepat=bin(tembakN,60)\*tembakP^60\*tembakQ^(tembakN-60);

\>tembakEkor=1-bindis(50,tembakN,tembakP);

\>writetable([tembakRata,tembakSD,tembakTepat,tembakEkor], ...  
\>     labc=["Rata-rata","S. baku","P(X=60)","P(X\>50)"],wc=13,dc=6)


        Rata-rata      S. baku      P(X=60)      P(X&gt;50)
            49.04      4.35643      0.00355     0.371807

Periksa hasil dengan mengulang 2.000 kelompok tembakan. Dalam
tiap kelompok, random() menyediakan 80 bilangan seragam dan
perbandingan dengan p menentukan hasil berhasil atau gagal.


\>tembakUlang=2000;

\>tembakSim=sum(random(tembakUlang,tembakN)<tembakP)';

\>tembakTaksir=mean(tembakSim\>50);

\>writetable([tembakTaksir,tembakEkor,abs(tembakTaksir-tembakEkor)], ...  
\>     labc=["Simulasi","Teoretis","Selisih absolut"],wc=16,dc=5)


Visualisasikan massa peluang di sekitar pusat distribusi. Garis
biru menghubungkan peluang teoretis tiap k. Titik merah menunjukkan
proporsi hasil simulasi pada k yang sama.


\>tembakK=30:70;

\>tembakKurva=bin(tembakN,tembakK)\*tembakP^tembakK\*tembakQ^(tembakN-tembakK);

\>tembakFrek=getmultiplicities(tembakK,tembakSim)/tembakUlang;

\>plot2d(tembakK,tembakKurva,color=blue,thickness=2, ...  
\>     title="Jumlah tembakan masuk",xl="Jumlah masuk",yl="Peluang");

\>plot2d(tembakK,tembakFrek,color=red,\>points,style="o",\>add):


Interpretasi. Nilai harapan 49,04 masuk dari 80. Peluang tepat 60
sekitar 0,355% dan peluang melampaui 50 sekitar 37,18%. Sampel
simulasi memberi taksiran yang berfluktuasi di sekitar peluang
teoretis. Ulangi dari perintah tembakSim untuk melihat perubahannya.


## Soal 2 | Uji t berpasangan pada jarak tolak peluru

Data diambil dari Illowsky dan Dean, Introductory Statistics 2e,
OpenStax, bagian 10.4, Contoh 10.13, Tabel 10.19.
  <a href="https://openstax.org/books/introductory-statistics-2e/pages/10-4-matched-or-paired-samples">https://openstax.org/books/introductory-statistics-2e/pages/10-4-matched-or-paired-samples</a>


Masalah. Tujuh siswa memakai tangan dominan dan tangan lainnya
untuk menolak peluru. Apakah rata-rata jaraknya berbeda pada taraf
signifikansi 5%? Satuan jarak pada sumber adalah kaki.


Teori. Kedua jarak pada orang yang sama membentuk satu pasangan.
Definisikan d = jarak dengan tangan dominan dikurangi jarak dengan
tangan lainnya. Uji H0 bahwa rata-rata populasi d sama dengan nol
melawan H1 bahwa nilainya berbeda dari nol. Jika selisih antarsiswa
independen dan populasi selisih mendekati normal, statistik
t = mean(d)/(dev(d)/sqrt(n)) mengikuti distribusi t dengan n-1
derajat bebas di bawah H0.


Penyelesaian. Bentuk tujuh selisih, lalu hitung galat baku, t,
nilai p dua sisi, dan interval kepercayaan 95% bagi rata-rata d.


\>tolakDominan=[30,26,34,17,19,26,20];

\>tolakLain=[28,14,27,18,17,26,16];

\>tolakD=tolakDominan-tolakLain


    [2,  12,  7,  -1,  2,  0,  4]

\>tolakN=cols(tolakD); tolakDB=tolakN-1; tolakRata=mean(tolakD);

\>tolakS=dev(tolakD); tolakSE=tolakS/sqrt(tolakN);

\>tolakT=tolakRata/tolakSE; tolakP=2\*tdis(-abs(tolakT),tolakDB);

\>tolakIK=tolakRata+[-1,1]\*invtdis(0.975,tolakDB)\*tolakSE;

\>writetable([tolakRata,tolakS,tolakT,tolakDB,tolakP], ...  
\>     labc=["Rata-rata d","S. baku d","t","db","p dua sisi"],wc=13,dc=5)


       Rata-rata d    S. baku d            t           db   p dua sisi
           3.71429      4.49868      2.18444            6      0.07162

\>round(tolakIK,4)


    [-0.4463,  7.8749]

\>plot2d(1:tolakN,tolakD,\>points,style="o",color=blue, ...  
\>     title="Selisih jarak per siswa",xl="Nomor siswa",yl="Selisih (kaki)");

\>plot2d([1,tolakN],[0,0],color=red,style="--",\>add):


Interpretasi. Rata-rata pada sampel lebih besar untuk tangan
dominan, dengan selisih 3,71 kaki. Nilai p sekitar 0,0716 dan
interval kepercayaan mencakup nol. Pada taraf 5%, bukti sampel
belum cukup untuk menyimpulkan bahwa rata-rata jarak berbeda.


## Soal 3 | Uji independensi kategori relawan dan jam kegiatan

Data diambil dari Illowsky dan Dean, Introductory Statistics 2e,
OpenStax, bagian 11.3, Contoh 11.6, Tabel 11.15.
  <a href="https://openstax.org/books/introductory-statistics-2e/pages/11-3-test-of-independence">https://openstax.org/books/introductory-statistics-2e/pages/11-3-test-of-independence</a>


Masalah. Dari tabel pengamatan 839 relawan, periksa apakah kategori
relawan berkaitan dengan kelompok jam sukarela mingguan.


Teori. H0 menyatakan kategori relawan dan kelompok jam independen.
Di bawah H0, frekuensi harapan suatu sel adalah total baris dikali
total kolom dibagi banyaknya pengamatan. Statistik khi-kuadrat
menjumlahkan (observasi-harapan)^2/harapan. Derajat bebas adalah
(banyak baris-1)*(banyak kolom-1). Untuk contoh ini, setiap relawan
diasumsikan menyumbang satu catatan independen dan seluruh
frekuensi harapan berada di atas 5.


Penyelesaian. Bentuk tabel observasi dan tabel harapan. Residu
Pearson sel adalah (observasi-harapan)/sqrt(harapan). Jumlah
kuadrat residu tersebut menghasilkan statistik khi-kuadrat.


\>relO=[111,96,48;96,133,61;91,150,53];

\>relBaris=["Mahasiswa kolese komunitas","Mahasiswa program 4 tahun", ...  
\>     "Nonmahasiswa"];

\>relKolom=["1-3 jam","4-6 jam","7-9 jam"];

\>writetable(relO,labc=relKolom,labr=relBaris,wc=11,dc=0)


                                    1-3 jam    4-6 jam    7-9 jam
         Mahasiswa kolese komunitas      111         96         48
          Mahasiswa program 4 tahun       96        133         61
                       Nonmahasiswa       91        150         53

\>relE=expectedtable(relO);

\>writetable(relE,labc=relKolom,labr=relBaris,wc=11,dc=2,\>fixed)


                                    1-3 jam    4-6 jam    7-9 jam
         Mahasiswa kolese komunitas    90.57     115.19      49.24
          Mahasiswa program 4 tahun   103.00     131.00      56.00
                       Nonmahasiswa   104.42     132.81      56.77

\>relR=(relO-relE)/sqrt(relE); relX=sum(flatten(relR^2));

\>relDB=(rows(relO)-1)\*(cols(relO)-1); relP=chicdis(relX,relDB);

\>relV=sqrt(relX/(sum(flatten(relO))\*min([rows(relO)-1,cols(relO)-1])));

\>relHasil=[relX,relDB,relP,relV]; relJudul=["Khi-kuadrat","db","p","V Cramer"];

\>writetable(relHasil,labc=relJudul,wc=13,dc=5)


       Khi-kuadrat           db            p     V Cramer
          12.99092            4      0.01132      0.08799

\>writetable(relR,labc=relKolom,labr=relBaris,wc=11,dc=2)


                                    1-3 jam    4-6 jam    7-9 jam
         Mahasiswa kolese komunitas     2.15      -1.79      -0.18
          Mahasiswa program 4 tahun    -0.69       0.17       0.67
                       Nonmahasiswa    -1.31       1.49       -0.5

Interpretasi. Nilai p sekitar 0,0113 memberi bukti adanya hubungan
pada taraf 5%. V Cramer sekitar 0,088 menunjukkan asosiasi yang
kecil dalam sampel. Residu terbesar secara absolut ada pada
mahasiswa kolese komunitas dengan 1-3 jam. Frekuensinya 111,
dibandingkan harapan sekitar 90,57 di bawah H0.


## Menyimpan hasil uji ke CSV

Simpan statistik uji, derajat bebas, nilai p, dan V Cramer.
Toleransi pembulatan saat membaca kembali adalah 0,0000001.


\>relBerkas="Tugas8V2\_hasil\_independensi.csv";

\>writetable(relHasil,labc=relJudul,file=relBerkas,separator=",",dc=8,\>fixed);

\>relBaca=readtable(relBerkas,\>clabs,separator=",");

\>max(abs(relBaca-relHasil))<1e-7


    1

## Rujukan modul dan sintaks

EMT4Statistika.en dan EMT4Statistika.pdf, lampiran Tugas 8.
Panduan fungsi statistika Euler Math Toolbox.
  <a href="https://eumat.sourceforge.net/reference/statistics.html">https://eumat.sourceforge.net/reference/statistics.html</a>
Panduan format notebook serta keluaran grafik.
  <a href="https://eumat.sourceforge.net/documentation/formats.html">https://eumat.sourceforge.net/documentation/formats.html</a>


