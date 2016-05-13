## Record Shop C
### Johdanto
Työnaiheena on musiikkiverkkokauppa, jossa myydään c-kasetteja sekä levyä ja muuta oheistavaraa. Tuoteet kategorioidaan. Käyttäjät voivat tehdä tuotteista tilauksen. Ylläpitojä voi lisätä uusia tuotteita sekä kasvattaa tai vähentää tuotteiden varastosaldoa. 
### Käyttöohje
Käyttöliittymästä on pyritty tekemään intuitiivinen. Navigointipalkista pääsee siirtymään eri näkymien välillä. Tuotteiden listaussivu toimii pääsivuna ja tuotteet listataan 10 kpl per sivu, mutta alla olevasta napista saa kaikki tuotteet näkyviin. Kaikkien tuotteiden näkymä luodaan angularilla.
### Testaus
Rspecillä testataan malleista ainostaan User ja Product, sillä muiden testauksessa ei ole mitään mielenkiinto.
Suurin osa toiminnallisuudesta on pyritty testaamaan spec/feature kansiosta löytyvistä testeistä, mutta esimerkiksi tuotteen poisto ostoskorista on jätetty testaamatta data confirm scriptin takia.
### Datamalli
![](https://github.com/emivo/wadror-project/blob/master/doc/datamalli.png?raw=true)