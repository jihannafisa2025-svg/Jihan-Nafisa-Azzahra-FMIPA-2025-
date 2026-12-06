{% raw %}
 # TugasApkom7&8Jihan25030630113
Catatan Praktikum: Menggambar Plot 3D dengan EMT Nama : Jihan Nafisa
Azzahra NIM  : 25030630113


# Dasar Teori: Grafik Tiga Dimensi

Bagian ini merangkum teori yang dipakai sepanjang catatan. Sumbernya
adalah Bagian 9.3 (Three-Dimensional Coordinate Geometry) pada buku
Algebra and Trigonometry, 4th ed., Bagian 0.3 dan 3.2 pada wxMaxima
for Calculus II, serta Calculus Cheat Sheet (Paul Dawkins) untuk
bagian volume dan luas permukaan benda putar.


## Sistem koordinat tiga dimensi

Titik di ruang dinyatakan dengan tripel terurut (a, b, c). Tiga sumbu
yang saling tegak lurus, yaitu sumbu x, y, dan z, membentuk tiga
bidang koordinat (bidang xy, yz, dan xz) yang membagi ruang menjadi
delapan oktan. Persamaan yang melibatkan x, y, dan z menyatakan sebuah
permukaan di ruang, bukan kurva di bidang. Contohnya z = 3 adalah
bidang datar sejajar bidang xy pada ketinggian 3, dan y = 5 adalah
bidang tegak sejajar bidang xz.


Jarak antara P(x1,y1,z1) dan Q(x2,y2,z2) diperoleh dengan menerapkan
teorema Pythagoras dua kali: latex: d(P,Q) = \sqrt{(x_2-x_1)^2 +
(y_2-y_1)^2 + (z_2-z_1)^2}


Bola dengan pusat C(h,k,l) dan jari-jari r adalah himpunan semua titik
yang berjarak r dari C: latex: (x-h)^2 + (y-k)^2 + (z-l)^2 = r^2


Irisan sebuah permukaan dengan bidang disebut jejak (trace). Jejak
bola pada bidang z = c adalah lingkaran, atau satu titik, atau
himpunan kosong, bergantung pada jarak bidang ke pusat.


## Fungsi dua variabel, grafik, dan kurva level

Fungsi dua variabel f(x,y) memasangkan setiap titik (x,y) pada daerah
asal D dengan satu bilangan z = f(x,y). Grafiknya adalah himpunan
{(x,y,z) : z = f(x,y), (x,y) di D}, yang berupa permukaan di ruang.
Inilah yang digambar oleh perintah plot3d dengan ekspresi dalam x dan
y.


Kurva level (kontur) untuk nilai k adalah himpunan {(x,y) : f(x,y) =
k}, yaitu jejak grafik pada bidang z = k yang diproyeksikan ke bidang
xy. Kontur yang rapat menandakan permukaan yang curam. Dalam EMT,
kontur diatur dengan parameter &gt;contour, level=..., dan &gt;cp.


## Kurva dan permukaan parametrik

Permukaan parametrik diberikan oleh pemetaan dari persegi panjang
parameter ke ruang. Kurva ruang memakai satu parameter. latex:
\gamma(t,s) = (x(t,s),\ y(t,s),\ z(t,s)),\qquad \gamma(t) = (x(t),\
y(t),\ z(t))


Pada EMT, x, y, dan z diberikan sebagai matriks yang dibangun dari
vektor baris dan vektor kolom. Bola berjari-jari R misalnya
diparametrisasi oleh (R cos s cos t, R cos s sin t, R sin s) dengan 0
&lt;= t &lt;= 2*pi dan -pi/2 &lt;= s &lt;= pi/2.


## Permukaan benda putar

Jika kurva y = f(x), a &lt;= x &lt;= b, diputar mengelilingi sumbu x, setiap
titik (x,f(x)) menggambar lingkaran berjari-jari |f(x)|. Permukaan
yang terbentuk memiliki parametrisasi dan persamaan berikut. latex:
(x,\ f(x)\cos\theta,\ f(x)\sin\theta),\quad 0\le\theta\le 2\pi;\qquad
y^2+z^2 = f(x)^2


Dari Calculus Cheat Sheet, volume dengan metode cakram (disk) dan luas
permukaannya adalah latex: V = \int_a^b \pi f(x)^2\,dx,\qquad SA =
\int_a^b 2\pi f(x)\sqrt{1+f'(x)^2}\,dx


## Permukaan kuadrik

Persamaan derajat dua dalam x, y, z menghasilkan permukaan kuadrik.
Bentuk bakunya, dengan a, b, c &gt; 0, adalah sebagai berikut. -
Elipsoid: x^2/a^2 + y^2/b^2 + z^2/c^2 = 1. Semua jejaknya berupa
elips. - Hiperboloid daun satu: x^2/a^2 + y^2/b^2 - z^2/c^2 = 1. Jejak
horizontal elips, jejak   vertikal hiperbola. - Kerucut elips: z^2 =
x^2/a^2 + y^2/b^2. Jejak horizontal elips, jejak vertikal garis   atau
hiperbola. - Paraboloid elips: z = x^2/a^2 + y^2/b^2. Jejak horizontal
elips, jejak vertikal parabola. - Paraboloid hiperbolik: z = x^2/a^2 -
y^2/b^2. Berbentuk pelana; jejak vertikal parabola.


## Peta konsep ke perintah EMT

* 
Grafik z = f(x,y): plot3d("ekspresi dalam x dan y") - Daerah asal:
* a,b,c,d atau r=; kerapatan dengan n= dan grid= - Kurva level / kontur:
* &gt;contour, level=..., &gt;cp, &gt;spectral, &gt;hue - Permukaan parametrik:
* plot3d(X,Y,Z) dengan X, Y, Z berupa matriks - Kurva ruang:
* plot3d(x,y,z,&gt;wire) dengan x, y, z berupa vektor - Permukaan putar:
* rotate=1 atau rotate=2, atau parametrisasi manual - Himpunan
* f(x,y,z)=0: implicit=1,2,4 (jumlahkan untuk beberapa irisan) atau
* &gt;implicit - Tampilan tiga dimensi realistis: load povray; lalu
* pov3d(...) atau objek Povray


# Menggambar Plot 3D dengan EMT

Ini adalah pengantar plot 3D di Euler. Plot 3D diperlukan untuk
memvisualisasikan fungsi dua variabel.


Euler menggambar fungsi semacam itu dengan algoritma pengurutan untuk
menyembunyikan bagian yang berada di latar belakang. Secara umum Euler
memakai proyeksi sentral. Pandangan bawaan berasal dari kuadran x-y
positif menuju titik asal x=y=z=0, sedangkan angle=0 memandang searah
sumbu y. Sudut pandang dan ketinggian pandang dapat diubah.


Euler dapat menggambar: - permukaan dengan bayangan (shading) serta
garis level atau rentang level, - awan titik, - kurva parametrik, -
permukaan implisit.


Plot 3D sebuah fungsi memakai plot3d. Cara termudah adalah memplot
ekspresi dalam x dan y. Parameter r menentukan jangkauan plot di
sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/TugasApkom7&8Jihan25030630113-001.png](images/TugasApkom7&8Jihan25030630113-001.png)

Penjelasan hasil: permukaan z = x^2 + sin y berbentuk parabola ke arah x yang diberi riak
sinus ke arah y. Untuk x di [-5,5] dan y di [0,6*pi], nilai z berkisar dari -1 sampai 26.
Perintah aspect(1.5) mengubah rasio lebar terhadap tinggi jendela gambar.


\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/TugasApkom7&8Jihan25030630113-002.png](images/TugasApkom7&8Jihan25030630113-002.png)

Penjelasan hasil: suku x*sin y membuat amplitudo riak bergantung pada x. Di x = 0 riak
hilang sehingga dasar permukaan datar sepanjang sumbu y, sedangkan semakin jauh dari x = 0
riaknya semakin besar. Bentuknya menyerupai talang air bergelombang.


# Latihan: Talang Melengkung dan Melingkar

Soal pada notebook: modifikasi gambar talang bergelombang di atas agar tidak lurus,
melainkan melengkung atau melingkar, baik melingkar mendatar maupun melingkar turun atau
naik seperti papan luncur di kolam renang. Temukan rumusnya.


Gagasan penyelesaian. Talang lurus memiliki lebar pada arah x dan panjang pada arah y.
Kita membengkokkan sumbu panjang menjadi busur lingkaran berjari-jari R. Panjang busur s
(yang menggantikan y) berhubungan dengan sudut f = s/R, sedangkan lebar x menjadi jarak
tambahan dari pusat lingkaran. Profil talang z = x^2 + x sin s dipertahankan.


(a) Melingkar mendatar. Titik pada talang menjadi


Agar sisi dalam talang tidak berpotongan dengan dirinya sendiri, jari-jari lengkung harus
lebih besar daripada setengah lebar, yaitu R &gt; 5. Dengan R = 12 dan s sampai 6*pi, talang
membentuk seperempat lingkaran (sudut 6*pi/12 = pi/2).


