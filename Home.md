# 1. Problem Definition
Masalah apa yang ingin kita coba pecahkan?
Mencocokan tipe dari permasalah machine learning
- Supervised Learning
- Unsupervised Learning
- Transfer Learning
- Reinforcement Learning

Supervised learning disebut pelajaran terawasi karena kamu memiliki data dan label, dan sebuah algoritma machine learning mencoba memakai data untuk memprediksi label, jika menebak label salah algoritma itu akan memperbaiki sendiri dan mencobanya kembali. Tindakan koreksi inilah mengapa disebut Supervised learning.
Tipe utama dari Supervised Learning problems adalah :
1. Classficiation
Classification melibatkan memprediksi apakah ada sesuatu yang berbeda seperti jika anda ingin memprediksi apakah seorang pasien menderita penyakit jantung atau tidak berdasarkan catatan medis.
- jika itu hanya memiliki dua opsi, disebut binary classification
- jika itu memiliki banyak opsi, disebut multiclass classification

2. Regression
Regression problems melibatkan mencoba memprediksi angka kontinu


Unsupervised Learning memiliki data tetapi tidak memiliki label. Sebagai contoh, kamu memiliki history belanjaan semua customer mu di toko dan tim marketing kamu ingin mengirim promosi untuk musim summer selanjutnya, tetapi mereka tahu tidak semua orang tertarik dengan baju musim summer. jadi, mereka datang ke kamu sebagai data science dan machine learning engineer dan bertanya apakah kamu tau siapa saja yang tertarik dengan pakaian musim summer. 

Kamu tidak tau orangnya, tetapi kamu tau kamu bisa mengetahuinya dair data yang kamu miliki.
jadi, kamu yang memutuskan menjalankan algoritma untuk menemukan pola dari data dan group customer siapa yang membayar serupa dengan Summer produk. Dan akhirnya kamu tau siapa saja yang membeli pakaian yang serupa dengan pakaian musim summer dan kamu melabelkan mereka dengan winter customer.

apa yang penting untuk dicatat di sini adalah bahwa Anda memberikan label mereka tidak ada di sana untuk memulai, tetapi polanya, dan itulah yang algoritma pembelajaran mesin ditemukan dan setelah memeriksa kelompok Anda adalah orang yang melihat kesamaan dan menerapkan label seperti musim panas atau musim dingin.

Masalah seperti ini disebut dengan Clustering atau menyatukan kelompok contoh serupa. Masalah rekomendasi seperti merekomendasikan musik apa yang harus didengarkan seseorang berdasarkan pilihan musik sebelumnya


Transfer Learning memanfaatkan apa yang telah dipelajari oleh satu model machine learning dalam machine learning lainnya. Sebagai contoh, kamu mencoba memprediksi anjing jenis apa yang ada di foto.

# 06. Pandas Data Analysis
#03 Pandas Itroduction
* Pandas library yang berfungsi untuk memanipulasi data
* Ada 2 type data utama dalam Pandas, Series & dataframe:
- Series = 1-dimensional
	series = pd.Series(['BMW','Toyota','Honda'])
	colours = pd.Series(['Red','Blue','White'])
- DataFrame = 2-dimensional
	kita coba gabungkan series & colours
	df = pd.DataFrame({"Car make": series, "Colour": colours})
* Import Data
- jika isi file csv yg ingin di import masih berbentuk tabel (tidak  dipisahkan dengan koma) maka kita ubah di google spreadsheet dengan cara klik menu file -> download -> pilih comma-separated values.
- setelah itu kita import menggunakan perintah :
	car_sales = pd.read_csv("car-sales.csv")
* Struktur sebuah Data Frame
- Column (Kolom) = ke bawah = axis (sumbu) = 1
- Row (Baris) = ke samping = axis (sumbu) = 0
- Sama seperti python, index dimulai dari angka 0

* Exporting Data Frame
menggunakan perintah namavariabel.to_csv("namafile.csv") dan menambahkan parameter index = False, karena kita tidak ingin index ikut di export
contohnya :
	car_sales.to_csv("exported-car-sales.csv", index=False)

#06 Describing Data with Pandas - Menjelaskan Data dengan Panda
attribute
namavariabel.dtypes
function
namavariabel = pd.read_csv()
namavar.to_csv()

