# Simple Search & Binary Search
1. FONDASI DALAM TEXT BOOK
2. PENULISAN ALGORITMA BINARY SEARCH
3. RUNNNING TIME SUATU ALGORITMA (BIG O NOTATION)
----
Algoritma merupakan sekumpulan instruksi untuk menyelesaikan suatu masalah.
Binary Search :
1. mencari suatu kata dalam suatu kamus, kata diawali dengan huruf k, 1st step halaman dari awal, kamus = menyimpan suatu kata dalam urutan alphabet, akan tetapi huruf k dibagian tengah alphabet jadi start tidak dari halaman pertama melainkan dari halaman tengah  
2. Kasus pencarian kata = search problem
* solusi = menggunakan binary search = suatu algoritma  yang inputannya suatu list terurut, fungsi binary search mengembalikan posisi dari kata tersebut tetapi jika kata yang dicari tidak ada maka hasil binary search mengembalikan kata null (kosong).

cara sederhana (simple search) : 
stupid seacrh = nebak angka, setiap tebakan mengeliminasi 1 angka saja

cara menggunakan binary search : (setengah dari angka)
memulai dari tengah sudah mengeliminasi setengah dari total angkanya, memulai dari setengah angka diatas angka tengah berhasil eliminasi setengah angka berikutnya, 

Performa Binary Search : 
elemen sejumlah n menggunakan binary search membutuhkan log2 n tahapan, kalau menggunakna simple search membutuhkan n tahapan. 

Logaritma = kebalikan dari eksponensial
Big O Notation, ketika bertemu dengan ekspresi log maka log yang dimaksud adalah log dengan basis 2.

ketika melakukan pencarian dengan simple search harus melakukan pengecekan pada setiap element (cek elemen sebanyak n)
melakukan pencarian binary search log n elemen (basis 2), melakukan pengecekkan sebanyak hasil log n.
*binary search* hanya berfungsi pada listnya terurut

Binary search menggunakan python : 
menampung sekumpulan nilai dalam array (list), konsep indeks dimulai dari 0 
terdapat suatu fungsi dalam nama binary search menerima 2 parameter (parameter 1 : sorted array atau list terurut dan parameter 2 : merupakan item yang dicari dan jika item terdapat dalam list maka akan mengembalikan posisi item tersebut didalam listnya).
untuk setiap tahap dalam pencarian memantau posisi array.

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



 






 