\>x=linspace(-5,5,60); s=linspace(0,6\*pi,200)'; R=12; ...  
\>   X=(R+x)\*cos(s/R); Y=(R+x)\*sin(s/R); Z=x^2+x\*sin(s); ...  
\>   plot3d(X,Y,Z,\>hue,color=green,angle=-70\*pi/180,height=45\*pi/180):


![images/TugasApkom7&8Jihan25030630113-003.png](images/TugasApkom7&8Jihan25030630113-003.png)

(b) Melingkar turun seperti papan luncur spiral. Sudut dibuat naik sebesar t sambil
ketinggian dikurangi secara linear (suku -0,6 t). Lebar dipersempit menjadi x di [-3,3]
dan R = 8 supaya talang tidak saling bertumpuk. Dua putaran penuh dicapai dengan t di [0,4*pi]:


\>x=linspace(-3,3,30); t=linspace(0,4\*pi,300)'; R=8; ...  
\>   X=(R+x)\*cos(t); Y=(R+x)\*sin(t); Z=0.5\*(x^2+x\*sin(3\*t))-0.6\*t; ...  
\>   plot3d(X,Y,Z,\>hue,color=green,height=35\*pi/180):


![images/TugasApkom7&8Jihan25030630113-004.png](images/TugasApkom7&8Jihan25030630113-004.png)

Untuk spiral menaik cukup ganti -0,6 t dengan +0,6 t. Besar koefisien menentukan
kemiringan (pitch) spiral.


(c) Melengkung naik atau turun pada bidang tegak (seperti papan luncur atau ramp yang
melengkung ke atas). Sumbu panjang dilengkungkan pada bidang yz dengan pusat lengkung
(0,R). Kedalaman profil h = 0,2(x^2 + x sin s) diukur ke arah pusat lengkung, sehingga


Faktor 0,2 menjaga agar h &lt; R, sehingga permukaan tidak menembus pusat lengkung. Untuk
lengkung turun, balik tanda Z atau ganti s dengan -s.


\>x=linspace(-5,5,50); s=linspace(0,6\*pi,200)'; R=12; ph=s/R; ...  
\>   h=0.2\*(x^2+x\*sin(s)); ...  
\>   X=x+0\*s; Y=(R-h)\*sin(ph); Z=R-(R-h)\*cos(ph); ...  
\>   plot3d(X,Y,Z,\>hue,color=green):


![images/TugasApkom7&8Jihan25030630113-005.png](images/TugasApkom7&8Jihan25030630113-005.png)

Catatan: ketiga gambar di atas adalah padanan hasil yang dihitung dari rumus yang sama.
Tampilan di EMT sedikit berbeda karena EMT memuat plot ke dalam kubus satuan. Nilai R,
lebar x, dan koefisien suku sin dapat diubah untuk bereksperimen.


# Fungsi Dua Variabel

Untuk grafik sebuah fungsi, gunakan:
- ekspresi sederhana dalam x dan y,
- nama fungsi dua variabel,
- atau matriks data.


Tampilan bawaan adalah jaring kawat berwarna (wire grid) dengan warna berbeda pada kedua
sisi. Perhatikan bahwa jumlah interval jaring bawaan adalah 10, tetapi plot memakai 40x40
persegi panjang untuk membangun permukaan. Nilai ini dapat diubah:
- n=40, n=[40,40]: jumlah persegi panjang pembentuk permukaan pada tiap arah.
- grid=10, grid=[10,10]: jumlah garis jaring pada tiap arah.
Kita memakai n=40 dan grid=10 bawaan.


\>plot3d("x^2+y^2"):


![images/TugasApkom7&8Jihan25030630113-006.png](images/TugasApkom7&8Jihan25030630113-006.png)

Penjelasan hasil: z = x^2 + y^2 adalah paraboloid elips (paraboloid putar) dengan titik
terendah di (0,0,0). Pada daerah bawaan [-1,1]x[-1,1], z naik dari 0 sampai 2 di keempat
sudut. Jejak horizontalnya berupa lingkaran.


Interaksi pengguna dimungkinkan dengan parameter &gt;user. Pengguna dapat menekan tombol:
- kiri, kanan, atas, bawah: memutar sudut pandang,
- + dan -: memperbesar atau memperkecil,
- a: membuat anaglif (lihat di bawah),
- l: menghidupkan atau mematikan pemutaran sumber cahaya (lihat di bawah),
- spasi: mengembalikan ke pengaturan awal,
- return: mengakhiri interaksi.


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Putar dengan tombol panah (tekan return untuk selesai)"):


![images/TugasApkom7&8Jihan25030630113-007.png](images/TugasApkom7&8Jihan25030630113-007.png)

Penjelasan hasil: e^(-x^2+y^2) bernilai e^(-1) = 0,37 di (+-1,0) dan e = 2,72 di (0,+-1).
Jadi permukaan menekuk naik ke arah sumbu y dan melandai ke arah sumbu x, membentuk pelana.
Teks pada parameter title muncul di atas gambar.


Jangkauan plot untuk fungsi dapat ditentukan dengan:
- a,b: jangkauan x,
- c,d: jangkauan y,
- r: persegi simetris di sekitar (0,0),
- n: jumlah subinterval plot.
Ada beberapa parameter untuk menskalakan fungsi atau mengubah tampilan grafik:
- fscale: menskalakan nilai fungsi (bawaan &lt;fscale, yaitu fungsi diskalakan agar muat
  dalam kubus),
- scale: bilangan atau vektor 1x2 untuk menskalakan arah x dan y,
- frame: jenis bingkai (bawaan 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/TugasApkom7&8Jihan25030630113-008.png](images/TugasApkom7&8Jihan25030630113-008.png)

Penjelasan hasil: fungsi Gauss e^(-(x^2+y^2)/5) membentuk bukit lonceng dengan puncak 1 di
titik asal. Dengan r=10 daerah plot adalah [-10,10]^2, dan n=80 memperhalus permukaan.
frame=3 menampilkan hanya sumbu yang diperlukan.


Pandangan dapat diubah dengan banyak cara:
- distance: jarak pandang ke plot,
- zoom: nilai pembesaran,
- angle: sudut terhadap sumbu y negatif dalam radian,
- height: ketinggian pandang dalam radian.
Nilai bawaan dapat diperiksa atau diubah dengan fungsi view(). Fungsi ini mengembalikan
parameter dengan urutan seperti di atas.


\>view


    [5,  2.6,  2,  0.4]

Hasilnya [5, 2.6, 2, 0.4] berarti distance = 5, zoom = 2,6, angle = 2 rad, dan height = 0,4 rad.
Jarak yang lebih dekat memerlukan zoom yang lebih kecil. Efeknya lebih mirip lensa sudut
lebar. Pada contoh berikut, distance=3 dan zoom=1 dipakai dengan height=0, yaitu pandangan
setinggi bidang xy, sehingga label sumbu y ikut tersembunyi.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/TugasApkom7&8Jihan25030630113-009.png](images/TugasApkom7&8Jihan25030630113-009.png)

Plot selalu memandang pusat kubus plot. Pusat dapat digeser dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20\*pi/180,height=20\*pi/180, ...  
\>     center=[0.4,0,0],zoom=5):


![images/TugasApkom7&8Jihan25030630113-010.png](images/TugasApkom7&8Jihan25030630113-010.png)

Penjelasan hasil: x^4 + y^2 dengan x di [0,1] dan y di [-1,1] adalah permukaan seperti
mangkuk memanjang. center=[0.4,0,0] menggeser titik yang dipandang dan zoom=5 memperbesar
gambar.


Plot diskalakan agar muat di dalam kubus satuan saat dilihat, sehingga jarak atau zoom
tidak perlu diubah menurut ukuran plot. Label sumbu tetap menunjukkan ukuran sebenarnya.
Jika fitur ini dimatikan dengan scale=false, kita harus memastikan sendiri bahwa plot tetap
muat di jendela, yaitu dengan mengubah jarak pandang atau zoom dan menggeser pusat.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50\*pi/180, ...  
\>     center=[0,0,-2],frame=3):


![images/TugasApkom7&8Jihan25030630113-011.png](images/TugasApkom7&8Jihan25030630113-011.png)

Penjelasan hasil: 5 e^(-x^2-y^2) memiliki puncak 5 di titik asal. Karena &lt;fscale dan &lt;scale
dimatikan, tinggi puncak tampil dengan skala asli, dan center=[0,0,-2] menurunkan titik
pandang agar seluruh bukit masuk ke jendela.


Plot polar juga tersedia. Parameter polar=true menggambar plot polar: daerah asalnya berupa
cakram dengan jari-jari r. Fungsinya tetap harus berupa fungsi x dan y. Parameter "fscale"
menskalakan fungsi dengan skala sendiri, jika tidak fungsi diskalakan agar muat dalam kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/TugasApkom7&8Jihan25030630113-012.png](images/TugasApkom7&8Jihan25030630113-012.png)

