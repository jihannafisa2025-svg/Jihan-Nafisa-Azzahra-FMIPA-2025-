{% raw %}
# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan cara menggambar berbagai kurva dan grafik 2D
dengan software EMT. EMT menyediakan fungsi plot2d() untuk menggambar
berbagai kurva dan grafik dua dimensi (2D).


# 1. Plot Dasar (Basic Plots)

## 1.1 Teori: dua sistem koordinat EMT memakai dua sistem koordinat.

Koordinat layar selalu berkisar dari 0 sampai 1024 pada tiap sumbu,
baik layarnya persegi maupun tidak. Koordinat plot diatur dengan
setplot(a,b,c,d) (a, b adalah batas sumbu x; c, d batas sumbu y).
Pemetaan antara kedua koordinat bergantung pada jendela plot (window)
yang aktif. Pengaturan bawaan shrinkwindow() menyisakan ruang untuk
label sumbu dan judul plot.


## 1.2 Contoh: garis acak berwarna

\>clg; // bersihkan layar

\>window(0,0,1024,1024); // gunakan seluruh jendela

\>setplot(0,1,0,1); // atur koordinat plot

\>hold on; // mulai mode tumpuk (overwrite)

\>n=100; X=random(n,2); Y=random(n,2); // titik acak

\>colors=rgb(random(n),random(n),random(n)); // warna acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // gambar

\>hold off; // akhiri mode tumpuk

\>insimg; // sisipkan ke notebook


![images/TugasApkom5&6Jihan25030630113-001.png](images/TugasApkom5&6Jihan25030630113-001.png)

Penjelasan hasil. Dibangkitkan 100 pasang titik acak di persegi satuan; tiap garis
menghubungkan satu baris X dengan baris Y yang bersesuaian dan diberi warna acak lewat
rgb() (tiga argumen bilangan real di [0,1]). Hasilnya 100 ruas garis berwarna acak yang
saling berpotongan. # adalah indeks perulangan. Gambar berbeda setiap dijalankan karena
datanya acak.


## 1.3 Menahan grafik dan mereset

Perintah plot() biasanya menghapus jendela plot, sehingga grafik harus ditahan dengan
hold on bila ingin menumpuk gambar. Untuk mengembalikan semua pengaturan ke bawaan,
gunakan reset().


\>reset;


## 1.4 Grafik sisipan (inset)

Grafik dapat ditaruh di dalam grafik lain dengan mendefinisikan jendela yang lebih
kecil. Jendela kecil ini tidak menyediakan ruang untuk label sumbu di luar area plot,
sehingga margin perlu ditambahkan (dengan barclear). Jendela penuh disimpan dan
dipulihkan, dan grafik utama ditahan saat sisipan digambar.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/TugasApkom5&6Jihan25030630113-002.png](images/TugasApkom5&6Jihan25030630113-002.png)

\>hold off;

\>window(ow);


Penjelasan hasil. Grafik besar adalah kurva kubik x³-x pada [-2,2]. Grafik kecil di kiri
atas adalah x4-x. barclear menghapus (memutihkan) persegi panjang di belakang sisipan
agar garis grafik besar tidak tembus. Dua perintah terakhir menonaktifkan penahanan dan
memulihkan jendela semula.


Grafik dengan beberapa gambar dalam satu jendela dibuat dengan cara serupa; tersedia
fungsi bantu figure() (lihat Subbab 3.4).


## 1.5 Aspek plot

Jendela plot bawaan berbentuk persegi. Rasio panjang:lebar dapat diubah dengan aspect().
Jangan lupa mengembalikan rasio ini setelahnya. Bawaan juga dapat diubah lewat menu "Set
Aspect".


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasApkom5&6Jihan25030630113-003.png](images/TugasApkom5&6Jihan25030630113-003.png)

\>aspect();

\>reset;


Penjelasan hasil. Kurva sin(x) dan cos(x) digambar pada [0, 2p] dalam jendela yang dua
kali lebih lebar daripada tingginya; kedua kurva berpotongan di x = p/4 dan 5p/4.
aspect() tanpa argumen mengembalikan ke rasio bawaan, dan reset; memulihkan semua bawaan
termasuk aspek.


# 2. Plot 2D di Euler

EMT Math Toolbox dapat menggambar grafik 2D untuk data maupun fungsi, memakai fungsi
plot2d. Plot juga dimungkinkan lewat Maxima menggunakan Gnuplot, atau lewat Python
menggunakan Matplotlib. Euler dapat menggambar:


* 
ekspresi,

* 
fungsi, variabel, atau kurva parametrik,

* 
vektor nilai x-y,

* 
awan titik di bidang,

* 
kurva implisit dengan garis level atau daerah level,

* 
fungsi kompleks.
* Gaya plot mencakup berbagai gaya garis dan titik, plot batang (bar), dan plot berarsir.


# 3. Plot Ekspresi atau Variabel

## 3.1 Teori

Fungsi satu variabel y = f(x) digambar dengan menghitung f di banyak titik x pada suatu
interval, lalu menghubungkan titik-titik (x, f(x)) dengan ruas garis. Ekspresi dalam x
(misalnya "4*x^2") atau nama fungsi (misalnya "f") langsung menghasilkan grafik fungsi
tersebut. Bila baris perintah diakhiri titik dua :, grafik disisipkan ke jendela teks;
jika tidak, tekan TAB untuk melihat grafik bila jendela grafik tertutup.


## 3.2 Contoh dasar

\>plot2d("x^2"):


![images/TugasApkom5&6Jihan25030630113-004.png](images/TugasApkom5&6Jihan25030630113-004.png)

Penjelasan hasil. Parabola y = x² pada rentang bawaan x ? [-2, 2]. Rentang y dipilih
otomatis agar kurva pas, yaitu [0, 4]. Titik terendah (0,0) berada di tengah.


\>aspect(1.5); plot2d("x^3-x"):


![images/TugasApkom5&6Jihan25030630113-005.png](images/TugasApkom5&6Jihan25030630113-005.png)

Penjelasan hasil. Kurva kubik dengan tiga akar x = -1, 0, 1, satu maksimum lokal di x &lt;
0 dan satu minimum lokal di x &gt; 0. Rasio 1,5 membuat gambar lebih lebar.


\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // gambar setinggi 30 baris teks


![images/TugasApkom5&6Jihan25030630113-006.png](images/TugasApkom5&6Jihan25030630113-006.png)

Penjelasan hasil. Fungsi Gauss e^(-ax²)/a dengan a = 5,6; puncaknya 1/5,6 ˜ 0,179 di x =
0. Operator := mendefinisikan variabel numerik. insimg(30) menyisipkan gambar setinggi
30 baris teks (alternatif dari titik dua).


## 3.3 Mengatur rentang x dan y

Rentang plot ditentukan oleh parameter berikut:


* 
a,b: rentang x (bawaan -2, 2),

* 
c,d: rentang y (bawaan: menyesuaikan nilai fungsi),

* 
r: alternatif berupa jari-jari di sekitar pusat plot,

* 
cx,cy: koordinat pusat plot (bawaan 0,0).


\>plot2d("x^3-x",-1,2):


![images/TugasApkom5&6Jihan25030630113-007.png](images/TugasApkom5&6Jihan25030630113-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/TugasApkom5&6Jihan25030630113-008.png](images/TugasApkom5&6Jihan25030630113-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/TugasApkom5&6Jihan25030630113-009.png](images/TugasApkom5&6Jihan25030630113-009.png)

Penjelasan hasil. (1) x³-x pada [-1, 2]: rentang y menjadi sekitar [-0,4; 6]. (2) Dua
periode penuh sin(x). (3) Dengan dua ekspresi, kurva digambar secara parametrik: x =
cos(t), y = sin(3t), t ? [0, 2p]. Hasilnya kurva Lissajous berbentuk angka delapan yang
memanjang, terkurung di persegi [-1,1]².


Alternatif dari tanda titik dua adalah insimg(baris). Pada pilihan (options), grafik
dapat ditampilkan di jendela terpisah yang ukurannya dapat diubah, atau di jendela
notebook. Gambar yang disisipkan disimpan di folder yang sama dengan notebook, secara
bawaan di subfolder "images", dan dipakai juga oleh ekspor HTML. Gambar dapat disalin ke
clipboard dengan Ctrl-C.


## 3.4 Beberapa grafik dalam satu jendela: figure()

Untuk membagi jendela menjadi beberapa grafik, gunakan figure(baris,kolom) lalu
figure(n) untuk memilih sel ke-n. figure(0) mengembalikan jendela bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/TugasApkom5&6Jihan25030630113-010.png](images/TugasApkom5&6Jihan25030630113-010.png)

Penjelasan hasil. Empat grafik y = x, x², x³, x4 pada [-2,2], tersusun 2×2. Terlihat
bahwa pangkat genap simetris terhadap sumbu y (kurva membuka ke atas), sedangkan pangkat
ganjil simetris terhadap titik asal. Ekspresi "x^"+n menyambung teks "x^" dengan nilai n
sehingga menjadi "x^1", "x^2", dan seterusnya.


## 3.5 Gaya grid (grid=...)

plot2d() menyediakan beberapa gaya grid lewat parameter grid=k. Gaya grid=0 tidak
menampilkan grid maupun bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/TugasApkom5&6Jihan25030630113-011.png](images/TugasApkom5&6Jihan25030630113-011.png)

Penjelasan hasil. Sembilan grafik kurva x³-x yang sama dengan gaya grid 1 sampai 9,
sehingga perbedaan gaya sumbu, tick, label, dan bingkai dapat dibandingkan sekaligus.
Daftar arti tiap nilai grid ada pada Bab 9 dan Bab 18.


## 3.6 Rentang x-y, label sumbu, dan sumbu vertikal

Bila argumen plot2d() berupa ekspresi diikuti empat bilangan, keempatnya adalah rentang
x dan y. Dapat juga ditulis a=..., dan seterusnya. Pada contoh berikut gaya grid diubah,
label ditambahkan, dan label sumbu y dibuat vertikal.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasApkom5&6Jihan25030630113-012.png](images/TugasApkom5&6Jihan25030630113-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/TugasApkom5&6Jihan25030630113-013.png](images/TugasApkom5&6Jihan25030630113-013.png)

Penjelasan hasil. Grafik pertama menampilkan satu periode sin(x) pada [0,2p] dengan
sumbu di dalam bingkai (grid=3), label "x" di bawah dan "sin(x)" tegak di kiri. Grafik
kedua adalah jumlah dua gelombang berperiode 2p dan p pada [0,4p], sehingga bentuknya
tidak sinusoidal murni tetapi berulang tiap 2p; nilainya berkisar sekitar [-2, 1,125].


## 3.7 Evaluasi adaptif, domain, dan rasio persegi

Fungsi atau ekspresi di plot2d dievaluasi secara adaptif. Untuk kecepatan, evaluasi
adaptif dapat dimatikan dengan &lt;adaptive dan jumlah subinterval ditentukan dengan n=...;
ini hanya perlu dalam kasus yang jarang.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/TugasApkom5&6Jihan25030630113-014.png](images/TugasApkom5&6Jihan25030630113-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/TugasApkom5&6Jihan25030630113-015.png](images/TugasApkom5&6Jihan25030630113-015.png)

\>plot2d("log(x)",-0.1,2):


![images/TugasApkom5&6Jihan25030630113-016.png](images/TugasApkom5&6Jihan25030630113-016.png)

\>plot2d("x^3-x",\>square):


![images/TugasApkom5&6Jihan25030630113-017.png](images/TugasApkom5&6Jihan25030630113-017.png)

Penjelasan hasil. (1) Fungsi sign(x)·e^(-x²) tidak kontinu di x = 0 (melompat dari -1 ke
1), sehingga dipakai &lt;adaptive dengan n besar agar lompatannya tampak tegak. (2) x^x
tidak terdefinisi untuk x = 0; plot2d menangkap galat tersebut dan mulai menggambar
begitu fungsi terdefinisi (berlaku untuk semua fungsi yang mengembalikan NAN di luar
daerah definisinya). Kurva dimulai dari (0,1) lalu turun ke minimum sekitar x ˜ 0,37 dan
naik. (3) log(x) pada [-0,1; 2]: kurva hanya muncul untuk x &gt; 0 dan menukik turun
mendekati sumbu y (asimtot tegak x = 0). (4) &gt;square memilih rentang y otomatis agar
jendela plot persegi; secara bawaan Euler memakai ruang persegi di dalam jendela plot.


## 3.8 Plot integral, fungsi gamma, dan ekspresi simbolik

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/TugasApkom5&6Jihan25030630113-018.png](images/TugasApkom5&6Jihan25030630113-018.png)

