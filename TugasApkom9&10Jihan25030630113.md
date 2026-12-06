{% raw %}
 # TugasApkom9&10Jihan25030630113
## Ringkasan sintaks EMT yang sering dipakai

Sintaks | Fungsi function f(x) := rumus | Fungsi numerik; dihitung
langsung bila diberi angka atau vektor. function f(x) &amp;= rumus |
Fungsi simbolik (Maxima) yang tetap dapat dievaluasi secara numerik.
function f(x) &amp;&amp;= rumus | Fungsi simbolik murni; tidak dapat
dievaluasi langsung. $ekspresi / $showev('...) | Menampilkan
ekspresi/perhitungan Maxima dalam bentuk LaTeX. Tanda petik tunggal '
menahan evaluasi sehingga soalnya ikut ditampilkan. &amp;perintah |
Menjalankan perintah Maxima (mis. &amp;assume(x&gt;0), &amp;forget(x&gt;0),
&amp;kill(a)). plot2d("f(x)",a,b) | Grafik fungsi pada interval [a, b];
&gt;add menambahkan grafik pada gambar yang sudah ada.
integrate("f(x)",a,b) | Integral tentu numerik (kuadratur). Bentuk
simbolik: $integrate(f(x),x,a,b). limit(f(x),x,a) | Limit di titik a;
opsi plus, minus, inf, minf. diff(f(x),x) | Turunan simbolik;
diff(f,3) / diffc(f,3) adalah turunan numerik.


# 1. Fungsi

## 1.1 Uraian materi

Fungsi f dari himpunan A ke himpunan B adalah aturan yang mengaitkan
setiap x ? A dengan tepat satu nilai f(x) ? B. Himpunan A disebut
daerah asal (domain) dan himpunan semua nilai f(x) disebut daerah
hasil (range). Jenis fungsi yang dibahas: polinom, rasional, akar,
trigonometri, eksponensial, logaritma, dan fungsi bagian (piecewise).


Komposisi fungsi didefinisikan oleh (f°g)(x) = f(g(x)); domainnya
adalah semua x di domain g sehingga g(x) berada di domain f. Pada
umumnya f°g ? g°f.


Domain sering dibatasi oleh tiga hal: penyebut tidak boleh nol,
bilangan di bawah akar kuadrat tidak boleh negatif, dan argumen
logaritma harus positif.


## 1.2 Mendefinisikan fungsi di EMT

Fungsi numerik didefinisikan dengan :=. Contoh: f(x) = 2x² + e^(sin x)
dan g(x) = v(x² - 3x)/(x + 1).


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

Penjelasan: f(0) = 0 + e° = 1; f(1) = 2 + e^(sin 1) ˜ 2 + 2,3198 = 4,3198; f(p) = 2p² + e° ˜ 19,739 + 1 = 20,739.


\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

\>g(1)


    Floating point error!
    Error in sqrt
    Try "trace errors" to inspect local variables after errors.
    g:
        useglobal; return sqrt(x^2-3*x)/(x+1) 
    Error in:
    g(1) ...
        ^

Domain g adalah x² - 3x = 0 dan x ? -1, yaitu x = 0 atau x = 3 (dengan x ? -1). Karena 1 berada di luar domain, EMT melaporkan kesalahan pada sqrt untuk g(1). Pesan galat seperti ini adalah cara EMT memberi tahu bahwa nilai berada di luar domain.


## Komposisi fungsi

\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi

\>h(5) // sama dengan f(g(5))


    2.20920171961

Pengecekan manual: g(5) = v10/6 ˜ 0,5270, sehingga f(g(5)) ˜ 2(0,2778) + e^(sin 0,5270) ˜ 0,5556 + 1,6538 = 2,2092. Sebaliknya f(5) = 50 + e^(sin 5) ˜ 50,383 sehingga g(f(5)) ˜ 0,9509. Nilai f(g(5)) ? g(f(5)) menunjukkan bahwa komposisi tidak komutatif.


## Evaluasi pada vektor

\>f(0:10) // nilai f(0), f(1), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // sama, berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

Operator a:b membentuk vektor bilangan bulat dari a sampai b. Fungsi numerik EMT bekerja elemen demi elemen sehingga satu perintah menghasilkan banyak nilai sekaligus.


## Fungsi bagian (piecewise)

Fungsi f(x) = x³ untuk x &gt; 0 dan f(x) = x² untuk x = 0 tidak dapat ditulis satu baris dengan := berisi if, tetapi dapat didefinisikan sebagai program. Kata map membuat fungsi menerima vektor.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1), f(-2)


    1
    4

\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):


![images/TugasApkom9&10Jihan25030630113-001.png](images/TugasApkom9&10Jihan25030630113-001.png)

Baris yang diawali $ adalah lanjutan dari baris .... Perhatikan hasil f(-5:5): untuk x = 0 nilainya x² (25, 16, 9, 4, 1, 0), untuk x &gt; 0 nilainya x³ (1, 8, 27, 64, 125). Alternatif satu baris: function f(x) := (x&gt;0)x^3+(x&lt;=0)x^2, karena pernyataan benar bernilai 1 dan salah bernilai 0.


## Fungsi simbolik

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi simbolik


    
                                     3 x + 1
                                  2 E
    

Dengan &amp;= hasil komposisi tampil dalam bentuk rumus: f(g(x)) = 2e^(3x+1). Fungsi simbolik juga dapat dipakai untuk diferensiasi dan integrasi pada bab berikutnya.


## 1.3 Latihan

Soal 1. Definisikan lima fungsi berbeda jenis, hitung nilainya di beberapa titik dan pada vektor, lalu gambar grafiknya. Fungsi yang dipilih: f1 polinom, f2 rasional, f3 trigonometri, f4 eksponensial (kurva lonceng), f5 logaritma, dan f6 fungsi bagian.


\>function f1(x) := x^3-3\*x+1

\>function f2(x) := (x^2-1)/(x-2)

\>function f3(x) := 2\*sin(x)+cos(2\*x)

\>function f4(x) := exp(-x^2/2)

\>function f5(x) := log(x^2+1)

\>function f6(x) := (x\>0)\*x^3+(x<=0)\*x^2

\>f1(0), f1(1), f1(3)


    1
    -1
    19

\>f1(-3:3)


    [-17,  -1,  3,  1,  -1,  3,  19]

\>f2(0), f2(1), f2(3)


    0.5
    0
    8

\>f3(0), f3(1), f3(3)


    1
    1.26679513307
    1.24241030277

\>f4(0), f4(1), f4(3)


    1
    0.606530659713
    0.0111089965382

\>f5(0), f5(1), f5(3)


    0
    0.69314718056
    2.30258509299

\>f6(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>plot2d("f1(x)",-3,3); plot2d("f4(x)",-3,3,\>add):


![images/TugasApkom9&10Jihan25030630113-002.png](images/TugasApkom9&10Jihan25030630113-002.png)

\>plot2d(["f1(x)","f3(x)"],-3,3,color=[blue,red]);: // dua kurva sekaligus


    Space between commands expected!
    Found: : // dua kurva sekaligus (character 58)
    You can disable this in the Options menu.
    Error in:
    plot2d(["f1(x)","f3(x)"],-3,3,color=[blue,red]);: // dua kurva ...
                                                    ^

Fungsi | f(0) | f(1) | f(3) | Catatan
f1(x)=x³-3x+1 | 1 | -1 | 19 | f1(-3:3) = [-17, -1, 3, 1, -1, 3, 19]
f2(x)=(x²-1)/(x-2) | 0,5 | 0 | 8 | Tidak terdefinisi di x = 2 (asimtot tegak)
f3(x)=2 sin x + cos 2x | 1 | 1,2668 | 1,2424 | Periodik dengan periode 2p
f4(x)=e^(-x²/2) | 1 | 0,6065 | 0,0111 | Genap, maksimum di x = 0
f5(x)=ln(x²+1) | 0 | 0,6931 | 2,3026 | Domain semua bilangan real


Gambar: Gambar 1.1. Grafik fungsi f1 sampai f6


Ciri-ciri gambar (untuk mencocokkan dengan hasil EMT):
- Tersusun 2 baris × 3 kolom; setiap panel memuat satu kurva tunggal.
- f1 = x³ - 3x + 1 (interval [-3, 3]): kurva kubik, memotong sumbu y di 1, maksimum lokal di (-1, 3) dan minimum lokal di (1, -1).
- f2 = (x² - 1)/(x - 2) (interval [-3, 6], sumbu y dipotong -20 s.d. 30): dua cabang yang terputus di asimtot tegak x = 2; memotong sumbu x di x = -1 dan x = 1.
- f3 = 2 sin x + cos 2x (interval [-2p, 2p]): gelombang periodik periode 2p dengan nilai antara -3 dan 1,5.
- f4 = e^(-x²/2) (interval [-3, 3]): kurva lonceng simetris, maksimum 1 di x = 0, mendekati 0 di kedua ujung.
- f5 = ln(x² + 1) (interval [-3, 3]): simetris terhadap sumbu y, minimum 0 di x = 0, naik lambat.
- f6 (interval [-5, 5]): sisi kiri berupa parabola x² (x = 0), sisi kanan kubik x³ (x &gt; 0) yang naik cepat; kedua bagian bertemu di (0, 0).
Perintah EMT yang menghasilkan gambar serupa:


\>plot2d("f1(x)",-3,3):


![images/TugasApkom9&10Jihan25030630113-003.png](images/TugasApkom9&10Jihan25030630113-003.png)

\>plot2d("f2(x)",-3,6,-20,30):


![images/TugasApkom9&10Jihan25030630113-004.png](images/TugasApkom9&10Jihan25030630113-004.png)

\>plot2d("f3(x)",-2\*pi,2\*pi):


![images/TugasApkom9&10Jihan25030630113-005.png](images/TugasApkom9&10Jihan25030630113-005.png)

\>plot2d("f4(x)",-3,3):


![images/TugasApkom9&10Jihan25030630113-006.png](images/TugasApkom9&10Jihan25030630113-006.png)

\>plot2d("f5(x)",-3,3):


![images/TugasApkom9&10Jihan25030630113-007.png](images/TugasApkom9&10Jihan25030630113-007.png)

\>plot2d("f6(x)",-5,5):


![images/TugasApkom9&10Jihan25030630113-008.png](images/TugasApkom9&10Jihan25030630113-008.png)

Penjelasan: f2 memiliki asimtot tegak x = 2 karena penyebut bernilai nol di sana (pada grafik, kurva terputus). Nilai f2(1) = 0 karena pembilang x² - 1 = 0 di x = 1. Fungsi f4 bernilai paling besar di x = 0 dan turun cepat menuju 0 saat |x| membesar. Fungsi f5 bernilai 0 di x = 0 dan tumbuh lambat (logaritmik).


Soal 2. Fungsi dua variabel f(x, y) = x² - y² (permukaan pelana).


\>function f(x,y) := x^2-y^2

\>f(1,2), f(2,1), f(0,0)


    -3
    3
    0

\>plot3d("x^2-y^2",r=2);: // permukaan


    Space between commands expected!
    Found: : // permukaan (character 58)
    You can disable this in the Options menu.
    Error in:
    plot3d("x^2-y^2",r=2);: // permukaan ...
                          ^

\>plot2d("x^2-y^2",r=2,level=-4:2:4,n=100);: // kurva ketinggian (kontur)


    Space between commands expected!
    Found: : // kurva ketinggian (kontur) (character 58)
    You can disable this in the Options menu.
    Error in:
    plot2d("x^2-y^2",r=2,level=-4:2:4,n=100);: // kurva ketinggian ...
                                             ^

Gambar: Gambar 1.2. Permukaan z = x² - y² dan kurva konturnya


Ciri-ciri gambar (untuk mencocokkan dengan hasil EMT):
- Panel kiri: permukaan pelana z = x² - y² pada -2 = x, y = 2; naik ke arah sumbu x, turun ke arah sumbu y, titik pelana di (0, 0, 0). Di EMT tampil sebagai jaring berwarna sesuai tampilan plot3d.
- Panel kanan: kurva kontur berupa hiperbola; level 0 berupa dua garis lurus y = x dan y = -x yang berpotongan di titik asal; kontur simetris terhadap kedua sumbu.
Perintah EMT yang menghasilkan gambar serupa:


\>plot3d("x^2-y^2",r=2):


![images/TugasApkom9&10Jihan25030630113-009.png](images/TugasApkom9&10Jihan25030630113-009.png)

\>plot2d("x^2-y^2",r=2,level=-4:2:4,n=100):


![images/TugasApkom9&10Jihan25030630113-010.png](images/TugasApkom9&10Jihan25030630113-010.png)

Penjelasan: f(1,2) = 1 - 4 = -3 dan f(2,1) = 4 - 1 = 3, jadi urutan variabel berpengaruh. Titik (0,0) adalah titik pelana: naik sepanjang sumbu x dan turun sepanjang sumbu y. Kurva ketinggian f = c berupa hiperbola; untuk c = 0 berupa dua garis y = ±x.


# 2. Limit Fungsi

## 2.1 Uraian materi

Definisi kerja. lim_{x?a} f(x) = L berarti f(x) dapat dibuat sedekat mungkin dengan L dengan mengambil x cukup dekat ke a (dari kedua sisi), tanpa mengharuskan x = a. Definisi presisi (e–d): untuk setiap e &gt; 0 terdapat d &gt; 0 sehingga jika 0 &lt; |x - a| &lt; d maka |f(x) - L| &lt; e.


Limit sepihak. Limit kanan x?a? (x &gt; a) dan limit kiri x?a? (x &lt; a). Limit ada jika dan hanya jika kedua limit sepihak ada dan sama. Jika berbeda, limitnya tidak ada.


Sifat-sifat limit (jika lim f dan lim g ada, c konstanta):


* 
lim [c·f(x)] = c·lim f(x); lim [f ± g] = lim f ± lim g; lim [f·g] = lim f · lim g;

* 
lim [f/g] = lim f / lim g asalkan lim g ? 0; lim [f(x)]n = [lim f(x)]n.


Teknik menghitung limit (dari Cheat Sheet):


* 
Fungsi kontinu: jika f kontinu di a maka lim f(x) = f(a).

* 
Faktorkan dan sederhanakan: untuk bentuk 0/0 pada fungsi rasional.

* 
Rasionalisasi: kalikan dengan sekawan bila ada akar.

* 
Aturan L'Hôpital: jika bentuknya 0/0 atau 8/8 maka lim f/g = lim f'/g'.

* 
Polinom di tak hingga: bagi pembilang dan penyebut dengan pangkat x tertinggi di penyebut.

* 
Fungsi bagian: hitung limit kiri dan kanan secara terpisah.


Limit istimewa: lim sin x / x = 1 (x?0); lim (1 - cos x)/x = 0; lim (1 + 1/x)^x = e (x?8); lim (1 + x)^(1/x) = e (x?0).


Teorema Nilai Antara (IVT): jika f kontinu pada [a, b] dan M di antara f(a) dan f(b), maka ada c ? [a, b] dengan f(c) = M. Akibatnya, jika f(a) dan f(b) berbeda tanda maka f memiliki akar pada (a, b); inilah dasar metode bagi dua dan pencarian akar solve.


## 2.2 Menghitung limit dengan EMT

EMT memakai fungsi limit dari Maxima: limit(ekspresi, variabel, titik). Titik dapat berupa bilangan, inf (+8), atau minf (-8). Limit kanan/kiri ditulis dengan opsi plus/minus. Hasil dapat berupa nilai, und (tak terdefinisi), ind (tak tentu tetapi terbatas, misalnya berosilasi), atau infinity (tak hingga kompleks). Gunakan $showev('limit(...)) agar soal dan hasilnya tampil lengkap.


## Contoh 1: bentuk 0/0 pada fungsi rasional

\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-012.png](images/TugasApkom9&10Jihan25030630113-012.png)

Penjelasan analitik: pembilang = (x - 3)²(x - 7) dan penyebut = (x - 3)²(x + 2). Setelah faktor (x - 3)² dicoret, limitnya (x - 7)/(x + 2) di x = 3 adalah -4/5. Fungsi tidak terdefinisi di x = 3 (diskontinu yang dapat dihapus), sehingga pada grafik titik (3, -4/5) digambar sebagai lingkaran kosong dengan style="ow".


## Contoh 2: limit trigonometri

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-014.png](images/TugasApkom9&10Jihan25030630113-014.png)

\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-016.png](images/TugasApkom9&10Jihan25030630113-016.png)

Penjelasan: untuk x kecil sin x ˜ x dan 1 - cos x ˜ x²/2, sehingga 2x·x/(x²/2) = 4. Untuk limit kedua, cot(7h)/cot(5h) = tan(5h)/tan(7h) ˜ 5h/7h = 5/7. (Catatan: pada notebook asli kalimat "diskontinu di x=3" untuk contoh pertama dari dua contoh ini seharusnya "diskontinu di x=0", karena fungsi tak terdefinisi di x = 0.)


## Contoh 3: kumpulan limit lain

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


$$\lim_{x\rightarrow 8}{\frac{\frac{x^{\frac{1}{3}}}{2}-1}{x-8}}=
 \frac{1}{24}$$\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>$showev('limit(sin(x^3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x^3}{x}}=0$$\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


$$\lim_{x\rightarrow 3}{\frac{x^2-9}{2\,x^2-5\,x-3}}=\frac{6}{7}$$\>$showev('limit((1-cos(x))/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x}}=0$$\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| +x^2}{x^2-\left| x
 \right| }}=-1$$Limit | Hasil | Penjelasan