Penjelasan hasil: permukaan berbentuk lonceng dengan puncak 1 di pusat dan nilai 1/26 = 0,04
di tepi cakram. Garis kontur berbentuk lingkaran konsentris.


\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/TugasApkom7&8Jihan25030630113-013.png](images/TugasApkom7&8Jihan25030630113-013.png)

Penjelasan hasil: fungsi f hanya bergantung pada r = x^2 + y^2, sehingga permukaannya
simetris putar terhadap sumbu z. Faktor cos r menghasilkan cincin naik dan turun yang
teredam oleh e^(-r/2).


Parameter rotate memutar fungsi dalam x mengelilingi sebuah sumbu:
- rotate=1: memakai sumbu x,
- rotate=2: memakai sumbu z.


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/TugasApkom7&8Jihan25030630113-014.png](images/TugasApkom7&8Jihan25030630113-014.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/TugasApkom7&8Jihan25030630113-015.png](images/TugasApkom7&8Jihan25030630113-015.png)

Penjelasan hasil: kurva y = x^2 + 1 pada [-1,1] diputar. Pada putaran mengelilingi sumbu x
terbentuk cincin tebal seperti ban dengan lubang berjari-jari 1 di tengah (nilai terkecil
x^2 + 1) dan jari-jari luar 2. Pada rotate=2 fungsi dibaca sebagai tinggi z = r^2 + 1,
sehingga terbentuk mangkuk paraboloid dengan dasar di ketinggian 1.


\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/TugasApkom7&8Jihan25030630113-016.png](images/TugasApkom7&8Jihan25030630113-016.png)

Penjelasan hasil: kurva y = sqrt(25 - x^2) pada [0,5] adalah seperempat lingkaran. Jika
diputar mengelilingi sumbu x, terbentuk belahan bola berjari-jari 5 dengan pusat di titik asal.


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/TugasApkom7&8Jihan25030630113-017.png](images/TugasApkom7&8Jihan25030630113-017.png)

Penjelasan hasil: pada rotate=2 fungsi dibaca sebagai tinggi z = f(r) dengan r jarak ke
sumbu z. Jadi permukaannya z = r sin r, yaitu gelombang melingkar konsentris di sekitar
sumbu z yang amplitudonya membesar ke arah luar, untuk 0 &lt;= r &lt;= 6*pi.


Berikut plot dengan tiga fungsi. Tiga ekspresi menyatakan x, y, dan z sebagai fungsi dari
dua parameter (x,y).


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasApkom7&8Jihan25030630113-018.png](images/TugasApkom7&8Jihan25030630113-018.png)

Penjelasan hasil: permukaannya adalah (x,y,z) = (u, u^2+v^2, v) sehingga memenuhi
y = x^2 + z^2. Ini paraboloid yang sumbunya berimpit dengan sumbu y.


# Plot Kontur

Untuk plot ini, Euler menambahkan garis jaring. Sebagai gantinya, kita dapat memakai garis
level dan hue satu warna atau hue berwarna spektral. Euler dapat menggambar ketinggian
fungsi pada plot dengan bayangan. Pada semua plot 3D, Euler dapat menghasilkan anaglif
merah/cyan.
- &gt;hue: menyalakan pewarnaan bayangan cahaya sebagai pengganti kawat,
- &gt;contour: menggambar garis kontur otomatis pada plot,
- level=... (atau levels): vektor nilai untuk garis kontur.
Nilai bawaan adalah level="auto", yang menghitung beberapa garis level secara otomatis.
Seperti terlihat pada plot, yang digambar sebenarnya adalah rentang level.


Gaya bawaan dapat diubah. Pada plot kontur berikut kita memakai jaring yang lebih halus
(100x100 titik), menskalakan fungsi dan plot, serta memakai sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45\*pi/180,height=20\*pi/180):


![images/TugasApkom7&8Jihan25030630113-019.png](images/TugasApkom7&8Jihan25030630113-019.png)

Penjelasan hasil: e^(-x^2-y^2) berbentuk lonceng dengan puncak 1 di titik asal. Garis kontur
berupa lingkaran konsentris karena nilai fungsi hanya bergantung pada x^2 + y^2. Dengan
&gt;spectral warna berubah dari biru (rendah) ke merah (tinggi), dan level="thin" membuat garis
kontur tipis.


\>plot3d("exp(x\*y)",angle=100\*pi/180,\>contour,color=green):


![images/TugasApkom7&8Jihan25030630113-020.png](images/TugasApkom7&8Jihan25030630113-020.png)

Penjelasan hasil: e^(xy) bernilai 1 sepanjang kedua sumbu koordinat dan membesar di kuadran
I dan III. Kontur-kontur berupa hiperbola xy = konstanta.


Pewarnaan bawaan memakai warna abu-abu, tetapi rentang warna spektral juga tersedia:
- &gt;spectral: memakai skema spektral bawaan,
- color=...: memakai warna khusus atau skema spektral.
Pada plot berikut kita memakai skema spektral bawaan dan menambah jumlah titik agar
tampilan sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasApkom7&8Jihan25030630113-021.png](images/TugasApkom7&8Jihan25030630113-021.png)

Penjelasan hasil: paraboloid z = x^2 + y^2 dengan kontur berupa lingkaran. Warna spektral
menonjolkan ketinggian, yaitu biru di dasar dan merah di sudut.


Sebagai ganti level otomatis, kita juga dapat menetapkan nilai garis level. Ini menghasilkan
garis level tipis, bukan rentang level.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/TugasApkom7&8Jihan25030630113-022.png](images/TugasApkom7&8Jihan25030630113-022.png)

Penjelasan hasil: pada perintah ini daerah plot adalah [0,5]x[0,5] sehingga z = x^2 - y^2
berkisar dari -25 sampai 25, sedangkan level=-1:0.1:1 hanya mencakup nilai -1 sampai 1.
Akibatnya garis level hanya muncul pada pita sempit di sekitar diagonal y = x (tempat z = 0).
Agar seluruh garis level terlihat, dapat dipakai daerah [0,1]x[0,1]:


\>plot3d("x^2-y^2",0,1,0,1,angle=220\*pi/180,level=-1:0.2:1,color=redgreen):


![images/TugasApkom7&8Jihan25030630113-023.png](images/TugasApkom7&8Jihan25030630113-023.png)

Pada plot berikut dipakai dua pita level. Pita level dimasukkan sebagai matriks dengan
batas level pada kolom: baris pertama berisi batas bawah dan baris kedua batas atas.
Matriks [-0,1, 0,9; 0, 1] berarti pita -0,1 sampai 0 dan pita 0,9 sampai 1. Selain itu,
kita tumpangkan jaring dengan 10 interval pada tiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30\*pi/180,grid=10,contourcolor=gray):


![images/TugasApkom7&8Jihan25030630113-024.png](images/TugasApkom7&8Jihan25030630113-024.png)

Penjelasan hasil: permukaan z = x^2 + y^3 diwarnai spektral. Dua pita level (di sekitar
z = 0 dan z = 1) tampak sebagai pita abu-abu tebal yang menandai tinggi tertentu.


Pada contoh berikut kita memplot himpunan yang memenuhi


Kita memakai satu garis tipis sebagai garis level.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasApkom7&8Jihan25030630113-025.png](images/TugasApkom7&8Jihan25030630113-025.png)

Penjelasan hasil: kurva level 0 terdiri dari garis y = x (karena x^x = x^x) dan sebuah kurva
lain yang melalui titik (2,4) dan (4,2), karena 2^4 = 4^2 = 16. Garis merah pada permukaan
menandai kedua kurva ini. Nilai z pada permukaan sangat besar (ribuan) sehingga plot
dikompres.


Bidang kontur dapat ditampilkan di bawah plot. Warna dan jarak ke plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasApkom7&8Jihan25030630113-026.png](images/TugasApkom7&8Jihan25030630113-026.png)

Penjelasan hasil: di bawah paraboloid pangkat empat z = x^2 + y^4 tampak bidang kontur
berwarna hijau pada jarak cpdelta = 0,2 di bawah permukaan. Bidang ini memperlihatkan
proyeksi garis level pada bidang xy.


Berikut beberapa gaya lain. Kita selalu mematikan bingkai dan memakai berbagai skema warna
untuk plot dan jaring.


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


![images/TugasApkom7&8Jihan25030630113-027.png](images/TugasApkom7&8Jihan25030630113-027.png)

Penjelasan hasil: empat gambar disusun dalam satu jendela 2x2 memakai figure(2,2). Setiap
gambar memplot y^3 - x^2 dengan kombinasi &gt;cp (bidang kontur), &gt;spectral, &gt;contour, dan
&gt;transparent yang berbeda. figure(0) mengembalikan jendela ke satu gambar.