\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/TugasApkom5&6Jihan25030630113-019.png](images/TugasApkom5&6Jihan25030630113-019.png)

Penjelasan hasil. Grafik pertama adalah F(x) = ?0? sin(t)e^(-t²) dt untuk x ? [0,2];
kurva naik dari 0 dan mendatar menuju sekitar 0,42. Tanda petik ganda '' ... '' membuat
ekspresi integral dievaluasi untuk tiap x. Grafik kedua adalah fungsi gamma G(x) pada
[1,10]; nilainya tumbuh sangat cepat (mencapai sekitar 3,6×105 di x = 10). Parameter
smaller=6 memberi ruang lebih besar di kiri untuk label sumbu y. Bila ruang label y
kurang, panggil shrinkwindow() dengan parameter smaller, atau berikan nilai positif
untuk smaller di plot2d().


Ekspresi simbolik juga dapat dipakai karena disimpan sebagai string biasa.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/TugasApkom5&6Jihan25030630113-020.png](images/TugasApkom5&6Jihan25030630113-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // definisikan ekspresi

\>plot2d(expr,-2,2): // plot dari -2 sampai 2


![images/TugasApkom5&6Jihan25030630113-021.png](images/TugasApkom5&6Jihan25030630113-021.png)

\>plot2d(expr,r=1,thickness=2): // plot dalam persegi di sekitar (0,0)


![images/TugasApkom5&6Jihan25030630113-022.png](images/TugasApkom5&6Jihan25030630113-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // tambahkan plot lain


![images/TugasApkom5&6Jihan25030630113-023.png](images/TugasApkom5&6Jihan25030630113-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot dalam persegi panjang


![images/TugasApkom5&6Jihan25030630113-024.png](images/TugasApkom5&6Jihan25030630113-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // jaga plot tetap persegi


![images/TugasApkom5&6Jihan25030630113-025.png](images/TugasApkom5&6Jihan25030630113-025.png)

Penjelasan hasil. plot2d(sin(5x),cos(7x)) dengan x vektor menggambar kurva Lissajous x =
sin 5t, y = cos 7t yang rapat memenuhi persegi [-1,1]². Operator &amp;= menyimpan ekspresi
simbolik expr. Plot lonceng Gauss kemudian ditebalkan (thickness=2). Dengan
&amp;diff(expr,x) Maxima menurunkan ekspresi; turunan pertama (garis putus-putus merah)
bernilai 0 di puncak x = 0, positif di kiri dan negatif di kanan. Turunan kedua
berminimum di x = 0 (nilainya -2, karena -2a/a = -2 pada x = 0) dengan dua puncak di
kanan-kiri; ini menunjukkan titik belok kurva Gauss di tempat turunan kedua memotong
sumbu x.


## 3.9 Fungsi tangga (steps)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/TugasApkom5&6Jihan25030630113-026.png](images/TugasApkom5&6Jihan25030630113-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/TugasApkom5&6Jihan25030630113-027.png](images/TugasApkom5&6Jihan25030630113-027.png)

Penjelasan hasil. Parameter steps menggambar fungsi sebagai fungsi tangga dengan n = 10
anak tangga. Kedua tangga (merah dan biru) membingkai kurva x² dari atas dan dari bawah;
kondisi ini identik dengan jumlah Riemann kanan dan kiri pada pelajaran integral.
Semakin besar n, selisih keduanya mengecil.


# 4. Fungsi dengan Satu Parameter

## 4.1 Teori

Fungsi plot2d() diimplementasikan dalam bahasa Euler pada berkas "plot.e" yang dimuat
saat program dimulai. Pada EMT, fungsi yang bekerja untuk fungsi atau ekspresi lain
dapat menerima parameter tambahan (selain x) yang bukan variabel global, lewat parameter
titik koma atau lewat koleksi panggilan (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // definisikan fungsi

\>a=0.3; plot2d("f",0,1;a): // plot dengan a=0.3


![images/TugasApkom5&6Jihan25030630113-028.png](images/TugasApkom5&6Jihan25030630113-028.png)

\>plot2d("f",0,1;0.4): // plot dengan a=0.4


![images/TugasApkom5&6Jihan25030630113-029.png](images/TugasApkom5&6Jihan25030630113-029.png)

\>plot2d({{"f",0.2}},0,1): // plot dengan a=0.2


![images/TugasApkom5&6Jihan25030630113-030.png](images/TugasApkom5&6Jihan25030630113-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot dengan b=0.1


![images/TugasApkom5&6Jihan25030630113-031.png](images/TugasApkom5&6Jihan25030630113-031.png)

Penjelasan hasil. Fungsi f(x,a) = x²/a + a·x² - x digambar pada [0,1] untuk a = 0,3;
0,4; 0,2; dan 0,1. Karena f(1) = 1/a + a - 1, nilai di x = 1 berturut-turut sekitar
2,63; 1,90; 4,20; dan 9,10. Makin kecil a, makin curam kurva naik karena suku x²/a
membesar. Tiga cara memberi parameter: ;a (variabel), ;0.4 (nilai langsung), dan
{{"f",0.2}} (koleksi panggilan, cara yang disarankan).


\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/TugasApkom5&6Jihan25030630113-032.png](images/TugasApkom5&6Jihan25030630113-032.png)

Ringkasan bentuk fungsi yang diterima plot2d():


* 
ekspresi atau ekspresi simbolik dalam x,

* 
fungsi atau fungsi simbolik dengan nama berupa string, misalnya "f",

* 
fungsi simbolik cukup dengan namanya saja, misalnya f.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/TugasApkom5&6Jihan25030630113-033.png](images/TugasApkom5&6Jihan25030630113-033.png)

\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/TugasApkom5&6Jihan25030630113-034.png](images/TugasApkom5&6Jihan25030630113-034.png)

Penjelasan hasil. Maxima menghitung turunan x^x = x^x (ln x + 1). Grafiknya turun ke -8
di dekat x = 0, memotong sumbu x di x = 1/e ˜ 0,37 (saat ln x = -1; titik minimum x^x),
dan tumbuh cepat ke sekitar 6,8 di x = 2. Berikutnya e^(-x) sin x pada [0, 3p] berupa
gelombang teredam: puncak sekitar 0,32 di x ˜ 0,79, lalu osilasi yang cepat mengecil.


# 5. Warna dan Gaya Garis

## 5.1 Teori

Gaya garis diatur dengan style="..." (pilihan: "-", "--", "-.", ".", ".-.", "-.-"),
warna dengan color, dan ketebalan dengan thickness (bawaan 1). Warna dapat dipilih dari
indeks warna bawaan 0..15, dari konstanta warna (white, black, red, green, blue, cyan,
olive, lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue, lightorange,
yellow), atau dari rgb(merah,hijau,biru) dengan parameter bilangan real di [0,1].


\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/TugasApkom5&6Jihan25030630113-035.png](images/TugasApkom5&6Jihan25030630113-035.png)

\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasApkom5&6Jihan25030630113-036.png](images/TugasApkom5&6Jihan25030630113-036.png)

Penjelasan hasil. Kurva biru tebal adalah x^x dan garis putus-titik merah adalah
turunannya; keduanya berpotongan di (1,1) karena pada x = 1 turunan x^x(ln x + 1) = 1
sama dengan nilai fungsinya. Grafik terakhir menampilkan e^(-x²) merah, tebal,
putus-putus pada [-3,3] (r = 2 menetapkan pusat (0,0) dan jari-jari 2 untuk rentang y).


Tampilan 16 warna bawaan EMT dan warna sebarang:


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/TugasApkom5&6Jihan25030630113-037.png](images/TugasApkom5&6Jihan25030630113-037.png)

\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/TugasApkom5&6Jihan25030630113-038.png](images/TugasApkom5&6Jihan25030630113-038.png)

Penjelasan hasil. Diagram batang berisi 16 kolom setinggi sama; tiap kolom diberi satu
warna bawaan 0 sampai 15 beserta labelnya. Gambar kedua memakai
rgb(0,0,linspace(0,1,15)), yaitu gradasi biru dari hitam ke biru penuh (dengan warna
sebarang). Catatan: linspace(0,1,15) menghasilkan 16 nilai.


# 6. Menggambar Beberapa Kurva pada Bidang Koordinat yang Sama

## 6.1 Teori

Beberapa fungsi dapat digambar dalam satu jendela dengan beberapa cara. Cara pertama
adalah memakai &gt;add pada semua pemanggilan plot2d kecuali yang pertama; kurva tambahan
memakai rentang plot yang sudah ada.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasApkom5&6Jihan25030630113-039.png](images/TugasApkom5&6Jihan25030630113-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasApkom5&6Jihan25030630113-040.png](images/TugasApkom5&6Jihan25030630113-040.png)

Penjelasan hasil. Grafik pertama menumpuk cos(x) (garis) dan y = x (titik-titik) pada
jendela berpusat di (0,0) dan r = 2; perpotongannya di x ˜ 0,739 adalah solusi cos x =
x. Grafik kedua menumpuk sin(x) (hitam) dan cos(x) (biru putus-putus) pada [0,2p].


Salah satu kegunaan &gt;add adalah menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/TugasApkom5&6Jihan25030630113-041.png](images/TugasApkom5&6Jihan25030630113-041.png)

Penjelasan hasil. Satu titik (2, sin 2) ˜ (2; 0,909) ditandai dengan kotak kecil pada
kurva sin(x) di [0, p].


## 6.2 Titik potong, judul, dan label

Titik potong ditambahkan dengan label (posisi "cl" = center left / tengah-kiri),
hasilnya disisipkan ke notebook, dan judul plot ditambahkan.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1); ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo"); ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/TugasApkom5&6Jihan25030630113-042.png](images/TugasApkom5&6Jihan25030630113-042.png)

Penjelasan hasil. solve("cos(x)-x",1) mencari akar cos x - x = 0 dengan tebakan awal 1,
hasilnya x0 ˜ 0,7391. Titik (x0, x0) ditandai pada perpotongan kurva cos(x) dan garis y
= x, diberi label "cos(x) = x" dengan offset 20, dan diberi judul "Intersection Demo".
Parameter offset menggeser teks dari titiknya.


## 6.3 Deret Taylor dan labelbox

Pada demo berikut digambar fungsi sinc(x) = sin(x)/x beserta ekspansi Taylor orde 8 dan
16. Ekspansi dihitung memakai Maxima lewat ekspresi simbolik. Plot dilakukan dengan tiga
pemanggilan plot2d(); yang kedua dan ketiga memakai &gt;add sehingga memakai rentang
sebelumnya. Kotak label (labelbox) ditambahkan untuk menjelaskan fungsi.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/TugasApkom5&6Jihan25030630113-044.png](images/TugasApkom5&6Jihan25030630113-044.png)

Penjelasan hasil. Taylor sinc(x) di sekitar 0 berderet 1 - x²/6 + x4/120 - ... Kurva
hijau (sinc asli) berosilasi teredam. Polinom T8 (biru) dan T16 (merah) berimpit dengan
sinc di dekat x = 0, lalu menyimpang tajam ke atas di luar suatu jarak; T16 mengikuti
sinc lebih jauh daripada T8. Pelajaran: aproksimasi Taylor hanya akurat dekat titik
pusat, dan makin tinggi ordenya makin lebar daerah yang akurat.


## 6.4 Polinom Bernstein

Polinom Bernstein berderajat n didefinisikan sebagai


B_i(x) = C(n,i) x^i (1 - x)^(n-i),  i = 0, 1, …, n


\>plot2d("(1-x)^10",0,1); // plot fungsi pertama

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/TugasApkom5&6Jihan25030630113-045.png](images/TugasApkom5&6Jihan25030630113-045.png)

Penjelasan hasil. Sebelas polinom Bernstein berderajat 10 pada [0,1]. Polinom B0 =
(1-x)¹° turun dari 1 ke 0, B10 = x¹° naik dari 0 ke 1, dan yang lain berbentuk lonceng
dengan puncak di x = i/10. Pada tiap x, jumlah semua B_i sama dengan 1 (partisi satuan),
sifat yang dipakai dalam kurva Bézier.


## 6.5 Matriks nilai, vektor ekspresi, dan bahasa matriks

Cara kedua memakai pasangan matriks nilai x dan matriks nilai y yang berukuran sama.
Dihasilkan matriks nilai dengan satu polinom Bernstein per baris. Untuk itu dipakai
vektor kolom i. Parameter warna dapat berupa vektor, dan tiap warna dipakai untuk tiap
baris matriks.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n skalar, k vektor kolom

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y menjadi matriks

\>plot2d(x,y):


![images/TugasApkom5&6Jihan25030630113-046.png](images/TugasApkom5&6Jihan25030630113-046.png)

\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/TugasApkom5&6Jihan25030630113-047.png](images/TugasApkom5&6Jihan25030630113-047.png)