x?8: ((x/8)^(1/3) - 1)/(x - 8) | 1/24 | Misal u = (x/8)^(1/3), x = 8u³: (u-1)/(8(u³-1)) = 1/(8(u²+u+1)) ? 1/24.
x?0: 1/(2x - 1) | -1 | Fungsi kontinu di 0; substitusi langsung.
x?5: (x²-3x-10)/(x-5) | 7 | Pembilang = (x-5)(x+2); sisa x + 2 ? 7.
x?8: v(x²+x) - x | 1/2 | Kalikan sekawan: x/(v(x²+x)+x) = 1/(v(1+1/x)+1) ? 1/2.
x?1?: |x-1|/(x-1) | -1 | Untuk x &lt; 1, |x-1| = -(x-1), sehingga hasilnya -1. (Limit kanan = +1; limit dua sisi tidak ada.)
x?0: sin x / x | 1 | Limit istimewa.
x?0: sin(x³)/x | 0 | = x²·(sin x³ / x³) ? 0·1 = 0.
x?3: (x²-9)/(2x²-5x-3) | 6/7 | = (x+3)/(2x+1) setelah (x-3) dicoret ? 6/7.
x?0: (1-cos x)/x | 0 | (1-cos x)/x ˜ x/2 ? 0.
x?0: (x²+|x|)/(x²-|x|) | -1 | Bagi dengan |x|: (|x|+1)/(|x|-1) ? -1.


## Contoh 4: limit di tak hingga dan bilangan e

\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$\>plot2d("(1+1/x)^x",0,1000):


![images/TugasApkom9&10Jihan25030630113-028.png](images/TugasApkom9&10Jihan25030630113-028.png)

\>$showev('limit((1+k/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{k}{x}+1\right)^{x}}=e^{k}$$\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$\>$showev('limit((x/(x+k))^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{x}{x+k}\right)^{x}}=e^ {- k
  }$$\>$showev('limit((E^x-E^2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$Penjelasan: (1 + k/x)^x = [(1 + k/x)^(x/k)]^k ? e^k. Limit (x/(x+k))^x = (1 + k/x)^(-x) ? e^(-k). Limit terakhir adalah definisi turunan e^x di x = 2, yaitu e².


## Contoh 5: limit yang tidak ada atau di luar domain real

\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$\>plot2d("sin(1/x)",-5,5):


![images/TugasApkom9&10Jihan25030630113-035.png](images/TugasApkom9&10Jihan25030630113-035.png)

\>$showev('limit(log(x), x, minf))


$$\lim_{x\rightarrow  -\infty }{\log x}={\it infinity}$$\>$showev('limit((-2)^x,x, inf))


$$\lim_{x\rightarrow \infty }{\left(-2\right)^{x}}={\it infinity}$$\>$showev('limit(t-sqrt(2-t),t,2,minus))


$$\lim_{t\uparrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,5,plus)) // perhatikan hasilnya


$$\lim_{t\downarrow 5}{t-\sqrt{2-t}}=5-\sqrt{3}\,i$$Penjelasan: sin(1/x) berosilasi antara -1 dan 1 tanpa henti saat x?0, sehingga limitnya "ind" (tak tentu tetapi terbatas); di tak hingga 1/x?0 sehingga sin(1/x)?0. Untuk log x dengan x?-8 dan (-2)^x, fungsi tidak bernilai real sehingga Maxima melaporkan "infinity" (tak hingga kompleks); hasil ini tidak bermakna sebagai limit real. Pada t?5? ekspresi 2 - t negatif sehingga akarnya imajiner dan hasil bilangan kompleks menunjukkan bahwa titik 5 berada di luar domain real (domain t = 2).


## 2.3 Menunjukkan limit dengan grafik

Berikut perintah untuk menggambar limit yang diminta pada notebook ("Tunjukkan limit tersebut dengan grafik"). Pola yang sama: gambar kurva, lalu tandai titik limit dengan lingkaran kosong.


\>plot2d("((x/8)^(1/3)-1)/(x-8)",7.9,8.1); plot2d(8,1/24,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-040.png](images/TugasApkom9&10Jihan25030630113-040.png)

\>plot2d("1/(2\*x-1)",-1,0.45); plot2d(0,-1,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-041.png](images/TugasApkom9&10Jihan25030630113-041.png)

\>plot2d("(x^2-3\*x-10)/(x-5)",2,8); plot2d(5,7,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-042.png](images/TugasApkom9&10Jihan25030630113-042.png)

\>plot2d("sqrt(x^2+x)-x",1,400); plot2d("0.5",1,400,\>add,style="--"):


![images/TugasApkom9&10Jihan25030630113-043.png](images/TugasApkom9&10Jihan25030630113-043.png)

\>plot2d("abs(x-1)/(x-1)",-2,2); plot2d(1,-1,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-044.png](images/TugasApkom9&10Jihan25030630113-044.png)

\>plot2d("sin(x^3)/x",-3,3); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-045.png](images/TugasApkom9&10Jihan25030630113-045.png)

\>plot2d("(x^2-9)/(2\*x^2-5\*x-3)",0,5); plot2d(3,6/7,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-046.png](images/TugasApkom9&10Jihan25030630113-046.png)

\>plot2d("(1-cos(x))/x",-pi,pi); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-047.png](images/TugasApkom9&10Jihan25030630113-047.png)

\>plot2d("(x^2+abs(x))/(x^2-abs(x))",-0.9,0.9); plot2d(0,-1,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-048.png](images/TugasApkom9&10Jihan25030630113-048.png)

\>plot2d("(1+x)^(1/x)",0.001,5); plot2d("E",0.001,5,\>add,style="--"):


![images/TugasApkom9&10Jihan25030630113-049.png](images/TugasApkom9&10Jihan25030630113-049.png)

Gambar: Gambar 2.1. Beberapa limit dan nilai limitnya (lingkaran kosong = titik yang tidak terdefinisi; garis putus-putus = asimtot mendatar)


Ciri-ciri gambar (untuk mencocokkan dengan hasil EMT):
- Tersusun 2 baris × 3 kolom; lingkaran kosong (?) menandai titik yang tidak terdefinisi tetapi limitnya ada; garis putus-putus merah menandai asimtot mendatar y = L.
- 1/(2x - 1), x ? 0: kurva hiperbola dengan asimtot tegak di x = 0,5; lingkaran kosong di (0, -1) (sumbu y dibatasi -5 s.d. 5).
- (x² - 3x - 10)/(x - 5), x ? 5: berupa garis lurus y = x + 2 dengan lubang (lingkaran kosong) di (5, 7).
- v(x² + x) - x, x ? 8: kurva naik cepat lalu mendatar mendekati garis y = 0,5.
- |x - 1|/(x - 1), x ? 1?: dua potongan datar: y = -1 di kiri x = 1 dan y = +1 di kanan; lingkaran kosong di (1, -1) (loncatan).
- sin(x³)/x, x ? 0: osilasi makin rapat ke arah luar, melalui (0, 0) dengan lubang di titik tersebut.
- (1 + 1/x)?, x ? 8: kurva naik dari 1 (di dekat x = 0) lalu mendekati garis y = e ˜ 2,718.
Perintah EMT yang menghasilkan gambar serupa:


\>plot2d("1/(2\*x-1)",-1,0.45,-5,5); plot2d(0,-1,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-050.png](images/TugasApkom9&10Jihan25030630113-050.png)

\>plot2d("(x^2-3\*x-10)/(x-5)",2,8); plot2d(5,7,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-051.png](images/TugasApkom9&10Jihan25030630113-051.png)

\>plot2d("sqrt(x^2+x)-x",1,400); plot2d("0.5",1,400,\>add,style="--"):


![images/TugasApkom9&10Jihan25030630113-052.png](images/TugasApkom9&10Jihan25030630113-052.png)

\>plot2d("abs(x-1)/(x-1)",-2,2); plot2d(1,-1,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-053.png](images/TugasApkom9&10Jihan25030630113-053.png)

\>plot2d("sin(x^3)/x",-3,3); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-054.png](images/TugasApkom9&10Jihan25030630113-054.png)

\>plot2d("(1+1/x)^x",0.001,60); plot2d("E",0.001,60,\>add,style="--"):


![images/TugasApkom9&10Jihan25030630113-055.png](images/TugasApkom9&10Jihan25030630113-055.png)

Interpretasi grafik: pada grafik 1/(2x-1), (x²-3x-10)/(x-5) dan sin(x³)/x kurva tampak mendekati satu nilai ketika x mendekati titik yang ditandai, sesuai nilai limit yang dihitung Maxima. Pada grafik v(x²+x)-x dan (1+1/x)? kurva mendekati garis mendatar y = 1/2 dan y = e. Pada |x-1|/(x-1) terlihat loncatan: sisi kiri bernilai -1 dan sisi kanan +1.


## 2.4 Latihan

Soal. Hitung limit-limit berikut (di sebuah titik dan di tak hingga), lalu konfirmasikan dengan grafik.


\>$showev('limit((x^2-4)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{x^2-4}{x-2}}=4$$\>$showev('limit(sin(3\*x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin \left(3\,x\right)}{x}}=3$$\>$showev('limit((1-cos(x))/x^2,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x^2}}=\frac{1}{2}$$\>$showev('limit((3\*x^2+2\*x)/(5\*x^2-1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{3\,x^2+2\,x}{5\,x^2-1}}=\frac{3}{
 5}$$\>$showev('limit(x\*log(x),x,0,plus))


$$\lim_{x\downarrow 0}{x\,\log x}=0$$\>$showev('limit((1+2/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{2}{x}+1\right)^{x}}=e^2$$\>$showev('limit((E^x-1)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{e^{x}-1}{x}}=1$$\>$showev('limit(1/x,x,0,plus))


$$\lim_{x\downarrow 0}{\frac{1}{x}}=\infty $$\>$showev('limit(1/x,x,0,minus))


$$\lim_{x\uparrow 0}{\frac{1}{x}}= -\infty $$\>$showev('limit(1/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{x}}={\it infinity}$$\>plot2d("x\*log(x)",0.0001,1); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasApkom9&10Jihan25030630113-066.png](images/TugasApkom9&10Jihan25030630113-066.png)

\>plot2d("(3\*x^2+2\*x)/(5\*x^2-1)",1,100); plot2d("3/5",1,100,\>add,style="--"):


![images/TugasApkom9&10Jihan25030630113-067.png](images/TugasApkom9&10Jihan25030630113-067.png)

No. | Limit | Hasil | Penjelasan
1 | x?2: (x²-4)/(x-2) | 4 | (x-2)(x+2)/(x-2) = x+2 ? 4.
2 | x?0: sin 3x / x | 3 | = 3·(sin 3x)/(3x) ? 3·1.
3 | x?0: (1-cos x)/x² | 1/2 | 1 - cos x ˜ x²/2.
4 | x?8: (3x²+2x)/(5x²-1) | 3/5 | Bagi dengan x²: (3+2/x)/(5-1/x²) ? 3/5 (pangkat sama, rasio koefisien utama).
5 | x?0?: x ln x | 0 | Bentuk 0·(-8); tulis ln x/(1/x), L'Hôpital: (1/x)/(-1/x²) = -x ? 0.
6 | x?8: (1+2/x)^x | e² | Kasus (1+k/x)^x dengan k = 2.
7 | x?0: (e?-1)/x | 1 | Definisi turunan e? di 0.
8 | x?0?, x?0? : 1/x | +8 dan -8 | Limit sepihak berbeda; limit dua sisi und. Asimtot tegak x = 0.


Fungsi bagian (Cheat Sheet). g(x) = x² + 5 untuk x &lt; -2 dan g(x) = 1 - 3x untuk x = -2. Limit kiri di x = -2 adalah (-2)² + 5 = 9, limit kanan adalah 1 - 3(-2) = 7. Karena kedua sisi berbeda, lim_{x?-2} g(x) tidak ada.


\>function g(x) := (x<-2)\*(x^2+5)+(x\>=-2)\*(1-3\*x)

\>g(-2.0001), g(-1.9999)


    9.00040001
    6.9997

\>$showev('limit(x^2+5,x,-2,minus)), $showev('limit(1-3\*x,x,-2,plus))


$$\lim_{x\uparrow -2}{x^2+5}=9$$$$\lim_{x\downarrow -2}{1-3\,x}=7$$\>plot2d("g(x)",-4,0);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    plot2d("g(x)",-4,0);: ...
                        ^

Hasil g(-2.0001) ˜ 9,0004 dan g(-1.9999) ˜ 6,9997 menunjukkan loncatan dari 9 ke 7 tepat di x = -2. Jika kedua limit sepihak sama, limit dua sisi ada dan bernilai sama.


## 2.5 Pelengkap dari buku wxMaxima for Calculus I (Hannan): definisi formal dan hampiran limit

Bagian ini dilengkapi dengan teori dan contoh dari buku wxMaxima for Calculus I (Z. Hannan, Solano Community College), Bab 2. Soal disesuaikan dengan sintaks EMT dan hasilnya dicek ulang.


## Uraian materi: definisi presisi limit

* 
Limit di titik: lim_{x?a} f(x) = L jika untuk setiap e &gt; 0 ada d &gt; 0 sehingga |f(x) - L| &lt; e bila 0 &lt; |x - a| &lt; d. Artinya, seberapa pun kecil "toleransi vertikal" e di sekitar L, selalu ada "jendela horizontal" d di sekitar a yang menjamin nilai fungsi berada dalam toleransi itu.

* 
Limit di tak hingga: lim_{x?8} f(x) = L jika untuk setiap e &gt; 0 ada N &gt; 0 sehingga |f(x) - L| &lt; e bila x &gt; N.

* 
Limit tak hingga: lim_{x?a} f(x) = 8 jika untuk setiap M &gt; 0 ada d &gt; 0 sehingga f(x) &gt; M bila 0 &lt; |x - a| &lt; d.


Definisi ini terutama dipakai untuk pembuktian; dengan EMT kita memakainya untuk membangun intuisi: pilih e tertentu, cari titik potong kurva dengan garis y = L ± e, lalu ambil d sebagai jarak terkecil dari a ke kedua titik potong tersebut.


## Contoh 1: e–d untuk ln x di x = 2

**Soal.** Buktikan secara numerik bahwa lim_{x?2} ln x = ln 2. Untuk e = 0,1 tentukan d sehingga |ln x - ln 2| &lt; e bila |x - 2| &lt; d.


\>$showev('limit(log(x),x,2))


$$\lim_{x\rightarrow 2}{\log x}=\log 2$$\>xa=solve("log(x)-log(2)-0.1",2), xb=solve("log(x)-log(2)+0.1",2)


    2.21034183615
    1.80967483607

\>delta=min(xa-2,2-xb)


    0.190325163928

\>plot2d("log(x)",1.6,2.4); plot2d("log(2)+0.1",1.6,2.4,\>add,style="--"); plot2d("log(2)-0.1",1.6,2.4,\>add,style="--"):


![images/TugasApkom9&10Jihan25030630113-071.png](images/TugasApkom9&10Jihan25030630113-071.png)

\>plot2d([2-delta,2-delta],[0.4,0.9],\>add,color=red); plot2d([2+delta,2+delta],[0.4,0.9],\>add,color=red):


![images/TugasApkom9&10Jihan25030630113-072.png](images/TugasApkom9&10Jihan25030630113-072.png)

Penjelasan: garis y = ln 2 ± 0,1 memotong kurva di x ˜ 1,8097 dan x ˜ 2,2103. Jarak ke 2 masing-masing 0,1903 dan 0,2103; diambil yang terkecil, d ˜ 0,19 (agar kedua sisi aman). Jadi untuk setiap x dengan |x - 2| &lt; 0,19 berlaku |ln x - ln 2| &lt; 0,1. Nilai d tidak tunggal: setiap d yang lebih kecil juga memenuhi. Untuk e yang lebih kecil, d harus lebih kecil pula (coba e = 0,01).


## Contoh 2: menghampiri limit dengan barisan nilai

Limit dapat dihampiri dengan menghitung f(x) untuk barisan x yang menuju titik limit. Di EMT cukup dengan vektor.


**Soal.** Hampiri lim_{x?0?} sin(2x)/x dan lim_{x?8} (1 + 1/x)? dengan barisan nilai x.


\>x=10^-(1:6); sin(2\*x)/x


    [1.98669,  1.99987,  2,  2,  2,  2]

\>x=10^(1:6); (1+1/x)^x


    [2.59374,  2.70481,  2.71692,  2.71815,  2.71827,  2.71828]

\>$showev('limit(sin(2\*x)/x,x,0,plus)), $showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\downarrow 0}{\frac{\sin \left(2\,x\right)}{x}}=2$$$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$x | sin(2x)/x | x | (1 + 1/x)?
0,1 | 1,98669 | 10 | 2,59374
0,01 | 1,99987 | 100 | 2,70481
0,001 | 1,9999987 | 1000 | 2,71692
10?4 … | ? 2 | 104 … | 2,71815 ? e


Penjelasan: nilai sin(2x)/x mendekati 2 (karena sin(2x)/x = 2·sin(2x)/(2x) ? 2·1) dan (1 + 1/x)? mendekati e ˜ 2,71828 secara lambat dari bawah. Cara ini hanya memberi dugaan; kepastian diperoleh dari limit atau bukti analitik. Hindari x terlalu kecil/besar (mis. 10?¹6) karena galat pembulatan bilangan mesin.


# 3. Turunan Fungsi

## 3.1 Uraian materi

Definisi turunan. Turunan f di x adalah f'(x) = lim_{h?0} [f(x+h) - f(x)]/h, bila limit tersebut ada. Notasi yang ekuivalen: f'(x), dy/dx, df/dx, Df(x). Nilai f'(a) adalah (1) kemiringan garis singgung kurva di x = a, dengan persamaan garis singgung y = f(a) + f'(a)(x - a); (2) laju perubahan sesaat f di x = a; (3) kecepatan sesaat bila f adalah posisi.


Aturan dasar (c, n konstanta; f, g terdiferensialkan):


Aturan | Rumus
Kelipatan konstanta | (cf)' = c f'
Jumlah/selisih | (f ± g)' = f' ± g'
Hasil kali | (fg)' = f'g + fg'
Hasil bagi | (f/g)' = (f'g - fg')/g²
Pangkat | d/dx (xn) = n xn?¹
Aturan rantai | d/dx f(g(x)) = f'(g(x))·g'(x)


Turunan fungsi umum: (sin x)' = cos x; (cos x)' = -sin x; (tan x)' = sec²x; (sec x)' = sec x tan x; (csc x)' = -csc x cot x; (cot x)' = -csc²x; (arcsin x)' = 1/v(1-x²); (arctan x)' = 1/(1+x²); (a?)' = a? ln a; (e?)' = e?; (ln x)' = 1/x; (log_a x)' = 1/(x ln a).


Turunan implisit. Untuk persamaan F(x, y) = 0 turunkan kedua ruas terhadap x, dengan setiap turunan suku y dikalikan y' (aturan rantai), lalu selesaikan untuk y'. Bentuk umum: dy/dx = -F_x/F_y.


Turunan tingkat tinggi. f" = (f')' dan f?n? = (f?n?¹?)'.


Titik kritis dan ekstrem. x = c titik kritis jika f'(c) = 0 atau f'(c) tidak ada. Teorema Fermat: ekstrem relatif hanya dapat terjadi di titik kritis. Uji turunan pertama: jika f' berganti dari + ke - di c maka c maksimum relatif; dari - ke + minimum relatif. Uji turunan kedua: f'(c) = 0 dan f"(c) &gt; 0 ? minimum relatif; f"(c) &lt; 0 ? maksimum relatif; f"(c) = 0 ? uji gagal. Jika f" &gt; 0 grafik cekung ke atas; jika f" &lt; 0 cekung ke bawah; titik belok adalah titik tempat kecekungan berubah.


Ekstrem mutlak pada [a, b] (Teorema Nilai Ekstrem, f kontinu): hitung f di semua titik kritis dalam (a, b) dan di a serta b; nilai terbesar adalah maksimum mutlak dan nilai terkecil adalah minimum mutlak.


Metode Newton. Tebakan akar f(x) = 0 diperbaiki dengan x_{n+1} = x_n - f(x_n)/f'(x_n). Untuk f(x) = x² - 2 diperoleh x_{n+1} = (x_n + 2/x_n)/2, yaitu iterasi akar kuadrat 2 yang muncul pada bab Barisan.


## 3.2 Turunan dengan definisi (limit) di EMT

Definisi turunan dapat langsung diberikan pada perintah limit. Berikut contoh pada notebook, disertai jawaban atas pertanyaan "Mengapa hasilnya seperti itu?".


## Turunan xn

\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n
 -1}$$Mengapa? Dengan teorema binomial, (x+h)n = xn + n xn?¹h + C(n,2) xn?²h² + … + hn. Kurangkan xn lalu bagi h: [(x+h)n - xn]/h = n xn?¹ + C(n,2) xn?²h + … + hn?¹. Saat h?0 semua suku yang memuat h hilang, tersisa n xn?¹.


## Turunan sin x

\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos 
 x$$Mengapa? Rumus jumlah sudut: sin(x+h) = sin x cos h + cos x sin h. Maka [sin(x+h) - sin x]/h = sin x·(cos h - 1)/h + cos x·(sin h)/h. Karena lim (cos h - 1)/h = 0 dan lim (sin h)/h = 1, hasilnya cos x.


## Turunan ln x

\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=
 \frac{1}{x}$$Mengapa? [ln(x+h) - ln x]/h = (1/h) ln(1 + h/x) = (1/x)·ln[(1 + h/x)^(x/h)]. Dengan u = h/x?0, (1 + u)^(1/u) ? e, sehingga hasilnya (1/x) ln e = 1/x. (Di EMT log adalah logaritma natural.)


## Turunan 1/x dan e?

\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1
 }{x^2}$$\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // GAGAL: Maxima menanyakan "Is x an integer?"


    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is x an integer?
    
    Use assume!
    Error in:
    $showev('limit((E^(x+h)-E^x)/h,h,0)) // GAGAL: Maxima menanyak ...
                                         ^

\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$\>$factor(E^(x+h)-E^x)


$$\left(e^{h}-1\right)\,e^{x}$$\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan e^x


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$Untuk 1/x: (1/(x+h) - 1/x)/h = -1/(x(x+h)) ? -1/x². Untuk e?, Maxima tidak langsung berhasil karena mengajukan pertanyaan tentang x (apakah x bilangan bulat). Triknya: faktorkan e^(x+h) - e? = e?(e? - 1) sehingga tersisa limit dasar (e? - 1)/h = 1, yaitu turunan e? di 0. Pelajaran: bila Maxima gagal, ubah bentuk aljabarnya atau berikan asumsi.


## Turunan x? dengan asumsi

\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit((f(x+h)-f(x))/h,h,0)) // tanpa asumsi: hasil infinity (salah)


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=
 {\it infinity}$$\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}
 \,\left(\log x+1\right)$$\>&forget(x\>0) // lupakan asumsi


    
                                   [x &gt; 0]
    

\>&facts()


    
                                      []
    

Mengapa? Misal y = x?. Maka ln y = x ln x, sehingga y'/y = ln x + 1 dan y' = x?(ln x + 1). Fungsi x? hanya terdefinisi (real) untuk x &gt; 0, maka tanpa asumsi x&gt;0 Maxima tidak dapat memutuskan dan memberi jawaban tak hingga yang keliru. Selalu hapus asumsi dengan &amp;forget agar perhitungan berikutnya tidak terpengaruh.


## Turunan arcsin, tan, dan sinh

\>$showev('limit((asin(x+h)-asin(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=
 \frac{1}{\sqrt{1-x^2}}$$\>$showev('limit((tan(x+h)-tan(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=
 \frac{1}{\cos ^2x}$$\>function f(x) &= sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/TugasApkom9&10Jihan25030630113-087.png](images/TugasApkom9&10Jihan25030630113-087.png)

Hasil terakhir sama dengan cosh x karena (e? + e??)/2 = cosh x; pada grafik kurva biru (sinh) dan merah (turunannya, cosh) menunjukkan bahwa kemiringan sinh selalu positif dan bernilai minimum 1 di x = 0.


## 3.3 Turunan numerik dan simbolik

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3
 \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3
 \right)=2430\,\cos 736\,\sin 736$$\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+
 7.0\right) , x=3.0\right)=1198.728637211748$$Perbedaan diff dan diffc. Keduanya menghitung turunan numerik f'(3), tetapi dengan metode berbeda. diff memakai hampiran selisih terhingga sehingga akurasinya terbatas: 1198,3295. diffc menghasilkan 1198,7286 yang cocok dengan nilai eksak 1198,728637211748 hingga semua digit yang ditampilkan, sehingga lebih akurat untuk fungsi yang berubah cepat seperti ini. Nilai eksak diperoleh dari turunan simbolik 30x4 cos(3x5+7) sin(3x5+7) di x = 3 (argumen dalam radian: 3·35 + 7 = 736).


## Mencari titik ekstrem

Contoh f(x) = 5cos 2x - 2x sin 2x. Turunannya f'(x) = -12 sin 2x - 4x cos 2x. Titik di mana f' = 0 dicari dengan solve.


\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x)


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2))


$$f\left(1\right)=5\,\cos 2-2\,\sin 2$$$$-3.899329036387075$$$$f\left(2\right)=5\,\cos 4-4\,\sin 4$$$$-0.2410081230863468$$\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada [1,2]


    1.35822987384

\>df(xp), f(xp)


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]):


