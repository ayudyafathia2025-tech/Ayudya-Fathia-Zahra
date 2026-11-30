# EMT untuk Perhitungan Aljabar
Pada notebook ini Anda belajar menggunakan EMT untuk melakukan berbagai perhitungan
terkait dengan materi atau topik dalam Aljabar. Kegiatan yang harus Anda lakukan adalah
sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara meng-ENTER setiap
* perintah EMT yang ada (pindahkan kursor ke baris perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal Aljabar dari file
* PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik dengan format
* LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama

Menyederhanakan bentuk aljabar:


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


## Baris Perintah

Baris perintah Euler terdiri dari satu atau beberapa perintah Euler
yang diikuti oleh titik koma ";" atau koma ",". Titik koma berfungsi
untuk mencegah pencetakan hasil. Koma setelah perintah terakhir boleh
dihilangkan.


Baris perintah berikut hanya akan mencetak hasil dari ekspresi
tersebut, bukan penugasan (assignment) ataupun perintah format.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah-perintah harus dipisahkan dengan spasi. Baris perintah
berikut mencetak kedua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dieksekusi sesuai urutan saat pengguna menekan tombol
*return*. Dengan demikian, Anda akan mendapatkan nilai baru setiap
kali mengeksekusi baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "...", kedua baris tersebut akan
selalu dieksekusi secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga merupakan cara yang baik untuk membagi perintah yang panjang
ke dalam dua baris atau lebih. Anda dapat menekan Ctrl+Return untuk
membagi satu baris menjadi dua di posisi kursor saat ini, atau menekan
Ctrl+Back untuk menggabungkan kembali baris-baris tersebut.


Untuk melipat semua bagian yang terdiri dari beberapa baris, tekan
Ctrl+L. Setelah dilipat, baris-baris tersebut hanya akan terlihat jika
salah satunya sedang dalam fokus. Untuk melipat bagian tertentu yang
terdiri dari beberapa baris, awali baris pertamanya dengan "%+ ".


\>%+ x=4+5; ...  
\>    // This line will not be visible once the cursor is off the line


Baris yang diawali dengan %% akan sepenuhnya tidak terlihat.


    81

Euler mendukung penggunaan perulangan (loop) dalam baris perintah,
baik yang ditulis dalam satu baris maupun beberapa baris. Tentu saja,
dalam penulisan program, batasan ini tidak berlaku. Untuk informasi
lebih lanjut, silakan simak pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Tidak masalah untuk menggunakan format multi-baris. Pastikan baris
tersebut diakhiri dengan " ...".


\>x := 1.5; // comments go here before the ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisional juga bisa digunakan.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat Anda menjalankan sebuah perintah, kursor dapat berada di posisi
mana pun di baris perintah. Anda dapat kembali ke perintah sebelumnya
atau melompat ke perintah berikutnya menggunakan tombol panah. Atau,
Anda dapat mengklik bagian komentar di atas perintah tersebut untuk
berpindah ke perintah tersebut.


Saat Anda menggerakkan kursor di sepanjang baris, pasangan tanda
kurung siku atau tanda kurung bulat yang membuka dan menutup akan
disorot. Selain itu, perhatikan baris status. Setelah tanda kurung
siku pembuka fungsi sqrt(), baris status akan menampilkan teks bantuan
untuk fungsi tersebut. Jalankan perintah dengan tombol Return.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan mengenai perintah terakhir, buka jendela bantuan
dengan menekan tombol F1. Di sana, Anda dapat memasukkan teks yang
ingin dicari. Pada baris kosong, bantuan mengenai jendela bantuan itu
sendiri akan ditampilkan. Anda dapat menekan tombol Escape untuk
menghapus baris tersebut, atau untuk menutup jendela bantuan.


Anda dapat mengklik dua kali pada perintah mana pun untuk membuka
bantuan mengenai perintah tersebut. Cobalah mengklik dua kali perintah
`exp` di bawah ini pada baris perintah.


\>exp(log(2.5))


    2.5

Anda juga bisa menyalin dan menempel di Euler. Gunakan Ctrl-C dan
Ctrl-V untuk melakukannya. Untuk menandai teks, seret mouse atau tekan
tombol Shift bersama dengan tombol panah mana pun. Selain itu, Anda
juga bisa menyalin tanda kurung yang telah disorot.


## Sintaks Dasar

Euler mendukung fungsi-fungsi matematika umum. Seperti yang telah Anda
lihat di atas, fungsi trigonometri dapat digunakan dalam satuan radian
atau derajat. Untuk mengonversi ke derajat, tambahkan simbol derajat
(dengan tombol F7) ke nilai tersebut, atau gunakan fungsi rad(x).
Fungsi akar kuadrat disebut sqrt di Euler. Tentu saja, x^(1/2) juga
dapat digunakan.


Untuk menetapkan variabel, gunakan “=” atau “:=”. Demi kejelasan,
pengantar ini menggunakan bentuk yang terakhir. Spasi tidak
berpengaruh. Namun, spasi di antara perintah diharapkan ada.


Beberapa perintah dalam satu baris dipisahkan dengan “,” atau “;”.
Tanda titik koma menonaktifkan keluaran perintah. Di akhir baris
perintah, “,” dianggap ada jika “;” tidak ada.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan


Anda harus mengatur tanda kurung dengan benar dan menggunakan / untuk
pecahan. Perhatikan tanda kurung yang disorot sebagai panduan. Perlu
dicatat bahwa konstanta Euler e disebut E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi rumit seperti


Anda harus memasukkannya dalam bentuk baris.


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Letakkan tanda kurung dengan hati-hati pada sub-ekspresi yang perlu
dihitung terlebih dahulu. EMT akan membantu Anda dengan menyorot
ekspresi yang ditutup oleh tanda kurung penutup tersebut. Anda juga
harus memasukkan nama “pi” untuk huruf Yunani pi.


Hasil perhitungan ini adalah bilangan desimal. Secara default, hasil
tersebut ditampilkan dengan akurasi sekitar 12 digit. Pada baris
perintah berikut, kita juga akan mempelajari cara merujuk pada hasil
sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah primitif. Ekspresi
terdiri dari operator dan fungsi. Jika diperlukan, ekspresi tersebut
harus disertai tanda kurung untuk memastikan urutan eksekusi yang
benar. Jika ragu, sebaiknya gunakan tanda kurung. Perlu diperhatikan
bahwa EMT menampilkan tanda kurung pembuka dan penutup saat mengedit
baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik Euler meliputi


 + operator penjumlahan unari  
 - operator pengurangan unari  
 *, /  
 . perkalian matriks  
 a^b pangkat untuk a positif atau b bilangan bulat (a**b juga bisa  

digunakan)


 n! operator faktorial


dan masih banyak lagi.


Berikut adalah beberapa fungsi yang mungkin Anda perlukan. Masih ada
banyak lagi.


 sin,cos,tan,atan,asin,acos,rad,deg  
 log,exp,log10,sqrt,logbase  
 bin,logbin,logfac,mod,floor,ceil,round,abs,sign  
 conj,re,im,arg,conj,real,complex  
 beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle  
 bitand,bitor,bitxor,bitnot  

Beberapa perintah memiliki alias, misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan untuk menggunakan tanda kurung (kurung bulat) setiap kali ada
keraguan mengenai urutan eksekusi! Ekspresi berikut ini tidak sama
dengan (2^3)^4, yang merupakan pengaturan default untuk 2^3^4 di EMT
(beberapa sistem numerik mengolahnya sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real

Tipe data utama dalam Euler adalah bilangan real. Bilangan real
direpresentasikan dalam format IEEE dengan akurasi sekitar 16 digit
desimal.


\>longest 1/3


         0.3333333333333333 

Representasi ganda internal tersebut memakan ruang sebesar 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## Teks (String)

Sebuah string di Euler didefinisikan dengan “...”.


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan menggunakan | atau +. Cara ini juga berlaku
untuk angka, yang dalam hal ini akan diubah menjadi string.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengubah bilangan menjadi string. Fungsi ini dapat
menerima jumlah digit dan jumlah tempat desimal (0 untuk keluaran
padat), serta—secara ideal—satuan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Ada string khusus bernama `none`, yang tidak ditampilkan. String ini
dikembalikan oleh beberapa fungsi, ketika hasilnya tidak penting.
(String ini dikembalikan secara otomatis, jika fungsi tersebut tidak
memiliki pernyataan `return`.)


\>none


Untuk mengubah string menjadi bilangan, cukup evaluasi string
tersebut. Cara ini juga berlaku untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dilambangkan dengan [none]. Vektor string dapat
digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat berisi karakter Unicode. Secara internal, string-string
ini menggunakan kode UTF-8. Untuk membuat string semacam itu, gunakan
u“...” dan salah satu entitas HTML.


String Unicode dapat digabungkan seperti halnya string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

I


Dalam komentar, entitas seperti Î±, Î², dan sebagainya juga dapat digunakan. Hal ini
dapat menjadi alternatif cepat untuk LaTeX. (Penjelasan komentar lebih lanjut ada di bawah.)


Terdapat beberapa fungsi untuk membuat atau menganalisis string
Unicode. Fungsi strtochar() akan mengenali string Unicode dan
menerjemahkannya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya adalah vektor bilangan Unicode. Fungsi kebalikannya adalah
chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat mengubah string yang berisi entitas dalam sebuah
variabel menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Kita juga bisa menggunakan entitas numerik.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean

Nilai Boolean direpresentasikan dengan 1=benar atau 0=salah di Euler.
String dapat dibandingkan, sama seperti bilangan.


\>2<1, "apel"<"banana"


    0
    1

“dan” adalah operator “&amp;&amp;” dan “atau” adalah operator “||”, seperti
dalam bahasa pemrograman C. (Kata “dan” serta ‘atau’ hanya dapat
digunakan dalam kondisi pernyataan “if”.)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengambil elemen-elemen
tertentu dari sebuah vektor. Dalam contoh ini, kita menggunakan
kondisi isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran

Format keluaran default EMT menampilkan 12 digit. Untuk memastikan
kita melihat format default tersebut, kita mengatur ulang formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan ganda
dengan sekitar 16 digit desimal. Untuk melihat jumlah digit secara
lengkap, gunakan perintah “longestformat”, atau gunakan operator
“longest” untuk menampilkan hasil dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut ini adalah representasi heksadesimal internal dari sebuah
bilangan tipe double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen menggunakan perintah
format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Format bawaan adalah format(12).


\>format(12); 1/3


    0.333333333333

Fungsi seperti “shortestformat”, ‘shortformat’, dan “longformat”
bekerja pada vektor dengan cara berikut ini.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format bawaan untuk nilai skalar adalah format(12), tetapi dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format nilai skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut adalah daftar format keluaran yang paling
penting.


shortestformat shortformat longformat, longestformat


format(length,digits) goodformat(length)


fracformat(length)


defformat


Akurasi internal EMT sekitar 16 tempat desimal, sesuai dengan standar
IEEE. Angka-angka disimpan dalam format internal ini.


Namun, format keluaran EMT dapat diatur secara fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Format bawaan adalah defformat().


\>defformat; // default


Ada operator pendek yang hanya menampilkan satu nilai. Operator
“longest” akan menampilkan semua digit yang sah dari sebuah bilangan.


\>longest pi^2/2


          4.934802200544679 

Ada juga operator singkat untuk menampilkan hasil dalam format
pecahan. Kita sudah menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan metode biner untuk menyimpan angka,
nilai 0,1 tidak akan direpresentasikan secara tepat. Kesalahan
tersebut sedikit demi sedikit bertambah, seperti yang dapat Anda lihat
pada perhitungan berikut ini.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun, dengan format default “longformat”, Anda tidak akan
menyadarinya. Demi kemudahan, angka yang sangat kecil akan ditampilkan
sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi

String atau nama dapat digunakan untuk menyimpan ekspresi matematika yang kemudian dapat dievaluasi
oleh EMT. Untuk itu, gunakan tanda kurung setelah ekspresi. Jika Anda ingin menggunakan string
sebagai ekspresi, sebaiknya beri nama "fx", "fxy", dan sebagainya. Ekspresi memiliki
prioritas lebih tinggi daripada fungsi.


Variabel global dapat digunakan dalam proses evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter secara berurutan diberikan pada x, y, dan z. Parameter tambahan
dapat ditambahkan melalui parameter bernama.


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi selalu menggunakan variabel global, meskipun terdapat
variabel bernama sama dalam suatu fungsi. (Jika tidak, evaluasi ekspresi di dalam
fungsi dapat menghasilkan nilai yang sangat membingungkan bagi pengguna yang
memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika ingin menggunakan nilai "at" yang berbeda dari nilai global, Anda perlu
menambahkan "at=nilai".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai referensi, kumpulan pemanggilan (dibahas di bagian lain) dapat
memuat ekspresi. Jadi, contoh di atas dapat ditulis sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan seperti fungsi.


Perhatikan bahwa pendefinisian fungsi dengan nama yang sama dengan
ekspresi simbolik global akan menghapus variabel tersebut agar tidak terjadi kerancuan
antara ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Menurut konvensi, ekspresi simbolik atau numerik sebaiknya dinamai fx,
fxy, dan sebagainya. Penamaan ini tidak sebaiknya digunakan untuk fungsi.


\>fx &= diff(x^x,x); $&fx


Bentuk khusus suatu ekspresi memungkinkan variabel apa pun menjadi parameter tanpa nama
saat ekspresi dievaluasi, bukan hanya "x", "y", dan sebagainya. Untuk itu, awali
ekspresi dengan "@(variabel) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Cara ini memungkinkan manipulasi ekspresi dengan variabel lain untuk fungsi EMT
yang membutuhkan ekspresi dalam "x".


Cara paling sederhana mendefinisikan fungsi adalah menyimpan rumusnya
dalam ekspresi simbolik atau numerik. Jika variabel utamanya adalah x,
ekspresi tersebut dapat dievaluasi seperti sebuah fungsi.


Seperti terlihat pada contoh berikut, variabel global dapat diakses selama
evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan saat evaluasi
menggunakan parameter bernama.


\>fx(0.5,a=1.1)


    -0.425

Sebuah ekspresi tidak harus bersifat simbolik. Hal ini diperlukan jika
ekspresi tersebut mengandung fungsi-fungsi yang hanya dikenal di
kernel numerik, bukan di Maxima.


# Matematika Simbolik

EMT melakukan perhitungan matematika simbolik dengan bantuan Maxima.
Untuk detailnya, mulailah dengan tutorial berikut, atau telusuri
referensi Maxima. Para ahli Maxima perlu memperhatikan bahwa terdapat
perbedaan sintaks antara sintaks asli Maxima dan sintaks default
ekspresi simbolik di EMT.


Matematika simbolik terintegrasi secara mulus ke dalam Euler dengan
menggunakan simbol &amp;. Setiap ekspresi yang diawali dengan &amp; merupakan
ekspresi simbolik. Ekspresi tersebut dievaluasi dan ditampilkan oleh
Maxima.


Pertama-tama, Maxima memiliki sistem aritmetika “tak terhingga” yang
mampu menangani bilangan yang sangat besar.


\>$&44!


Dengan cara ini, Anda dapat menghitung hasil yang besar secara tepat.
Mari kita hitung


\>$& 44!/(34!\*10!) // nilai C(44,10)


Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk hal ini
(begitu pula bagian numerik dari EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


Untuk mengetahui lebih lanjut tentang suatu fungsi tertentu, klik dua
kali pada fungsi tersebut. Misalnya, coba klik dua kali pada
“&amp;binomial” di baris perintah sebelumnya. Tindakan ini akan membuka
dokumentasi Maxima yang disediakan oleh para pengembang program
tersebut.


Anda akan mengetahui bahwa cara berikut ini juga berfungsi.


\>$binomial(x,3) // C(x,3)


Jika ingin mengganti x dengan suatu nilai tertentu, gunakan "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


Dengan begitu, Anda dapat menggunakan hasil penyelesaian suatu
persamaan dalam persamaan lain.


Ekspresi simbolik ditampilkan oleh Maxima dalam bentuk 2D. Hal ini
disebabkan oleh adanya penanda simbolik khusus dalam string tersebut.


Seperti yang telah Anda lihat pada contoh-contoh sebelumnya dan
berikutnya, jika Anda telah menginstal LaTeX, Anda dapat menampilkan
ekspresi simbolik menggunakan LaTeX. Jika tidak, perintah berikut akan
menampilkan pesan kesalahan.


Untuk menampilkan ekspresi simbolik dengan LaTeX, gunakan tanda $ di
depan &amp; (atau Anda dapat menghilangkan &amp;) sebelum perintah. Jangan
jalankan perintah Maxima dengan tanda $, jika Anda tidak menginstal
LaTeX.


\>$(3+x)/(x^2+1)


Ekspresi simbolik diurai oleh Euler. Jika Anda memerlukan sintaks yang
rumit dalam satu ekspresi, Anda dapat membungkus ekspresi tersebut
dengan tanda kutip ganda “...”. Meskipun dimungkinkan untuk
menggunakan lebih dari satu ekspresi sederhana, hal ini sangat tidak
disarankan.


\>&"v := 5; v^2"


    
                                      25
    

Demi kelengkapan, perlu dicatat bahwa ekspresi simbolik dapat
digunakan dalam program, namun harus diapit tanda kutip. Selain itu,
akan jauh lebih efisien untuk memanggil Maxima pada saat kompilasi
jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


Sekali lagi, % merujuk pada hasil sebelumnya.


Agar lebih mudah, kita menyimpan hasil tersebut ke dalam variabel
simbolik. Variabel simbolik didefinisikan dengan “&amp;=”.


\>fx &= (x+1)/(x^4+1); $&fx


Ekspresi simbolik dapat digunakan di dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


Anda juga dapat memasukkan perintah Maxima secara langsung. Awali
baris perintah dengan “::”. Sintaks Maxima telah disesuaikan dengan
sintaks EMT (yang disebut “mode kompatibilitas”).


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda ahli dalam Maxima, Anda mungkin ingin menggunakan sintaks
asli Maxima. Anda dapat melakukannya dengan menggunakan “:::”.


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

Variabel-variabel semacam itu dapat digunakan dalam ekspresi simbolik
lainnya. Perhatikan bahwa dalam perintah berikut ini, sisi kanan
operator &amp;= dievaluasi terlebih dahulu sebelum penugasan ke Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    
    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi suatu ekspresi dengan nilai-nilai tertentu dari
variabel-variabelnya, Anda dapat menggunakan operator “with”.


Baris perintah berikut ini juga menunjukkan bahwa Maxima dapat
mengevaluasi suatu ekspresi secara numerik dengan menggunakan fungsi
float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


Untuk mendapatkan kode LaTeX dari suatu ekspresi, Anda dapat
menggunakan perintah `tex`.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Dalam ekspresi simbolik, cara ini tidak berfungsi, karena Maxima tidak
mendukungnya. Sebagai gantinya, gunakan sintaks “with” (bentuk yang
lebih baik dari perintah at(...) di Maxima).


\>$&fx with x=1/2


Pemberian nilai juga dapat dilakukan secara simbolik.


\>$&fx with x=1+t


Perintah `solve` digunakan untuk menyelesaikan ekspresi simbolik yang
mengandung satu variabel di Maxima. Hasilnya berupa vektor solusi.


\>$&solve(x^2+x=4,x)


Bandingkan dengan perintah numerik “solve” di Euler, yang memerlukan
nilai awal, dan secara opsional nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi
hasil simbolik tersebut. Euler akan membaca penugasan-penugasan
seperti x= dan seterusnya. Jika Anda tidak memerlukan hasil numerik
untuk perhitungan selanjutnya, Anda juga dapat membiarkan Maxima yang
mencari nilai-nilai numerik tersebut.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


    [-3.23607,  1.23607]

Untuk mendapatkan solusi simbolik tertentu, kita dapat menggunakan
“with” dan sebuah indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


Untuk menyelesaikan suatu sistem persamaan, gunakan vektor persamaan.
Hasilnya adalah vektor solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


Ekspresi simbolik dapat memiliki bendera, yang menandakan perlakuan
khusus di Maxima. Beberapa bendera dapat digunakan sebagai perintah,
sementara yang lain tidak. Bendera ditambahkan dengan tanda “|”
(bentuk yang lebih ringkas dari “ev(...,flags)”)


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan

\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan

\>$&factor(%)


# Fungsi

Dalam EMT, fungsi adalah program yang didefinisikan dengan perintah
“function”. Fungsi ini bisa berupa fungsi satu baris atau fungsi
beberapa baris.


Fungsi satu baris dapat bersifat numerik atau simbolik. Fungsi satu
baris yang bersifat numerik didefinisikan dengan “:=”.


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran umum, kami menyajikan semua definisi yang mungkin
untuk fungsi satu baris. Sebuah fungsi dapat dihitung sama seperti
fungsi Euler bawaan lainnya.


\>f(2)


    4.472135955

Fungsi ini juga akan berfungsi untuk vektor, sesuai dengan notasi
matriks Euler, karena ekspresi yang digunakan dalam fungsi tersebut
telah divektorisasi.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat digambarkan. Alih-alih menggunakan ekspresi, kita hanya
perlu mencantumkan nama fungsi.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
dicantumkan dalam bentuk string.


\>solve("f",1,y=1)


    0.786151377757

Secara default, jika Anda perlu menimpa fungsi bawaan, Anda harus
menambahkan kata kunci “overwrite”. Menimpa fungsi bawaan merupakan
tindakan yang berbahaya dan dapat menimbulkan masalah bagi fungsi lain
yang bergantung padanya.


Anda tetap dapat memanggil fungsi bawaan tersebut sebagai “_...”, jika
fungsi tersebut merupakan bagian dari inti Euler.


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

Sebaiknya kita menghapus pengertian baru tentang dosa ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Default

Fungsi numerik dapat memiliki parameter default.


\>function f(x,a=1) := a\*x^2


Jika parameter ini tidak dicantumkan, maka nilai default akan
digunakan.


\>f(4)


    16

Menetapkannya akan menggantikan nilai default.


\>f(4,5)


    80

Parameter yang ditetapkan juga akan menggantikannya. Fitur ini
digunakan oleh banyak fungsi Euler seperti plot2d dan plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan merupakan parameter, maka variabel tersebut
harus bersifat global. Fungsi satu baris dapat mengakses variabel
global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun, parameter yang ditetapkan akan menggantikan nilai global.


Jika argumen tersebut tidak tercantum dalam daftar parameter yang
telah ditentukan sebelumnya, argumen tersebut harus dideklarasikan
dengan “:=”!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan “&amp;=”. Fungsi-fungsi ini
didefinisikan di Euler dan Maxima, serta dapat digunakan di kedua
lingkungan tersebut. Ekspresi definisinya dijalankan melalui Maxima
sebelum proses definisi dilakukan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


Fungsi-fungsi tersebut juga dapat digunakan dalam ekspresi numerik.
Tentu saja, hal ini hanya akan berfungsi jika EMT dapat
menginterpretasikan semua elemen di dalam fungsi tersebut.


\>g(5+g(1))


    178.635099908

Fungsi tersebut dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


\>solve(&g(x),0.5)


    0.703467422498

Contoh berikut juga dapat dijalankan, karena Euler menggunakan ekspresi simbolik dalam
fungsi g jika tidak menemukan variabel simbolik g, tetapi terdapat
fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)

\>function Q(x,n) &= (x+2)^n; $&Q(x,n)

\>$&P(x,4), $&expand(%)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)

\>function f(x) &= x^3-x; $&f(x)


Dengan &amp;=, fungsi bersifat simbolik dan dapat digunakan dalam ekspresi
simbolik lainnya.


\>$&integrate(f(x),x)


Dengan :=, fungsi bersifat numerik. Contoh yang baik adalah integral tentu seperti


yang tidak dapat dihitung secara simbolik.


Jika fungsi didefinisikan ulang dengan kata kunci "map", fungsi tersebut dapat digunakan untuk vektor
x. Secara internal, fungsi dipanggil satu kali untuk setiap nilai x, lalu
hasilnya disimpan dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai parameter bawaan.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, parameter bernama juga dapat digunakan.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin menggunakan fungsi untuk vektor di suatu tempat dan untuk elemen
individual di tempat lain. Hal ini dapat dilakukan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


Fungsi simbolik seperti ini dapat digunakan untuk variabel simbolik.


Namun, fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Terdapat pula fungsi yang murni simbolik dan tidak dapat digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


Namun, tentu saja fungsi tersebut dapat digunakan dalam ekspresi simbolik atau dalam definisi
fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


Sebagai ringkasan:


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi yang murni simbolik.


# Menyelesaikan Ekspresi

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita dapat menggunakan
fungsi solve(). Fungsi ini memerlukan nilai awal untuk memulai pencarian. Secara internal,
solve() menggunakan metode secant.


\>solve("x^2-2",1)


    1.41421356237

Cara ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.


\>$&solve(x^2=2,x)

\>$&solve(x^2-2,x)

\>$&solve(a\*x^2+b\*x+c=0,x)

\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


\>px &= 4\*x^8+x^7-x^4-x; $&px


Sekarang kita mencari titik ketika nilai polinomial sama dengan 2. Pada solve(), nilai
target bawaan y=0 dapat diubah menggunakan parameter bernama.


Kita menggunakan y=2 dan memeriksanya dengan mengevaluasi polinomial pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik secara simbolik menghasilkan daftar solusi.
Kita menggunakan pemecah simbolik solve() yang disediakan Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


Cara termudah untuk mendapatkan nilai numerik adalah mengevaluasi solusi tersebut
secara numerik seperti sebuah ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan solusi secara simbolik dalam ekspresi lain, cara termudah adalah
memakai "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


Sistem persamaan dapat diselesaikan secara simbolik menggunakan vektor
persamaan dan pemecah simbolik solve(). Hasilnya berupa daftar dari daftar
persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


Fungsi f() dapat mengakses variabel global. Namun, sering kali kita ingin menggunakan
parameter lokal.


dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara memberikan parameter tambahan ke f() adalah menggunakan daftar berisi
nama fungsi dan parameternya (cara lainnya adalah parameter yang dipisahkan titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Cara ini juga berfungsi untuk ekspresi. Namun, elemen daftar yang bernama harus
digunakan. (Selengkapnya tentang daftar ada dalam tutorial sintaks EMT.)


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0

\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0

\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0

\>$&fourier\_elim([x # 6],[x])

\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian

\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R

\>$&fourier\_elim([x^3 - 1 \> 0],[x])

\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan

\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])

\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])

\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])

