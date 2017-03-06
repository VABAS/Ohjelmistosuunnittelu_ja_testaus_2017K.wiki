Kypsyysnäytteen arviointi, joka suoritetaan siihen nimetyn henkilön toimesta. Tässä dokumentissa kyseistä henkilöä kutsutaan nimellä *kypsyysnäytteen arvioija*.

## Kuva

![](https://github.com/VABAS/Ohjelmistosuunnittelu_ja_testaus_2017K/blob/master/arvioi-kypsyysnayte-uc-uml.png)

* **Laatija:** Jesse Siekkinen
* **Päiväys:** 6.3.2017
* **Versio:** 1.0.0
* **Prosessi:** Arviointiprosessin aloitus

	
### Käyttäjäroolit

* Ohjaaja: Oikeus nostaa työ arviointiin
* Opiskelija: Oikeus nähdä arvioinnin tila
* Kypsyysnäytteen arvioija: Oikeus merkitä kypsyysnäyte hyväksytyksi tai hylätyksi.

### Esitiedot/ehdot	

* Työlle on ladattuna katseltavissa oleva versio.
* Ohjaaja on nostanut työn arviointiin.


### Käyttötapauksen kuvaus

 1. Ohjaaja nostaa työn arviointiin
 2. Järjestelmä ilmoittaa kypsyysnäytteen arvioijalle.
 3. Kypsyysnäytteen arvioija merkitsee kypsyysnäytteen hyväksytyksi tai hylätyksi
 4.
    1. Järjestelmä sallii työn etenemisen arvioinnissa.
    2. Järjestelmä pudottaa työn takaisin työstöön.
 5. Järjestelmä ilmoittaa tuloksesta opiskelijalle ja ohjaajalle.


### Poikkeukset
 
...

	
### Lopputulos	

Kypsyysnäytteen hyväksytty suoritus sallii arviointiprosessin etenemisen. Hylätty suoritus pakottaa jatkamaan työn työstämistä ja se on syötettävä arviointiin uudelleen kunnes kypsyysnäyte hyväksytään.


### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

...


# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!