Penjelasan hasil. Grafik pertama sama dengan Subbab 6.4 tetapi dibuat tanpa perulangan,
memanfaatkan aturan matriks EMT: vektor kolom k dikombinasikan dengan vektor baris x
menghasilkan matriks 11×500. Grafik kedua menggambar x¹ sampai x¹° dengan 10 warna
berbeda; semuanya bertemu di (0,0) dan (1,1), dan makin tinggi pangkatnya makin melekat
ke sumbu x sebelum melonjak mendekati x = 1.


Cara ketiga memakai vektor ekspresi (string). Dapat dipakai larik warna, larik gaya, dan
larik ketebalan dengan panjang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5):


![images/TugasApkom5&6Jihan25030630113-048.png](images/TugasApkom5&6Jihan25030630113-048.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vektor ekspresi


![images/TugasApkom5&6Jihan25030630113-049.png](images/TugasApkom5&6Jihan25030630113-049.png)

Vektor seperti itu dapat diperoleh dari Maxima lewat makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // buat daftar


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // vektor string dari vektor simbolik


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

\>plot2d(mxm2str(v),0,1): // plot fungsi


![images/TugasApkom5&6Jihan25030630113-050.png](images/TugasApkom5&6Jihan25030630113-050.png)

Penjelasan hasil. makelist membangkitkan sebelas suku polinom Bernstein (koefisien 1,
10, 45, 120, 210, 252, 210, 120, 45, 10, 1, yaitu koefisien binomial). mxm2str
mengubahnya menjadi larik string yang bisa langsung diplot.


Alternatif lain: memakai bahasa matriks Euler. Bila suatu ekspresi menghasilkan matriks
fungsi, satu fungsi tiap baris, semua fungsi digambar dalam satu plot. Gunakan vektor
parameter berbentuk vektor kolom.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/TugasApkom5&6Jihan25030630113-051.png](images/TugasApkom5&6Jihan25030630113-051.png)

## 6.6 Variabel global dan parameter titik koma

Ekspresi dan fungsi satu baris dapat melihat variabel global. Bila variabel global tidak
bisa dipakai, gunakan fungsi dengan parameter tambahan dan teruskan lewat parameter
titik koma. Semua parameter bernilai (assigned) harus ditaruh di akhir perintah plot2d.
Pada contoh, a=5 diteruskan ke f yang digambar pada [-10,10].


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/TugasApkom5&6Jihan25030630113-052.png](images/TugasApkom5&6Jihan25030630113-052.png)

Sebagai alternatif, gunakan koleksi dengan nama fungsi dan semua parameter tambahan
(call collection), cara yang disarankan untuk meneruskan argumen ke fungsi yang dipakai
sebagai argumen fungsi lain. Pada contoh berikut perulangan memplot beberapa fungsi.


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/TugasApkom5&6Jihan25030630113-053.png](images/TugasApkom5&6Jihan25030630113-053.png)

Hasil yang sama dapat diperoleh dengan bahasa matriks. Tiap baris matriks f(x,a) adalah
satu fungsi, dan warna dapat diatur per baris. Klik ganda pada fungsi getspectral()
untuk penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasApkom5&6Jihan25030630113-054.png](images/TugasApkom5&6Jihan25030630113-054.png)

Penjelasan hasil. f(x,a) = (1/a)e^(-x²/a) adalah kurva lonceng. Untuk a kecil kurva
tinggi dan sempit (puncak 1/a), untuk a besar rendah dan lebar; luas di bawah tiap kurva
adalah ?f dx = v(p/a), sehingga makin kecil a makin besar luasnya. Dengan getspectral
sepuluh kurva diberi gradasi warna spektrum.


# 7. Label Teks

Dekorasi sederhana yang tersedia:


* 
judul dengan title="...",

* 
label sumbu x dan y dengan xl="...", yl="...",

* 
label teks lain dengan label("...",x,y).
* Perintah label menulis pada plot aktif di koordinat plot (x,y) dan dapat menerima
* argumen posisi pos.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/TugasApkom5&6Jihan25030630113-055.png](images/TugasApkom5&6Jihan25030630113-055.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/TugasApkom5&6Jihan25030630113-056.png](images/TugasApkom5&6Jihan25030630113-056.png)

Penjelasan hasil. Grafik pertama diberi judul dan label sumbu. Pada grafik kedua, y =
ln(x)/x pada [0,5; 5] memotong sumbu x di (1,0), dan nilai maksimumnya terjadi di x = e
dengan y = 1/e ˜ 0,368 (turunan (1-ln x)/x² = 0). Kedua titik diberi label manual.
Catatan: E adalah konstanta bilangan Euler e.


Fungsi labelbox() menampilkan fungsi beserta teksnya. Ia menerima vektor string dan
warna, satu elemen untuk tiap fungsi.


\>function f(x) &= x^2\*exp(-x^2); ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1); ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>     colors=[black,blue],w=0.4):


![images/TugasApkom5&6Jihan25030630113-057.png](images/TugasApkom5&6Jihan25030630113-057.png)

Penjelasan hasil. Fungsi x²e^(-x²) (hitam) bernilai nol di x = 0 dan memiliki dua puncak
di x = ±1 (nilai e^(-1) ˜ 0,368). Turunannya (biru putus-putus) bernilai nol tepat di
titik-titik ekstrem fungsi. Kotak label di kanan-atas menjelaskan garis mana fungsi dan
mana turunan. Kotak ditambatkan di kanan-atas secara bawaan; &gt;left memindahkannya ke
kiri-atas, dan lebar w otomatis kecuali ditentukan. Posisi tambatan adalah pojok
kanan-atas kotak dan angkanya berupa pecahan ukuran jendela grafik.


Untuk plot titik, labelbox juga dapat dipakai dengan parameter &gt;points atau vektor flag,
satu untuk tiap label.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/TugasApkom5&6Jihan25030630113-058.png](images/TugasApkom5&6Jihan25030630113-058.png)

\>statplot(1:10,random(2,10),color=[red,blue]):


![images/TugasApkom5&6Jihan25030630113-059.png](images/TugasApkom5&6Jihan25030630113-059.png)

Penjelasan hasil. Koefisien binomial C(10,k) untuk k = 0..10 digambar sebagai garis dan
titik (&gt;addpoints); nilainya simetris dengan puncak 252 di k = 5. statplot menggambar
dua baris data acak dengan warna merah dan biru; gaya ini juga tersedia di statplot()
dan warna dapat diatur per baris.


Fungsi serupa adalah textbox(); lebar kotak bawaannya adalah lebar maksimum baris teks,
tetapi dapat diatur.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/TugasApkom5&6Jihan25030630113-060.png](images/TugasApkom5&6Jihan25030630113-060.png)

Penjelasan hasil. Osilasi teredam e^(-x) sin(2px) pada [0, 2p]: amplitudo menyusut
secara eksponensial. Kotak teks di atas memuat rumus yang dirender LaTeX (butuh LaTeX
terpasang).


## 7.1 String Unicode

Label teks, judul, kotak label, dan teks lain dapat memuat string Unicode (lihat sintaks
EMT untuk string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/TugasApkom5&6Jihan25030630113-061.png](images/TugasApkom5&6Jihan25030630113-061.png)

\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/TugasApkom5&6Jihan25030630113-062.png](images/TugasApkom5&6Jihan25030630113-062.png)

Penjelasan hasil. u"..." menandai string Unicode; → menjadi tanda panah ? dan
³ menjadi pangkat tiga ³. Judul menjadi "x ? x³ - x". Pada grafik kedua, &gt;vertical
membuat label dan sumbu y bertulisan tegak.


## 7.2 LaTeX

Rumus LaTeX dapat digambar bila sistem LaTeX terpasang (disarankan MiKTeX). Path program
"latex" dan "dvipng" harus ada di path sistem, atau LaTeX harus diatur di menu opsi.
Parsing LaTeX lambat; untuk animasi, panggil latex() sekali sebelum perulangan dan pakai
hasilnya (citra dalam matriks RGB).


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/TugasApkom5&6Jihan25030630113-063.png](images/TugasApkom5&6Jihan25030630113-063.png)

Penjelasan hasil. Judul, label sumbu, kotak teks, dan label kurva semuanya berupa gambar
rumus LaTeX. Fungsi F(f) = e^(-f) sin(f)/f turun monoton dari 1 (limit di f ? 0) menuju
0.


Sering diinginkan jarak tidak seragam dan label teks pada sumbu x. Gunakan xaxis() dan
yaxis() (dibahas di Bab 9). Cara termudah: buat plot kosong berbingkai dengan grid=4,
lalu tambahkan grid dengan ygrid() dan xgrid(). Pada contoh, tiga string LaTeX dipakai
sebagai label sumbu x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6); ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/TugasApkom5&6Jihan25030630113-064.png](images/TugasApkom5&6Jihan25030630113-064.png)

Penjelasan hasil. Sumbu x berlabel 0, p, 2p (bukan angka desimal 0, 3,14, 6,28), cocok
untuk grafik trigonometri.


Fungsi juga dapat dipakai untuk plot bersyarat. Berikut fungsi bagian demi bagian dengan
map agar bekerja pada vektor; untuk plot sebenarnya map tidak wajib, tetapi dipakai agar
titik-titik kunci x = -1, 0, 1 dapat dihitung sekaligus.


\>function map f(x) ...


    
    
    
    
    
    
    
    endfunction
</pre>
\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6); ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


    A function returned no value. Cannot assign this to a variable.
    %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Penjelasan hasil. Fungsi f bernilai x² untuk x = 0 dan x4 untuk x &gt; 0. Perhatikan: pada
kode, cabang untuk x &gt; 0 adalah x^4, sedangkan kotak teks LaTeX dan label pada gambar
notebook menulis x³ untuk cabang tersebut; ini ketidakkonsistenan pada materi sumber,
kurva yang sebenarnya digambar adalah x4. Tiga titik (-1,1), (0,0), (1,1) ditandai
dengan kotak kecil.


# 8. Interaksi Pengguna

Saat menggambar fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna memperbesar
dan menggeser plot dengan tombol kursor atau mouse. Pengguna dapat:


* 
memperbesar dengan + atau -,

* 
menggeser plot dengan tombol kursor,

* 
memilih jendela plot dengan mouse,

* 
mengatur ulang tampilan dengan spasi,

* 
keluar dengan return.
* Tombol spasi mengembalikan plot ke jendela semula. Pada plot data, flag &gt;user hanya
* menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/TugasApkom5&6Jihan25030630113-065.png](images/TugasApkom5&6Jihan25030630113-065.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/TugasApkom5&6Jihan25030630113-066.png](images/TugasApkom5&6Jihan25030630113-066.png)

Penjelasan hasil. Setelah dijalankan, program menunggu masukan. Pada contoh kedua, e^x
sin x dapat diperbesar dengan tombol + / - dan digeser dengan tombol panah hingga Anda
menekan Enter. Untuk gambar di notebook yang tercetak hanya tampilan awal.


## 8.1 Menyeret titik: dragpoints()

Fungsi mousedrag() menunggu kejadian mouse atau papan ketik (mouse ditekan, bergerak,
dilepas, dan tombol ditekan). dragpoints() memakainya untuk memungkinkan pengguna
menyeret titik mana pun pada plot. Diperlukan fungsi plot terlebih dahulu; sebagai
contoh dilakukan interpolasi 5 titik dengan polinom, dan fungsinya harus menggambar pada
area plot tetap.


\>function plotf(xp,yp,select) ...


    
    endfunction
</pre>
\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/TugasApkom5&6Jihan25030630113-067.png](images/TugasApkom5&6Jihan25030630113-067.png)

Penjelasan hasil. interp(xp,yp) menghitung selisih terbagi (koefisien Newton) polinom
interpolasi derajat 4, dan interpval mengevaluasinya. Parameter titik koma d,xp
diteruskan ke evaluasi. Pengguna menyeret salah satu dari lima titik; polinom langsung
digambar ulang. Titik terpilih diberi warna merah. Contoh ini menunjukkan sifat
interpolasi polinom derajat tinggi yang bisa berayun besar di tepi interval.


## 8.2 Menggeser parameter: dragvalues()

\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);

\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/TugasApkom5&6Jihan25030630113-068.png](images/TugasApkom5&6Jihan25030630113-068.png)

Penjelasan hasil. Dibuat slider interaktif untuk a ? [-2,2] dan b ? [1,10] dengan nilai
awal a = -1, b = 2. Grafik e^(ax) cos(2pbx) berubah mengikuti slider: a mengatur
peredaman/pertumbuhan, b mengatur frekuensi. Argumen terakhir adalah matriks rentang n×2
dan heading memberi judul slider.


