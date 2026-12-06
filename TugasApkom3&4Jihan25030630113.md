{% raw %}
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


$$-\frac{42}{x\,y^4}$$Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+  \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3  \,y^9}-\frac{42}{x}$$## Baris Perintah

Baris perintah di Euler terdiri dari satu atau beberapa perintah Euler
yang diikuti oleh tanda titik koma ";" atau tanda koma ",". Tanda
titik koma mencegah pencetakan/penampilan hasil. Tanda koma setelah
perintah terakhir dapat dihilangkan.


Baris perintah berikut hanya akan mencetak hasil dari ekspresi
tersebut, bukan hasil penetapan nilai (*assignments*) atau perintah
formatnya.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah-perintah harus dipisahkan dengan spasi. Baris perintah
berikut akan mencetak kedua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dieksekusi sesuai urutan saat pengguna menekan tombol
*return* (Enter). Jadi, Anda akan mendapatkan nilai baru setiap kali
mengeksekusi baris kedua.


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
menjadi dua baris atau lebih. Anda dapat menekan **Ctrl+Enter** (atau
Ctrl+Return) untuk membagi satu baris menjadi dua pada posisi kursor
saat ini, atau **Ctrl+Backspace** untuk menggabungkan kembali
baris-baris tersebut.


Untuk melipat semua baris ganda (*multi-lines*), tekan **Ctrl+L**.
Setelah itu, baris-baris berikutnya hanya akan terlihat jika salah
satunya sedang aktif/dipilih (*focus*). Untuk melipat satu baris ganda
tertentu saja, awali baris pertama dengan "%+".


\>%+ x=4+5; ...  
\>    // Baris ini tidak akan terlihat setelah kursor meninggalkan baris


Baris yang diawali dengan `%%` akan sepenuhnya tidak terlihat
(*invisible*).


    81

Euler mendukung perulangan (*loops*) dalam baris perintah, selama
perulangan tersebut muat dalam satu baris tunggal atau satu baris
ganda (*multi-line*). Dalam program, pembatasan ini tentu saja tidak
berlaku. Untuk informasi lebih lanjut, silakan baca pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Penggunaan baris ganda (*multi-line*) diperbolehkan. Pastikan baris
tersebut diakhiri dengan `" ..."`.


\>x := 1.5; // komentar ditulis di sini sebelum tanda ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisi (*conditional structures*) juga dapat berfungsi.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat Anda mengeksekusi suatu perintah, kursor dapat berada di posisi
mana saja pada baris perintah tersebut. Anda dapat kembali ke perintah
sebelumnya atau berpindah ke perintah berikutnya menggunakan tombol
panah. Atau, Anda dapat mengklik bagian komentar di atas perintah
untuk berpindah ke perintah tersebut.


Saat Anda menggerakkan kursor di sepanjang baris, pasangan tanda
kurung siku `[]` atau tanda kurung biasa `()` yang membuka dan menutup
akan tersorot secara otomatis. Perhatikan juga baris status (*status
line*). Setelah tanda kurung buka dari fungsi `sqrt()`, baris status
akan menampilkan teks bantuan untuk fungsi tersebut. Eksekusi perintah
tersebut dengan menekan tombol *return* (Enter).


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan (*help*) terkait perintah terbaru, buka jendela
bantuan dengan menekan **F1**. Di sana, Anda dapat memasukkan teks
untuk dicari. Jika baris pencarian kosong, bantuan mengenai cara
penggunaan jendela bantuan itu sendiri yang akan ditampilkan. Anda
dapat menekan **Escape** untuk menghapus teks pada baris pencarian,
atau untuk menutup jendela bantuan.


Anda juga dapat mengklik dua kali pada perintah mana saja untuk
membuka bantuan khusus untuk perintah tersebut. Coba klik dua kali
pada perintah `exp` di baris perintah di bawah ini.


\>exp(log(2.5))


    2.5

Anda juga dapat melakukan penyalinan dan penempelan (*copy and paste*)
di Euler. Gunakan **Ctrl+C** dan **Ctrl+V** untuk melakukan hal ini.
Untuk menandai teks, seret mouse atau gunakan tombol **Shift**
bersamaan dengan tombol panah mana saja. Selain itu, Anda juga dapat
menyalin tanda kurung yang sedang tersorot.


## Sintaks Dasar

Euler mengenal fungsi-fungsi matematika yang umum. Seperti yang telah Anda lihat di
atas, fungsi trigonometri dapat bekerja dalam radian maupun derajat. Untuk mengonversi
ke derajat, tambahkan simbol derajat (dengan tombol F7) pada nilainya, atau gunakan
fungsi rad(x). Fungsi akar kuadrat disebut sqrt di Euler. Tentu saja, x^(1/2) juga
dapat digunakan.


Untuk menetapkan variabel, gunakan "=" atau ":=". Demi kejelasan, pengantar ini
menggunakan bentuk yang kedua. Spasi tidak berpengaruh, tetapi spasi antarperintah
diharapkan ada. Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";".
Tanda titik koma menekan keluaran perintah. Di akhir baris perintah, tanda ","
diasumsikan ada jika ";" tidak ditulis.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan


Anda harus memasang tanda kurung yang benar dan menggunakan / untuk pecahan.
Perhatikan tanda kurung yang disorot sebagai bantuan. Perhatikan bahwa konstanta Euler
e dinamai E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi yang rumit seperti


Anda perlu memasukkannya dalam bentuk satu baris (line form).


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Pasanglah tanda kurung dengan hati-hati di sekeliling sub-ekspresi yang harus dihitung
terlebih dahulu. EMT membantu Anda dengan menyorot ekspresi yang diselesaikan oleh
tanda kurung penutup. Anda juga harus menuliskan nama "pi" untuk huruf Yunani pi.


Hasil perhitungan ini berupa bilangan floating point (titik mengambang). Secara
default bilangan ini dicetak dengan ketelitian sekitar 12 digit. Pada baris perintah
berikut, kita juga belajar bagaimana merujuk hasil sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah primitif. Ekspresi tersusun dari
operator dan fungsi. Jika perlu, ekspresi harus memuat tanda kurung untuk memaksa
urutan eksekusi yang benar. Jika ragu, memasang tanda kurung adalah ide yang baik.
Perhatikan bahwa EMT menampilkan pasangan tanda kurung buka dan tutup saat Anda
menyunting baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik Euler meliputi


 + unary atau operator plus (tambah)  
 - unary atau operator minus (kurang)  
 *, /  
 . perkalian matriks  
 a^b pangkat untuk a positif atau b bilangan bulat (a**b juga dapat dipakai)  
 n! operator faktorial  

dan masih banyak lagi.


Berikut beberapa fungsi yang mungkin Anda perlukan. Masih banyak fungsi lainnya.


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

