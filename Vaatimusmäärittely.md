# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Tavoitteena on kehittää opinnäytetyön **arviointiin** alusta, joka osaltaan sekä
helpottaa että yhdenmukaistaa arviointiprosessia. Palvelun tilaajan mukaan
nykyinen paperisiin lomakkeisiin pohjautuva prosessi on liian hankala ja on
omiaan aiheuttamaan vaihtelevia toimintatapoja arvostelussa.

### Palvelukuvaus
Toteutettavan palvelun on tarkoitus toimia WEB-selaimella, jotta käytön kynnys
olisi mahdollisimman matala ja aikaisemmin mainittujen paperisten lomakkeiden
käyttäminen saataisiin minimiinsä. Palvelu tarjoaa opinnäytetyön ohjaajalle
helpon kokonaiskuvan arvioinnin edistymisestä sen eri vaiheissa ja arvioinnin
päättyessä standardimallisen dokumentin arvioinnin tuloksista. Käyttäjien
identikoiminen toteutaan järjestelmän käyttäjätunnuksilla, mutta käyttäjä on
mahdollista valtuuttaa myös ulkoisella autentikoinnilla (saml tai vast.).
Yksittäisiä arvioitsijoita on myös mahdollista kutsua suorittamaan omat
toimenpiteensä vaikkapa sähköpostitse kertakäyttöisten linkkien avulla,
jolloin muuta autentikointia ei tarvita.

### Vaatimusmäärittelytyön tilaaja



### Vaatimusmäärittelyn toimittaja



## Asiakastarina
Järjestelmän pääasiakas on opiskelija joka tekee opinnäytettä. Hän aloittaa arviointijärjestelmän käyttämisen kun saa
työnsä sellaiseen vaiheeseen, että se voitaisiin hänen mielestään arvioida. Tässä vaiheessa hän syöttää työnsä
järjestelmään jolloin järjestelmä siirtyy esiarviointitilaan. Ohjaaja palauttaa työn tarvittaessa takaisin työstövaiheeseen. Jossain vaiheessa ohjaaja siirtää työn arviointitilaan ja kutsuu tarvittaessa muut arvioitsijat järjestelmään. Kun kaikki arvioitsijat ovat hoitaneet arviointinsa, koostaa ohjaaja arvioinnin ja siirtää työn arvioiduksi jolloin arviointi tulee näkyviin opiskelijalle.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

* [Asiakasprofiili 1](Asiakasprofiili1)
* [Asiakasprofiili 2](Asiakasprofiili2)
* [Asiakasprofiili 3](Asiakasprofiili3)

## Sidosryhmäkuva (Stakeholder map)

![Sidosryhmäkuva](https://github.com/VABAS/Ohjelmistosuunnittelu_ja_testaus_2017K/blob/master/sidosryhma.png)

## Asiakaspolku (Customer Journey)
![Asiakaspolku](https://github.com/VABAS/Ohjelmistosuunnittelu_ja_testaus_2017K/blob/master/customer_journey.png)

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

 * Arvioinnissa voi olla kerrallaan yksi versio
 * Työn ohjaaja (käyttäjätili) voi
   * pudottaa työn pois arvioinnista
   * nostaa sen arviointiin
 * Työn ohjaaja voi kutsua arvioijan
   * järjestelmän käyttäjätunnusten perusteella
   * sähköpostiosoitteen perusteella
 * Arvioijien minimi määrä määritellään palvelun konfiguraatiossa
 * Arvioijien maksimi määrä määritellään palvelun konfiguraatiossa
 * Arvioija voi tarkastella työtä myös käyttäjäkohtaisen linkin takaa ilman autentikointia
 * Arvioija voi arvioida työn myös käyttäjäkohtaisen linkin takaa ilman autentikointia
 * Työn ohjaaja voi tarkastella arvioinnin edistymistä arvioijakohtaisesti
 * Opiskelija näkee arvioinnin tilana kesken/arviointi tehty/arvosana annettu
 * Ohjaaja voi koostaa arvioinnin kun kaikki arvioijat ovat arvostellee työn
 * Opiskelija saa ilmoituksen arvioinnin valmistumisesta sähköpostitse


## Yleiset käyttötapaukset (General Use Cases)
![](https://github.com/VABAS/Ohjelmistosuunnittelu_ja_testaus_2017K/blob/master/use_case.png)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

