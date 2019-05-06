# Naujų tipų kūrimas ir jų naudojimas

## Turinys

- [Užduoties formuluotė (ir jos motyvacija)](#formuluote)
- [Reikalavimai versijai (`v1.1`)](#reik-versijai-1.1)
- [Reikalavimai versijai (`v1.2`)](#reik-versijai-1.2)
- [Reikalavimai versijai (`v1.5`)](#reik-versijai-1.5)
- [Reikalavimai versijai (`v2.0`)](#reik-versijai-2.0)
- [Papildoma užduotis](#papildoma-uzduotis)

<a name="formuluote"/>

## Užduoties formuluotė (ir jos motyvacija)

Pratęskite (tuo pačiu ir patobulinkite) 2-osios užduoties Jūsų turimą programos realizaciją (versiją `v1.0`) taip, kad vietoje Jūsų sukurtos `Studentas (StudentoInfo)` ar dar kitaip pavadintos Studentų `struct`ūros jos pagrindu sukurkite `class`'ę, vadovaujantis per teorijos paskaitas nurodomomis "geromis praktikomis". 

Kaip pvz., paimkime ankstesnių paskaitų metu naudotą struktūrą: 

```cpp
struct Studentas {
    std::string vardas;
    std::string pavarde;
    double egzaminas;
    std::vector<double> nd;
};
```

Ją modifikavus į klasę, o taip pat atsižvelgiant į anksčiau sukurtas funkcijas, kurios operavo su Studentas tipo objektais, preliminarus antraštės (_header_) failas `Studentas.h/Studentas.hpp`:

```cpp
// Reikia includinti visas priklausomybes: <iostream>, <string>, <vector>, "mediana.h"
class Studentas {
// realizacija
private:
  std::string vardas_;
  std::string pavarde_;
  double egzaminas_;
  std::vector<double> nd_;
// interfeisas
public:
  Studentas() : egzaminas_(0) { }  // default konstruktorius
  Studentas(std::istream& is);
  inline std::string vardas() const { return vardas_; }    // get'eriai, inline
  inline std::string pavarde() const { return pavarde_; }  // get'eriai, inline
  double galBalas(double (*) (vector<double>) = mediana) const;  // get'eriai
  std::istream& readStudent(std::istream&);  // set'eriai
};

bool compare(const Studentas&, const Studentas&);
bool comparePagalPavarde(const Studentas&, const Studentas&);
bool comparePagalEgza(const Studentas&, const Studentas&);

```

Tuomet `Studentas.cpp` failo iškarpa atrodytų taip:

```cpp
#include "Studentas.h"

// konstruktoriaus realizacija
Studentas::Studentas(std::istream& is) { 
  // kreipiasi į Studentas::readStudent;
  readStudent(is);  
}

// Studentas::galBalas realizacija
double Studentas::galBalas(double (*) (vector<double>) = mediana) const {
  // ...
}

// Studentas::readStudent realizacija
std::istream& Studentas::readStudent(std::istream&) {
  // Member funkcijos realizacija paremta ankstesniojo 2-ojo darbo funkcija: 
  // std::istream& readStudent(std::istream&, Studentas&)
}

// Ne Studentas member funkcija, bet dirba su Studentas objektais, todėl realizacija čia
bool compare(const Studentas&, const Studentas&) {
  // realizacija 
}

/* Realizacija likusių (member) funkcijų
 .
 .
 .
*/
```

### Motyvacija parėjimo nuo struktūrų prie pilnaverčių klasių

Klasės panaudojimo tikslas yra išvengti bent kelių akivaizdžių problemų/nepatogumų, kurias turėjo Jūsų ankstesnės realizacijos:
  - Ankstesnėje realizacijoje susikūrus `Studentas` tipo objektą, buvo __būtina nuskaityti duomenis (iš failo/terminalo) į šį objektą__. Priešingu atveju, jo naudojimas reikštų neapibrėžtumą (_undefined behaviour_), kas dažnai sąlygotų programos "užlūžimą".
  - Nuskaičius duomenis iš failo, bent jau dalis jų neturėtų keistis (būti modifikuojamos), kaip pvz. studento **vardas**, **pavardė**, ar **namų darbų rezultatai**. Ar pastebėjote, kad Jūsų naudotos struct'ūros to neužtikrindavo!
  - Interfeisas visų funkcijų skirtų darbui su `Studentas` tipo objektais greičiausiai yra išsibarstęs per kelis header failus, o tas nėra patogu nei Jums, nei tuo labiau tiems, kas norėtų naudotis Jūsų realizacija.

<a name="reik-versijai-1.1"/>

## Reikalavimai versijai (`v1.1`) (Preliminarus terminas: 2019-04-21)


- Anstesnės atliktos užduoties pagrindu susikurtinę naują repoziciją, t.y., visa git istorija iki `v1.0` turi išlikti. Įprastinė procedūra būtų:
  - Nusikopijuoti lokaliai (kompiuteryje) visą antrosios užduoties repoziciją (katalogą);
  - Susikurti naują repoziciją GitHub'e.
  - Pasikeiskite nusikopijuotos repozicijos nuotolinį adresą panaudojant `git remote set-url origin` komandą terminale: 

  ```
  git remote set-url origin https://github.com/USERNAME/NAUJA_REPOZICIJA.git
  ```
  - Nupushinkite nusikopijuotą repoziciją į GitHub'ą:

  ```
  git push -u origin master
  ```

- Realizuokite programą pagal rekomendacijas ir reikalavimus pateiktus auksčiau. Manau suprantate, kad parėjus iš struktūros į klasę, reikės atlikti atitinkamus pakeitimus visame kode!
- Palyginkite abiejų Jūsų programų: naudojančios `struct` iš ankstesniojo darbo ir naudojančio `class` tipo Studentus iš dabartinės realizacijos spartą (veikimo laiką), naudojant vieną fiksuotą konteinerį, pvz. vektorių, pačią greičiausią dalijimo strategiją ir 10000 ir 100000 dydžio failus. Gautus rezultatus aprašykite `README.md` faile.
- Atlikite eksperimentinę analizę priklausomai nuo kompiliatoriaus optimizavimo lygio, nurodomo per flag'us: `O1, O2, O3` ir papildykite `README.md` failą gautais rezultatais su optimizavimo flag'ais.
- Padarykite `v1.1` releasą pagal ankstesniame darbe aprašytus reikalavimus. 

<a name="reik-versijai-1.2"/>

## Reikalavimai versijai (`v1.2`) (Preliminarus terminas: 2019-04-28)

- Realizuokite visus reikiamus (pagalvokite dėl "_Rule of three_") ir tinkamus (turinčius prasmę) ir tik šiuos **operatorius** Jūsų turimai `Studentas` klasei. Pažymiu, kad nebūtinai visi realizuoti operatoriai turi būti panaudoti Jūsų programose - atminkite, kad Jūs kuriate/kursite programas ne tik sau, todėl įvertinkite ko gali prireikti ateities vartotojams naudojantiems Jūsų Studentas klasę!

<a name="reik-versijai-1.5"/>

## Reikalavimai versijai (`v1.5`) (Preliminarus Terminas: 2019-05-10)

- Vietoje Jūsų turimos vienos `Studentas` (ar kažkaip kitaip pavadintos) klasės sukurkite dvi: __bazinę__ klasę, skirtą bendrai aprašyti _žmogų_ ir tuomet iš jos išvestinę (__derived__) klasę - `Studentas`.
- Padarykite, kad žmogui skirta __bazinė__ klasė būtų abstrakčioji klasė, t.y. nebūtų galima sukurti žmogaus tipo objektų, o tik objektus gautus iš jos išvestinių klasių.

<a name="reik-versijai-2.0"/>

## Reikalavimai versijai (`v2.0`) (Preliminarus Terminas: 2019-05-16)


- Sukurkite dokumentaciją panaudojant [Doxygen](http://www.doxygen.nl/manual/index.html). Įkelkite dokumentaciją (kaip atskirą `doxygen` katalogą) į repoziciją.
- Realizuokite **Unit Testus** naudodami Jums labiausiai patinkantį [C++ Unit testų framework'ą](https://github.com/objprog/paskaitos2019/wiki/Unit-Testing). Užtenka pademonstruoti, kad supratote, kam jie reikalingi, t.y. užtenka kelių testų.
- Galutinėje versijoje turi būti pateikta:
   - Tvarkinga github repozicija, kurioje būtų tik Jūsų kurti (source) failai, t.y. jokių naudojamo IDE "šiukšlių".
   - README.md faile aprašyti visi releasai, bei pakomentuoti gauti rezultatai.
   - Parengta naudojimosi instrukcija, t.y. pagrindiniai žingsniai aprašyti tame pačiame README.md faile.
   - Parengta įdiegimo instrukcija, t.y. paruoštas make Makefile (Unix OS atveju) arba cmake CMakeLists.txt (bet kokiai OS).

<a name="papildoma-uzduotis"/>

# Papildoma užduotis (norintiems gauti papildomų balų)

Ši užduotis skirta norint pasikelti balą, gautą atsiskaičius/apgynus atliktą Jūsų darbą. Tačiau pirma pradėkime nuo trumpo "moralo".

Programavimo mokymosi procesas yra labai panašus į užsienio kalbos mokymasį - norint gerai išmokti, turi nuolat treniruotis. Todėl greta paskaitų turinio, labai sveikintina, jeigu Jūs treniruotumėtės peržvelgdami įvairius online tutorial'us, pamokas youtube/coursera ir kt. šaltiniuose, kurių apstu internete. Galite vieni su kitais pasidalinti patirtimi, kurie Jums buvo geriausi. Čia pateikiu tik keletą orientacinių šaltinių:
- http://www.cplusplus.com/doc/tutorial/
- https://www.tutorialspoint.com/cplusplus/
- https://www.youtube.com/user/TheChernoProject

Tačiau papildomi balai nebus skirti už tai, kiek Jūs tutorial'ų papildomai pastudijuosite. Tačiau jie gali būti puiki vieta pvz. ieškant atsakymų į kažkieno klausimus! 

Taigi, iš viso to seka, kad norintieji gauti iki 2 papildomų balų (t.y. maksimalus įvertinimas už šia užduotį būtų ne 10, o 12!) turite savo žiniomis pasidalinti su arba jų gauti iš [stackoverflow.com](https://stackoverflow.com/) bendruomenės! Kalbant konkrečiau Jūsų tikslas būtų kuo aktyviau "pasireikšti" klausiant ir/ar atsakinėjant į `C++` klausimus (turinčius `C++` ir susijusius tag'us): https://stackoverflow.com/questions/tagged/c%2b%2b.
Kuo aktyvesni būsite, tuo daugiau ekstra balų gausite. Paprasta? :)

P.s. mano galva, atsakinėjimas į kitų klausimus ir/arba naujų klausimų uždavimas yra vienas iš pačių efektyviausių būdų mokintis programavimo kalbos!