* jadi perbedaan antara atribut dan fungsi adalah 
fungsi terdapat () yang akan melakukan beberapa langkah 
sedangkan dtypes yang merupakan atribut hanyalah beberapa informasi meta yang disimpan tentang data penjualan mobil ( tanpa () )
* attribute dtypes digunakan untuk memunculkan informasi setingan apa yang dipakai oleh masing masing field / kolom, apakah object, date, int, dll
	namavar.dtypes
* attribute columns digunakan untuk memunculkan field / kolom apa yang ada di data frame
	namavar.columns
* attribute index digunakan untuk memunculkan informasi ada berapa banyak index pada sebuah data frame
	namavar.index
* function describe digunakan untuk memunculkan informasi statistical dari sebuah kolom numeric yang ada di data frame, contohnya count, mean, std, min, 25%, 50%, 75%, max
	namavar.describe()
* function info digunakan untuk memunculkan semua informasi dari data frame, contoh nya range dari index, setingan dari kolom, memory usage, dtypes(adalah unique setingan)
	namavar.info()
* function mean digunakan untuk memunculkan informasi tentang mean dari semua kolom yang setingannya numeric (contoh: int64)
	namavar.mean()
* function sum digunakan untuk menggabungkan semua isi dari dataframe / series berdasarkan fieldnya
	namavar.sum()
function sum sangat berguna ketika kita ingin mengambil semua total dari sebuah field yang mengandung angka (contohnya stock)
	namavar["namakolomnya"].sum()
	namavar["Doors"].sum()

* Cara mengambil isi data dari satu kolom / field. caranya adalah dengan menuliskan perintah :
	namavar["namakolomnya"]
	namavar["Doors"].head()
