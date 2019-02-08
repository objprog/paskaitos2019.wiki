# Dalintis ir atnaujinti (Git) projektus su nuotoliniais serveriais ([GitHub](http://www.github.com/), [GitLab](http://www.gitlab.com/), [Bitbucket](https://bitbucket.org/))

| Git komanda | Paaiškinimas |
| ----------- | ------------ |
| `git remote add <alias'as> <serverio-adresas>` | Pridėti nuotolinę repoziciją, prieš siunčiant (push'inant) į ją commit'us (origin yra numatytasis vardas alias'ui) |
| `git remote -v` | Parodykite visas šiuo metu sukonfigūruotas nuotolines repozicijas |
| `git push origin <branch-vardas>` | Siūsti branch'ą į nuotolinę repoziciją |
| `git push -u origin <branch-vardas>` | Siūsti branch'ą į nuotolinę repoziciją ir įsiminti dabartinį branch'ą (master yra default vardas) |
| `git push` | Siūsti atnaujinimus į nuotolinę repoziciją serveryje (į įsimintą branch'ą) |
| `git push origin --delete <branch-vardas>` | Ištrinti branch'ą nuotoliniame serveryje |
| `git pull` | Atnaujinti lokalią repozicją pagal nuotolinę versiją (atsisiūsti commit'us iš serverio) |

# Git repozicijos inicializavimas ir paruošimas push'inimui į Github'ą naudojantis Git Bash terminalu

1. Kataloge talpinančiame Jūsų (pvz. **Codeblock**) projektą įvykdykite: `git init`
2. Sukuriame `.gitignore` failą įvykdę komandą: `touch .gitignore`
3. Atsidarote `.gitignore` failą su Jūsų mėgstamu redaktoriumi (nebūtina naudoti Vim :) ) ir pridedate tokias eilutes:

```
obj/
bin/
*.cbp
*.layout
```
kuriomis pasakome, kad mes nenorime, kad Git'as sektų šiuos katalogus/failus.

4. Įvykdome `git add .`
5. Įvykdome `git commit -m "Iškalbingas pranešimas apie tai, kas buvo atlikta"`
6. Tuomet einate į GitHub ir susikuriate naują repoziciją, pvz. `Darbas1` į kurią norėsite push'inti
7. Tuomet Git Bash'e įvykdote `git remote add origin <jusu-github-repozicijos-adresas>`
8. Galiausiai viską nusiunčiame į GitHub serverį: `git push -u origin master`