Pastikan menggunakan tanda kurung (kurung bulat) setiap kali ada keraguan tentang
urutan eksekusi! Perintah berikut tidak sama dengan (2^3)^4, yang merupakan default
untuk 2^3^4 di EMT (beberapa sistem numerik melakukannya dengan cara sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real

Tipe data utama di Euler adalah bilangan real. Bilangan real direpresentasikan dalam
format IEEE dengan ketelitian sekitar 16 digit desimal.


\>longest 1/3


         0.3333333333333333 

Representasi biner (dual) internalnya memakan 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String

String di Euler didefinisikan dengan "...".


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan dengan | atau dengan +. Hal ini juga berlaku untuk bilangan,
yang dalam kasus tersebut dikonversi menjadi string.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengonversi bilangan menjadi string. Fungsi ini dapat menerima
banyaknya digit dan banyaknya tempat desimal (0 untuk keluaran padat), serta, secara
opsional, satuan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Ada string khusus none, yang tidak dicetak. String ini dikembalikan oleh beberapa
fungsi ketika hasilnya tidak penting. (String ini dikembalikan secara otomatis jika
fungsi tidak memiliki pernyataan return.)


\>none


Untuk mengonversi string menjadi bilangan, cukup evaluasi string tersebut. Cara ini
juga berlaku untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dinyatakan dengan [none]. Vektor string dapat digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat memuat karakter Unicode. Secara internal, string ini memuat kode UTF-8.
Untuk membuat string seperti itu, gunakan u"..." dan salah satu entitas HTML.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

I


Pada komentar, entitas yang sama seperti α, β dan sebagainya dapat
digunakan. Ini bisa menjadi alternatif cepat pengganti LaTeX. (Keterangan lebih lanjut
tentang komentar ada di bawah).


Ada beberapa fungsi untuk membuat atau menganalisis string Unicode. Fungsi strtochar()
akan mengenali string Unicode dan menerjemahkannya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya berupa vektor bilangan Unicode. Fungsi kebalikannya adalah chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat menerjemahkan string yang memuat entitas dalam suatu variabel
menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Entitas numerik juga dapat digunakan.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean

Nilai Boolean direpresentasikan dengan 1=benar (true) atau 0=salah (false) di Euler.
String dapat dibandingkan, sama seperti bilangan.


\>2<1, "apel"<"banana"


    0
    1

"and" adalah operator "&amp;&amp;" dan "or" adalah operator "||", seperti pada bahasa C. (Kata
"and" dan "or" hanya dapat digunakan pada kondisi untuk "if".)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengambil elemen-elemen tertentu dari
suatu vektor. Pada contoh ini, kita menggunakan kondisi isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran

Format keluaran default EMT mencetak 12 digit. Untuk memastikan bahwa kita melihat
format default, kita mengatur ulang (reset) formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan double dengan ketelitian
sekitar 16 digit desimal. Untuk melihat seluruh digitnya, gunakan perintah
"longestformat", atau gunakan operator "longest" untuk menampilkan hasil dalam format
terpanjang.


\>longest pi


          3.141592653589793 

Berikut adalah representasi heksadesimal internal dari suatu bilangan double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen dengan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Defaultnya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi seperti "shortestformat", "shortformat", "longformat" bekerja untuk vektor
dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format default untuk skalar adalah format(12). Namun hal ini dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai acuan, berikut daftar format keluaran yang terpenting.


 shortestformat shortformat longformat, longestformat  
 format(length,digits) goodformat(length)  
 fracformat(length)  
 defformat  

Ketelitian internal EMT adalah sekitar 16 tempat desimal, yaitu standar IEEE. Bilangan
disimpan dalam format internal ini.


Namun format keluaran EMT dapat diatur secara fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Defaultnya adalah defformat().


\>defformat; // default


Ada operator pendek yang hanya mencetak satu nilai. Operator "longest" akan mencetak
semua digit valid dari suatu bilangan.


\>longest pi^2/2


          4.934802200544679 

Ada juga operator pendek untuk mencetak hasil dalam format pecahan. Kita telah
menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menyimpan bilangan secara biner, nilai 0.1 tidak dapat
direpresentasikan secara tepat. Galatnya bertambah sedikit demi sedikit, seperti yang
terlihat pada perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun dengan "longformat" default, Anda tidak akan melihatnya. Demi kenyamanan,
keluaran bilangan yang sangat kecil ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi

String atau nama dapat digunakan untuk menyimpan ekspresi matematika, yang dapat
dievaluasi oleh EMT. Untuk itu, gunakan tanda kurung setelah ekspresi. Jika Anda ingin
memakai string sebagai ekspresi, gunakan konvensi penamaan "fx" atau "fxy" dan
seterusnya. Ekspresi diprioritaskan dibandingkan fungsi.


Variabel global dapat digunakan dalam evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditetapkan ke x, y, dan z menurut urutan tersebut. Parameter tambahan dapat
ditambahkan menggunakan parameter yang ditetapkan (assigned parameters).


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi akan selalu menggunakan variabel global, meskipun ada
variabel dalam fungsi dengan nama yang sama. (Jika tidak demikian, evaluasi ekspresi
di dalam fungsi dapat memberikan hasil yang sangat membingungkan bagi pengguna yang
memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // menghitung 4\*3^2, bukan 5\*3^2


    36

Jika Anda ingin menggunakan nilai "at" yang berbeda dari nilai globalnya, Anda perlu
menambahkan "at=nilai".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai catatan, kumpulan pemanggilan (call collections, dibahas di tempat lain) dapat
memuat ekspresi. Jadi contoh di atas dapat dibuat sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan seperti fungsi.
Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama dengan ekspresi simbolik
global akan menghapus variabel tersebut untuk menghindari kerancuan antara ekspresi
simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Menurut konvensi, ekspresi simbolik atau numerik sebaiknya dinamai fx, fxy, dan
seterusnya. Skema penamaan ini tidak boleh dipakai untuk fungsi.


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Bentuk khusus ekspresi memungkinkan variabel apa pun sebagai parameter tanpa nama
dalam evaluasi ekspresi, tidak hanya "x", "y", dan sebagainya. Untuk itu, awali
ekspresi dengan "@(variabel) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Hal ini memungkinkan manipulasi ekspresi dalam variabel lain untuk fungsi-fungsi EMT
yang membutuhkan ekspresi dalam "x".


Cara paling elementer untuk mendefinisikan fungsi sederhana adalah menyimpan rumusnya
dalam ekspresi simbolik atau numerik. Jika variabel utamanya adalah x, ekspresi
tersebut dapat dievaluasi seperti fungsi.


Seperti yang Anda lihat pada contoh berikut, variabel global terlihat selama evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan pada saat evaluasi menggunakan
parameter yang ditetapkan.


\>fx(0.5,a=1.1)


    -0.425

Ekspresi tidak harus simbolik. Hal ini diperlukan jika ekspresi memuat fungsi yang
hanya dikenal oleh kernel numerik, bukan oleh Maxima.


# Matematika Simbolik

EMT melakukan matematika simbolik dengan bantuan Maxima. Untuk keterangan lebih rinci,
mulailah dengan tutorial berikut, atau telusuri referensi Maxima. Pengguna Maxima yang
ahli perlu memperhatikan bahwa ada perbedaan sintaks antara sintaks asli Maxima dan
sintaks default ekspresi simbolik di EMT.


Matematika simbolik terintegrasi secara mulus ke dalam Euler dengan &amp;. Ekspresi apa
pun yang diawali dengan &amp; adalah ekspresi simbolik. Ekspresi tersebut dievaluasi dan
dicetak oleh Maxima.


Pertama-tama, Maxima memiliki aritmetika "tak hingga" yang dapat menangani bilangan
yang sangat besar.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak. Mari kita hitung


\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini (begitu pula bagian
numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Untuk mempelajari fungsi tertentu lebih lanjut, klik ganda pada fungsi tersebut.
Misalnya, coba klik ganda pada "&amp;binomial" di baris perintah sebelumnya. Perintah ini
membuka dokumentasi Maxima yang disediakan oleh penulis program tersebut.


Anda akan mengetahui bahwa perintah berikut juga dapat digunakan.


\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Jika Anda ingin mengganti x dengan nilai tertentu, gunakan "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Dengan cara itu Anda dapat menggunakan solusi suatu persamaan pada persamaan lain.


Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Alasannya adalah adanya penanda
simbolik khusus pada string.


Seperti yang telah Anda lihat pada contoh-contoh sebelumnya dan berikutnya, jika LaTeX
terpasang, Anda dapat mencetak ekspresi simbolik dengan LaTeX. Jika tidak, perintah
berikut akan menampilkan pesan galat.


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan $ di depan &amp; (atau &amp; boleh
dihilangkan) sebelum perintah. Jangan jalankan perintah Maxima dengan $ jika LaTeX
tidak terpasang.


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Ekspresi simbolik di-parse oleh Euler. Jika Anda memerlukan sintaks yang kompleks
dalam satu ekspresi, Anda dapat mengapit ekspresi tersebut dengan "...". Menggunakan
lebih dari sekadar ekspresi sederhana dimungkinkan, tetapi sangat tidak dianjurkan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai pelengkap, ekspresi simbolik dapat digunakan dalam program, tetapi harus
diapit tanda kutip. Selain itu, akan jauh lebih efektif memanggil Maxima pada saat
kompilasi jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$4\,\left(x+1\right)^3$$![images/TugasApkom3&4Jihan25030630113-011.png](images/TugasApkom3&4Jihan25030630113-011.png)

Sekali lagi, % merujuk pada hasil sebelumnya.


Agar lebih mudah, kita simpan solusinya ke variabel simbolik. Variabel simbolik
didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$Ekspresi simbolik dapat digunakan dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$Masukan langsung perintah Maxima juga tersedia. Awali baris perintah dengan "::".
Sintaks Maxima disesuaikan dengan sintaks EMT (disebut "mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda ahli Maxima, Anda mungkin ingin menggunakan sintaks asli Maxima. Anda dapat
melakukannya dengan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$Variabel seperti itu dapat digunakan dalam ekspresi simbolik lainnya. Perhatikan bahwa
pada perintah berikut ruas kanan &amp;= dievaluasi sebelum penetapan ke Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi ekspresi dengan nilai variabel tertentu, Anda dapat menggunakan
operator "with".


Baris perintah berikut juga menunjukkan bahwa Maxima dapat mengevaluasi ekspresi
secara numerik dengan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Untuk mendapatkan kode LaTeX suatu ekspresi, Anda dapat menggunakan perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Pada ekspresi simbolik, cara ini tidak berfungsi karena Maxima tidak mendukungnya.
Sebagai gantinya, gunakan sintaks "with" (bentuk yang lebih bagus dari perintah
at(...) pada Maxima).


\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$Penetapan nilai juga dapat berupa simbolik.


\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah solve menyelesaikan ekspresi simbolik untuk suatu variabel di Maxima.
Hasilnya berupa vektor solusi.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Bandingkan dengan perintah "solve" numerik di Euler, yang memerlukan nilai awal dan,
secara opsional, nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi hasil
simboliknya. Euler akan mengabaikan penetapan x= dan sebagainya. Jika Anda tidak
memerlukan hasil numerik untuk perhitungan selanjutnya, Anda juga dapat membiarkan
Maxima menghitung nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$Untuk mendapatkan solusi simbolik tertentu, Anda dapat menggunakan "with" dan sebuah
indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\frac{\sqrt{5}-1}{2}$$![images/TugasApkom3&4Jihan25030630113-023.png](images/TugasApkom3&4Jihan25030630113-023.png)

Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan. Hasilnya berupa vektor
solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$2$$![images/TugasApkom3&4Jihan25030630113-025.png](images/TugasApkom3&4Jihan25030630113-025.png)

Ekspresi simbolik dapat memiliki penanda (flags), yang menunjukkan perlakuan khusus di
Maxima. Sebagian penanda dapat digunakan juga sebagai perintah, sebagian lainnya
tidak. Penanda ditambahkan dengan "|" (bentuk yang lebih bagus dari "ev(...,flags)").


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$# Fungsi

Di EMT, fungsi adalah program yang didefinisikan dengan perintah "function". Fungsi
dapat berupa fungsi satu baris atau fungsi banyak baris.
Fungsi satu baris dapat bersifat numerik atau simbolik. Fungsi satu baris numerik
didefinisikan dengan ":=".


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran umum, kami tunjukkan semua kemungkinan definisi untuk fungsi satu
baris. Fungsi dapat dievaluasi seperti fungsi bawaan Euler.


\>f(2)


    4.472135955

Fungsi ini juga berlaku untuk vektor, mengikuti bahasa matriks Euler, karena ekspresi
yang digunakan dalam fungsi tersebut sudah divektorkan.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat digambar grafiknya. Sebagai ganti ekspresi, kita hanya perlu memberikan
nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus diberikan dalam
bentuk string.


\>solve("f",1,y=1)


    0.786151377757

Secara default, jika Anda perlu menimpa (overwrite) fungsi bawaan, Anda harus
menambahkan kata kunci "overwrite". Menimpa fungsi bawaan berbahaya dan dapat
menimbulkan masalah pada fungsi lain yang bergantung padanya.


Anda tetap dapat memanggil fungsi bawaan tersebut sebagai "_...", jika fungsi itu ada
di inti Euler.


\>function overwrite sin (x) := \_sin(x°) // mendefinisikan ulang sinus dalam derajat

\>sin(45)


    0.707106781187

Sebaiknya kita hapus pendefinisian ulang fungsi sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Default

Fungsi numerik dapat memiliki parameter default.


\>function f(x,a=1) := a\*x^2


Jika parameter ini dihilangkan, nilai default akan digunakan.


\>f(4)


    16

Jika parameter ini diberi nilai, nilai default akan tertimpa.


\>f(4,5)


    80

Parameter yang ditetapkan (assigned parameter) juga menimpanya. Cara ini digunakan
oleh banyak fungsi Euler seperti plot2d dan plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan parameter, variabel tersebut harus global. Fungsi satu baris
dapat melihat variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun parameter yang ditetapkan menimpa nilai global.


Jika argumen tidak ada dalam daftar parameter yang sudah ditentukan sebelumnya,
argumen tersebut harus dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di Euler dan
Maxima, dan bekerja di kedua dunia. Ekspresi pendefinisinya diproses melalui Maxima
sebelum didefinisikan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$![images/TugasApkom3&4Jihan25030630113-031.png](images/TugasApkom3&4Jihan25030630113-031.png)

Fungsi simbolik juga dapat digunakan dalam ekspresi numerik. Tentu saja, hal ini hanya
berfungsi jika EMT dapat menafsirkan seluruh isi fungsi tersebut.


\>g(5+g(1))


    178.635099908

Fungsi simbolik dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik
lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

Perintah berikut juga berfungsi, karena Euler menggunakan ekspresi simbolik dalam
fungsi g jika tidak menemukan variabel simbolik g, dan jika ada fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


$$\left(2\,x-1\right)^{n}$$\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


$$\left(x+2\right)^{n}$$\>$&P(x,4), $&expand(%)


$$16\,x^4-32\,x^3+24\,x^2-8\,x+1$$![images/TugasApkom3&4Jihan25030630113-036.png](images/TugasApkom3&4Jihan25030630113-036.png)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)


$$16\,x^4-31\,x^3+30\,x^2+4\,x+9$$![images/TugasApkom3&4Jihan25030630113-038.png](images/TugasApkom3&4Jihan25030630113-038.png)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$![images/TugasApkom3&4Jihan25030630113-040.png](images/TugasApkom3&4Jihan25030630113-040.png)

![images/TugasApkom3&4Jihan25030630113-041.png](images/TugasApkom3&4Jihan25030630113-041.png)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$![images/TugasApkom3&4Jihan25030630113-043.png](images/TugasApkom3&4Jihan25030630113-043.png)

![images/TugasApkom3&4Jihan25030630113-044.png](images/TugasApkom3&4Jihan25030630113-044.png)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


$$\frac{\left(2\,x-1\right)^4}{x+2}$$![images/TugasApkom3&4Jihan25030630113-046.png](images/TugasApkom3&4Jihan25030630113-046.png)

![images/TugasApkom3&4Jihan25030630113-047.png](images/TugasApkom3&4Jihan25030630113-047.png)

\>function f(x) &= x^3-x; $&f(x)


$$x^3-x$$Dengan &amp;= fungsi bersifat simbolik, dan dapat digunakan dalam ekspresi simbolik lainnya.


\>$&integrate(f(x),x)


$$\frac{x^4}{4}-\frac{x^2}{2}$$Dengan := fungsi bersifat numerik. Contoh yang baik adalah integral tentu seperti


yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi tersebut dengan kata kunci "map", fungsi itu
dapat digunakan untuk vektor x. Secara internal, fungsi dipanggil sekali untuk setiap
nilai x, dan hasilnya disimpan dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai default untuk parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, parameter yang ditetapkan juga dapat digunakan.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin menggunakan fungsi untuk vektor di satu tempat, dan untuk
elemen individual di tempat lain. Hal ini dimungkinkan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$y^2-x\,y+y+x^2$$![images/TugasApkom3&4Jihan25030630113-051.png](images/TugasApkom3&4Jihan25030630113-051.png)

Fungsi simbolik seperti itu dapat digunakan untuk variabel simbolik.


Namun fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Ada pula fungsi yang murni simbolik, yang tidak dapat digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$0$$![images/TugasApkom3&4Jihan25030630113-053.png](images/TugasApkom3&4Jihan25030630113-053.png)

Namun tentu saja fungsi tersebut dapat digunakan dalam ekspresi simbolik atau dalam
definisi fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$Ringkasnya


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi yang murni simbolik.


# Menyelesaikan Ekspresi

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana satu variabel, kita dapat menggunakan fungsi
solve(). Fungsi ini memerlukan nilai awal untuk memulai pencarian. Secara internal,
solve() menggunakan metode secant (garis potong).


\>solve("x^2-2",1)


    1.41421356237

Cara ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.


\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,  a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-5\right)-a\,e} , y=\frac{c  \,\left(d-5\right)}{b\,\left(d-5\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$Sekarang kita mencari titik di mana polinomial bernilai 2. Pada solve(), nilai target
default y=0 dapat diubah dengan variabel yang ditetapkan.
Kita gunakan y=2 dan memeriksanya dengan mengevaluasi polinomial pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik menghasilkan daftar solusi. Kita
menggunakan solver simbolik solve() yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$Cara termudah untuk mendapatkan nilai numeriknya adalah dengan mengevaluasi solusi
tersebut secara numerik seperti ekspresi biasa.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan solusi secara simbolik dalam ekspresi lain, cara termudah adalah
dengan "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$0$$![images/TugasApkom3&4Jihan25030630113-062.png](images/TugasApkom3&4Jihan25030630113-062.png)

Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan vektor persamaan
dan solver simbolik solve(). Jawabannya berupa daftar dari daftar persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  ,   \left[ x=0 , y=2 \right]  \right] $$Fungsi f() dapat melihat variabel global. Namun sering kali kita ingin menggunakan
parameter lokal.


dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara untuk meneruskan parameter tambahan ke f() adalah menggunakan daftar
(list) yang berisi nama fungsi dan parameternya (cara lainnya adalah parameter titik
koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Cara ini juga berlaku untuk ekspresi. Namun dalam hal itu, elemen daftar bernama harus
digunakan. (Keterangan lebih lanjut tentang daftar ada pada tutorial tentang sintaks
EMT).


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


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1   \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0   \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)   \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9   \right] $$# Bahasa Matriks

Dokumentasi inti EMT memuat pembahasan rinci tentang bahasa matriks Euler.


Vektor dan matriks dimasukkan dengan kurung siku, elemen dipisahkan dengan koma, dan
baris dipisahkan dengan titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks dinyatakan dengan tanda titik.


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

Inti dari bahasa matriks adalah bahwa semua fungsi dan operator bekerja elemen demi
elemen.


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

Ini bukan perkalian matriks, melainkan perkalian elemen demi elemen. Hal yang sama
berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operan adalah vektor atau skalar, operan tersebut diperluas dengan
cara yang wajar.


\>2\*A


                2             4 
                6             8 

Misalnya, jika operannya adalah vektor kolom, elemen-elemennya diterapkan pada semua
baris A.


\>[1,2]\*A


                1             4 
                3             8 

Jika operannya vektor baris, vektor tersebut diterapkan pada semua kolom A.


\>A\*[2,3]


                2             6 
                6            12 

Kita dapat membayangkan perkalian ini seolah-olah vektor baris v digandakan hingga
membentuk matriks yang berukuran sama dengan A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor yang satu vektor baris dan yang lain vektor
kolom. Kita hitung i*j untuk i,j dari 1 sampai 5. Triknya adalah mengalikan 1:5 dengan
transposnya. Bahasa matriks Euler secara otomatis membuat tabel nilai.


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

Misalnya, kita dapat menghitung banyaknya elemen yang memenuhi suatu kondisi dengan
fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti "==", yang memeriksa kesamaan.


Kita mendapatkan vektor berisi 0 dan 1, di mana 1 berarti benar.


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor seperti itu, "nonzeros" memilih elemen-elemen yang tidak nol.


Dalam kasus ini, kita mendapatkan indeks semua elemen yang lebih besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan nilai-nilai
yang bersesuaian di t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua kuadrat dari bilangan 1 sampai 1000 yang bersisa
5 modulo 11 dan bersisa 3 modulo 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat. Secara internal EMT
memakai bilangan floating point presisi ganda (double). Namun, EMT sering kali sangat
berguna.


Kita dapat memeriksa keprimaan. Mari kita cari tahu berapa banyak kuadrat ditambah 1
yang merupakan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya berfungsi untuk vektor. Untuk matriks, ada mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi ini mengembalikan indeks elemen-elemen yang tidak nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk mengatur elemen-elemen menjadi suatu nilai.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat mengatur elemen-elemen pada indeks tersebut menjadi entri
dari matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Dan kita juga dapat mengambil elemen-elemen tersebut dalam bentuk vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah extrema, yang mengembalikan nilai minimum dan maksimum
pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakannya untuk mengambil nilai maksimum pada setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Tentu saja, ini sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Namun dengan mget(), kita dapat mengambil indeks dan menggunakan informasi ini untuk
mengambil elemen pada posisi yang sama dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lainnya (Membangun Matriks)

Untuk membangun matriks, kita dapat menumpuk satu matriks di atas matriks lainnya.
Jika keduanya tidak memiliki jumlah kolom yang sama, matriks yang lebih pendek akan
diisi dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menempelkan matriks ke sisi matriks lain secara
berdampingan, jika keduanya memiliki jumlah baris yang sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika jumlah barisnya tidak sama, matriks yang lebih pendek diisi dengan 0.


Ada satu pengecualian untuk aturan ini. Bilangan real yang ditempelkan pada matriks
akan digunakan sebagai kolom yang diisi dengan bilangan real tersebut.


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

Tujuan utamanya adalah menafsirkan vektor ekspresi untuk vektor kolom.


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

Untuk vektor, ada length().


\>length(2:10)


    9

Ada banyak fungsi lain yang membangkitkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Fungsi ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan vektor dengan
bilangan selain 1, gunakan cara berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks bilangan acak juga dapat dibangkitkan dengan random (distribusi seragam) atau
normal (distribusi Gauß).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut fungsi lain yang berguna, yang menyusun ulang elemen-elemen suatu matriks
menjadi matriks lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan fungsi ini dan fungsi dup untuk menulis
fungsi rep(), yang mengulang suatu vektor sebanyak n kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menggandakan elemen-elemen suatu vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau kolom suatu matriks. Artinya,
fungsi flipx() membalik secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler memiliki rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus drop(v,i) menghapus elemen-elemen dengan indeks pada i dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i pada drop(v,i) merujuk pada indeks elemen di v, bukan nilai
elemennya. Jika Anda ingin menghapus elemen berdasarkan nilainya, Anda perlu mencari
elemen tersebut terlebih dahulu. Fungsi indexof(v,x) dapat digunakan untuk mencari
elemen x pada vektor v yang terurut.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang Anda lihat, tidak masalah menyertakan indeks di luar jangkauan (seperti
0), indeks ganda, atau indeks yang tidak terurut.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Ada beberapa fungsi khusus untuk mengatur diagonal atau membangkitkan matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian kita atur diagonal bawah (-1) menjadi 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A. Kita mendapatkan matriks baru sebagai
hasil setdiag().


Berikut fungsi yang mengembalikan matriks tridiagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal suatu matriks juga dapat diambil dari matriks tersebut. Sebagai demonstrasi,
kita susun ulang vektor 1:9 menjadi matriks 3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengambil diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Misalnya, kita dapat membagi matriks dengan diagonalnya. Bahasa matriks memastikan
bahwa vektor kolom d diterapkan pada matriks baris demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi di Euler juga berlaku untuk masukan matriks dan vektor, selama hal
itu masuk akal.


Misalnya, fungsi sqrt() menghitung akar kuadrat semua elemen vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Jadi Anda dapat dengan mudah membuat tabel nilai. Ini adalah salah satu cara
menggambar grafik fungsi (alternatifnya menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan ini dan operator titik dua a:delta:b, vektor nilai fungsi dapat dibangkitkan
dengan mudah.


Pada contoh berikut, kita membangkitkan vektor nilai t[i] dengan jarak 0.1 dari -1
sampai 1. Kemudian kita membangkitkan vektor nilai fungsi


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara yang wajar.


Misalnya, vektor kolom dikali vektor baris diperluas menjadi matriks jika suatu
operator diterapkan. Pada contoh berikut, v' adalah vektor yang ditranspos (vektor
kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa ini sangat berbeda dari perkalian matriks. Perkalian matriks
dinyatakan dengan tanda titik "." di EMT.


\>(1:5).(1:5)'


    55

Secara default, vektor baris dicetak dalam format ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menyatakan perkalian matriks, dan A' menyatakan
transpos. Matriks 1x1 dapat digunakan seperti bilangan real.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentranspos matriks, kita menggunakan tanda apostrof.


\>v=1:4; v'


                1 
                2 
                3 
                4 

Jadi kita dapat menghitung matriks A dikali vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v masih berupa vektor baris. Jadi v'.v berbeda dari v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat norma v untuk vektor baris v. Hasilnya berupa vektor 1x1, yang
bekerja seperti bilangan real.


\>v.v'


    30

Ada pula fungsi norm (beserta banyak fungsi Aljabar Linear lainnya).


\>norm(v)^2


    30

Operator dan fungsi mengikuti bahasa matriks Euler.


Berikut ringkasan aturannya.


* 
Fungsi yang diterapkan pada vektor atau matriks diterapkan pada setiap elemen.


* 
Operator yang bekerja pada dua matriks berukuran sama diterapkan secara berpasangan pada elemen-elemen matriks tersebut.


* 
Jika kedua matriks berdimensi berbeda, keduanya diperluas dengan cara yang masuk akal sehingga berukuran sama.


Misalnya, nilai skalar dikali vektor mengalikan nilai tersebut dengan setiap elemen
vektor. Atau matriks dikali vektor (dengan *, bukan .) memperluas vektor ke ukuran
matriks dengan menggandakannya.


Berikut kasus sederhana dengan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut kasus yang lebih rumit. Vektor baris dikali vektor kolom memperluas keduanya
dengan penggandaan.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa hasilkali skalar menggunakan perkalian matriks, bukan *!


\>v.v'


    14

Ada banyak fungsi untuk matriks. Kami berikan daftar singkat. Anda sebaiknya membaca
dokumentasi untuk keterangan lebih lanjut tentang perintah-perintah ini.


  sum,prod menghitung jumlah dan hasil kali baris-baris  
  cumsum,cumprod melakukan hal yang sama secara kumulatif  
  menghitung nilai ekstrem setiap baris  
  extrema mengembalikan vektor berisi informasi ekstrem  
  diag(A,i) mengembalikan diagonal ke-i  
  setdiag(A,i,v) mengatur diagonal ke-i  
  id(n) matriks identitas  
  det(A) determinan  
  charpoly(A) polinomial karakteristik  
  eigenvalues(A) nilai-nilai eigen  

\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : membangkitkan vektor baris dengan jarak yang sama, dengan ukuran langkah
yang bersifat opsional.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, ada operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen matriks dirujuk dengan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] adalah elemen ke-i vektor. Untuk matriks, ini
mengembalikan seluruh baris ke-i matriks.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris berisi indeks. Tanda : menyatakan semua indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk : adalah menghilangkan indeks sama sekali.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses seolah-olah elemen
vektor.


\>A{4}


    4

Matriks juga dapat diratakan (flatten) dengan fungsi redim(). Hal ini
diimplementasikan pada fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita kembali ke format default, dan
menghitung tabel nilai sinus dan kosinus. Perhatikan bahwa sudut dinyatakan dalam
radian secara default.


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

Sekarang kita tambahkan kolom ke matriks.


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

Dengan bahasa matriks, kita dapat membangkitkan beberapa tabel dari beberapa fungsi
sekaligus.


Pada contoh berikut, kita menghitung t[j]^i untuk i dari 1 sampai n. Kita mendapatkan
matriks yang setiap barisnya adalah tabel t^i untuk satu nilai i. Artinya, matriks
tersebut memiliki elemen


Fungsi yang tidak bekerja untuk masukan vektor perlu "divektorkan". Hal ini dapat
dicapai dengan kata kunci "map" pada definisi fungsi. Dengan demikian fungsi akan
dievaluasi untuk setiap elemen parameter vektor.


Integrasi numerik integrate() hanya bekerja untuk batas interval skalar. Jadi kita
perlu memvektorkannya.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" memvektorkan fungsi. Fungsi sekarang akan bekerja untuk vektor
bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Submatriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris penuh dari matriks.


\>A[2]


    [4,  5,  6]

Pada vektor baris atau kolom, ini mengembalikan satu elemen vektor.


\>v=1:3; v[2]


    2

Untuk memastikan Anda mendapatkan baris pertama untuk matriks 1xn maupun mxn, tentukan
semua kolom dengan indeks kedua yang kosong.


\>A[2,]


    [4,  5,  6]

Jika indeksnya berupa vektor indeks, Euler akan mengembalikan baris-baris matriks yang
bersesuaian.


Di sini kita ingin baris pertama dan kedua dari A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengurutkan ulang A menggunakan vektor indeks. Tepatnya, di sini
kita tidak mengubah A, melainkan menghitung versi A yang sudah disusun ulang.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik indeks juga berlaku untuk kolom.


Contoh ini memilih semua baris A dan kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai singkatan, ":" menyatakan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Sebagai alternatif, biarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir dari A.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen-elemen A dengan memberikan nilai pada submatriks A.
Perintah ini benar-benar mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat memberikan nilai pada satu baris A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat memberikan nilai pada submatriks jika ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa cara singkat diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: indeks di luar batas mengembalikan matriks kosong atau pesan galat,
bergantung pada pengaturan sistem. Defaultnya adalah pesan galat. Namun ingat bahwa
indeks negatif dapat digunakan untuk mengakses elemen matriks dengan menghitung dari
belakang.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Pengurutan dan Pengacakan

Fungsi sort() mengurutkan vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks vektor yang terurut pada vektor aslinya. Hal
ini dapat digunakan untuk menyusun ulang vektor lain dengan cara yang sama.


Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks tersebut memuat urutan yang benar untuk v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Hal ini juga berlaku untuk vektor string.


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

Seperti yang Anda lihat, posisi entri ganda agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique mengembalikan daftar terurut dari elemen-elemen unik suatu vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Hal ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem jarang (sparse),
atau masalah regresi.


Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss, matriks invers, atau
linear fit. Operator A\b menggunakan versi algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita bangkitkan matriks 200x200 dan jumlah baris-barisnya.
Kemudian kita selesaikan Ax=b menggunakan matriks invers. Kita mengukur galat sebagai
simpangan maksimum semua elemen dari 1, yang tentu saja merupakan solusi yang benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki solusi, linear fit meminimalkan norma galat Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik

Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan untuk masalah
aljabar linear sederhana seperti ini. Kita dapat mendefinisikan matriks untuk Euler
dan Maxima dengan &amp;:=, lalu menggunakannya dalam ekspresi simbolik. Bentuk [...] yang
biasa untuk mendefinisikan matriks dapat digunakan di Euler untuk mendefinisikan
matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$\left(a-1\right)^2\,\left(a+2\right)$$![images/TugasApkom3&4Jihan25030630113-079.png](images/TugasApkom3&4Jihan25030630113-079.png)

\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1  }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -  \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$Seperti semua variabel simbolik, matriks-matriks ini dapat digunakan dalam ekspresi
simbolik lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3  }{2} \right] $$![images/TugasApkom3&4Jihan25030630113-083.png](images/TugasApkom3&4Jihan25030630113-083.png)

Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa vektor yang berisi
dua vektor: nilai-nilai eigen dan multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Untuk mengambil vektor eigen tertentu diperlukan pengindeksan yang cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]    \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[   \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi secara numerik di Euler seperti ekspresi simbolik
lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Pada ekspresi simbolik, gunakan with.


\>$&A with [a=4,b=5]


$$\begin{pmatrix}1 & 4 \\ 5 & 2 \\ \end{pmatrix}$$Akses ke baris matriks simbolik bekerja seperti pada matriks numerik.


\>$&A[1]


$$\left[ 1 , a \right] $$Ekspresi simbolik dapat memuat penetapan nilai. Dan hal itu mengubah matriks A.


\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$Ada fungsi simbolik di Maxima untuk membuat vektor dan matriks. Untuk itu, rujuklah
dokumentasi Maxima atau tutorial tentang Maxima di EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\   \end{pmatrix}$$![images/TugasApkom3&4Jihan25030630113-091.png](images/TugasApkom3&4Jihan25030630113-091.png)

Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi lebih lanjut
tentang Maxima, lihat pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi xinv() yang andal, yang berusaha lebih keras dan
mendapatkan hasil yang lebih eksak.


Perhatikan bahwa dengan &amp;:= matriks B telah didefinisikan sebagai simbolik pada
ekspresi simbolik dan sebagai numerik pada ekspresi numerik. Jadi kita dapat
menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Misalnya, nilai eigen A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolik. Lihat tutorial tentang Maxima untuk keterangan lebih lanjut.


\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}   , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah string yang memuat ekspresi. Jika kita ingin mendefinisikan
suatu nilai baik untuk ekspresi simbolik maupun ekspresi numerik, kita harus
menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih ada perbedaan antara bentuk numerik dan simbolik. Ketika matriks dipindahkan ke
bentuk simbolik, hampiran pecahan akan digunakan untuk bilangan real.


