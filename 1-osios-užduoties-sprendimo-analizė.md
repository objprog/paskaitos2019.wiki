# 1-osios užduoties sprendimo analizė

# Turinys


- [Versijos (v0.1) analizė](#versijos-0.1-analize)
- [Versijos (v0.2) analizė](#versijos-0.2-analize)
- [Versijos (v1.0) analizė](#versijos-1.0-analize)

<a name="versijos-0.1-analize"/>

# Versijos (v0.1) analizė

Daugelis `C++` priemonių, pvz., įvesties ir išvesties valdymas (__input-output__), yra standartinės bibliotekos (__standard library__), o ne pagrindinės kalbos (__core language__) dalis. Šis skirtumas yra svarbus, nes pagrindinė kalba yra visada prieinama, tačiau norint naudoti standartinės bibliotekos dalis, turime to paprašyti naudojant `#include`:

```cpp
#include <iostream>
#include <string>
```

Čia `include <iostream>` direktyva kreipiasi į standartinės bibliotekos antraštę (__standard header__). Pavyzdžiui, reiškinys: 

```c++
std::cout << "Koks Jūsų vardas: ";
```

naudoja standartinės bibliotekos išvesties operatorių `<<`, tam kad parašyti __"Koks Jūsų vardas: "__ į standartinę išvestį. Kintamojo vardo pradžioje esantis `std::`  pažymi, kad naudojamas vardas (`cout`) yra deklaruotas `iostream` header’yje, vardų srityje (__namespace__), pavadintoje `std`. Galiausiai `std::cout` reiškia standartinį išvesties srautą. Tai `C++` realizacija, kurios pagalba išvedame informaciją į išorinį šaltinį (pvz. monitorių).

## Versijos (v0.1) realizacija

```c++
// Įrėmina sveikinimą pagal vartotojo vardą
#include <iostream>
#include <string>

int main() {
  // paprašome prisistatyti
  std::cout << "Koks Jūsų vardas: ";
  // nuskaitome vardą į kintamąjį `vardas`
  std::string vardas;
  std::cin >> vardas;
  // sudarome sveikinimo tekstą - vidurinė (trečioji) eilutė
  const std::string sveikinimas = "Sveikas, " + vardas + "!";
  // sudarome tarpus pagal pasisveikinimą
  const std::string tarpai(sveikinimas.size(), ' ');
  // sudarome antrą ir ketvirtą eilutes
  const std::string antra = "* " + tarpai + " *";
  // sudarome pirmą ir penktą eilutes
  const std::string pirma(antra.size(), '*');
  // atspausdiname visas eilutes reikiama tvarka
  std::cout << std::endl;
  std::cout << pirma << std::endl;
  std::cout << antra << std::endl;
  std::cout << "* "  << sveikinimas << " *" << std::endl;
  std::cout << antra << std::endl;
  std::cout << pirma << std::endl;
  return 0;
}
```

<a name="versijos-0.2-analize"/>

# Versijos (v0.2) analizė

Vienintelis `v0.2` skirtumas lyginant su versija `v0.1` yra vietoj reiškinio:

```c++
const std::string sveikinimas = "Sveikas, " + vardas + "!";
```

Turime sąlyginį __if__, kuris šiuo atveju pagal paskutinę raidę atpažįsta lytį:

```cpp
std::string sveikinimas;
if (vardas.back() == 's') {  // .back() nuo C++11
    sveikinimas = "Sveikas, " + vardas + "!";
} else {
    sveikinimas = "Sveika, " + vardas + "!";
}
```

- Pirmiausiai pastebime, kad kintamasis `sveikinimas` turi būti ne __const__ ir deklaruotas prieš __if__ ciklą.

- Nuo `C++11` standarto galima naudoti `back()` funkciją norint gauti paskutinį `string` tipo kintamojo (šiuo atveju kintamojo `vardas`) elementą:

  ```c++
  char ch = vardas.back();
  ```

- `C++03` standarte `std::string::back()` funkcijos nėra,tačiau tą patį rezultatą galima gauti atliekant atvirštinio pradžios įteratoriaus (*reverse iterator*) gaunamo iš `rbegin()` dereferencing’ą:

  ```c++
  char ch = *vardas.rbegin();
  ```

  

## Versijos (v0.2) realizacija

```c++
// Įrėmina sveikinimą pagal vartotojo vardą
#include <iostream>
#include <string>

int main() {
  // paprašome prisistatyti
  std::cout << "Koks Jūsų vardas: ";
  // nuskaitome vardą į kintamąjį `vardas`
  std::string vardas;
  std::cin >> vardas;
  // sudarome sveikinimo tekstą - vidurinė (trečioji) eilutė
  std::string sveikinimas;
  if (vardas.back() == 's') {  // .back() nuo C++11
    sveikinimas = "Sveikas, " + vardas + "!";
  } else {
    sveikinimas = "Sveika, " + vardas + "!";
  }
  /*
    Likusioji dalis analogiška, kaip ir v0.1
  */
}
```



<a name="versijos-1.0-analize"/>

# Versijos (v1.0) analizė

Pradėkime nuo to, ko mums nereikia modifikuoti iš jau turimos versijos `(v0.2)`:

```c++
// Įrėmina sveikinimą pagal vartotojo vardą
#include <iostream>
#include <string>

int main()
{
    std::cout << "Koks Jūsų vardas: ";  // paprašome prisistatyti
    std::string vardas;
    std::cin >> vardas;  // nuskaitome vardą
    // sudarome sveikinimo tekstą - vidurinė (trečioji) eilutė
  	std::string sveikinimas;
  	if (vardas.back() == 's') {  // .back() nuo C++11
    	sveikinimas = "Sveikas, " + vardas + "!";
  	} else {
    	sveikinimas = "Sveika, " + vardas + "!";
  	}
    /* Reikia modifikuoti šią dalį... */
}
```

## Eilučių skaičiaus nustatymas

Sveikinimas kartu su rėmelio viršutine ir apatine eilutėmis užima iš viso __tris eilutes__. Jei žinotume tuščių eilučių nuo viršutinės eilutės iki sveikinimo ir nuo sveikinimo iki apatinės eilutės skaičių (pavadinkime kintamuoju `tarpai`), kurį padauginę iš 2 ir pridėjus 3 ankstesnes eilutes, gautume __bendrą rėmelio eilučių skaičių__:
```c++
// Tuščių eilučių (tarpų) skaičius iki rėmelio
int tarpai = 1;
// Bendras eilučių skaičius
const int eilutes = tarpai * 2 + 3;
```

## Stulpelių skaičiaus nustatymas

Bendrą stulpelių skaičių gauname iš: __sveikinimo ilgio__ (`sveikinimas.size()`), kintamojo `tarpai` padauginto iš 2 ir dar dviejų * simbolių pradžioje ir pabaigoje:

```cpp
// Bendras stulpelių skaičius
const std::string::size_type stulpeliai = sveikinimas.size() + tarpai*2 + 2;
```

 - Čia pirmasis `::` yra srities (__scope__) operatorius, todėl `std::string` reiškia tipą iš `std` vardų srities (__namespace__).

- Antrasis `::` reiškia, kad mes norime naudoti `size_type` tipą, kuris yra apibrėžtas __string__ klasėje.
 - `std::string` tipas apibrėžia `size_type` kaip tinkamą (__unsigned__) tipą, simbolių skaičiui eilutėje (__string__'e) sekti. 
 - Kai mums reikia lokalaus kintamojo eilutės dydžiui sekti, turėtume naudoti `std::string::size_type` tipą. Tačiau naudojantis `C++11`:

```c++
// Naudojantis C++ 11, bendras stulpelių skaičius
auto stulpeliai = sveikinimas.size() + tarpai*2 + 2;
```


## Išvengimas pakartotinio `std::` naudojimo

`C++` galima pasakyti, kad konkretus vardas visada turėtų būti suprantamas kaip iš konkrečios vardų srities (__namespace__) naudojant __using-deklaracijas__:

```c++
using std::cout;
```

Tokiu būdu pasakome, kad mes ketiname visur naudoti `cout` vietoj `std::cout`.

## Ciklų invariantai

Invariantą formuluojame taip, kad galėtume įsitikintume, jog __programa elgiasi kaip ketinome__. Nors invariantas nėra programos dalis, tai yra vertingas įrankis (__komentaro pavidale__) projektuojant programas. Kiekvienas ciklas, turi su juo susijusį invariantą. Invariantai padeda geriau suprasti ciklų logiką:


```cpp
int e = 0;  // atspausdintų eilučių skaičius
// invariantas: mes jau atspausdinome e eilučių
while (e != eilutes) { 
    // atspausdiname naują eilutę
    ++e;  // padidiname e reikšmę
}
```
Ekvivalenčiai, vietoj __while__ galime naudoti __for__ ciklą:

```cpp
// invariantas: mes jau atspausdinome e eilučių
for (int e = 0; e != eilutes; ++e) { 
    // atspausdiname naują eilutę
}
```

## Kraštinių simbolių * spausdinimas

```cpp
int e = 0;                     // atspausdintų eilučių skaičius
string::size_type s = 0;  // atspausdintų stulpelių skaičius
                               // C++11: auto s = 0;
// patikriname ar esame ant rėmelio krašto
if (e == 0 || e == eilutes - 1 || s == 0 || s == stulpeliai - 1) {
    cout << "*";
} else {
    cout << " ";
}
```

Pastebime, kad reiškiniuose: `e == eilutes - 1` ir `s == stulpeliai - 1` dėl `C++` galiojančių [operatorių pirmumo taisyklių](https://en.cppreference.com/w/cpp/language/operator_precedence) skliaustų dėti nebūtina, t.y.

```c++
e == eilutes - 1
reiškia
e == (eilutes - 1)
o ne
(e == eilutes) - 1
```



## Sveikinimo, tarpų ir * simbolių spausdinimas

```c++
if (e == tarpai + 1 && s == tarpai + 1) {  // ar laikas sveikinimui?
    cout << sveikinimas;
    s += sveikinimas.size();
} else {  // patikriname ar ant krašto?
    if (e == 0 || e == eilutes - 1 || s == 0 || s == stulpeliai - 1)
        cout << "*";
    else  // jei ne sveikinimas ir ne ant krašto tuomet spausdiname tarpą
        cout << " ";
    ++s;
}
```

<a name="versijos-1.0-realizacija"/>

## Versijos (v1.0) realizacija

```c++
/*!
 *  \brief     Įrėmintas pasisveikinimas
 *  \details   Padaro įrėmintą sveikinimą pagal vartotojo vardą
 *  \author    Remigijus
 *  \version   1.0
 *  \date      2018-02-09
 */

#include <iostream>
#include <string>

// Standartinės bibliotekos using-deklaracijos
using std::cin;
using std::endl;
using std::cout;
using std::string;

int main() {
  // prašome prisistatyti
  cout << "Koks Jūsų vardas: ";
  // nuskaitome vardą
  string vardas;
  cin >> vardas;
  string sveikinimas;
  // pagal lytį sudarome sveikinimo tekstą - vidurinė eilutė
  if (vardas.back() == 's') {  // .back() veikia nuo C++11
    sveikinimas = "Sveikas, " + vardas + "!";
  } else {
    sveikinimas = "Sveika, " + vardas + "!";
  }
  // Tuščių eilučių/stulpelių (tarpų) skaičius iki rėmelio
  int tarpai = 1;
  cout << "Įveskite rėmelio dydį (pageidautina nuo 1 iki 10): ";
  cin >> tarpai;
  // Bendras eilučių skaičius
  const int eilutes = tarpai * 2 + 3;
  // Bendras stulpelių skaičius
  const string::size_type stulpeliai = sveikinimas.size() + tarpai * 2 + 2;
  // tuščia eilutė atskirti įvedimą nuo išvedimo
  cout << endl;
  // invariantas: iki šiol atspausdinome e eilučių
  for (int e = 0; e != eilutes; ++e) {
    string::size_type s = 0;  // Nuo C++11 galima: auto s = 0;
    // invariantas: iki šiol šioje eilutėje atspausdinome s simbolių
    while (s != stulpeliai) {
      // ar laikas sveikinimui?
      if (e == tarpai + 1 && s == tarpai + 1) {
        cout << sveikinimas;
        s += sveikinimas.size();
      } else {
        // patikriname ar ant krašto?
        if (e == 0 || e == eilutes - 1 || s == 0 || s == stulpeliai - 1)
          cout << "*";
        else  // jei ne ant krašto ir ne sveikinimo pozicija
          cout << " ";
        ++s;
      }
    }
    cout << endl;
  }
  return 0;
}
```