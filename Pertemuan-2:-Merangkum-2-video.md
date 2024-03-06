# Simple Search & Binary Search
1. FONDASI DALAM TEXT BOOK
2. PENULISAN ALGORITMA BINARY SEARCH
3. RUNNNING TIME SUATU ALGORITMA (BIG O NOTATION)
----
Algoritma merupakan sekumpulan instruksi untuk menyelesaikan suatu masalah.
----
Simple Search : 
**Algoritma sederhana dan mudah dimengerti tetapi tidak efektif dikarenakan mencari dengan element satu per satu**

Binary Search :
**Algoritma dengan cara membagi semua elemen menjadi dua bagian dan memeriksa nilai tengah tersebut berada pada sebelah kiri atau sebelah kanan**

Kasus pencarian kata = Search Problem
* Solusi dengan menggunakan binary search dimana suatu algoritma yang inputannya suatu list terurut, fungsi binary search mengembalikan posisi dari kata tersebut tetapi jika kata yang dicari tidak ada maka hasil binary search mengembalikan kata null (kosong).

## Perbedaan Performa Binary Search dan Simple Search : 

* Binary Search : 
  * Element sejumlah n menggunakan binary search membutuhkan log2 n tahapan.
  * Memulai menebak angka dari tengah yang dapat mengeliminasi setengah dari total angkanya begitupun seterusnya
* Simple Search : 
  * Element sejumlah n membutuhkan n tahapan sehingga tidak efisien dan tidak efektif. 
  * Menebak angka, setiap tebakan mengeliminasi 1 angka saja hingga n element

Logaritma = kebalikan dari eksponensial
**Big O Notation**, ketika bertemu dengan ekspresi log maka log yang dimaksud adalah **log dengan basis 2**.

Ketika melakukan pencarian dengan simple search harus melakukan pengecekan pada setiap element (cek elemen sebanyak n)
Ketika melakukan pencarian binary search log n elemen (basis 2), melakukan pengecekkan sebanyak hasil log n.

**Binary Search hanya berfungsi pada listnya terurut**

Binary search menggunakan python : 
* Menampung sekumpulan nilai dalam array (list) dengan konsep indeks dimulai dari 0 
* Terdapat suatu fungsi dalam nama Binary Search menerima 2 parameter :
  * Parameter 1 : sorted array atau list terurut
  * Parameter 2 : merupakan item yang dicari dan jika item terdapat dalam list maka akan mengembalikan posisi item tersebut didalam listnya

**VERSI PYTHON 2**

1. list array (mengetahui low dan high index)
``` 
low = 0
high = len(list)-1
```
![image](https://github.com/DelyanaIka/ALOGIRTMASTRUKTURDATA/assets/162101251/76d2f1fe-5292-4daf-a6ea-8068a16122e6)

2. cek element tengah : 
``` 
mid = (low+high)/2
guess = list[mid]
```
nilai tengah akan dibulatkan kebawah oleh python ketika hasil penjumlahan low and high tidak berupa bilangan .... (textbook python 2)

3. kalau guessnya terlalu guess too low dari item maka perlu disesuaikan dan jika too high maka perlu disesuaikan
```
if guess < item:
 low = mid + 1
```
**VERSI PYTHON 3**
```
def binary_seacrh(list,item):
  low = 0
  high = len(list)-1

  while low <= high:
    mid = (low + high) // 2
    guess = list[mid]
    if guess == item:
      return mid 
    if guess > item:
      high = mid - 1
    else :
      low = mid + 1
  return None

my_list = [1,3,5,7,9]
print(binary_seacrh(my_list,3)) # => 1
```

```
print(binary_search(my_list, -1)) # => None
```

# Running Time and Big O Notation

* Binary Search menerapkan logarithmic time
* Simple Search menerapkan linear time 

![image](https://github.com/DelyanaIka/ALOGIRTMASTRUKTURDATA/assets/162101251/fcdd191c-483c-4f8b-aeef-a0fa4517f932)

**Big O Notation** : Notasi khusus untuk mendeskripsikan seberapa cepat suatu algoritma (Runtime Algoritma)
implementasi Big O Notation dalam membantu running times beberapa algoritma.

![image](https://github.com/DelyanaIka/ALOGIRTMASTRUKTURDATA/assets/162101251/f1df12a9-01d3-4ae8-b117-e819901d4056)
jumlah item ukuran besar, binary search jauh lebih cepat dibandingkan simple search.

Big O Notation tidak mengekspresikan suatu algoritma dalam satuan detik, Big O Notation memungkinkan untuk membandingkan jumlah operasi dimana Big O Notation bagaimana kecepatan suatu algoritma berkembang (Kecepatan Algoritma tidak diukur dalam satuan detik melainkan diukur dari pertumbuhan jumlah operasinya).

**Fungsi Big O Notation : **
* Mencari tahu seberapa cepat peningkatan dari runtime suatu algoritma seiring meningkatnya jumlah input

Binary Search membutuhkan sejumlah Log n operasi untuk cek list sejumlah n.  
Running Time Binary Search untuk diekspresikan dalam Big O Notation adalah O(Log n).

Secara umum penulisan Big O Notation : 
![image](https://github.com/DelyanaIka/ALOGIRTMASTRUKTURDATA/assets/162101251/6e9677d1-6f66-405f-a478-e5b64aefe504)

Studi Kasus : Menggambar 16 kotak

Algoritma 1 (Linear Time) dengan Big O Notation O(n) time
![image](https://github.com/DelyanaIka/ALOGIRTMASTRUKTURDATA/assets/162101251/fe3e0eb3-232e-47a5-ac2b-62673d9d16c0)

Algoritma 2 (Logarithmic Time) dengan Big O Notation O(Log n) time
![image](https://github.com/DelyanaIka/ALOGIRTMASTRUKTURDATA/assets/162101251/d853e377-491c-4013-8ca9-aa70b0710c21)
![image](https://github.com/DelyanaIka/ALOGIRTMASTRUKTURDATA/assets/162101251/d5d1f5a8-e282-4911-9348-262cded65134)
![image](https://github.com/DelyanaIka/ALOGIRTMASTRUKTURDATA/assets/162101251/0836b333-18a5-45a7-94d0-ff6049bd31e7)
Setiap melipat kertas mendapat 2x lipat dari kotak sebelumnya

Big O Notation digunakan untuk Skenario Terburuk.

Daftar Big O Notation (Urutan tercepat hingga terlambat) : 
1. O(Log n) atau biasa disebut log time digunakan pada Binary Search
2. O(n) atau biasa disebut linear time digunakan pada Simple Search
3. O(n*Log n) digunakan pada quicksort
4. O(n^2) digunakan pada selection sort
5. O(n!) digunakan pada travelling sales person

**Perbandingan 5 jenis Big O Notation:**
![image](https://github.com/DelyanaIka/ALOGIRTMASTRUKTURDATA/assets/162101251/4df8ab2a-e644-42bf-9569-d8fcc384d907)

Runtime algoritma diekspresikan dengan Big O Notation




 






