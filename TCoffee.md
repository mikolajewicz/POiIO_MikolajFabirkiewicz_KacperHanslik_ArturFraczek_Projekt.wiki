# 📄 Klasa TCoffee

Klasa `TCoffee` reprezentuje pojedynczy przepis (recepturę) na napój kawowy. Jest to podstawowa klasa typu **data-container** (kontener danych), która przechowuje nazwę kawy oraz dokładne proporcje składników potrzebnych do jej zaparzenia.

---

### ⚙️ Pola prywatne (Atrybuty)
Klasa bezpiecznie ukrywa cztery podstawowe parametry każdej kawy, zapobiegając niekontrolowanemu dostępowi z zewnątrz:
* `coffee_name` (`std::string`) – unikalna nazwa napoju (np. Espresso, Latte).
* `water_amount` (`int`) – objętość wody wymagana do zaparzenia (w mililitrach).
* `coffee_amount` (`int`) – masa ziaren kawy potrzebna do zmielenia (w gramach).
* `milk_amount` (`int`) – objętość mleka (w mililitrach, ustawiana na `0` dla kaw czarnych).

---

### 🛠️ Konstruktory
* **`TCoffee()` (Konstruktor domyślny):** Tworzy "pusty" obiekt kawy (nazwa jako pusty tekst, wszystkie surowce ustawione domyślnie na 0).
* **`TCoffee(std::string name, int water, int coffee, int milk)`:** Tworzy w pełni skonfigurowany obiekt kawy z gotowymi parametrami startowymi.

---

### 📥 Gettery (Pobieranie danych)
Wszystkie metody pobierające posiadają modyfikator `const`, co gwarantuje, że służą wyłącznie do odczytu danych i nie zmodyfikują stanu obiektu:
* `getName()` – zwraca nazwę kawy.
* `getWaterAmount()` – zwraca ilość wody.
* `getCoffeeAmount()` – zwraca ilość gramów kawy.
* `getMilkAmount()` – zwraca ilość mleka.

---

### 📤 Settery (Konfiguracja / Edycja)
Służą do modyfikacji parametrów napoju. Są wykorzystywane m.in. podczas edycji i personalizacji przepisów w panelu GUI aplikacji:
* `defineCoffeName(name)` – ustawia nową nazwę.
* `defineWaterAmount(amount)` – zmienia ilość wody.
* `defineCoffeeAmount(amount)` – zmienia ilość kawy.
* `defineMilkAmount(amount)` – zmienia ilość mleka.

---

### 💾 Metody operacyjne i diagnostyczne

#### `save(std::ostream& out)`
Odpowiada za formatowanie danych tekstowych podczas zapisu przepisu na dysk (używane przez `CoffeeManager`). Zapisuje parametry kawy w jednej linii, rozdzielając je średnikami:
> **Format zapisu w pliku .txt:** `NazwaKawy;woda;kawa;mleko`  
> *Przykład:* `Cappuccino;100;15;150`

#### `showCoffeeContents()`
Metoda diagnostyczna wypisująca pełny, sformatowany raport o składnikach kawy bezpośrednio do standardowego strumienia wyjściowego (`std::cout`). Przydatna na etapie testowania samego backendu w konsoli.

---

## 🔍 Kod źródłowy klasy

<details>
<summary><b>Rozwiń plik nagłówkowy: TCoffee.h</b></summary>

```cpp
#pragma once
#include <string>

class TCoffee
{
private:
	std::string coffee_name;
	int water_amount = 0;
	int coffee_amount = 0;
	int milk_amount = 0;

public:
	TCoffee();
	TCoffee(std::string name, int water, int coffee, int milk);
	
	int getWaterAmount() const;
	int getCoffeeAmount() const;
	int getMilkAmount() const;
	std::string getName() const;
	
	void save(std::ostream& out) const;

	void defineCoffeeAmount(int new_amount);
	void defineWaterAmount(int new_amount);
	void defineMilkAmount(int new_amount);
	void defineCoffeName(std::string name);

	void showCoffeeContents();
};