* Cara melakukan statistical pada hanya satu field / kolom saja
dengan menuliskan perintah :
	namavar["namakolomnya"].sum() <--- untuk menjumlahkan
	namavar["Doors"].mean(0 <--- untuk mencari rata rata
	namavar["Odometer (KM)"].min() <--- mencari nilai terendah

* function len digunakan untuk mengetahui jumlah index isi data (total row / baris) yang ada di data
	len(namavardatanya)

contoh kasus, dari data frame car_sales tidak muncul kolom price saat menggunakan function describe, kenapa? karena setingan dari kolom price bukanlah numeric tetapi object. Lalu bagaimana cara mengubahnya?  

#07 Selecting and Viewing Data with Pandas
* function head() figunakan untuk memunculkan 5 isi data teratas, atau jika ingin lebih dari 5, kamu bisa mengisi angka yg diinginkan di dalam ()
	namavar.head()
	namavar.head(7)
* function tail() digunakan untuk memunculkan 5 isi data paling bawah (palingakhir), atau jika ingin lebih dari 5, kamu bisa mengisi angka yang diinginkan di dalam ()
	namavar.tail()
	namavar.tail(3)
* parameter index bisa digunakan jika ingin meng-custom urutan index dari sebuah data, cara penulisannya
	namavar = pd.Series(["cat","dog","bird","panda","snake"], index=[0,3,9,8,3])

* function loc digunakan untuk mengambil row berdasarkan index. Contoh jika kita ingin mengambil index yang ke 3
	namavar.loc[3]
* function iloc digunakan untuk mengambil row berdasarkan urutan (bukan index), urutan data di pandas di mulai dari 0, contoh jika kita ingin mengambil row yang ada di urutan 4 :
	namavar.iloc[4]

function .loc & .iloc bisa menggunakan metode slicing :
	namavar.loc[2:4]
	namavar.iloc[:3]
* cara pengambilan data hanya berdasarkan field kolomnya saja
	namavar["namakolomnya"]
atau juga bisa menggunakan notasi dot (.) untuk pengambilan data hanya berdasarkan field kolom nya, tapi cara ini hanya cocok jika sebuah nama kolom yang tidak mengandung spasi / karakter simbol
	namavar.Namakolomnya

* Command Control + Shift + - (Mines) digunakan untuk mengubah posisi kode di bawah kursor menjadi kode perintah baru

* jika ingin memunculkan data berdasarkan kolom yang berisi kondisi tertentu bisa menggunakan perintah di bawah ini, 
contoh kasus, saya ingin mengambil data berdasarkan kolom "Make" yang memiliki isi "Toyota"
	car_sales[car_sales["Make"] == 'Toyota']
Contoh kasus, saya ingin mengambil data mobil yang memiliki kilometer di atas 100.000 km
	car_sales[car_sales["Odometer (KM)"] > 100000]

#08 Selecting and Viewing Data with Pandas Part 2
* crosstab digunakan untuk merubah isi data menjadi field / kolom. (Membandingkan dua kolom)
Contoh kasus, saya ingin membandingkan kolom Make dan kolom Doors.
Jadi isi data akan mengacu pada, jika itu Toyota, berarti ada berapa mobil toyota yang memiliki 3, 4, atau 5 pintu
	namavar = pd.crosstab(car_sales["Make"], car_sales["Doors"])

* function groupby digunakan untuk membandingkan satu kolom dengan banyak kolom untuk  kondisi yang lain.
Contoh kasus :
	car_sales.groupby(['Make']).mean()
jadi apa yang akan dilakukan adalah mengelompokkan data frame pada kolom "make", sama seperti crosstab tapi kali ini kami memiliki lebih banyak kolom di sini, lalu isi dataframe yang dikelompokkan akan di rata ratakan (hanya kolom setingan numeric) karena disana ada function mean()

* function plot() digunakan untuk memvisualisasikan data
	car_sales["Odometer (KM)"].plot()
* function hist() digunakan untuk memvisualisasikan histogram dari data
	car_sales["Odometer (KM)"].hist()
jadi alasan Anda bisa melihat bentuk kurva seperti ini di sini adalah karena di sinilah rata-rata pembacaan odometer

* function dtype (tidak memakai s) digunakan untuk mengecek type setingan apa untuk salah satu kolom
	car_sales["Price"].dtype

* Cara mengkonversi (merubah) setingan dari kolom,
contoh kasus, data yang kita punya kolom price bernilai objek, bagaimana cara merubah menjadi type numeric (int).  

isi data price yang kita miliki mengandung simbol dolar ($), koma (,), dan titik (.) jika isi kolom mengandung simbol karakter, kolom tidak dapat dikonversi menjadi tipe numeric (int).
maka dari itu kita harus menghilangkan simbol simbol tersebut, caranya
	car_sales["Price"] = car_sales["Price"].str.replace('[\$\,\.]','').astype(int)
Keterangan :
car_sales = berarti nama variabel
Price = berarti nama kolom yang ingin diganti
.str = berarti string
.replace = berarti mengganti
\$ = adalah arti dari simbol $
\, = adalah arti dari simbol ,
\. = adalah arti dari simbol .
.astype = berarti mengganti tipe setingan kolom tersebut menjadi apa
int = kita ingin mengganti tipe setingan menjadi int maka isi int

#09 Manipulating Data
* Function lower() digunakan untuk merubah isi nama string menjadi huruf kecil semua
	car_sales['Make'].str.lower()
* function fillna() digunakan untuk merubah data yang kosong / hilang (NaN) menjadi sesuatu
	car_sales['Odometer (KM)'].fillna(car_sales['Odometer (KM)'].mean(), inplace=True)

apa yang dimaksud dengan inplace= True, jika inplace bernilai true, tanpa perlu kita masukkan nama variabel data di depan akan tetap meniban (mereplace) data aslinya.
Jika tidak menggunakan inplace=True maka kita harus menuliskan nama variabel data, seperti ini:
	car_sales['Odometer (KM)'] = car_sales['Odometer (KM)'].fillna(car_sales['Odometer (KM)].mean())

PERLU DIKETAHUI, JIKA KITA MEMBUAT VARIABEL BARU JANGAN PERNAH MENGGUNAKAN inplace=True


* Function dropna() digunakan untuk menghapus sederet row yang mengandung missing value (NaN)
	car_sales_dropped = car_sales_missing.dropna()
	
#10 Manipulating Data Part 2
* Cara membuat dan menambahkan single column (1dimensional) ke data frame:
	kita buat dulu
	seats_column = pd.Series([5,5,5,5,5])
	kita membuat kolom baru di data frame dengan isi dari memanggil data seats
	car_sales["Seats"] = seats_column
* Cara mengganti nilai NaN menjadi angka 5 misalnya
	car_sales["Seats"].fillna(5)

* Jika ingin menambahkan kolom baru ke data frame dengan mengisi kolom baru dengan cara memanggil dari list, maka jumlah list harus sesuai dengan jumlah row nya
	fuel_economy = [7.5,9.2,5.0,9.6,8.7,4.7,7.6,8.7,3.0,4.5]
	car_sales["Fuel per 100KM"] = fuel_economy

* Membuat kolom baru dengan isi kolom baru dari hasil operasi antar kolom
	car_sales["Total fuel used (L)"] = car_sales["Odometer (KM)]/100 * car_sales["Fuel per 100KM"]

* Membuat kolom baru dengan isi kolom baru berisi 1 angka
	car_sales["Number of Wheel"] = 4
Bisa juga diisi dengan nilai boolean
	car_sales["Passed road safety"] = True

* Menghapus salah satu kolom bisa menggunakan function drop() dengan memberikan parameter sumbu (axis) 
sumbu (axis) 1 = untuk kolom
sumbu (axis) 0 = untuk row
	car_sales = car_sales.drop("Total fuel used", axis=1)

* Kita bisa mengcopy isi data dari suatu variabel (Copy sangat berbeda dengan mengasosiasikan variabel)
	namavarbaru = namavarygingindisalin.copy()

#11. Manipulating Data Part 3
* function sample()
sangat berguna ketika kita mengaplikasikan data ke dalam algoritma machine learning karena data kita akan melewati langkah penting yaitu membuat sebuah training validation dan test, karena itu slaah satu langkah penting untuk melakukan itu adalah mengacak susunan data karena apa yang ingin Anda hindari adalah urutan sampel ini. Mungkin memiliki beberapa pengaruh pada pola dalam data ketika sekarang algoritma pembelajaran mesin adalah mempelajari hal-hal, kami ingin agar bersifat umum mungkin sehingga kami tidak ingin itu untuk peduli tentang susunan.
	car_sales_shuffle = car_sales.sample(frac=1)
parameter frac berarti fraction, yang berarti berapa banyak data yang ingin di acak, jika 1 berarti seluruh data akan di acak, tetapi jika 0.5 berarti hanya 50% (setengah) nya saja yang di acak

* cara mereset index yang sudah di acak adalah dengan menggunakan function reset_index() diisi dengan parameter drop=True dan inplace=True
	car_sales_shuffle.reset_index(drop=True,inplace=True)

* menggunakan function anonymous (lambda) untuk mengaplikasikan nilai dari isi data menjadi fungsi x
contoh kasus kita akan mengkonversi isi masing masing row dari kolom kilometer menjadi miles
	car_sales["Odometer (KM)"] = car_sales["Odometer (KM)"].apply(lambda x : x/1.6)

1.6 artinya apa ? jika kita mengkonversi kilometer (km) ke miles (mil) maka di bagi dengan 1.6, sama seperti mengkonversi cm ke m maka dibagi 100

07 NumPy
#04 Numpy DataTypes and Attributes
* ndarray = n dimensional array
	
 - 1 dimension (vector)

a1 = np.array([1,2,3])

yang berarti shape = (1,3)

 - more dimension (matriks)

a2 = np.array([[1, 2, 3.3],
		[4, 5, 6.5]])
yang berarti shape = (2,3)

 - mode dimension (matriks)

a3 = np.array([[[1, 2, 3],
		[4, 5, 6],
		[7, 8, 9]],

		[[10, 11, 12],
		 [13, 14, 15],
		 [16, 17, 18]]])
yang berarti shape = (2,3,3)
2 adalah jumlah 2 across (2 tumpukan) --- sumbu (axis) = 0
3 adalah jumlah baris --- sumbu (axis) = 1
3 adalah jumlah kolom --- sumbu (axis) = 2

* attribute shape digunakan untuk mengecek bentuk dari data tersebut, contoh :
	a1.shape --- hasilnya adalah (3,)
	a2.shape --- hasilnya adalah (2,3)
	a3.shape --- hasilnya adalah (2,3,3)
* attribute ndim digunakan untuk mengecek dimension dari suatu data,
	a1.ndim, a2.ndim, a3.ndim
a1.ndim --- hasilnya adalah 1
a2.ndim --- hasilnya adalah 2
a3.ndim --- hasilnya adalah 3
	 
* attribute dtype digunakan untuk mengecek tipe data dari data tersebut, apakah float integer atau yang lainnya
	a1.dtype, a2.dtype, a3.dtype

* attribute size digunakan untuk mengecek ada berapa isi (element) dalam array tersebut.
	a1.size, a2.size, a3.size

* membuat sebuah dataframe dari numpy array bisa menggunakan library pandas
	import pandas as pd
	df = pd.DataFrame(a2)

#05 Creating NumPy Arrays
* Command SHIFT + TAB di dalam bracket (()) digunakan untuk melihat informasi, dan struktur penulisan suatu function dll 

* function ones pada numpy digunakan untuk membuat otomatis array berdasarkan shape (bentuk) yang kita inginkan dengan nilai 1. (float)
	ones = np.ones((2,3))

* function zeros pada numpy digunakan untuk membuat otomatis array berdasarkan shape (bentuk) yang kita inginkan dengan nilai 0. (float)
	zeros = np.zeros((2,3))
* function arange pada numpy digunakan untuk membuat otomatis array yang berisi berurut sesuai dengan range yang kita masukkan
struktur penulisannya adalah nilai mulai, nilai akhir, dan langkah (start, end, step)
	range_array = np.arange(0,10,2)
perintah di atas berarti dia akan otomati membuat numpy array dari 0 sampai 10 dengan jarak 2. jika di print hasilnya adalah 0,2,4,6,8

* function random.randint pada numpy digunakan membuat numpy array secara otomatis nomor acak berdasarkan batas rendah, batas tinggi, dan bentuknya (size). (batasbawah,batasatas,size=(bentukshapenya))
	random_array = np.random.randint(0,10, size=(3,5))
perintah di atas berarti 0 adalah batas bawah, 10 adalah batas atas, dan size berarti bentuk (shape) dari array 3 row, 5 kolom. atau juga bisa ditulis dengan 
	random_array = np.random.randint(10, size=(3,5))

* function random.random pada numpy digunakan untuk membuat numpy array secara otomatis nomor acak tetapi hanya berdasarkan bentuknya (shape) tetapi untuk range default nya dia hanya dari 0.0 sampai 1.0
	random_array_2 = np.random.random((5,3))

yang berarti perintah di atas adalah  5 row dan 3 kolom

* function random.rand pada numpy sama seperti random.random, tetapi penulisan syntax nya lebih sederhana dari pada random.random
	random_array_3 = np.random.rand(5,3)

#06 Numpy Random Seed
* function random.seed di numpy digunakan untuk membuat sebuah numpy array yang dibuat secara random yang berada di tempat yang sama menjadi memiliki urutan setiap kita generate (menjalankan kode)  berarti isi data random itu menjadi urutan ke 2 yg kita generate, 3, dan seterusnya, sehingga ketika kita memanggil dengan parameter random seed yang sama maka isi data nya akan tetap sama
contoh nya,
	np.random.seed(3)
	random_array_5 = np.random.rand(2,3)
Hasilnya akan menjadi :
	array([[0.5507979 , 0.70814782, 0.29090474],
       [0.51082761, 0.89294695, 0.89629309]])
Jadi ketika kita menuliskan perintah yang sama di tempat yang berbeda hasilnya akan tetap seperti itu, tidak meng-generate lagi

sebenarnya, random pada numpy tidak benar benar random, itu adalah pseudo random number, terdapat urutan dalam pengacakan

Ketika kita melakukan sharing proyek dari device kita dengan device orang lain, ketika mere-run random array maka otomatis nilai akan terganti juga, bagaimana cara mengakali itu? bagaiama cara menyamakan hasil di device kita dengan hasil di device orang lain sehingga orang lain bisa melanjutkan kembali?

jika kita teruskan dengan ini kita akhirnya akan sejajar dengan benih acak tetapi kita tidak punya waktu untuk melakukan itu

jadi apa yang bisa dibawa pulang di sini
baik angka-angka yang Anda lihat numpy menghasilkan tampaknya acak tetapi mereka sebenarnya tidak acak. mereka nomor acak semu

jadi setiap kali kita menjalankan fungsi ini tanpa seed numpy dijalankan apa yang sebenarnya dilakukan adalah mengatur seed menjadi sesuatu yang acak setiap kali Anda menjalankan ini

tetapi jika kita mengatur seed kita secara manual kita akan mendapatkan nomor acak yang sama kembali

sekarang takeaway penting adalah bahwa angka-angka ini tampaknya acak tetapi tujuan utama menggunakan seed acak adalah jika kita ingin orang lain dapat menggunakan notebook kita dan menghasilkan angka acak tetapi angka acak yang sama seperti kita dan dengan demikian mereproduksi eksperimen kita persis seperti kita akan menetapkan benih acak.

jadi jika Anda melihat benih acak itulah yang dilakukannya

itu memastikan angka acak dalam sel yang telah dijalankan adalah sama setiap waktu

#7. Viewing Arrays and Matrices
* function unique dalam numpy digunakan untuk menemukan element yang unik di dalam array
	np.unique(random_array_6)

* function ndim pada numpy digunakan untuk melihat jumlah sumbu (jumlah iis element dari shape)

* Viewing Arrays & Matrices untuk 2 dimensi
	a3[0,1,2]
yang berarti 
0 adalah field yang ke berapa
1 adalah baris yang ke berapa
2 adalah kolom yang ke berapa

Contoh kasus :
array([[[ 1,  2,  3],
        [ 4,  5,  6],
        [ 7,  8,  9]],

       [[10, 11, 12],
        [13, 14, 15],
        [16, 17, 18]]])
saya ingin mengambil angka 5 dari data di atas :
	namavar[0,1,1]
saya ingin mengambil angka 6 dari data di atas :
	namavar[0,1,2]
saya ingin mengambil nomor 17 dari data di atas :
	namavar[1,1,2]


* Viewing Arrays & Matrices untuk 4 dimensi
	namavar[2,3,4,5]
5 adalah kolomnya
4 adalah barisnya
3 adalah subfield (isi dari field) ada berapa
2 adalah jumlah field nya

Contoh Kasus:
array([[[[9, 7, 1, 4, 4],
         [7, 1, 4, 7, 3],
         [7, 7, 8, 0, 3],
         [5, 3, 2, 8, 9]],

        [[6, 6, 3, 0, 9],
         [8, 2, 0, 8, 9],
         [5, 1, 2, 1, 5],
         [8, 2, 7, 0, 9]],

        [[1, 6, 7, 9, 2],
         [0, 5, 7, 4, 0],
         [8, 8, 7, 9, 0],
         [4, 5, 6, 6, 6]]],


       [[[6, 0, 9, 4, 4],
         [0, 2, 6, 1, 3],
         [6, 7, 7, 1, 5],
         [1, 1, 8, 6, 7]],

        [[9, 8, 1, 5, 3],
         [0, 2, 0, 0, 9],
         [3, 8, 6, 7, 8],
         [1, 6, 8, 0, 5]],

        [[7, 4, 4, 7, 9],
         [8, 2, 6, 6, 7],
         [6, 7, 5, 4, 4],
         [5, 3, 5, 2, 9]]]])

contoh saya akan mengakses baris 1, 6, 7, 9, 2
	namavar[0,2,0,:]
atau bisa	namavar[0,2,:1,:]

#08 Manipulating & Comparing Arrays
	a1 = np.Series([1,2,3])
	ones = np.ones(3)
* Penjumlahan dalam data array numpy
	a1 + ones
* Pengurangan dalam data array numpy
	a1 - ones
* Perkalian dalam data array numpy
	a1 * ones
* Perkalian antara array dan matrik
	a2 = np.array([[1,2,3.3],[4,5,6.5]])
	a1 * a2
* Pembagian antara array dan matrik
	a2 / a1
* Pembagian tetapi angka desimal di belakang koma dihilangkan
	a2 // a1
* kuadrat dalam matrik
	a2 ** 2
* kuadrat juga bisa juga dengan menggunakan function square pada numpy
	np.square(a2)
* penjumlahan juga bisa dengan menggunakan function add pada numpy
	np.add(a1,ones)
* modulus
	a1 % 2
* exponensial pada numpy
	np.exp(a1)
* log pada numpy
	np.log(a1)

#09 Manipulating Arrays 2 melalui Aggregation
* 
Gunakan method python untuk datatype python
	sum(a1)
Gunakan method Numpy untuk datatype Numpy (Numpy Arrays)
	np.sum(a1)
	
* np.mean pada numpy berarti mencari nilai rata rata dari isi data
	np.mean(a2)
* np.min pada numpy berarti mencari nilai terendah dari isi data	
	np.min(a2)
* np.max pada numpy berarti mencari nilai terbesar dair isi data	
	np.max(a3)
* np.std pada numpy berarti mencari nilai standard deviasi dari isi data
Standard Deviation = a measure of how spread out a group of numbers is from the mean
standar deviasi sebenarnya hanya akar kuadrat dari variance
Standard Deviation = square root of variance, jika dituliskan syntax nya :
	np.sqrt(np.var(a2))
atau kita bisa menggunakan function numpy yaitu np.std
	np.std(a2)

* np.var pada numpy berarti mencari nilai variance dari isi data
	np.var(a2)
variance = measure of the average degree to which each number is different to the mean 
rumus variance adalah
nilai sebenarnya data dikurang hasil mean. lalu hasil tersebut dikuadratkan lalu dijumlah dan dibagi dengan total ada berapa data nya
Contoh 
1, 2, 3
Mean adalah = 6/3 = 2
variance:
((1-2)^2 + (2-2)^2 + (3-2)^2)/3
= (1 + 0 + 1)/3
= 0,6666666666666666

Standard Deviasi :
√0,6666666666666666
= 0.816496580927726


higher variance = wider range of numbers (jarak antara isi data jauh)
lower variance = lower range of numbers (jarak antara isi data dekat/ konstan)


* magic function selalu di awali dengan tanda %
* magic function %timeit digunakan untuk mengetahui berapa lama baris kode tertentu dijalankan


#11 Reshape and Transpose
1. Reshape
* Dalam kasus sebelumnya, kita tidak bisa melakukan operasi antara a2 * a3 dikarenakan bentuk yang berbeda, maka kita harus mereshape, tetapi dengan panduan general broadcasting rules
* kita harus memperhatikan general broadcasting rules
When operating on two arrays, NumPy compares their shapes element-wise. It starts with the trailing dimensions, and works its way forward. 
Two dimensions are compatible when :
they are equal, or
one of them is 1
* kita liat bentuk dari a2
	a2.shape <---- hasilnya (2,3)
* function reshape pada numpy digunakan untuk mengembalikan nilai array dengan data yang sama dengan bentuk yang baru
kita ubah bentuknya, dengan bentuk yang sama di tambah 1 
	a2_reshape = a2.reshape(2,3,1)
* mari kita lakukan operasi perkalian
	a2_reshape * a3  

2. Transpose
* Transpose = switches the axis  (merubah sumbu)
baris jadi kolom, kolom jadi baris
* Functionnya adalah
	a2.T

#12 Dot Product VS Element Wise
![](https://scontent-xsp1-1.xx.fbcdn.net/v/t1.0-0/p180x540/93377624_1704893046315582_872633334734258176_o.jpg?_nc_cat=110&_nc_sid=8024bb&_nc_ohc=7Inbe-9SNdoAX_Kl3FH&_nc_ht=scontent-xsp1-1.xx&_nc_tp=6&oh=c45afc373adec691c81678da61906bf6&oe=5EB9E75F)
Element Wise 
	mat1 * mat2
![](https://scontent-xsp1-2.xx.fbcdn.net/v/t1.0-0/p180x540/92570378_1704894599648760_354967875804463104_o.jpg?_nc_cat=104&_nc_sid=1480c5&_nc_ohc=kUe-aj_TX1oAX-1-uBb&_nc_ht=scontent-xsp1-2.xx&_nc_tp=6&oh=bfd504775a5afa03d7b96d0a7204532a&oe=5EBBCE23)
dot product
 ga bisa dilakukan ketika bentuk nya sama, jadi solusinya salah satu di transpose terlebih dahulu
	np.dot(mat1, mat2)
jika kedua array bentuknya sama maka di transpose salah satunya
	np.dot(mat1.T, mat2)