![images/TugasApkom9&10Jihan25030630113-095.png](images/TugasApkom9&10Jihan25030630113-095.png)

Gambar: Gambar 3.1. Kiri: f(x) = x³-3x+1 dan f'(x) = 3x²-3. Kanan: f(x) = 5cos2x - 2x sin2x dan f'(x) (titik hitam: minimum di x ˜ 1,358)


Ciri-ciri gambar (untuk mencocokkan dengan hasil EMT):
- Panel kiri (biru dan merah): f(x) = x³ - 3x + 1 (biru) dan f'(x) = 3x² - 3 (merah) pada [-2,5; 2,5]. Dua titik hitam di (-1, 3) dan (1, -1) adalah titik ekstrem; di x = ±1 kurva merah memotong sumbu x.
- Panel kanan: f(x) = 5 cos 2x - 2x sin 2x (biru) dan f'(x) (merah) pada [0, 2p]; amplitudo osilasi membesar saat x bertambah. Titik hitam di (1,358; -5,675) adalah minimum f, tempat kurva merah memotong sumbu x dari negatif ke positif.
Perintah EMT yang menghasilkan gambar serupa:


\>plot2d(["x^3-3\*x+1","3\*x^2-3"],-2.5,2.5,color=[blue,red]); plot2d([-1,1],[3,-1],\>points,\>add):


![images/TugasApkom9&10Jihan25030630113-096.png](images/TugasApkom9&10Jihan25030630113-096.png)

\>plot2d(["5\*cos(2\*x)-2\*x\*sin(2\*x)","-12\*sin(2\*x)-4\*x\*cos(2\*x)"],0,2\*pi,color=[blue,red]):


![images/TugasApkom9&10Jihan25030630113-097.png](images/TugasApkom9&10Jihan25030630113-097.png)

Penjelasan: dari perhitungan terpisah f(1) ˜ -3,8993 dan f(2) ˜ -0,2410. Tampilan notebook hanya memperlihatkan nilai terakhir (-0,2410, yaitu f(2)) karena baris itu memuat beberapa keluaran. Fungsi f' berubah dari negatif ke positif di xp ˜ 1,3582 sehingga di sana f mencapai minimum relatif f ˜ -5,6753; uji turunan kedua mendukung: f"(x) = -28 cos 2x + 8x sin 2x ˜ 29,99 &gt; 0. Pada grafik, setiap "puncak/lembah" kurva biru bersesuaian dengan titik potong kurva merah dengan sumbu x.


## 3.4 Latihan

Soal 1. Tentukan turunan dengan definisi limit untuk lima fungsi, lalu gambar fungsi asli dan turunannya pada sumbu yang sama: f1 = x³, f2 = cos x, f3 = vx, f4 = 1/(x²+1), f5 = x e?.


\>$showev('limit(((x+h)^3-x^3)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-x^3}{h}}=3\,x^2$$\>$showev('limit((cos(x+h)-cos(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\cos \left(x+h\right)-\cos x}{h}}=-
 \sin x$$\>&assume(x\>0); $showev('limit((sqrt(x+h)-sqrt(x))/h,h,0)); &forget(x\>0)


    
                                   [x &gt; 0]
    

\>$showev('limit((1/((x+h)^2+1)-1/(x^2+1))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{\left(x+h\right)^2+1}-\frac{1
 }{x^2+1}}{h}}=-\frac{2\,x}{x^4+2\,x^2+1}$$\>$showev('limit(factor(((x+h)\*E^(x+h)-x\*E^x)/h),h,0))


$$e^{x}\,\left(\lim_{h\rightarrow 0}{\frac{e^{h}\,x-x+h\,e^{h}}{h}}
 \right)=\left(x+1\right)\,e^{x}$$\>plot2d(["x^3","3\*x^2"],-2,2,color=[blue,red]);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    plot2d(["x^3","3*x^2"],-2,2,color=[blue,red]);: ...
                                                  ^

\>plot2d(["cos(x)","-sin(x)"],-2\*pi,2\*pi,color=[blue,red]);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    ... "cos(x)","-sin(x)"],-2*pi,2*pi,color=[blue,red]);: ...
                                                         ^

\>plot2d(["sqrt(x)","1/(2\*sqrt(x))"],0.05,4,color=[blue,red]);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    ... rt(x)","1/(2*sqrt(x))"],0.05,4,color=[blue,red]);: ...
                                                         ^

\>plot2d(["1/(x^2+1)","-2\*x/(x^2+1)^2"],-3,3,color=[blue,red]);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    ... x^2+1)","-2*x/(x^2+1)^2"],-3,3,color=[blue,red]);: ...
                                                         ^

\>plot2d(["x\*E^x","(x+1)\*E^x"],-4,2,color=[blue,red]);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    ... t2d(["x*E^x","(x+1)*E^x"],-4,2,color=[blue,red]);: ...
                                                         ^

Fungsi | Turunan (hasil limit) | Langkah analitik
x³ | 3x² | (x+h)³ = x³ + 3x²h + 3xh² + h³ ? bagi h ? 3x² + 3xh + h² ? 3x².
cos x | -sin x | cos(x+h) = cos x cos h - sin x sin h ? cos x (cos h-1)/h - sin x (sin h)/h ? -sin x.
vx | 1/(2vx) | (v(x+h) - vx)/h = 1/(v(x+h)+vx) ? 1/(2vx), x &gt; 0.
1/(x²+1) | -2x/(x²+1)² | Gabungkan pecahan: -(2x+h)/(((x+h)²+1)(x²+1)) ? -2x/(x²+1)².
x e? | (x+1)e? | Faktorkan: e?[(x+h)e? - x]/h = e?[x(e?-1)/h + e?] ? e?(x+1).


Penjelasan grafik: untuk x³ kurva turunan 3x² bernilai nol hanya di x = 0 (titik datar) dan tak pernah negatif karena x³ selalu naik. Untuk cos x, turunan -sin x bernilai nol di titik puncak/lembah cos x. Untuk x e?, turunan (x+1)e? nol di x = -1, yaitu titik minimum x e? dengan nilai -1/e ˜ -0,368.


Soal 2. Cari titik kritis dan ekstrem f(x) = x³ - 3x + 1 (Gambar 3.1 kiri).


\>function f(x) &= x^3-3\*x+1


    
                                  3
                                 x  - 3 x + 1
    

\>function df(x) &= diff(f(x),x)


    
                                      2
                                   3 x  - 3
    

\>$solve(df(x)=0,x)


$$\left[ x=-1 , x=1 \right] $$\>f(-1), f(1)


    3
    -1

\>function d2f(x) &= diff(f(x),x,2); $d2f(x)


$$6\,x$$Penjelasan: f'(x) = 3x² - 3 = 0 ? x = -1 atau x = 1. Karena f"(x) = 6x, maka f"(-1) = -6 &lt; 0 sehingga x = -1 maksimum relatif dengan f(-1) = 3, dan f"(1) = 6 &gt; 0 sehingga x = 1 minimum relatif dengan f(1) = -1. Titik belok di x = 0 (f" berganti tanda).


## 3.5 Aplikasi turunan (contoh dari Cheat Sheet)

## Laju yang berkaitan (related rates)

Soal. Tangga 15 ft bersandar pada tembok. Ujung bawah mula-mula berjarak 10 ft dan didorong mendekati tembok dengan laju 1/4 ft/detik. Seberapa cepat ujung atas bergerak setelah 12 detik?


Penyelesaian: x² + y² = 15² ? 2xx' + 2yy' = 0. Setelah 12 detik, x = 10 - 12(1/4) = 7 dan y = v(15² - 7²) = v176; x' = -1/4. Maka y' = -x x'/y = 7(1/4)/v176 = 7/(4v176).


\>x0=10-12/4; y0=sqrt(15^2-x0^2); dx0=-1/4; dy0=-x0\*dx0/y0


    0.131911213253

\>7/(4\*sqrt(176)) // pengecekan


    0.131911213253

Jadi ujung atas tangga naik dengan laju ˜ 0,1319 ft/detik.


Soal. Dua orang berjarak 50 ft; salah satunya mulai berjalan ke utara sehingga sudut ? berubah dengan laju 0,01 rad/menit. Berapa laju jarak x saat ? = 0,5 rad? Dari sec ? = x/50 diperoleh sec ? tan ? ?' = x'/50.


\>50\*tan(0.5)/cos(0.5)\*0.01


    0.31125418483

Jadi x' ˜ 0,3113 ft/menit. EMT bekerja dalam radian sehingga tidak perlu mengubah mode kalkulator.


## Optimasi

Soal 1. Pagar 500 ft dipakai membatasi lahan persegi panjang dengan satu sisi berupa bangunan. Tentukan ukuran dengan luas maksimum.


\>function A(y) &= y\*(500-2\*y)


    
                                (500 - 2 y) y
    

\>$solve(diff(A(y),y)=0,y)


$$\left[ y=125 \right] $$\>y0=125; x0=500-2\*y0, A(y0)


    250
    31250

Penjelasan: dari kendala x + 2y = 500 diperoleh x = 500 - 2y dan A(y) = 500y - 2y². A'(y) = 500 - 4y = 0 ? y = 125, A" = -4 &lt; 0 (maksimum). Ukuran 250 × 125 ft dengan luas 31.250 ft².


Soal 2. Cari titik pada y = x² + 1 yang terdekat dengan (0, 2).


\>function f(y) &= y^2-3\*y+3 // kuadrat jarak setelah mensubstitusi x^2=y-1


    
                                  2
                                 y  - 3 y + 3
    

