# Šakojimas (angl. _branch_) ir suliejimas (angl. _merge_)

| Command | Description |
| ------- | ----------- |
| `git branch` | Parodyti visus branch'us (žvaigždutė pažymi šiuo metu aktyvų) |
| `git branch -a` | arodyti visus (lokalius ir nuotolinius) branch'us |
| `git branch <branch-vardas>` | Sukurti naują branch'ą |
| `git branch -d <branch-vardas>` | Ištrinti branch'ą |
| `git push origin --delete <branch-vardas>` | Ištrinti nuotolinį branch'ą (serveryje) |
| `git checkout -b <branch-vardas>` | Sukurti naują branch'ą ir persijungti į jį |
| `git checkout -b <branch-vardas> origin/<branch-vardas>` | Klonuoti nuotolinį branch'ą ir persijungti į jį |
| `git checkout <branch-vardas>` | Persijungti iš vieno branch'o į kitą branch'ą |
| `git checkout -- <failo-vardas>` | Išmesti (panaikinti) failo pakeitimus |
| `git merge [<branch-vardas>` | Sulieti (merge) branch'ą į šiuo metu aktyvų branch'ą |