Ada beberapa skema spektral lain, bernomor 1 sampai 9. Kita juga dapat memakai color=nilai,
dengan nilai berupa:
- spectral: rentang dari biru ke merah,
- white: rentang yang lebih pudar,
- yellowblue, purplegreen, blueyellow, greenred,
- blueyellow, greenpurple, yellowblue, redgreen.


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/TugasApkom7&8Jihan25030630113-028.png](images/TugasApkom7&8Jihan25030630113-028.png)

Penjelasan hasil: sembilan gambar paraboloid yang sama ditata pada kisi 3x3, masing-masing
dengan skema spektral berbeda (spectral=1 sampai 9).


Sumber cahaya dapat diubah dengan tombol l dan tombol kursor selama interaksi pengguna.
Sumber cahaya juga dapat diatur lewat parameter:
- light: arah cahaya,
- amb: cahaya sekitar (ambient) antara 0 dan 1.
Perhatikan bahwa program tidak membedakan sisi-sisi plot dan tidak ada bayangan. Untuk itu
diperlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Tekan l dan tombol kursor (return untuk keluar)"):


![images/TugasApkom7&8Jihan25030630113-029.png](images/TugasApkom7&8Jihan25030630113-029.png)

Penjelasan hasil: permukaan -x^2 - y^2 adalah paraboloid terbuka ke bawah. Karena amb=0,
bagian yang tidak terkena cahaya tampak gelap, dan parameter light=[0,1,1] menentukan arah
datangnya cahaya sehingga bagian yang menghadap cahaya tampak lebih terang.


Parameter color mengubah warna permukaan. Warna garis level juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/TugasApkom7&8Jihan25030630113-030.png](images/TugasApkom7&8Jihan25030630113-030.png)

Penjelasan hasil: permukaan berwarna rgb(0,2; 0,2; 0) dengan garis level merah pada nilai
-2; -1,9; ... (nilai di atas 0 tidak tercapai karena z &lt;= 0). Garis-garis berbentuk lingkaran
konsentris pada paraboloid terbalik. Parameter frame=false menghilangkan bingkai.


Warna 0 memberi efek pelangi yang khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/TugasApkom7&8Jihan25030630113-031.png](images/TugasApkom7&8Jihan25030630113-031.png)

Penjelasan hasil: x^2/(x^2+y^2+1) bernilai 0 sepanjang sumbu y (x = 0) dan mencapai
maksimum 1/2 di titik (+-1,0) pada daerah bawaan. Warna pelangi mengikuti ketinggian.


Permukaan juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/TugasApkom7&8Jihan25030630113-032.png](images/TugasApkom7&8Jihan25030630113-032.png)

Penjelasan hasil: hanya kawat merah paraboloid x^2 + y^2 yang tampak, sehingga bagian
belakang permukaan ikut terlihat.


# Plot Implisit

Terdapat pula plot implisit dalam tiga dimensi. Euler membuat irisan (potongan) melalui
objek. Fitur plot3d mencakup plot implisit. Plot ini menampilkan himpunan nol dari sebuah
fungsi tiga variabel. Penyelesaian dari


dapat divisualisasikan dalam irisan yang sejajar bidang xy, xz, dan yz:
- implicit=1: irisan sejajar bidang yz,
- implicit=2: irisan sejajar bidang xz,
- implicit=4: irisan sejajar bidang xy.
Nilai-nilai ini dapat dijumlahkan jika diinginkan. Pada contoh ini kita memplot


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasApkom7&8Jihan25030630113-033.png](images/TugasApkom7&8Jihan25030630113-033.png)

Penjelasan hasil: implicit=3 = 1 + 2, jadi diambil irisan sejajar bidang yz dan sejajar
bidang xz. Hasilnya berupa dua keluarga kurva potong (kawat) yang membentuk permukaan.


Berikut contoh dengan permukaan yang lebih rumit, yaitu hasil kali tiga ekspresi dengan
konstanta c dan d.


Pada saat notebook asli disimpan, perintah dengan variabel c dan d memunculkan pesan galat
"Cannot combine a 41x41 and a 1x81 matrix". Sebagai alternatif, nilai c dan d ditulis
langsung sebagai bilangan di dalam ekspresi (di sini c = 1 dan d = 1).


\>plot3d("((x^2+y^2-1)^2+(z^2-1)^2)\*((y^2+z^2-1)^2+(x^2-1)^2)\*((z^2+x^2-1)^2+(y^2-1)^2)-1", ...  
\>     r=2,<frame,\>implicit,\>user):


![images/TugasApkom7&8Jihan25030630113-034.png](images/TugasApkom7&8Jihan25030630113-034.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasApkom7&8Jihan25030630113-035.png](images/TugasApkom7&8Jihan25030630113-035.png)

Penjelasan hasil: x^2 + y^2 + 4xz + z^3 = 0 digambar dengan &gt;implicit (irisan bawaan).
Terlihat lapisan kurva-kurva potong yang membentuk dua bagian permukaan, satu di atas dan
satu di bawah.


# Plot Data 3D

Seperti plot2d, plot3d menerima data. Untuk objek 3D kita perlu memberikan matriks nilai
x, y, dan z, atau tiga fungsi atau ekspresi fx(x,y), fy(x,y), fz(x,y).


Karena x, y, z adalah matriks, kita menganggap (t,s) berjalan pada kisi persegi. Dengan
demikian kita dapat memplot citra dari persegi panjang di ruang. Kita dapat memakai bahasa
matriks Euler untuk menghasilkan koordinat secara efisien.


Pada contoh berikut kita memakai vektor baris nilai t dan vektor kolom nilai s untuk
memparameterkan permukaan bola. Pada gambar kita dapat menandai daerah tertentu, dalam hal
ini daerah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90\*pi/180-24\*pi/180;90\*pi/180-22\*pi/180], ...  
\>   scale=1.4,height=50\*pi/180):


![images/TugasApkom7&8Jihan25030630113-036.png](images/TugasApkom7&8Jihan25030630113-036.png)

Penjelasan hasil: titik (cos s cos t, cos s sin t, sin s) membentuk bola satuan. Parameter
values=s membuat nilai s dipakai sebagai dasar pewarnaan, dan level=[90-24;90-22] (dalam derajat)
menandai pita lintang antara 66 derajat dan 68 derajat sebagai cincin merah di dekat kutub utara.
grid=[10,20] menggambar 10 lingkar lintang dan 20 garis bujur.


Berikut contoh yang merupakan grafik sebuah fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/TugasApkom7&8Jihan25030630113-037.png](images/TugasApkom7&8Jihan25030630113-037.png)

Penjelasan hasil: titik (t, s, ts) adalah grafik z = xy, yaitu paraboloid hiperbolik
(pelana). Garis-garis jaring tampak lurus karena permukaan ini adalah permukaan garis.


Namun kita dapat membuat segala jenis permukaan. Berikut permukaan yang sama, tetapi
disajikan sebagai fungsi yang berbeda:


\>plot3d(t\*s,t,s,angle=180\*pi/180,grid=10):


![images/TugasApkom7&8Jihan25030630113-038.png](images/TugasApkom7&8Jihan25030630113-038.png)

Penjelasan hasil: dengan peran sumbu ditukar, permukaan x = yz adalah pelana yang sama,
hanya saja sekarang x menjadi fungsi dari y dan z.


Dengan usaha lebih, kita dapat membuat banyak permukaan. Pada contoh berikut kita membuat
tampilan berbayang dari bola yang terdistorsi. Koordinat lazim untuk bola adalah


Catatan: pada notebook asli rumus ini tertulis (cos t cos s, sin t sin s, cos s). Itu tidak
menghasilkan bola; kode di bawah, yang memakai (cos t cos s, sin t cos s, sin s), adalah
bentuk yang benar. Dengan


Kita mendistorsi bola ini dengan faktor


(Pada kode, faktor 0,2 sama dengan 1/5. Catatan asli menuliskan penyebut 4, sedangkan
kode memakai 0,2.)


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/TugasApkom7&8Jihan25030630113-039.png](images/TugasApkom7&8Jihan25030630113-039.png)

Penjelasan hasil: jari-jari bola dikalikan faktor yang berosilasi antara 0,6 dan 1,4
sehingga muncul tonjolan seperti bintang. cos(4t) menghasilkan empat tonjolan pada arah
bujur dan cos(8s) delapan pada arah lintang.


Tentu saja awan titik juga dimungkinkan. Untuk memplot data titik di ruang, kita memerlukan
tiga vektor koordinat titik. Gayanya sama seperti pada plot2d dengan points=true.


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/TugasApkom7&8Jihan25030630113-040.png](images/TugasApkom7&8Jihan25030630113-040.png)

Penjelasan hasil: 500 titik berdistribusi normal baku pada tiap koordinat tampak sebagai
awan bulat dengan kepadatan terbesar di titik asal.


