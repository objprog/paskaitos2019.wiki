# Turinys

- [Kas naujo ir svarbaus atsirado C++11 lyginant C++98/C++03?](#kas-naujo)
- [Smulkūs sintaksės patobulinimai](#sintakse)
- [Automatinis tipo nustatymas su `auto`](#auto-tipas)
- [Bendroji inicializacija ir inicializavimo sąrašai](#bendroji-inicializacija)
- [Diapazoniniai (*range-based*) for ciklai](#foreach)
- [Konstantinės išraiškos (*constexpr*)](#constexpr)

<a name="kas-naujo"/>

# Kas naujo ir svarbaus atsirado C++11 lyginant C++98/C++03?

- Bendroji initializacija
- Paprastesnė sintaksė `for`-ciklams
- Perkėlimo (move) semantika
- Unicode palaikymas
- Lambda funkcijos
- Išmaniosios rodyklės (smart pointers)
- Patobulintas (pseudo) atsitiktinių skaičių generavimas
- Patobulinti konteineriai (įskaitant, hash lenteles)
- Konstantinės išraiškos
- Variantiniai šablonai (*variadic templates*)
- Priemonės, skirtos lygiagrečiai programuoti sistemas (pvz, naudojant kelių branduolių kompiuterius)
- Reguliarių išraiškų (*regular expression*) tvarkymas

<a name="sintakse"/>

# Smulkūs, bet svarbūs sintaksės patobulinimai

- **Tarpai šabloninėse išraiškose**: Dingo reikalavimas palikti tarpą tarp skliaustų šabloninėse išraiškose: 

  ```c++
  vector<list<int> >; // OK visose C++ versijose
  vector<list<int>>;  // OK nuo C++11
  ```

- `nullptr` ir `std::nullptr_t`: C++11 atsirado naujas raktinis žodis nullptr (tipas `std::nullptr_t`, apibrėžtas `<cstddef>`) ir naudojamas vietoj 0 ar `NULL` kai rodyklė neturi reikšmės. Tai padeda išvengi klaidų situacijose, kuriose `null` rodyklė buvo interpretuojama kaip sveikas skaičius:

  ```c++
  void f(int);
  void f(void*);
  f(0);       // calls f(int)
  f(NULL);    // calls f(int) jeigu NULL is 0, neapibrėžta priešingu atveju
  f(nullptr); // calls f(void*)
  ```

<a name="auto-tipas"/>

# Automatinis tipo nustatymas su `auto`

- C++11 galima deklaruoti kintamąjį ar objektą nenurodant jo tipo:

  ```c++
  auto i = 42;  // i tipas int
  double f();
  auto d = f(); // d tipas double
  ```

- Deklaruoto su `auto` kintamojo tipas yra nustatomas iš inicializuotos reikšmės:

  ```c++
  auto i; // ERROR: negalima nustatyti i tipo
  ```

- Papildomi raktažodžiai yra leidžiami:

  ```c++
  static auto vat = 0.21;
  ```

- `auto` yra ypatingai naudingas, kai susiduriame su ilgomis išraiškomis:

  ```c++
  vector<string> v;
  auto pos = v.begin(); // pos tipas yra vector<string>::iterator
  ```
<a name="bendroji-inicializacija"/>

# Bendroji inicializacija ir inicializavimo sąrašai

- Prieš `C++11`, buvo lengva susipainioti, kaip iš tiesų reikia inicializuoti kintamąjį ar objektą. Inicializuoti galima naudojant skliaustus (), skliaustus {}, ir/arba priskyrimo operatorių =. 

- Todėl `C++11` įvedė bendrosios inicializacijos (*uniform initialization*) koncepsiją, kuri reiškia kad viskam inicializuoti galima naudoti tą pačią sintaksę panaudojant {} skliaustus: 

  ```c++
  int values[] { 1, 2, 3 };
  std::vector<int> v { 2, 3, 5, 7, 11, 13, 17 };
  ```

- Inicializavimo sąrašai (*initializer list*) atlieka taip vadinamą reikšmių inicializavimą (*value initialization*), kuris reiškia, kad kiekvienas bazinio tipo kintamasis, kuris tradiciškai yra neapibrėžtas (*undefined initial value*), yra inicializuojamas 0 (arba `nullptr`, jeigu rodyklė):

  ```c++
  int i;    // i neapibrėžta reikšmė
  int j{};  // j=0
  int* p;   // p neapibrėžta reikšmė
  int* q{}; // q = nullptr
  ```

- Pažymėtina,kad siaurinančioji (tikslumą mažinanti) inicializacija (*narrowing initializations*) yra neleidžiama naudojant {} skliaustus:

  ```c++
  int x1(5.3);    // OK, bet OUCH: x1 = 5
  int x2 = 5.3;   // OK, bet OUCH: x2 = 5
  int x3{5.0};    // ERROR: siaurinanti inicializacija
  int x4 = {5.3}; // ERROR: siaurinanti inicializacija 
  char c1{7};     // OK: šiuo atveju 7 tampa char simboliu 
  char c2{99999}; // ERROR: siaurinanti (kai 99999 netelpa į char tipą)
  std::vector<int> v1 {1, 2, 4, 5};     // OK
  std::vector<int> v2 {1, 2.3, 4, 5.6}; // ERROR: siaurinanti inic.
  ```

- Problemos, kylančios dėl kintamųjų reikšmių susiaurėjimo (kaip pvz. iš `double` į `int`, ar iš `int` į `char`) atsiranda dėl C++ suderinamumo su C kalba.

<a name="foreach"/>

# Diapazoniniai (*range-based*) for ciklai

- C++11 atsirado nauja for ciklų forma, kurioje yra perenkami visi elementai iš nurodytos srities, masyvo, kolekcijos (`foreach` analogas):

  ```c++
  for ( decl : coll ) { statement; }
  ```

  kur `decl` yra deklaracija kiekvieno elemento iš kolekcijos `coll`.

- Pvz. žemiau esantis ciklas perrenka ir atspausdina (į standartinį išvedimą `cout`) visus elementus esančius pateiktame sąraše:

  ```c++
  for ( int i : { 2, 3, 5, 7, 9, 13, 17, 19 } ) { 
      std::cout << i << std::endl;
  }
  ```

- Padauginkime kiekvieną vektoriaus `vec` elementą `elem` iš 3:

  ```c++
  std::vector<int> vec { 2, 3, 5, 7, 9, 13, 17, 19 };
  for ( auto& elem : vec ) {
      elem *= 3;
  }
  ```
- Šiuo atveju yra svarbu deklaruoti elem kaip nuorodą (*reference*); priešingu atveju `for` ciklas vyktų naudojant lokalias vektoriaus elementų kopijas (kas irgi gali būti naudinga, tik kitame kontekste).

<a name="constexpr"/>

# Konstantinės išraiškos (*constexpr*)

- **const** - nusako, kad reikšmė yra nekintanti (konstanta), ir ji gali būti inicializuota tiek kompiliavimo metu, tiek ir programos paleidimo (*run time*) metu;
- **constexpr** - nusako, kad reikšmė yra nekintanti (konstanta), ir ji privalo būti inicializuota kompiliavimo metu;

```c++
double pi = 3.1415926;
double const pi1 = pi;     // Viskas OK
double constexpr pi2 = pi; // ERROR, negalima run-time
```