\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$Untuk menghindarinya, ada fungsi "mxmset(variabel)".


\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$Maxima juga dapat menghitung dengan bilangan floating point, bahkan dengan bilangan
floating point besar (big float) dengan 32 digit. Namun evaluasinya jauh lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.414213562373095$$![images/TugasApkom3&4Jihan25030630113-096.png](images/TugasApkom3&4Jihan25030630113-096.png)

Ketelitian bilangan floating point besar dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi simbolik mana pun dengan "@var".


Perhatikan bahwa hal ini hanya diperlukan jika variabel tersebut didefinisikan dengan
":=" atau "=" sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$# Demo - Suku Bunga

Berikut ini, kita menggunakan Euler Math Toolbox (EMT) untuk menghitung suku bunga.
Kita melakukannya secara numerik dan simbolik untuk menunjukkan bagaimana Euler dapat
dipakai menyelesaikan masalah kehidupan nyata.


Misalkan Anda memiliki modal awal 5000 (katakanlah dalam dolar).


\>K=5000


    5000

Sekarang kita asumsikan suku bunga 3% per tahun. Mari kita tambahkan satu bunga
sederhana dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga memahami sintaks berikut.


\>K+K\*3%


    5150

Namun lebih mudah menggunakan faktor


\>q=1+3%, K\*q


    1.03
    5150