Nilai yang diseret dapat dibatasi ke bilangan bulat. Misalnya fungsi plot untuk polinom
Taylor derajat n dari cosinus:


\>function plotf(n) ...


    
    
    
    endfunction
</pre>
\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>     heading="Drag the value:"); ...  
\>   plotf(nd):


![images/TugasApkom5&6Jihan25030630113-069.png](images/TugasApkom5&6Jihan25030630113-069.png)

Penjelasan hasil. Derajat n divariasikan dari 0 sampai 20 dalam 20 langkah (bilangan
bulat). Simbol @n menyisipkan nilai n ke dalam perintah Maxima. Pada derajat 2 (gambar
notebook), polinom 1 - x²/2 hanya cocok dengan cos x dekat x = 0, lalu menukik tajam.
Makin besar n, kecocokan meluas ke seluruh [0,2p].


## 8.3 Menggambar dengan mouse: dragtest

\>function dragtest ...


    
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


Penjelasan hasil. Pengguna menggambar di jendela plot dan meninggalkan jejak titik.
mousedrag() mengembalikan flag (0 = tombol papan ketik ditekan sehingga fungsi berhenti;
2 = mouse bergerak sambil ditekan), posisi mouse m, dan waktu. Tiap pergerakan
menggambar penanda dengan mark.


# 9. Gaya Plot 2D

Secara bawaan EMT menghitung tick sumbu otomatis dan memberi label pada tiap tick. Hal
ini dapat diubah dengan parameter grid. Gaya bawaan sumbu dan label dapat dimodifikasi;
label dan judul juga dapat ditambahkan manual. Untuk kembali ke gaya bawaan, gunakan
reset().


\>aspect();

\>figure(3,4); ...  
\>     figure(1); plot2d("x^3-x",grid=0); ... // tanpa grid, bingkai, atau sumbu

\>  figure(2); plot2d("x^3-x",grid=1); ... // sumbu x-y

\>  figure(3); plot2d("x^3-x",grid=2); ... // tick bawaan

\>  figure(4); plot2d("x^3-x",grid=3); ... // sumbu x-y dengan label di dalam

\>  figure(5); plot2d("x^3-x",grid=4); ... // tanpa tick, hanya label

\>  figure(6); plot2d("x^3-x",grid=5); ... // bawaan, tanpa margin

\>  figure(7); plot2d("x^3-x",grid=6); ... // hanya sumbu

\>  figure(8); plot2d("x^3-x",grid=7); ... // hanya sumbu, tick di sumbu

\>  figure(9); plot2d("x^3-x",grid=8); ... // hanya sumbu, tick lebih halus di sumbu

\>  figure(10); plot2d("x^3-x",grid=9); ... // bawaan, tick kecil di dalam

\>  figure(11); plot2d("x^3-x",grid=10); ... // tanpa tick, hanya sumbu

\>figure(0):


![images/TugasApkom5&6Jihan25030630113-070.png](images/TugasApkom5&6Jihan25030630113-070.png)

Catatan: Perbedaan dalam sumber. Daftar arti nilai grid pada komentar contoh di atas
tidak persis sama dengan daftar pada rujukan lengkap plot2d() di akhir notebook
(misalnya grid=2 "tick bawaan" vs "grid normal", grid=6 "hanya sumbu" vs "tick di
bingkai"). Karena itu, cara paling aman adalah menjalankan contoh ini sendiri dan
mencocokkan tampilan dengan nomornya.
Penjelasan hasil. Sebelas grafik kurva x³-x yang sama dengan gaya grid 0 sampai 10 dalam
susunan 3×4 (11 sel terisi). Perbedaannya terletak pada ada tidaknya bingkai, sumbu,
grid, label, dan letak tick.


Parameter &lt;frame mematikan bingkai dan framecolor=blue mewarnai bingkai biru. Bila ingin
tick sendiri, pakai style=0 (di sini grid=0) lalu tambahkan semuanya kemudian.


\>aspect(1.5);

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // tambahkan bingkai dan grid


![images/TugasApkom5&6Jihan25030630113-071.png](images/TugasApkom5&6Jihan25030630113-071.png)

Penjelasan hasil. Kurva digambar tanpa dekorasi, lalu bingkai ditambahkan, serta garis
grid hanya di x = -1, 0, 1 dan y = 0. Jadi grid dapat dibuat sesuai kebutuhan.


Untuk judul plot dan label sumbu:


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // atur warna teks menjadi hitam

\>title(latex("y=e^x")); // judul di atas plot

\>xlabel(latex("x")); // "x" untuk sumbu x

\>ylabel(latex("y"),\>vertical); // "y" vertikal untuk sumbu y

\>label(latex("(0,1)"),0,1,color=blue): // label sebuah titik


![images/TugasApkom5&6Jihan25030630113-072.png](images/TugasApkom5&6Jihan25030630113-072.png)

Penjelasan hasil. Grafik y = e^x pada [-1,1] dengan judul LaTeX, label sumbu, dan label
biru di titik (0,1), yaitu titik potong sumbu y.


Sumbu dapat digambar terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/TugasApkom5&6Jihan25030630113-073.png](images/TugasApkom5&6Jihan25030630113-073.png)

Penjelasan hasil. Grafik tanpa grid dan bingkai, dengan sumbu x dan y berpanah yang
berpotongan di titik asal, sehingga tampilannya mirip gambar di buku teks.


Teks pada plot dapat diatur dengan label(). Pada contoh berikut "lc" berarti lower
center (tengah-bawah) yang mengatur posisi label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // hitung titik minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // beri label di situ


![images/TugasApkom5&6Jihan25030630113-074.png](images/TugasApkom5&6Jihan25030630113-074.png)

\>plot2d(&f(x),-1,1,-2,2); // fungsi

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // turunan

\>labelbox(["f","f'"],["-","--"],[black,red]): // kotak label


![images/TugasApkom5&6Jihan25030630113-075.png](images/TugasApkom5&6Jihan25030630113-075.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/TugasApkom5&6Jihan25030630113-076.png](images/TugasApkom5&6Jihan25030630113-076.png)

Penjelasan hasil. fmin(f,0,1) mencari minimum f pada [0,1], yaitu x0 = 1/v3 ˜ 0,577
dengan f(x0) ˜ -0,385 (turunan 3x²-1 = 0). Label "Rel. Min." diletakkan di titik itu.
Pada grafik berikutnya f (hitam) dan f' = 3x²-1 (merah putus-putus) digambar bersama; f'
bernilai nol di titik ekstrem f. Grafik terakhir menunjukkan bahwa y = 1 + x adalah
garis singgung e^x di (0,1) dan selalu berada di bawah kurva.


Gaya sumbu juga dapat diatur dengan gridstyle:


\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray); ...  
\>     plot2d("x^3-x",grid=1); ...  
\>     settitle("y=x^3-x",color=black); ...  
\>     label("x",2,0,pos="bc",color=gray); ...  
\>     label("y",0,6,pos="cl",color=gray); ...  
\>     reset():


![images/TugasApkom5&6Jihan25030630113-077.png](images/TugasApkom5&6Jihan25030630113-077.png)

Penjelasan hasil. Sumbu berpanah abu-abu dengan judul hitam serta label "x" dan "y" di
ujung sumbu; reset() di akhir mengembalikan semua gaya ke bawaan.


## 9.1 Kendali penuh: fullwindow()

Perintah fullwindow() memperluas jendela plot karena ruang untuk label di luar jendela
tidak lagi diperlukan. Gunakan shrinkwindow() atau reset() untuk mengembalikan bawaan.


\>fullwindow; ...  
\>     gridstyle(color=darkgray,textcolor=darkgray); ...  
\>     plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>     xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>     yaxis(0,4,"y",style="-\>"); ...  
\>     yaxis(-2,1:4,\>left); ...  
\>     yaxis(2,2^(-2:2),style=".",<left); ...  
\>     labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>     reset:


![images/TugasApkom5&6Jihan25030630113-078.png](images/TugasApkom5&6Jihan25030630113-078.png)

Penjelasan hasil. Tiga kurva y = 2^x, y = 1, dan y = 2^(-x) berpotongan di (0,1).
Sumbu-sumbu digambar manual, termasuk sumbu y tambahan di sisi kiri dan kanan dengan
tick berbeda (tick di kanan pada 2^(-2:2) = 0,25; 0,5; 1; 2; 4).


Contoh lain dengan string Unicode dan sumbu di luar area plot:


\>aspect(1.5);

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>     xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero); ...  
\>     xgrid((0:0.5:2)\*pi,<ticks); ...  
\>     yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>     labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>     xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/TugasApkom5&6Jihan25030630113-079.png](images/TugasApkom5&6Jihan25030630113-079.png)

Penjelasan hasil. sin (merah) dan cos (hijau) pada [0,2p] dengan sumbu x di y = -1,1
berlabel 0, p, 2p (tanda Unicode p), dan sumbu y di x = -0,1p; label sumbu "f" dan
"f(f)".


# 10. Menggambar Data 2D

Bila x dan y adalah vektor data, data itu dipakai sebagai koordinat x dan y suatu kurva.
Pada kasus ini a, b, c, d atau jari-jari r dapat ditentukan, atau jendela plot
menyesuaikan data secara otomatis. Alternatifnya, &gt;square menjaga rasio persegi.
Menggambar ekspresi sebenarnya hanyalah singkatan dari plot data: fungsi plot2d
menghitung data dari rentang dan nilai x, secara bawaan dengan evaluasi adaptif. Untuk
plot titik pakai &gt;points, untuk campuran garis dan titik pakai &gt;addpoints.


Untuk plot data diperlukan satu atau beberapa baris nilai x dan satu atau beberapa baris
nilai y. Vektor baris x dan y menggambar satu fungsi; matriks x dan y digambar baris
demi baris.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/TugasApkom5&6Jihan25030630113-080.png](images/TugasApkom5&6Jihan25030630113-080.png)

Penjelasan hasil. Fungsi x·e^(-x²) (fungsi ganjil): berosilasi ke bawah di x &lt; 0 dan ke
atas di x &gt; 0 dengan ekstrem di x = ±1/v2 ˜ ±0,707 (nilai ±0,429), lalu menuju nol.


Data juga dapat digambar sebagai titik dengan points=true. Plot bekerja seperti poligon
tetapi hanya menggambar sudut-sudutnya. Pilihan style: "[]", "&lt;&gt;", "o", ".", "..", "+",
"*", "|", dan lainnya (lihat Bab 18). Untuk himpunan titik pakai &gt;points; bila warna
berupa vektor warna, tiap titik mendapat warna berbeda. Untuk matriks koordinat dan
vektor kolom, warna berlaku untuk tiap baris matriks. Parameter &gt;addpoints menambahkan
titik pada ruas garis plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // garis

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // tambahkan titik


![images/TugasApkom5&6Jihan25030630113-081.png](images/TugasApkom5&6Jihan25030630113-081.png)

\>p=polyfit(xdata,ydata,1); // dapatkan garis regresi

\>plot2d("polyval(p,x)",\>add,color=red): // tambahkan plot garis


![images/TugasApkom5&6Jihan25030630113-082.png](images/TugasApkom5&6Jihan25030630113-082.png)

Penjelasan hasil. Lima titik data dihubungkan garis putus-titik dan setiap titik
ditandai lingkaran. polyfit(xdata,ydata,1) mencocokkan polinom derajat 1 (garis regresi
kuadrat terkecil); garis merah turun landai, menunjukkan kecenderungan penurunan data.
polyval(p,x) mengevaluasi polinom hasil regresi.


# 11. Menggambar Daerah yang Dibatasi Kurva

## 11.1 Teori

Plot data sebenarnya adalah poligon. Poligon dapat diisi (diarsir) dengan filled=true.
Pilihan style: "", "/", "\", "\/" (dan "#" untuk isi penuh), warna isi diatur dengan
fillcolor, sedangkan &lt;outline mencegah penggambaran batas untuk semua gaya kecuali gaya
bawaan.


\>t=linspace(0,2pi,1000); // parameter kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot kurva

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // isi kurva

\>figure(0):


![images/TugasApkom5&6Jihan25030630113-083.png](images/TugasApkom5&6Jihan25030630113-083.png)

Penjelasan hasil. Kurva spiral logaritmik x = e^(t/p) sin t, y = e^(t/p) cos t: radius
membesar seiring t. Kiri hanya garis kurva, kanan versi yang diarsir merah dengan garis
diagonal. Karena kurva tidak tertutup, EMT menutupnya dengan ruas lurus dari titik akhir
ke titik awal.


## 11.2 Elips dan segibanyak

