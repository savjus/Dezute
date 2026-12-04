# Išmaniosios siuntų dėžutės sujungimai

Sujungimai žingsnis po žingsnio: kiekvienas laidas turi numerį (L1–L21), o kiekvienas žingsnis – savo laidų sąrašą. Prijunk laidą, pažymėk varnelę ir eik toliau. Kontaktai tie patys, kaip ESPHome programoje.

**Pakeista 12-02:** G12, G13 ir G15 M5Stack Basic išorėje neprieinami, todėl klaviatūros stulpeliai C1–C3 dabar jungiami prie **G21, G22 ir G1**. ESPHome failas atnaujintas.

## Detalės

| Detalė | Lemona kodas | Kiekis |
| --- | --- | --- |
| M5Stack Basic | jau turi | 1 |
| Klaviatūra 16 klavišų 4x4, ACCORD | AK-1604/4x4 | 1 |
| IR jutiklis KY-032, JOY-IT | SEN-KY032IR | 1 |
| Servo FS90R 360° | COM-Motor05 | 1 |
| Mikrojungiklis su svirtele | SS0501A | 2 |
| Jungiamieji laidai M/F, 300 mm | AC049 | 40 vnt. (reikės 18) |
| Jungiamieji laidai M/M, 15 cm | WJW010 | 10 vnt. (reikės 3) |
| Atspausdinta dėžutė ir laikikliai | STL failai | – |

## Įrankiai

- Lituoklis ir alavas (klaviatūrai, jungikliams ir mazgams).
- Multimetras su skambinimo (beep) režimu.
- Kirpimo replės ir izoliacijos nuėmiklis.
- Termovamzdelis arba izoliacinė juosta.
- Popieriaus juostelė ir rašiklis laidų numeriams (L1–L21).
- M2 ir M3 varžtai, dvipusė juosta.

Visus laidus jungk, kai M5Stack **atjungtas nuo USB**. Įjungk tik po paskutinio žingsnio patikros.

## Visa schema

5V 3V3 GND klaviatūra servo signalas jungiklių signalai IR jutiklio signalas taškas = laidai sujungti; susikertantys be taško nesujungti

## Surinkimas žingsnis po žingsnio

0 / 9 žingsnių

1

### Paruošk laidus

[ ] Atlikta

- Nuo M/F juostos atplėšk **18 laidų**, nuo M/M rinkinio pasiimk **3 laidus**.
- Ant kiekvieno laido kištuko (M) galo užklijuok popieriaus juostelę su numeriu pagal lentelę dešinėje.
- Spalvos nesvarbios, svarbu numeriai. Patogu: GND laidams – juodi, 5V – raudonas, 3V3 – oranžiniai.
- Laidams L1–L13, L20 ir L21 nukirpk lizdo (F) galą, o L15 – kištuko (M) galą. Nukirptame gale nuimk 5 mm izoliacijos. L15 numerį klijuok ant lizdo galo.

| Laidai | Tipas | Kur naudojami |
| --- | --- | --- |
| L1–L7 | M/F, lituoti | klaviatūra |
| L8–L10 | M/F, lituoti | durelių jungiklis Nr. 1 |
| L11–L13 | M/F, lituoti | užrakto jungiklis Nr. 2 |
| L14–L16 | M/F (L15 – lituoti) | IR jutiklis KY-032 |
| L17–L19 | M/M | servo FS90R |
| L20, L21 | M/F, lituoti | 3V3 ir GND mazgai |

2

### Klaviatūra: rask kontaktų tvarką ir prilituok 7 laidus

[ ] Atlikta

1. Klaviatūrą apversk. Ji turi 8 kontaktus.
2. Multimetrą perjunk į skambinimo režimą. Spausk klavišą **1** ir ieškok kontaktų poros, kuri pypteli: tai **R1** ir **C1**.
3. Klavišas **5** parodys R2 ir C2, klavišas **9** – R3 ir C3, klavišas **D** – R4 ir C4.
4. Kontaktus pažymėk ant klaviatūros flomasteriu.
5. Prilituok L1–L7 pagal lentelę. **C4 nejungiamas** (A, B, C, D klavišų nereikia).
6. Ant kiekvieno litavimo užmauk termovamzdelį.