Untuk 10 tahun, kita cukup mengalikan faktor-faktornya dan mendapatkan nilai akhir
dengan bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan kita, kita dapat mengatur format menjadi 2 digit di belakang titik
desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak hasil yang dibulatkan ke 2 digit dalam sebuah kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1 sampai ke-9? Untuk
ini, bahasa matriks Euler sangat membantu. Anda tidak perlu menulis perulangan, cukup
ketik


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama, ekspresi 0:10 mengembalikan vektor bilangan
bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian semua operator dan fungsi di Euler dapat diterapkan pada vektor elemen demi
elemen. Jadi


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

adalah vektor faktor q^0 sampai q^10. Vektor ini dikalikan dengan K, dan kita
mendapatkan vektor nilai.


\>VK=K\*q^(0:10);


Tentu saja, cara yang realistis untuk menghitung bunga ini adalah membulatkan ke sen
terdekat setelah setiap tahun. Mari kita tambahkan fungsi untuk itu.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil, dengan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n, dan kita harus melakukan
perulangan sepanjang tahun. Euler menyediakan banyak solusi untuk ini.


Cara termudah adalah fungsi iterate, yang mengiterasi suatu fungsi sebanyak beberapa
kali.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat mencetaknya dengan cara yang ramah, menggunakan format kita dengan tempat
desimal tetap.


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