Kurva dalam 3D juga dapat digambar. Dalam hal ini lebih mudah menghitung titik-titik kurva
terlebih dahulu. Untuk kurva di ruang kita memakai deret koordinat dan parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/TugasApkom7&8Jihan25030630113-041.png](images/TugasApkom7&8Jihan25030630113-041.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/TugasApkom7&8Jihan25030630113-042.png](images/TugasApkom7&8Jihan25030630113-042.png)

Penjelasan hasil: (sin t, cos t, t/10) dan (cos t, sin t, t/2pi) adalah heliks lingkaran.
Yang pertama membuat 4 putaran dan naik 2,5 satuan, yang kedua membuat 2 putaran dan naik
2 satuan. Heliks sering menjadi contoh kurva ruang dengan kecepatan konstan.


\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/TugasApkom7&8Jihan25030630113-043.png](images/TugasApkom7&8Jihan25030630113-043.png)

Penjelasan hasil: cumsum menjumlahkan langkah acak sehingga terbentuk jejak jalan acak
tiga dimensi (random walk). Dengan &gt;anaglyph gambar dapat dilihat tiga dimensi memakai
kacamata merah/cyan.


EMT juga dapat memplot dalam mode anaglif. Untuk melihat plot semacam itu diperlukan
kacamata merah/cyan.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30\*pi/180):


![images/TugasApkom7&8Jihan25030630113-044.png](images/TugasApkom7&8Jihan25030630113-044.png)

Sering kali skema warna spektral dipakai pada plot. Hal ini menonjolkan ketinggian fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/TugasApkom7&8Jihan25030630113-045.png](images/TugasApkom7&8Jihan25030630113-045.png)

Euler juga dapat memplot permukaan parametrik ketika parameternya adalah nilai x, y, dan z
dari citra kisi persegi panjang di ruang. Pada demo berikut kita menyiapkan parameter u dan
v, lalu menghasilkan koordinat ruang darinya.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/TugasApkom7&8Jihan25030630113-046.png](images/TugasApkom7&8Jihan25030630113-046.png)

Penjelasan hasil: ini adalah pita Moebius. Parameter v di [0,2*pi] mengelilingi lingkaran
berjari-jari 3, sedangkan u di [-1,1] melintasi lebar pita yang berputar setengah putaran
(karena v/2) sehingga hanya memiliki satu sisi.


Berikut contoh yang lebih rumit yang tampak megah dengan kacamata merah/cyan.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/TugasApkom7&8Jihan25030630113-047.png](images/TugasApkom7&8Jihan25030630113-047.png)

Penjelasan hasil: permukaan berbentuk tabung yang mengikuti kurva simpul. Jari-jari lintasan
4(1 + 0,25 sin 3v) bervariasi, dan sudut 2v menutup kurva setelah satu putaran penuh v di
[-pi,pi], sehingga terbentuk simpul tiga daun (trefoil).


# Plot Statistik

Plot batang (bar) juga dimungkinkan. Untuk itu kita harus menyediakan:
- x: vektor baris dengan n+1 elemen,
- y: vektor kolom dengan n+1 elemen,
- z: matriks nxn berisi nilai.
z boleh lebih besar, tetapi hanya nxn nilai yang dipakai.
Pada contoh, kita menghitung nilai terlebih dahulu. Lalu kita menyesuaikan x dan y sehingga
vektornya berpusat pada nilai yang dipakai.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/TugasApkom7&8Jihan25030630113-048.png](images/TugasApkom7&8Jihan25030630113-048.png)

Penjelasan hasil: tinggi setiap balok adalah x^2 + y^2 pada 21x21 titik, sehingga balok di
keempat sudut paling tinggi (nilai 2) dan di titik asal paling rendah (0). Operator |
menyambung vektor baris dan _ menyambung vektor kolom.


Plot sebuah permukaan dapat dipecah menjadi dua bagian atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/TugasApkom7&8Jihan25030630113-049.png](images/TugasApkom7&8Jihan25030630113-049.png)

Penjelasan hasil: bidang z = x + y digambar sebagai potongan-potongan terpisah karena
parameter disconnect=2:2:20 memutus permukaan pada baris 2, 4, ..., 20.


Jika kita memuat atau menghasilkan matriks data M dari berkas dan perlu memplotnya dalam 3D,
kita dapat menskalakan matriks ke [-1,1] dengan scale(M), atau menskalakannya dengan &gt;zscale.
Hal ini dapat digabung dengan faktor skala individual yang dipakai tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40\*pi/180,zoom=1.8):


![images/TugasApkom7&8Jihan25030630113-050.png](images/TugasApkom7&8Jihan25030630113-050.png)

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/TugasApkom7&8Jihan25030630113-051.png](images/TugasApkom7&8Jihan25030630113-051.png)

Penjelasan hasil: data i*j^2 ditambah derau normal berskala 100 membentuk permukaan yang naik
tajam ke arah j dan bergerigi karena derau. &gt;zscale menskalakan tinggi data ke dalam kubus,
dan scale=[1,1,1.5] meninggikan arah z 1,5 kali. Perintah columnsplot3d pada akhir blok
menggambar plot batang untuk matriks frekuensi: intrandom(5,100,6) mengundi 100 lemparan
dadu sebanyak 5 kali, getmultiplicities menghitung berapa kali tiap mata dadu 1 sampai 6
muncul, dan scols/ccols mengatur kolom dan warna.


# Permukaan Benda Putar

Pada subbab ini kurva hati (heart curve) pada bidang diputar mengelilingi sumbu vertikal,
sehingga terbentuk benda putar. Pertama kita gambar kurvanya dengan plot2d.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/TugasApkom7&8Jihan25030630113-052.png](images/TugasApkom7&8Jihan25030630113-052.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Penjelasan hasil: himpunan {(x,y) : (x^2 + y^2 - 1)^3 - x^2 y^3 = 0} digambar sebagai
daerah merah berbentuk hati. Rentang level [-2;0] mewarnai daerah di mana nilai fungsi
berada antara -2 dan 0, dan style="#" mengisi daerah tersebut.


Kita ingin memutar kurva hati ini mengelilingi sumbu y. Berikut ekspresi yang
mendefinisikan hati:


Selanjutnya kita menyatakan titik pada kurva dalam koordinat kutub:


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(
 3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Ini memungkinkan kita mendefinisikan fungsi numerik yang menyelesaikan r jika a diberikan.
Dengan fungsi tersebut kita dapat memplot hati yang diputar sebagai permukaan parametrik.
Fungsi bisect mencari akar fr(r,a) = 0 pada selang [0,2] dengan metode bagi dua, dan
atribut map membuatnya bekerja untuk vektor a.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50\*pi/180):


![images/TugasApkom7&8Jihan25030630113-055.png](images/TugasApkom7&8Jihan25030630113-055.png)

Penjelasan hasil: untuk setiap sudut a di [-pi/2,pi/2] dihitung jari-jari r(a) dari kurva
hati (bagian x = 0). Koordinat (r cos a, r sin a) dirotasikan dengan sudut s di [pi,2pi],
yaitu setengah putaran, sehingga tampak irisan dalam benda yang menyerupai buah apel merah.


Berikut plot 3D dari bangun di atas yang diputar mengelilingi sumbu z. Kita mendefinisikan
fungsi yang menggambarkan objek tersebut: titik (x,y,z) di permukaan jika


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30\*pi/180,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/TugasApkom7&8Jihan25030630113-056.png](images/TugasApkom7&8Jihan25030630113-056.png)

Penjelasan hasil: plot implisit memakai irisan sejajar bidang yz (implicit=1) pada daerah
x di [0,1,2]. Hasilnya berupa kawat-kawat potong yang membentuk benda hati putar yang sama,
dalam tampilan anaglif.


# Plot 3D Khusus

Fungsi plot3d memang berguna, tetapi tidak memenuhi semua kebutuhan. Selain rutin yang lebih
dasar, kita dapat memperoleh plot berbingkai dari objek apa pun yang diinginkan.
Walaupun Euler bukan program 3D, ia dapat menggabungkan beberapa objek dasar. Kita coba
memvisualisasikan sebuah paraboloid beserta bidang singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Penjelasan: fungsi myplot menggambar dua permukaan pada satu plot. Pertama bidang
z = 0,2(x - 0,1)/2 berwarna oranye. Lalu holding(1) menahan plot agar permukaan kedua,
paraboloid z = (x^2 + y^2)/2, digambar di atasnya. Setelah itu holding(h) mengembalikan
keadaan semula.
Catatan: bidang singgung paraboloid z = (x^2 + y^2)/2 di titik (a,b) adalah
z = f(a,b) + f_x(a,b)(x - a) + f_y(a,b)(y - b). Di titik (0,1; 0) diperoleh
z = 0,005 + 0,1(x - 0,1) = 0,1x - 0,005. Rumus pada kode, 0,2(x - 0,1)/2 = 0,1x - 0,01,
memiliki kemiringan yang benar tetapi bergeser 0,005 sehingga tidak tepat menyinggung.
Untuk singgung yang tepat, ganti dengan 0.1*x-0.005.
Sekarang framedplot() menyediakan bingkai dan mengatur pandangan.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30\*pi/180, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/TugasApkom7&8Jihan25030630113-057.png](images/TugasApkom7&8Jihan25030630113-057.png)