\>$solve(diff(f(y),y)=0,y)


$$\left[ y=\frac{3}{2} \right] $$\>y0=3/2; x0=sqrt(y0-1), sqrt(f(y0))


    0.707106781187
    0.866025403784

Penjelasan: jarak kuadrat d² = x² + (y - 2)² dengan x² = y - 1 menjadi f(y) = y² - 3y + 3. f'(y) = 2y - 3 = 0 ? y = 3/2, dan f" = 2 &gt; 0 (minimum). Maka x² = 1/2 dan titiknya (±1/v2, 3/2) dengan jarak minimum v3/2 ˜ 0,866.


## Metode Newton di EMT

\>iterate("(x+2/x)/2",2,5) // Newton untuk f(x)=x^2-2


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

\>sqrt(2)


    1.41421356237

Konvergensinya sangat cepat: jumlah digit benar kira-kira berlipat dua pada setiap langkah.


## 3.6 Pelengkap dari buku wxMaxima for Calculus I (Hannan): turunan dan aplikasinya

Bagian ini bersumber dari Bab 3 dan 4 buku wxMaxima for Calculus I (Z. Hannan), disesuaikan ke sintaks EMT.


## Dari garis sekan ke garis singgung

Kemiringan garis sekan melalui (a, f(a)) dan (a+h, f(a+h)) adalah [f(a+h) - f(a)]/h. Ketika h?0 garis sekan "berputar" menuju garis singgung, dan kemiringannya menuju f'(a).


**Soal.** Untuk f(x) = 9 - x² hitung kemiringan garis sekan pada [-2, -2+h] untuk h = 1; 0,5; 0,1; 0,01; 0,001, lalu tentukan kemiringan garis singgung di x = -2.


\>function f(x) := 9-x^2

\>h=[1,0.5,0.1,0.01,0.001]; (f(-2+h)-f(-2))/h


    [3,  3.5,  3.9,  3.99,  3.999]

\>$showev('limit((9-(-2+h)^2-5)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{4-\left(h-2\right)^2}{h}}=4$$\>plot2d("f(x)",-3,3); plot2d("5+4\*(x+2)",-3,0,\>add,color=red):


![images/TugasApkom9&10Jihan25030630113-107.png](images/TugasApkom9&10Jihan25030630113-107.png)

Penjelasan: secara aljabar kemiringan sekan = [9 - (h-2)² - 5]/h = 4 - h, jadi nilai-nilainya 3; 3,5; 3,9; 3,99; 3,999 dan limitnya 4 = f'(-2) = -2·(-2). Garis singgung di (-2, 5) adalah y = 5 + 4(x + 2).


**Soal.** Gunakan definisi turunan untuk menghitung f'(1) bila f(x) = tan x, lalu tentukan persamaan garis singgungnya di x = 1.


\>$showev('limit((tan(1+h)-tan(1))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\tan \left(h+1\right)-\tan 1}{h}}=
 \frac{1}{\cos ^21}$$\>tan(1), 1/cos(1)^2


    1.55740772465
    3.42551882081

\>plot2d("tan(x)",0.5,1.4); plot2d("tan(1)+1/cos(1)^2\*(x-1)",0.5,1.4,\>add,color=red):


![images/TugasApkom9&10Jihan25030630113-109.png](images/TugasApkom9&10Jihan25030630113-109.png)

Penjelasan: f'(x) = sec²x sehingga f'(1) = 1/cos²(1) ˜ 3,4255, dan garis singgungnya y = 1,5574 + 3,4255(x - 1). Pada grafik garis merah menyinggung kurva tan x di x = 1 dan berada di bawah kurva (tan x cekung ke atas pada (0, p/2)).


## Diferensiasi logaritmik

Bila fungsi memiliki pangkat yang memuat x, ambil logaritma kedua ruas lalu turunkan: y = g(x)^{h(x)} ? ln y = h(x) ln g(x) ? y'/y = (h ln g)' ? y' = y·(h ln g)'. Teknik ini sudah dipakai untuk x? pada Subbab 3.2.


**Soal.** Tentukan turunan y = x^{sin x} dengan diferensiasi logaritmik dan periksa dengan EMT.


\>$showev('diff(x^sin(x),x))


$$\frac{d}{d\,x}\,x^{\sin x}=x^{\sin x}\,\left(\frac{\sin x}{x}+\cos 
 x\,\log x\right)$$Penjelasan: dari ln y = sin x · ln x diperoleh y'/y = cos x ln x + sin x / x. Hasil Maxima x^(sin x - 1)(x ln x cos x + sin x) adalah bentuk yang sama setelah faktor x^(sin x) dikalikan masuk. Metode ini jauh lebih singkat daripada menurunkan eksponen–basis secara langsung.


## Diferensiasi implisit: garis singgung lingkaran satuan

**Soal.** Tentukan kemiringan garis singgung lingkaran x² + y² = 1 di titik sebarang dan persamaan garis singgung di titik (-1/2, -v3/2).


\>$-diff(x^2+y^2-1,x)/diff(x^2+y^2-1,y) // dy/dx = -Fx/Fy


$$-\frac{x}{y}$$\>m=-(-1/2)/(-sqrt(3)/2)


    -0.57735026919

\>plot2d("x^2+y^2-1",r=1.5,level=0,n=100); plot2d("m\*(x+1/2)-sqrt(3)/2",-1.5,0.5,\>add,color=red):


![images/TugasApkom9&10Jihan25030630113-112.png](images/TugasApkom9&10Jihan25030630113-112.png)

Penjelasan: menurunkan x² + y² = 1 terhadap x memberi 2x + 2y y' = 0, jadi y' = -x/y. Di titik (-1/2, -v3/2): y' = -(-1/2)/(-v3/2) = -1/v3 ˜ -0,5774. Garis singgungnya y = -0,5774(x + 1/2) - 0,8660. Tegak lurus jari-jari: kemiringan jari-jari ke titik itu adalah v3, dan hasil kalinya -1.


## Optimasi: persegi panjang terbesar di bawah kurva lonceng

**Soal.** Tentukan luas maksimum persegi panjang yang alasnya pada sumbu x dan dua titik sudut atasnya pada kurva y = e^{-x²}.


\>function A(x) &= 2\*x\*E^(-x^2)


    
                                          2
                                       - x
                                  2 x E
    

\>$solve(diff(A(x),x)=0,x)


$$\left[ x=-\frac{1}{\sqrt{2}} , x=\frac{1}{\sqrt{2}} \right] $$\>A(1/sqrt(2)), sqrt(2)/sqrt(E)


    0.857763884961
    0.857763884961

\>plot2d("A(x)",0,3):


![images/TugasApkom9&10Jihan25030630113-114.png](images/TugasApkom9&10Jihan25030630113-114.png)

Penjelasan: lebar persegi panjang 2x dan tingginya e^{-x²}. A'(x) = 2e^{-x²}(1 - 2x²) = 0 ? x = 1/v2 (nilai negatif dibuang). Luas maksimum v2/ve ˜ 0,8578. Untuk x sangat kecil persegi panjang tinggi tetapi sempit, untuk x besar lebar tetapi sangat pendek, sehingga ada maksimum di tengah.


## Metode Newton: akar x e? - 4 = 0

Iterasi Newton: x_{n+1} = x_n - f(x_n)/f'(x_n). Untuk f(x) = x e? - 4 diperoleh f'(x) = (x + 1)e?.


**Soal.** Hampiri akar f(x) = x e? - 4 dengan metode Newton mulai dari x0 = 1 sampai lima desimal, dan bandingkan dengan solve.


\>function g(x) &= x\*E^x-4


    
                                      x
                                   x E  - 4
    

\>$showev('diff(g(x),x))


$$\frac{d}{d\,x}\,\left(x\,e^{x}-4\right)=x\,e^{x}+e^{x}$$\>iterate("x-(x\*exp(x)-4)/((x+1)\*exp(x))",1,n=5)


    [1,  1.23576,  1.20297,  1.20217,  1.20217,  1.20217]

\>solve("x\*exp(x)-4",1)


    1.2021678732

Penjelasan: setelah satu langkah x1 ˜ 1,2358, lalu 1,2030, 1,20217, dan seterusnya. Galat berkurang dari ˜ 3,4·10?² menjadi ˜ 8,0·10?4 lalu ˜ 5·10?7: jumlah digit benar kira-kira berlipat dua pada tiap langkah (konvergensi kuadratik). Akar yang diperoleh ˜ 1,20217 sama dengan hasil solve.


# 4. Integral dan Aplikasinya

## 4.1 Uraian materi

Antiturunan dari f adalah fungsi F dengan F'(x) = f(x). Integral tak tentu ?f(x)dx = F(x) + c. Integral tentu didefinisikan sebagai limit jumlah Riemann: ??? f(x)dx = lim_{n?8} S f(x?*)?x, dengan ?x = (b - a)/n.


Teorema Dasar Kalkulus. Bagian I: jika f kontinu pada [a, b] dan g(x) = ??? f(t)dt maka g'(x) = f(x). Bagian II: ??? f(x)dx = F(b) - F(a) dengan F antiturunan f. Inilah dasar perhitungan integral tentu secara eksak.


Sifat-sifat: ?(f ± g) = ?f ± ?g; ?cf = c?f; ??? f = 0; ??? f = -??? f; ??? f = ??? f + ??? f; jika f = g pada [a, b] maka ?f = ?g.


Integral dasar: ?xndx = xn?¹/(n+1) + c (n ? -1); ?(1/x)dx = ln|x| + c; ?e?dx = e? + c; ?sin x dx = -cos x + c; ?cos x dx = sin x + c; ?sec²x dx = tan x + c; ?tan x dx = ln|sec x| + c; ?dx/(a²+x²) = (1/a) arctan(x/a) + c; ?dx/v(a²-x²) = arcsin(x/a) + c.


Teknik pengintegralan (Cheat Sheet):


* 
Substitusi u: u = g(x), du = g'(x)dx sehingga ?f(g(x))g'(x)dx = ?f(u)du; untuk integral tentu batas ikut diganti.

* 
Parsial: ?u dv = uv - ?v du. Pilih u yang menjadi sederhana bila diturunkan.

* 
Hasil kali fungsi trigonometri: untuk ?sinnx cos?x dx, jika n ganjil pisahkan satu sin dan ubah sisanya ke cos (sin² = 1 - cos²), lalu u = cos x; bila m ganjil lakukan sebaliknya; bila keduanya genap gunakan rumus sudut ganda.

* 
Substitusi trigonometri: v(a²-b²x²) ? x = (a/b) sin ?; v(a²+b²x²) ? x = (a/b) tan ?; v(b²x²-a²) ? x = (a/b) sec ?.

* 
Pecahan parsial: untuk P(x)/Q(x) dengan derajat P &lt; derajat Q, faktorkan Q dan uraikan menjadi jumlah pecahan sederhana (faktor linear ? A/(ax+b); faktor kuadrat ? (Ax+B)/(ax²+bx+c)).


Integral tak wajar. Integral dengan batas tak hingga atau integran yang tidak kontinu didefinisikan sebagai limit, mis. ??^8 f = lim_{t?8} ??? f. Integral konvergen jika limitnya berhingga. Fakta berguna: ?1^8 x^(-p) dx konvergen jika p &gt; 1 dan divergen jika p = 1.


Hampiran numerik (n sub-interval, ?x = (b-a)/n): aturan titik tengah, aturan trapesium, dan aturan Simpson (n genap), yang akurasinya meningkat berurutan. Jumlah Riemann pada notebook adalah bentuk paling sederhana dari ide yang sama.


## 4.2 Integral tak tentu dan tentu di EMT

Fungsi integrate pada Maxima menentukan antiturunan (simbolik), sedangkan pada EMT integrate("f(x)",a,b) menghitung integral tentu secara numerik.


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$\>$showev('integrate(sin(x),x,a,b))


$$\int_{a}^{b}{\sin x\;dx}=\cos a-\cos b$$\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{a}^{b}{x^{n}\;dx}=\frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$Penjelasan: ketika batasnya simbolik Maxima menanyakan asumsi (mis. apakah n = -1, atau n positif). Jawablah sesuai kasus; jika n = -1 hasilnya logaritma. Untuk sin x: -cos x dihitung di batas atas dan bawah: (-cos b) - (-cos a) = cos a - cos b; pada a = 0 dan b = p diperoleh 1 + 1 = 2, yaitu luas satu busur sinus.


## Substitusi u

\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7
 }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(
 2\,x+1\right)^{\frac{3}{2}}}{12}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-
 \frac{2}{105}$$\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{
 105}$$\>integrate("x^2\*sqrt(2\*x+1)",0,2)


    5.30492375595

Cara manual. Misal u = 2x + 1, maka x = (u-1)/2 dan dx = du/2. Integralnya menjadi (1/8)?(u^(5/2) - 2u^(3/2) + u^(1/2))du = u^(7/2)/28 - u^(5/2)/10 + u^(3/2)/12, sama dengan keluaran Maxima. Untuk batas 0 sampai 2, u berjalan dari 1 sampai 5 sehingga hasilnya 2·5^(5/2)/21 - 2/105 ˜ 5,3049.


## Integral lain dengan hasil eksak

\>$showev('integrate(x\*exp(-x),x,0,1))


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\sin a+\left(e^{\pi}+1
 \right)\,\cos a$$\>$factor(%)


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\left(\sin a-\cos a\right)$$Untuk ?x e?? dx gunakan parsial (u = x, dv = e??dx): -x e?? - e??, dihitung dari 0 sampai 1 ? 1 - 2/e. Untuk integral kedua substitusi u = vx (du = dx/(2vx)) mengubahnya menjadi 2?0^p sin(u+a)e? du, yang diselesaikan dengan parsial dua kali.


## Fungsi yang tidak memiliki antiturunan elementer

Beberapa fungsi, misalnya e^(-x²), x?, sin(x)/x, dan sin(x²), tidak memiliki antiturunan yang dapat ditulis dengan fungsi elementer. Maxima menyatakannya dengan fungsi khusus (mis. erf) atau mengembalikan integral apa adanya. Integral tentunya dihitung secara numerik.


\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
 \right)}{2}$$\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$Fungsi galat erf(x) = (2/vp)?0? e^(-t²)dt. Menariknya, untuk batas tak hingga hasilnya eksak (vp/2 ˜ 0,8862), sedangkan untuk batas berhingga hanya dapat dinyatakan dengan erf atau dihitung numerik.


## Jumlah Riemann

Integral ?0^p e^(-x²)dx dihampiri dengan jumlah luas persegi panjang (titik ujung kanan) selebar 0,1.


\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/TugasApkom9&10Jihan25030630113-131.png](images/TugasApkom9&10Jihan25030630113-131.png)

\>0.1\*sum(f(x+0.1)) // jumlah Riemann


    0.836219610253

\>integrate("f(x)",0,pi) // kuadratur EMT


    0.886219059173

\>dx=0.01; x=0:dx:pi-dx; dx\*sum(f(x+dx))


    0.881219234865

\>dx=0.001; x=0:dx:pi-dx; dx\*sum(f(x+dx))


    0.885719054393

Lebar ?x | Jumlah Riemann (ujung kanan) | Selisih dengan nilai ˜ 0,886219
0,5 | lihat Gambar 4.1 (kiri) | besar
0,1 | 0,836220 | 0,0500
0,01 | 0,881219 | 0,0050
0,001 | 0,885719 | 0,0005


Gambar: Gambar 4.1. Jumlah Riemann ujung kanan untuk e^(-x²) pada [0, p] dengan lebar 0,5 dan 0,1


Ciri-ciri gambar (untuk mencocokkan dengan hasil EMT):
- Dua panel untuk fungsi e^(-x²) pada [0, p]: kurva hitam menurun dari 1 mendekati 0.
- Panel kiri: lebar ?x = 0,5; panel kanan: ?x = 0,1. Setiap batang hijau memiliki tinggi sama dengan nilai fungsi di ujung kanan subinterval, sehingga seluruh batang berada di bawah kurva (hampiran bawah). Judul panel menampilkan jumlah Riemannnya; makin sempit batangnya makin dekat ke 0,8862.
Perintah EMT yang menghasilkan gambar serupa:


\>dx=0.5; x=0:dx:pi-dx; plot2d(x,exp(-(x+dx)^2),\>bar); plot2d("exp(-x^2)",0,pi,\>add):


![images/TugasApkom9&10Jihan25030630113-132.png](images/TugasApkom9&10Jihan25030630113-132.png)

\>dx=0.1; x=0:dx:pi-dx; plot2d(x,exp(-(x+dx)^2),\>bar); plot2d("exp(-x^2)",0,pi,\>add):


![images/TugasApkom9&10Jihan25030630113-133.png](images/TugasApkom9&10Jihan25030630113-133.png)

Penjelasan: karena e^(-x²) menurun, memakai tinggi di ujung kanan menghasilkan nilai yang terlalu kecil (hampiran bawah). Galatnya berbanding lurus dengan ?x: mengecilkan lebar sepuluh kali memperkecil galat sekitar sepuluh kali. Catatan: pada notebook asli rumus yang ditampilkan di atas hasil 0,8362 tertulis ?x? dx karena fungsi f didefinisikan ulang kemudian menjadi x?; perhitungannya sendiri adalah untuk e^(-x²).


Contoh lain: ?0¹ x? dx, yang tidak dapat diselesaikan Maxima (hasilnya hanya mengulang integralnya).


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>integrate("f(x)",0,1)


    0.783430510712

\>dx=0.01; x=0:dx:1-dx; dx\*sum(f(x+dx))


    0.783493587903

Jumlah Riemann dengan ?x = 0,01 (0,78349) sudah sangat dekat dengan nilai kuadratur (0,78343) sehingga hampiran cukup baik. Contoh ketiga:


\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1)


    0.542581176074