Untuk mengambil elemen tertentu dari vektor, kita menggunakan indeks dalam kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Mengejutkannya, kita juga dapat menggunakan vektor indeks. Ingat bahwa 1:3
menghasilkan vektor [1,2,3].


Mari kita bandingkan elemen terakhir dari nilai yang dibulatkan dengan nilai penuhnya.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Selisihnya sangat kecil.


# Menyelesaikan Persamaan

Sekarang kita ambil fungsi yang lebih lanjut, yang menambahkan sejumlah uang tertentu
setiap tahun.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan q atau R pada definisi fungsi. Hanya ketika kita
menjalankan perintahnya, kita harus menentukan nilai-nilai tersebut. Kita pilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita mengambil jumlah yang sama setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita melihat bahwa uangnya berkurang. Jelas, jika kita hanya mendapat bunga 150 pada
tahun pertama, tetapi mengambil 200, kita kehilangan uang setiap tahun.


Bagaimana kita menentukan berapa tahun uang tersebut akan bertahan? Kita harus menulis
perulangan untuk ini. Cara termudah adalah mengiterasi cukup lama.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan bahasa matriks, kita dapat menentukan nilai negatif pertama dengan cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya adalah nonzeros(VKR&lt;0) mengembalikan vektor indeks i di mana VKR[i]&lt;0, dan
min menghitung indeks minimumnya.


Karena vektor selalu dimulai dengan indeks 1, jawabannya adalah 47 tahun.


Fungsi iterate() memiliki satu trik lagi. Fungsi ini dapat menerima kondisi akhir
sebagai argumen. Kemudian fungsi ini akan mengembalikan nilai dan banyaknya iterasi.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih terbuka. Misalkan kita tahu bahwa
nilainya 0 setelah 50 tahun. Berapa suku bunganya?


Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di bawah, kita akan
menurunkan rumus yang diperlukan. Kemudian Anda akan melihat bahwa tidak ada rumus
mudah untuk suku bunga. Namun untuk sekarang, kita menargetkan solusi numerik.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi sebanyak n kali.
Kita tambahkan semua parameter ke fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Iterasinya sama seperti di atas


Namun kita tidak lagi menggunakan nilai global R dalam ekspresi kita. Fungsi seperti
iterate() memiliki trik khusus di Euler. Anda dapat meneruskan nilai variabel dalam
ekspresi sebagai parameter titik koma. Dalam kasus ini P dan R.


Selain itu, kita hanya tertarik pada nilai terakhir. Jadi kita ambil indeks [-1].


Mari kita coba uji.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan masalah kita.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutin solve menyelesaikan ekspresi=0 untuk variabel x. Jawabannya adalah 3.15% per
tahun. Kita ambil nilai awal 3% untuk algoritma. Fungsi solve() selalu memerlukan
nilai awal.


Kita dapat menggunakan fungsi yang sama untuk menyelesaikan pertanyaan berikut: Berapa
banyak yang dapat kita ambil per tahun agar modal awal habis setelah 20 tahun dengan
asumsi suku bunga 3% per tahun.


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa kita tidak dapat menyelesaikan untuk banyaknya tahun, karena fungsi
kita mengasumsikan n sebagai bilangan bulat.


## Solusi Simbolik Masalah Suku Bunga

Kita dapat menggunakan bagian simbolik Euler untuk mempelajari masalah ini. Pertama
kita definisikan fungsi onepay() secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


$$R+q\,K$$Sekarang kita dapat mengiterasikannya.


\>$&op(op(op(op(K)))), $&expand(%)


$$q^3\,R+q^2\,R+q\,R+R+q^4\,K$$![images/TugasApkom3&4Jihan25030630113-100.png](images/TugasApkom3&4Jihan25030630113-100.png)

Kita melihat suatu pola. Setelah n periode kita memiliki


Rumus tersebut adalah rumus deret geometri, yang dikenal oleh Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


$$\sum_{k=0}^{n-1}{q^{k}}=\frac{q^{n}-1}{q-1}$$Ini agak rumit. Jumlah tersebut dievaluasi dengan penanda "simpsum" untuk
menyederhanakannya menjadi hasil bagi.


Mari kita buat fungsi untuk ini.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K  \,\left(\frac{P}{100}+1\right)^{n}$$Fungsi ini melakukan hal yang sama seperti fungsi f kita sebelumnya. Namun lebih
efektif.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita dapat menggunakannya untuk menanyakan waktu n. Kapan modal kita habis?
Tebakan awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini menyatakan bahwa nilainya akan negatif setelah 21 tahun.


Kita juga dapat menggunakan sisi simbolik Euler untuk menghitung rumus pembayaran.


Misalkan kita memperoleh pinjaman sebesar K, dan membayar n kali cicilan sebesar R
(dimulai setelah tahun pertama) dengan sisa utang Kn (pada saat pembayaran terakhir).
Rumusnya jelas


\>equ &= fs(K,R,P,n)=Kn; $&equ


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K  \,\left(\frac{P}{100}+1\right)^{n}={\it Kn}$$Biasanya rumus ini dinyatakan dalam bentuk


\>equ &= (equ with P=100\*i); $&equ


$$\frac{\left(\left(i+1\right)^{n}-1\right)\,R}{i}+\left(i+1\right)^{  n}\,K={\it Kn}$$Kita dapat menyelesaikan untuk cicilan R secara simbolik.


\>$&solve(equ,R)


$$\left[ R=\frac{i\,{\it Kn}-i\,\left(i+1\right)^{n}\,K}{\left(i+1  \right)^{n}-1} \right] $$Seperti yang Anda lihat dari rumus tersebut, fungsi ini menghasilkan galat floating
point untuk i=0. Namun Euler tetap menggambarnya.


Tentu saja, kita memiliki limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


$$\lim_{x\rightarrow 0}{R\left(5000 , 0 , x , 10\right)}$$Jelas bahwa tanpa bunga kita harus membayar kembali 10 cicilan sebesar 500.


Persamaan tersebut juga dapat diselesaikan untuk n. Tampilannya lebih bagus jika kita
menerapkan sedikit penyederhanaan.


\>fn &= solve(equ,n) | ratsimp; $&fn


$$\left[ n=\frac{\log \left(\frac{R+i\,{\it Kn}}{R+i\,K}\right)}{  \log \left(i+1\right)} \right] $$# Catatan Mahasiswa

Nama : Jihan Nafisa Azzahra
NIM  : 25030630113


Catatan: seluruh teks bahasa Inggris pada notebook ini telah diterjemahkan ke bahasa Indonesia.
Bagian di bawah ini (uraian materi, grafik, dan latihan) ditambahkan setelah tutorial.


# Uraian Materi (Teori) Aljabar

Bagian ini merangkum teori Aljabar yang berkaitan dengan perhitungan pada notebook
ini, mengikuti urutan topik pada berkas latihan (Bab R, Bab 3, dan Bab 4 buku Aljabar
dan Trigonometri). Rumus dan definisi disusun ulang dalam bahasa Indonesia berdasarkan
materi standar Aljabar, Kalkulus, dan Trigonometri. Setiap subtopik dilanjutkan dengan
contoh perhitungan memakai EMT.


## 1. Eksponen Bilangan Bulat dan Notasi Ilmiah

Untuk a tidak nol dan m, n bilangan bulat berlaku sifat-sifat eksponen berikut.


