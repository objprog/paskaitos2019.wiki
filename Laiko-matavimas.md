# Programos spartos matavimas

![](img/programmers-clock.jpg)

# Turinys

1. [Motyvacija](#motyvacija)
2. [`std::chrono` biblioteka](#chrono)
3. [Klasė skirta laiko matavimui](#class-timing)
4. [Komentarai dėl laiko matavimo](#patarimai)

<a name="motyvacija"/>

# Motyvacija

- Viena iš labiausiai akivaizdžių ir reikalingų bibliotekų, kurią turi turėti programavimo kalbą yra skirta darbui su laiku.
- Tokią biblioteką suprojektuoti yra gana sudėtinga.
- Praeityje naudoti interfeisai (`C, POSIX`) keitėsi matavimo tikslumu: nuo sekundžių iki milisekundžių, tuomet iki mikrosekundžių ir galiausiai iki nanosekundžių.
- Bėda ta, kad kiekvienam atnaujinimui buvo sukurta vis nauja sąsaja (interfeisas).
- Dėl šios priežasties `C++11` standarte buvo pasiūlyta tikslumui neutrali biblioteka.
- Ši biblioteka paprastai vadinama __chrono biblioteka__, nes jos funkcijos yra apibrėžtos `<chrono>`.

<a name="chrono"/>

# `std::chrono` biblioteka

## Laikrodžiai, trukmė, laiko taškas ir epocha

- `C++11` standarte atsiradusi laiko matavimui skirta `std::chrono` biblioteka yra labai funkcionali ir išsprendė ankstesniuose `C++` standartuose buvusias problemas.
- `chrono` biblioteka sukurta atsižvelgiant į tai, kad **laikmačiai** (*timers*) ir **laikrodžiai** (*clocks*) gali skirtingose sistemose skirtis, o laikui bėgant tikslėti.
- Tikslumui neutrali koncepcija sukurta atskyrus **trukmę** (*duration*) ir **laiko tašką** ("*timepoint*") nuo konkrečių laikrodžių.
- **Trukmė** (*duration*) yra apibrėžiama, kaip **ticks**'ų skaičius per tam tikrą laiko vienetą. Pvz. "3 minučių trukmė" suprantama, kaip 3 (vienos) minutės trukmės **ticks**'ai.
- **Laiko taškas** (*timepoint*) apibrėžiamas per trukmę ir laiko pradžią (vadinamą **epocha**). Tipiškas pavyzdys yra laiko taškas žymintis: "2000 metų vidurnaktį", kuris suprantamas kaip "1 262 300 400 sekundžių nuo 1970-01-01 dienos" (ši diena yra UNIX ir POSIX sistemų laikrodžių epocha).

![](img/timepoint-duration.jpg)

# `std::chrono` naudojimo pavyzdys

Deja, bet `std::chrono` naudojimas nėra labai patogus.

```cpp
#include <iostream>
#include <chrono>
#include <vector>

int main() {
    auto start = std::chrono::high_resolution_clock::now();  // Paleisti
    std::vector<int> v;
    for (size_t i = 0; i < 10000000; ++i)
        v.push_back(i);
    auto end = std::chrono::high_resolution_clock::now();    // Stabdyti
    std::chrono::duration<double> diff = end-start;          // Skirtumas (s)
    std::cout << "10 000 000 elementų užpildymas užtruko: "
              << diff.count() << " s\n";
}
```

<a name="class-timing"/>

# Laiko matavimo klasė

Patogu yra susikurti `Timer` (laikmačio) klasė, paremtą `std::chrono` biblioteka ir kurios pagalba pasidarome patogų interfeisą laiko matavimo valdymui:

```cpp
// Timer.hpp
class Timer {
private:
  // per using sutrumpiname ilgus chrono bibliotekos tipus
  using hrClock = std::chrono::high_resolution_clock;
  using durationDouble = std::chrono::duration<double>;
  std::chrono::time_point<hrClock> start;
public:
	Timer() : start{ hrClock::now() } {}
	void reset() {
		start = hrClock::now();
	}
	double elapsed() const {
		return durationDouble (hrClock::now() - start).count();
	}
};
```

# Laiko klasės naudojimo pavyzdys

```cpp
#include <iostream>
#include <chrono>
#include <vector>
#include "Timer.hpp" 

int main() {
    Timer t;  // Paleisti
    std::vector<int> v;
    for (size_t i = 0; i < 10000000; ++i)
        v.push_back(i);
    std::cout << "10 000 000 elementų užpildymas užtruko: "
              << t.elapsed() << " s\n";
}
```

<a name="patarimai"/>

# Komentarai dėl laiko matavimo

1. Įsitikinkite, kad sukompiliavote naudodame `release`, o ne `debug`, nes `debug` programa veikia gerokai lėčiau.
2. Eksperimentą pakartokite keletą kartų, pvz. 5-10 ir imkite vidurkinius rezultatus.
3. Eksperimentų metu geriausia, kad kompiuteris nedarytų jokių kitų veiksmų, galinčių įtakoti laiko matavimus.

# Literatūra

1. [**5.7. Clocks and Timers** iš *C++ Standard Library, The: A Tutorial and Reference, 2nd Edition*](http://www.informit.com/articles/article.aspx?p=1881386&seqNum=2)
2. [http://en.cppreference.com/w/cpp/header/chrono](http://en.cppreference.com/w/cpp/header/chrono)

![right,original](img/programmers-clock-funny-1.jpg)

