# Insertion-Sort-Projesi

### 1. Insertion Sort: `[22, 27, 16, 2, 18, 6]`

**Sıralama Aşamaları:**
Insertion Sort (Eklemeli Sıralama), her adımda bir elemanı alır ve solundaki sıralı alt dizi içerisinde doğru konumuna yerleştirir.

* **Başlangıç:** `[22, 27, 16, 2, 18, 6]`
* **1. Adım:** `27` incelenir; `22`'den büyük olduğu için yeri değişmez.
`[22, 27, 16, 2, 18, 6]`
* **2. Adım:** `16` incelenir; `27` ve `22`'den küçük olduğu için en başa alınır.
`[16, 22, 27, 2, 18, 6]`
* **3. Adım:** `2` incelenir; kendisinden büyük olan `27, 22, 16` sağa kaydırılır ve `2` en başa yerleşir.
`[2, 16, 22, 27, 18, 6]`
* **4. Adım:** `18` incelenir; `27` ve `22`'nin soluna, `16`'nın sağına yerleşir.
`[2, 16, 18, 22, 27, 6]`
* **5. Adım:** `6` incelenir; `27, 22, 18, 16`'nın soluna, `2`'nin sağına yerleşir.
`[2, 6, 16, 18, 22, 27]` *(Sıralı dizi)*

---

**Big-O Gösterimi:**
Insertion Sort algoritmasında iç içe iki döngü yapısı (eleman seçme ve sola kaydırma) bulunduğu için zaman karmaşıklığı **$O(n^2)$**'dir.

* **Best Case (En İyi Durum):** $O(n)$ (Dizi zaten sıralıysa)
* **Average Case (Ortalama Durum):** $O(n^2)$
* **Worst Case (En Kötü Durum):** $O(n^2)$ (Dizi tersten sıralıysa)

---

**Time Complexity (18 Sayısının Durumu):**
Sıralanmış dizi: `[2, 6, 16, 18, 22, 27]`
6 elemanlı bu dizide `18` sayısı 4. sırada (ortada) yer almaktadır. Bu nedenle **1. Average case** kapsamına girer.

---

### 2. Selection Sort: `[7, 3, 5, 8, 2, 9, 4, 15, 6]` (İlk 4 Adım)

Selection Sort (Seçmeli Sıralama), her adımda sıralanmamış kısımdaki en küçük elemanı bulur ve o adımın başındaki elemanla yer değiştirir.

* **Başlangıç:** `[7, 3, 5, 8, 2, 9, 4, 15, 6]`
* **1. Adım:** Dizideki en küçük eleman (`2`) bulunur ve en baştaki `7` ile yer değiştirir.
`[2, 3, 5, 8, 7, 9, 4, 15, 6]`
* **2. Adım:** Kalan `[3, 5, 8, 7, 9, 4, 15, 6]` kısmındaki en küçük eleman `3`'tür. Zaten kendi yerinde olduğu için değişiklik yapılmaz.
`[2, 3, 5, 8, 7, 9, 4, 15, 6]`
* **3. Adım:** Kalan `[5, 8, 7, 9, 4, 15, 6]` kısmındaki en küçük eleman (`4`) bulunur ve `5` ile yer değiştirir.
`[2, 3, 4, 8, 7, 9, 5, 15, 6]`
* **4. Adım:** Kalan `[8, 7, 9, 5, 15, 6]` kısmındaki en küçük eleman (`5`) bulunur ve `8` ile yer değiştirir.
`[2, 3, 4, 5, 7, 9, 8, 15, 6]`


# Merge Sort Projesi

### Merge Sort: `[16, 21, 11, 8, 12, 22]`

Merge Sort (Birleştirmeli Sıralama), **Böl ve Yönet (Divide and Conquer)** yaklaşımını kullanır. Önce diziyi tek elemanlı alt diziler kalana kadar ikiye böler, ardından bu parçaları kendi aralarında sıralayarak geri birleştirir.