Dengan cara yang sama kita dapat memplot bidang kontur secara manual. Perhatikan bahwa
plot3d() mengatur jendela menjadi fullwindow() secara bawaan, sedangkan plotcontourplane()
mengasumsikan hal itu.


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


![images/TugasApkom7&8Jihan25030630113-058.png](images/TugasApkom7&8Jihan25030630113-058.png)

Penjelasan hasil: permukaan z = x^2 - y^4 digambar dengan &gt;hue dan garis level tipis,
sedangkan di bawahnya plotcontourplane menggambar proyeksi garis level otomatis pada
bidang datar.


# Animasi

Euler dapat memakai frame untuk menghitung animasi lebih dulu. Salah satu fungsi yang
memakai teknik ini adalah rotate. Fungsi ini dapat mengubah sudut pandang dan menggambar
ulang plot 3D. Fungsi ini memanggil addpage() untuk setiap plot baru, lalu akhirnya
menganimasikan plot-plot tersebut. Silakan pelajari kode sumber rotate untuk detail
lebih lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasApkom7&8Jihan25030630113-059.png](images/TugasApkom7&8Jihan25030630113-059.png)

Penjelasan hasil: permukaan z = x^2 + y^3 diputar terus-menerus sehingga tampak dari
berbagai sudut. Jika dijalankan di EMT, hasilnya adalah animasi, bukan gambar tunggal.


# Menggambar dengan Povray

Dengan bantuan berkas Euler povray.e, Euler dapat menghasilkan berkas Povray. Hasilnya
sangat enak dilihat.


Anda perlu memasang Povray (32 bit atau 64 bit) dari http://www.povray.org/, lalu
memasukkan subdirektori "bin" Povray ke path lingkungan, atau mengatur variabel
"defaultpovray" dengan path lengkap yang menunjuk ke "pvengine.exe".


Antarmuka Povray pada Euler menghasilkan berkas Povray di direktori home pengguna dan
memanggil Povray untuk memproses berkas tersebut. Nama berkas bawaan adalah current.pov
dan direktori bawaan adalah eulerhome(), biasanya c:\Users\NamaPengguna\Euler. Povray
menghasilkan berkas PNG yang dapat dimuat Euler ke dalam notebook. Untuk membersihkan
berkas-berkas ini, pakai povclear().


Fungsi pov3d sejiwa dengan plot3d. Fungsi ini dapat menggambar grafik fungsi f(x,y), atau
permukaan dengan koordinat X, Y, Z dalam matriks, termasuk garis level opsional. Fungsi ini
menjalankan raytracer secara otomatis dan memuat adegannya ke notebook Euler.


Selain pov3d(), ada banyak fungsi yang menghasilkan objek Povray. Fungsi-fungsi ini
mengembalikan string yang berisi kode Povray untuk objek tersebut. Untuk memakainya, mulai
berkas Povray dengan povstart(). Lalu pakai writeln(...) untuk menulis objek ke berkas
adegan. Akhirnya, tutup berkas dengan povend(). Secara bawaan raytracer akan berjalan dan
PNG disisipkan ke notebook Euler.


Fungsi-fungsi objek memiliki parameter bernama "look" yang memerlukan string kode Povray
untuk tekstur dan tampilan akhir objek. Fungsi povlook() dapat dipakai untuk menghasilkan
string ini. Parameternya mencakup warna, transparansi, pewarnaan Phong, dan lain-lain.


Perhatikan bahwa semesta Povray memakai sistem koordinat lain. Antarmuka ini menerjemahkan
semua koordinat ke sistem Povray, sehingga kita tetap dapat berpikir dalam sistem koordinat
Euler dengan sumbu z mengarah vertikal ke atas dan sumbu x, y, z mengikuti kaidah tangan
kanan. Anda perlu memuat berkas povray.


\>load povray;


Pastikan direktori bin Povray ada di path. Jika tidak, ubah variabel berikut agar berisi
path menuju berkas eksekusi Povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Catatan: pada saat notebook ini disimpan, perintah povstart pernah memunculkan pesan
"Function povstart not found". Penyebabnya adalah berkas povray belum dimuat pada sesi
tersebut. Pastikan &gt;load povray; sudah dijalankan sebelum memakai povstart, pov3d, atau
fungsi pov... lainnya. Jika muncul "Povray error!", jalankan povend(&lt;exit) agar jendela
Povray tetap terbuka dan pesan galatnya dapat dibaca.
Catatan: pada PDF sumber, semua perintah Povray menampilkan pesan "Command was not allowed!"
karena program Povray tidak diizinkan berjalan di lingkungan tempat PDF itu dibuat. Pada
komputer yang sudah memasang Povray, perintah-perintah di bawah ini dapat dijalankan.


Sebagai kesan pertama, kita memplot fungsi sederhana. Perintah berikut menghasilkan berkas
Povray di direktori pengguna dan menjalankan Povray untuk melacak sinar (ray tracing)
berkas ini. Jika Anda menjalankan perintah berikut, GUI Povray akan terbuka, menjalankan
berkas, dan menutup otomatis. Karena alasan keamanan, Anda akan ditanya apakah mengizinkan
berkas exe berjalan. Anda dapat menekan cancel untuk menghentikan pertanyaan berikutnya.
Anda mungkin perlu menekan OK pada jendela Povray untuk mengakui dialog awal Povray.


\>plot3d("x^2+y^2",zoom=2):


![images/TugasApkom7&8Jihan25030630113-060.png](images/TugasApkom7&8Jihan25030630113-060.png)

\>pov3d("x^2+y^2",zoom=3);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Penjelasan hasil: baris pertama menampilkan paraboloid dengan plot3d biasa untuk
perbandingan, dan baris kedua menampilkan paraboloid yang sama dengan ray tracing:
permukaan halus berwarna hijau dengan bayangan, ditambah sumbu koordinat berupa panah.


Kita dapat membuat fungsi transparan dan menambah tampilan akhir lain. Kita juga dapat
menambahkan garis level pada plot fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45\*pi/180,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Penjelasan hasil: permukaan z = x^2 + y^3 berwarna cyan semi-transparan (nilai transparansi
0,2) dengan garis level pada z = -1; -0,5; 0; 0,5; 1. Karena &gt;anaglyph aktif, dihasilkan
dua gambar yang dipadukan untuk kacamata merah/cyan.


Kadang diperlukan untuk mencegah penskalaan fungsi dan menskalakan fungsi secara manual.
Kita memplot himpunan titik pada bidang kompleks yang hasil kali jaraknya ke 1 dan -1 sama
dengan 1 (lemniskat Bernoulli).


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120\*pi/180,level=1/40,dlevel=0.005,light=[-1,1,1],height=10\*pi/180,n=50, ...  
\>     <fscale,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Penjelasan hasil: jarak z ke 1 dan ke -1 adalah |z - 1| dan |z + 1|. Hasil kalinya 1 jika
((x-1)^2 + y^2)((x+1)^2 + y^2) = 1. Fungsi yang diplot adalah ruas kiri dibagi 40,
sehingga garis level 1/40 menggambar lemniskat tersebut (kurva berbentuk angka delapan)
pada permukaan.


# Plot dengan Koordinat

Sebagai ganti fungsi, kita dapat memplot dengan koordinat. Seperti pada plot3d, kita
memerlukan tiga matriks untuk mendefinisikan objek. Pada contoh ini kita memutar sebuah
fungsi mengelilingi sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40\*pi/180,look=povlook(red,0.1),height=50\*pi/180,axis=0,zoom=4,light=[10,5,15]);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Penjelasan hasil: kurva jari-jari f(z) = z^3 - z + 1 dengan z di [-1,1] diputar mengelilingi
sumbu z dengan 50 sudut. Hasilnya berbentuk vas dengan leher yang menyempit.


Pada contoh berikut kita memplot gelombang teredam. Kita menghasilkan gelombang dengan
bahasa matriks Euler. Kita juga memperlihatkan cara menambahkan objek lain ke adegan pov3d.
Untuk pembuatan objek, lihat contoh-contoh berikut. Perhatikan bahwa plot3d menskalakan
plot agar muat dalam kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30\*pi/180,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Penjelasan hasil: z = e^(-5r) cos(8 pi r)/3 dengan r jarak ke pusat adalah gelombang
melingkar yang teredam eksponensial, ibarat riak air setelah tetesan. Bola kecil
ditambahkan pada adegan lewat parameter add.


