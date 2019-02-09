# Įrėmintas pasisveikinimas

# Turinys

- [Užduoties formuluotė](#formuluote)
- [Reikalavimai skirtingoms programos versijoms](#reikalavimai)

<a name="formuluote"/>

# Užduoties formuluotė

Programa turi nuskaityti vartotojo **vardą** (pvz. Remigijus) ir **atspausdinti** "įrėmintą" pasisveikinimą:

```console
***********************
*                     *
* Sveikas, Remigijus! *
*                     *
***********************
```
- Pirmoje eilutėje prasideda rėmelis, kuris yra simbolių `*` seka. Rėmelio ilgis priklauso nuo:
  - įvesto vartotojo vardo ilgio;
  - pasisveikinimo "Sveikas, ";
  - tarpo ir `*` simbolio rėmelio pradžioje ir pabaigoje.
- Antroji eilutė prasideda ir baigiasi * simboliu, o vidus užpildytas reikiamu skaičiumi tarpo simbolių.
- Trečioji eilutė susideda iš *, tarpo, pasisveikinimo, tarpo ir *.
- Kervirta ir penkta eilutės bus analogiškos antrąjai ir pirmąjąi.

<a name="reikalavimai"/>

# Reikalavimai skirtingoms programos versijoms

- Reikalavimai versijai `(v0.1)` **(Terminas: 2019-02-14 ❤️)**:
  - Realizuokite programą, pagal [Užduoties formuluotė](#formuluote) aprašymą ir taip, kad kiekviena iš 5-ų "rėmelio" eilučių būtų saugoma atskirame kintamajame.
  - Realizuotą programą turite patalpinti github (ar alternatyvioje, pvz. gitlab, bitbucket) repozicijoje, kurioje būtų tik Jūsų kurti (_source_) failai, t.y. jokių naudojamo IDE "šiukšlių".
  - Kiekvienai iš versijų, sukurkite atskirą releas'ą.
- Reikalavimai versijai `(v0.2)` **(Terminas: 2019-02-14 ❤️)**:
  - Modifikuokite versiją `(v0.1)` taip, kad jeigu vartotojas yra moteris, tuomet vietoj `"Sveikas, "` rašytų `"Sveika, "`.
- Reikalavimai galutinei pirmosios užduoties versijai `(v1.0)` **(Terminas: 2019-02-14 ❤️)**:
  - Modifikuokite versiją `(v0.2)` taip, kad nereiktų kiekvienos eilutės saugoti atskirame kintamajame.
  - Realizuokite galimybę vartotojui nurodyti rėmelio plotį (eilučių skaičių), taip, kad pasisveikinimas išliktų rėmelio viduje.
  - Galutinėje versijoje repozicijos `README` faile turi būti aprašyta: 
    - ką programa atlieka;
    - visi programos releasai;
    - įdiegimo instrukcija ir kaip programa naudotis. Pavyzdinė repozicija pateikta: [https://github.com/objprog/pasisveikinimas](https://github.com/objprog/pasisveikinimas)