\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


# Bahasa Matriks

Dokumentasi inti EMT memuat pembahasan terperinci mengenai
bahasa matriks Euler.


Vektor dan matriks ditulis menggunakan tanda kurung siku; elemen dipisahkan oleh
koma, sedangkan baris dipisahkan oleh titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks ditandai dengan tanda titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //inverse A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Pokok utama bahasa matriks adalah semua fungsi dan operator bekerja
pada setiap elemen secara berpasangan.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukan perkalian matriks, melainkan perkalian elemen demi elemen. Hal
yang sama berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operand berupa vektor atau skalar, ukurannya diperluas dengan
cara yang sesuai.


\>2\*A


                2             4 
                6             8 

Sebagai contoh, jika operand berupa vektor kolom, elemennya diterapkan pada
semua baris A.


\>[1,2]\*A


                1             4 
                3             8 

Jika berupa vektor baris, elemen-elemennya diterapkan pada semua kolom A.


\>A\*[2,3]


                2             6 
                6            12 

Perkalian ini dapat dibayangkan seolah-olah vektor baris v telah
digandakan untuk membentuk matriks seukuran A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor, ketika salah satunya berupa vektor baris
dan yang lain berupa vektor kolom. Kita menghitung i*j untuk i,j dari 1 hingga 5. Caranya adalah mengalikan 1:5
dengan transposenya. Bahasa matriks Euler secara otomatis
menghasilkan tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa ini bukan perkalian matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Sebagai contoh, kita dapat menghitung banyaknya elemen yang memenuhi kondisi tertentu
menggunakan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan seperti "==", yang memeriksa kesamaan.