Dengan metode pewarnaan lanjut Povray, sangat sedikit titik pun dapat menghasilkan
permukaan yang sangat mulus. Hanya di tepi dan di bayangan, trik ini dapat tampak. Untuk
itu kita perlu menambahkan vektor normal pada setiap titik matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaan adalah [x,y,Z]. Kita hitung dua turunannya terhadap x dan y, lalu
mengambil hasil kali silang sebagai vektor normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita mendefinisikan normal sebagai hasil kali silang dari kedua turunan tersebut, dan
mendefinisikan fungsi koordinat.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Hasilnya [-2xy^3, -3x^2y^2, 1]. Inilah vektor normal permukaan z = x^2 y^3, yaitu
(-z_x, -z_y, 1). Maxima menghitungnya secara simbolik. Kita hanya memakai 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10\*pi/180, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Penjelasan hasil: dengan hanya 25 titik, permukaan z = x^2 y^3 tampak halus berkat vektor
normal yang diberikan (xv, yv, zv). Parameter &lt;shadow mematikan bayangan.


Berikut adalah simpul trefoil karya A. Busser dalam Povray. Versi yang lebih baik ada di
contoh bawaan. Lihat: Examples\Trefoil Knot | Trefoil Knot
Agar tampilan bagus tanpa terlalu banyak titik, kita tambahkan vektor normal di sini. Kita
memakai Maxima untuk menghitung vektor normal. Pertama, tiga fungsi koordinat sebagai
ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Lalu dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang vektor normal, yaitu hasil kali silang kedua turunan.


\>dn &= crossproduct(dx,dy);


Kini kita evaluasi semuanya secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor-vektor normal adalah hasil evaluasi ekspresi simbolik dn[i] untuk i = 1, 2, 3.
Sintaksnya adalah &amp;"ekspresi"(parameter). Ini merupakan alternatif dari metode pada contoh
sebelumnya, ketika kita mendefinisikan ekspresi simbolik NX, NY, NZ terlebih dahulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kita juga dapat membuat jaring di 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0\*pi/180:30\*pi/180:360\*pi/180)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Penjelasan hasil: kisi kawat berbentuk telur: jari-jari lingkaran r = 1 - (x+1)^2/6
diputar mengelilingi sumbu x. Setiap titik digambar sebagai bola kecil dan setiap sisi
sebagai silinder tipis (d=0,02 adalah tebal batang dan dballs=0,05 jari-jari bola).


Dengan povgrid(), kurva pun dimungkinkan.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Penjelasan hasil: kurva (e^(-t) cos 20 pi t, e^(-t) sin 20 pi t, t) adalah heliks yang
jari-jarinya mengecil ke atas seperti pegas kerucut. Sumbu z digambar oleh writeAxis.


# Objek Povray

Di atas kita memakai pov3d untuk memplot permukaan. Antarmuka povray di Euler juga dapat
menghasilkan objek Povray. Objek-objek ini disimpan sebagai string di Euler dan perlu
ditulis ke berkas Povray. Kita memulai keluaran dengan povstart().


\>povstart(zoom=4);


Pertama kita mendefinisikan tiga silinder dan menyimpannya dalam string di Euler. Fungsi
povx() dan sejenisnya hanya mengembalikan vektor [1,0,0], yang dapat dipakai sebagai
gantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray, yang tidak perlu kita pahami pada tahap ini.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti terlihat, kita menambahkan tekstur pada objek dengan tiga warna berbeda. Hal itu
dilakukan oleh povlook(), yang mengembalikan string berisi kode Povray yang relevan. Kita
dapat memakai warna bawaan Euler atau mendefinisikan warna sendiri. Kita juga dapat
menambahkan transparansi atau mengubah cahaya sekitar.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek irisan dan menulis hasilnya ke berkas.


\>writeln(povintersection([c1,c2,c3]));


Irisan tiga silinder sulit divisualisasikan jika belum pernah melihatnya. Bentuknya adalah
benda dengan enam sisi lengkung (benda Steinmetz tiga silinder).


\>povend;


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Fungsi-fungsi berikut menghasilkan fraktal secara rekursif. Fungsi pertama menunjukkan
bagaimana Euler menangani objek Povray sederhana. Fungsi povbox() mengembalikan string yang
berisi koordinat kotak, tekstur, dan tampilan akhir.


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


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Penjelasan hasil: fractal membagi kubus menjadi 27 kubus kecil (3x3x3) dan memanggil dirinya
sendiri pada 9 posisi yang dipilih (8 sudut dan pusat), sampai kedalaman n = 1 ketika
sebuah kotak digambar. Dengan n = 4 diperoleh 9^3 = 729 kotak yang membentuk struktur
fraktal berongga.


Selisih (difference) memungkinkan pemotongan satu objek oleh objek lain. Seperti irisan
(intersection), selisih adalah bagian dari objek CSG (Constructive Solid Geometry) pada
Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini kita mendefinisikan sebuah objek di Povray, bukan memakai string di
Euler. Definisi ditulis ke berkas seketika. Koordinat kotak -1 berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat memakai objek ini dalam povobject(), yang mengembalikan string seperti biasa.


\>c1=povobject("mycube",povlook(red));


Kita membuat kubus kedua, lalu memutar dan menskalakannya sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10\*pi/180)+yrotate(10\*pi/180), scale=1.2);


Lalu kita ambil selisih kedua objek.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Penjelasan hasil: kubus merah [-1,1]^3 dipotong oleh kubus kuning yang digeser sejauh
(1,1,1), diputar 10 derajat terhadap sumbu x dan y, dan diperbesar 1,2 kali. Pada gambar
tampak sudut kubus merah berlubang bersih tempat kubus kuning mengiris.


# Fungsi Implisit pada Povray

Povray dapat memplot himpunan f(x,y,z)=0, sama seperti parameter implicit pada plot3d.
Hasilnya tampak jauh lebih baik. Sintaks fungsinya sedikit berbeda. Anda tidak dapat
memakai keluaran ekspresi Maxima atau ekspresi Euler. Pangkat ditulis dengan pow(x,2),
bukan x^2.


\>povstart(angle=70\*pi/180,height=50\*pi/180,zoom=4);

\>c=0.1; d=0.1; ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Catatan: pada saat disimpan, perintah di atas menghasilkan "Povray error!". Salah satu
dugaan penyebabnya adalah c dan d yang dipakai di dalam string tetapi tidak dikenali oleh
Povray (nilai variabel Euler tidak otomatis diteruskan ke Povray). Perintah ini perlu
diuji dengan mengganti c dan d dengan bilangan langsung di dalam string. Jalankan
povend(&lt;exit) untuk melihat pesan galat Povray.


Contoh berikut adalah permukaan x^2 + y^2 z^2 = 1 yang dibatasi kotak [-2,2]^3.


\>povstart(angle=25\*pi/180,height=10\*pi/180);

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Penjelasan hasil: x^2 + y^2 z^2 = 1 hanya memiliki titik dengan |x| = 1. Irisan tegak lurus
sumbu x berupa hiperbola yz = +-sqrt(1 - x^2) yang mengerut menjadi pasangan garis y = 0
dan z = 0 saat x = +-1. Kotak povbox(-2,2,"") membatasi bagian yang digambar.


Buat permukaan implisit. Perhatikan sintaks berbeda pada ekspresi.


\>povstart(angle=70\*pi/180,height=50\*pi/180,zoom=4);

\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Penjelasan hasil: persamaan x^2 y - y^3 - z^2 = 0 setara dengan z^2 = y(x - y)(x + y).
Permukaan hanya ada di tempat ruas kanan tidak negatif, yaitu pada sektor-sektor bidang xy
yang dibatasi garis y = 0, y = x, dan y = -x. Akibatnya tampak tiga lembar permukaan hijau
yang bertemu di titik asal, digambar bersama sumbu koordinat.


# Objek Mesh

Pada contoh ini kita menunjukkan cara membuat objek mesh dan menggambarnya dengan informasi
tambahan. Kita ingin memaksimumkan xy dengan syarat x + y = 1 dan memperlihatkan bahwa
garis-garis level bersinggungan.


