## Zadanie 3 – Grafika.

Temat: Rozpoznawanie typu pojazdu: samochód osobowy, dostawczy, autobus, ciężarowy

Autor: Jan Duźniak

## Opis projektu
Projekt realizuje detekcję i rozpoznawanie typów pojazdów na zdjęciach z wykorzystaniem sieci neuronowej YOLOv8 oraz biblioteki OpenCV.
Model wykrywa pojazdy, zaznacza je prostokątnymi ramkami i przypisuje odpowiednie kategorie.

## Zbiór danych
W projekcie wykorzystano zbiór [Vehicle Detection – Roboflow Universe, wersja 6](https://universe.roboflow.com/yolov8-cuq0c/vehicle_detection-sm2md/dataset/6), udostępniony na licencji **CC BY 4.0**.

Zbiór zawiera 720 zdjęć:

| Podzbiór | Liczba zdjęć |
|---|---:|
| Treningowy (`train`) | 502 |
| Walidacyjny (`valid`) | 145 |
| Testowy (`test`) | 73 |
| **Łącznie** | **720** |

### Mapowanie klas

Oryginalne klasy zostały połączone w cztery kategorie:

- **Samochód osobowy:** Coupe, Crossover-car, Hatchback, SUV, Sedan-Car, car_w_trailer, minivan.
- **Dostawczy:** Van, Van-with-trailer.
- **Autobus:** bus.
- **Ciężarowy:** Truck, Utility_truck, liquid_truck, pick_w_trailer, pickup.

Klasy Motorcycle i RV zostały pominięte.

## Preprocessing obrazów

Do poprawy jakości zdjęć wykorzystano OpenCV:

1. GaussianBlur 3×3 – redukcja zakłóceń.
2. CLAHE – poprawa lokalnego kontrastu w przestrzeni LAB.
3. Unsharp Mask – wyostrzanie obrazu.

### Wyniki dla poszczególnych klas (mAP50-95)

| Klasa pojazdu | mAP50-95 |
|---|---:|
| Samochód osobowy | 0.807 |
| Samochód dostawczy | 0.648 |
| Autobus | 0.757 |
| Samochód ciężarowy | 0.792 |

Najlepsze wyniki model uzyskał dla samochodów osobowych.
Największe trudności wystąpiły przy rozpoznawaniu pojazdów dostawczych.