Maxima menyatakan integral ini dengan fungsi gamma tak lengkap, yang tidak berguna untuk bilangan; kuadratur numerik EMT memberi nilai 0,5426.


## 4.3 Luas daerah antara dua kurva

Jika f(x) = g(x) pada [a, b], luas daerah di antara kedua kurva adalah A = ??? [f(x) - g(x)]dx. Bila kurva berpotongan di antara a dan b, luas setiap bagian dihitung terpisah.


Contoh (notebook). Daerah yang dibatasi y = x³ - x dan y = -x².


\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add); ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add):


![images/TugasApkom9&10Jihan25030630113-134.png](images/TugasApkom9&10Jihan25030630113-134.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // titik potong


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

\>a &= solve((-x^2)-(x^3-x),x); $a


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} , x=0
  \right] $$\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2))


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3
 }{2}}}{24}$$\>$float(%)


$$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=
 0.07581917135421037$$Penjelasan: titik potong dari x³ - x = -x² ? x(x² + x - 1) = 0 ? x = 0 atau x = (-1 ± v5)/2. Pada (0, 0,618) kurva -x² berada di atas x³ - x (mis. di x = 0,3: -0,09 &gt; -0,273), sehingga integrannya (-x²) - (x³ - x). Hasil eksak (13 - 5v5)/24 ˜ 0,0758 cocok dengan hasil numerik. Perintah flipx(x) membalik urutan vektor agar poligon arsiran tertutup rapi; fillcolor dan style="|" mengatur pengisian.


Latihan. Hitung luas daerah yang dibatasi y = x² dan y = 2x (berpotongan di dua titik).


\>plot2d("x^2",-0.5,2.5); plot2d("2\*x",\>add);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    plot2d("x^2",-0.5,2.5); plot2d("2*x",&gt;add);: ...
                                               ^

\>x=linspace(0,2,200); plot2d(x|flipx(x),x^2|flipx(2\*x),\>filled,style="/",fillcolor=3,\>add):


![images/TugasApkom9&10Jihan25030630113-138.png](images/TugasApkom9&10Jihan25030630113-138.png)

\>a=solve("x^2-2\*x",0.1), b=solve("x^2-2\*x",1.9)


    0
    2

\>integrate("2\*x-x^2",a,b)


    1.33333333333

\>$showev('integrate(2\*x-x^2,x,0,2))


$$\int_{0}^{2}{2\,x-x^2\;dx}=\frac{4}{3}$$Penjelasan: x² = 2x ? x = 0 atau x = 2. Pada (0, 2) garis y = 2x di atas parabola, maka A = ?0²(2x - x²)dx = [x² - x³/3]0² = 4 - 8/3 = 4/3.


Gambar: Gambar 4.2. Kiri: daerah antara y = x² dan y = 2x (luas 4/3). Kanan: penampang y = vx yang diputar pada Subbab 4.4


Ciri-ciri gambar (untuk mencocokkan dengan hasil EMT):
- Panel kiri: parabola y = x² (biru) dan garis y = 2x (oranye) berpotongan di (0, 0) dan (2, 4); daerah di antara keduanya diarsir, garis berada di atas parabola; luas = 4/3.
- Panel kanan: penampang daerah 0 = x = 4 di antara y = vx dan y = -vx (diarsir, simetris terhadap sumbu x) dengan skala sumbu sama; bila diputar mengelilingi sumbu x terbentuk benda putar pada Gambar 4.3.
Perintah EMT yang menghasilkan gambar serupa:


\>plot2d("x^2",-0.5,2.5); plot2d("2\*x",\>add); ...  
\>   x=linspace(0,2,200); plot2d(x|flipx(x),x^2|flipx(2\*x),\>filled,style="/",fillcolor=3,\>add):


![images/TugasApkom9&10Jihan25030630113-140.png](images/TugasApkom9&10Jihan25030630113-140.png)

\>plot2d("sqrt(x)",0,4,square=1); plot2d("-sqrt(x)",\>add):


![images/TugasApkom9&10Jihan25030630113-141.png](images/TugasApkom9&10Jihan25030630113-141.png)

## 4.4 Volume benda putar

Jika kurva y = f(x) pada [a, b] diputar mengelilingi sumbu x, volumenya (metode cakram) adalah V = ??? p [f(x)]² dx. Untuk dua kurva memakai metode cincin: V = ? p(R² - r²)dx; metode kulit tabung: V = ? 2p (jari-jari)(tinggi) dx.


Contoh 1. y = vx, 0 = x = 4, diputar mengelilingi sumbu x: V = p?04 x dx = p·16/2 = 8p ˜ 25,13.


\>function f(x) := sqrt(x)

\>pi\*integrate("f(x)^2",0,4) // volume


    25.1327412287

\>8\*pi


    25.1327412287

\>$showev('integrate(pi\*x,x,0,4))


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$\>u=linspace(0,4,40)'; v=linspace(0,2\*pi,60); plot3d(u+0\*v,f(u)\*cos(v),f(u)\*sin(v)): // benda putar


![images/TugasApkom9&10Jihan25030630113-143.png](images/TugasApkom9&10Jihan25030630113-143.png)

Gambar: Gambar 4.3. Benda putar dari y = vx pada [0, 4] (V = 8p)


Ciri-ciri gambar (untuk mencocokkan dengan hasil EMT):
- Permukaan benda putar dari y = vx, 0 = x = 4, diputar mengelilingi sumbu x: berbentuk paraboloid (seperti terompet) yang meruncing di x = 0 dan jari-jari terbesar 2 di x = 4.
- Dilihat dari samping, penampang melintang berupa lingkaran berjari-jari vx; pada gambar warna berubah (plasma) mengikuti nilai x.
Perintah EMT yang menghasilkan gambar serupa:


\>function f(x) := sqrt(x)

\>u=linspace(0,4,40)'; v=linspace(0,2\*pi,60); plot3d(u+0\*v,f(u)\*cos(v),f(u)\*sin(v)):


![images/TugasApkom9&10Jihan25030630113-144.png](images/TugasApkom9&10Jihan25030630113-144.png)

Penjelasan: di setiap x, penampang berupa cakram berjari-jari f(x) = vx sehingga luasnya p x. Menjumlahkan cakram dari x = 0 sampai 4 menghasilkan 8p. Pada plot3d, tiga matriks (x, y, z) menggambar permukaan parametrik: u adalah vektor kolom (sumbu x) dan v vektor baris (sudut putar), sehingga perkalian elemen membentuk jaring permukaan. Bila baris ini menimbulkan galat pada versi EMT yang dipakai, sesuaikan sintaks plot3d dengan dokumentasi EMT.


Contoh 2. y = sin x, 0 = x = p: V = p?0^p sin²x dx = p·(p/2) = p²/2 ˜ 4,935.


\>pi\*integrate("sin(x)^2",0,pi)


    4.93480220054

\>pi^2/2


    4.93480220054

Kita memakai sin²x = (1 - cos 2x)/2 sehingga ?0^p sin²x dx = p/2.


## 4.5 Panjang kurva

Panjang kurva bergantung pada bentuk persamaannya, dengan ds sebagai elemen panjang:


Bentuk kurva | Elemen panjang ds | Panjang
y = f(x), a = x = b | v(1 + (f'(x))²) dx | S = ??? ds
x = f(y), c = y = d | v(1 + (f'(y))²) dy | S = ??? ds
x = x(t), y = y(t), t0 = t = t1 | v(x'(t)² + y'(t)²) dt | S = ? ds
r = r(?) | v(r² + (dr/d?)²) d? | S = ? ds


## Parabola y = x² pada [-1, 1]

\>plot2d("x^2",xmin=-1,xmax=1):


![images/TugasApkom9&10Jihan25030630113-145.png](images/TugasApkom9&10Jihan25030630113-145.png)

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5
 }}{2}$$\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$\>x=-1:0.2:1; y=x^2; i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Penjelasan: hampiran dengan jumlah panjang ruas garis (poligon) selalu sedikit lebih kecil daripada panjang kurva sebenarnya (2,9519 &lt; 2,9579). Dengan jarak titik 0,1, 0,05, 0,01 dan seterusnya hampiran semakin mendekati 2,9579.


## Fungsi panjangkurva untuk sebarang kurva parametrik

\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1) // cek: parabola


    2.95788571509

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi) // spiral Archimedes


    21.2562941482

Fungsi ini memanggil Maxima untuk menurunkan fx dan fy (@fx menyisipkan isi variabel), lalu romberg menghitung integralnya secara numerik. Untuk spiral Archimedes eksaknya (asinh(2p) + 2pv(4p²+1))/2 ˜ 21,2563, sama dengan hasil numerik.


## Kurva lain pada notebook

Kurva | Panjang | Catatan
r = 1 + (sin 3t)/2, 0 = t = 2p | 9,0749 | Maxima gagal menghitung eksak; dihitung numerik integrate("ds(x)",0,2*pi). ds = v(4cos 6t + 4 sin 3t + 9)/2.
Spiral logaritmik x = e^(at)cos t, y = e^(at)sin t, 0 = t = 2p | v(a²+1)(e^(2pa) - 1)/a | Untuk a = 0,1 hasilnya 8,78817. ds = v(a²+1) e^(at).
Parabola y = x², -1 = x = 1 | 2,95789 | Eksak (asinh 2 + 2v5)/2.
Folium x³ + y³ = 3xy (loop) | 4,91749 | Parameter y = l x memberi x = 3l/(l³+1); loop dihitung 2?0¹ ds karena simetris.
Spiral Archimedes x = t cos t, y = t sin t, 0 = t = 2p | 21,2563 | Eksak (asinh 2p + 2pv(4p²+1))/2.
Sikloid x = r(t - sin t), y = r(1 - cos t), satu busur | 8r (r = 1: 8) | ds = v(2 - 2cos t) dt = 2 sin(t/2) dt; panjang busur lebih besar dari keliling lingkaran 2pr.


Contoh langkah perhitungan (r = 1 + sin(3t)/2):


\>function r(t) &= 1+sin(3\*t)/2


    
                                 sin(3 t)
                                 -------- + 1
                                    2
    

\>function fx(t) &= r(t)\*cos(t); function fy(t) &= r(t)\*sin(t);

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2)))


    
                      sqrt(4 cos(6 t) + 4 sin(3 t) + 9)
                      ---------------------------------
                                      2
    

\>integrate("ds(x)",0,2\*pi)


    9.0749467823

Panjang spiral logaritmik: S = ?0^(2p) v(a²+1) e^(at) dt = v(a²+1)(e^(2pa) - 1)/a. Dengan a = 0,1: v1,01 ˜ 1,00499 dan (e^(0,6283) - 1)/0,1 ˜ 8,745 sehingga S ˜ 8,788. Pada sikloid, hasil eksak 8 diperoleh dari ?0^(2p) 2 sin(t/2) dt = [-4cos(t/2)]0^(2p) = 8.


Latihan. (a) Panjang y = x^(3/2) pada [0, 1]; (b) keliling kardioid r = 1 + cos ?.


\>$showev('integrate(sqrt(1+diff(x^(3/2),x)^2),x,0,1))


$$\int_{0}^{1}{\sqrt{\frac{9\,x}{4}+1}\;dx}=\frac{13^{\frac{3}{2}}}{
 27}-\frac{8}{27}$$\>panjangkurva("x","x^(3/2)",0,1)


    1.43970987337

\>function ds(t) &= sqrt((1+cos(t))^2+sin(t)^2)


    
                                2                  2
                        sqrt(sin (t) + (cos(t) + 1) )
    

\>integrate("ds(x)",0,2\*pi)


    8

(a) f'(x) = (3/2)vx sehingga 1 + (f')² = 1 + 9x/4 dan S = ?0¹ v(1 + 9x/4) dx = (8/27)[(13/4)^(3/2) - 1] = (13v13 - 8)/27 ˜ 1,4397. (b) Dengan r = 1 + cos ?, r² + r'² = 2 + 2cos ? = 4cos²(?/2), sehingga ds = 2|cos(?/2)|d? dan keliling kardioid = 8 (hasil numerik 8,0000).


## 4.6 Kurvatur (kelengkungan) kurva

Kurvatur ? adalah kebalikan jari-jari lingkaran oskulasi (lingkaran yang paling baik menghampiri kurva di suatu titik): ? = 1/R. Lingkaran berjari-jari r memiliki ? = 1/r di setiap titik. Secara umum, ?(s) = ??"(s)? dengan s panjang busur.


Representasi kurva | Rumus kurvatur
Parametrik x(t), y(t) | ? = (x'y" - x"y')/(x'² + y'²)^(3/2)
Fungsi y = f(x) | ? = f"/(1 + f'²)^(3/2)
Kutub r(?) | ? = (r² + 2r'² - r r")/(r² + r'²)^(3/2)
Implisit F(x,y) = 0 | ? = (F_y² F_xx - 2F_x F_y F_xy + F_x² F_yy)/(F_x² + F_y²)^(3/2)


(Catatan koreksi: pada notebook asli penyebut rumus kutub tertulis (r'² + r'²)^(3/2); yang benar adalah (r² + r'²)^(3/2).) Tanda ? pada rumus di atas adalah kurvatur bertanda; nilai kelengkungan sebenarnya adalah |?|.


Contoh: parabola y = ax² + bx + c.


\>function f(x) &= a\*x^2+b\*x+c


    
                                             2
              3             (- sqrt(5) - 1) x
            [x  + b x + c = ------------------ + b x + c, 
                                    2
                                      2
         3             (sqrt(5) - 1) x              3
        x  + b x + c = ---------------- + b x + c, x  + b x + c = b x + c]
                              2
    

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)


$$k\left(x\right)=\left[ \frac{6\,x}{\left(\left(3\,x^2+b\right)^2+1
 \right)^{\frac{3}{2}}}=\frac{-\sqrt{5}-1}{\left(\left(\left(-\sqrt{5
 }-1\right)\,x+b\right)^2+1\right)^{\frac{3}{2}}} , \frac{6\,x}{
 \left(\left(3\,x^2+b\right)^2+1\right)^{\frac{3}{2}}}=\frac{\sqrt{5}
 -1}{\left(\left(\left(\sqrt{5}-1\right)\,x+b\right)^2+1\right)^{
 \frac{3}{2}}} , \frac{6\,x}{\left(\left(3\,x^2+b\right)^2+1\right)^{
 \frac{3}{2}}}=0 \right] $$\>function f(x) &= x^2+x+1; function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2);

\>plot2d(["f(x)","k(x)"],-2,1,color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add):


![images/TugasApkom9&10Jihan25030630113-150.png](images/TugasApkom9&10Jihan25030630113-150.png)

\>plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/TugasApkom9&10Jihan25030630113-151.png](images/TugasApkom9&10Jihan25030630113-151.png)

Penjelasan: untuk a = b = c = 1, puncak parabola berada di (-1/2, 3/4) dan kurvatur di sana k(-1/2) = 2, sehingga jari-jari R = 1/2 dan pusat lingkaran oskulasi (-1/2, 3/4 + 1/2) = (-1/2, 5/4). Kurva merah (?) mencapai maksimum di puncak dan menurun ke 0 menjauhi puncak (parabola makin lurus); kurva hijau (R = 1/?) membesar tajam. Untuk fungsi implisit F = ax² + bx + c - y, hasilnya sama dengan rumus fungsi biasa; dicek dengan Fx, Fy, Fxx, Fxy, Fyy melalui diff.


Latihan: elips x²/a² + y²/b² = 1 (a = 2, b = 1) dalam empat representasi.


Representasi | Persamaan
Kartesius | y = bv(1 - x²/a²) (setengah atas)
Kutub | r(?) = ab/v(b²cos²? + a²sin²?)
Parametrik | x = a cos t, y = b sin t
Implisit | F(x,y) = x²/a² + y²/b² - 1 = 0


\>fx &= 2\*cos(t); fy &= sin(t); // a=2, b=1

\>k1 &= radcan((diff(fx,t)\*diff(fy,t,2)-diff(fx,t,2)\*diff(fy,t))/(diff(fx,t)^2+diff(fy,t)^2)^(3/2)); $k1 // parametrik


$$\frac{2\,\sin ^2t+2\,\cos ^2t}{\left(4\,\sin ^2t+\cos ^2t\right)^{
 \frac{3}{2}}}$$\>F &= x^2/4+y^2-1; Fx &= diff(F,x); Fy &= diff(F,y);

\>Fxx &= diff(F,x,2); Fyy &= diff(F,y,2); Fxy &= diff(diff(F,x),y);

\>k2 &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); // implisit

\>&float(subst(%pi/3,t,k1)) // nilai di t=pi/3


    
                              0.3413539669078334
    

\>&float(subst([x=1,y=sqrt(3)/2],k2)) // titik yang sama (1, sqrt(3)/2)


    
                              0.3413539669078334
    

Hasil kurvatur (dengan a = 2, b = 1) secara umum ?(t) = ab/(a² sin²t + b² cos²t)^(3/2) = 2/(3 sin²t + 1)^(3/2). Pada titik t = p/3 keempat representasi menghasilkan nilai mutlak yang sama:


