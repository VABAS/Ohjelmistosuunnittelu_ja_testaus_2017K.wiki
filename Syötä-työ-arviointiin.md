Käyttäjä syöttää uuden version työstään arviointin.

## Kuva

![](https://github.com/VABAS/Ohjelmistosuunnittelu_ja_testaus_2017K/blob/master/syota-tyo-arviointiin-uc-uml.png)


* **Laatija:** Jesse Siekkinen
* **Päiväys:** 6.3.2017
* **Versio:** 1.0.0
* **Prosessi:** Arviointiprosessin aloitus
	
### Käyttäjäroolit

* Opiskelija: Oikeus lisätä pyydetty työ järjestelmään. 
* Ohjaaja: Oikeus pyytää uutta työtä järjestelmään ja hallinnoida ohjattaviensa töitä.
* Muut: Oikeus katsella töitä joissa on arvioijana.

### Esitiedot/ehdot

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	
  * Esim. Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeron järjestelmään. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus

 1. Ohjaaja pyytää työn tekijältä tiedostoa.
 2. Järjestelmä ilmoittaa käyttäjälle, jolta tiedostoa on pyydetty.
 3. Opiskelija lähettää pyydetyn tiedoston.
 4. Järjestelmä tarkastaa, että tiedosto voidaan muuntaa PDF-muotoon (P1)
 5. Järjestelmä muuntaa tiedoston pdf-muotoon.
 6. järjestelmä ilmoittaa ohjaajalle, että työ on ladattu järjestelmään.

### Poikkeukset
 
   * P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoston muoto ei ole tuettu.
	
### Lopputulos	

Työ on ladattu järjestelmään ja arviointiprosessi voi edetä. Arvioitsijat pääsevät katselemaan ladattua tiedostoa kun ohjaaja-opettaja on nostanut työn arviointiin.


### Käyttötiheys



### Muuta



# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!
