# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma](#julkaisun-suunnitelma)
* [Palvelun/ohjelmiston arkkitehtuuri](#palvelunohjelmiston-arkkitehtuuri)
* [Testaus ja laadunvarmistus](#arkkitehtuuriinteknologiaan-liityv%C3%A4t-vaatimukset)
* [Lähteet](#dokumentit-standardit-ja-l%C3%A4hteet)

## Johdatus

Jamkilla on olemassa päätötöitä varten arviointiohjelma, mikä ei toimi aivan halutulla tavalla. Halutaan uusi järjestelmä, mikä palvelee kattavammin, tehokkaammin ja on kaikin puolin nätimmän näköinen. Tässä työssä keskitytään opinnäytetöiden palautusjärjestelmän arviointityökalun parantamiseen.


### Palvelukuvaus

Nykyistä järjestelmää halutaa muuttaa niin, että uusi sisältäisi enemmän automatisoidumman ja kattavamman palvelun päättötöiden palautukseen ja sen arviointiin. Ensimmäisessä vaiheessa opiskelija jättää palveluun aihe-ehdotuksen jota voi alkaa työstämään vasta kun aihe on koulutusvastaan toimesta hyväksytty. Opinnäytetyölle on oltava ulkopuolinen tilaaja ja  sille on määritelty ohjaaja 1 ja ohjaaja 2. Hyväksymisen jälkeen työ etenee yhdessä opiskelijan ja päättötyön ohjaajan/ohjaajien sekä tilaajan kanssa. Valmistunut opinnäytetyö lähetetään järjestelmän kautta ensin kieliarviointiin mistä puoltavan lausunnon jälkeen se toimitetaan arviontiin ohjaajille, tilaajalle, opiskelijalle itselle sekä vertaisarvioijalle. Kaikki edellä mainitut henkilöt arvioivat opinnäytetyön ennalta määrättyjen speksien mukaisesti. Kun kaikki arvostelijat on antanut työlle arvosanan, opinnäytetyö etenee opinnäytetyöryhmälle lopullista arvosanan määrittelyä varten.
### Vaatimusmäärittelytyön tilaaja

Narsu ja Paavo

### Vaatimusmäärittelyn toimittaja

Antti Hakala
K5928

## Asiakastarina

Tilaajan asiakastarina

Tapio Tutori on työn tilaaja, jota voisi kuvitella myös Karo Sahariseksikin. Hän on antanut opiskelijalle toimeksiannon arviointiohjelman parantamisesta. Hän pitää aloituspalaverin oppilaan ja ohjaavan opettajan kanssa. Työn tilaaja saa valmiin tuotteen, pistää tarvittaessa fyffet opiskelijan tilille ja antaa arvion insinöörityöstä.

[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

Sidosryhmät | Rooli
--- | ---
[Ville Valmistuja](https://github.com/k5928/testirepo/wiki/1.2.2-Ville-Valmistuja) | Opiskelija
[Tapio Tutor](https://github.com/k5928/testirepo/wiki/1.2.4-Tapio-Tutor) | Tilaaja
[Olli Opettaja](https://github.com/k5928/testirepo/wiki/1.2.7-Olli-Opettaja) | Ohjaaja 1
[Eppu Kakkosopettaja]()|Ohjaaja 2
[Ville Vihavainen](https://github.com/k5928/testirepo/wiki/1.2.5-Ville-Vihavainen) | Koulutusvastaava
[Elli Evil](https://github.com/k5928/testirepo/wiki/1.2.6-Elli-Evil) | Evilmind
[Matti Opiskelija]() | Opiskelijakollega

Sidosryhmiä opinnäytetyön arviointityökalussa on 6+: Opiskelija, joka jättää opinnäytetyön arvioitavaksi ja tekee työlle itsearvioinnin. Työn tilaaja arvioi opinnäytetyön omasta näkökulmasta. Koulun puolesta opinnäytetyön arvioi ohjaaja 1, ja ohjaaja 2. Vertaisarvioinnin tekee opiskelijakollega. Lisäksi yksi vihamielinen henkilö, joka haluaa sabotoida kaikkea.

[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)

## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/k5928/testirepo/blob/d8ec6c6987a2f4ae09a38affced4b73b29a6f105/sidosryhmakartta.jpg)

## Asiakaspolku (Customer Journey)

![](https://github.com/k5928/testirepo/blob/16d36400d864de2806fb6ed3a39e3b8b684b37c6/Palvelupolku_opiskelija.jpg)

Opiskelija jättää opinnäytetyön arviointityökaluun arvioitavaksi. Arviointityökalu lähettää opiskelijalle itselleen pyynnön tehdä opinnäytetyölle itsearvioinnin. Arviointityökalu opastaa ja auttaa arvioinnin tekemisessä ja muodostaa opiskelijan tekemien valintojen perusteella muodostamaan työstä arvosanan, jonka opiskelija lähettää järjestelmässä eteenpäin lopullisen arvosanan määrittelyä varten.

[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)




| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)



![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 

[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)



[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)

### Suorituskyky? (Performance)

Palvelu halutaan toimivan sujuvasti verkossa tietokoneella sekä tabletilla. 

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


Palvelun mockup-prototyyppi on luotu FluidUI-työkalulla, missä näytetään pääasialliset toiminnallisuudet.

[Linkki Fluidui](https://www.fluidui.com/editor/live/preview/p_eqgAwa2cqXoGmnuBvByrVHKO1FAmrseB.1487420784764)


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

[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)

## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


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

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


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