Notasi ilmiah menulis bilangan sebagai N x 10^k dengan 1 &lt;= N &lt; 10 dan k bilangan
bulat. Urutan operasi hitung: kurung, pangkat, perkalian/pembagian (dari kiri ke
kanan), kemudian penjumlahan/pengurangan.


Bunga majemuk dan rencana tabungan memakai eksponen. Jika modal P diinvestasikan
dengan suku bunga tahunan r yang dimajemukkan n kali per tahun selama t tahun, nilai
akhirnya adalah A = P(1+r/n)^(nt). Untuk setoran bulanan sebesar P selama t tahun,
jumlah tabungan adalah S = P[(1+r/12)^(12t) - 1]/(r/12).


## 2. Penjumlahan, Pengurangan, dan Perkalian Polinomial

Polinomial adalah jumlah suku-suku berbentuk c x^n dengan n bilangan cacah. Derajat
polinomial adalah pangkat tertinggi variabelnya. Penjumlahan dan pengurangan dilakukan
dengan menggabungkan suku-suku sejenis. Perkalian memakai sifat distributif. Hasil
kali istimewa yang sering dipakai adalah


## 3. Faktorisasi Polinomial

Faktorisasi adalah menulis polinomial sebagai hasil kali polinomial berderajat lebih
rendah. Langkahnya: (1) keluarkan faktor persekutuan terbesar, (2) periksa pola
selisih kuadrat, kuadrat sempurna, jumlah/selisih kubik, (3) faktorkan trinomial
dengan mencari dua bilangan yang hasil kali dan jumlahnya sesuai, (4) faktorkan dengan
pengelompokan untuk empat suku.


## 4. Ekspresi Rasional

Ekspresi rasional adalah hasil bagi dua polinomial. Domainnya adalah semua bilangan
real yang tidak membuat penyebut sama dengan nol. Untuk menyederhanakan, faktorkan
pembilang dan penyebut lalu coret faktor yang sama. Perkalian dilakukan dengan
mengalikan pembilang dan penyebut, pembagian dengan mengalikan kebalikan pembagi, dan
penjumlahan/pengurangan dengan menyamakan penyebut (KPK penyebut).


## 5. Bilangan Kompleks

Satuan imajiner i memenuhi i^2 = -1, sehingga akar kuadrat bilangan negatif ditulis
sqrt(-a) = i sqrt(a) untuk a positif. Bilangan kompleks berbentuk a + bi. Penjumlahan
dan pengurangan dilakukan pada bagian real dan imajiner secara terpisah, perkalian
memakai distributif dengan i^2 = -1, dan pembagian dilakukan dengan mengalikan
pembilang dan penyebut dengan sekawan penyebut.


## 6. Persamaan Kuadrat dan Persamaan Berbentuk Kuadrat

Persamaan kuadrat a x^2 + b x + c = 0 (a tidak nol) mempunyai akar-akar yang diberikan
oleh rumus kuadrat (rumus abc). Diskriminan D = b^2 - 4ac menentukan jenis akar: D &gt; 0
dua akar real berbeda, D = 0 satu akar real (kembar), D &lt; 0 dua akar imajiner
(kompleks sekawan).


Persamaan berbentuk kuadrat, misalnya x^4 - 3x^2 + 2 = 0 atau x - 3 sqrt(x) - 4 = 0,
diselesaikan dengan substitusi u = x^2 atau u = sqrt(x) sehingga menjadi persamaan
kuadrat dalam u. Setelah itu, nilai x dicari kembali dan solusi yang diperoleh harus
diperiksa (terutama untuk persamaan dengan akar).


## 7. Pembagian Polinomial, Pembagian Sintetik, Teorema Sisa dan Teorema Faktor

Untuk polinomial P(x) dan pembagi d(x), terdapat hasil bagi Q(x) dan sisa R(x) dengan
P(x) = d(x) Q(x) + R(x) dan derajat R lebih kecil daripada derajat d. Jika pembagi
berbentuk x - c, pembagian dapat dilakukan dengan cara sintetik (Horner). Teorema
Sisa: sisa pembagian P(x) oleh x - c adalah P(c). Teorema Faktor: x - c adalah faktor
P(x) jika dan hanya jika P(c) = 0, yaitu c adalah akar (nol) polinomial tersebut.


## 8. Grafik Fungsi

Grafik fungsi kuadrat f(x) = a x^2 + b x + c berbentuk parabola dengan titik puncak di
x = -b/(2a); parabola terbuka ke atas jika a &gt; 0 dan ke bawah jika a &lt; 0. Titik potong
dengan sumbu x adalah akar persamaan f(x) = 0. Grafik polinomial berderajat n memotong
sumbu x paling banyak di n titik dan perilaku ujungnya ditentukan oleh suku berpangkat
tertinggi. Fungsi rasional dapat memiliki asimtot tegak di akar penyebut (yang bukan
akar pembilang) dan asimtot datar atau miring bergantung pada derajat pembilang dan
penyebut.


# Menggambar Kurva dan Grafik Fungsi dengan EMT

Perintah plot2d digunakan untuk menggambar grafik. Ekspresi diberikan dalam bentuk
string dengan variabel x, diikuti batas interval. Parameter &gt;points menggambar titik,
&gt;add menambahkan gambar ke grafik sebelumnya, dan grid=... mengatur kotak. Grafik pada
dokumen Word dibuat dengan cara yang setara dengan perintah plot2d berikut.


## Grafik 1: Fungsi kuadrat f(x) = x^2 - 2x - 15 (Latihan 3.2 No. 37)

\>plot2d("x^2-2\*x-15",-5,7); ...  
\>   plot2d([-3,5,1],[0,0,-16],\>points,\>add,color=red); ...  
\>   labelbox("f(x)=x^2-2x-15"):


![images/TugasApkom3&4Jihan25030630113-108.png](images/TugasApkom3&4Jihan25030630113-108.png)

\>$&solve(x^2-2\*x-15=0,x)


$$\left[ x=-3 , x=5 \right] $$Parabola terbuka ke atas karena a = 1 positif. Titik potong dengan sumbu x adalah (-3,
0) dan (5, 0), sesuai akar yang diperoleh. Titik puncak berada di x = -b/(2a) = 1
dengan nilai f(1) = -16, yaitu nilai minimum fungsi. Sumbu simetri parabola adalah
garis x = 1.


[Gambar] Grafik f(x) = x^2 - 2x - 15 beserta akar dan titik puncak.


## Grafik 2: Polinomial derajat 4 (Latihan 4.3 No. 1)

\>$&factor(x^4-6\*x^3+x^2+24\*x-20)


$$\left(x-5\right)\,\left(x-2\right)\,\left(x-1\right)\,\left(x+2  \right)$$\>plot2d("x^4-6\*x^3+x^2+24\*x-20",-3,6,-60,60); ...  
\>   plot2d([-2,1,2,5],[0,0,0,0],\>points,\>add,color=red):


![images/TugasApkom3&4Jihan25030630113-111.png](images/TugasApkom3&4Jihan25030630113-111.png)

Faktorisasi menunjukkan empat akar real, yaitu -2, 1, 2, dan 5. Karena derajatnya
genap dan koefisien utamanya positif, kedua ujung grafik naik ke atas. Grafik memotong
sumbu x tepat di keempat akar tersebut. Hasil ini sesuai dengan Teorema Faktor: x - 2
adalah faktor, sedangkan x + 1 dan x + 5 bukan faktor (lihat Soal 1 pada Latihan 4.3
di bawah).


[Gambar] Grafik f(x) = x^4 - 6x^3 + x^2 + 24x - 20 dengan empat akar real.


## Grafik 3: Fungsi rasional (Latihan R.6 No. 39)

\>plot2d("x/(x^2-x-20)",-8,9,-6,6):


![images/TugasApkom3&4Jihan25030630113-112.png](images/TugasApkom3&4Jihan25030630113-112.png)

Penyebut bernilai nol di x = -4 dan x = 5, sehingga grafik memiliki dua asimtot tegak
di garis x = -4 dan x = 5 dan fungsi tidak terdefinisi di sana (domain: semua bilangan
real kecuali -4 dan 5). Karena derajat pembilang lebih kecil daripada derajat
penyebut, asimtot datarnya adalah y = 0. Grafik memotong sumbu di titik asal (0, 0).
Pada gambar di bawah, tepi gambar dibatasi pada -6 &lt;= y &lt;= 6 agar bentuk di dekat
asimtot tetap terbaca.


[Gambar] Grafik g(x) = x/(x^2 - x - 20) dengan asimtot tegak x = -4 dan x = 5.


## Grafik 4: Persamaan berbentuk kuadrat (Latihan 3.2 No. 79)

\>plot2d("x^4-3\*x^2+2",-2,2); ...  
\>   plot2d([-sqrt(2),-1,1,sqrt(2)],[0,0,0,0],\>points,\>add,color=red):


![images/TugasApkom3&4Jihan25030630113-113.png](images/TugasApkom3&4Jihan25030630113-113.png)

Dengan substitusi u = x^2 diperoleh u^2 - 3u + 2 = 0, sehingga u = 1 atau u = 2. Jadi
x = -1, 1, -sqrt(2), sqrt(2). Grafik h(x) simetris terhadap sumbu y (fungsi genap) dan
memotong sumbu x di keempat titik tersebut. Terdapat maksimum lokal di x = 0 dengan
nilai 2, serta dua minimum di x = +-sqrt(3/2) (sekitar +-1,225) dengan nilai -1/4.


[Gambar] Grafik h(x) = x^4 - 3x^2 + 2 dengan empat akar real.


## Grafik 5: Tabungan bulanan (Latihan R.2 No. 97)

\>t=0:1:27; S=250\*((1+0.05/12)^(12\*t)-1)/(0.05/12); ...  
\>   plot2d(t,S,\>points); plot2d(t,S,\>add):


![images/TugasApkom3&4Jihan25030630113-114.png](images/TugasApkom3&4Jihan25030630113-114.png)

Grafik menunjukkan pertumbuhan tabungan selama 27 tahun dengan setoran 250 per bulan
dan bunga 5% per tahun yang dimajemukkan bulanan. Kurvanya naik dan melengkung ke atas
(cembung) karena pertumbuhan eksponensial: bunga dihitung dari saldo yang terus
bertambah. Pada t = 27 saldo mencapai sekitar 170.797,30, sedangkan total setoran
hanya 250 x 12 x 27 = 81.000.