Kita mendapatkan vektor yang berisi 0 dan 1, dengan 1 menyatakan benar.


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor seperti ini, "nonzeros" memilih elemen yang tidak bernilai nol.


Dalam contoh ini, kita memperoleh indeks semua elemen yang lebih besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, vektor indeks tersebut dapat digunakan untuk mengambil nilai
yang bersesuaian dalam t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua bilangan kuadrat dari bilangan 1 hingga 1000, yang
bersisa 5 jika dibagi 11 dan bersisa 3 jika dibagi 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya optimal untuk perhitungan bilangan bulat. EMT menggunakan
bilangan titik mengambang presisi ganda secara internal. Meski demikian, EMT sering kali
sangat berguna.


Kita dapat memeriksa keprimaan. Mari kita cari tahu berapa banyak bilangan kuadrat ditambah 1
yang merupakan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, tersedia
mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi ini mengembalikan indeks elemen yang tidak bernilai nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks tersebut dapat digunakan untuk menetapkan nilai tertentu pada elemen.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat menetapkan elemen pada indeks-indeks tertentu menjadi
entri-entri dari matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Elemen-elemen tersebut juga dapat diambil sebagai sebuah vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang bermanfaat adalah extrema, yang mengembalikan nilai minimum dan
maksimum pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Informasi ini dapat digunakan untuk mengambil nilai maksimum pada setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Tentu saja, hasilnya sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Namun, dengan mget(), kita dapat mengambil indeks dan menggunakan informasi tersebut
untuk mengambil elemen pada posisi yang sama dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lainnya (Membentuk Matriks)

