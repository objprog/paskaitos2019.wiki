# Vector (aka `std::vector`) konteinerio kūrimas

## Turinys

- [Užduoties formuluotė](#formuluote)
- [Eksperimentinis tyrimas](#tyrimas)

<a name="formuluote"/>

## Užduoties formuluotė

Per teorijos paskaitas besimokydami įvairias OOP koncepcijas, vystome klasę `Vector`. Šiame darbe (naudodamiesi paskaitos skaidrėmis, literatūra ir interneto šaltiniais) išplėskite mūsų kuriamos `Vector` klases funkcionalumą taip, kad ji būtų pilnavertė alternatyvą [std::vector](http://en.cppreference.com/w/cpp/container/vector) konteineriui, t.y. Jūsų klasė turi turėti visą funkcionalumą (_Member types_, _Member functions_, _Non-member functions_) aprašytą: <https://en.cppreference.com/w/cpp/container/vector> 

<a name="tyrimas"/>

## Eksperimentiniai Vector klasės tyrimai (Terminas: 2019-05-12 🕒)

1. Įsitikinkite, kad Jūsų `Vector` konteineris veikia (funkcionalumo prasme) lygiai taip pat, kaip ir `std::vector ` , t.y. atkartokite visus pavyzdžius pateiktus visoms [std::vector](http://en.cppreference.com/w/cpp/container/vector) konteinerio funkcijoms ir įsitikinkite, kad gaunate tuos pačius rezultatus naudojant `Vector` objektus. Ataskaitai `README` faile reiktų aprašyti bent 5 skirtingų funkcijų (operatoriai irgi yra funkcijos) pavyzdžius. P.s. Kol kas leidžiu patiems pasirinkti tas funkcijas, vėliau bus sukonkretintos ir jos tikrai bus tos, kurios yra sudėtingesnės - todėl, kas stengiatės nelaukti "deadline" pabaigos, teoriškai gali pasirinkti paprastesnes funkcijas.
2. Atlikite efektyvumo/spartos analizę: originalusis `std::vector` vs Jūsų `Vector`. Palyginkite (pateikite ir pakomentuokite `README` faile lentėles) kiek **vidutiniškai** laiko užtrunka `std::vector` tipo ir Jūsų `Vector` tipo tuščius vektorius užpildyti: 10000, 100000, 1000000, 10000000 ir 100000000 `int` elementų naudojant `push_back()` funkciją:

```cpp
// Pradėti v1 užpildymo laiko matavimą
unsigned int sz = 10000;  // 100000, 1000000, 10000000, 100000000
std::vector<int> v1;
for (int i = 1; i <= sz; ++i)
  v1.push_back(i);
// Baigti v1 užpildymo laiko matavimą

// Pradėti v2 užpildymo laiko matavimą
Vector<int> v2;
for (int i = 1; i <= sz; ++i)
  v2.push_back(i);
// Baigti v2 užpildymo laiko matavimą
```

3. Palyginkite kiek kartų **2 užduotyje** įvyksta konteinerių (Vector` ir `std::vector`) atminties perskirstymai užpildant 100000000 elementų. Perskirstymas įvyksta tada, kai yra patenkinama sąlyga: `capacity() == size()`, t.y. kai nelieka vietos `capacity()`naujiems elementams.
4. Jūsų trečiojo darbo programoje vietoje `std::vector` panaudokite sukurtą `Vector` ir įsitikinkite, kad naudojant `Vector` Jūsų trečiojo darbo programa veikia teisingai. 
  - atlikite spartos analizę, t.y. naudojant duomenų failą su 100000 studentų įrašų, palyginkite kiek laiko užtrunka programos veikimas naudojant `std::vector` ir `Vector` realizacijas.