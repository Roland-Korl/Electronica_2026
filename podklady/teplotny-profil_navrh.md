# Návrh teplotného profilu batérie (pre výpočet životnosti)

Odhad pre zariadenia vonku v strednej Európe (Nemecko, Slovensko, nížiny), batéria v uzavretej krabici v pene. Vychádza zo všeobecných klimatických údajov (priemerná ročná teplota asi 9–10 °C, mrazy pod −10 °C len niekoľko dní ročne, letné maximá vzduchu 30–38 °C; krabica na slnku je cez deň o 10–25 K teplejšia ako vzduch, batéria v pene zmeny tlmí). **Nie je to meranie**; odporúčam teplotu na prototypoch zaznamenávať a profil neskôr spresniť.

Teplotné pásma sú rovnaké ako v tabuľke EVE (každá hodnota predstavuje okolité pásmo).

## Profil 1 – plastová krabica, čiastočne v tieni (pack A)

| Pásmo | Rozsah | Podiel času |
|---|---|---|
| −40 °C | −40 … −30 °C | 0 % |
| −20 °C | −30 … −10 °C | 2 % |
| 0 °C | −10 … +10 °C | 45 % |
| 20 °C | +10 … +30 °C | 43 % |
| 40 °C | +30 … +50 °C | 9 % |
| 60 °C | +50 … +65 °C | 1 % |
| 70 °C | nad +65 °C | 0 % |

## Profil 2 – kovová krabica na priamom slnku, pri trati (pack B, VLD2)

| Pásmo | Rozsah | Podiel času |
|---|---|---|
| −40 °C | −40 … −30 °C | 0 % |
| −20 °C | −30 … −10 °C | 3 % |
| 0 °C | −10 … +10 °C | 40 % |
| 20 °C | +10 … +30 °C | 40 % |
| 40 °C | +30 … +50 °C | 12 % |
| 60 °C | +50 … +65 °C | 4 % |
| 70 °C | nad +65 °C | 1 % |

## Dopad na životnosť (výpočet rovnakým modelom ako EVE)

Ročné samovybíjanie podľa sadzieb EVE (0,5 / 0,5 / 0,5 / 0,6 / 3,0 / 15 / 20 % pri −40 … +70 °C), plus 43,8 mAh/rok kondenzátor, využiteľná kapacita a skladovanie ako u EVE.

| | EVE profil | Profil 1 | Profil 2 |
|---|---|---|---|
| Ročné samovybíjanie | 3,34 % | **0,91 %** | **1,62 %** |
| Pack A, návrhová spotreba 438 mAh/rok | 8,31 roka | **11,4 roka** | **10,3 roka** |
| Pack A, vypočítaná spotreba 294,5 mAh/rok | 10,23 roka | 15,3 roka | 13,4 roka |
| Pack B, návrhová spotreba 3 942 mAh/rok | 3,09 roka | **3,4 roka** | **3,3 roka** |
| Pack B, vypočítaná spotreba 3 237 mAh/rok | 3,65 roka | 4,1 roka | 4,0 roka |

Pri realistickom teplotnom profile **pack A splní 10 rokov aj s rezervou na spotrebu** a pack B 3 roky s malou rezervou.

## Text pre dodávateľov (angličtina)

> Temperature profile for the lifetime calculation (our estimate for outdoor installation in Central Europe, battery inside a closed box in foam; not measured yet):
>
> | Temperature | Range | Profile 1 – Pack A (plastic box, partly shaded) | Profile 2 – Pack B (metal box in direct sun) |
> |---|---|---|---|
> | −40 °C | −40 … −30 °C | 0 % | 0 % |
> | −20 °C | −30 … −10 °C | 2 % | 3 % |
> | 0 °C | −10 … +10 °C | 45 % | 40 % |
> | 20 °C | +10 … +30 °C | 43 % | 40 % |
> | 40 °C | +30 … +50 °C | 9 % | 12 % |
> | 60 °C | +50 … +65 °C | 1 % | 4 % |
> | 70 °C | above +65 °C | 0 % | 1 % |
>
> Storage before installation: up to 1 year at about +20 °C.