Untuk membentuk matriks, kita dapat menumpuk satu matriks di atas matriks lain. Jika keduanya
tidak memiliki jumlah kolom yang sama, matriks yang lebih pendek akan diisi
dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, dua matriks dapat digabungkan berdampingan jika keduanya memiliki
jumlah baris yang sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika jumlah barisnya berbeda, matriks yang lebih pendek akan
diisi dengan 0.


Ada pengecualian pada aturan ini. Bilangan real yang digabungkan dengan sebuah matriks
akan digunakan sebagai kolom yang seluruh elemennya berisi bilangan tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Kita dapat membuat matriks dari vektor baris dan vektor kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utamanya adalah menafsirkan vektor ekspresi untuk
vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mengetahui ukuran A, kita dapat menggunakan fungsi-fungsi berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, tersedia length().


\>length(2:10)


    9

Ada banyak fungsi lain yang menghasilkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Cara ini juga dapat digunakan dengan satu parameter. Untuk membuat vektor dengan
nilai selain 1, gunakan perintah berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks bilangan acak juga dapat dibuat dengan random (distribusi seragam)
atau normal (distribusi Gauss).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut fungsi berguna lainnya yang menyusun kembali elemen suatu
matriks menjadi matriks lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat memanfaatkannya bersama fungsi dup untuk
menulis fungsi rep() yang mengulangi vektor sebanyak n kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menggandakan elemen-elemen suatu vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau
kolom suatu matriks. Artinya, fungsi flipx() membalik secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler menyediakan rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus drop(v,i) menghapus elemen yang memiliki
indeks dalam i dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i dalam drop(v,i) merujuk pada indeks elemen
v, bukan nilai elemennya. Jika ingin menghapus elemen berdasarkan nilainya, Anda
harus mencari elemen tersebut terlebih dahulu. Fungsi indexof(v,x) dapat digunakan
untuk mencari elemen x dalam vektor terurut v.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang terlihat, indeks di luar jangkauan (misalnya 0),
indeks berulang, atau indeks yang tidak terurut tidak menjadi masalah.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Tersedia beberapa fungsi khusus untuk mengatur diagonal atau membuat
matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian kita mengatur diagonal bawah (-1) menjadi 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A. Kita memperoleh matriks baru sebagai
hasil setdiag().


