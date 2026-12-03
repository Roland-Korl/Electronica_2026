# 2026-12-03 – e-mail od Sandy Chen (EVE): výpočet životnosti, odporúčanie SPC1550A

- **Typ:** email
- **Smer:** prijaté
- **Od:** Sandy Chen, EVE Energy
- **Prílohy (tabuľky ako obrázky):** [pack B životnosť](../dokumenty/2026-12-03_EVE_packB_zivotnost.png), [pack B teplotný profil](../dokumenty/2026-12-03_EVE_packB_teplotny-profil.png), [pack B spotreba](../dokumenty/2026-12-03_EVE_packB_spotreba.png), [pack A životnosť](../dokumenty/2026-12-03_EVE_packA_zivotnost.png), [pack A teplotný profil](../dokumenty/2026-12-03_EVE_packA_teplotny-profil.png)

## Pôvodný text (originál)

> Dear Roland,
>
> When SPC1520A delivers a pulse of 0.6 A / 10 ms at -40°C, the terminal voltage drops to 3.08 V, which is below the required 3.2 V. So we recommend using SPC1550A instead; under the same operating condition, its terminal voltage is above 3.45 V. Please refer to the detail calculation as follows:
>
> Pack A: ER26500C + SPC1550A
> a) The annual power consumption for Load Profile A is 294.5 mAh. The design value used for cell selection is 438 mAh
> b) Operating temperature distribution
> c) The estimated lifetime of ER26500C+SPC1550A is 10.23 years, can meet the 8.31 years requirement.
>
> Pack B: ER34615C + SPC1550A
> a) The annual power consumption for Load Profile B is 3237.06 mAh, and the design value used for cell selection is 3942 mAh.
> b) Operating temperature distribution
> c) The estimated service life of ER34615C+SPC1550A is 3.65 years, can meet the 3.09 years requirement.
>
> PS: All our battery prices will increase by 9% from 20th Nov., 2026 due to the cancellation of export tax refund and fluctuations in the USD/CNY exchange rate
>
> Kind regards
> Sandy Chen

## Preklad do slovenčiny

> Vážený Roland,
>
> keď kondenzátor SPC1520A dodá impulz 0,6 A / 10 ms pri −40 °C, napätie na svorkách klesne na **3,08 V**, čo je pod požadovanými 3,2 V. Preto odporúčame namiesto neho **SPC1550A**; za rovnakých podmienok má napätie na svorkách **nad 3,45 V**. Podrobný výpočet:
>
> **Pack A: ER26500C + SPC1550A**
> a) Ročná spotreba pri profile záťaže A je 294,5 mAh. Návrhová hodnota pre výber článku je 438 mAh.
> b) Rozloženie prevádzkových teplôt (tabuľka).
> c) Odhadovaná životnosť ER26500C + SPC1550A je 10,23 roka, „splní požiadavku 8,31 roka".
>
> **Pack B: ER34615C + SPC1550A**
> a) Ročná spotreba pri profile záťaže B je 3 237,06 mAh, návrhová hodnota pre výber článku 3 942 mAh.
> b) Rozloženie prevádzkových teplôt (tabuľka).
> c) Odhadovaná životnosť ER34615C + SPC1550A je 3,65 roka, „splní požiadavku 3,09 roka".
>
> PS: Všetky naše ceny batérií sa od 20. 11. 2026 zvyšujú o 9 % (zrušenie vrátenia vývoznej dane, kurz USD/CNY).

## Tabuľky (preklad)

**Tabuľka 1 – spotreba prúdu, pack B (profil B):** spánok 12,5 µA trvalo = 109,50 mAh/rok; meranie prúdu 5 mA, 2 ms, každých 0,1 s = 876,00; meranie napätia 41 mA, 3 ms, každú 1 s = 1 077,48; prebudenie a zápis 40 mA, 110 ms, každých 7,2 min = 89,22; udalosti 1 mA, 30 s, každých 2,4 h = 30,42; rádio LTE-M 130 mA, 80 s, 1× denne = 1 054,44; **spolu 3 237,06 mAh/rok**.

**Tabuľka 2 – teplotný profil a ročné samovybíjanie** (rovnaký pre ER26500C aj ER34615C):