\>povstart(angle=-10\*pi/180,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek dalam string seperti sebelumnya karena terlalu besar. Jadi
kita mendefinisikan objek dalam berkas Povray memakai #declare. Fungsi povtriangles()
melakukannya secara otomatis. Fungsi ini dapat menerima vektor normal seperti pov3d().
Kode berikut mendefinisikan objek mesh dan langsung menuliskannya ke berkas.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram yang akan diiriskan dengan permukaan.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tulis permukaan dikurangi dua cakram.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tulis dua irisan.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tulis sebuah titik di maksimum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu dan selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Penjelasan hasil: permukaan z = xy digambar hijau. Cakram pertama (bidang tegak melalui
garis x + y = 1) mengiris permukaan menurut kurva z = x(1 - x), yaitu parabola merah dengan
puncak di x = 1/2 pada tinggi z = 1/4. Cakram kedua (bidang datar z = 1/4) mengiris
hiperbola xy = 1/4 berwarna abu-abu. Kedua kurva bersinggungan di titik (1/2, 1/2, 1/4),
yang ditandai titik abu-abu. Itulah titik maksimum xy dengan syarat x + y = 1.


# Anaglif pada Povray

Untuk menghasilkan anaglif bagi kacamata merah/cyan, Povray harus berjalan dua kali dari
posisi kamera yang berbeda. Fungsi ini menghasilkan dua berkas Povray dan dua berkas PNG
yang dimuat dengan fungsi loadanaglyph(). Tentu saja Anda memerlukan kacamata merah/cyan
untuk melihat contoh berikut dengan benar. Fungsi pov3d() memiliki sakelar sederhana untuk
menghasilkan anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45\*pi/180,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Penjelasan hasil: permukaan z = -e^(-x^2-y^2)/2 berbentuk sumur lonceng terbalik dengan dasar
di -0,5. Jika Anda membuat adegan dengan objek, Anda perlu menaruh pembuatan adegan ke dalam
sebuah fungsi dan menjalankannya dua kali dengan nilai parameter anaglyph yang berbeda.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90*pi/180));
      cly=povobject(cl,rotate=yrotate(90*pi/180));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi povanaglyph() melakukan semuanya. Parameternya seperti gabungan povstart() dan povend().


\>povanaglyph("myscene",zoom=4.5);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        povray(currentfile,w,h,aspect,exit); 

Penjelasan hasil: bola berjari-jari 1 dikurangi gabungan tiga silinder yang saling tegak
lurus (sepanjang sumbu x, y, dan z, berjari-jari 0,5) dan sebuah kotak, sehingga tersisa
kerangka berongga berwarna merah.


# Mendefinisikan Objek Sendiri

Antarmuka povray pada Euler memuat banyak objek. Namun kita tidak dibatasi pada objek
tersebut. Kita dapat membuat objek sendiri yang menggabungkan objek lain, atau objek yang
benar-benar baru. Kita mendemonstrasikan sebuah torus. Perintah Povray untuk itu adalah
"torus". Jadi kita mengembalikan string dengan perintah ini beserta parameternya. Perhatikan
bahwa torus selalu berpusat di titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Inilah torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita pakai objek ini untuk membuat torus kedua yang digeser dan diputar.


\>t2=povobject(t1,rotate=xrotate(90\*pi/180),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita tempatkan objek-objek ini ke dalam adegan. Untuk tampilannya kita memakai
pewarnaan Phong.


\>povstart(center=[0.4,0,0],angle=0\*pi/180,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
Perintah povend() memanggil program Povray. Namun jika terjadi galat, galatnya tidak
ditampilkan. Karena itu gunakan


\>povend(<exit);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

jika ada yang tidak berjalan. Ini akan membiarkan jendela Povray terbuka.


\>povend(h=320,w=480);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Catatan: pesan "Function povstart not found" pada salinan notebook asli muncul karena povray
belum dimuat; jalankan &gt;load povray; lebih dulu.
Penjelasan hasil: dua torus berjari-jari besar 0,8 dan jari-jari tabung 0,2. Torus kedua
diputar 90 derajat terhadap sumbu x dan digeser 0,8 satuan ke arah x, sehingga kedua torus
saling mengait seperti dua mata rantai.


Berikut contoh yang lebih rumit. Kita menyelesaikan masalah program linear


dan memperlihatkan titik-titik layak serta titik optimum dalam plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini memiliki penyelesaian.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Hasilnya [0, 1, 0.5]. Ya, ada. Titik optimumnya (0, 1, 0,5) dengan nilai tujuan 1,5.
Berikutnya kita mendefinisikan dua objek. Yang pertama adalah bidang


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Lalu kita definisikan irisan semua setengah ruang dan sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita dapat memplot adegannya.


\>povstart(angle=120\*pi/180,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut adalah lingkaran di sekitar titik optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Dan sebuah panah dalam arah optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita menambahkan teks ke layar. Teks hanyalah objek 3D. Kita perlu menempatkan dan
memutarnya sesuai pandangan kita.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5\*pi/180)); ...  
\>   povend();


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Penjelasan hasil: daerah layak berupa polihedron hijau transparan yang dibatasi empat bidang
dan tiga bidang koordinat. Titik optimum terletak pada salah satu sudutnya, dan panah merah
menunjuk arah gradien c = (1,1,1), yaitu arah kenaikan fungsi tujuan.


# Contoh Lain

Anda dapat menemukan contoh Povray lainnya di Euler pada berkas-berkas berikut.
- Examples/Dandelin Spheres
- Examples/Donat Math
- Examples/Trefoil Knot
- Examples/Optimization by Affine Scaling


# Contoh Tambahan dari Buku

Bagian ini memuat contoh dan soal dari buku-buku di Google Drive yang diselesaikan dengan EMT.


## Contoh 1. Persamaan bola dengan pusat dan jari-jari diketahui

Sumber: Algebra and Trigonometry (4th ed.), Bagian 9.3, Contoh 4.
Soal: tentukan persamaan bola berjari-jari 5 dengan pusat C(2,-1,3), lalu gambarlah.


Penyelesaian teori: masukkan h = 2, k = -1, l = 3, dan r = 5 ke persamaan bola. Untuk
menggambarnya, bola diparametrisasi dengan pusat digeser ke C.


\>t=linspace(0,2pi,100); s=linspace(-pi/2,pi/2,50)'; ...  
\>   x=2+5\*cos(s)\*cos(t); y=-1+5\*cos(s)\*sin(t); z=3+5\*sin(s); ...  
\>   plot3d(x,y,z,\>hue,color=blue,grid=[10,20]):


![images/TugasApkom7&8Jihan25030630113-061.png](images/TugasApkom7&8Jihan25030630113-061.png)

Penjelasan hasil: tampak bola berjari-jari 5. Label sumbu menunjukkan x di [-3,7], y di
[-6,4], dan z di [-2,8], sesuai pusat (2,-1,3) dan jari-jari 5.


## Contoh 2. Pusat dan jari-jari bola dari bentuk umum

Sumber: Algebra and Trigonometry (4th ed.), Bagian 9.3, Contoh 5.
Soal: tunjukkan bahwa


adalah persamaan bola, lalu tentukan pusat dan jari-jarinya.
Penyelesaian teori: lengkapi kuadrat pada x, y, dan z.


Jadi pusatnya (2,-3,-1) dan jari-jarinya sqrt(8) = 2*sqrt(2) = 2,83. Untuk memeriksa secara
numerik di EMT, kita gambar bola tersebut dan hitung jari-jarinya.


\>r=sqrt(8)


    2.82842712475

\>t=linspace(0,2pi,100); s=linspace(-pi/2,pi/2,50)'; ...  
\>   x=2+r\*cos(s)\*cos(t); y=-3+r\*cos(s)\*sin(t); z=-1+r\*sin(s); ...  
\>   plot3d(x,y,z,\>hue,color=red,grid=[10,20]):


![images/TugasApkom7&8Jihan25030630113-062.png](images/TugasApkom7&8Jihan25030630113-062.png)

Penjelasan hasil: perintah pertama menghasilkan 2,8284. Bola yang tampak berpusat di
(2,-3,-1). Jika disubstitusikan ke persamaan awal, setiap titik pada bola memenuhi
x^2 + y^2 + z^2 - 4x + 6y + 2z + 6 = 0.


## Contoh 3. Jejak bola pada bidang

Sumber: Algebra and Trigonometry (4th ed.), Bagian 9.3, Contoh 6.
Soal: uraikan jejak bola


pada (a) bidang xy (z = 0) dan (b) bidang z = 9.
Penyelesaian teori: substitusikan z = 0 sehingga (x-2)^2 + (y-4)^2 = 36 - 25 = 11, yaitu
lingkaran berjari-jari sqrt(11) = 3,317 yang berpusat di (2,4,0). Substitusikan z = 9
sehingga (x-2)^2 + (y-4)^2 = 36 - 16 = 20, yaitu lingkaran berjari-jari sqrt(20) = 4,472
yang berpusat di (2,4,9). Pada EMT kita menandai kedua jejak dengan pita level pada nilai z.


\>sqrt(36-25), sqrt(36-16)


    3.31662479036
    4.472135955

\>t=linspace(0,2pi,120); s=linspace(-pi/2,pi/2,60)'; ...  
\>   x=2+6\*cos(s)\*cos(t); y=4+6\*cos(s)\*sin(t); z=5+6\*sin(s); ...  
\>   plot3d(x,y,z,\>hue,color=blue,values=z,contourcolor=red, ...  
\>     level=[-0.1,8.9;0.1,9.1]):


![images/TugasApkom7&8Jihan25030630113-063.png](images/TugasApkom7&8Jihan25030630113-063.png)

Penjelasan hasil: dua nilai yang dihasilkan perintah pertama adalah 3,3166 dan 4,4721. Pada
bola tampak dua cincin merah, yaitu pita z antara -0,1 sampai 0,1 dan antara 8,9 sampai 9,1.
Cincin bawah lebih ke
{% endraw %}