Berikut fungsi yang menghasilkan matriks tridiagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal matriks juga dapat diambil dari matriks tersebut. Untuk
menunjukkannya, kita membentuk ulang vektor 1:9 menjadi matriks 3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengambil diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Sebagai contoh, kita dapat membagi matriks dengan diagonalnya. Bahasa matriks
memastikan bahwa vektor kolom d diterapkan pada matriks baris demi
baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi di Euler juga bekerja untuk masukan matriks dan vektor
jika memang sesuai.


Sebagai contoh, fungsi sqrt() menghitung akar kuadrat semua elemen
vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Dengan begitu, Anda dapat membuat tabel nilai dengan mudah. Ini salah satu cara menggambarkan
grafik suatu fungsi (cara lainnya menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan cara ini dan operator titik dua a:delta:b, vektor nilai-nilai fungsi
dapat dibuat dengan mudah.


Dalam contoh berikut, kita menghasilkan vektor nilai t[i] dengan jarak
0,1 dari -1 hingga 1. Kemudian kita membuat vektor nilai fungsi


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks secara wajar.


Sebagai contoh, vektor kolom dikalikan vektor baris menghasilkan matriks jika suatu operator
diterapkan. Pada contoh berikut, v' adalah vektor transpos (vektor kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa ini sangat berbeda dari perkalian matriks. Perkalian
matriks ditandai dengan titik "." di EMT.


\>(1:5).(1:5)'


    55

Secara bawaan, vektor baris ditampilkan dalam format ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menandakan perkalian matriks, sedangkan A'
menandakan transpos. Matriks 1x1 dapat digunakan seperti bilangan real.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentranspos matriks, kita menggunakan tanda apostrof.


\>v=1:4; v'


                1 
                2 
                3 
                4 

Dengan begitu, kita dapat menghitung matriks A dikalikan vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v tetap merupakan vektor baris. Jadi, v'.v berbeda dari v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat norma v untuk vektor baris v. Hasilnya berupa
matriks 1x1, yang berfungsi seperti bilangan real.


\>v.v'


    30

Tersedia juga fungsi norm (beserta banyak fungsi lain dalam
aljabar linear).


\>norm(v)^2


    30

Operator dan fungsi mengikuti aturan bahasa matriks Euler.


Berikut ringkasan aturannya.


* 
Fungsi yang diterapkan pada vektor atau matriks akan diterapkan pada setiap elemennya.


* 
Operator yang bekerja pada dua matriks berukuran sama diterapkan secara berpasangan
* pada elemen kedua matriks.


* 
Jika kedua matriks memiliki dimensi berbeda, keduanya diperluas dengan
* cara yang sesuai agar ukurannya sama.


Sebagai contoh, skalar dikalikan vektor berarti mengalikan setiap elemen vektor
dengan nilai tersebut. Sementara matriks dikalikan vektor (menggunakan *, bukan .) memperluas vektor
hingga seukuran matriks dengan menggandakannya.


Berikut contoh sederhana menggunakan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut contoh yang lebih rumit. Vektor baris dikalikan vektor kolom akan memperluas
keduanya melalui penggandaan.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa hasil kali skalar menggunakan perkalian matriks, bukan *!


\>v.v'


    14

Ada banyak fungsi untuk matriks. Berikut daftar singkatnya. Silakan lihat
dokumentasi untuk informasi lebih lanjut tentang perintah-perintah ini.


  sum,prod menghitung jumlah dan hasil kali pada setiap baris  
  cumsum,cumprod melakukan hal yang sama secara kumulatif  
  menghitung nilai ekstrem pada setiap baris  
  extrema mengembalikan vektor informasi nilai ekstrem  
  diag(A,i) mengembalikan diagonal ke-i  
  setdiag(A,i,v) mengatur diagonal ke-i  
  id(n) menghasilkan matriks identitas  
  det(A) menghasilkan determinan  
  charpoly(A) menghasilkan polinomial karakteristik  
  eigenvalues(A) menghasilkan nilai eigen  

\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : menghasilkan vektor baris dengan jarak antarelemen sama, dan dapat diberi ukuran
langkah tertentu.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, tersedia operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen suatu matriks diakses dengan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] adalah elemen ke-i dari vektor. Pada
matriks, penulisan ini mengembalikan seluruh baris ke-i.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris yang berisi indeks. Tanda : melambangkan semua indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat dari : adalah menghilangkan indeks sepenuhnya.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen suatu matriks dapat diakses seolah-olah
matriks tersebut merupakan vektor.


