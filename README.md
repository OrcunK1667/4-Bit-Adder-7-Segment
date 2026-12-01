# 4-Bit Adder with BCD Seven-Segment Display

# 7 Segment Göstergeli 4 Bit Toplayıcı

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

A digital circuit designed and simulated in **Proteus 8** that adds two 4-bit binary numbers. Both input numbers and the result are shown in decimal on seven-segment displays, and the raw 5-bit binary sum is shown on logic probes at the same time.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

**Proteus 8** ile tasarlanıp simüle edilen, iki adet 4 bitlik ikilik sayıyı toplayan bir dijital devre. İki giriş sayısı ve toplam, 7 segment göstergelerde onluk sistemde gösterilir. Aynı anda ham 5 bitlik ikilik toplam da logic probe'larda görünür.

[📄 Schematic / Devre şeması (PDF)](https://www.google.com/search?q=4bit-toplayici-7segment.PDF)



## Contents / İçindekiler

1. [Features / Özellikler](#features--özellikler)
2. [Components / Kullanılan Elemanlar](#components--kullanılan-elemanlar)
3. [How It Works / Çalışma Prensibi](#how-it-works--çalışma-prensibi)
4. [Example Test Cases / Örnek Test Değerleri](#example-test-cases--örnek-test-değerleri)
5. [Files / Dosyalar](#files--dosyalar)
6. [How To Run / Nasıl Çalıştırılır](#how-to-run--nasıl-çalıştırılır)
7. [Netlist](#netlist)
8. [Notes / Notlar](#notes--notlar)
9. [License / Lisans](#license--lisans)

## Features / Özellikler

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

- Adds two 4-bit numbers (each 0–15), so the sum is between 0 and 30.
- Shows input **A** as a two-digit decimal number on two 7-segment displays.
- Shows input **B** as a two-digit decimal number on two 7-segment displays.
- Shows the **sum** as a two-digit decimal number on two 7-segment displays.
- Shows the raw **5-bit binary sum** (C4, S4, S3, S2, S1) on logic probes.
- Built only with standard TTL logic ICs (74LS series), no microcontroller.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

- İki adet 4 bitlik sayıyı toplar (her biri 0–15), toplam 0 ile 30 arasındadır.
- **A** girişini iki basamaklı onluk sayı olarak iki adet 7 segment göstergede gösterir.
- **B** girişini iki basamaklı onluk sayı olarak iki adet 7 segment göstergede gösterir.
- **Toplamı** iki basamaklı onluk sayı olarak iki adet 7 segment göstergede gösterir.
- Ham **5 bitlik ikilik toplamı** (C4, S4, S3, S2, S1) logic probe'larda gösterir.
- Sadece standart TTL entegreleriyle (74LS serisi) yapılmıştır, mikrodenetleyici yoktur.

## Components / Kullanılan Elemanlar

| Part<br>Parça | Qty<br>Adet | Reference<br>Referans | Purpose<br>Görevi |
|---|---|---|---|
| 74LS83<br>(4-bit full adder)<br>(4 bit tam toplayıcı) | 5 | U1, U3, U5, U8, U17 | Main adder, add-3 correction, BCD correction<br>Ana toplayıcı, +3 düzeltme, BCD düzeltme |
| 74LS85<br>(4-bit comparator)<br>(4 bit karşılaştırıcı) | 2 | U2, U4 | Checks if a value is greater than 4<br>Değerin 4'ten büyük olup olmadığını kontrol eder |
| 74LS47<br>(BCD to 7-segment decoder)<br>(BCD - 7 segment dekoder) | 6 | U6, U7, U12, U13, U18, U19 | Drives the seven-segment displays<br>7 segment göstergeleri sürer |
| AND gate<br>VE kapısı | 4 | U9, U10, U14, U15 | Detects input values greater than 9<br>9'dan büyük girişleri algılar |
| OR gate<br>VEYA kapısı | 2 | U11, U16 | Detects input values greater than 9<br>9'dan büyük girişleri algılar |
| 7-segment display<br>7 segment gösterge | 6 | - | Decimal output<br>Onluk çıkış |
| Logic state switch<br>Logic state anahtarı | 8 | - | Inputs A and B<br>A ve B girişleri |
| Logic probe | 5 | - | Raw binary sum<br>Ham ikilik toplam |

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

Total ICs and gates in the netlist: **19**.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

Netlist'teki toplam entegre ve kapı sayısı: **19**.

## How It Works / Çalışma Prensibi

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

The circuit has three parts: the main adder, the converter for the sum, and two small converters for the inputs.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

Devre üç bölümden oluşur: ana toplayıcı, toplamı çeviren bölüm ve girişleri çeviren iki küçük bölüm.

### 1. Main adder / Ana toplayıcı (U1)

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

The two 4-bit inputs A and B go into the **74LS83 (U1)**. Its carry input is tied to ground. It produces a 4-bit sum (S4–S1) and a carry (C4). Together they form a 5-bit binary number from 0 to 30. These five signals are also shown on the logic probes.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

A ve B girişleri **74LS83 (U1)** entegresine girer. Elde girişi (C0) toprağa bağlıdır. Entegre 4 bitlik bir toplam (S4–S1) ve bir elde (C4) üretir. Bunlar birlikte 0–30 arası 5 bitlik ikilik bir sayı oluşturur. Bu beş sinyal logic probe'larda da gösterilir.

### 2. Binary to decimal conversion of the sum / Toplamın ikilikten onluğa çevrilmesi (U2–U5)

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

The 5-bit sum is converted to two BCD digits (tens and ones) using the **add-3 (shift-and-add-3, also called double dabble)** method. It works in two stages:

1. **Stage 1:** The upper three bits (C4, S4, S3) are compared with 4 by the comparator **U2 (74LS85)**. If the value is greater than 4, the adder **U3 (74LS83)** adds 3 to it.
2. **Stage 2:** The result of stage 1 is shifted left by one bit and the next bit (S2) is brought in. This 4-bit value is compared with 4 by **U4 (74LS85)**. If it is greater than 4, **U5 (74LS83)** adds 3 again.
3. The lowest bit (S1) is passed directly.

The outputs are then wired to the two decoders: **U6** shows the ones digit and **U7** shows the tens digit.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

5 bitlik toplam, **+3 ekleyerek kaydırma (add-3, double dabble)** yöntemiyle iki BCD basamağına (onlar ve birler) çevrilir. İki aşamada çalışır:

1. **1. aşama:** En üstteki üç bit (C4, S4, S3), **U2 (74LS85)** karşılaştırıcısıyla 4 ile karşılaştırılır. Değer 4'ten büyükse **U3 (74LS83)** toplayıcısı buna 3 ekler.
2. **2. aşama:** 1. aşamanın sonucu bir bit sola kaydırılır ve sıradaki bit (S2) araya alınır. Bu 4 bitlik değer **U4 (74LS85)** ile 4'le karşılaştırılır. Büyükse **U5 (74LS83)** tekrar 3 ekler.
3. En düşük bit (S1) doğrudan geçirilir.

Sonuçlar iki dekoderin girişine bağlanır: **U6** birler basamağını, **U7** onlar basamağını gösterir.

### 3. Showing inputs A and B in decimal / A ve B girişlerinin onluk gösterimi

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

Each 4-bit input is between 0 and 15, so it needs two digits. For each input there is a small circuit:

- Two AND gates and one OR gate detect whether the input is **greater than 9**. This is true when bit 4 is 1 and either bit 3 or bit 2 is 1.
- If it is greater than 9, a **74LS83** adds **6 (0110)** to the input. This gives the correct BCD ones digit.
- The same detection signal is used directly as the **tens digit** (0 or 1).

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

Her 4 bitlik giriş 0 ile 15 arasındadır, bu yüzden iki basamak gerekir. Her giriş için küçük bir devre vardır:

- İki AND ve bir OR kapısı, girişin **9'dan büyük** olup olmadığını algılar. Bit 4 = 1 iken bit 3 ya da bit 2'den biri 1 ise sonuç doğrudur.
- 9'dan büyükse bir **74LS83** girişe **6 (0110)** ekler. Böylece birler basamağı doğru BCD değerini alır.
- Aynı algılama sinyali doğrudan **onlar basamağı** (0 veya 1) olarak kullanılır.

| Input<br>Giriş | Detection gates<br>Algılama kapıları | Adder<br>Toplayıcı | Ones display<br>Birler göstergesi | Tens display<br>Onlar göstergesi |
|---|---|---|---|---|
| A | U9, U10, U11 | U8 | U12 | U13 |
| B | U14, U15, U16 | U17 | U18 | U19 |

### 4. Display drivers / Gösterge sürücüleri

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

All displays are driven by **74LS47** BCD to seven-segment decoders. Unused inputs (lamp test, ripple blanking) are tied to VCC, and unused data inputs of the tens digits are tied to ground.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

Tüm göstergeler **74LS47** BCD - 7 segment dekoderleriyle sürülür. Kullanılmayan girişler (lamp test, ripple blanking) VCC'ye, onlar basamaklarının kullanılmayan veri girişleri ise toprağa bağlıdır.

## Example Test Cases / Örnek Test Değerleri

| A | B | Sum<br>Toplam | A display<br>A göstergesi | B display<br>B göstergesi | Sum display<br>Toplam göstergesi | 5-bit binary<br>5 bit ikilik |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 00 | 00 | 00 | 00000 |
| 7 | 8 | 15 | 07 | 08 | 15 | 01111 |
| 9 | 9 | 18 | 09 | 09 | 18 | 10010 |
| 12 | 5 | 17 | 12 | 05 | 17 | 10001 |
| 13 | 11 | 24 | 13 | 11 | 24 | 11000 |
| 15 | 15 | 30 | 15 | 15 | 30 | 11110 |

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

These are the expected values for the logic above. Try them in the simulation to check the circuit.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

Bunlar yukarıdaki mantığa göre beklenen değerlerdir. Devreyi kontrol etmek için simülasyonda deneyebilirsiniz.

## Files / Dosyalar

```
.
├── README.md
├── LICENSE
├── circuit.png
├── 4bit-toplayici-7segment.pdsprj
├── 4bit-toplayici-7segment.TXT
└── 4bit-toplayici-7segment.PDF
```

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

- `README.md`: Project documentation.
- `LICENSE`: MIT License.
- `circuit.png`: Simulation preview (`13 + 11 = 24`).
- `4bit-toplayici-7segment.pdsprj`: Proteus project.
- `4bit-toplayici-7segment.TXT`: Parts list and wiring (Proteus Netlist Compiler output).
- `4bit-toplayici-7segment.PDF`: Full schematic (vector).

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

- `README.md`: Proje dokümantasyonu.
- `LICENSE`: MIT Lisansı.
- `circuit.png`: Simülasyon önizlemesi (`13 + 11 = 24`).
- `4bit-toplayici-7segment.pdsprj`: Proteus projesi.
- `4bit-toplayici-7segment.TXT`: Parça listesi ve bağlantılar (Proteus Netlist Compiler çıktısı).
- `4bit-toplayici-7segment.PDF`: Devrenin tamamı (vektör).

## How To Run / Nasıl Çalıştırılır

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

1. Open `4bit-toplayici-7segment.pdsprj` in **Proteus 8** (saved with Proteus 8.16, older versions may not open it).
2. Press the **Play** button at the bottom left to start the simulation.
3. Click the logic state switches to set the 4-bit numbers A and B.
4. Read the decimal values on the seven-segment displays and the binary sum on the logic probes.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

1. `4bit-toplayici-7segment.pdsprj` dosyasını **Proteus 8** ile açın (Proteus 8.16 ile kaydedildi, eski sürümlerde açılmayabilir).
2. Sol alttaki **Play** düğmesine basarak simülasyonu başlatın.
3. Logic state anahtarlarına tıklayarak 4 bitlik A ve B sayılarını ayarlayın.
4. 7 segment göstergelerdeki onluk değerleri ve logic probe'lardaki ikilik toplamı okuyun.

## Netlist

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

`4bit-toplayici-7segment.TXT` was generated by the Proteus Netlist Compiler (`Tools → Netlist Compiler`, SDF format). It lists every part and every connection of the circuit as plain text, so the wiring can be checked without opening Proteus. Note that switches, probes and displays are not listed in it.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

`4bit-toplayici-7segment.TXT` dosyası Proteus Netlist Compiler ile (`Tools → Netlist Compiler`, SDF formatı) oluşturuldu. Devredeki tüm parçaları ve bağlantıları düz metin olarak listeler, böylece Proteus'u açmadan da bağlantılar incelenebilir. Anahtarlar, probe'lar ve göstergeler listede yer almaz.

## Notes / Notlar

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

- The 74LS47 outputs are active-low, so it is meant to drive common-anode displays (check the display type used in the project).
- Inputs are limited to 0-15 (4 bits); the correction logic is designed for this range.

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

- 74LS47 çıkışları aktif-düştüktür, bu yüzden ortak anotlu göstergeleri sürmek için tasarlanmıştır (projede kullandığınız gösterge tipini kontrol edin).
- Girişler 0-15 (4 bit) ile sınırlıdır; düzeltme mantığı bu aralık için tasarlanmıştır.

## License / Lisans

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png&quot; width=&quot;18&quot; alt=&quot;EN&quot;&gt; **EN**

This project is licensed under the [MIT License](https://www.google.com/search?q=LICENSE).

&lt;img src=&quot;https://github.githubassets.com/images/icons/emoji/unicode/1f1f9-1f1f7.png&quot; width=&quot;18&quot; alt=&quot;TR&quot;&gt; **TR**

Bu proje [MIT Lisansı](https://www.google.com/search?q=LICENSE) ile lisanslanmıştır.