Berikut elips berarsir, dua segienam, dan sebuah segitujuh yang dibuat dari kurva
tertutup dengan 6 atau 7 titik pada lingkaran satuan.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/TugasApkom5&6Jihan25030630113-084.png](images/TugasApkom5&6Jihan25030630113-084.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/TugasApkom5&6Jihan25030630113-085.png](images/TugasApkom5&6Jihan25030630113-085.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/TugasApkom5&6Jihan25030630113-086.png](images/TugasApkom5&6Jihan25030630113-086.png)

\>t=linspace(0,2pi,7); ...  
\>     plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/TugasApkom5&6Jihan25030630113-087.png](images/TugasApkom5&6Jihan25030630113-087.png)

Penjelasan hasil. Elips x = sin t, y = 0,5 cos t memiliki setengah sumbu 1 dan 0,5. Di
EMT, linspace(a,b,n) membagi interval menjadi n bagian sehingga menghasilkan n+1 titik.
Maka linspace(0,2pi,6) memberi 7 titik pada sudut 0°, 60°, ..., 360° (titik pertama dan
terakhir sama) dan terbentuk segienam beraturan; linspace(0,2pi,7) memberi segitujuh.
Gaya "#" mengisi penuh dengan warna hijau bawaan.


## 11.3 Himpunan solusi pertidaksamaan linear

Berikut himpunan nilai maksimum empat kondisi linear yang kurang dari atau sama dengan
3, yaitu A[k]·v = 3 untuk semua baris A. Agar sudutnya rapi dipakai n yang relatif
besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/TugasApkom5&6Jihan25030630113-088.png](images/TugasApkom5&6Jihan25030630113-088.png)

Penjelasan hasil. Daerah layak 2x+y = 3, x+2y = 3, x = -3, y = -3 berbentuk segi empat.
Titik sudutnya adalah (-3,-3), (3,-3), (1,1), dan (-3,3). Ini adalah visualisasi daerah
penyelesaian sistem pertidaksamaan linear (seperti pada program linear). level=[0;3]
menandai {(x,y): 0 = f = 3}; karena f = max(2x+y, x+2y, -x, -y) = 0 di seluruh bidang,
hanya batas atas 3 yang membatasi.


## 11.4 Kurva Lissajous terisi

\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);

\>plot2d(x,y,<grid,<frame,\>filled):


![images/TugasApkom5&6Jihan25030630113-089.png](images/TugasApkom5&6Jihan25030630113-089.png)

Penjelasan hasil. Kurva Lissajous x = cos 3t, y = sin 4t yang berpotongan sendiri.
Pengisian memakai aturan lilitan (winding rule) sehingga petak-petak terisi dan kosong
bergantian seperti papan catur.


## 11.5 Interval sebagai pita galat

Vektor interval digambar terhadap nilai x sebagai daerah terisi di antara batas bawah
dan atas interval. Ini berguna untuk menggambar galat perhitungan, dan juga galat
statistik.


\>t=0:0.1:1; ...  
\>     plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|"); ...  
\>     plot2d(t,t,add=true):


![images/TugasApkom5&6Jihan25030630113-090.png](images/TugasApkom5&6Jihan25030630113-090.png)

\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/TugasApkom5&6Jihan25030630113-091.png](images/TugasApkom5&6Jihan25030630113-091.png)

Penjelasan hasil. Contoh pertama menunjukkan pita acak di sekitar garis y = t (batas
atas dan bawah acak), diarsir vertikal. Contoh kedua: ~a,b~ adalah notasi interval,
sehingga x^3-x dihitung dengan aritmetika interval dan hasilnya pita tipis di sekitar
kurva x³-x yang menunjukkan ketidakpastian ±0,01 pada x.


## 11.6 Mengisi daerah nilai fungsi dua variabel

Daerah nilai suatu fungsi dapat diisi. Untuk itu level harus matriks 2×n: baris pertama
batas bawah dan baris kedua batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasApkom5&6Jihan25030630113-092.png](images/TugasApkom5&6Jihan25030630113-092.png)

\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/TugasApkom5&6Jihan25030630113-093.png](images/TugasApkom5&6Jihan25030630113-093.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/TugasApkom5&6Jihan25030630113-094.png](images/TugasApkom5&6Jihan25030630113-094.png)

Penjelasan hasil. Contoh pertama mengarsir cincin lonjong yaitu daerah di antara dua
kurva level f = 0 dan f = 1. Contoh kedua mengarsir daerah -1 = (x²+y²)² - x² + y² = 0
yang berbentuk lemniskat (angka delapan mendatar, dua gelungnya). Contoh ketiga
menggambar kurva parametrik x = cos t, y = sin³t dan mengisinya.


# 12. Grafik Fungsi Parametrik

## 12.1 Teori

Kurva parametrik di bidang ditulis ?(t) = (x(t), y(t)) untuk t pada suatu interval.
Nilai x tidak harus terurut; (x,y) hanya menggambarkan kurva. Bila x terurut, kurvanya
menjadi grafik fungsi. Pada contoh berikut spiral


?(t) = t · (cos(2pt), sin(2pt))
digambar. Diperlukan banyak titik agar mulus, atau fungsi adaptive() untuk mengevaluasi
ekspresi.


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/TugasApkom5&6Jihan25030630113-095.png](images/TugasApkom5&6Jihan25030630113-095.png)

\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/TugasApkom5&6Jihan25030630113-096.png](images/TugasApkom5&6Jihan25030630113-096.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/TugasApkom5&6Jihan25030630113-097.png](images/TugasApkom5&6Jihan25030630113-097.png)

Penjelasan hasil. Dua contoh pertama menggambar spiral Archimedes r = t (jari-jari
tumbuh linear dari 0 ke 1 dalam satu putaran penuh); dengan dua ekspresi dan xmin,xmax
hasilnya sama persis. Contoh ketiga menggambar spiral logaritmik r = e^(-t) yang
menyusut dari jari-jari 1 ke e^(-1) ˜ 0,37 dalam satu putaran.


Contoh berikutnya menggambar kurva


?(t) = (r(t) cos t, r(t) sin t),   r(t) = 1 + sin(3t)/2


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasApkom5&6Jihan25030630113-098.png](images/TugasApkom5&6Jihan25030630113-098.png)

Penjelasan hasil. Ini kurva kutub r = 1 + ½ sin 3?, berbentuk bunga tiga kelopak
membulat. Karena r berkisar antara 0,5 dan 1,5, kurva tidak melewati titik asal. Daerah
di dalamnya diarsir merah.


# 13. Menggambar Grafik Bilangan Kompleks

Larik bilangan kompleks juga dapat digambar; titik-titik grid akan dihubungkan. Bila
jumlah garis grid ditentukan (atau vektor 1×2 garis grid) lewat argumen cgrid, hanya
garis grid itu yang tampak. Matriks bilangan kompleks otomatis digambar sebagai grid di
bidang kompleks. Pada contoh berikut digambar citra lingkaran satuan di bawah fungsi
eksponen; cgrid menyembunyikan sebagian kurva grid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/TugasApkom5&6Jihan25030630113-099.png](images/TugasApkom5&6Jihan25030630113-099.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/TugasApkom5&6Jihan25030630113-100.png](images/TugasApkom5&6Jihan25030630113-100.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/TugasApkom5&6Jihan25030630113-101.png](images/TugasApkom5&6Jihan25030630113-101.png)

Penjelasan hasil. Matriks z = r·e^(ia) adalah grid kutub pada cakram satuan (lingkaran
konsentris dan jari-jari). Gambar pertama menampilkan grid itu, dengan cgrid=10 hanya
tiap sepuluh garis yang digambar. Gambar kedua adalah citra grid di bawah e^z: lingkaran
konsentris berubah menjadi kurva tertutup yang digeser ke kanan (pusat sekitar bilangan
kompleks 1) dan jari-jari menjadi kurva yang memancar; pemetaan eksponen ini konformal
sehingga sudut potong tetap tegak lurus. Gambar ketiga menambahkan titik-titik grid
sebagai kotak kecil.


Vektor bilangan kompleks otomatis digambar sebagai kurva di bidang kompleks dengan
bagian real sebagai x dan bagian imajiner sebagai y. Contoh: lingkaran satuan ?(t) =
e^(it).


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/TugasApkom5&6Jihan25030630113-102.png](images/TugasApkom5&6Jihan25030630113-102.png)

Penjelasan hasil. Penjumlahan dua putaran: vektor e^(it) (satu putaran) dan e^(4it)
(empat putaran) menghasilkan kurva bersimpul yang mirip pola spirograf. Jarak maksimum
dari titik asal adalah 2.


# 14. Plot Statistik

Banyak fungsi dikhususkan untuk plot statistik; salah satu yang sering dipakai adalah
plot kolom. Jumlah kumulatif nilai berdistribusi normal baku (0,1) menghasilkan jalan
acak (random walk).


\>plot2d(cumsum(randnormal(1,1000))):


![images/TugasApkom5&6Jihan25030630113-103.png](images/TugasApkom5&6Jihan25030630113-103.png)

\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/TugasApkom5&6Jihan25030630113-104.png](images/TugasApkom5&6Jihan25030630113-104.png)

Penjelasan hasil. Grafik pertama: jalan acak satu dimensi dengan 1000 langkah; grafik
berfluktuasi naik-turun tanpa kecenderungan tetap. Grafik kedua: jalan acak dua dimensi
(X[1] sebagai x, X[2] sebagai y), lintasan acak yang berkelok-kelok. Hasil berbeda tiap
dijalankan.


\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/TugasApkom5&6Jihan25030630113-105.png](images/TugasApkom5&6Jihan25030630113-105.png)

\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/TugasApkom5&6Jihan25030630113-106.png](images/TugasApkom5&6Jihan25030630113-106.png)

Penjelasan hasil. Diagram batang dari jumlah kumulatif sepuluh bilangan acak (tinggi
batang naik monoton) dengan arsiran miring biru. Kemudian diagram batang suhu bulanan
dengan label nama bulan; suhu puncak 30 pada Juli dan terendah 8 pada Desember (batang
diarsir garis mendatar merah).


\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/TugasApkom5&6Jihan25030630113-107.png](images/TugasApkom5&6Jihan25030630113-107.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/TugasApkom5&6Jihan25030630113-108.png](images/TugasApkom5&6Jihan25030630113-108.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/TugasApkom5&6Jihan25030630113-109.png](images/TugasApkom5&6Jihan25030630113-109.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/TugasApkom5&6Jihan25030630113-110.png](images/TugasApkom5&6Jihan25030630113-110.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/TugasApkom5&6Jihan25030630113-111.png](images/TugasApkom5&6Jihan25030630113-111.png)

Penjelasan hasil. (1) Histogram batang koefisien binomial C(10,k). (2) Garis dengan
titik kotak untuk data yang sama. (3) Awan 1000 titik normal bivariat: sebaran bulat
dengan kepadatan tertinggi di titik asal. (4) Histogram relatif 1000 sampel normal
(&gt;distribution) yang menyerupai lonceng. (5) qnormal dengan rata-rata 2,5 dan simpangan
baku 0,5 diplot terisi: lonceng setinggi 1/(0,5v(2p)) ˜ 0,80.


Untuk menggambar distribusi statistik eksperimental, gunakan distribution=n pada plot2d.


\>w=randexponential(1,1000); // distribusi eksponensial

\>plot2d(w,\>distribution): // atau distribution=n dengan n interval


![images/TugasApkom5&6Jihan25030630113-112.png](images/TugasApkom5&6Jihan25030630113-112.png)

\>w=normal(1000); // distribusi normal 0-1

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // batas interval v

\>plot2d(x,y,\>bar):


![images/TugasApkom5&6Jihan25030630113-113.png](images/TugasApkom5&6Jihan25030630113-113.png)

\>statplot(1:10,cumsum(random(10)),"b"):


![images/TugasApkom5&6Jihan25030630113-114.png](images/TugasApkom5&6Jihan25030630113-114.png)

Penjelasan hasil. Histogram data eksponensial menurun dari kiri ke kanan (bentuk khas
distribusi eksponensial). histo menghitung frekuensi pada interval batas tak seragam v,
sehingga lebar batang berbeda. Perhatikan bahwa lebar batang tidak seragam; tinggi
batang itu jumlah data (bukan kepadatan). statplot dengan gaya "b" menggambar garis
dengan penanda.


\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/TugasApkom5&6Jihan25030630113-115.png](images/TugasApkom5&6Jihan25030630113-115.png)

\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/TugasApkom5&6Jihan25030630113-116.png](images/TugasApkom5&6Jihan25030630113-116.png)

