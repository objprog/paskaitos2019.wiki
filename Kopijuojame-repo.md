# Naujos git repozicijos kūrimas senosios pagrindu

1. Nusikloninate (__clone__) Jūsų pačių antrojo darbo repoziciją __su pilna git istorija__ į PC:                                         
   - `git clone https://github.com/USERNAME/FIRST-REPOSITORY.git`
   - Nusikopijuojate katalogą (folder'į) kuriame buvo atliekamas antrasis darbas su Git repozicija į naują katalogą. 
2. Susikuriate [github.com](github.com) trečiąjam darbui skirtą __naują tuščią__ repoziciją: `https://github.com/USERNAME/SECOND-REPOSITORY`
3. Susiejate __1-ąjame žingsnyje__ nusiklonintą/nusikopijuotą 2-ojo darbo repoziciją su __2-ąjame žingsnyje__ susikurta nauja repozicija, t.y. pakeičiame github adresą į naują repoziciją:                                  `git remote set-url origin https://github.com/USERNAME/SECOND-REPOSITORY.git`

Išsamiau dėl 3-ojo žingsnio galite paskaityti: https://help.github.com/articles/changing-a-remote-s-url/