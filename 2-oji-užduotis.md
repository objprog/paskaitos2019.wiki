# Duomenų apdorojimas

# Turinys

- [Užduoties formuluotė](#formuluote)
- [Reikalavimai skirtingoms programos versijoms](#reikalavimai)
  - [Reikalavimai versijai (v0.1)](#reik-versijai-0.1)
  - [Reikalavimai versijai (v0.2)](#reik-versijai-0.2)
  - [Reikalavimai versijai (v0.3)](#reik-versijai-0.3)
  - [Reikalavimai versijai (v0.4)](#reik-versijai-0.4)
  - [Reikalavimai versijai (v0.5)](#reik-versijai-0.5)
  - [Reikalavimai versijai (v1.0)](#reik-versijai-1.0)
- [Vertinimo kriterijai](#vertinimas)

<a name="formuluote"/>

# Užduoties formuluotė

- Parašykite programą, kuri nuskaito šiuos studentų duomenis:
   - __vardą__ ir __pavardę__
   - _n_ atliktų __namų darbų__ (`nd`) rezultatus (10-balėje sistemoje), o taip pat __egzamino__ (`egz`) rezultatą.
- Tuomet iš šių duomenų, suskaičiuoja galutinį balą (`galutinis`):

```
galutinis = 0.4 * vidurkis + 0.6 * egzaminas
```

<a name="reikalavimai"/>

# Reikalavimai skirtingoms programos versijoms

<a name="reik-versijai-0.1"/>

## Reikalavimai versijai `(v0.1)` (Terminas: 2018-02-15 🕒)

  - Pagal aprašytus užduoties reikalavimus realizuokite programą, kuri nuskaito vartotojų įvedamus reikiamus duomenis:
    - studento vardą ir pavardę; 
    - namų darbų ir egzamino rezultatą;
    
    Baigus duomenų įvedimą, suskaičiuoja galutį balą ir juos pateikia į ekraną tokiu ar panašiu pavidalu (kur galutinis apskaičiuotas balas pateikiamas dviejų skaičių po kablelio tikslumu):

    ```
    Pavardė     Vardas       VidGalutinis
    -------------------------------------
    Arvydas     Sabonis      x.xx
    Rimas       Kurtinaitis  y.yy
    ...
    ```

  - Papildykite programą, kad vietoj __vidurkio__ galutinio balo skaičiavimui būtų galima naudoti ir  __medianą__. Tuomet išvedimas (output’as) turėtų atrodyti panašiai į:

    ```
    Pavardė     Vardas       VidGalutinis  MedGalutinis
    ---------------------------------------------------
    Arvydas     Sabonis      x.xx          x.xx
    Rimas       Kurtinaitis  y.yy          y.yy
    ...
    ```

  - Papildykite programą taip, kad ji veiktų ir tokiu atveju, kai namų darbų skaičius (_n_) yra nežinomas iš anksto, t.y. tik įvedimo metu vartotojas nuspręndžia kuomet jis jau įvedė visų namų darbų rezultatus. Šią dalį realizuoti reiktų dviem būdais, kur namų darbų rezultatus saugant į:
    - `C` masyvą.
    - `std::vector` tipo konteinerį.

    Atliekant šią užduotį galite sukurti du atskirus (`*.cpp`) failus (arba du projektus), tačiau nuo versijos `v0.2` (žr. žemiau) naudosime tik realizaciją su vector'iais. 

  - Papildykite programą taip, kad būtų galimybė, jog mokinio gautieji balai už namų darbus bei egzaminą būtų generuojami atsitiktinai.

<a name="reik-versijai-0.2"/>

## Reikalavimai versijai `(v0.2)` (Terminas: 2018-02-22 🕒)

  - Papildykite programos versiją (`v0.1`) taip, kad būtų galima duomenis ne tik įvesti bet ir nuskaityti iš failo. Todėl sukurkite ir užpildykite failą `kursiokai.txt`, kurio (pleriminari) struktūra:
    ```
    Pavardė     Vardas      ND1  ND2   ND3  ND4  ND5  Egzaminas
    Vardas1     Pavardė1    8    9     10   6    10   9
    Vardas2     Pavardė2    7    10    8    5    4    6
    ...
    ```

  - Papildykite programą taip, nuskaičiuos duomenis iš failo, kur išvedimas pleriminariai atrodytų taip:

    ```
    Pavardė     Vardas       VidGalutinis  MedGalutinis
    ---------------------------------------------------
    Arvydas     Sabonis      x.xx          x.xx
    Rimas       Kurtinaitis  y.yy          y.yy
    ...
    ```
    **Reikalavimai output’ui**: studentai turi būti surūšiuoti pagal vardus (ar pavardes) ir visi stulpeliai būtų gražiai "išlygiuoti".
    

<a name="reik-versijai-0.3"/>

## Reikalavimai versijai `(v0.3)` (Terminas: 2018-03-01 🕒)

  - Atlikite versijos `(v0.2)` kodo reorganizavimą (refactoring'ą):
    - Kur tikslinga, programoje naudokite (jeigu dar nenaudojote) `struct`'ūras;
    - Funkcijas, naujus duomenų tipus (struct’ūras) perkelkite į antraštinius (angl. **header (*.h)**) failus, t.y. tokiu būdu turėtumete sukurtame projekte turėti kelis *.cpp failus, kaip ir kelis *.h failus.
  - Kur tikslinga, bent minimaliai panaudokite išimčių valdymą (angl. __Exception Handling__)

    ```c++
    try {  // išimtys yra apdorojamos žemiau
           // kodas, kuris atlieka tam tikras užduotis
        } catch (std::exception& e) {
          // kodas, kuris apdoroja išimtis
    }
    ```
      __Kam viso to reikia?__ O pvz. kas atsitiks, jeigu failas, kurį bandote atidaryti neegzistuoja; arba bandote gauti masyvo elementą, kuris neegzistuoja?

<a name="reik-versijai-0.4"/>

## Reikalavimai versijai `(v0.4)` (Terminas: 2018-03-09 🕒)

  9. Patobulinkite (jeigu reikia `v0.1` realizaciją) ir sugeneruokite __penkis__ atsitiktinius studentų sąrašų failus, sudarytus iš: 10, 100, 1000, 10000, 100000 įrašų. Vardus ir Pavardes galite generuoti "šabloninius", kaip pvz. `Vardas1 Pavarde1`, `Vardas2 Pavarde2` ir t.t.
  10. Sūrušiuokite (padalinkite) studentus į dvi kategorijas:
      - Studentai, kurių **galutinis balas < 5.0** galėtume vadinti “vargšiukai”, “nuskriaustukai” ir pan.
      - Studentai, kurių __galutinis balas >= 5.0 galėtume vadinti "kietiakiai", "galvočiai" ir pan.

  11. Atlikite programos veikimo greičio (spartos) analizę, t.y. išmatuokite (kuo tiksliau) __visos__ programos (t.y. failų kūrimą irgi reikia matuoti) veikimo laiką testuojant su šiais keturiais skirtingo įrašų dydžio duomenų failais.

<a name="reik-versijai-0.5"/>

## Reikalavimai versijai (v0.5) (Terminas: 2018-03-20)

__Konteinerių testavimas.__

 12. Išmatuokite programos veikimo spartą (be failų generavimo, nes visais atvejais __privalote__ naudoti tuos pačius sugeneruotus studentų duomenų failus) priklausomai nuo naudojamo vieno iš trijų konteinerių: 
     - [vector](http://en.cppreference.com/w/cpp/container/vector)
     - [list](http://en.cppreference.com/w/cpp/container/list)
     - [deque](http://en.cppreference.com/w/cpp/container/deque)

T.y., jeigu Jūs susikurėte struktūrą __Studentai__ (ar kaip jūs ją pavadinote) ir iki šiol naudojote `std::vector<Studentai>`, tai turite ištirti ar pasikeistų ir kaip pasikeistų sparta, jei naudotumėte `std::list<Studentai>` ir `std::deque<Studentai>`.

<a name="reik-versijai-1.0"/>

## Reikalavimai versijai (v1.0) (Preliminarus terminas: 2018-03-22)

__Optimizuokite studentų rūšiavimo (dalijimo) į dvi kategorijas realizaciją.__ 

 13. Visiems trims konteinerių tipams (`vector`, `list` ir `deque`) išmatuokite programos veikimo spartą priklausomai nuo studentų dalijimo į dvi kategorijas strategijos:

 - __1 strategija__: Bendro __studentai__ konteinerio (`vector`, `list` ir `deque` tipų) skaidymas (rūšiavimas) __panaudojant du naujus konteinerius__: "__vargšiukų__" ir "__kietiakų__". Tokiu būdu tas pats studentas yra dvejuose konteineriuose: __studentai__ ir (__vargšiukai__ arba __kietiakai__). Nesunku pastebėti, kad tokia strategija yra neefektyvi užimamos atminties atžvilgiu, tačiau kaip dėl spartos priklausomai nuo konteinerio tipo?
 - __2 strategija__: Bendro studentų konteinerio (`vector`, `list` ir `deque`) skaidymas (rūšiavimas) __panaudojant tik vieną naują konteinerią__: "__vargšiukai__". Tokiu būdu, jei studentas yra vargšiukas, jį turime  įkelti į "__vargšiukų__" konteinerį ir ištrinti ir bendro __studentai__ konteinerio. Tokiu būdu, __studentai__ konteineryje liks vien tik __kietiakai__. Atminties atveju tai efektyviau, tačiau dažni trynimai gali būti "_skausmingi_", ypač tam tikro tipo konteineriams.

P.s. Jeigu Jūsų šiuo metu realizuota strategija nesutampa nė su viena iš šių dviejų strategijų, turėsite palyginti tris strategijas: Jūsų ir aukščiau aprašytas dvi strategijas.

 14. Programos efektyvumas stipriai gali priklausyti ne tik nuo naudojamo konteinerio tipo, tačiau ir nuo naudojamų algoritmų. Susipažinkite su žemiau pateiktais algoritmais:

     ```c++
     std::find
     std::find_if
     std::search 
     std::copy
     std::remove
     std::remove_if
     std::remove_copy
     std::remove_copy_if
     std::transform
     std::partition
     std::stable_partition
     ```

ir pabandykite pritaikyti tinkamus algoritmus studentų dalijimo procedūrai paspartinti (optimizuoti). Palyginkite programos veikimo spartą. Visą eksperimentą atlikite tik ant vieno fiksuoto konteinerio - __vektoriaus__.

 15. Galutinėje versijoje turi būti pateikta:

  - Tvarkinga __github__ repozicija, kurioje būtų tik Jūsų kurti (source) failai, t.y. jokių naudojamo IDE  "šiukšlių".
  - `README.md` faile aprašyti visi releasai, bei pakomentuoti gauti rezultatai.
  - Parengta naudojimosi instrukcija, t.y. pagrindiniai žingsniai aprašyti tame pačiame `README.md` faile.
  - Parengta įdiegimo instrukcija, t.y. paruoštas __make__ `Makefile` (Unix OS atveju) arba __cmake__ `CMakeLists.txt` (bet kokiai OS).

<a name="vertinimas"/>

# Vertinimo kriterijai

Iki versijos (`v0.5`) svarbiausia, kad Jūsų programos atliktų tai, kas yra prašoma užduotyse. Jeigu yra prašomą kažką naudoti, pvz. antraštės (__header__) failus ar iššimtis (__exceptions__) - vadinasi juos ir turite naudoti. Tačiau tikrai nebus baudžiama už tai, jeigu Jūsų realizacijos nebus labai efektyvios ar "modernios". Yra daug būdų, kaip tą patį rezultatą pasiekti, todėl Jūsų realizacijos yra vienas iš būdų. Per paskaitas mano parodomas, yra galbūt tas pats, o galbūt kitas būdas. Kolegos padaro galbūt dar kitais būdais - tikslas, kad kuo daugiau pabandyti, ir padiskutuoti, kas yra geriau tam tikrame konteksta. 

Tuomet natūralus klausimas - o už ką gi bus baudžiama, jeigu svarbu kad veiktų? Ogi bus baudžiama už tai, jeigu veiks "bug'ovai" 😄 Pvz.:

1. Kas nutiktų, jeigu ten kur reikia rankomis suvesti duomenis aš vietoj balo įvedu kažkokį kitą simbolį, pvz. "s" raidę? Ar Jūsų programa neužlūžtų, o informuotų apie situaciją ir pagal ją priimtų atitinkamą sprendimą?
2. Kas nutiktų, jeigu neįvesčiau nė vieno namų darbų? Ar nesigautų dalyba iš nulio? 
3. Kas nutiktų, jeigu studentų duomenų failas neegzistuoja? Arba jame toje vietoje kur turi būti namų darbų/egzamino balai, būtų ne skaičius, o kitas simbolis, pvz. 'ss raidė?

Tuomet bus vertinamas pačio darbo apipavidalinimas, t.y.:

4. Kiekvienai versijai turi būti padarytas atskiras relyzas, o įvairūs efektyvumo tyrimai būtų išsamiai aprašyti ir pakomentuoti repozicijos `README.md` faile. 

Galiausiai, bus atsižvelgiama į suplanuotų darbų atlikimo grafiko, t.y. bus baudžiama:

5. Už nustatytų terminų nesilaikymo.