\>A{4}


    4

Matriks juga dapat diratakan menggunakan fungsi redim(). Ini
diterapkan dalam fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk membuat tabel dengan matriks, mari kita kembalikan format bawaan, lalu
hitung tabel nilai sinus dan kosinus. Ingat bahwa sudut dinyatakan dalam
radian secara bawaan.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita menambahkan kolom ke matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Dengan menggunakan bahasa matriks, kita dapat membuat beberapa tabel untuk berbagai
fungsi sekaligus.


Pada contoh berikut, kita menghitung t[j]^i untuk i dari 1 hingga n. Diperoleh matriks
yang setiap barisnya merupakan tabel t^i untuk satu nilai i. Artinya, matriks memiliki
elemen-elemen


Fungsi yang tidak bekerja pada masukan vektor perlu "divektorisasi".
Ini dapat dilakukan dengan kata kunci "map" dalam definisi fungsi. Selanjutnya,
fungsi akan dievaluasi untuk setiap elemen parameter vektor.


Integrasi numerik integrate() hanya bekerja untuk batas interval skalar.
Karena itu, kita perlu melakukan vektorisasi.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" melakukan vektorisasi fungsi. Fungsi tersebut kini bekerja


untuk vektor bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Submatriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi tanda kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris penuh dari matriks.


\>A[2]


    [4,  5,  6]

Untuk vektor baris atau kolom, ini mengembalikan satu elemen
vektor.


\>v=1:3; v[2]


    2

Untuk memastikan Anda mendapatkan baris pertama dari matriks 1xn maupun mxn,
tentukan semua kolom dengan mengosongkan indeks kedua.


\>A[2,]


    [4,  5,  6]