| Teplota | Ročné samovybíjanie | Podiel času v prevádzke | Podiel pri skladovaní |
|---|---|---|---|
| −40 °C | 0,5 % | 5 % | 0 |
| −20 °C | 0,5 % | 10 % | 0 |
| 0 °C | 0,5 % | 15 % | 0 |
| 20 °C | 0,6 % | 40 % | 100 % |
| 40 °C | 3,0 % | 15 % | 0 |
| 60 °C | 15,0 % | 10 % | 0 |
| 70 °C | 20,0 % | 5 % | 0 |
| **Ročné samovybíjanie** | | **3,34 %** | **0,60 %** |

Pack A: 8 500 × 3,34 % = 283,9 mAh/rok v prevádzke, 8 500 × 0,60 % = 51 mAh pri skladovaní. Pack B: 19 000 × 3,34 % = 634,6 mAh/rok, 114 mAh pri skladovaní.

**Tabuľka 4 – výpočet životnosti:**

| | Pack A (ER26500C + SPC1550A) | Pack B (ER34615C + SPC1550A) |
|---|---|---|
| Využiteľná kapacita = menovitá × 0,8 × 0,95 | 8 500 × 0,8 × 0,95 = 6 460 mAh | 19 000 × 0,8 × 0,95 = 14 440 mAh |
| Kapacita po 1 roku skladovania | 6 460 − (51 + 43,8) = 6 365 mAh | 14 440 − (114 + 43,8) = 14 282 mAh |
| Ročná spotreba ΔC1 | 294,50 mAh | 3 237,06 mAh |
| Samovybíjanie ΔC2 | 283,9 + 43,8 = 327,7 mAh/rok | 634,6 + 43,8 = 678,4 mAh/rok |
| Celková ročná spotreba | 622,2 mAh | 3 915,46 mAh |
| **Odhadovaná životnosť** | 6 365 / 622,2 = **10,23 roka** | 14 282 / 3 915,46 = **3,65 roka** |

(43,8 mAh/rok je zrejme zvodový prúd kondenzátora, 5 µA × 8 760 h; v e-maile to nie je vysvetlené.)

## Vyhodnotenie (môj výpočet a záver)

1. **SPC1520 pri −40 °C nesplní 3,2 V** (podľa EVE 3,08 V). To je dôležité aj pre Sunj (EPC1520) a Honcell (UPC1520), ktoré majú kondenzátor rovnakej veľkosti. Zariadenie sa podľa podkladov reštartuje až pod 3,0 V, takže 3,08 V by ešte fungovalo, ale bez rezervy voči špecifikácii.
2. **EVE počítalo životnosť s vypočítanou spotrebou, nie s návrhovou hodnotou s rezervou.** S návrhovou hodnotou vychádza:
   - pack A: 6 365 / (438 + 327,7) = **8,31 roka**, teda **menej ako 10 rokov**;
   - pack B: 14 282 / (3 942 + 678,4) = **3,09 roka**, teda tesne nad 3 rokmi.
   Formulácia „splní požiadavku 8,31 roka" je zavádzajúca: 8,31 roka je výsledok s rezervou, nie naša požiadavka (tá je 10 rokov).
3. **Samovybíjanie dominuje:** EVE predpokladá 15 % času pri 40 °C, 10 % pri 60 °C a 5 % pri 70 °C (spolu 3,34 % ročne). Pri packu A je samovybíjanie (283,9 mAh) takmer rovnaké ako spotreba zariadenia (294,5 mAh). Ak je skutočné rozloženie teplôt miernejšie (bežné európske počasie), životnosť bude výrazne dlhšia. Treba poslať náš reálny teplotný profil.
4. **SPC1550A je väčší** (pri Sunj EPC1550: Ø15,1 × 50,5 mm, 21 g, zvodový prúd 3 µA). Pack B s ním nemusí vojsť do 65 × 50 × 38 mm a 120 g (Sunj katalóg: ER34615H + EPC1550 = 64 × 55 × 35 mm). Treba rozmery a hmotnosti od EVE.
5. Ceny zatiaľ nie sú; od 20. 11. 2026 +9 %.
