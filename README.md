
# Veri Yapıları Ödevi – Arama ve Sıralama Algoritmaları

## Proje Açıklaması
Bu proje, temel bilgisayar bilimi müfredatında yer alan arama (searching) ve sıralama (sorting) algoritmalarının Python programlama dili ile gerçekleştirilmesini ve bu algoritmaların performans analizlerini içermektedir. Proje kapsamında algoritmaların çalışma mantığı, zaman karmaşıklıkları ve birbirlerine göre avantajları ele alınmıştır.

---

##  Algoritmaların Çalışma Mantığı

### 1. Arama Algoritmaları
* **Linear Search (Doğrusal Arama):** Listenin başından başlayarak her bir elemanı sırayla hedef değerle karşılaştırır. [cite_start]Eleman bulunana kadar veya liste bitene kadar devam eder[cite: 1].
* [cite_start]**Binary Search (İkili Arama):** Bu algoritmanın çalışması için listenin önceden sıralanmış olması gerekir[cite: 1]. [cite_start]Liste her adımda ikiye bölünür; hedef değer ortadaki elemandan küçükse sol tarafta, büyükse sağ tarafta arama sürdürülür[cite: 2, 3].

### 2. Sıralama Algoritmaları
* **Bubble Sort (Kabarcık Sıralaması):** Komşu elemanları birbiriyle karşılaştırır ve yanlış sıradalarsa yer değiştirirler. [cite_start]En büyük eleman her adımda bir "kabarcık" gibi listenin sonuna taşınır[cite: 4].
* **Insertion Sort (Araya Ekleme Sıralaması):** Listeyi her adımda sıralı ve sırasız olarak iki kısma ayırır. [cite_start]Sırasız kısımdan alınan bir eleman, sıralı kısımdaki uygun yerine yerleştirilir[cite: 5].
* [cite_start]**Merge Sort (Birleştirmeli Sıralama):** "Parçala ve Yönet" (Divide and Conquer) prensibiyle çalışır[cite: 6]. [cite_start]Liste en küçük parçalara bölünür ve ardından sıralı bir şekilde tekrar birleştirilir[cite: 7, 8, 9].
* [cite_start]**Quick Sort (Hızlı Sıralama):** Bir "pivot" eleman seçilir[cite: 10]. [cite_start]Pivot'tan küçük olanlar bir tarafa, büyük olanlar diğer tarafa toplanır ve bu işlem her alt grup için tekrarlanır[cite: 10].

---

## Big-O (Zaman Karmaşıklıkları)

| Algoritma | En İyi Durum (Best) | Ortalama Durum (Average) | En Kötü Durum (Worst) |
| :--- | :--- | :--- | :--- |
| **Linear Search** | $O(1)$ | $O(n)$ | $O(n)$ |
| **Binary Search** | $O(1)$ | $O(\log n)$ | $O(\log n)$ |
| **Bubble Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ |
| **Insertion Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ |
| **Merge Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ |
| **Quick Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ |


---

## Algoritmaların Karşılaştırılması
* **Arama:** Linear Search küçük ve sırasız listelerde kullanılabilirken, Binary Search büyük veri setlerinde çok daha hızlıdır ancak sıralı liste gerektirir.
* **Sıralama:** Bubble ve Insertion Sort basit yapılıdır ancak $O(n^2)$ karmaşıklığı nedeniyle büyük verilerde yavaştır. Merge Sort ve Quick Sort ise karmaşık veri yapılarında yüksek performans sunar.

---

## Kodların Çalıştırılması

Projeyi yerel bilgisayarınızda çalıştırmak için şu adımları izleyin:

1.  **Depoyu Klonlayın:**
    ```bash
    git clone https://github.com/kullanici-adiniz/veri-yapilari-odev-arama-siralama.git
    ```
2.  **Dosya Dizini Açın:**
    ```bash
    cd veri-yapilari-odev-arama-siralama
    ```
3.  **Python Dosyasını Çalıştırın:**
    ```bash
    python dosya_adi.py
    ```

---

**Hazırlayan:** Ayşegül Duran
**Öğrenci No:** 25019921045
**Bölüm:** Bartın Üniversitesi - Yapay Zeka Operatörlüğü
