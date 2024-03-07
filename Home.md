Welcome to the Data-sains
# Algoritma
Algoritma merupakan serangkaian langkah-langkah atau aturan yang ditentukan secara jelas dan sistematis untuk menyelesaikan suatu masalah atau mengeksekusi suatu tugas. Algoritma digunakan dalam berbagai bidang, termasuk matematika, ilmu komputer, pemrograman, dan masalah-masalah lain yang memerlukan pemecahan langkah demi langkah

Algoritma ini dapat diimplementasikan dalam banyak bahasa pemrograman, seperti Python, C++, Java, dan lainnya. Berikut adalah contoh algoritma pseudocode:

Mulai
Masukkan dua bilangan, A dan B
Jika A > B, maka
      Tampilkan "Bilangan terbesar adalah A"
   Jika tidak,
     Tampilkan "Bilangan terbesar adalah B"
 Selesai

Algoritma ini berfungsi untuk membandingkan dua bilangan, A dan B. Jika A lebih besar dari B, maka algoritma akan mengeluarkan output bahwa A adalah bilangan terbesar. Namun, jika A tidak lebih besar dari B, maka algoritma akan menyatakan bahwa B adalah bilangan terbesar.

# Input dua bilangan
A = float(input("Masukkan bilangan pertama (A): "))
B = float(input("Masukkan bilangan kedua (B): "))

# Membandingkan dan menampilkan bilangan terbesar
if A > B:
    print("Bilangan terbesar adalah", A)
else:
    print("Bilangan terbesar adalah", B)

# Linear search

Linear search, atau pencarian sekuensial, adalah metode pencarian sederhana yang digunakan untuk menemukan elemen tertentu dalam kumpulan data. Algoritma ini bekerja dengan memeriksa setiap elemen satu per satu secara berurutan. Misalnya, jika kita memiliki daftar nama-nama buah seperti apel, jeruk, dan anggur, linear search akan memeriksa setiap nama buah dalam urutan tersebut sampai menemukan buah yang dicari atau sampai semua buah telah diperiksa.Berikut adalah contoh algoritma pseudocode:

Mulai
Inisialisasi indeks = 0
Selama indeks < panjang_kumpulan_data dan kumpulan_data[indeks] != elemen_yang_dicari, lakukan:
    Tingkatkan indeks dengan 
Jika indeks < panjang_kumpulan_data, maka
    Tampilkan "Elemen ditemukan di indeks", indeks
 Jika tidak, maka
   Tampilkan "Elemen tidak ditemukan dalam kumpulan data"
 Selesai

Berikut contoh pada python:

def linear_search(kumpulan_data, elemen_yang_dicari):
    for indeks in range(len(kumpulan_data)):
        if kumpulan_data[indeks] == elemen_yang_dicari:
            return indeks  # Elemen ditemukan, kembalikan indeks
    return -1  # Elemen tidak ditemukan

# Contoh penggunaan
data = [1, 3, 5, 7, 9, 11, 13]
elemen = 7

hasil_pencarian = linear_search(data, elemen)

if hasil_pencarian != -1:
    print(f"Elemen {elemen} ditemukan di indeks {hasil_pencarian}.")
else:
    print(f"Elemen {elemen} tidak ditemukan dalam kumpulan data.")
