# Turinys

- [Konteinerių tipai](#tipai)
- [`std::vector` vs C-array](#vector-vs-array)
- [Dinaminė atmintis C priemonėmis: `new` ir `delete`](#dinamine-atmintis-C)
- [Automatinis STL konteinerių augimas](#automatinis-stl-augimas)
- [Keturios svarbios STL konteinerių funkcijos](#4-stl-funkcijos)
  - [`size()`](#4-stl-funkcijos)
  - [`capacity()`](#capacity)
  - [`resize()`](#resize)
  - [`reserve()`](#reserve)
- [`std::vector` vs C-array spartos analizė](#vector-vs-array-benchmark)
- [C++ konteinerių naudojimas C API](#C-api)
- [`std::array()`](#std-array)

<a name="tipai"/>

# Konteinerių tipai

- C++ standartinė (šablonų) biblioteka [STL](https://en.wikipedia.org/wiki/Standard_Template_Library) turi paruošusi daugiau nei tuziną skirtingų konteinerių tipų, kurie gali būti naudojami skirtingose situacijose. 
- Galima išskirti tris pagrindines konteinerių kategorijas: 
   - **sekos konteineriai** (_sequence containers_) yra tokie, kuriose išlaikoma elementų tvarka konteineryje. Šipo tipo konteinerių išskirtinė charakteristika yra tai, kad galite pasirinkti, kur įterpti (_insert'inti_) konkretų elementą. Natūralus tokio konteinerio pavyzdys yra masyvas, kurio elementai yra tokioje tvarkoje, kokia juos įterpėte.
     - [std::vector](http://en.cppreference.com/w/cpp/container/vector)
     - [std::deque](http://en.cppreference.com/w/cpp/container/deque)
     - [std::array](http://en.cppreference.com/w/cpp/container/array)
     - [std::list](http://en.cppreference.com/w/cpp/container/list)
     - [std::forward_list](http://en.cppreference.com/w/cpp/container/forward_list)
     - [std::basic_string](http://en.cppreference.com/w/cpp/string/basic_string)
   - **asociaciatyvūs konteineriai** (_associative containers_) yra tokie, kurie automatiškai rūšiuoja jų įvestis metu, t.y., kai šie elementai yra įterpiami į konteinerį. Pagal numatytuosius nustatymus asociatyvūs konteineriai palygina elementus naudodami operatorių - `operator<`.
     - [std::set](http://en.cppreference.com/w/cpp/container/set)
     - [std::multiset](http://en.cppreference.com/w/cpp/container/multiset)
     - [std::map](http://en.cppreference.com/w/cpp/container/map)
     - [std::multimap](http://en.cppreference.com/w/cpp/container/multimap)
   - **konteineriai adapteriai** (_container adapters_) yra specialūs adaptuoti konteineriai, skirti tam tikro tipo uždaviniams atlikti efektyviai. Įdomi šio tipo konteinerių ypatybė yra tai, kad galite pasirinkti, kurį sekos tipo konteinerį norite naudoti kaip jų realizacijos pagrindą.
     - [std::stack](http://en.cppreference.com/w/cpp/container/stack)
     - [std::queue](http://en.cppreference.com/w/cpp/container/queue)
     - [std::priority_queue](https://en.cppreference.com/w/cpp/container/priority_queue)

# std::vector vs C-array

<a name="vector-vs-array"/>

- `vector` struktūra:
  ![original](img/vector.png)
- C-array (o taip pat ir nuo `C++11`: `std::array`) struktūra: 
  ![original](img/array.png)

# Dinaminė atmintis C priemonėmis: `new` ir `delete`

<a name="dinamine-atmintis-C"/>

- Naudodami `new`, prisiimate šias atsakomybes:
  - Vėliau atlaisvinsite išskirtą atmintį (su `delete`) arba įvyks išteklių švaistymas.
  - Teisinga `delete` forma yra naudojama. Jeigu buvo išskirta vietos vienam objektui -`delete`, o jeigu grupei (masyvui) -  `delete []`. 
- Neteisingos `delete` formos naudojimas lems neapibrėžtą (__undefined__) rezultatą.
- Būti tikriems, kad `delete` naudojamas __tik vieną kartą__. Jei panaudosite daugiau nei vieną kartą, rezultatas bus neapibrėžtas.
- Todėl, kai tik ruošiatės dinamiškai išskirti atmintį (`new T [...]`), (beveik) visuomet reiktų rinktis vektorių (`vector`) ar eilutę (`string`).

# Automatinis STL konteinerių augimas

<a name="automatinis-stl-augimas"/>

Vienas iš nuostabiausių dalykų apie STL konteinerius yra tai, kad jie automatiškai auga iki jų maksimalaus dydžio `max_size()`:

```cpp
#include <iostream>
#include <vector>
int main() {
    std::vector<int> v;
    std::cout << "Maksimalus 'vector' dydis: " << v.max_size() << "\n";
}
```

```
Maksimalus 'vector' dydis: 4611686018427387903
```

**Konteinerių automatinis augimas apima:**

1. Naujo atminties bloko, kuris yra nuo 1.5 iki 2 kartų didesnis už ankstesnį, išskyrimas.
2. Visų elementų iš senosios atminties talpyklos kopijavimas į naują atmintį (talpyklą).
3. Senoje atmintyje esančių elementų sunaikinimas.
4. Senos atminties atlaisvinimas.

Šie 4 žingsniai (*allocation*, *copying*, *deallocation*, ir *destruction*) yra __"brangūs"__. Dar daugiau, kiekvieną kartą, kai šie veiksmai įvyksta, visi iteratoriai (`iterator`), rodyklės (`pointer`) ir nuorodos (`reference`) į vektorių (ar eilutę) tampa neteisingi! Todėl būtina žinoti strategijas, kaip to išvengti.

# Keturios STL konteinerių funkcijos

## `size()` funkcija

<a name="4-stl-funkcijos"/>

__1.__ `size()` nurodo, kiek elementų yra konteineryje, tačiau nenurodo, kiek atminties išskirta jiems.

```cpp
#include <vector>
#include <iostream>
int main() { 
    std::vector<int> vi {1, 3, 5, 7, 9};
    std::cout << "vi turi " << vi.size() << " elementus.\n";
}
```

```
Rezultatas:
vi turi 5 elementus.
```

## `capacity()` funkcija

<a name="capacity"/>


__2.__ `capacity()` nurodo, konteinerio talpą, t.y., kiek elementų telpa išskirtame atminties bloke.
  - Norit gauti, kiek laisvos atminties turi vektorius/eilutė, reikia:  `capacity()` - `size()`.
  - Jei `capacity()` == `size()`, konteineryje nėra daugiau tuščios vietos ir kitas įterpimas (`push_back()`, `insert()`) reikalaus atminties perskirstymo.

## `capacity()` pavyzdys

```cpp
#include <vector>
#include <iostream>
int main() { 
    std::vector<int> vi {1, 3, 5, 7, 9};
    std::cout << "vi talpa yra " << vi.capacity() << " elementai.\n";
    vi.push_back(11);
    std::cout << "vi talpa po push_back() yra " << vi.capacity() << " elementai.\n";
}
```

```
Rezultatas:
vi talpa yra 5 elementai.
vi talpa po push_back() yra 10 elementai
```

## `resize()` funkcija

<a name="resize"/>

 __3.__ `resize(Container::size_type n)` konteinerio dydis tampa _n_ elementų, t.y., `size() = n`.
  - Jei _n_ mažesnis negu dabartinis konteinerio dydis, __pabaigos elementai bus sunaikinti__!
  - Jei _n_ didesnis nei dabartinis konteinerio dydis, nauji (*default*) elementai bus įtraukti į konteinerio pabaigą.
  - Jei _n_ didesnis už konteinerio talpą, __atminties perskirstymas įvyks__ prieš įtraukiant elementus.

Tolesniems pavyzdžiams susikurkime pagalbinį (skirtą konteinerio elementų ir jo charakteristikų spausdinimui): `mano_funkcijos.h`failą:

```cpp
#ifndef MANO_FUNKCIJOS_H
#define MANO_FUNKCIJOS_H

#include <iostream>
#include <vector>
using std::cout; using std::endl; using std::vector;
// Atspausdinti konteinerio (coll) elementus
void printElements(const vector<int>& coll) {
	cout << "coll = { ";
 	for (const auto& elem : coll) {
 		cout << elem << " ";
 	}
 	cout << "}\n";
}
// Atspausdinti konteinerio statistika
void printStats(const vector<int>& coll) {
	cout << "size() = " 	 << coll.size()     << " \n";
	cout << "capacity() = " << coll.capacity() << " \n"; 
} 
#endif
```

## `resize()` pavyzdys

```cpp
#include "mano_funkcijos.h"
int main() {
    std::vector<int> c = {1, 2, 3};
    printElements(c);
    printStats(c);
    c.resize(5);
    std::cout << "Po resize() iki 5: \n";
    printElements(c);
    printStats(c);
    c.resize(2);
    std::cout << "Po resize() iki 2: \n";
    printElements(c);
    printStats(c);
}
```

```
Pradžioje:    coll = { 1 2 3 },     size() = 3, capacity() = 3
Po resize(5): coll = { 1 2 3 0 0 }, size() = 5, capacity() = 6
Po resize(2): coll = { 1 2 },       size() = 2, capacity() = 6
```

## `reserve()` funkcija

<a name="reserve"/>

 __4.__ `reserve(Container::size_type n)` padidina konteinerio **talpą** iki _n_, kai `n > capacity()`.
  - Jei `n < capacity()`, `std::vector` tipo konteineriai ignoruoja, bet `std::string` gali sumažinti talpą iki `max{size(), n}`, tačiau paties `string` dydis nesikeičia.
  - `reserve()` niekada nekeičia elementų konteineryje skaičiaus (`size()`).


## Svarbus skirtumas tarp `resize()` ir `reserve()` funkcijų

- `resize()` - **inicializuoja** vektoriaus elementus:

```cpp
std::vector<int> vi;
vi.resize(4);
std::cout << "vi[0] = " << vi[0]; // Viskas OK: vi[0] = 0
```
- `reserve()` - išskiria vietos, bet **neinicializuoja** reikšmių!:

```cpp
std::vector<int> vi;
vi.reserve(4);
std::cout << "vi[0] = " << vi[0]; // Undefined rezultatas
```

## `reserve()` pavyzdys

```cpp
#include "mano_funkcijos.h"
int main() {
    std::vector<int> c = {1, 2, 3};
    printElements(c);
    printStats(c);
    c.reserve(5);
    std::cout << "Po reserve() iki 5: \n";
    printElements(c);
    printStats(c);
    c.reserve(2);
    std::cout << "Po reserve() iki 2: \n";
    printElements(c);
    printStats(c);
}
```

```
Pradžioje:     coll = { 1 2 3 }, size() = 3, capacity() = 3
Po reserve(5): coll = { 1 2 3 }, size() = 3, capacity() = 5
Po reserve(2): coll = { 1 2 3 }, size() = 3, capacity() = 5
```

## `reserve()` - tai sparta!

Reikia visada naudoti `reserve()` kai elementų skaičius žinomas iš anksto. 

Todėl vietoj šio kodo:

```cpp
vector<int> v;
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
```

Kur matome, kad jei `capacity()` auga dvigubai (x2), tai vykdant tą programą 4 brangūs žingsniai (atminties perskirstymas ) yra atliekami 11 kartų: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024 ! 

Vietoj to, reiktų naudoti `reserve()`:

```cpp
vector<int> v;
v.reserve(1000); // rezervuojame 1000 elem.
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
```

Čia atminties perskirstymas neatliekamas ne karto!

Jei nežinome elem. skaičiaus, galime naudoti strategiją rezervuojant "_pakankamai daug_" talpos: 

```cpp
vector<int> v;
v.reserve(2000);
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
printStats(v);
```

```
Rezultatas:
size() = 1000
capacity() = 2000
```

## `shrink_to_fit()` funkcija

- Kai visi pageidauti elementai įtraukti, galime atlaisvinti talpos (*capacity*) perteklių:

```cpp
vector<int> v;
v.reserve(2000); // capacity = 2000
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
v.shrink_to_fit();  // Nuo C++11
printStats(v);
```

```
Rezultatas:
size() = 1000
capacity() = 1000
```

## `swap()` triukas (`C++03/C++98`)

```cpp
vector<int> v;
v.reserve(2000);
for (int i = 1; i <= 1000; ++i) {
	v.push_back(i);
}
vector<int>(v.begin(), v.end()).swap(v);  // C++03 `versija` shrink_to_fit
printStats(v);
```

```
Rezultatas:
size() = 1000
capacity() = 1000
```

<a name="vector-vs-array-benchmark"/>

# `std::vector` vs C-array spartos analizė

Čia pateikiame programinį kodą (*source code*) skirta palyginti programos veikimo spartą naudojant `std::vector` ir C-array struktūras. Scenarijus parinktas labai palankus C-array, t.y. išskiriame tam tikra skaičių (`dim*dim`) `StudentasInfo` objektų, juos visus inicializuojame, po to sunaikiname ir tą patį "darbą" pakartojame (`dim`) kartų. Išsamesni komentarai ir analizė paskaitos metu.

```c++
#include <chrono>
#include <iostream>
#include <string>
#include <vector>

using std::cout;
using std::endl;
using std::string;
using std::vector;

const size_t dim = 100;  // Dimensija (dydis)

// Struktura skirta saugoti informacija apie studentus 
struct StudentuInfo {
  string vardas;
  double egzaminas;
  double nDVidurkis;
  void info() {  // Atspausdina info apie studenta
  	cout << "Vardas: "     << vardas << endl;
  	cout << "egzaminas: "  << egzaminas << endl;
  	cout << "nDVidurkis: " << nDVidurkis << endl;
  }
};

void Array() {
  for (size_t i = 0; i < dim; ++i) {
    StudentuInfo* studentai = new StudentuInfo[dim * dim];
    for (size_t j = 0; j < dim * dim; ++j) {
      studentai[j].vardas     = "Vardas " + std::to_string(i*dim*dim+j);  // C++11: std::to_string
      studentai[j].egzaminas  = i*j % 10;
      studentai[j].nDVidurkis = 2*j*j % 10;
    }
    // studentai[dim*dim-1].info(); // Atspausdiname info (jei reikia)
    delete[] studentai;
  }
}

void Vector() {
  for (size_t i = 0; i < dim; ++i) {
	  vector<StudentuInfo> studentai;
    studentai.resize(dim * dim);
    // studentai.reserve(dim * dim); // Ar galime cia reserve?
    for (size_t j = 0; j < dim * dim; ++j) {
      studentai[j].vardas     = "Vardas " + std::to_string(i*dim*dim+j);  // C++11: std::to_string
      studentai[j].egzaminas  = i*j % 10;
      studentai[j].nDVidurkis = 2*i*j % 10;
    }
	  // studentai[dim*dim-1].info(); // Atspausdiname info (jei reikia)
  }
}

void VectorPushBack() {
  for (size_t i = 0; i < dim; ++i) {
	  vector<StudentuInfo> studentai;
    studentai.reserve(dim * dim);
    StudentuInfo studentas;
    for (size_t j = 0; j < dim * dim; ++j) {
      studentas.vardas     = "Vardas " + std::to_string(i*dim*dim+j);  // C++11: std::to_string
      studentas.egzaminas  = i*j % 10;
      studentas.nDVidurkis = 2*j*j % 10;
      studentai.push_back(studentas);
    }
    // studentai[dim*dim-1].info(); // Atspausdiname info (jei reikia)
  }
}

int main() {
	// Testuojame native C-array spartą
  auto start = std::chrono::high_resolution_clock::now();  // Paleisti laiko matavimą
  Array();
  auto end = std::chrono::high_resolution_clock::now();    // Stabdyti laiko matavimą
  std::chrono::duration<double> diff = end-start;          // O kas jeigu ir čia auto?
  cout << "Array() užtruko: " << diff.count() << " s\n";

  // Testuojame vector spartą naudojant resize() ir indeksus (C-array inicializavimo logika)
  auto start2 = std::chrono::high_resolution_clock::now();  // Paleisti laiko matavimą
  Vector();
  auto end2 = std::chrono::high_resolution_clock::now();    // Stabdyti laiko matavimą
  std::chrono::duration<double> diff2 = end2-start2;
  cout << "Vector() užtruko: " << diff2.count() << " s\n";

  // Testuojame vector spartą naudojant reserve() ir push_back()
  auto start3 = std::chrono::high_resolution_clock::now();  // Paleisti laiko matavimą
  VectorPushBack();
  auto end3 = std::chrono::high_resolution_clock::now();    // Stabdyti laiko matavimą
  std::chrono::duration<double> diff3 = end3-start3;
  cout << "VectorPushBack() užtruko: " << diff3.count() << " s\n";

  return 0;
}
```



<a name="C-api"/>

# C++ konteinerių naudojimas C API

Kai turime `std` vektorių:

```cpp
vector<int> v;
```

tai `v[0]` yra nulinio *v* elemento nuoroda (_reference_), o `&v[0]` - rodyklė (_pointer_) į tą elementą. Vektoriaus elementai saugomi vientisame atminties bloke (kaip ir `C-array`), todėl norint perduoti `std` vektorių į `C API` funkciją, pvz. tokią:

 ```cpp
 void oldFunc(const int* pInt, size_t nEl);
 ```

Į ją kreipiamės tokiu būdu:

```cpp
oldFunc(&v[0], v.size());
```

Vienintelė problema jei __v__ tuščias (`v.size() = 0`). Tuomet `&v[0]` yra rodyklę į tai kas neegzistuoja! - ko pasekoje gaunamas neapibrėžtas (__undefined__) rezultatas. Tokiu atveju reiktų:


```cpp
if (!v.empty()) { 
  oldFunc(&v[0], v.size());
}
```

- Tačiau šis būdas netinka vietoj `std::vector` naudojant `std::string`, nes:
   - nėra garantijos, kad `string` elementai yra saugomi vientisame atminties bloke.
    - nėra garantijos, kad `string` užsibaigia `null` ('\0') simboliu.
 - Tam tikslui reikia naudoti funkciją `.c_str()`, kuri grąžina `const char*` tipo rodyklę, rodančią į C-stiliaus eilutę.

Todėl jei C stiliaus programos kontekste:

 ```cpp
 std::string s = "Tekstas";
 void oldFunc(const char* pString);
 ```

Tuomet į `oldFunc()` `string` kintamojo turinį perduodame:

  ```c++
 oldFunc(s.c_str());
  ```

Tai veikia, nei jei `string` yra nulinio dydžio!

Dar kartą pažiūrėkime į šias dvi persidengiančių (_overloaded_) funkcijų deklaracijas:

 ```cpp
 void oldFunc(const int *pInt, size_t nEl);
 void oldFunc(const char *pString);
 ```

Abiem atvejais perduodamos rodyklės į `const` rodykles. Tokiu atveju vektoriaus ar eilutės duomenys galės būti tik skaitomi - tai yra saugu ir būtent tai ko mums reikia!.

__Kas nutiktų jei leistume modifikuoti__?


# Iteratoriai: `v.begin()` ir `v.end()`

`v.begin()` ir `v.end()` grąžina iteratorius ("rodykles") į pirmąjį ir vieną po paskutinio *v* elementus.

![original](img/range-begin-end.png)

Atspausdinkime vektoriaus elementus naudojant iteratorius:


```cpp
// vector::begin/end C++98/C++03 versija
#include <iostream>
#include <vector>
int main () {
  std::vector<int> v;
  for (int i=1; i<=5; ++i) 
    v.push_back(i);
  std::cout << "v susideda iš:";
  for (std::vector<int>::iterator it = v.begin() ; it != v.end(); ++it)
    std::cout << ' ' << *it;
  return 0;
}
```

```
v susideda iš: 1 2 3 4 5
```

Atspausdinkime vektoriaus elementus naudojant C++11 atsiradusį `auto`:

```cpp
// vector::begin/end C++11 versija
#include <iostream>
#include <vector>
int main () {
  std::vector<int> v {1, 2, 3, 4, 5};
  std::cout << "v susideda iš:";
  for (auto it = v.begin() ; it != v.end(); ++it)
    std::cout << ' ' << *it;
  return 0;
}
```

```
myVector susideda iš: 1 2 3 4 5
```

Galiausiai, atspausdinkime vektoriaus elementus naudojant C++11 atsiradusį `auto` ir naują ciklo **for** variantą "foreach":


```cpp
// vector::begin/end C++11 versija naudojant `foreach
#include <iostream>
#include <vector>
int main () {
  std::vector<int> v {1, 2, 3, 4, 5};
  std::cout << "v susideda iš: ";
  for (const auto&  el : v )
    std::cout << el << ' ';
  return 0;
}
```

```
myVector susideda iš: 1 2 3 4 5
```

# Ar galime naudoti `v.begin()` vietoj &v[0]?

```cpp
#include <iostream>
#include <vector>
int main () {
  std::vector<int> v {1, 2, 3, 4, 5};
  std::cout << "v.begin() = " << v.begin() << std::endl;
}
```

```
error: no match for 'operator<<' (operand types are 'std::basic_ostream<char>' and 'std::vector<int>::iterator')
   std::cout << "v.begin() = " << v.begin() << std::endl;
```

`begin()` - iteratorius, todėl `v.begin() != &v[0]`.

```cpp
#include <iostream>
#include <vector>
int main () {
  std::vector<int> v {1, 2, 3, 4, 5};
  std::cout << "v[0] = " << v[0] << std::endl;
  std::cout << "*v.begin() = " << *v.begin() << std::endl;
  std::cout << "&v[0] = " << &v[0] << std::endl;
  std::cout << "&*v.begin() = " << &*v.begin() << std::endl;
}
```

```c++
v[0] = 1
*v.begin() = 1
&v[0] = 0xd80c20
&*v.begin() = 0xd80c20
```

Todėl `&v[0]` analogas naudojant `begin()` yra `&*v.begin()`.

<a name="std-array"/>

# std::array

Nuo `TR1` C++ standartinė biblioteka turi C-array apvalkalą (_wrapper_) statiniams masyvams.

Norint juos naudoti, reikia `<array>` header'io:

```cpp
#include <array>
```

# `std::array` inicializavimas

Naudoja neįprastą (du parametrai) inicializavimo sintaksę:

```cpp
std::array<int,5> x = {1, 3, 5, 7, 9};
```

Tokia inicializacija negalima:

```cpp
std::array<int,5> x; // OOPS: x reikšmės undefined
```

Tačiau:

```cpp
std::array<int,5> x = {}; // Vikas OK: visi elementai = 0 (int()) 
```



<!--- 
Pavadinimas    |    Tipas      |   Aprašymas |
| ------------- |---------------| ------------- |
 vector         | Nuoseklus     | Dynamic array
 deque          | Nuoseklus     | Double-ended queue
 list           | Nuoseklus     | Linear list
 map            | Associative   | Collection of key/value pairs in which each key is associated with exactly one 
 value
 multimap       | Associative   | Collection of key/value pairs in which each key may be associated with more than one value
 multiset       | Associative   | Collection in which each element is not necessarily unique
 priority_queue | Adaptor       | Priority queue
 queue          | Adaptor       | Queue
 set            | Associative   | Collection in which each element is unique
 stack          | Adaptor       | Stack
-->