Representasi | |?| di t = p/3 | Catatan
Parametrik | 0,341354 | ? positif (berlawanan arah jarum jam)
Kartesius y = f(x) | 0,341354 | bertanda negatif (grafik cekung ke bawah)
Kutub | 0,341354 | ? = arctan(v3/2)
Implisit | 0,341354 | tanda mengikuti arah normal


Di ujung sumbu panjang (t = 0, titik (2, 0)) ? = 2 sehingga R = 1/2; di ujung sumbu pendek (t = p/2, titik (0, 1)) ? = 1/4 sehingga R = 4. Artinya elips paling lengkung di ujung sumbu panjang dan paling datar di ujung sumbu pendek, seperti terlihat pada gambar.


Gambar: Gambar 4.4. Elips x²/4 + y² = 1 dengan dua lingkaran oskulasi: R = 1/2 di (2, 0) dan R = 4 di (0, 1)


Ciri-ciri gambar (untuk mencocokkan dengan hasil EMT):
- Elips biru x²/4 + y² = 1: memanjang di sumbu x (setengah sumbu 2) dan setengah sumbu y = 1.
- Lingkaran oskulasi merah kecil: jari-jari 1/2, pusat (1,5; 0), menyinggung elips dari dalam di ujung kanan (2, 0), tempat kurva paling melengkung (? = 2).
- Lingkaran oskulasi hijau besar: jari-jari 4, pusat (0, -3), menyinggung elips di ujung atas (0, 1), tempat kurva paling datar (? = 1/4). Skala sumbu sama sehingga lingkaran tampak bulat.
Perintah EMT yang menghasilkan gambar serupa:


\>plot2d("2\*cos(x)","sin(x)",xmin=0,xmax=2\*pi,square=1,a=-3,b=3,c=-3.2,d=1.6); ...  
\>   plot2d("1.5+0.5\*cos(x)","0.5\*sin(x)",xmin=0,xmax=2\*pi,\>add,color=red); ...  
\>   plot2d("4\*cos(x)","-3+4\*sin(x)",xmin=0,xmax=2\*pi,\>add,color=green):


![images/TugasApkom9&10Jihan25030630113-153.png](images/TugasApkom9&10Jihan25030630113-153.png)

Perintah untuk menggambar (kurva asli, kurva kurvatur, dan salah satu lingkaran oskulasi) mengikuti pola contoh parabola: plot2d("2cos(x)","sin(x)",xmin=0,xmax=2pi) untuk elips, plot2d("2/(3sin(x)^2+1)^(3/2)",0,2pi,&gt;add) untuk ?(t), dan lingkaran oskulasi plot2d("1.5+0.5cos(x)","0.5sin(x)",xmin=0,xmax=2pi,&gt;add) untuk titik (2, 0) (pusat (2 - R, 0) = (1,5, 0)).


## 4.7 Contoh tambahan teknik integrasi (dari Cheat Sheet)

Contoh berikut diambil dari ringkasan teknik pengintegralan. Hasil eksak diberikan, dilengkapi perintah EMT untuk memeriksanya.


