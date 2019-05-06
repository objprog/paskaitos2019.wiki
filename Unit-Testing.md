# Kas yra Unit Testing?

- **Unit Testing** - tai programinės įrangos testavimo metodas, pagal kurį testuojami atskiri programinio kodo blokai (unit'ai, dažniausiai tai yra **funkcijos**), kurių metu yra siekiama nustatyti, ar tie unit'ai veikia teisingai ir yra tinkami naudoti programoje.
- Unit Testing'as užtikrina, kad visas kodas atitinka dizaino specifikacijas ir elgiasi, taip kaip buvu numatyta.
- Jo tikslas - atskirti kiekvieną reikšmingą programos dalį ir parodyti, kad atskiros dalys veikia teisingai.

# Kam mums reikalingas Unit Testing'as?

- Norint nustatyti problemas kūrimo (_developinimo_) pradžioje
- Palengvina kodo atnaujinimą
  - Padeda pertvarkant ir atnaujinant kodą nesijaudinti dėl programos funkcijų pažeidimo.
- Supaprastina kodo integravimą
  - Padeda lengviau parašyti integravimo testus
- Gali būti naudojamas kaip formalus projekto dizainas, t.y. pirma parašote testus, ko tikitės iš tam tikrų funkcijų, o tik vėliau jas realizuojate. Ši koncepcija vadinama: [Test Driven Development (TDD)](https://en.wikipedia.org/wiki/Test-driven_development)

# CLion ir Unit Testing'as  

Gera žinia, kad **CLion** yra integravęs [3 labai populiarius](https://blog.jetbrains.com/clion/2017/09/clion-2017-3-eap-boost-test-support/) Unit Testing'o [C++ framework'us](https://en.wikipedia.org/wiki/List_of_unit_testing_frameworks#C++): [Google Test](https://github.com/google/googletest), [Boost.Test](https://www.boost.org/doc/libs/1_65_1/libs/test/doc/html/index.html) ir [Catch](https://github.com/catchorg/Catch2).

- Plačiau apie tai galite paskaityti: https://www.jetbrains.com/clion/features/unit-testing.html
- O taip pat žvilgtelėti: 

[![Google Test](http://img.youtube.com/vi/8Up5eNZ0FLw/0.jpg)](http://www.youtube.com/watch?v=8Up5eNZ0FLw "Google Test support in CLion")


# Literatūros šaltiniai

1. [**StackOverflow**: What is unit testing and how do you do it?](https://stackoverflow.com/questions/652292/what-is-unit-testing-and-how-do-you-do-it)
2. [**CLion**: Unit testing](https://www.jetbrains.com/clion/features/unit-testing.html)