[Gambar] Pertumbuhan tabungan S(t) untuk setoran bulanan 250 dengan bunga 5% per
tahun.


# Penyelesaian Soal-soal Latihan Aljabar dengan EMT

Berikut penyelesaian soal-soal Aljabar yang Anda blok pada berkas
AlgebraExcercises.pdf. Dari setiap latihan dipilih sedikitnya lima soal. Hasil
simbolik ditampilkan dengan format LaTeX memakai $&amp;. Perintah perlu dijalankan satu
per satu di EMT untuk memastikan tampilan yang sama pada versi EMT Anda.


## Latihan R.2: Eksponen, Notasi Ilmiah, dan Urutan Operasi

Soal 49. Sederhanakan bentuk berikut.


\>$&((24\*a^10\*b^(-8)\*c^7)/(12\*a^6\*b^(-3)\*c^5))^(-5)


$$\frac{b^{25}}{32\,a^{20}\,c^{10}}$$Bagian dalam kurung disederhanakan menjadi 2a^4 c^2 / b^5 (koefisien 24/12 = 2,
a^(10-6), b^(-8+3) = b^(-5), c^(7-5)). Pangkat -5 dikenakan pada setiap faktor: 2^(-5)
= 1/32, a^(-20), b^(25), c^(-10).


Soal 50. Sederhanakan bentuk berikut.


\>$&((125\*p^12\*q^(-14)\*r^22)/(25\*p^8\*q^6\*r^(-15)))^(-4)


$$\frac{q^{80}}{625\,p^{16}\,r^{148}}$$Bagian dalam kurung menjadi 5 p^4 q^(-20) r^37. Dengan pangkat -4 diperoleh 5^(-4)
p^(-16) q^80 r^(-148), yaitu q^80/(625 p^16 r^148).


Soal 90. Hitunglah.


\>2^6\*2^(-3)/2^10/2^(-8)


           2.00 

Karena operasi dikerjakan dari kiri ke kanan: 2^6 x 2^(-3) = 2^3 = 8, lalu dibagi 2^10
menjadi 2^(-7), lalu dibagi 2^(-8) menjadi 2^1 = 2.


Soal 91. Hitunglah.


\>(4\*(8-6)^2-4\*3+2\*8)/(3^1+19^0)


           5.00 

Pembilang: 4(2)^2 - 12 + 16 = 16 - 12 + 16 = 20. Penyebut: 3 + 1 = 4. Hasilnya 20/4 =
5.


Soal 92. Hitunglah.


\>((4\*(8-6)^2+4)\*(3-2\*8))/(2^2\*(2^3+5))


          -5.00 

Pembilang: (16 + 4)(3 - 16) = 20 x (-13) = -260. Penyebut: 4 x 13 = 52. Hasilnya
-260/52 = -5.


Soal 97. James menabung 250 setiap bulan dengan bunga 5% per tahun (majemuk bulanan)
selama 27 tahun. Hitung saldo akhirnya.


\>P=250; r=0.05; t=27; S=P\*((1+r/12)^(12\*t)-1)/(r/12)


      170797.30 

Saldo yang terkumpul adalah sekitar 170.797,30. Jika dibulatkan ke sen, hasilnya
170797.30.


Soal 98. Kayla menabung 100 setiap bulan dengan bunga 4% per tahun (majemuk bulanan)
dari usia 25 sampai 65 tahun (t = 40). Hitung saldo akhirnya.


\>P=100; r=0.04; t=40; P\*((1+r/12)^(12\*t)-1)/(r/12)


      118196.13 

Saldo akhirnya sekitar 118.196,13, sedangkan total setoran hanya 100 x 480 = 48.000.


Soal 99. Berapa setoran bulanan agar tabungan mencapai 120.000 setelah 18 tahun dengan
bunga 3% per tahun (majemuk bulanan)?


\>S=120000; r=0.03; t=18; P=S\*(r/12)/((1+r/12)^(12\*t)-1)


         419.67 

Rumus tabungan diselesaikan untuk P. Setoran yang diperlukan sekitar 419,67 per bulan.


## Latihan R.3: Operasi pada Polinomial

Soal 12. Kurangkan polinomial.


\>$&expand((2\*x^4-3\*x^2+7\*x)-(5\*x^3+2\*x^2-3\*x+5))


$$2\,x^4-5\,x^3-5\,x^2+10\,x-5$$Tanda minus dibagikan ke setiap suku polinomial kedua, kemudian suku-suku sejenis
digabung: -3x^2 - 2x^2 = -5x^2 dan 7x + 3x = 10x.


Soal 17. Kalikan polinomial.


\>$&expand((a-b)\*(2\*a^3-a\*b+3\*b^2))


$$-3\,b^3+4\,a\,b^2-2\,a^3\,b-a^2\,b+2\,a^4$$Setiap suku pada (a - b) dikalikan ke tiga suku polinomial kedua, lalu suku sejenis
digabung: 3ab^2 dan ab^2 menjadi 4ab^2.


Soal 35. Kuadratkan binomial.


\>$&expand((2\*x^2-3\*y)^2)


$$9\,y^2-12\,x^2\,y+4\,x^4$$Memakai (A - B)^2 = A^2 - 2AB + B^2 dengan A = 2x^2 dan B = 3y.


Soal 43. Kalikan.


\>$&expand((2\*x+3\*y+4)\*(2\*x+3\*y-4))


$$9\,y^2+12\,x\,y+4\,x^2-16$$Berbentuk (A + 4)(A - 4) dengan A = 2x + 3y, sehingga hasilnya A^2 - 16 = 4x^2 + 12xy
+ 9y^2 - 16.


Soal 45. Kalikan.


\>$&expand((x+1)\*(x-1)\*(x^2+1))


$$x^4-1$$(x + 1)(x - 1) = x^2 - 1, kemudian (x^2 - 1)(x^2 + 1) = x^4 - 1.


Soal 46. Kalikan.


\>$&expand((y-2)\*(y+2)\*(y^2+4))


$$y^4-16$$Dengan cara yang sama: (y^2 - 4)(y^2 + 4) = y^4 - 16.


## Latihan R.4: Faktorisasi

Soal 31. Faktorkan.


\>$&factor(y^4-9\*y^3+14\*y^2)


$$\left(y-7\right)\,\left(y-2\right)\,y^2$$Faktor persekutuan y^2 dikeluarkan, sisanya y^2 - 9y + 14 = (y - 2)(y - 7) karena -2 x
-7 = 14 dan -2 + (-7) = -9.


Soal 37. Faktorkan.


\>$&factor(12\*x^2+11\*x+2)


$$\left(3\,x+2\right)\,\left(4\,x+1\right)$$Trinomial dengan koefisien utama bukan 1. Pasangan yang cocok adalah (3x + 2)(4x + 1):
suku tengah 3x + 8x = 11x.


Soal 54. Faktorkan selisih kuadrat.


\>$&factor(5\*x^2\*y-5\*y\*z^4)


$$-5\,y\,\left(z^2-x\right)\,\left(z^2+x\right)$$Faktor persekutuan 5y dikeluarkan, lalu x^2 - z^4 = (x - z^2)(x + z^2) sebagai selisih
kuadrat.


Soal 67. Faktorkan jumlah kubik.


\>$&factor(x^3+64)


$$\left(x+4\right)\,\left(x^2-4\,x+16\right)$$Memakai A^3 + B^3 = (A + B)(A^2 - AB + B^2) dengan A = x dan B = 4. Faktor kuadratnya
tidak dapat difaktorkan lagi atas bilangan real.


Soal 73. Faktorkan selisih kubik.


\>$&factor(3\*a^5-24\*a^2)


$$3\,\left(a-2\right)\,a^2\,\left(a^2+2\,a+4\right)$$Faktor persekutuan 3a^2 dikeluarkan sehingga tersisa a^3 - 8 = (a - 2)(a^2 + 2a + 4).


Soal 107. Faktorkan dengan pengelompokan.


\>$&factor(y^3-3\*y^2-4\*y+12)


$$\left(y-3\right)\,\left(y-2\right)\,\left(y+2\right)$$y^2(y - 3) - 4(y - 3) = (y - 3)(y^2 - 4) = (y - 3)(y - 2)(y + 2).


Soal 118. Faktorkan.


\>$&factor(x^4-37\*x^2+36)


$$\left(x-6\right)\,\left(x-1\right)\,\left(x+1\right)\,\left(x+6  \right)$$Dengan u = x^2: u^2 - 37u + 36 = (u - 1)(u - 36), sehingga (x^2 - 1)(x^2 - 36) = (x -
1)(x + 1)(x - 6)(x + 6).


Soal 132. Faktorkan.


\>$&factor(6\*(2\*p+q)^2-5\*(2\*p+q)-25)


$$\left(2\,q+4\,p-5\right)\,\left(3\,q+6\,p+5\right)$$Dengan u = 2p + q: 6u^2 - 5u - 25 = (2u - 5)(3u + 5). Substitusi kembali menghasilkan
(4p + 2q - 5)(6p + 3q + 5).


## Latihan R.6: Ekspresi Rasional

Soal 19. Kalikan dan sederhanakan.


\>$&factor(ratsimp((x^2+2\*x-35)/(3\*x^3-2\*x^2)\*(9\*x^3-4\*x)/(7\*x+49)))


$$\frac{\left(x-5\right)\,\left(3\,x+2\right)}{7\,x}$$Setiap pembilang dan penyebut difaktorkan: (x + 7)(x - 5), x^2(3x - 2), x(3x - 2)(3x +
2), 7(x + 7). Faktor (x + 7), x, dan (3x - 2) saling meniadakan, tersisa (x - 5)(3x +
2)/(7x).


Soal 21. Kalikan dan sederhanakan.


\>$&factor(ratsimp((a^2-a-6)/(a^2-7\*a+12)\*(a^2-2\*a-8)/(a^2-3\*a-10)))


$$\frac{a+2}{a-5}$$Faktor: (a - 3)(a + 2), (a - 3)(a - 4), (a - 4)(a + 2), (a - 5)(a + 2). Setelah faktor
yang sama dicoret tersisa (a + 2)/(a - 5).


Soal 26. Bagi dan sederhanakan.


\>$&factor(ratsimp((a^2-a-2)/(a^2-a-6)/((a^2-2\*a)/(2\*a+a^2))))


