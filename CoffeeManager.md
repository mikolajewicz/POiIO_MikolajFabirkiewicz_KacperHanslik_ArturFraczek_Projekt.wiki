# Klasa CoffeeManager

Klasa CoffeeManager odpowiada za warstwę trwałości danych (zarządzanie plikami). Jest to klasa narzędziowa, która zawiera wyłącznie statyczne metody. Jej głównym zadaniem jest synchronizacja danych między plikami tekstowymi na dysku (.txt) a dynamicznymi wektorami obiektów typu TCoffee w pamięci RAM aplikacji.

Klasa unika tworzenia instancji – wszystkie operacje wywoływane są bezpośrednio na rzecz klasy, np. CoffeeManager::readFile(...).

---

### Metody statyczne i ich odpowiedzialność

#### writeDefaultCoffees(const std::string& filename)
Generuje bazowy zestaw przepisów kawowych w przypadku braku pliku konfiguracyjnego. Metoda tworzy twardo kodowane obiekty TCoffee (np. Espresso, Cappuccino, Flat White) ze standardowymi proporcjami składników i zapisuje je linia po linii do wskazanego pliku.

#### readFile(std::string filename, std::vector<TCoffee>& coffe_vector)
Odczytuje zawartość pliku tekstowego i parsuje ją do przekazanego przez referencję wektora. Metoda przetwarza plik linia po linii, wykorzystując strumień std::stringstream oraz std::getline z separatorem średnika (';'). Tekstowe wartości surowców są konwertowane na typ liczbowy przy użyciu std::stoi, po czym nowo utworzone obiekty TCoffee trafiają na koniec wektora za pomocą push_back.

#### saveVector(std::string filename, std::vector<TCoffee> coffe_vector)
Zapisuje aktualny stan całego wektora kaw do pliku tekstowego, całkowicie nadpisując jego dotychczasową zawartość. Wykorzystuje metodę save z klasy TCoffee w pętli for dla każdego elementu kolekcji.

#### ensureDefaultCoffeeFileExists(const std::string& filename)
Weryfikuje obecność pliku z domyślnymi przepisami. Jeśli próba otwarcia pliku do odczytu się nie powiedzie (plik nie istnieje), metoda automatycznie wywołuje writeDefaultCoffees, aby odbudować strukturę danych.

#### ensureFavouriteCoffeeFileExists(const std::string& filename)
Działa analogicznie do weryfikacji pliku domyślnego, lecz w przypadku braku pliku z ulubionymi przepisami użytkownika tworzy całkowicie pusty plik tekstowy gotowy na przyszłe zapisy.

#### removeCoffeeByName(std::string filename, std::vector<TCoffee>& coffe_vector, std::string coffee_name)
Realizuje usuwanie konkretnego przepisu. Przeszukuje wektor w poszukiwaniu obiektu o nazwie zgodnej z parametrem coffee_name. W przypadku dopasowania, usuwa element z wektora za pomocą metody erase(), po czym natychmiast wywołuje saveVector, aby zaktualizować dane na dysku twardym i zwraca wartość true. Jeśli kawa nie zostanie znaleziona, zwraca false.

---

### Format struktury danych pliku tekstowego
Dane w plikach przechowywane są w formacie CSV (Comma-Separated Values) z użyciem średnika jako separatora pól:

```text
espresso;50;25;0
Kawa czarna;250;25;0
Kawa biala;100;25;150