\>$showev('integrate(tan(x)^3\*sec(x)^5,x)) // hasil Maxima bisa berbeda bentuk


$$\int {\sec ^5x\,\tan ^3x}{\;dx}=\frac{5-7\,\cos ^2x}{35\,\cos ^7x}$$\>$showev('integrate(16/(x^2\*sqrt(4-9\*x^2)),x))


$$16\,\int {\frac{1}{x^2\,\sqrt{4-9\,x^2}}}{\;dx}=-\frac{4\,\sqrt{4-9
 \,x^2}}{x}$$\>$showev('integrate((7\*x^2+13\*x)/((x-1)\*(x^2+4)),x))


$$\int {\frac{7\,x^2+13\,x}{\left(x-1\right)\,\left(x^2+4\right)}
 }{\;dx}=\frac{3\,\log \left(x^2+4\right)}{2}+8\,\arctan \left(\frac{
 x}{2}\right)+4\,\log \left(x-1\right)$$\>$partfrac((7\*x^2+13\*x)/((x-1)\*(x^2+4)),x)


$$\frac{3\,x+16}{x^2+4}+\frac{4}{x-1}$$\>$showev('integrate(sin(x)^5/cos(x)^3,x))


$$\int {\frac{\sin ^5x}{\cos ^3x}}{\;dx}=\log \left(\sin ^2x-1\right)
 -\frac{1}{2\,\sin ^2x-2}+\frac{\sin ^2x}{2}$$\>$showev('integrate(x\*exp(x),x))


$$\int {x\,e^{x}}{\;dx}=\left(x-1\right)\,e^{x}$$\>$showev('integrate(log(x),x,3,5))


$$\int_{3}^{5}{\log x\;dx}=5\,\log 5-3\,\log 3-2$$\>$showev('integrate(5\*x^2\*cos(x^3),x,-2,1))


$$5\,\int_{-2}^{1}{x^2\,\cos x^3\;dx}=5\,\left(\frac{\sin 8}{3}+
 \frac{\sin 1}{3}\right)$$Soal | Teknik | Hasil
? tan³x sec5x dx | Pisahkan tan x sec x; tan² = sec² - 1; u = sec x | sec7x/7 - sec5x/5 + c
? 16/(x²v(4-9x²)) dx | Substitusi trigonometri x = (2/3) sin ? | -4v(4-9x²)/x + c
? (7x²+13x)/((x-1)(x²+4)) dx | Pecahan parsial: 4/(x-1) + (3x+16)/(x²+4) | 4 ln|x-1| + (3/2) ln(x²+4) + 8 arctan(x/2) + c
? sin5x / cos³x dx | sin5 = (1-cos²)² sin; u = cos x | (1/2)sec²x + 2 ln|cos x| - (1/2)cos²x + c
? x e? dx | Parsial: u = x, dv = e? dx | (x - 1)e? + c
?35 ln x dx | Parsial: u = ln x, dv = dx | 5 ln 5 - 3 ln 3 - 2 ˜ 2,7514
??2¹ 5x² cos(x³) dx | Substitusi u = x³, batas -8 sampai 1 | (5/3)(sin 1 + sin 8) ˜ 3,0514


Penjelasan pecahan parsial: dari 7x² + 13x = A(x²+4) + (Bx+C)(x-1) diperoleh A + B = 7, C - B = 13, 4A - C = 0, sehingga A = 4, B = 3, C = 16. Karena itu integralnya 4 ln|x-1| + (3/2) ln(x²+4) + 8 arctan(x/2). Bentuk jawaban Maxima mungkin berbeda tetapi ekuivalen, misalnya (5 - 7cos²x)/(35 cos7x) sama dengan sec7x/7 - sec5x/5 untuk soal pertama; selisihnya hanya konstanta.


## 4.8 Pelengkap dari buku wxMaxima for Calculus I dan II (Hannan)

Bagian ini memuat teori dan contoh dari wxMaxima for Calculus I (Bab 5–6) dan wxMaxima for Calculus II (Bab 2–5), disesuaikan dengan sintaks EMT. Setiap soal dituliskan dalam format LaTeX dan hasilnya dijelaskan.


## 4.8.1 Jumlah Riemann kiri, kanan, dan titik tengah

Bagi [a, b] menjadi n bagian sama lebar ?x = (b - a)/n. Jumlah kiri L? = ?x S f(x??1), jumlah kanan R? = ?x S f(x?), jumlah tengah M? = ?x S f((x??1 + x?)/2). Untuk f naik, L? &lt; ?f &lt; R?; untuk f turun sebaliknya. Jumlah tengah biasanya jauh lebih akurat karena galat dari bagian kiri dan kanan setiap persegi panjang saling meniadakan (galatnya sebanding ?x², bukan ?x).


**Soal.** Hampiri luas di bawah f(x) = 6x - x² pada [0, 2] dengan n = 20 untuk jumlah kiri, kanan, dan tengah, lalu bandingkan dengan nilai eksak.


\>function f(x) := 6\*x-x^2

\>n=20; dx=2/n; x=0:dx:2-dx; // titik-titik ujung kiri

\>kiri=dx\*sum(f(x)), kanan=dx\*sum(f(x+dx)), tengah=dx\*sum(f(x+dx/2))


    8.93
    9.73
    9.335

\>integrate("f(x)",0,2), 12-8/3


    9.33333333333
    9.33333333333

\>plot2d(x,f(x),\>bar); plot2d("f(x)",0,2,\>add):


![images/TugasApkom9&10Jihan25030630113-162.png](images/TugasApkom9&10Jihan25030630113-162.png)

Metode | Hasil | Galat
Kiri L20 | 8,9300 | -0,4033
Kanan R20 | 9,7300 | +0,3967
Tengah M20 | 9,3350 | +0,0017
Eksak | 28/3 ˜ 9,3333 | 0


Penjelasan: f(x) = 6x - x² naik pada [0, 2] sehingga jumlah kiri terlalu kecil dan kanan terlalu besar. Jumlah tengah hanya meleset 0,0017, yaitu sekitar 230 kali lebih akurat. Nilai eksak ?0²(6x - x²)dx = [3x² - x³/3]0² = 12 - 8/3 = 28/3.


## 4.8.2 Teorema Dasar Kalkulus dan fungsi luas

Fungsi luas A(x) = ??? f(t)dt. Teorema Dasar Bagian I menyatakan A'(x) = f(x), sehingga luas pada [p, q] dapat dihitung sebagai A(q) - A(p). Titik awal a tidak penting karena hanya mengubah A oleh suatu konstanta. Nilai rata-rata f pada [a, b] adalah f_rata = (1/(b - a)) ??? f(x)dx.


**Soal.** Hitung luas di bawah y = e? pada [3; 3,05] dengan (a) persegi panjang bertinggi f(3) dan (b) selisih fungsi luas. Berapa galat hampiran (a)?


\>f(3)\*0.05 // (a) persegi panjang, f(x)=exp(x)


    0.45

\>exp(3)\*0.05, exp(3.05)-exp(3) // (b) selisih fungsi luas


    1.00427684616
    1.02980749935

\>$showev('integrate(exp(t),t,3,3.05))


$$\int_{3}^{3.05}{e^{t}\;dt}=\frac{217232573}{10287901}-e^3$$\>$showev('diff(integrate(exp(-t^2),t,0,x),x)) // TDK bagian I


    Answering "Is x positive, negative or zero?" with "positive"

$$\frac{d}{d\,x}\,\left(\frac{\sqrt{\pi}\,\mathrm{erf}\left(x\right)
 }{2}\right)=e^ {- x^2 }$$Penjelasan: hampiran persegi panjang 1,00428 lebih kecil daripada nilai eksak 1,02981 (galat 0,0255 atau sekitar 2,5%) karena e? naik sehingga tinggi f(3) terlalu rendah untuk seluruh irisan. Perintah terakhir memperlihatkan TDK bagian I: menurunkan integral dengan batas atas x mengembalikan integrannya, e^(-x²), padahal integral itu sendiri tidak dapat ditulis dengan fungsi elementer.


**Soal.** Hitung nilai rata-rata f(x) = sin x pada [0, p] dan f(x) = x² pada [0, 3].


\>integrate("sin(x)",0,pi)/pi, 2/pi


    0.636619772368
    0.636619772368

\>integrate("x^2",0,3)/3


    3

Penjelasan: ?0^p sin x dx = 2 sehingga rata-ratanya 2/p ˜ 0,6366 (tinggi persegi panjang yang luasnya sama dengan luas satu busur sinus). Untuk x²: ?0³ x² dx = 9 sehingga rata-ratanya 9/3 = 3.


## 4.8.3 Integral numerik: titik tengah, trapesium, Simpson, Monte Carlo

Untuk integrand tanpa antiturunan elementer kita memakai hampiran numerik dengan n sub-interval (?x = (b - a)/n): titik tengah M = ?x S f(titik tengah); trapesium T = ?x[½f(x0) + f(x1) + … + f(x??1) + ½f(x?)]; Simpson (n genap) S = (?x/3)[f(x0) + 4f(x1) + 2f(x2) + … + 4f(x??1) + f(x?)]. Simpson memakai parabola penghampir sehingga paling akurat. Monte Carlo: ??? f ˜ (b - a)·rata-rata f(??) dengan ?? acak seragam pada [a, b]; galatnya menurun hanya seperti 1/vN.


**Soal.** Hampiri ?0^p e^{sin x} dx dengan titik tengah, trapesium, Simpson (n = 20) dan Monte Carlo (N = 1000).


\>function f(x) := exp(sin(x))

\>n=20; dx=pi/n; x=0:dx:pi; // n+1 titik

\>tengah=dx\*sum(f(x[1:n]+dx/2))


    6.21081419556

\>trap=dx\*(sum(f(x))-(f(0)+f(pi))/2)


    6.20464570853

\>simp=dx/3\*(f(0)+f(pi)+4\*sum(f(x[2:2:n]))+2\*sum(f(x[3:2:n-1])))


    6.20875787388

\>integrate("f(x)",0,pi) // pembanding: kuadratur EMT


    6.20875803571

\>N=1000; xr=random(N)\*pi; pi\*sum(f(xr))/N // Monte Carlo (berubah tiap dijalankan)


    6.31173986834

Metode | Hasil (n = 20) | Galat
Titik tengah | 6,210814 | +2,1·10?³
Trapesium | 6,204646 | -4,1·10?³
Simpson | 6,208758 | ˜ 2·10?7
Monte Carlo (N = 1000) | ˜ 6,2 ± 0,1 | acak


Penjelasan: titik tengah dan trapesium memiliki galat berlawanan tanda (e^{sin x} cekung ke bawah di sekitar puncaknya sehingga trapesium kurang dan titik tengah lebih); rata-rata terbobot (2M + T)/3 persis rumus Simpson. Simpson menghasilkan 6,2087579 yang cocok dengan nilai kuadratur 6,2087580 hingga enam digit. Maxima tidak dapat memberi hasil elementer untuk integral ini (nilai eksaknya p(I0(1) + L0(1)) dengan fungsi Bessel dan Struve), sehingga metode numerik diperlukan. Monte Carlo sederhana namun lambat: untuk menambah satu digit akurasi diperlukan 100 kali lebih banyak titik.


## 4.8.4 Volume benda putar: cincin (washer) dan kulit tabung (shell)

Cincin: jika daerah di antara y = g(x) (bawah) dan y = f(x) (atas) diputar mengelilingi sumbu x, V = p?(f² - g²)dx. Kulit tabung: jika daerah di bawah y = f(x) pada [a, b] (a = 0) diputar mengelilingi sumbu y, V = 2p??? x f(x) dx.


**Soal.** Hitung volume benda putar yang terbentuk bila daerah di antara y = 0,3x dan y = sin x diputar mengelilingi sumbu x.


\>xs=solve("sin(x)-0.3\*x",2) // titik potong kedua kurva


    2.35644114986

\>pi\*integrate("sin(x)^2-(0.3\*x)^2",0,xs)


    3.25366614151

\>plot2d(["sin(x)","0.3\*x"],0,3,color=[blue,red]); plot2d([xs,xs],[0,sin(xs)],\>add):


![images/TugasApkom9&10Jihan25030630113-165.png](images/TugasApkom9&10Jihan25030630113-165.png)

Penjelasan: sin x = 0,3x pada [0, x] dengan x ˜ 2,3564, sehingga di setiap x terbentuk cincin berjari-jari luar sin x dan jari-jari dalam 0,3x. Volumenya ˜ 3,2537 satuan kubik.


**Soal.** Daerah di bawah y = cosh x pada [0, 2] diputar mengelilingi sumbu y. Hitung volumenya dengan kulit tabung.


\>$showev('integrate(x\*cosh(x),x))


$$\int {x\,\cosh x}{\;dx}=\frac{x^2\,\cosh x}{2}-\frac{\left(x^2-2\,x
 +2\right)\,e^{x}-\left(-x^2-2\,x-2\right)\,e^ {- x }}{4}$$\>2\*pi\*integrate("x\*cosh(x)",0,2)


    28.2210846698

\>2\*pi\*(2\*sinh(2)-cosh(2)+1)


    28.2210846698

Penjelasan: setiap kulit setinggi cosh x, berjari-jari x dan tebal dx, bervolume 2px cosh x dx. Integral dikerjakan dengan integral parsial (u = x, dv = cosh x dx). Hasil eksak 2p(2 sinh 2 - cosh 2 + 1) ˜ 28,22.


## 4.8.5 Panjang busur dan luas permukaan putar

Panjang kurva y = f(x) pada [a, b] adalah L = ?v(1 + f'(x)²)dx; luas permukaan hasil rotasi terhadap sumbu x adalah S = 2p? f(x)v(1 + f'(x)²)dx. Panjang busur juga dapat dipandang sebagai limit panjang poligon dengan n ruas garis.


**Soal.** Hitung panjang kurva y = e?/3 pada [1, 5]. Lalu hampiri p dengan panjang poligon n = 1000 ruas pada setengah lingkaran satuan dan hitung galat persennya.


\>panjangkurva("x","exp(x)/3",1,5)


    49.0642919348

\>x=linspace(-1,1,1001); y=sqrt(1-x^2); L=sum(sqrt(differences(x)^2+differences(y)^2))


    3.14156639561

\>(pi-L)/pi\*100 // galat persen


    0.00083581729985

Penjelasan: panjang kurva e?/3 pada [1, 5] ˜ 49,0643 (Maxima tidak memberi bentuk elementer). Poligon 1000 ruas pada setengah lingkaran memberi 3,141566 yang meleset hanya 0,0008% dari p. Perhatikan bahwa poligon selalu lebih pendek daripada busurnya.


**Soal.** Hitung luas permukaan yang terbentuk bila y = cosh x, -2 = x = 2, diputar mengelilingi sumbu x.


\>2\*pi\*integrate("cosh(x)\*sqrt(1+sinh(x)^2)",-2,2)


    98.3001739979

\>2\*pi\*(2+sinh(4)/2) // eksak


    98.3001739979

Penjelasan: 1 + sinh²x = cosh²x sehingga akarnya cosh x dan integrannya cosh²x = (1 + cosh 2x)/2. Maka S = 2p[x/2 + sinh(2x)/4]?2² = 2p(2 + sinh 4/2) ˜ 98,30.


## 4.8.6 Persamaan diferensial: pemisahan variabel dan metode Euler

Persamaan diferensial biasa (PDB) memuat fungsi y(x) dan turunannya. Solusi umum memuat konstanta sembarang; masalah nilai awal menentukan konstanta lewat syarat y(x0) = y0. Pada PDB terpisahkan y' = g(x)h(y), tulis dy/h(y) = g(x)dx lalu integralkan. Metode Euler: bagi interval menjadi n bagian lebar h, lalu y_{k+1} = y_k + h·f(x_k, y_k) (mengikuti garis singgung di setiap langkah).


**Soal.** Selesaikan y' = 2y dengan y(1) = 3, lalu hampiri y(2) dengan metode Euler untuk n = 2, 5, 10, 100, 1000 dan bandingkan dengan nilai eksak.


\>$ode2('diff(y,x)=2\*y,y,x) // solusi umum


$$y={\it \%c}\,e^{2\,x}$$\>$ic1(%,x=1,y=3) // syarat awal y(1)=3


$$y=3\,e^{2\,x-2}$$\>n=[2,5,10,100,1000]; 3\*(1+2/n)^n // hasil Euler (bentuk tertutup)


    [12,  16.1347,  18.5752,  21.7339,  22.1229]

\>h=1/10; iterate("x+h\*2\*x",3,n=10) // iterasi Euler langkah demi langkah, n=10


    [3,  3.6,  4.32,  5.184,  6.2208,  7.46496,  8.95795,  10.7495,
    12.8995,  15.4793,  18.5752]

\>3\*exp(2) // nilai eksak y(2)


    22.1671682968

n | h | Euler y(2) | Galat
2 | 0,5 | 12,0000 | -10,17
5 | 0,2 | 16,1347 | -6,03
10 | 0,1 | 18,5752 | -3,59
100 | 0,01 | 21,7339 | -0,433
1000 | 0,001 | 22,1229 | -0,044


Penjelasan: dengan memisahkan variabel dy/y = 2dx diperoleh ln|y| = 2x + c, yaitu y = Ce^{2x}; syarat y(1) = 3 memberi C = 3e?², sehingga y = 3e^{2(x-1)} dan y(2) = 3e² ˜ 22,1672. Pada Euler tiap langkah mengalikan y dengan (1 + 2h), jadi y(2) ˜ 3(1 + 2/n)n, yang menuju 3e² bila n ? 8. Galat berbanding lurus dengan h: memperkecil h sepuluh kali memperkecil galat sekitar sepuluh kali. Sintaks ode2 dan ic1 mengikuti Maxima; jika EMT menolak pemakaian %, tulis ulang hasil ode2 pada ic1 secara eksplisit.


## 4.8.7 Kurva parametrik dan kurva kutub

Untuk kurva parametrik x(t), y(t): kemiringan dy/dx = y'(t)/x'(t) (x'(t) ? 0); panjang busur L = ?v(x'² + y'²)dt. Untuk kurva kutub r(?): luas daerah A = ½? r(?)² d?.


**Soal.** Untuk x(t) = t sin t dan y(t) = t - 3 tentukan kemiringan garis singgung di t = 2,5 dan persamaannya.


\>dydx &= diff(t-3,t)/diff(t\*sin(t),t); $dydx


$$\frac{1}{\sin t+t\,\cos t}$$\>m=1/(sin(2.5)+2.5\*cos(2.5)), x0=2.5\*sin(2.5), y0=2.5-3


    -0.712054494192
    1.49618036026
    -0.5

\>plot2d("x\*sin(x)","x-3",xmin=0,xmax=2\*pi); plot2d("y0+m\*(x-x0)",-1,5,\>add,color=red):


![images/TugasApkom9&10Jihan25030630113-170.png](images/TugasApkom9&10Jihan25030630113-170.png)

Penjelasan: x'(t) = sin t + t cos t dan y'(t) = 1. Di t = 2,5 titiknya (1,4962; -0,5) dan kemiringannya -0,7121, sehingga garis singgungnya y = -0,5 - 0,7121(x - 1,4962). (Pada baris plot terakhir x adalah variabel pada ekspresi garis singgung; titik dan kemiringan dibaca dari variabel x0, y0, m.)


**Soal.** Hitung keliling elips x = 3 cos t, y = 1,5 sin t dan luas daerah di dalam kardioid r = 1 + cos ?.


\>panjangkurva("3\*cos(x)","1.5\*sin(x)",0,2\*pi)


    14.5326723308

\>0.5\*integrate("(1+cos(x))^2",0,2\*pi), 3\*pi/2


    4.71238898038
    4.71238898038

Penjelasan: keliling elips tidak berbentuk elementer (integral eliptik), sehingga dihitung numerik: ˜ 14,5327 (lebih kecil dari 2p·3 = 18,85 dan lebih besar dari 2p·1,5 = 9,42). Untuk kardioid, ½?(1 + 2cos ? + cos²?)d? = ½(2p + 0 + p) = 3p/2 ˜ 4,7124.


# 5. Barisan dan Deret

## 5.1 Uraian materi

Barisan adalah daftar bilangan a1, a2, a3, … (fungsi dari bilangan asli). Barisan konvergen ke L jika lim_{n?8} a? = L; jika tidak, barisan divergen. Barisan monoton dan terbatas selalu konvergen. Contoh: a? = (1 + 1/n)n konvergen ke e.


Deret adalah jumlah suku-suku barisan, S a?. Jumlah parsial S? = a1 + … + a?; deret konvergen ke S jika S? ? S. Deret yang penting:


* 
Deret geometri S a r? (k = 0 sampai 8) = a/(1 - r) bila |r| &lt; 1, divergen bila |r| = 1.

* 
Deret-p S 1/k? konvergen jika p &gt; 1 dan divergen jika p = 1 (p = 1: deret harmonik, divergen). Khusus S 1/k² = p²/6.

* 
Deret teleskopik: S [b? - b??1] = b1 - lim b?; mis. 1/(k² - k) = 1/(k-1) - 1/k.

* 
Deret berganti tanda S(-1)^(k-1)/k = ln 2 konvergen (uji deret berganti tanda).

* 
Uji kekonvergenan: uji suku ke-n (jika a? ? 0 maka divergen), uji rasio, uji perbandingan, uji integral.


Deret Taylor f yang terdiferensialkan tak hingga kali di sekitar x = a: f(x) = S f???(a)(x - a)?/k!. Contoh di sekitar 0: e? = S x?/k!, sin x = x - x³/3! + x5/5! - …, cos x = 1 - x²/2! + x4/4! - …, ln(1+x) = x - x²/2 + x³/3 - … (|x| &lt; 1).


## 5.2 Barisan dan iterasi di EMT

Barisan dapat dibuat dengan operator :, perintah sequence, iterate/niterate, makelist (simbolik), fungsi atas vektor, atau fungsi rekursif. Fungsi terkait: sum (jumlah semua suku), cumsum (jumlah kumulatif) dan differences (selisih suku berurutan).


\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30 // beda 2


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

## Iterasi x(k+1) = g(x(k))

\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

Ini barisan geometri x? = 1000·1,05?: setelah 10 periode 1000·1,05¹° ˜ 1628,89. Tanda ' pada akhir perintah mentranspos hasil menjadi kolom.


Tabungan dan biaya administrasi. Bunga 0,5% per bulan dipotong pajak 20% (efektif 0,4% per bulan) dan biaya administrasi 10.000 per bulan: x_{k+1} = (1 + 0,8r) x_k - a.


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


![images/TugasApkom9&10Jihan25030630113-171.png](images/TugasApkom9&10Jihan25030630113-171.png)

\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10]


$$\left[  \right] $$$$\left[  \right] $$\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Penjelasan: titik tetap iterasi adalah x* dengan 0,8r x* = a, yaitu x* = a/(0,8r) = 10/0,004 = 2500 (dalam ribuan rupiah, jadi Rp 2,5 juta). Jika saldo awal tepat 2500 saldo tidak berubah; di bawahnya saldo menyusut terus walaupun tidak ada penarikan, dan di atasnya saldo bertambah. Dengan saldo awal 1 juta dan 130 bulan saldo habis (grafik menurun hingga nol).


## Barisan rekursif: `sequence`

\>sequence("x[n-1]+x[n-2]",[1,1],15) // Fibonacci


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)


$$\frac{\sqrt{5}+1}{2}=1.618033988749895$$\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/TugasApkom9&10Jihan25030630113-175.png](images/TugasApkom9&10Jihan25030630113-175.png)

\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

Barisan Fibonacci F? = F??1 + F??2 memenuhi F?^(1/n) ? f = (1+v5)/2 ˜ 1,618 (rasio emas); grafiknya naik cepat lalu mendatar di sekitar 1,618. Pada sequence("sum(x)",1,10) setiap suku adalah jumlah semua suku sebelumnya sehingga barisan 1, 1, 2, 4, 8, … dengan a? = 2n?² (n = 2). Iterasi matriks x? = A·x??1 = An?¹x1 dapat dihitung lebih cepat dengan matrixpower karena hanya butuh sekitar log2n perkalian matriks. Perhatikan bahwa komponen hasilnya adalah bilangan Fibonacci berindeks ganjil.


## Spiral Theodorus

\>function g(n) := 1+I/sqrt(n)

\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    ... =sequence("g(n-1)*x[n-1]",1,17); plot2d(x,r=3.5);: ...
                                                         ^

\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:


![images/TugasApkom9&10Jihan25030630113-176.png](images/TugasApkom9&10Jihan25030630113-176.png)

\>function gstep (v) ...


      w=[-v[2];v[1]];
      return v+w/norm(w);
    endfunction
</pre>
\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


![images/TugasApkom9&10Jihan25030630113-177.png](images/TugasApkom9&10Jihan25030630113-177.png)

Rumus rekursif x? = (1 + i/v(n-1)) x??1, x1 = 1 menghasilkan bilangan kompleks yang membentuk rangkaian segitiga siku-siku dengan sisi miring v1, v2, v3, …, v17. Setiap langkah menambah satu sisi tegak lurus (panjang 1) pada vektor sebelumnya; versi gstep melakukan hal yang sama dengan vektor kolom di bidang: vektor tegak lurus w dinormalkan sehingga panjang 1.


## 5.3 Kekonvergenan iterasi

\>iterate("cos(x)",1)


    0.739085133216

\>hasil := iterate("cos(x)",~1,2~)


    ~0.739085133211,0.7390851332133~

\>function f(x) := (x+2/x)/2

\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]

\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

Penjelasan: iterasi x??1 = cos x? konvergen ke satu-satunya penyelesaian x = cos x (˜ 0,7391) karena |cos'(x)| = |sin x| &lt; 1 di sekitar titik tetap (sifat kontraksi). Iterasi (x + 2/x)/2 adalah metode Newton untuk v2 dan konvergen cepat. Iterasi x??1 = vx? konvergen ke 1 tetapi lambat, karena turunan vx di 1 adalah 1/2 sehingga galat hanya berkurang setengahnya tiap langkah; percepatan Steffensen mempercepatnya. Pasangan (a?, b?) rata-rata aritmetika dan geometri selalu konvergen ke satu nilai bersama (rata-rata aritmetika–geometri). Iterasi pada interval (~1,2~) memberi interval yang terjamin memuat akar.


## Loop langsung dan iterasi di dalam fungsi

\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

\>function map hiter(f$,x0) ...


      x=x0; maxiter=0;
      repeat xnew=f$(x); maxiter=maxiter+1; until xnew~=x; x=xnew; end;
      return maxiter;
    endfunction
</pre>
\>hiter("(x+2/x)/2",2)


    5

\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); plot2d(x,hasil):


![images/TugasApkom9&10Jihan25030630113-178.png](images/TugasApkom9&10Jihan25030630113-178.png)

Operator ~= berarti "sama hingga ketelitian mesin" sehingga until x^2~=2 menghentikan iterasi saat sudah konvergen. Fungsi hiter menghitung banyaknya iterasi sampai konvergen: dari tebakan awal 2 diperlukan 5 iterasi. Grafiknya berbentuk tangga, dan jumlah iterasi naik pada nilai awal 1,5; 2; 3,4; dan 6,6.


## Metode Newton pada bidang kompleks

\>p &= x^3-1; newton &= x-p/diff(p,x); $newton


$$x-\frac{x^3-1}{3\,x^2}$$\>function iterasi(f$,x,n=10) ...


      loop 1 to n; x=f$(x); end;
      return x;
    endfunction
</pre>
\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'; W=iterasi(newton,Z);

\>z=&solve(p)()


    [ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]

\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); plot2d(none,-r,r,-r,r); plotrgb(C):


![images/TugasApkom9&10Jihan25030630113-180.png](images/TugasApkom9&10Jihan25030630113-180.png)

Iterasi Newton x??1 = x - (x³ - 1)/(3x²) dimulai dari setiap titik pada kisi bilangan kompleks. Warna menunjukkan ke akar mana (dari tiga akar: 1, -0,5 ± 0,866i) iterasi menuju. Batas antarwarna berupa fraktal, sehingga titik awal yang berdekatan dapat menuju akar berbeda.


## 5.4 Deret: jumlah parsial dan jumlah tak hingga

Perintah sum menghitung jumlah deret secara numerik maupun simbolik. Untuk hasil eksak gunakan ev(sum(...),simpsum=true).


\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true))


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(n+1\right)}{2}$$\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true)


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1)


$$\left[ \sum_{k=0}^{\infty }{x^{k+1}}=\frac{\left(-\sqrt{5}-1\right)
 \,\sum_{k=0}^{\infty }{x^{k}}}{2} , \sum_{k=0}^{\infty }{x^{k+1}}=
 \frac{\left(\sqrt{5}-1\right)\,\sum_{k=0}^{\infty }{x^{k}}}{2} , 
 \sum_{k=0}^{\infty }{x^{k+1}}=0 \right] =\left[ \frac{x}{1-x}=\frac{
 -\sqrt{5}-1}{2\,\left(1-x\right)} , \frac{x}{1-x}=\frac{\sqrt{5}-1}{
 2\,\left(1-x\right)} , \frac{x}{1-x}=0 \right] $$    
                                [mabs(x) &lt; 1]
    

\>function d(n) &= sum(1/(k^2-k),k,2,n); $d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{k^2-k}}=\frac{9}{10}$$\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{k^2-k}}=\frac{99}{100}$$Penjelasan: jumlah deret teleskopik 1/(k²-k) = 1/(k-1) - 1/k dari k = 2 sampai n adalah 1 - 1/n sehingga 9/10 untuk n = 10 dan 99/100 untuk n = 100; limitnya 1. S 1/k² = p²/6 adalah masalah Basel.


## Deret yang gagal dihitung Maxima dan cara mengatasinya

Beberapa deret konvergen tidak dapat dijumlahkan secara simbolik oleh simpsum (hasilnya hanya mengulang deretnya): S 1/(3? + k), S(-1)^(k-1)/k, S(-1)?/(2k-1), S 1/n!, dan S x?/k!. Nilai sebenarnya: S(-1)^(k-1)/k = ln 2, S 1/n! = e, S x?/k! = e?, S_{k=1}(-1)?/(2k-1) = -p/4 (deret Leibniz). Solusi praktis: hitung jumlah parsial secara numerik.


\>sum(1/cumprod([1,1:15])) // jumlah parsial 1/0!+1/1!+...+1/15! untuk e


    2.71828182846

\>E


    2.71828182846

\>k=1:100000; sum((-1)^(k-1)/k) // deret harmonik berganti


    0.693142180585

\>log(2)


    0.69314718056

\>$limit(sum(x^k/k!,k,0,n),n,inf) // Maxima tidak menghitung


$$\lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{x^{k}}{k!}}}$$Jumlah 16 suku pertama deret e sudah sama dengan e hingga 11 digit karena suku-sukunya mengecil sangat cepat (1/15! ˜ 7,6·10?¹³). Deret harmonik berganti konvergen lambat: galat setelah n suku kira-kira 1/(2n), sehingga untuk n = 100.000 galatnya sekitar 5·10?6 (0,693142 vs 0,693147). Penyebutnya diperoleh dari cumprod([1,1:15]) = (1, 1, 2, 6, 24, …, 15!), yaitu perkalian kumulatif yang menghasilkan faktorial.


## Deret Fourier sederhana

\>$sum(sin(k\*x)/k,k,1,5)


$$\frac{\sin \left(5\,x\right)}{5}+\frac{\sin \left(4\,x\right)}{4}+
 \frac{\sin \left(3\,x\right)}{3}+\frac{\sin \left(2\,x\right)}{2}+
 \sin x$$\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


![images/TugasApkom9&10Jihan25030630113-188.png](images/TugasApkom9&10Jihan25030630113-188.png)

\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/TugasApkom9&10Jihan25030630113-189.png](images/TugasApkom9&10Jihan25030630113-189.png)