Dažniausiai iš kairės pirmi 4 kontaktai yra eilutės, kiti 4 – stulpeliai, bet ACCORD to nenurodo, todėl patikrink.

| Laidas | Klaviatūra | → M5Stack | M-Bus Nr. |
| --- | --- | --- | --- |
| L1 | R1 (1 2 3 A) | G16 | 15 |
| L2 | R2 (4 5 6 B) | G17 | 16 |
| L3 | R3 (7 8 9 C) | G2 | 19 |
| L4 | R4 (\* 0 # D) | G5 | 20 |
| L5 | C1 (1 4 7 \*) | G21 | 17 |
| L6 | C2 (2 5 8 0) | G22 | 18 |
| L7 | C3 (3 6 9 #) | G1 | 14 |

3

### Abu mikrojungikliai: prilituok po 3 laidus

[ ] Atlikta

1. Rask kontaktus: **C** (COM, bendras), **NO** ir **NC**. Paprastai jie užrašyti ant korpuso.
2. Jei užrašų nėra: multimetru rask porą, kuri pypsi, kai svirtelė **nepaspausta** – tai COM ir NC. Likęs kontaktas – NO.
3. Jungikliui Nr. 1 (durelės) prilituok L8, L9, L10.
4. Jungikliui Nr. 2 (užraktas) prilituok L11, L12, L13.
5. Pažymėk jungiklius „1“ ir „2“, kad nesumaišytum.

| Laidas | Kontaktas | → Kur |
| --- | --- | --- |
| Nr. 1 – durelių jutiklis |  |  |
| L8 | COM | G36 (M-Bus 4) |
| L9 | NO | 3V3 mazgas (5 žingsnis) |
| L10 | NC | GND mazgas (5 žingsnis) |
| Nr. 2 – užrakto galinė padėtis |  |  |
| L11 | COM | G25 (M-Bus 8) |
| L12 | NO | 3V3 mazgas |
| L13 | NC | GND mazgas |

4

### IR jutiklis ir servo: užmauk laidus

[ ] Atlikta

- **KY-032** turi 4 kontaktus su užrašais: GND, +, OUT, EN. Lizdų (F) galus užmauk ant GND, + ir OUT. **EN nejungiamas**, o jei ant plokštės yra trumpiklis (jumper), jį palik.
- L15 kištuko galą nukirpk – jis eis į 3V3 mazgą.
- **Servo FS90R** turi 3 laidų jungtį su lizdais. Į ją įkišk 3 M/M laidus pagal spalvas:
  - oranžinis / geltonas / baltas – signalas → L17;
  - raudonas – + → L18;
  - rudas / juodas – GND → L19.

| Laidas | Iš | → M5Stack | M-Bus Nr. |
| --- | --- | --- | --- |
| KY-032 (M/F) |  |  |  |
| L14 | OUT | G35 | 2 |
| L15 | + (VCC) | 3V3 mazgas | – |
| L16 | GND | GND | 3 |
| Servo FS90R (M/M) |  |  |  |
| L17 | signalas | G26 | 10 |
| L18 | + (raudonas) | 5V | 28 |
| L19 | GND (rudas) | GND | 1 |

5

### Padaryk 3V3 ir GND mazgus

[ ] Atlikta

M5Stack turi tik vieną 3V3 kontaktą, todėl keli laidai sujungiami į vieną „mazgą“.

1. **3V3 mazgas:** susuk L9, L12, L15 ir L20 nukirptus galus, sulituok, užmauk termovamzdelį. Iš mazgo lieka tik L20 kištukas.
2. **GND mazgas:** taip pat sujunk L10, L13 ir L21. Lieka L21 kištukas.
3. Servo ir KY-032 GND (L19, L16) eina tiesiai į atskirus M5Stack GND kontaktus – jų sujungti nereikia.

6

### Sumontuok detales į dėžutę

[ ] Atlikta

1. **Klaviatūra** – ant kurjerio pusės išorės, dvipuse juosta. Laidus L1–L7 prakišk pro 40 × 14 angą už jos.
2. **M5Stack** – iš vidaus į lizdą už 50 × 50 lango, ekranu į gatvę. Kol kas neprisuk prispaudėjo.
3. **Servo** – į servo laikiklį, ausėles prisuk M2 varžtais. Laikiklį priklijuok po lentyna dešinėje.
4. **Jungiklis Nr. 2** – virš servo, kad svirtis jį paspaustų užrakinus.
5. **Jungiklis Nr. 1** – kairėje prie priekinės plokštės, svirtelė pro plyšį turi išlįsti 1–2 mm.
6. **KY-032** – po lentyna dėžutės centre, IR diodais žemyn.
7. Laidus iš apatinio skyriaus prakišk pro lentynos angas į elektronikos skyrių (lentelė dešinėje).

| Detalė | Vieta (X, Y, Z mm) | Laidai pro |
| --- | --- | --- |
| Klaviatūra | centras X 140, Z 155 (išorėje) | anga 40 × 14 |
| M5Stack | langas X 25–75, Z 130–180 | – (jau viršuje) |
| Servo | velenas X 165, Z 75 | lentynos anga X 150–166, Y 40–48 |
| Jungiklis Nr. 2 | X 152–172, Z 90–97 | ta pati anga |
| Jungiklis Nr. 1 | X 4–14, Y 4–24, Z 48–68 | lentynos anga X 6–16, Y 20–28 |
| KY-032 | X 100, Y 100, po lentyna | lentynos anga X 92–108, Y 112–120 |
| USB-C laidas | dangtyje Ø10 | savininko pusė |

7

### Įkišk laidus į M5Stack

[ ] Atlikta

- Laidų kištukai kišami į M5Stack M-Bus lizdus. Kontaktų pavadinimai (G16, 3V3, GND…) ir numeriai – M5Stack M-Bus schemoje (nuoroda žemiau). Jei ant tavo M5Stack korpuso yra užrašų, tikrink pagal juos.
- Kišk iš eilės pagal M-Bus numerį – lentelė jau surūšiuota.
- Jei tavo M5Stack užrašuose numeriai kitokie, vadovaukis **pavadinimu** (pvz., G16), o ne numeriu.
- Kai viskas įkišta, prisuk M5Stack prispaudėją.

M-Bus numeriai pagal [M5Stack Basic v2.7 kontaktų schemą](https://docs.m5stack.com/en/core/Basic_v2.7).

| M-Bus Nr. | M5Stack | Laidas | Iš |
| --- | --- | --- | --- |
| 1 | GND | L19 | servo GND |
| 2 | G35 | L14 | KY-032 OUT |
| 3 | GND | L16 | KY-032 GND |
| 4 | G36 | L8 | jungiklis 1 COM |
| 5 | GND | L21 | GND mazgas |
| 8 | G25 | L11 | jungiklis 2 COM |
| 10 | G26 | L17 | servo signalas |
| 12 | 3V3 | L20 | 3V3 mazgas |
| 14 | G1 | L7 | klaviatūra C3 |
| 15 | G16 | L1 | klaviatūra R1 |
| 16 | G17 | L2 | klaviatūra R2 |
| 17 | G21 | L5 | klaviatūra C1 |
| 18 | G22 | L6 | klaviatūra C2 |
| 19 | G2 | L3 | klaviatūra R3 |
| 20 | G5 | L4 | klaviatūra R4 |
| 28 | 5V | L18 | servo + |

8

### Patikra prieš įjungiant

[ ] Atlikta

1. M5Stack vis dar atjungtas nuo USB.
2. Multimetru (skambinimo režimas) patikrink, kad **nepypsi**: 3V3 (12) – GND (1), 5V (28) – GND (1), 3V3 (12) – 5V (28).
3. Patikrink, kad **pypsi**: GND 1 – GND 3 – GND 5 (jie sujungti M5Stack viduje).
4. Paspausk durelių jungiklį: tarp G36 (4) ir 3V3 (12) turi pypsėti. Atleisk: tarp G36 ir GND turi pypsėti.
5. Tą patį padaryk su užrakto jungikliu (G25, 8).
6. Patikrink, ar niekur neišlindusi plika viela.

Jei 3V3 arba 5V pypsi su GND – **neįjunk**. Ieškok, kur susilietė laidai (dažniausiai mazguose).

9

### Įjunk ir išbandyk

[ ] Atlikta

1. Prijunk USB-C laidą pro dangčio skylę. M5Stack ekrane turi atsirasti „Įveskite kodą“.
2. Home Assistant ESPHome įrenginio puslapyje stebėk jutiklių būsenas.
3. **Klaviatūra:** spausk skaitmenis – jie turi atsirasti ekrane. Jei rodomi ne tie skaitmenys, sukeisti L1–L7.
4. **Durelės:** paspausk jungiklį Nr. 1 – „Durelės“ turi rodyti „uždaryta“.
5. **Užraktas:** paspausk jungiklį Nr. 2 – „Užrakinta“ turi įsijungti.
6. **Siunta:** padėk ranką po KY-032 – „Siunta dėžutėje“ turi įsijungti. Reguliuok jautrumą potenciometru.
7. **Servo:** sugeneruok kodą ir įvesk jį – servo turi pasisukti. Jei sukasi ne į tą pusę, ESPHome faile sukeisti krypčių ženklus.
8. Uždėk elektronikos dangtį.

## Visi laidai vienoje lentelėje

| Laidas | Tipas | Iš | Į | M5Stack | M-Bus Nr. |
| --- | --- | --- | --- | --- | --- |
| L1 | M/F, lituotas | klaviatūra R1 | M5Stack | G16 | 15 |
| L2 | M/F, lituotas | klaviatūra R2 | M5Stack | G17 | 16 |
| L3 | M/F, lituotas | klaviatūra R3 | M5Stack | G2 | 19 |
| L4 | M/F, lituotas | klaviatūra R4 | M5Stack | G5 | 20 |
| L5 | M/F, lituotas | klaviatūra C1 | M5Stack | G21 | 17 |
| L6 | M/F, lituotas | klaviatūra C2 | M5Stack | G22 | 18 |
| L7 | M/F, lituotas | klaviatūra C3 | M5Stack | G1 | 14 |
| L8 | M/F, lituotas | jungiklis 1 COM | M5Stack | G36 | 4 |
| L9 | M/F, lituotas | jungiklis 1 NO | 3V3 mazgas | – | – |
| L10 | M/F, lituotas | jungiklis 1 NC | GND mazgas | – | – |
| L11 | M/F, lituotas | jungiklis 2 COM | M5Stack | G25 | 8 |
| L12 | M/F, lituotas | jungiklis 2 NO | 3V3 mazgas | – | – |
| L13 | M/F, lituotas | jungiklis 2 NC | GND mazgas | – | – |
| L14 | M/F | KY-032 OUT | M5Stack | G35 | 2 |
| L15 | M/F (kištukas nukirptas) | KY-032 + | 3V3 mazgas | – | – |
| L16 | M/F | KY-032 GND | M5Stack | GND | 3 |
| L17 | M/M | servo signalas | M5Stack | G26 | 10 |
| L18 | M/M | servo + | M5Stack | 5V | 28 |
| L19 | M/M | servo GND | M5Stack | GND | 1 |
| L20 | M/F (lizdas nukirptas) | 3V3 mazgas | M5Stack | 3V3 | 12 |
| L21 | M/F (lizdas nukirptas) | GND mazgas | M5Stack | GND | 5 |