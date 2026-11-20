# Podaci

Slike se **ne spremaju u Git**. Svatko ih preuzme lokalno u ove mape:

| Mapa | Sadržaj |
|---|---|
| `raw/` | Izvorni skupovi: Stanford Cars (Kaggle), po mogućnosti CompCars |
| `processed/` | Pripremljeni podaci: mapiranje model→marka, podjela train/val/test |
| `commons/` | Testni skup europskih marki s Wikimedia Commonsa, jedna podmapa po marki (`skoda/`, `volkswagen/`, …). Za svaku sliku se u `izvori.csv` upisuju izvor, autor i licenca (CC BY / CC BY-SA ili javna domena). |

Napomena: vozila se ne fotografiraju na javnim površinama, kako se ne bi obrađivali osobni podaci (registarske pločice, lica). Koriste se samo slobodno licencirane slike, a `izvori.csv` je u Gitu kako bi se autori mogli navesti u dokumentaciji.