Jika indeks berupa vektor indeks, Euler akan mengembalikan
baris-baris matriks yang bersesuaian.


Di sini kita ingin mengambil baris pertama dan kedua dari A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengurutkan ulang A menggunakan vektor indeks. Tepatnya, kita
tidak mengubah A, melainkan menghitung versi A yang urutannya telah diubah.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Teknik indeks ini juga berlaku untuk kolom.


Contoh ini memilih semua baris A serta kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai bentuk singkat, ":" menunjukkan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Sebagai alternatif, kosongkan indeks pertama.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir A.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen A dengan menetapkan nilai tertentu pada submatriks A.
Tindakan ini benar-benar mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat menetapkan nilai untuk satu baris A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat menetapkan nilai pada submatriks jika ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa bentuk penulisan singkat juga diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: Indeks di luar batas akan mengembalikan matriks kosong atau pesan
kesalahan, tergantung pengaturan sistem. Pengaturan bawaan adalah menampilkan pesan
kesalahan. Namun, ingat bahwa indeks negatif dapat digunakan untuk
mengakses elemen matriks dengan menghitung dari bagian akhir.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Pengurutan dan Pengacakan

Fungsi sort() mengurutkan sebuah vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks elemen vektor yang telah diurutkan dalam
vektor asalnya. Indeks tersebut dapat digunakan untuk mengurutkan ulang vektor lain dengan
cara yang sama.


Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks tersebut memuat urutan yang sesuai dari v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Cara ini juga berlaku untuk vektor string.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti yang terlihat, posisi elemen yang nilainya sama agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique mengembalikan daftar terurut yang berisi elemen-elemen unik dari sebuah
vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Cara ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem matriks jarang, atau
masalah regresi.


Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss, matriks invers,
atau pencocokan linear. Operator A\b menggunakan salah satu versi algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita membuat matriks 200x200 dan jumlah elemen tiap barisnya.
Kemudian kita menyelesaikan Ax=b menggunakan matriks invers. Kesalahan diukur sebagai
penyimpangan maksimum semua elemen dari 1, yang memang merupakan
solusi yang benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki solusi, pencocokan linear meminimalkan norma
kesalahan Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik

Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan untuk menyelesaikan persoalan aljabar linear sederhana semacam ini.
Kita dapat mendefinisikan matriks untuk Euler dan Maxima dengan &amp;:=, kemudian menggunakannya
dalam ekspresi simbolik.
Bentuk [...] yang biasa digunakan untuk mendefinisikan matriks juga dapat digunakan di Euler untuk mendefinisikan matriks
simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A

\>$&det(A), $&factor(%)

\>$&invert(A) with a=0

\>A &= [1,a;b,2]; $A


Seperti semua variabel simbolik, matriks-matriks ini dapat digunakan di dalam
ekspresi simbolik lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa
vektor yang berisi dua vektor, yaitu nilai eigen dan multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


Untuk mengambil vektor eigen tertentu, diperlukan pengindeksan yang cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi secara numerik di Euler, sama seperti
ekspresi simbolik lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolik, gunakan "with".


\>$&A with [a=4,b=5]


Akses terhadap baris matriks simbolik bekerja seperti pada
matriks numerik.


\>$&A[1]


Ekspresi simbolik dapat berisi perintah pemberian nilai. Hal ini akan mengubah
matriks A.


\>&A[1,1]:=t+1; $&A


Di Maxima terdapat fungsi simbolik untuk membuat vektor dan matriks.
Untuk mempelajarinya, lihat dokumentasi Maxima atau tutorial
tentang Maxima dalam EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


\>B &:= [1,2;3,4]; $B, $&invert(B)


Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi lebih lanjut
tentang Maxima, lihat bagian pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi canggih xinv(), yang melakukan perhitungan lebih menyeluruh
untuk memperoleh hasil lebih eksak.


Perhatikan bahwa dengan &amp;:=, matriks B didefinisikan sebagai matriks simbolik dalam
ekspresi simbolik dan sebagai matriks numerik dalam ekspresi numerik. Jadi, kita
dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Sebagai contoh, nilai eigen A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolik. Lihat tutorial Maxima untuk rinciannya.


\>$&eigenvalues(@A)


# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah string yang memuat suatu ekspresi. Jika kita
ingin mendefinisikan nilai yang berlaku bagi ekspresi simbolik maupun
ekspresi numerik, kita harus menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Tetap ada perbedaan antara bentuk numerik dan bentuk simbolik.
Saat matriks diubah ke bentuk simbolik, bilangan real akan diubah menjadi
pendekatan pecahan.


\>$&A


Untuk menghindarinya, tersedia fungsi "mxmset(variable)".


\>mxmset(A); $&A


Maxima juga dapat menghitung menggunakan bilangan titik mengambang, bahkan
bilangan titik mengambang presisi tinggi dengan 32 digit. Namun, proses evaluasinya
jauh lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


Presisi bilangan titik mengambang dengan presisi tinggi dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun menggunakan
"@var".


Perhatikan bahwa ini hanya diperlukan jika variabel didefinisikan
menggunakan ":=" atau "=" sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


# Demonstrasi — Suku Bunga

Berikut kita menggunakan Euler Math Toolbox (EMT) untuk menghitung suku bunga.
Perhitungan dilakukan secara numerik dan simbolik untuk menunjukkan cara Euler digunakan
dalam menyelesaikan persoalan kehidupan nyata.


Misalkan Anda memiliki modal awal 5000 (misalnya dalam dolar).


\>K=5000


    5000

Sekarang kita mengasumsikan suku bunga 3% per tahun. Mari kita tambahkan bunga sederhana
untuk satu periode dan menghitung hasilnya.


\>K\*1.03


    5150

Euler juga dapat memahami sintaks berikut.


\>K+K\*3%


    5150

Namun, akan lebih mudah jika menggunakan faktor


\>q=1+3%, K\*q


    1.03
    5150

Untuk 10 tahun, kita cukup mengalikan faktor-faktor tersebut untuk mendapatkan nilai akhir
dengan bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan ini, kita dapat mengatur format dengan 2 digit setelah tanda desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita tampilkan hasil yang dibulatkan ke 2 digit dalam satu kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1 hingga tahun ke-9? Dalam
hal ini, bahasa matriks Euler sangat membantu. Anda tidak perlu menulis perulangan,
cukup masukkan


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana cara kerjanya? Pertama, ekspresi 0:10 menghasilkan vektor
bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian semua operator dan fungsi Euler dapat diterapkan pada vektor, elemen
demi elemen. Jadi,


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

