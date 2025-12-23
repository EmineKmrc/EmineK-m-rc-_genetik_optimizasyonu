# EmineK-m-rc-_genetik_optimizasyonu
#README.md
"""
# 🧬 Genetik Algoritma ile Akıllı Depo Raf Optimizasyonu

Bu projede, bir lojistik firmasına ait akıllı depoda kullanılan raf sisteminin
yüksekliği ve derinliği, belirli fiziksel kısıtlar altında **genetik algoritma**
kullanılarak optimize edilmiştir.

Amaç, depo verimliliğini artırırken aynı zamanda alan ve maliyet kısıtlarına
uygun bir raf yerleşimi elde etmektir.

---

## ⚙️ Algoritma Parametreleri

- **Popülasyon Boyutu:** 50
- **Nesil Sayısı:** 100
- **Mutasyon Oranı:** 0.1

---

## 📌 Amaç Fonksiyonu

Amaç fonksiyonu aşağıdaki şekilde tanımlanmıştır:

f(x₁, x₂) = 4x₁ + 3x₂ − 0.5x₁x₂


### Değişkenler
- **x₁:** Raf yüksekliği (metre)
- **x₂:** Raf derinliği (metre)

Fonksiyonun ilk iki terimi depo verimini artırırken,
son terim aşırı büyük raf ölçülerinin maliyetini temsil eden
bir ceza etkisi oluşturmaktadır.

---

## ⚠️ Kısıtlar

Problem aşağıdaki kısıtlar altında çözülmektedir:

- 2 ≤ x₁ ≤ 6
- 1.5 ≤ x₂ ≤ 4
- x₁ + x₂ ≤ 8

Bu kısıtlar depo alanı ve fiziksel sınırları temsil etmektedir.
Kısıtları ihlal eden çözümler, genetik algoritma içerisinde
**uygunluk değeri sıfır atanarak elenmiştir**.

---

## 🧪 Uygunluk (Fitness) Fonksiyonu

Uygunluk fonksiyonu, her bireyin amaç fonksiyonuna
ne kadar iyi bir çözüm sunduğunu ölçmektedir.

Kısıtları ihlal eden bireylerin uygunluk değeri sıfır olarak atanmış,
böylece bu bireylerin seçilme olasılığı azaltılmıştır.

---

## 🔢 Popülasyon ve Kromozom Yapısı

Her birey iki gen içeren bir kromozom ile temsil edilmiştir:
- Birinci gen: Raf yüksekliği
- İkinci gen: Raf derinliği

Başlangıç popülasyonu, değişken aralıkları içerisinde
rastgele oluşturulmuştur.

---

## 🥇 Seçilim Mekanizması (Turnuva Seçilimi)

Bu projede seçilim yöntemi olarak **turnuva seçilimi** kullanılmıştır.

Her seçilim işleminde popülasyondan rastgele belirli sayıda birey seçilir
ve bu bireyler arasından uygunluk değeri en yüksek olan ebeveyn olarak belirlenir.

Turnuva seçilimi, kısıt içeren optimizasyon problemlerinde
daha kararlı ve dengeli sonuçlar verdiği için tercih edilmiştir.


---

## 🔀 Çaprazlama (Crossover)

Çaprazlama işlemi ile iki ebeveyn bireyin genleri
birleştirilerek yeni bireyler oluşturulmuştur.
Bu sayede genetik çeşitlilik artırılmıştır.

---

## 🔁 Mutasyon

Mutasyon işlemi, belirli bir olasılıkla gen değerlerinde
küçük rastgele değişiklikler yaparak algoritmanın
yerel maksimumlara takılmasını önler.(Gen çeşitliliği sağlanır)

---

## 🔄 Genetik Algoritma Döngüsü

Algoritma; seçilim, çaprazlama ve mutasyon adımlarını
belirlenen nesil sayısı boyunca tekrar eder.
Her nesilde en iyi uygunluk değeri kaydedilmiş
ve yakınsama davranışı gözlemlenmiştir(sonuçlar grafikle gösterilmiştir)
"""
