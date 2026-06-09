# Klasa SensorsModule

Klasa SensorsModule odpowiada za warstwę logiki sprzętowej i serwisowej (tzw. backend czujników). Odzwierciedla ona fizyczny stan ekspresu do kawy, na bieżąco monitorując zapasy surowców oraz poziom zapełnienia pojemnika na odpady poekstrakcyjne. 

Dzięki integracji z klasą TCoffee, moduł ten potrafi dynamicznie decydować, czy urządzenie jest w stanie bezpiecznie przygotować konkretny napój.

---

### Pola prywatne i progi krytyczne (Atrybuty)
Klasa przechowuje stany zasobów oraz stałe określające limity techniczne urządzenia:
* water_level (int) – aktualny poziom wody w zbiorniku (w mililitrach).
* beans_amount (int) – aktualna masa ziaren kawy w młynku (w gramach).
* grounds_count (int) – licznik zaparzonych kaw od momentu ostatniego czyszczenia pojemnika na fusy.
* Progi bezpieczeństwa (const int):
  * MIN_WATER = 50 – absolutne minimum wody potrzebne do uruchomienia pompy.
  * MIN_BEANS = 10 – minimalna ilość ziaren pozwalająca na pracę młynka.
  * MAX_GROUNDS = 10 – maksymalna pojemność szuflady na fusy (przy wartości 10 system zgłasza przepełnienie).

---

### Konstruktor
* SensorsModule(int initial_water, int initial_beans): Inicjalizuje ekspres z określonym poziomem startowym wody oraz kawy. Licznik fusów (grounds_count) jest automatycznie zerowany przy starcie.

---

### Metody diagnostyczne i sprawdzające (canBrew)
W klasie zastosowano mechanizm przeciążania metod w celu realizowania dwustopniowej weryfikacji:

1. canBrew(std::string& error_msg) (Sprawdzenie ogólne):
   Testuje ogólną sprawność urządzenia przed podjęciem jakichkolwiek akcji. Weryfikuje, czy poziomy nie spadły poniżej absolutnych minimów fabrycznych.
2. canBrew(std::string& error_msg, TCoffee& coffee) (Sprawdzenie przepisu):
   Najpierw wywołuje sprawdzenie ogólne, a następnie porównuje aktualne zasoby z zapotrzebowaniem konkretnej receptury przekazanej w argumencie. Chroni ekspres przed przerwaniem cyklu parzenia w połowie (np. gdy w zbiorniku jest 60ml wody, co spełnia minimum ogólne, ale wybrana kawa wymaga 150ml).

UWAGA: Jeśli test się nie powiedzie, metody zwracają false, a zmienna referencyjna error_msg przyjmuje wartość tekstową błędu ("WODA", "ZIARNA" lub "FUSY"), co pozwala na bezpośrednie zablokowanie interfejsu graficznego w klasie MainWin.

---

### Realizacja procesu parzenia
* processBrewing(TCoffee& coffee): Pobiera parametry wybranej kawy, przeprowadza ostateczny test bezpieczeństwa, a następnie dokonuje zmniejszenia poziomu wody oraz ziaren o wartości pobrane z obiektu TCoffee. Jednocześnie zwiększa licznik fusów o 1.

---

### Akcje serwisowe (Uzupełnianie zasobów)
Metody te pozwalają użytkownikowi lub serwisantowi na interakcję z urządzeniem poprzez przyciski w panelu serwisowym:
* refillWater(amount) – dolewa określoną ilość wody do zbiornika.
* refillBeans(amount) – dosypuje ziarna do młynka.
* emptyGrounds() – zeruje licznik fusów, symulując opróżnienie szuflady na odpady.
* statusCheck() – wypisuje szybki raport techniczny do konsoli.

---

## Kod źródłowy klasy

<details>
<summary><b>Rozwiń plik nagłówkowy: SensorsModule.h</b></summary>

```cpp
#pragma once
#include "TCoffee.h"
#include <string>

class SensorsModule {
private:
    int water_level;     // [ml]
    int beans_amount;    // [g]
    int grounds_count;   // [licznik kaw]

    // Progi krytyczne (Thresholds)
    const int MIN_WATER = 50;
    const int MIN_BEANS = 10;
    const int MAX_GROUNDS = 10;

public:
    SensorsModule(int initial_water, int initial_beans);

    bool canBrew(std::string& error_msg);
    bool canBrew(std::string& error_msg, TCoffee& coffee);
    void processBrewing(TCoffee& coffee);

    void refillWater(int amount);
    void refillBeans(int amount);
    void emptyGrounds();

    int getWaterLevel() const { return water_level; }
    int getBeansAmount() const { return beans_amount; }
    int getGroundsCount() const { return grounds_count; }

    // Diagnostyka
    void statusCheck();
};