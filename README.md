# Projekt R: Prepoznavanje marki automobila (CarBrandID)

Projekt R, FER, ak. god. 2026./2027.

Model dubokog učenja koji sa slike automobila prepoznaje njegovu marku. Prometne scene obrađuju se u dva stupnja:

```
slika → [YOLO detektor] → izrezani automobili → [klasifikator] → marka + sigurnost
```

## Struktura

```
data/          podaci (nisu u Gitu, vidi data/README.md)
src/
  data/        učitavanje, mapiranje model→marka, DataLoader, augmentacije
  models/      CNN (ResNet/EfficientNet) i ViT/DeiT, skripte za treniranje
  evaluation/  zajednička evaluacijska skripta, Grad-CAM
  detection/   YOLO detekcija i end-to-end pipeline
  app/         demo aplikacija (Gradio)
notebooks/     eksperimenti i analize
configs/       postavke eksperimenata
checkpoints/   spremljene težine modela (nisu u Gitu)
results/       metrike, grafovi, matrice zabune (nisu u Gitu)
docs/          plan projekta i tehnička dokumentacija
```

## Podjela posla

| | Ivan Jović | Antonio Nović |
|---|---|---|
| Podaci | skupovi, mapiranje, DataLoader | testni skup europskih marki (Wikimedia Commons) |
| Modeli | CNN (ResNet/EfficientNet) | ViT/DeiT, hiperparametri |
| Sustav | YOLO, end-to-end pipeline | evaluacija, Grad-CAM |
| Završno | integracija | demo aplikacija |

## Pokretanje

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Pravila rada

- Svatko radi na svojoj grani (`feature/...`) i otvara pull request; drugi ga pregleda prije spajanja u `main`.
- Podatke i težine modela ne commitati.
- Rokovi: prva verzija plana 20. 11. 2026., primopredaja 29. 1. 2027.