Jumlah parsial S sin((2k+1)x)/(2k+1) mendekati gelombang persegi dengan tinggi p/4 (˜ 0,785) untuk 0 &lt; x &lt; p dan -p/4 untuk p &lt; x &lt; 2p. Jumlah S sin(kx)/k mendekati gelombang gigi gergaji (p - x)/2. Di dekat titik loncatan grafik "melonjak" melampaui nilai batas dan tidak hilang walaupun jumlah sukunya bertambah (fenomena Gibbs).


## 5.5 Deret Taylor dan iterasi simbolik

\>$'e^x =taylor(exp(x),x,0,10)


$$e^{x}=\frac{x^{10}}{3628800}+\frac{x^9}{362880}+\frac{x^8}{40320}+
 \frac{x^7}{5040}+\frac{x^6}{720}+\frac{x^5}{120}+\frac{x^4}{24}+
 \frac{x^3}{6}+\frac{x^2}{2}+x+1$$\>$'log(x)=taylor(log(x),x,1,10)


$$\log x=x-\frac{\left(x-1\right)^{10}}{10}+\frac{\left(x-1\right)^9
 }{9}-\frac{\left(x-1\right)^8}{8}+\frac{\left(x-1\right)^7}{7}-
 \frac{\left(x-1\right)^6}{6}+\frac{\left(x-1\right)^5}{5}-\frac{
 \left(x-1\right)^4}{4}+\frac{\left(x-1\right)^3}{3}-\frac{\left(x-1
 \right)^2}{2}-1$$\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret


$$\left[ x+1 , \frac{x^2}{2}+x+1 , \frac{x^3}{6}+\frac{x^2}{2}+x+1
  \right] $$\>plot2d("exp(x)",0,3);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    plot2d("exp(x)",0,3);: ...
                         ^

\>plot2d(mxm2str("deret"),\>add,color=4:6):


![images/TugasApkom9&10Jihan25030630113-193.png](images/TugasApkom9&10Jihan25030630113-193.png)

\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


![images/TugasApkom9&10Jihan25030630113-194.png](images/TugasApkom9&10Jihan25030630113-194.png)

\>$taylor(sin(x),x,0,9)


$$\frac{x^9}{362880}-\frac{x^7}{5040}+\frac{x^5}{120}-\frac{x^3}{6}+x$$\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


            1 
            2 
            3 
            8 
           10 
           54 
          -42 
          944 

![images/TugasApkom9&10Jihan25030630113-196.png](images/TugasApkom9&10Jihan25030630113-196.png)

Gambar: Gambar 5.1. Hampiran Taylor sin x derajat 1, 3, 5, 7, 9 di sekitar x = 0


Ciri-ciri gambar (untuk mencocokkan dengan hasil EMT):
- Kurva hitam tebal: sin x pada [-2p, 2p] dengan sumbu y dibatasi -3 s.d. 3.
- Lima kurva warna lain: polinom Taylor derajat 1, 3, 5, 7, 9 di sekitar x = 0. Derajat 1 berupa garis lurus y = x; makin tinggi derajatnya, makin lebar daerah di sekitar 0 tempat kurva menempel pada sin x, sedangkan di ujung interval kurva menyimpang tajam ke atas atau bawah.
Perintah EMT yang menghasilkan gambar serupa:


\>plot2d("sin(x)",-2\*pi,2\*pi,-3,3,color=black); ...  
\>   plot2d(&taylor(sin(x),x,0,1),\>add,color=red); plot2d(&taylor(sin(x),x,0,3),\>add,color=blue); ...  
\>   plot2d(&taylor(sin(x),x,0,5),\>add,color=green); plot2d(&taylor(sin(x),x,0,7),\>add,color=orange); ...  
\>   plot2d(&taylor(sin(x),x,0,9),\>add,color=gray):


![images/TugasApkom9&10Jihan25030630113-197.png](images/TugasApkom9&10Jihan25030630113-197.png)

Penjelasan: semakin tinggi derajat polinom Taylor, semakin lebar interval di sekitar titik pusat tempat polinom menghampiri fungsi dengan baik; jauh dari pusat polinom menyimpang. Untuk e? pada [0, 3], kurva derajat 1, 2, 3 berada di bawah e? dan makin mendekatinya. Barisan 1, 2, 3, 8, 10, 54, -42, 944 adalah nilai turunan ke-1 sampai ke-8 dari x? di x = 1; misalnya turunan pertama x?(ln x + 1) bernilai 1 dan turunan kedua bernilai 2 di x = 1. (Catatan: deret Taylor ln x di sekitar 1 pada tampilan notebook ditulis dengan suku-suku menurun; urutan penulisan tidak mengubah nilai.)


## 5.6 Latihan

1. Hitung limit barisan a? = (1 + 1/n)n dan bn = n sin(1/n), serta S_{k=1}^{n} 1/(k(k+1)).
2. Hampiri e dengan jumlah parsial S_{k=0}^{n} 1/k! untuk n = 5, 10, 15 dan bandingkan galatnya.
3. Tentukan polinom Taylor derajat 7 untuk sin x, derajat 6 untuk cos x, dan derajat 5 untuk ln(1+x), lalu gambar bersama fungsi aslinya.


\>$limit((1+1/n)^n,n,inf)


$$e$$\>$limit(n\*sin(1/n),n,inf)


$$1$$\>$ev(sum(1/(k\*(k+1)),k,1,n),simpsum=true), $limit(%,n,inf)


$$\sum_{k=1}^{n}{\frac{1}{k\,\left(k+1\right)}}$$$$\lim_{n\rightarrow \infty }{\sum_{k=1}^{n}{\frac{1}{k\,\left(k+1
 \right)}}}$$\>s=cumsum(1/cumprod([1,1:15])); s[[6,11,16]] // jumlah parsial n=5, 10, 15


    [2.71667,  2.71828,  2.71828]

\>E-s[[6,11,16]] // galatnya


    [0.00161516,  2.73127e-08,  5.01821e-14]

\>$taylor(sin(x),x,0,7), $taylor(cos(x),x,0,6), $taylor(log(1+x),x,0,5)


$$-\frac{x^7}{5040}+\frac{x^5}{120}-\frac{x^3}{6}+x$$$$-\frac{x^6}{720}+\frac{x^4}{24}-\frac{x^2}{2}+1$$$$\frac{x^5}{5}-\frac{x^4}{4}+\frac{x^3}{3}-\frac{x^2}{2}+x$$\>plot2d(["sin(x)",&taylor(sin(x),x,0,7)],-2\*pi,2\*pi,color=[black,red]);:


    Space between commands expected!
    Found: : (character 58)
    You can disable this in the Options menu.
    Error in:
    ... lor(sin(x),x,0,7)],-2*pi,2*pi,color=[black,red]);: ...
                                                         ^

Soal | Hasil | Penjelasan
lim (1+1/n)n | e ˜ 2,71828 | Limit istimewa.
lim n sin(1/n) | 1 | Misal u = 1/n ? 0: sin u / u ? 1.
S_{k=1}^n 1/(k(k+1)) | n/(n+1) ? 1 | 1/(k(k+1)) = 1/k - 1/(k+1) (teleskopik); jumlah = 1 - 1/(n+1).
S_{k=0}^{15} 1/k! | 2,718281828459 | Galat ˜ 1,2·10?¹³; deret konvergen sangat cepat.
Taylor sin x, derajat 7 | x - x³/6 + x5/120 - x7/5040 | Hanya pangkat ganjil (fungsi ganjil).
Taylor cos x, derajat 6 | 1 - x²/2 + x4/24 - x6/720 | Hanya pangkat genap (fungsi genap).
Taylor ln(1+x), derajat 5 | x - x²/2 + x³/3 - x4/4 + x5/5 | Berlaku untuk |x| &lt; 1 (dan x = 1).


## 5.7 Pelengkap dari buku wxMaxima for Calculus II (Hannan): uji kekonvergenan dan deret kuasa

Bagian ini bersumber dari Bab 6 buku wxMaxima for Calculus II (Z. Hannan).


## Uraian materi: uji kekonvergenan

* 
Uji suku ke-n: jika a? ? 0 maka Sa? divergen (a? ? 0 saja belum menjamin konvergen, mis. deret harmonik).

* 
Uji integral: jika f positif, kontinu, dan menurun dengan f(n) = a?, maka Sa? dan ?1^8 f(x)dx konvergen atau divergen bersama. Untuk deret konvergen berlaku ?1^8 f = S a? = a1 + ?1^8 f.

* 
Uji perbandingan: jika 0 = a? = b? dan Sb? konvergen maka Sa? konvergen; jika Sa? divergen maka Sb? divergen. Perbandingan limit: jika a?/b? ? c dengan 0 &lt; c &lt; 8, keduanya berperilaku sama.

* 
Deret berganti tanda: S(-1)n b? konvergen jika b? menurun dan b? ? 0. Konvergen mutlak jika S|a?| konvergen; konvergen bersyarat jika hanya Sa? yang konvergen.

* 
Uji rasio: jika |a??1/a?| ? ? maka deret konvergen mutlak bila ? &lt; 1, divergen bila ? &gt; 1, dan tak dapat disimpulkan bila ? = 1. Uji akar: gunakan nv|a?| ? ? dengan kriteria sama.

* 
Deret kuasa Sc?(x - a)n konvergen pada interval berjari-jari R = lim |c?/c??1| (dari uji rasio); titik ujung diperiksa tersendiri.


## Contoh 1: jumlah parsial deret geometri

**Soal.** Hitung jumlah parsial deret S_{n=1}^8 1/3n untuk 5, 10, 20 suku dan jumlah tak hingganya.


\>n=1:20; s=cumsum(1/3^n); s[[5,10,20]]


    [0.497942,  0.499992,  0.5]

\>$ev(sum(1/3^n,n,1,inf),simpsum=true)


$$\frac{1}{2}$$Penjelasan: jumlah parsial S? = ½(1 - 3?n) sehingga S5 = 0,49794 dan S10 = 0,499992. Selisih ke ½ menyusut dengan faktor 3 tiap suku; limitnya ½ sesuai rumus a/(1 - r) dengan a = r = 1/3.


## Contoh 2: uji integral

**Soal.** Tunjukkan bahwa S 1/n^{3/2} konvergen dengan uji integral dan berikan batas untuk jumlahnya.


\>$showev('integrate(x^(-3/2),x,1,inf))


$$\int_{1}^{\infty }{\frac{1}{x^{\frac{3}{2}}}\;dx}=2$$\>n=1:1000000; sum(1/n^1.5)


    2.61037534919

Penjelasan: integral tak wajar bernilai 2 (berhingga), jadi deret konvergen dan jumlahnya terletak antara 2 dan 3. Jumlah 106 suku pertama 2,61038; nilai sebenarnya ?(3/2) ˜ 2,61238, selisihnya ˜ 2/vN = 0,002 (sisa deret dihampiri integral). Konvergensi deret-p dengan p kecil sangat lambat.


## Contoh 3: uji perbandingan

**Soal.** Tunjukkan bahwa S 1/(3n + 5) konvergen dan hampiri jumlahnya dengan 30 suku.


\>n=1:30; sum(1/(3^n+5))


    0.245385831775

Penjelasan: setiap suku lebih kecil daripada 1/3n, dan S1/3n = ½ konvergen, maka deret konvergen dan jumlahnya &lt; ½. Hampiran numerik 0,2454 konsisten (suku ke-31 dan seterusnya hanya menyumbang ˜ 10?¹5).


## Contoh 4: uji rasio

**Soal.** Tentukan kekonvergenan S n!/nn dengan uji rasio dan hampiri jumlahnya.


\>$showev('limit((1+1/n)^(-n),n,inf))


$$\lim_{n\rightarrow \infty }{\frac{1}{\left(\frac{1}{n}+1\right)^{n}
 }}=e^ {- 1 }$$\>t=sequence("x[n-1]/(1+1/(n-1))^(n-1)",1,40); sum(t) // a(n)=a(n-1)\*rasio


    1.87985386218

\>t[[1,2,3,4,5]]


    [1,  0.5,  0.222222,  0.09375,  0.0384]

Penjelasan: a_{n+1}/a_n = (n+1)!nn/((n+1)^{n+1} n!) = nn/(n+1)n = (1 + 1/n)^(-n) ? 1/e ˜ 0,3679 &lt; 1, sehingga deret konvergen mutlak. Jumlah 40 suku pertama ˜ 1,8799; sukunya (1; 0,5; 0,2222; 0,09375; …) mengecil lebih cepat daripada deret geometri berpembanding 0,37.


## Contoh 5: deret kuasa dan jari-jari kekonvergenan

**Soal.** Tentukan himpunan x yang membuat deret S_{n=1}^8 (x - 2)n/(n(n+1)) konvergen.


\>$showev('limit((n+2)/n,n,inf)) // |c(n)/c(n+1)| dengan c(n)=1/(n(n+1))


$$\lim_{n\rightarrow \infty }{\frac{n+2}{n}}=1$$\>n=1:100000; sum(1/(n\*(n+1))) // deret di x=3


    0.9999900001

\>$sum(1/(n\*(n+1)),n,1,inf) // dengan simpsum


$$\sum_{n=1}^{\infty }{\frac{1}{n\,\left(n+1\right)}}$$Penjelasan: koefisien c? = 1/(n(n+1)) sehingga |c?/c??1| = (n+2)/n ? 1 dan R = 1; deret konvergen untuk |x - 2| &lt; 1, yaitu 1 &lt; x &lt; 3. Di ujung x = 3 deret menjadi S1/(n(n+1)) = S(1/n - 1/(n+1)) = 1 (teleskopik, konvergen); di x = 1 deret berganti tanda S(-1)n/(n(n+1)) yang konvergen mutlak (dibandingkan dengan 1/n²). Jadi himpunan kekonvergenan adalah [1, 3].


## Contoh 6: deret Maclaurin dan turunannya

**Soal.** Tuliskan deret Maclaurin sin x sampai x? dan tunjukkan bahwa turunannya adalah deret cos x.


\>$taylor(sin(x),x,0,9)


$$\frac{x^9}{362880}-\frac{x^7}{5040}+\frac{x^5}{120}-\frac{x^3}{6}+x$$\>$diff(taylor(sin(x),x,0,9),x)


$$\frac{x^8}{40320}-\frac{x^6}{720}+\frac{x^4}{24}-\frac{x^2}{2}+1$$\>$taylor(cos(x),x,0,8)


$$\frac{x^8}{40320}-\frac{x^6}{720}+\frac{x^4}{24}-\frac{x^2}{2}+1$$Penjelasan: turunan suku demi suku menghasilkan 1 - x²/2! + x4/4! - x6/6! + x8/8!, yaitu deret cos x (sampai x8). Ini memperlihatkan bahwa deret kuasa dapat diturunkan suku demi suku di dalam interval kekonvergenannya.


# 6. Penutup

## 6.1 Ringkasan

* 
Fungsi numerik (:=), simbolik (&amp;=) dan program (function map) memungkinkan evaluasi tunggal, vektor, komposisi, dan penggambaran grafik.

* 
Limit dihitung dengan limit (opsi plus, minus, inf, minf). Hasil und, ind, dan infinity perlu diinterpretasi bersama domain dan grafik.

* 
Turunan dapat diperoleh dari definisi (limit) atau diff; bila Maxima gagal, berikan asumsi (&amp;assume) atau ubah bentuk aljabar. diffc lebih akurat daripada diff untuk turunan numerik.

* 
Integral tak tentu dan tentu eksak lewat Maxima; integral tentu numerik lewat integrate("f(x)",a,b) atau romberg. Fungsi tanpa antiturunan elementer (e^(-x²), x?, sin x / x) dihitung numerik.

* 
Aplikasi: luas antara dua kurva, volume benda putar, panjang kurva (Kartesius, parametrik, kutub), dan kurvatur.

* 
Barisan dan deret: iterate, sequence, sum, taylor; deret konvergen yang gagal dijumlahkan simbolik dapat dihampiri dengan jumlah parsial numerik.


## 6.2 Catatan tentang sumber

Sumber dokumen ini: (1) notebook EMT4Kalkulus (contoh dan perintah EMT); (2) Calculus Cheat Sheet (P. Dawkins) untuk ringkasan teori dan contoh teknik pengintegralan, laju berkaitan, serta optimasi; (3) wxMaxima for Calculus I dan II (Z. Hannan, Solano Community College, lisensi CC BY-NC-SA 4.0) untuk definisi formal limit, garis sekan dan singgung, diferensiasi logaritmik dan implisit, optimasi, metode Newton, jumlah Riemann, fungsi luas, integral numerik, volume, panjang busur, luas permukaan, persamaan diferensial, kurva parametrik/kutub, dan uji kekonvergenan deret. Contoh dari buku Hannan ditulis ulang ke sintaks EMT dengan penjelasan dan sebagian parameter yang disesuaikan.


Buku Calculus and Its Applications (Bittinger) belum dikutip karena halamannya berupa gambar sehingga teksnya tidak dapat dibaca otomatis; soal dari buku tersebut dapat ditambahkan dengan pola yang sama (soal dalam LaTeX, perintah EMT, hasil, penjelasan).


Kode pada bagian Latihan, Pelengkap, dan Contoh Tambahan adalah kode baru. Nilai hasilnya sudah dicek silang dengan perhitungan terpisah, tetapi perintah gambar tiga dimensi, random, ode2/ic1, dan kontur (level=) sebaiknya dijalankan dan disesuaikan dengan versi EMT Anda.
{% endraw %}