Penjelasan hasil. Probabilitas binomial B(10; 1/2) yaitu C(10,i)/2¹° (puncak 252/1024 ˜
0,246 di i = 5), digambar dengan lingkaran biru. Kemudian plot batang: x harus terurut
dan satu elemen lebih panjang daripada y; batang membentang dari x[i] ke x[i+1] dengan
tinggi y[i]. Jika x sama panjang dengan y, x diperpanjang satu elemen dengan jarak
terakhir.


Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat diberikan eksplisit
dalam xv dan yv, atau dihitung dari distribusi empiris xv dengan &gt;distribution (atau
distribution=n). Histogram nilai xv dihitung otomatis dengan &gt;histogram. Jika &gt;even
ditentukan, nilai xv dihitung pada interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/TugasApkom5&6Jihan25030630113-117.png](images/TugasApkom5&6Jihan25030630113-117.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/TugasApkom5&6Jihan25030630113-118.png](images/TugasApkom5&6Jihan25030630113-118.png)

\>columnsplot(m,k):


![images/TugasApkom5&6Jihan25030630113-119.png](images/TugasApkom5&6Jihan25030630113-119.png)

\>plot2d(random(600)\*6,histogram=6):


![images/TugasApkom5&6Jihan25030630113-120.png](images/TugasApkom5&6Jihan25030630113-120.png)

\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/TugasApkom5&6Jihan25030630113-121.png](images/TugasApkom5&6Jihan25030630113-121.png)

\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/TugasApkom5&6Jihan25030630113-122.png](images/TugasApkom5&6Jihan25030630113-122.png)

\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/TugasApkom5&6Jihan25030630113-123.png](images/TugasApkom5&6Jihan25030630113-123.png)

Penjelasan hasil. Dengan 10000 sampel dan 50 interval, histogram normal makin mulus.
Plot batang binomial dapat juga dibuat dengan columnsplot. Histogram data seragam 600
titik pada [0,6] dengan 6 interval memiliki tinggi sekitar 100 tiap batang (fluktuasi
acak). Gaya "\/" menghasilkan arsiran silang. even=true memakai interval bilangan bulat
(data intrandom berupa bilangan bulat 1..10). Terakhir, pelemparan dadu 6000 kali
menghasilkan frekuensi tiap sisi sekitar 1000.


\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/TugasApkom5&6Jihan25030630113-124.png](images/TugasApkom5&6Jihan25030630113-124.png)

\>M=normal(5,1000); boxplot(quartiles(M)):


![images/TugasApkom5&6Jihan25030630113-125.png](images/TugasApkom5&6Jihan25030630113-125.png)

Penjelasan hasil. Histogram sampel normal ditumpuk dengan kurva kepadatan normal baku
(merah): keduanya cocok, menandakan sampel mengikuti distribusi normal.
boxplot(quartiles(M)) menggambar diagram kotak-garis lima sampel; kotak menunjukkan
kuartil pertama sampai ketiga, garis tengah median. Menurut definisi, pencilan pada
boxplot adalah data yang melebihi 1,5 kali rentang 50% tengah.


# 15. Fungsi Implisit

## 15.1 Teori

Plot implisit menampilkan garis level penyelesaian f(x,y) = level, dengan "level" berupa
satu nilai atau vektor nilai. Bila level="auto", akan ada nc garis level yang tersebar
merata antara minimum dan maksimum fungsi. Warna lebih gelap atau lebih terang dapat
ditambahkan dengan &gt;hue untuk menunjukkan nilai fungsi. Untuk fungsi implisit, xv harus
berupa fungsi atau ekspresi dalam parameter x dan y, atau bisa berupa matriks nilai.
Himpunan f(x,y) = c untuk satu atau beberapa konstanta c digambar dengan parameter
level=c; skema warna latar dapat ditampilkan; parameter n menentukan kehalusan plot.


\>aspect(1.5);

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/TugasApkom5&6Jihan25030630113-126.png](images/TugasApkom5&6Jihan25030630113-126.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // definisikan ekspresi f(x,y)

\>plot2d(expr,level=0): // solusi f(x,y)=0


![images/TugasApkom5&6Jihan25030630113-127.png](images/TugasApkom5&6Jihan25030630113-127.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // bagus


![images/TugasApkom5&6Jihan25030630113-128.png](images/TugasApkom5&6Jihan25030630113-128.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // lebih bagus


![images/TugasApkom5&6Jihan25030630113-129.png](images/TugasApkom5&6Jihan25030630113-129.png)

Penjelasan hasil. Kurva x² + y² - xy - x = 0 adalah elips miring (bentuk kuadrat definit
positif) yang melalui (0,0), (1,0), dan (1,1) karena substitusi titik-titik itu
menghasilkan 0. Kemudian himpunan solusi 2x² + xy + 3y4 + y = 0 berupa kurva tertutup
lonjong. Dengan level=0:0.5:20 digambar 41 garis level, dengan warna latar menunjukkan
nilai fungsi (&gt;hue abu-abu; &gt;spectral berwarna spektrum). Pusat lembah berada di sekitar
titik terendah fungsi.


Hal ini bekerja juga untuk plot data, tetapi rentang untuk label sumbu harus ditentukan.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/TugasApkom5&6Jihan25030630113-130.png](images/TugasApkom5&6Jihan25030630113-130.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/TugasApkom5&6Jihan25030630113-131.png](images/TugasApkom5&6Jihan25030630113-131.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/TugasApkom5&6Jihan25030630113-132.png](images/TugasApkom5&6Jihan25030630113-132.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/TugasApkom5&6Jihan25030630113-133.png](images/TugasApkom5&6Jihan25030630113-133.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/TugasApkom5&6Jihan25030630113-134.png](images/TugasApkom5&6Jihan25030630113-134.png)

Penjelasan hasil. Matriks z diisi nilai ekspresi pada grid; x dan y menentukan sumbu.
Kurva x³ = y² (merah tebal) adalah kurva cusp (titik puncak di titik asal). Setelah
noise normal ditambahkan ke z, garis level 0,5 menjadi bergerigi dan terpecah,
menunjukkan sensitivitas kurva level terhadap derau. Pita-pita abu-abu pada contoh
terakhir adalah daerah antar level [0; 0,05], [0,2; 0,25], dan seterusnya, dengan
rentang tiap pita ditentukan baris kedua dikurangi baris pertama.


\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/TugasApkom5&6Jihan25030630113-135.png](images/TugasApkom5&6Jihan25030630113-135.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/TugasApkom5&6Jihan25030630113-136.png](images/TugasApkom5&6Jihan25030630113-136.png)

Penjelasan hasil. Kurva kubik x² + y³ + xy = 1 yang bagian kirinya melengkung seperti
gelombang. Elips-elips x² + 2y² - xy = c untuk c = 0 sampai 10 dalam jarak 0,1 membentuk
elips bersarang yang memusat di titik asal.


## 15.2 Mengisi daerah level

Himpunan a = f(x,y) = b dapat diisi dengan rentang level. Level harus matriks 2×n, baris
pertama batas bawah dan baris kedua batas atas. Alternatifnya, vektor baris sederhana
dapat dipakai untuk level dengan parameter dl yang memperluas nilai level menjadi
interval.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasApkom5&6Jihan25030630113-137.png](images/TugasApkom5&6Jihan25030630113-137.png)

\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/TugasApkom5&6Jihan25030630113-138.png](images/TugasApkom5&6Jihan25030630113-138.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/TugasApkom5&6Jihan25030630113-139.png](images/TugasApkom5&6Jihan25030630113-139.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/TugasApkom5&6Jihan25030630113-140.png](images/TugasApkom5&6Jihan25030630113-140.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/TugasApkom5&6Jihan25030630113-141.png](images/TugasApkom5&6Jihan25030630113-141.png)

Penjelasan hasil. x4 + y4 = 1 adalah daerah "persegi membulat" (superellipse) berarsir
miring biru. Dengan level [0,2,4; 1,3,5] tiga pita (0..1, 2..3, 4..5) diarsir sekaligus.
dl=0.1 membuat tiap level menjadi pita selebar 0,1, sehingga garis tebal tampak sebagai
kurva level. Grafik sin x cos y diwarnai skala abu-abu dengan garis level; terlihat pola
periodik berselang-seling bergantian maksimum dan minimum di tiap sel berukuran p.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/TugasApkom5&6Jihan25030630113-142.png](images/TugasApkom5&6Jihan25030630113-142.png)

\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/TugasApkom5&6Jihan25030630113-143.png](images/TugasApkom5&6Jihan25030630113-143.png)

Penjelasan hasil. Daerah (x²+y²-1)³ - x²y³ = 0 adalah kurva hati (heart curve) yang
diisi penuh merah. Parameter &lt;outline mencegah gambar garis batas. Contoh terakhir
menggambar solusi x³ - xy + x²y² = 1 (level 1), berupa dua cabang kurva yang mendekati
sumbu y; sumber menulis ‘= 6’ pada teksnya, tetapi kode memakai level = 1.


# 16. Plot Khusus: Starplot, Impuls Logaritmik, dan Animasi

Kadang diinginkan plot yang tidak dapat dilakukan plot2d, tetapi hampir. Berikut
fungsi-fungsi sederhana yang dapat dipakai sebagai contoh membuat plot sendiri dengan
perintah gambar tingkat rendah (window, setplot, polygon, ctext, toscreen, dan lainnya).


## 16.1 Starplot (plot bintang/radar)

\>function starplot1 (v, style="/", color=green, lab=none) ...


    
    endfunction
</pre>
\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/TugasApkom5&6Jihan25030630113-144.png](images/TugasApkom5&6Jihan25030630113-144.png)

Penjelasan hasil. Fungsi ini menggambar sepuluh nilai (acak normal dengan rata-rata 5)
sebagai segitiga-segitiga yang berpusat di titik asal: tiap nilai v[i] menentukan jarak
titik sudut pada arah sudut 2pi/n, sehingga membentuk bintang atau radar. Tidak ada grid
atau tick; seluruh jendela dipakai. reset sebelum pengujian memulihkan bawaan grafik
(tidak perlu bila yakin plot Anda berjalan benar). Label 1 sampai 10 ditaruh di luar
tiap sudut.


## 16.2 Plot impuls logaritmik

Plot2d dapat melakukan plot logaritmik, tetapi tidak untuk batang impuls. Fungsi berikut
membuatnya.


\>function logimpulseplot1 (x,y) ...


    
    
    endfunction
</pre>
\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/TugasApkom5&6Jihan25030630113-145.png](images/TugasApkom5&6Jihan25030630113-145.png)

Penjelasan hasil. Nilai y dipetakan ke log10(y) agar skala sumbu vertikal logaritmik,
lalu batang impuls digambar dan grid y diberi label 10^i. Data uji berasal dari
distribusi eksponensial (-ln(U)·200); batang bervariasi antara sekitar 10¹ dan 10³.


## 16.3 Animasi kurva Lissajous

Animasi kurva 2D memakai plot langsung. Perintah plot(x,y) hanya menggambar kurva pada
jendela plot; setplot(a,b,c,d) mengatur jendela itu. Fungsi wait(0) memaksa gambar
muncul; bila tidak, penggambaran ulang berlangsung dalam selang waktu jarang.


\>function animliss (n,m) ...


    
    endfunction
</pre>
\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


Penjelasan hasil. Kurva Lissajous x = sin(2t), y = cos(3t + f) digambar ulang
terus-menerus sementara fase f bertambah 0,02 tiap bingkai, sehingga kurva tampak
berputar dan berubah bentuk. Tekan sembarang tombol (ENTER) untuk berhenti. Setelah
keluar, warna bingkai dan lebar garis dikembalikan.


# 17. Plot Logaritmik

EMT memakai parameter logplot untuk skala logaritmik. Plot logaritmik dapat digambar
dengan skala logaritmik pada y (logplot=1), pada x dan y (logplot=2), atau pada x
(logplot=3).


* 
logplot=1 : logaritmik pada sumbu y

* 
logplot=2 : logaritmik pada sumbu x dan y

* 
logplot=3 : logaritmik pada sumbu x


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/TugasApkom5&6Jihan25030630113-146.png](images/TugasApkom5&6Jihan25030630113-146.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/TugasApkom5&6Jihan25030630113-147.png](images/TugasApkom5&6Jihan25030630113-147.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/TugasApkom5&6Jihan25030630113-148.png](images/TugasApkom5&6Jihan25030630113-148.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/TugasApkom5&6Jihan25030630113-149.png](images/TugasApkom5&6Jihan25030630113-149.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/TugasApkom5&6Jihan25030630113-150.png](images/TugasApkom5&6Jihan25030630113-150.png)

\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/TugasApkom5&6Jihan25030630113-151.png](images/TugasApkom5&6Jihan25030630113-151.png)

