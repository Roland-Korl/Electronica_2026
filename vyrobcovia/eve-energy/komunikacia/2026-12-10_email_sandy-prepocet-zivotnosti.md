# 2026-12-10 – e-mail od Sandy Chen (EVE): prepočet životnosti s naším teplotným profilom

- **Typ:** email
- **Smer:** prijaté
- **Od:** Sandy Chen, EVE Energy
- **Prílohy:** [pack A teplotný profil](../dokumenty/2026-12-10_EVE_packA_teplotny-profil_novy.png), [pack A životnosť](../dokumenty/2026-12-10_EVE_packA_zivotnost_nova.png), [pack B teplotný profil](../dokumenty/2026-12-10_EVE_packB_teplotny-profil_novy.png)

## Pôvodný text (originál)

> Hi Roland,
>
> According to the latest power profile, please refer to the updated evaluation as below:
>
> PACK A: ER26500C + SPC1550A
> a) Annual power consumption for Load profile A: 294.5 mAh.
> b) Operating temperature profile for Pack A
> c) Estimated service lifetime of ER26500C + SPC1550A: 15.31 years, which can meet the 11.38 years lifetime requirement.
>
> Pack B: ER34615C + SPC1550A
> a) Annual power consumption for Load profile B: 3237.06 mAh.
> b) Operating temperature profile for Pack B
> c) Estimated service life of ER34615C + SPC1550A: 3.98 years, which can meet the service lifetime requirement of 3.33 years.
>
> Note: The leakage current of SPC1550A is 5 µA, which equals an annual leakage of 43.8 mAh.
>
> Please confirm if it's good to proceed, I will provide the quotation accordingly after receiving your feedback.
>
> PS: All our battery prices will increase by 9% from 20th Nov., 2026 due to the cancellation of export tax refund and fluctuations in the USD/CNY exchange rate
>
> Kind regards
> Sandy Chen

## Preklad do slovenčiny

> Dobrý deň, Roland,
>
> podľa najnovšieho profilu posielam aktualizované vyhodnotenie:
>
> **Pack A: ER26500C + SPC1550A** – ročná spotreba pri profile A 294,5 mAh; teplotný profil pre pack A (tabuľka); odhadovaná životnosť **15,31 roka**, čo splní „požiadavku 11,38 roka".
>
> **Pack B: ER34615C + SPC1550A** – ročná spotreba pri profile B 3 237,06 mAh; teplotný profil pre pack B (tabuľka); odhadovaná životnosť **3,98 roka**, čo splní „požiadavku 3,33 roka".
>
> Poznámka: zvodový prúd SPC1550A je **5 µA**, teda 43,8 mAh ročne.
>
> Potvrďte, prosím, či môžeme pokračovať; po vašej odpovedi pošlem cenovú ponuku.
>
> PS: ceny od 20. 11. 2026 +9 %.

## Tabuľky

Teplotné profily sú presne podľa nášho návrhu ([teplotný profil](../../../podklady/teplotny-profil_navrh.md)): pack A 0 / 2 / 45 / 43 / 9 / 1 / 0 %, ročné samovybíjanie 0,91 % (77,35 mAh); pack B 0 / 3 / 40 / 40 / 12 / 4 / 1 %, samovybíjanie 1,62 % (307,8 mAh). Výpočet pack A: 6 365 / (294,5 + 77,35 + 43,8) = 15,31 roka.

## Vyhodnotenie (môj záver)

- Výsledky sedia s mojím výpočtom: **s návrhovou hodnotou (s rezervou) pack A 11,38 roka, pack B 3,33 roka**; s vypočítanou spotrebou 15,31 a 3,98 roka. „Požiadavka 11,38 / 3,33 roka" v e-maile znamená výsledok s rezervou.
- **Oba packy so SPC1550A splnia požiadavky** (10 rokov a 3 roky) aj s rezervou na spotrebu, pri predpoklade nášho teplotného profilu.
- Zvodový prúd SPC1550A potvrdený: 5 µA.
- **Stále chýbajú rozmery a hmotnosti packov so SPC1550A** (pýtali sme sa 3. 12.). Pri packu B je to kritické (65 × 50 × 38 mm, 120 g).
