Kad būtų paprasčiau suprasti __Git__ komandas, reikia pirma susipažinti kokias būsenas failas gali įgyti Git'o akimis: ![Galimos failų būsenos](https://image.slidesharecdn.com/gittutorial-150724014321-lva1-app6891/95/git-tutorial-8-638.jpg?cb=1437702443)

### Git atsisiuntimas ir konfigūravimas

Git atsisiuntimas (visoms operacinėms systemoms): [http://git-scm.com](http://git-scm.com)

| Git komanda | Paaiškinimas |
| ----------- | ------------ |
| `git config --global user.name "Vardas Pavardė"`           | Nustatykite autoriaus (Git naudodojo) vardą     |
| `git config --global user.email vardas.pavarde@mif.vu.lt`  | Nustatykite autoriaus (Git naudodojo) el. paštą |
| `git config --list`  | Patikrinti vartotojo profilį |

### Naujo projekto kūrimas ir klonavimas (atsisiuntimas) 

| Git komanda | Paaiškinimas |
| ----------- | ------------ |
| `git init`  | Inicializuoti lokalią Git repoziciją (saugyklą) dabartiniame kataloge |
| `git clone <url-adresas>` | Sukurti lokalią kopiją nuotolinės repozicijos           |