## Record Shop C
### Johdanto
Työnaiheena on musiikkiverkkokauppa, jossa myydään c-kasetteja sekä levyä ja muuta oheistavaraa. Tuoteet kategorioidaan. Käyttäjät voivat tehdä tuotteista tilauksen. Ylläpitojä voi lisätä uusia tuotteita sekä kasvattaa tai vähentää tuotteiden varastosaldoa. 
### Käyttöohje
Käyttöliittymästä on pyritty tekemään intuitiivinen. Navigointipalkista pääsee siirtymään eri näkymien välillä. Tuotteiden listaussivu toimii pääsivuna ja tuotteet listataan 10 kpl per sivu, mutta alla olevasta napista saa kaikki tuotteet näkyviin. Kaikkien tuotteiden näkymä luodaan angularilla (ei toimi jos käyttää ssl). Tuotteisiin voidaan lisätä kuva paperclip gemillä (kuvat poistuu ikävästi herokusta jokaisella buildilla). Jos käyttäjä alkaa täyttää ostoskoria ennen kirjautumista, niin ostoskorille annetaan satunnainen käyttäjä id, joka muutetaan kirjautuvan käyttäjän id:ksi kirjautumisen yhteydessä. Jos edellisellä kerralla oli koriin jäänyt tuotteita voi ostoskoria helposti käydä vaihtamassa tilaukset sivulta. 
### Testaus
Rspecillä testataan malleista ainostaan User ja Product, sillä muiden testauksessa ei ole mitään mielenkiintoa.
Suurin osa toiminnallisuudesta on pyritty testaamaan spec/feature kansiosta löytyvistä testeistä, mutta esimerkiksi tuotteen poisto ostoskorista on jätetty testaamatta data confirm scriptin takia sekä kaikkien tuotteiden listaus angularin takia.
### Datamalli
Ostoskori on vain maksamaton tilaus, joka on valittuna ostokoriksi 
![](https://github.com/emivo/wadror-project/blob/master/doc/datamalli.png?raw=true)