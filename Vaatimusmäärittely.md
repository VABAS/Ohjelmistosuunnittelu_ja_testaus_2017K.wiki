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



## Yleiset käyttötapaukset (General Use Cases)

* [Syötä työ arviointiin](Syötä työ arviointiin)
* [Arvioi kypsyysnäyte](Arvioi kypsyysnäyte)
* [Palauta työ työstöön](Palauta työ työstöön)
* [Kutsu arvioijat](Kutsu arvioijat)
* [Tee arviointi](Tee arviointi)
* [Ohjaa arviointia](Ohjaa arviointia)
* [Koosta arviointi](Koosta arviointi)

![](https://github.com/VABAS/Ohjelmistosuunnittelu_ja_testaus_2017K/blob/master/use_case.png)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:--|:--|
| REQ001 | Opiskelija voi vaihtaa arvioinnissa olevaa versiota jos ohjaaja ei ole nostanut työtä arviointiin |
| REQ002 | Työn ohjaaja (käyttäjätili) voi pudottaa työn pois arvioinnista |
| REQ003 | Työn ohjaaja (käyttäjätili) voi nostaa työn arviointiin |
| REQ004 | Työtä ei voi nostaa arviointiin, jos kypsyysnäytettä ei ole merkitty tehdyksi |
| REQ005 | Työn ohjaaja voi kutsua arvioijan järjestelmän käyttäjätunnusten perusteella |
| REQ006 | Työn ohjaaja voi kutsua arvioijan sähköpostiosoitteen perusteella |
| REQ007 | Työn ohjaaja voi asettaa arvioinneille takarajan |
| REQ008 | Arvioija voi tarkastella työtä myös käyttäjäkohtaisen linkin takaa ilman autentikointia |
| REQ009 | Arvioija voi arvioida työn myös käyttäjäkohtaisen linkin takaa ilman autentikointia |
| REQ010 | Arvioinnin voi tallentaa luonnoksena |
| REQ011 | Arvioija ei voi muuttaa arviota kun se on tallennettu valmistuneeksi |
| REQ012 | Työn ohjaaja voi tarkastella arvioinnin edistymistä arvioijakohtaisesti |
| REQ013 | Ohjaaja voi koostaa arvioinnin kun kaikki arvioijat ovat arvostellee työn |
| REQ014 | Opiskelija saa ilmoituksen arvioinnin valmistumisesta sähköpostitse |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:--|:--|
| REQ015 | Arvioinnissa voi olla kerrallaan yksi versio |
| REQ016 | Opiskelija näkee arvioinnin tilana kesken/arviointi tehty/arvosana annettu kun työ on syötetty arviointiin |
| REQ017 | Arvioijien minimi määrä määritellään palvelun konfiguraatiossa |
| REQ018 | Arvioijien maksimi määrä määritellään palvelun konfiguraatiossa |
| REQ019 | Arvioijien täsmällinen määrä on määriteltävissä työkohtaisesti |
| REQ020 | Arviointiasteikko määritellään palvelun konfiguraatiossa |
| REQ021 | Arviointikriteerit määritellään palvelun konfiguraatiossa |
| REQ022 | Arvioinnin osa-alueet määritellään palvelun konfiguraatiossa |
| REQ023 | Arvioinnin painotukset määritellään palvelun konfiguraatiossa |


### Tietoturva?

| Id | Vaatimuksen kuvaus |
|:--|:--|
| REQ024 | Arviointilinkkien on oltava niin satunnaisia, ettei kolmas osapuoli voi niitä arvata |
| REQ025 | Järjestelmän käyttäjätilien salasanojen monimutkaisuusvaatimus on oltava konfiguroitavissa |
| REQ026 | Järjestelmän on osattava tunnistaa ja suodattaa 'bruteforce'-hyökkäykset |
| REQ027 | Käyttäjätili on voitava konfiguroida lukkiutumaan kun salasana arvataan väärin X-kertaa |
| REQ028 | Kaikki palvelun elementit on tarjottava suojatun yhteyden yli |


### Käytettävyys

| Id | Vaatimuksen kuvaus |
|:--|:--|
| REQ029 | Käyttöliittymässä on huomioitava värisokeat |


## Palvelu MockUp-prototyyppi

[Linkki prototyyppiin](https://ninjamock.com/s/9449H)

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

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Työn syöttäminen](Työn syöttäminen) | 2 | |
| [Työn katselu](Työn katselu) | 2 | |
| [Arviointi](Arviointi) | 1 | |
| [Yhteenveto](Yhteenveto) | 3 | |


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