#### 1. Bölme Aşamaları (Divide)

* **Başlangıç:** `[16, 21, 11, 8, 12, 22]`
* **1. Bölme:** Dizi ortadan ikiye ayrılır.
`[16, 21, 11]` ve `[8, 12, 22]`
* **2. Bölme:** Her iki parça tekrar ikiye ayrılır.
`[16, 21]` , `[11]` ve `[8, 12]` , `[22]`
* **3. Bölme:** İki elemanlı gruplar tek eleman kalana kadar ayrılır.
`[16]` , `[21]` , `[11]` , `[8]` , `[12]` , `[22]`

---

#### 2. Birleştirme Aşamaları (Conquer / Merge)

* **1. Birleştirme:** Tekli elemanlar ikili gruplar halinde sıralanarak birleştirilir.
`[16, 21]` , `[11]` ve `[8, 12]` , `[22]`
* **2. Birleştirme:** Gruplar tekrar kendi aralarında sıralanarak üçlü dizilere dönüştürülür.
`[11, 16, 21]` ve `[8, 12, 22]`
* **3. Birleştirme (Sonuç):** İki sıralı alt dizi karşılaştırılarak tek bir sıralı dizi elde edilir.
`[8, 11, 12, 16, 21, 22]`

---

#### Big-O Gösterimi

Merge Sort'un zaman karmaşıklığı **$O(n \log n)$**'dir. Dizi her adımda ikiye bölündüğü için $\log_2 n$ derinliğinde bölme işlemi yapılır ve her seviyede $n$ adet eleman karşılaştırılarak birleştirilir.

* **Best Case (En İyi Durum):** $O(n \log n)$
* **Average Case (Ortalama Durum):** $O(n \log n)$
* **Worst Case (En Kötü Durum):** $O(n \log n)$
* **Space Complexity (Bellek Karmaşıklığı):** $O(n)$ (Birleştirme işlemleri için geçici bellek alanı gerektirir.)


# Binary Search Tree Projesi

Binary Search Tree (İkili Arama Ağacı) kuralına göre her düğüm için; kendisinden **küçük** değerler **soluna**, kendisinden **büyük** değerler **sağına** eklenir.

### `[7, 5, 1, 8, 3, 6, 0, 9, 4, 2]` Dizisinin BST Aşamaları

* **1. Eleman (7):** Ağaç boş olduğu için **root (kök) 7**'dir.
* **2. Eleman (5):** `5 < 7` olduğu için root'un (7'nin) **solunda** bulunur.
* **3. Eleman (1):** `1 < 7` (sola gider) ve `1 < 5` olduğu için 5'in **solunda** bulunur.
* **4. Eleman (8):** `8 > 7` olduğu için root'un (7'nin) **sağında** bulunur.
* **5. Eleman (3):** `3 < 7` (sol), `3 < 5` (sol), `3 > 1` olduğu için 1'in **sağında** bulunur.
* **6. Eleman (6):** `6 < 7` (sol), `6 > 5` olduğu için 5'in **sağında** bulunur.
* **7. Eleman (0):** `0 < 7` (sol), `0 < 5` (sol), `0 < 1` olduğu için 1'in **solunda** bulunur.
* **8. Eleman (9):** `9 > 7` (sağ), `9 > 8` olduğu için 8'in **sağında** bulunur.
* **9. Eleman (4):** `4 < 7` (sol), `4 < 5` (sol), `4 > 1` (sağ), `4 > 3` olduğu için 3'ün **sağında** bulunur.
* **10. Eleman (2):** `2 < 7` (sol), `2 < 5` (sol), `2 > 1` (sağ), `2 < 3` olduğu için 3'ün **solunda** bulunur.

---

### Ağacın Son Görünümü

```text
          7
        /   \
       5     8
      / \     \
     1   6     9
    / \
   0   3
      / \
     2   4

```
