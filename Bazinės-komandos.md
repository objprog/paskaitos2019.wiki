# Bazinės Git komandos

| Git komanda | Paaiškinimas |
| ----------- | ------------ |
| `git status` | Patikrinti git repozicijos statusą |
| `git add <failo-vardas>` | Pridėti (angl. _stage_) naują/modifikuotą failą (į index sritį) kitam commit'ui |
| `git add -A` | Pridėti (stage) visus naujus ir modifikuotus vailus į index sritį |
| `git commit`  | Commit'inti išsaugotus (stage'intus) failus (index srityje) |
| `git commit -m "Commit žinutė"` | Commit'inti išsaugotus (stage'intus) failus (index srityje) neatveriant Vim ar kito redaktoriaus commit'o žinutės rašymui |
| `git commit -a` | Dvi komandos: `git add + git commit` vienoje |
| `git rm -r <failo-vardas>` | Ištrinti failą/katalogą iš Git repozicijos |
| `git log` | Parodyti repozicijos commit'ų istoriją naudojant standartinį formatą |
| `git log --summary` | Parodyti išsamią repozicijos commit'ų istoriją |t
| `git diff` | Parodyti unstaged skirtumus tarp index srities ir darbinio katalogo |