Penjelasan hasil. Pada skala log-y, fungsi eksponensial menjadi hampir lurus. Fungsi
e^(x³-x)x² naik dari 10° sampai sekitar 105° pada [1,5]. e^(x+sin x) menjadi garis
bergelombang naik (kemiringan rata-rata 1/ln 10 ˜ 0,43 dekade per satuan x). Pada
logplot=2 (log-log), fungsi pangkat menjadi garis lurus; pada data y = x² - x dengan x =
10^(1:20) garis lurus dengan kemiringan 2 (karena y ˜ x²). G(x) pada skala log-y tumbuh
lebih cepat daripada eksponensial. Dengan logplot=3, ln(x(2+sin(x/100))) berkelakuan
linear terhadap log x ditambah gelombang. Skala log berguna untuk data yang rentang
nilainya sangat lebar.


# 18. Rujukan Lengkap Fungsi plot2d()

Fungsi serbaguna untuk plot di bidang (plot 2D). Fungsi ini dapat menggambar fungsi satu
variabel, plot data, kurva di bidang, plot batang, grid bilangan kompleks, dan plot
implisit fungsi dua variabel.


## 18.1 Parameter utama

* 
x,y : persamaan, fungsi, atau vektor data

* 
a,b,c,d : area plot (bawaan a=-2, b=2)

* 
r : bila r diberikan, a=cx-r, b=cx+r, c=cy-r, d=cy+r; r dapat berupa vektor [rx,ry] atau

* 
[rx1,rx2,ry1,ry2]

* 
xmin,xmax : rentang parameter untuk kurva

* 
auto : tentukan rentang y otomatis (bawaan)

* 
square : bila benar, usahakan rentang x-y persegi

* 
n : jumlah interval (bawaan: adaptif)

* 
grid : 0 = tanpa grid dan label; 1 = hanya sumbu; 2 = grid normal; 3 = sumbu di dalam; 4

* 
= tanpa grid; 5 = grid penuh termasuk margin; 6 = tick di bingkai; 7 = hanya sumbu; 8 =

* 
hanya sumbu, sub-tick

* 
frame : 0 = tanpa bingkai

* 
framecolor : warna bingkai dan grid

* 
margin : bilangan antara 0 dan 0,4 untuk margin di sekitar plot

* 
color : warna kurva; bila vektor warna, dipakai untuk tiap baris matriks plot. Untuk

* 
plot titik sebaiknya vektor kolom; bila vektor baris atau matriks penuh dipakai, berlaku

* 
untuk tiap titik data

* 
thickness : ketebalan garis (dapat kurang dari 1 untuk garis sangat tipis)

* 
style : gaya garis, penanda, dan isi (lihat Subbab 18.2)

* 
points : gambar titik tunggal, bukan ruas garis

* 
addpoints : bila benar, gambar ruas garis sekaligus titik

* 
add : tambahkan plot ke plot yang ada

* 
user : aktifkan interaksi pengguna untuk fungsi

* 
delta : ukuran langkah untuk interaksi pengguna

* 
bar : plot batang (x batas interval, y nilai interval)

* 
histogram : gambar frekuensi x pada n subinterval

* 
distribution=n : gambar distribusi x dengan n subinterval

* 
even : pakai nilai bulat untuk histogram otomatis

* 
steps : gambar fungsi sebagai fungsi tangga (steps=1,2)

* 
adaptive : pakai plot adaptif (n adalah jumlah langkah minimum)

* 
level : gambar garis level fungsi implisit dua variabel

* 
outline : gambar batas daerah level. Bila level matriks 2×n, rentang level diisi dengan

* 
gaya isi yang diberikan; bila outline benar, batas digambar dengan warna kontur

* 
hue : tambahkan warna ke plot level untuk menunjukkan nilai fungsi

* 
contour : pakai plot level dengan level otomatis

* 
nc : jumlah garis level otomatis

* 
title : judul plot (bawaan ""); dapat string Unicode atau gambar rumus LaTeX

* 
xl, yl : label sumbu x dan y

* 
smaller : bila &gt; 0, ruang di kiri untuk label lebih besar

* 
vertical : mengaktifkan/menonaktifkan label vertikal; nilai 1 hanya teks vertikal, nilai

* 
2 memakai label numerik vertikal pada sumbu y

* 
filled : isi plot kurva

* 
fillcolor : warna isi untuk batang dan kurva terisi

* 
logplot : 1 = log pada y; 2 = log pada xy; 3 = log pada x

* 
own : string yang menunjuk rutin plot sendiri; dengan &gt;user diperoleh interaksi seperti

* 
plot2d; rentang diatur sebelum tiap panggilan

* 
maps : petakan ekspresi (0 lebih cepat); fungsi selalu dipetakan

* 
contourcolor, contourwidth : warna dan lebar garis kontur

* 
clipping : mengaktifkan pemotongan (bawaan benar)

* 
cgrid : jumlah garis grid pada plot grid kompleks; sebaiknya pembagi dari ukuran matriks

* 
dikurangi 1; dapat vektor [cx,cy]


## 18.2 Daftar gaya (style)

* 
Titik: "[]", "&lt;&gt;", ".", "..", "...", "*", "+", "|", "-", "o"; berisi: "[]#", "&lt;&gt;#",

* 
"o#"; tidak transparan: "[]w", "&lt;&gt;w", "ow".

* 
Garis: "-", "--", "-.", ".", ".-.", "-.-", "-&gt;".

* 
Poligon terisi atau batang: "#", "#O", "O", "/", "\", "\/", "+", "|", "-", "t".


## 18.3 Gambaran umum

Fungsi dapat menggambar ekspresi, koleksi panggilan atau fungsi satu variabel, kurva
parametrik, data x terhadap data y, fungsi implisit, plot batang, grid kompleks, dan
poligon. Bila fungsi atau ekspresi diberikan untuk xv, plot2d() menghitung nilai pada
rentang yang diberikan; ekspresinya harus dalam variabel x. Rentang didefinisikan pada
parameter a dan b kecuali rentang bawaan dipakai. Rentang y dihitung otomatis kecuali c
dan d ditentukan, atau radius r, yang memberi rentang [-r, r] untuk x dan y. Untuk plot
fungsi, plot2d memakai evaluasi adaptif secara bawaan. Untuk mempercepat plot fungsi
rumit, matikan dengan &lt;adaptive dan, bila perlu, kurangi jumlah interval n. Selain itu
plot2d() secara bawaan memakai pemetaan (menghitung elemen demi elemen). Bila ekspresi
atau fungsi Anda dapat menangani vektor x, &lt;maps mempercepat evaluasi; plot adaptif
selalu dihitung elemen demi elemen.


Bila fungsi atau ekspresi untuk xv dan yv diberikan, plot2d() menghitung kurva dengan
nilai xv sebagai koordinat x dan nilai yv sebagai koordinat y. Dalam kasus ini rentang
parameter perlu ditentukan dengan xmin dan xmax. Ekspresi dalam string harus selalu
ekspresi dalam variabel parameter x.


# 19. Contoh Tambahan dari Buku Algebra and Trigonometry

Catatan: perintah pada bab ini belum diuji. Jalankan dengan ENTER dan perbaiki bila ada galat.
Bab ini memuat tujuh contoh dari buku Algebra and Trigonometry, 4th Edition (Stewart,
Redlin, Watson): fungsi kuadrat (Bab 3, Subbab 3.1, Contoh 1), fungsi polinom (Bab 3,
Subbab 3.2, Contoh 4), fungsi rasional (Bab 3, Contoh 5 pada pembahasan grafik fungsi
rasional), fungsi bagian demi bagian (Bab 2, Contoh 4), serta grafik fungsi sinus (Bab
trigonometri, pembahasan grafik sinus dan kosinus). Dua contoh lain (lingkaran dan
daerah antara dua kurva) dikembangkan dari materi geometri koordinat dan kalkulus dasar,
bukan salinan soal tertentu di buku. Soal untuk Contoh 19.1, 19.2, 19.3 dan 19.4 saya
periksa pada teks buku; angka dan fungsinya sesuai. Untuk Contoh 19.5 (trigonometri)
saya memilih amplitudo, periode, dan geseran sendiri.


## 19.1 Fungsi kuadrat bentuk baku (Subbab 3.1, Contoh 1)

Soal. Misalkan f(x) = 2x² - 12x + 13. (a) Nyatakan f dalam bentuk baku. (b) Tentukan
titik puncak serta titik potong sumbu x dan y. (c) Gambarkan grafik f.


f(x) = 2x^2 - 12x + 13
Teori. Fungsi kuadrat f(x) = ax² + bx + c dapat ditulis dalam bentuk baku f(x) = a(x -
h)² + k dengan melengkapkan kuadrat sempurna. Grafiknya parabola dengan titik puncak (h,
k); membuka ke atas bila a &gt; 0 dan ke bawah bila a &lt; 0.


Penyelesaian analitik. f(x) = 2(x² - 6x) + 13 = 2(x² - 6x + 9) + 13 - 18 = 2(x - 3)² -
5. Jadi titik puncak (3, -5). Titik potong sumbu y: f(0) = 13. Titik potong sumbu x dari
2x² - 12x + 13 = 0 dengan rumus kuadrat: x = (12 ± v(144 - 104))/4 = (6 ± v10)/2, yaitu
x ˜ 1,42 dan x ˜ 4,58.


Perintah EMT.


Soal: $f(x)=2x^2-12x+13$ ; bentuk baku $f(x)=2(x-3)^2-5$


\>function f(x) &= 2\*x^2-12\*x+13;

\>$&f(x)


$$2\,x^2-12\,x+13$$\>&solve(f(x)=0,x)   // akar-akar secara simbolik


    
                          6 - sqrt(10)      sqrt(10) + 6
                     [x = ------------, x = ------------]
                               2                 2
    

\>plot2d(f,0,6,title="f(x)=2x^2-12x+13",grid=6);

\>plot2d(3,-5,\>points,\>add,color=blue);

\>label("Titik puncak (3,-5)",3,-5,pos="lc");

\>x1=(6-sqrt(10))/2; x2=(6+sqrt(10))/2;

\>plot2d([x1,x2],[0,0],\>points,\>add,color=red):


![images/TugasApkom5&6Jihan25030630113-153.png](images/TugasApkom5&6Jihan25030630113-153.png)

Penjelasan hasil. Grafik berupa parabola membuka ke atas (a = 2 &gt; 0) dengan titik
terendah di (3, -5), sehingga rentang fungsi adalah [-5, 8) dan domainnya semua bilangan
real. Parabola memotong sumbu y di (0, 13) dan sumbu x di dua titik, x ˜ 1,419 dan x ˜
4,581, yang simetris terhadap sumbu x = 3 (rata-ratanya 3). Titik merah menandai akar;
kotak biru menandai puncak.


## 19.2 Fungsi polinom dalam bentuk faktor (Subbab 3.2, Contoh 4)

Soal. Gambarkan grafik fungsi polinom P(x) = (x + 2)(x - 1)(x - 3).


P(x) = (x+2)(x-1)(x-3) = x^3 - 2x^2 - 5x + 6
Teori. Panduan menggambar polinom: (1) cari nol-nolnya (titik potong sumbu x); (2) buat
tabel nilai uji pada selang antar akar; (3) tentukan perilaku ujung (end behavior) dari
suku berpangkat tertinggi; (4) hubungkan titik-titik dengan kurva mulus. Akar x = -2, 1,
3 membagi sumbu x menjadi empat selang: (-8, -2), (-2, 1), (1, 3), (3, 8).


Penyelesaian analitik. Tanda P: P(-3) = (-1)(-4)(-6) = -24 &lt; 0; P(0) = 6 &gt; 0; P(2) =
4·1·(-1) = -4 &lt; 0; P(4) = 6·3·1 = 18 &gt; 0. Jadi P negatif, positif, negatif, positif
berturut-turut. Derajat 3 dengan koefisien utama positif: P(x) ? -8 saat x ? -8 dan P(x)
? +8 saat x ? +8. Titik potong sumbu y: P(0) = 6.


Soal: $P(x)=(x+2)(x-1)(x-3)$


\>plot2d("(x+2)\*(x-1)\*(x-3)",-3,4,-12,14,grid=6,title="P(x)=(x+2)(x-1)(x-3)");

\>plot2d([-2,1,3],[0,0,0],\>points,\>add,color=red);

\>plot2d(0,6,\>points,\>add,color=blue);

\>label("(0,6)",0,6,pos="cr"):


![images/TugasApkom5&6Jihan25030630113-154.png](images/TugasApkom5&6Jihan25030630113-154.png)

\>$&expand((x+2)\*(x-1)\*(x-3))


