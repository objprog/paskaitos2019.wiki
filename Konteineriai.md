# Turinys

- [Konteinerių tipai](#tipai)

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