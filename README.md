Zadanie 3 – Grafika.
Temat: Rozpoznawanie typu pojazdu: samochód osobowy, dostawczy, autobus, ciężarowy
Autor: Jan Duźniak

## Opis

- **Model:** YOLOv8n (Ultralytics), fine-tuning wag `yolov8n.pt` (COCO) na własnym zbiorze, 50 epok, `imgsz=640`, `batch=16`.
- **Dane:** [Roboflow – vehicle_detection](https://universe.roboflow.com/yolov8-cuq0c/vehicle_detection-sm2md) (CC BY 4.0), 720 zdjęć (train 502 / valid 145 / test 73). Oryginalne 17 klas scalono do 4 (np. Van → dostawczy, Truck → ciężarowy, SUV/Sedan → osobowy); poligony zamieniono na ramki.
- **Preprocessing (OpenCV):** rozmycie Gaussa 3×3 (odszumianie) → CLAHE na kanale L (kontrast) → unsharp mask (doostrzenie). Stosowany do train, valid, test i nowych zdjęć.

## Wyniki (zbiór testowy)

### Wyniki dla poszczególnych klas (mAP50-95)

| Klasa pojazdu | mAP50-95 |
|---|---:|
| Samochód osobowy | 0.806 |
| Samochód dostawczy | 0.620 |
| Autobus | 0.702 |
| Samochód ciężarowy | 0.767 |

Najlepsze wyniki model uzyskał dla samochodów osobowych.
Największe trudności wystąpiły przy rozpoznawaniu pojazdów dostawczych.