$$\frac{a+1}{a-3}$$Pembagian diubah menjadi perkalian dengan kebalikan. Setelah difaktorkan dan dicoret
diperoleh (a + 1)/(a - 3).


Soal 29. Bagi dan sederhanakan.


\>$&factor(ratsimp(((x-y)^2-z^2)/((x+y)^2-z^2)/((x-y+z)/(x+y-z))))


$$\frac{-z-y+x}{z+y+x}$$Selisih kuadrat: (x - y)^2 - z^2 = (x - y - z)(x - y + z) dan (x + y)^2 - z^2 = (x + y
- z)(x + y + z). Faktor (x - y + z) dan (x + y - z) saling meniadakan.


Soal 39. Kurangkan dan sederhanakan.


\>$&factor(ratsimp(y/(y^2-y-20)-2/(y+4)))


$$\frac{10-y}{\left(y-5\right)\,\left(y+4\right)}$$Penyebut pertama (y - 5)(y + 4), jadi KPK-nya (y - 5)(y + 4). Pembilang: y - 2(y - 5)
= -y + 10 = -(y - 10).


Soal 41. Jumlahkan dan sederhanakan.


\>$&factor(ratsimp(3/(x+y)+(x-5\*y)/(x^2-y^2)))


$$\frac{4\,\left(2\,y-x\right)}{\left(y-x\right)\,\left(y+x\right)}$$KPK penyebut adalah (x + y)(x - y). Pembilang: 3(x - y) + (x - 5y) = 4x - 8y = 4(x -
2y).


## Latihan 3.1: Bilangan Kompleks

Soal 11. Jumlahkan dan tulis dalam bentuk a + bi.


\>$&(-5+3\*I)+(7+8\*I)


$$11\,i+2$$Bagian real: -5 + 7 = 2. Bagian imajiner: 3 + 8 = 11.


Soal 19. Jumlahkan dan tulis dalam bentuk a + bi.


\>$&(3+sqrt(-16))+(2+sqrt(-25))


$$9\,i+5$$sqrt(-16) = 4i dan sqrt(-25) = 5i, sehingga hasilnya (3 + 2) + (4 + 5)i.


Soal 31. Kalikan.


\>$&sqrt(-4)\*sqrt(-36)


$$-12$$Ubah ke bentuk i terlebih dahulu: (2i)(6i) = 12 i^2 = -12. Perhatikan bahwa sqrt(-4) x
sqrt(-36) tidak sama dengan sqrt(144) = 12.


Soal 35. Kalikan.


\>$&expand(7\*I\*(2-5\*I))


$$14\,i+35$$7i x 2 = 14i dan 7i x (-5i) = -35 i^2 = 35, jadi hasilnya 35 + 14i.


Soal 37. Kalikan.


\>$&expand(-2\*I\*(-8+3\*I))


$$16\,i+6$$(-2i)(-8) = 16i dan (-2i)(3i) = -6 i^2 = 6, jadi hasilnya 6 + 16i.


Soal Contoh 6 (pembagian). Bagilah 2 - 5i dengan 1 - 6i.


\>$&rectform((2-5\*I)/(1-6\*I))


$$\frac{7\,i}{37}+\frac{32}{37}$$Pembilang dan penyebut dikalikan sekawan penyebut 1 + 6i. Penyebut menjadi 1 + 36 = 37
dan pembilang 2 + 12i - 5i + 30 = 32 + 7i.


## Latihan 3.2: Rumus Kuadrat dan Persamaan Berbentuk Kuadrat

Soal 37. Selesaikan dengan rumus kuadrat.


\>$&solve(x^2-2\*x=15,x)


$$\left[ x=-3 , x=5 \right] $$Bentuk baku x^2 - 2x - 15 = 0 dengan a = 1, b = -2, c = -15. Diskriminan D = 4 + 60 =
64 sehingga x = (2 +- 8)/2 = 5 atau -3.


Soal 39. Selesaikan dengan rumus kuadrat.


\>$&solve(5\*m^2+3\*m=2,m)


$$\left[ m=\frac{2}{5} , m=-1 \right] $$Bentuk baku 5m^2 + 3m - 2 = 0, D = 9 + 40 = 49, sehingga m = (-3 +- 7)/10 = 2/5 atau
-1.


Soal 43. Selesaikan dengan rumus kuadrat.


\>$&solve(x^2+x+2=0,x)


$$\left[ x=\frac{-\sqrt{7}\,i-1}{2} , x=\frac{\sqrt{7}\,i-1}{2}   \right] $$D = 1 - 8 = -7 &lt; 0, sehingga terdapat dua akar imajiner sekawan: x = (-1 +- i
sqrt(7))/2.


Soal 49. Selesaikan dengan rumus kuadrat.


\>$&solve(x^2-8\*x+5=0,x)


$$\left[ x=4-\sqrt{11} , x=\sqrt{11}+4 \right] $$D = 64 - 20 = 44 sehingga x = (8 +- 2 sqrt(11))/2 = 4 +- sqrt(11). Nilai numeriknya
kira-kira 0,683 dan 7,317.


\>$&float(solve(x^2-8\*x+5=0,x))


$$\left[ x=0.6833752096446002 , x=7.3166247903554 \right] $$Soal 53. Selesaikan dengan rumus kuadrat.


\>$&solve(2\*x^2+1=5\*x,x)


$$\left[ x=\frac{5-\sqrt{17}}{4} , x=\frac{\sqrt{17}+5}{4} \right] $$Bentuk baku 2x^2 - 5x + 1 = 0, D = 25 - 8 = 17 sehingga x = (5 +- sqrt(17))/4.


Soal 79. Selesaikan persamaan berbentuk kuadrat.


\>$&solve(x^4-3\*x^2+2=0,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} , x=-1 , x=1 \right] $$Dengan u = x^2 diperoleh u^2 - 3u + 2 = 0 sehingga u = 1 atau u = 2, dan x = +-1 atau
x = +-sqrt(2).


Soal 83. Selesaikan persamaan berbentuk kuadrat.


\>$&solve(y^4+4\*y^2-5=0,y)


$$\left[ y=-1 , y=1 , y=-\sqrt{5}\,i , y=\sqrt{5}\,i \right] $$Dengan u = y^2: u^2 + 4u - 5 = (u + 5)(u - 1) = 0 sehingga u = 1 (y = +-1) atau u = -5
(y = +-i sqrt(5)).


Soal 85. Selesaikan dengan substitusi u = sqrt(x).


\>$&solve(u^2-3\*u-4=0,u)


$$\left[ u=4 , u=-1 \right] $$Nilai u = sqrt(x) tidak boleh negatif, sehingga u = -1 ditolak. Dari u = 4 diperoleh x
= 16. Pemeriksaan di bawah menunjukkan x = 16 memenuhi persamaan.


\>x=16; x-3\*sqrt(x)-4


           0.00 

## Latihan 4.3: Pembagian Polinomial dan Teorema Sisa/Faktor

Soal 11. Gunakan pembagian sintetik untuk mencari hasil bagi dan sisa.


\>$&divide(2\*x^4+7\*x^3+x-12,x+3,x)


$$\left[ 2\,x^3+x^2-3\,x+10 , -42 \right] $$Pembagian oleh x - (-3) memakai c = -3 pada koefisien 2, 7, 0, 1, -12. Hasil bagi 2x^3
+ x^2 - 3x + 10 dan sisa -42. Sisa tidak nol, jadi x + 3 bukan faktor.


Soal 12. Gunakan pembagian sintetik.


\>$&divide(x^3-7\*x^2+13\*x+3,x-2,x)


$$\left[ x^2-5\,x+3 , 9 \right] $$Dengan c = 2 pada koefisien 1, -7, 13, 3 diperoleh hasil bagi x^2 - 5x + 3 dan sisa 9.


Soal 15. Gunakan pembagian sintetik.


\>$&divide(3\*x^3-x^2+4\*x-10,x+1,x)


$$\left[ 3\,x^2-4\,x+8 , -18 \right] $$Dengan c = -1 diperoleh hasil bagi 3x^2 - 4x + 8 dan sisa -18.


Soal 23. Hitung f(1), f(-2), dan f(3) dengan Teorema Sisa untuk f(x) = x^3 - 6x^2 +
11x - 6.


\>function f(x) &= x^3-6\*x^2+11\*x-6;

\>f(1), f(-2), f(3)


           0.00 
         -60.00 
           0.00 

Menurut Teorema Sisa, nilai f(c) sama dengan sisa pembagian f(x) oleh x - c. Karena
f(1) = 0 dan f(3) = 0, maka x - 1 dan x - 3 adalah faktor f(x). Faktorisasi lengkapnya
adalah (x - 1)(x - 2)(x - 3).


\>$&factor(f(x))


$$\left(x-3\right)\,\left(x-2\right)\,\left(x-1\right)$$Soal 26. Hitung f(-10), f(2), dan f(3) untuk f(x) = 2x^4 + x^2 - 10x + 1.


\>function f(x) &= 2\*x^4+x^2-10\*x+1;

\>f(-10), f(2), f(3)


       20201.00 
          17.00 
         142.00 

Nilai-nilai ini juga merupakan sisa pembagian f(x) oleh x + 10, x - 2, dan x - 3.
Penghitungan langsung: f(-10) = 20000 + 100 + 100 + 1 = 20201.


Soal 1. Periksa apakah x + 1, x - 2, dan x + 5 faktor dari f(x) = x^4 - 6x^3 + x^2 +
24x - 20.


\>$&divide(x^4-6\*x^3+x^2+24\*x-20,x+1,x)


$$\left[ x^3-7\,x^2+8\,x+16 , -36 \right] $$\>$&divide(x^4-6\*x^3+x^2+24\*x-20,x-2,x)


$$\left[ x^3-4\,x^2-7\,x+10 , 0 \right] $$\>$&divide(x^4-6\*x^3+x^2+24\*x-20,x+5,x)


$$\left[ x^3-11\,x^2+56\,x-256 , 1260 \right] $$Hanya pembagian oleh x - 2 yang bersisa 0, sehingga hanya x - 2 yang merupakan faktor.
Sisa -36 dan 1260 menunjukkan bahwa x + 1 dan x + 5 bukan faktor. Hasil bagi x^3 -
4x^2 - 7x + 10 selanjutnya difaktorkan menjadi (x - 5)(x - 1)(x + 2), yang cocok
dengan Grafik 2.
{% endraw %}