$$x^3-2\,x^2-5\,x+6$$Penjelasan hasil. Kurva memotong sumbu x di -2, 1, dan 3 (titik merah), tepat di
akar-akar faktornya. Dari kiri, kurva datang dari bawah, naik melewati -2, mencapai
puncak lokal di antara -2 dan 1, turun melewati 1 dan 3 hingga lembah lokal di antara 1
dan 3, lalu naik tanpa batas. Titik potong sumbu y adalah (0, 6). Rentang y dibatasi
[-12, 14] agar bagian penting terlihat.


## 19.3 Fungsi rasional dengan asimtot (Subbab 3.6, Contoh 5)

Soal. Gambarkan grafik r(x) = (2x² - 7x - 4)/(x² - x - 2), lalu tentukan domain dan
asimtotnya.


r(x) = (2x² - 7x - 4)/(x² - x - 2) = (2x+1)(x-4) / ((x+1)(x-2))
Teori. Untuk fungsi rasional r(x) = P(x)/Q(x): akar penyebut yang bukan akar pembilang
menghasilkan asimtot tegak; bila derajat pembilang sama dengan derajat penyebut, asimtot
mendatar adalah y = (koefisien utama pembilang)/(koefisien utama penyebut).


Penyelesaian analitik. Pembilang 2x² - 7x - 4 = (2x + 1)(x - 4), penyebut x² - x - 2 =
(x + 1)(x - 2). Titik potong sumbu x: x = -1/2 dan x = 4. Titik potong sumbu y: r(0) =
(-4)/(-2) = 2. Asimtot tegak: x = -1 dan x = 2. Asimtot mendatar: y = 2/1 = 2. Domain:
semua bilangan real kecuali -1 dan 2.


Soal: $r(x)=\dfrac{2x^2-7x-4}{x^2-x-2}$


\>aspect(1.5);

\>expr := "(2\*x^2-7\*x-4)/(x^2-x-2)";

\>plot2d(expr,-6,-1.03,-10,12,grid=6);    // cabang kiri

\>plot2d(expr,a=-0.97,b=1.97,\>add);       // cabang tengah

\>plot2d(expr,a=2.03,b=8,\>add);           // cabang kanan

\>plot2d([-1,-1],[-10,12],\>add,style="--",color=red);  // asimtot x=-1

\>plot2d([2,2],[-10,12],\>add,style="--",color=red);    // asimtot x=2

\>plot2d([-6,8],[2,2],\>add,style="--",color=red);      // asimtot y=2

\>plot2d([-0.5,4],[0,0],\>points,\>add,color=blue);       // titik potong sumbu x


titik potong sumbu y


\>plot2d(0,2,\>points,\>add,color=green):


![images/TugasApkom5&6Jihan25030630113-156.png](images/TugasApkom5&6Jihan25030630113-156.png)

Penjelasan hasil. Grafik terdiri atas tiga cabang yang terpisah oleh asimtot tegak x =
-1 dan x = 2 (garis putus-putus merah); kurva menuju ±8 saat mendekati keduanya. Di kiri
-1 dan di kanan 2, kurva mendekati garis mendatar y = 2. Kurva digambar per cabang
supaya EMT tidak menarik garis palsu yang menghubungkan dua sisi asimtot. Titik biru
adalah akar (-0,5 dan 4), titik hijau adalah titik potong sumbu y (0, 2).


## 19.4 Fungsi bagian demi bagian (Subbab 2.2, Contoh 4)

Soal. Gambarkan grafik fungsi


f(x) = x^2  jika x = 1;   f(x) = 2x + 1  jika x &gt; 1
Teori. Fungsi bagian demi bagian didefinisikan dengan rumus berbeda pada selang berbeda.
Grafiknya digambar per selang. Titik yang termasuk grafik diberi titik penuh, titik yang
tidak termasuk diberi lingkaran kosong.


Penyelesaian analitik. Untuk x = 1 grafiknya bagian dari parabola y = x², berakhir di
(1, 1) yang termasuk grafik. Untuk x &gt; 1 grafiknya garis y = 2x + 1 yang dimulai dari
(1, 3) tetapi titik itu tidak termasuk. Terdapat loncatan dari 1 ke 3 di x = 1, sehingga
f tidak kontinu di x = 1.


Soal: $f(x)=\begin{cases} x^2 &amp; x\le 1 \\ 2x+1 &amp; x&gt;1 \end{cases}$


\>plot2d("x^2\*(x<=1)+(2\*x+1)\*(x\>1)",-2,3,<adaptive,n=2000,grid=6);

\>plot2d(1,1,\>points,\>add,style="o#");     // titik penuh (1,1)


lingkaran kosong (1,3)


\>plot2d(1,3,\>points,\>add,style="o"):


![images/TugasApkom5&6Jihan25030630113-157.png](images/TugasApkom5&6Jihan25030630113-157.png)

Penjelasan hasil. Ekspresi (x&lt;=1) bernilai 1 bila benar dan 0 bila salah, sehingga
x^2*(x&lt;=1)+(2*x+1)*(x&gt;1) memilih rumus yang sesuai. Opsi &lt;adaptive,n=2000 dipakai
seperti pada contoh sign(x)·e^(-x²) di notebook, agar lompatan di x = 1 tergambar tegak.
Hasilnya: lengkung parabola yang berakhir di (1,1), lalu garis lurus bergradien 2 yang
mulai dari (1,3).


## 19.5 Grafik fungsi sinus: amplitudo, periode, dan geseran fase

Soal. Gambarkan y = 3 sin 2x dan y = 3 sin(2x - p/3) pada interval [0, 2p] pada satu
bidang koordinat, lalu tentukan amplitudo, periode, dan geseran fasenya.


y = 3 sin 2x   dan   y = 3 sin(2x - p/3) = 3 sin 2(x - p/6)
Teori. Untuk y = a sin(k(x - b)): amplitudo = |a|, periode = 2p/k, dan geseran fase = b
(ke kanan bila b &gt; 0). Pada soal ini a = 3, k = 2, sehingga amplitudo 3 dan periode p;
kurva kedua bergeser p/6 ke kanan dari kurva pertama.


Soal: $y=3\sin 2x$ dan $y=3\sin(2x-\pi/3)$


\>aspect(1.5);

\>plot2d(["3\*sin(2\*x)","3\*sin(2\*x-pi/3)"],0,2pi,-3.5,4.5, ...  
\>     color=[blue,red],style=["-","--"],grid=6);

\>labelbox(["y=3sin(2x)","y=3sin(2x-pi/3)"],styles=["-","--"], ...  
\>     colors=[blue,red],w=0.5):


![images/TugasApkom5&6Jihan25030630113-158.png](images/TugasApkom5&6Jihan25030630113-158.png)

Penjelasan hasil. Kedua kurva bergelombang dengan tinggi maksimum 3 dan minimum -3
(amplitudo 3), serta mengulang tiap p, sehingga dalam [0, 2p] tampak dua periode penuh.
Kurva merah putus-putus sama bentuknya dengan kurva biru tetapi bergeser p/6 ˜ 0,52 ke
kanan. Misalnya kurva biru memotong sumbu x naik di x = 0, sedangkan kurva merah di x =
p/6.


## 19.6 Lingkaran: melengkapkan kuadrat dan kurva parametrik

Soal. Tunjukkan bahwa persamaan x² + y² - 4x + 2y - 4 = 0 menyatakan lingkaran, tentukan
pusat dan jari-jarinya, lalu gambarkan.


x^2 + y^2 - 4x + 2y - 4 = 0
Teori. Persamaan lingkaran berpusat di (h, k) berjari-jari r adalah (x - h)² + (y - k)²
= r². Bentuk umum diubah ke bentuk baku dengan melengkapkan kuadrat. Parametrisasinya: x
= h + r cos t, y = k + r sin t, t ? [0, 2p].


Penyelesaian analitik. (x² - 4x + 4) + (y² + 2y + 1) = 4 + 4 + 1, yaitu (x - 2)² + (y +
1)² = 9. Jadi pusat (2, -1) dan jari-jari 3.


Soal: $x^2+y^2-4x+2y-4=0 \iff (x-2)^2+(y+1)^2=9$


\>aspect();

\>plot2d("2+3\*cos(x)","-1+3\*sin(x)",xmin=0,xmax=2pi,r=4.5,cx=2,cy=-1);

\>plot2d(2,-1,\>points,\>add,style="\*",color=red):


![images/TugasApkom5&6Jihan25030630113-159.png](images/TugasApkom5&6Jihan25030630113-159.png)

cara lain, kurva implisit (level):


\>plot2d("(x-2)^2+(y+1)^2",r=4.5,cx=2,cy=-1,level=9,color=blue):


![images/TugasApkom5&6Jihan25030630113-160.png](images/TugasApkom5&6Jihan25030630113-160.png)

Penjelasan hasil. Cara pertama menggambar lingkaran sebagai kurva parametrik; cara kedua
sebagai garis level f(x,y) = 9 dari fungsi f(x,y) = (x-2)² + (y+1)². Keduanya
menghasilkan lingkaran yang sama. Pengaturan r=4.5,cx=2,cy=-1 memusatkan jendela di
pusat lingkaran dan membuat jendela persegi sehingga lingkaran tampak bulat, bukan
lonjong. Titik merah (bintang) menandai pusat.


## 19.7 Daerah di antara dua kurva dan luasnya

Soal. Gambarkan daerah yang dibatasi parabola y = x² dan garis y = x + 2, lalu hitung
luasnya.


x² = y = x + 2
Teori. Perpotongan kedua kurva dicari dari x² = x + 2, yaitu x² - x - 2 = (x - 2)(x + 1)
= 0, sehingga x = -1 dan x = 2. Pada selang [-1, 2] garis berada di atas parabola,
sehingga luas daerah adalah integral selisihnya:


L = ? from -1 to 2 of (x + 2 - x^2) dx = [x^2/2 + 2x - x^3/3] from -1 to 2 = 9/2
Hitungan: nilai di x = 2 adalah 2 + 4 - 8/3 = 10/3; nilai di x = -1 adalah 1/2 - 2 + 1/3
= -7/6; selisihnya 10/3 + 7/6 = 27/6 = 4,5.


Soal: daerah $x^2\le y\le x+2$ ; luas $L=\int_{-1}^{2}(x+2-x^2)\,dx$


\>plot2d("max(y-x-2,x^2-y)",r=3,cx=0.5,cy=2,level=[-50;0], ...  
\>     style="/",color=blue,n=200);          // daerah: kedua selisih <= 0

\>plot2d("x^2",\>add,color=red,thickness=2);

\>plot2d("x+2",\>add,color=green,thickness=2);

\>plot2d([-1,2],[1,4],\>points,\>add);       // titik potong (-1,1) dan (2,4)

\>integrate("x+2-x^2",-1,2)               // hasil 4.5


    4.5

\>$&integrate(x+2-x^2,x,-1,2)


$$\frac{9}{2}$$Penjelasan hasil. Daerah diarsir dipilih dengan fungsi dua variabel g(x,y) = max(y - x -
2, x² - y): g = 0 tepat bila y = x + 2 dan y = x², yaitu di antara parabola dan garis.
Gambar menampilkan kedua kurva dan dua titik potong (-1,1) dan (2,4). Perintah integrate
memberi hasil luas 4,5 satuan luas (nilai ini juga saya konfirmasi dengan perhitungan
numerik terpisah di Python). Bila max dengan dua argumen matriks tidak bekerja elemen
demi elemen di versi EMT Anda, gunakan alternatif: gambar dua kurva dengan &gt;add lalu
arsir dengan poligon dari data (x, y) batas atas dan batas bawah.


# 20. Kesimpulan

Fungsi plot2d() pada EMT adalah alat serbaguna: ia dapat menggambar ekspresi dan fungsi,
kurva parametrik, data, bilangan kompleks, histogram dan plot statistik, garis dan
daerah level fungsi implisit, serta plot logaritmik. Tampilannya dapat diatur melalui
rentang (a,b,c,d,r,cx,cy), gaya grid, warna, gaya garis, label, judul, kotak label, dan
rumus LaTeX. Beberapa grafik dapat ditumpuk dengan &gt;add, disusun dengan figure(), atau
dibuat interaktif dengan &gt;user, dragpoints(), dan dragvalues(). Untuk plot yang tidak
tersedia, pengguna dapat menulis fungsi sendiri dengan perintah tingkat rendah seperti
window, setplot, polygon, dan plot.


Ide utama dari sudut pandang matematika: (1) grafik fungsi adalah kumpulan titik (x,
f(x)); (2) kurva parametrik, kurva kutub, dan kurva kompleks dapat digambar dengan
membangkitkan vektor titik; (3) daerah di bidang dapat digambar dengan garis level atau
poligon terisi; dan (4) perbandingan beberapa kurva (misalnya fungsi dan turunannya,
atau fungsi dan aproksimasi Taylor) mudah dilakukan dengan &gt;add dan labelbox.
{% endraw %}

