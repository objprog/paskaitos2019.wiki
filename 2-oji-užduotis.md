# Duomenų apdorojimas

# Turinys

- [Užduoties formuluotė](#formuluote)
- [Vertinimo kriterijai](#vertinimas)
- [Reikalavimai versijai (v0.1)](#reik-versijai-0.1)
- [Reikalavimai versijai (v0.2)](#reik-versijai-0.2)
- [Reikalavimai versijai (v0.3)](#reik-versijai-0.3)
- [Reikalavimai versijai (v0.4)](#reik-versijai-0.4)
- [Reikalavimai versijai (v0.5)](#reik-versijai-0.5)
- [Reikalavimai versijai (v1.0)](#reik-versijai-1.0)
- [Versijos (v0.1) kūrimas](#versijos-0.1-kurimas)

<a name="formuluote"/>

## Praktinės užduoties formuluotė

- Parašykite programą, kuri nuskaito šiuos studentų duomenis:
 - __vardą__ ir __pavardę__
 - _n_ atliktų __namų darbų__ (`nd`) rezultatus (10-balėje sistemoje), o taip pat galutinio __egzamino__ (`egz`) rezultatą.
- Tuomet iš šių duomenų, suskaičiuoja galutinį balą (`galutinis`):

```
galutinis = 0.4 * vidurkis + 0.6 * egzaminas
```

<a name="vertinimas"/>

## Vertinimo kriterijai

Iki versijos (`v0.5`) svarbiausia, kad Jūsų programos atliktų tai, kas yra prašoma užduotyse. Jeigu yra prašomą kažką naudoti, pvz. antraštės (__header__) failus ar iššimtis (__exceptions__) - vadinasi juos ir turite naudoti. Tačiau tikrai nebus baudžiama už tai, jeigu Jūsų realizacijos nebus labai efektyvios ar "modernios". Yra daug būdų, kaip tą patį rezultatą pasiekti, todėl Jūsų realizacijos yra vienas iš būdų. Per paskaitas mano parodomas, yra galbūt tas pats, o galbūt kitas būdas. Kolegos padaro galbūt dar kitais būdais - tikslas, kad kuo daugiau pabandyti, ir padiskutuoti, kas yra geriau tam tikrame konteksta. 

Tuomet natūralus klausimas - o už ką gi bus baudžiama, jeigu svarbu kad veiktų? Ogi bus baudžiama už tai, jeigu veiks "bug'ovai" 😄 Pvz.:

1. Kas nutiktų, jeigu ten kur reikia rankomis suvesti duomenis aš vietoj balo įvedu kažkokį kitą simbolį, pvz. "s" raidę? Ar Jūsų programa neužlūžtų, o informuotų apie situaciją ir pagal ją priimtų atitinkamą sprendimą?
2. Kas nutiktų, jeigu neįvesčiau nė vieno namų darbų? Ar nesigautų dalyba iš nulio? 
3. Kas nutiktų, jeigu studentų duomenų failas neegzistuoja? Arba jame toje vietoje kur turi būti namų darbų/egzamino balai, būtų ne skaičius, o kitas simbolis, pvz. 'ss raidė?

Tuomet bus vertinamas pačio darbo apipavidalinimas, t.y.:

4. Kiekvienai versijai turi būti padarytas atskiras relyzas, o įvairūs efektyvumo tyrimai būtų išsamiai aprašyti ir pakomentuoti repozicijos `README.md` faile. 

Galiausiai, bus atsižvelgiama į suplanuotų darbų atlikimo grafiko, t.y. bus baudžiama:

5. Už nustatytų terminų nesilaikymo.


<a name="reik-versijai-0.1"/>

### Reikalavimai versijai (v0.1) (Terminas: 2018-02-22)

 1. Pagal užduoties reikalavimus relizuokite programą ir atspausdinkite ekrane aktualią informaciją: 
    - studento vardą ir pavardę, 
    - namų darbų ir egzamino rezultatus
    - bei galutinį balą __dviejų skaičių po kablelio tikslumu__ 
 2. Papildykite programą, kad vietoj __vidurkio__ būtų galima naudoti __medianą__.
 3. Papildykite programą taip, kad ji veiktų ir tokiu atveju, kai namų darbų skaičius (_n_) yra nežinomas iš anksto, t.y. tik įvedimo metu vartotojas nuspręndžia kuomet jis jau įvedė visų namų darbų rezultatus.
    Šią užduotį (papildymą) realizuoti reiktų dviem būdais:
    - naudojant `C` masyvus.
    - naudojant `vector` ar kito tipo konteinerį.

    T.y. galite sukurti du atskirus (`*.cpp`) failus, tačiau __vėliau (nuo versijos v0.2) dirbkite tik su realizacija, kurioje naudojate vector'ius__. 
 4. Papildykite programą taip, kad būtų galimybė, jog mokinio gautieji balai už namų darbus bei egzaminą būtų generuojami atsitiktinai.

<a name="reik-versijai-0.2"/>

### Reikalavimai versijai (v0.2) (Terminas: 2018-02-27)

 5. Papildykite (`v0.1`) taip, kad būtų galima duomenis ne tik įvesti bet ir nuskaityti iš failų, t.y., sukurkite ir užpildykite failą `kursiokai.txt`, kurio (pleriminari) struktūra:
```
Pavardė     Vardas      ND1  ND2   ND3  ND4  ND5  Egzaminas
Pocius      Paulius     8    9     10   6    10   9
Makevičius  Augustinas  7    10    8    5    4    6
...
```
6. Papildykite programą taip, nuskaičiuos duomenis iš failo, galutinis rezultatas (output’as) pleriminariai atrodytų taip:
```
Pavardė     Vardas      Galutinis-vidurkis   Galutinis-mediana
Makevičius  Augustinas  x.xx                 y.yy
Pocius      Paulius     z.zz                 q.qq
...
```
**Reikalavimai output’ui**: studentai turi būtui surūšiuoti pagal vardus (ar pavardes) ir stulpeliai būtų gražiai "išlygiuoti". 

<a name="reik-versijai-0.3"/>

### Reikalavimai versijai (v0.3) (Terminas: 2018-03-06)

 7. Atlikite versijos (v0.2) kodo reorganizavimą (refactoring'ą):
    - Kur tikslinga, programoje naudokite (jeigu dar nenaudojote) `struct`'ūras
    - Funkcijas, naujus duomenų tipus (struct’ūras) perkelkite į antraštinius (angl. __header__ (*.h)) failus, t.y. tokiu būdu turėtumete projekte turėti kelis `*.cpp` failus, kaip ir kelis `*.h` failus.
 8. Kur tikslinga, panaudokite išimčių valdymą (angl. __Exception Handling__)

```cpp 
try {  // išimtys yra apdorojamos žemiau
       // kodas, kuris atlieka tam tikras užduotis
    } catch (std::exception& e) {
      // kodas, kuris apdoroja išimtis
}
```
 __Kam viso to reikia?__ O pvz. kas atsitiks, jeigu failas, kurį bandote atidaryti neegzistuoja; arba bandote gauti masyvo elementą, kuris neegzistuoja?

<a name="reik-versijai-0.4"/>

### Reikalavimai versijai (v0.4) (Terminas: 2018-03-13)

__Programos veikimo greičio (spartos) analizė:__

 9. Patobulinkite (jeigu reikia v0.1 realizaciją) ir sugeneruokite __penkis__ atsitiktinius studentų failus, sudarytus iš: 10, 100, 1000, 10000, 100000 įrašų. Vardus ir Pavardes galite generuoti "šabloninius", kaip pvz. `Vardas1 Pavarde1`, `Vardas2 Pavarde2` ir t.t.
 10. Sūrušiuokite (padalinkite) studentus į dvi kategorijas:
      - Studentai, kurie __surinko < 60%__ už namų darbų užduotis (“vargšiukai”, “nuskriaustukai” ir pan.)
      - Studentai, kurie __surinko >= 60%__ už namų darbų užduotis ("kietiakiai", "galvočiai" ir pan.) ir buvo prileisti prie egzamino.

__P.s. Logiškesnė užduoties formuluotė būtų studentus dalinti į dvi kategorijas pagal galutinį balą, o ne namų darbų įvertį. Jeigu jau realizavote pagal namų darbus - palikite kaip yra, tačiau jeigu dar nedarėte - tuomet rūšiuokite pagal galutinį balą. Tuomet, kieno galutinis balas < 5.0, galėtume laikyti "vargšiuku", o tuos kieno >= 5.0 - "kietiakais".__

 11. Išmatuokite (kuo tiksliau) __visos__ programos (t.y. failų sukūrimą irgi reikia matuoti) veikimo laiką testuojant su šiais keturiais skirtingo dydžio duomenų failais.

<a name="reik-versijai-0.5"/>

### Reikalavimai versijai (v0.5) (Terminas: 2018-03-20)

__Konteinerių testavimas.__
 
 12. Išmatuokite programos veikimo spartą (be failų generavimo, nes visais atvejais __privalote__ naudoti tuos pačius sugeneruotus studentų duomenų failus) priklausomai nuo naudojamo vieno iš trijų konteinerių: 
     - [vector](http://en.cppreference.com/w/cpp/container/vector)
     - [list](http://en.cppreference.com/w/cpp/container/list)
     - [deque](http://en.cppreference.com/w/cpp/container/deque)

T.y., jeigu Jūs susikurėte struktūrą __Studentai__ (ar kaip jūs ją pavadinote) ir iki šiol naudojote `std::vector<Studentai>`, tai turite ištirti ar pasikeistų ir kaip pasikeistų sparta, jei naudotumėte `std::list<Studentai>` ir `std::deque<Studentai>`.

<a name="reik-versijai-1.0"/>

### Reikalavimai versijai (v1.0) (Preliminarus terminas: 2018-03-22)

__Optimizuokite studentų rūšiavimo (dalijimo) į dvi kategorijas realizaciją.__ 

 13. Visiems trims konteinerių tipams (`vector`, `list` ir `deque`) išmatuokite programos veikimo spartą priklausomai nuo studentų dalijimo į dvi kategorijas strategijos:

 - __1 strategija__: Bendro __studentai__ konteinerio (`vector`, `list` ir `deque` tipų) skaidymas (rūšiavimas) __panaudojant du naujus konteinerius__: "__vargšiukų__" ir "__kietiakų__". Tokiu būdu tas pats studentas yra dvejuose konteineriuose: __studentai__ ir (__vargšiukai__ arba __kietiakai__). Nesunku pastebėti, kad tokia strategija yra neefektyvi užimamos atminties atžvilgiu, tačiau kaip dėl spartos priklausomai nuo konteinerio tipo?
 - __2 strategija__: Bendro studentų konteinerio (`vector`, `list` ir `deque`) skaidymas (rūšiavimas) __panaudojant tik vieną naują konteinerią__: "__vargšiukai__". Tokiu būdu, jei studentas yra vargšiukas, jį turime  įkelti į "__vargšiukų__" konteinerį ir ištrinti ir bendro __studentai__ konteinerio. Tokiu būdu, __studentai__ konteineryje liks vien tik __kietiakai__. Atminties atveju tai efektyviau, tačiau dažni trynimai gali būti "_skausmingi_", ypač tam tikro tipo konteineriams.

P.s. Jeigu Jūsų šiuo metu realizuota strategija nesutampa nė su viena iš šių dviejų strategijų, turėsite palyginti tris strategijas: Jūsų ir aukščiau aprašytas dvi strategijas.

 14. Programos efektyvumas stipriai gali priklausyti ne tik nuo naudojamo konteinerio tipo, tačiau ir nuo naudojamų algoritmų. Susipažinkite su žemiau pateiktais algoritmais:

 - `std::find`
 - `std::find_if`
 - `std::search` 
 - `std::copy`
 - `std::remove`
 - `std::remove_if`
 - `std::remove_copy`
 - `std::remove_copy_if`
 - `std::transform`
 - `std::partition`
 - `std::stable_partition`

ir pabandykite pritaikyti tinkamus algoritmus studentų dalijimo procedūrai paspartinti (optimizuoti). Palyginkite programos veikimo spartą. Visą eksperimentą atlikite tik ant vieno fiksuoto konteinerio - __vektoriaus__.

 15. Galutinėje versijoje turi būti pateikta:

  - Tvarkinga __github__ repozicija, kurioje būtų tik Jūsų kurti (source) failai, t.y. jokių naudojamo IDE  "šiukšlių".
  - `README.md` faile aprašyti visi releasai, bei pakomentuoti gauti rezultatai.
  - Parengta naudojimosi instrukcija, t.y. pagrindiniai žingsniai aprašyti tame pačiame `README.md` faile.
  - Parengta įdiegimo instrukcija, t.y. paruoštas __make__ `Makefile` (Unix OS atveju) arba __cmake__ `CMakeLists.txt` (bet kokiai OS).

<a name="versijos-0.1-kurimas"/>

## Versijos (v0.1) kūrimas

#### Skaičių po kablelio tikslumo valdymas

- `<iomanip>` antraštės (header) faile deklaruotas manipuliatorius `setprecision`, kuris leidžia kontroliuoti kiek reikšmingų skaitmenų išvedima informacija naudotų.
- Kai naudojame `endl`, kuris taip pat yra manipuliatorius, mums nereikia įtraukti `<iomanip>` antraštės. __Kodėl?

#### std::setprecision pavyzdys ([http://en.cppreference.com/w/cpp/io/manip/setprecision](http://en.cppreference.com/w/cpp/io/manip/setprecision))

```cpp
#include <iostream>
#include <iomanip>
#include <cmath>
#include <limits>
int main() {
    const long double pi = std::acos(-1.L);
    std::cout << "default precision (6): " << pi << '\n'
              << "std::setprecision(10): " << std::setprecision(10) << pi << '\n'
              << "max precision:         " 
              << std::setprecision(std::numeric_limits<long double>::digits10 + 1) << pi << '\n';
}
```

```console
default precision (6): 3.14159
std::setprecision(10): 3.141592654
max precision:         3.141592653589793239
```

#### Rezultatų spausdinimas 2 skaičių po kablelio tikslumu

```cpp
  // išsaugome numatytąjį (default) tikslumą
  streamsize prec = cout.precision(); // C++11: auto prec
  cout << "Galutinis balas yra " << setprecision(3)
       << 0.6 * egzaminas + 0.4 * suma / n
       << setprecision(prec) << endl; 
```

P.s. Kaip surandama `suma` žr. [Nežinomo skaičiaus namų darbų (nd) nuskaitymas](#nd-skaiciavimas) skyriuje.

#### EOF (end-of-file) signalas

- Vienas iš būdų, kaip užbaigti duomenų įvedimą (cikle) yra __end-of-file (EOF)__ signalo pasiuntimas. 
- Skirtingos `C++` realizacijos siūlo skirtingus būdus kaip tokį signalą į programą pasiūsti. Labiausiai paplitęs būdas yra:
  - pradėti naują eilutę (spaudžiame `Enter`)
  - tuomet spaudžiame `Ctrl+z` (Windows) arba `Ctrl+d` (Unix).


#### EOF (end-of-file) pavyzdžiai ([https://stackoverflow.com/questions/4533063/how-does-ifstreams-eof-work](https://stackoverflow.com/questions/4533063/how-does-ifstreams-eof-work))

```cpp
while(!cin.eof()) { // EOF false čia
    cin >> x;       // kai nuskaityti nepavyksta, EOF tampa true
    // use x        // naudojame x, nors nieko nenuskaitėme
}
```
__vs.__ 

```cpp
while(cin >> x) {  // Bando nuskaityti į x, grąžina false kai nepavyksta
                   // ciklą vykdys tik kai nuskaityti pavyko
}
```

#### while (cin >> x) reiškinio analizė

Norint nuskaityti reikšmę į __x__ ir patikrinti ar pavyko:

```cpp
if (cin >> x) {/*...*/}
```
Tai ekvivalentu:

```cpp
cin >> x;
if (cin) { /* ... */ }
```

Todėl `cin` naudojimas __if__ ar __while__  sąlygose ekvivalentus: ar paskutinis bandymas nuskaityti iš `cin buvo sėkmingas.

^ When we use cin >> x as a condition, we aren't just testing the condition; we are also reading a value into x as a side effect. 


#### Kada skaitymas iš srauto (`cin`) gali būti nesėkmingas?

- Mes galėjome pasiekti įvesties failo pabaigą.
- Galbūt susidūrėme su įvestimi, nesuderinama su kintamojo tipu, kurį bandome perskaityti, pvz., taip gali atsitikti, jei mes bandome perskaityti `int` bet reikšmė yra nėra skaičius.
- Sistemoje gali būti aptikta įvesties įrangos gedimas.

Visais šiais atvejais: naudojant sąlygoje `cin` reikšmę reikš `false`.

<a name="nd-skaiciavimas"/>

#### Nežinomo skaičiaus namų darbų (nd) nuskaitymas

```cpp
  int n = 0;         // nd skaitiklis
  double suma = 0.;  // nd įverčių suma
  double x;          // kintamasis į kurį nuskaityti
  /* invariantas: iki šiol nuskaitėme `n' nd rezultatų, 
                  ir jų įverčių suma lygi `suma' */
  while (cin >> x) {
    ++n;        // reikalauja pirmoji dalis invarianto
    suma += x;  // reikalauja antroji dalis invarianto
  }
```