merupakan vektor faktor q^0 hingga q^10. Vektor tersebut dikalikan dengan K sehingga diperoleh
vektor nilai.


\>VK=K\*q^(0:10);


Tentu saja, cara yang lebih realistis dalam menghitung bunga adalah
membulatkannya ke satuan sen terdekat setiap akhir tahun. Mari buat fungsi untuk itu.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil, dengan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n sehingga kita perlu melakukan perulangan
untuk setiap tahun. Euler menyediakan banyak cara untuk melakukannya.


Cara termudah adalah menggunakan fungsi iterate, yang mengulang suatu fungsi
sebanyak jumlah tertentu.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat menampilkan hasilnya dengan lebih mudah dibaca, menggunakan format dengan jumlah
angka desimal yang tetap.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk memperoleh elemen tertentu dalam vektor, kita menggunakan indeks dalam tanda kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Menariknya, kita juga dapat menggunakan vektor indeks. Ingat bahwa 1:3 menghasilkan
vektor [1,2,3].


Mari kita bandingkan elemen terakhir hasil pembulatan dengan nilai tanpa pembulatan.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Perbedaannya sangat kecil.


# Menyelesaikan Persamaan

Sekarang kita menggunakan fungsi yang lebih kompleks, yaitu menambahkan sejumlah uang
tertentu setiap tahun.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan q atau R saat mendefinisikan fungsi. Namun, saat
menjalankan perintah, kedua nilai tersebut harus ditentukan. Kita memilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita justru menarik jumlah yang sama setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Terlihat bahwa jumlah uang berkurang. Jelas, jika bunga pada
tahun pertama hanya 150, sedangkan uang yang ditarik 200, saldo berkurang setiap tahun.


Bagaimana kita menentukan berapa tahun uang tersebut dapat bertahan? Kita perlu
menulis perulangan untuk itu. Cara termudah adalah mengulanginya cukup banyak kali.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan menggunakan bahasa matriks, kita dapat menentukan nilai negatif pertama melalui
cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya, nonzeros(VKR&lt;0) mengembalikan vektor indeks i
ketika VKR[i]&lt;0, sedangkan min menghitung indeks minimum.


Karena vektor selalu dimulai dari indeks 1, jawabannya adalah 47 tahun.


Fungsi iterate() memiliki satu kemampuan lain. Fungsi ini dapat menerima kondisi akhir sebagai
argumen. Setelah itu, fungsi mengembalikan nilai dan banyaknya iterasi.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih rumit. Misalkan kita tahu bahwa nilainya
menjadi 0 setelah 50 tahun. Berapakah suku bunganya?


Pertanyaan ini hanya dapat dijawab secara numerik. Di bawah ini, kita akan
menurunkan rumus yang diperlukan. Dari sana, akan terlihat bahwa tidak ada
rumus sederhana untuk suku bunga. Untuk saat ini, kita cari solusi numeriknya.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi sebanyak n kali. Kita
menambahkan semua parameter ke fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Proses iterasinya sama seperti sebelumnya,


Namun, kini kita tidak lagi memakai nilai global R dalam ekspresi. Fungsi seperti
iterate() memiliki fitur khusus di Euler: nilai variabel dapat diteruskan
ke dalam ekspresi sebagai parameter yang dipisahkan titik koma, dalam hal ini P dan R.


Selain itu, kita hanya memerlukan nilai terakhir. Karena itu, kita mengambil indeks
[-1].


Mari kita lakukan pengujian.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan masalah tersebut.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutin solve menyelesaikan expression=0 untuk variabel x. Jawabannya adalah 3,15%
per tahun. Kita menggunakan nilai awal 3% untuk algoritma. Fungsi solve()
selalu membutuhkan nilai awal.


Kita dapat menggunakan fungsi yang sama untuk menjawab pertanyaan berikut: berapa banyak uang yang dapat
ditarik setiap tahun agar modal awal habis setelah 20 tahun, dengan asumsi
suku bunga 3% per tahun?


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa Anda tidak dapat mencari banyaknya tahun dengan fungsi ini karena
fungsi tersebut menganggap n sebagai bilangan bulat.


## Solusi Simbolik untuk Masalah Suku Bunga

Kita dapat menggunakan kemampuan simbolik Euler untuk mengkaji masalah ini. Pertama, kita mendefinisikan
fungsi onepay() secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


Sekarang kita dapat melakukan iterasi.


\>$&op(op(op(op(K)))), $&expand(%)


Terlihat suatu pola. Setelah n periode, kita memiliki


Rumus tersebut merupakan rumus jumlah deret geometri yang dikenal oleh Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


Bagian ini sedikit rumit. Penjumlahan dievaluasi dengan penanda "simpsum" agar
hasilnya disederhanakan menjadi bentuk hasil bagi.


Mari kita buat fungsi untuk itu.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


Fungsi tersebut melakukan hal yang sama dengan fungsi f sebelumnya, tetapi
lebih efisien.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita dapat menggunakannya untuk menentukan waktu n. Kapan modal kita habis? Perkiraan
awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini menunjukkan bahwa saldo menjadi negatif setelah 21 tahun.


Kita juga dapat menggunakan kemampuan simbolik Euler untuk memperoleh rumus
pembayaran.


Misalkan kita memperoleh pinjaman sebesar K, lalu membayar sebanyak n kali dengan jumlah R (dimulai setelah
tahun pertama), sehingga tersisa utang Kn (pada saat pembayaran terakhir). Rumusnya
adalah sebagai berikut.


\>equ &= fs(K,R,P,n)=Kn; $&equ


Biasanya rumus ini dinyatakan dalam bentuk


\>equ &= (equ with P=100\*i); $&equ


Kita dapat menyelesaikannya secara simbolik untuk suku pembayaran R.


\>$&solve(equ,R)


Seperti terlihat pada rumus, fungsi ini menghasilkan galat titik mengambang
untuk i=0. Meski demikian, Euler tetap dapat menggambarkan grafiknya.


Tentu saja, kita memiliki limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


Jelas, tanpa bunga kita harus mengembalikan pinjaman melalui 10 cicilan sebesar 500.


Persamaan tersebut juga dapat diselesaikan untuk n. Hasilnya terlihat lebih baik jika kita
menerapkan sedikit penyederhanaan.


\>fn &= solve(equ,n) | ratsimp; $&fn


