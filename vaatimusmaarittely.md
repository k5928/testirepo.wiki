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

Sidosryhmiä opinnäytetyön arviointityökalussa on 6+: Opiskelija, joka jättää opinnäytetyön arvioitavaksi ja tekee työlle itsearvioinnin. Työn tilaaja arvioi opinnäytetyön omasta näkökulmasta. Koulun puolesta opinnäytetyön arvioi ohjaaja 1, ja ohjaaja 2. Vertaisarvioinnin tekee opiskelijakollega. Lisäksi yksi vihamielinen henkilö, joka haluaa sabotoida kaikkea.

Sidosryhmät | Rooli
--- | ---
Opiskelija 1 | Henkilö joka tekee opinnäytetyön. Tekee opinnäytetyöstä itsearvioinnin
Tilaaja | Yrityksen edustaja, jolla on tutkittava aihe, josta opinnäytetyö tehdään. Arvioi työn.
Ohjaaja 1 | Opinnäytetyölle koulutusvastaavan määrittämä ohjaaja, joka auttaa ja opastaa opiskelijaa opinnäytetyön tekemisessä. Arvioi työn
Ohjaaja 2 | Arvioi toisena koulun edustajana opinnäytetyön
Opiskelija 2 | Suorittaa Opiskelija 1:n opinnäytetyölle vertaisarvioinnin
Evil Mind | Haluaa häiritä arviointiprosessin tekoa.

### Profiilikuvaukset
* [Ville Valmistuja (Opiskelija 1](https://github.com/k5928/testirepo/wiki/1.2.2-Ville-Valmistuja)
* [Tapio Tutor (Työn tilaaja](https://github.com/k5928/testirepo/wiki/1.2.4-Tapio-Tutor)
* [Olli Opettaja (Ohjaja 1)](https://github.com/k5928/testirepo/wiki/1.2.7-Olli-Opettaja) 
* [Eppu Kakkosopettaja (Ohjaaja 2)]()
* [Ville Vihavainen (Koulutusvastaava)](https://github.com/k5928/testirepo/wiki/1.2.5-Ville-Vihavainen) 
* [Elli Evil (EvilMind)](https://github.com/k5928/testirepo/wiki/1.2.6-Elli-Evil) 
* [Matti Opiskelija (Opiskelija 2)]()  



[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)

## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/k5928/testirepo/blob/d8ec6c6987a2f4ae09a38affced4b73b29a6f105/sidosryhmakartta.jpg)

## Asiakaspolku (Customer Journey)

![](https://github.com/k5928/testirepo/blob/16d36400d864de2806fb6ed3a39e3b8b684b37c6/Palvelupolku_opiskelija.jpg)

Opiskelija jättää opinnäytetyön arviointityökaluun arvioitavaksi. Arviointityökalu lähettää opiskelijalle itselleen pyynnön tehdä opinnäytetyölle itsearvioinnin. Arviointityökalu opastaa ja auttaa arvioinnin tekemisessä ja muodostaa opiskelijan tekemien valintojen perusteella muodostamaan työstä arvosanan, jonka opiskelija lähettää järjestelmässä eteenpäin lopullisen arvosanan määrittelyä varten.

[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

## Yleiset käyttötapaukset (General Use Cases)

### Use Case 1

![](https://github.com/k5928/testirepo/blob/master/usecase2.jpg?raw=true)

* [USE CASE 1](https://github.com/k5928/testirepo/wiki/USE-CASE-1:-Opinn%C3%A4ytety%C3%B6n-siirt%C3%A4minen-arviointivaiheeseen)

### Use Case 2

![](https://github.com/k5928/testirepo/blob/master/Untitled%20Diagram.jpg?raw=true)

** [USE CASE 1](https://github.com/k5928/testirepo/wiki/USE-CASE-1:-Opinn%C3%A4ytety%C3%B6n-siirt%C3%A4minen-arviointivaiheeseen)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

* FR001 Järjestelmä lähettää jokaiselle arvioitsijalle uniikin linkin arvioinnin tekemistä varten 
* FR002 Ainoastaan ohjaaja 1 näkee muiden tekemät arvioinnit
* FR003 Ohjaaja 1 näkee muiden tekemät arviot vasta kun on tehnyt oman arvionsa
* FR004 Järjestelmä muodostaa keskiarvioisen arvosanan tehtyjen arvioiden perusteella
* FR005 Arviota tulee voida antaa myös vapaamuotoisena tekstinä
* FR006 Arviointia tulee voida tehdä samalla kun lukee opinnäytetyötä
* FR007 Arvio tulee voida tallettaa ja palata myöhemmin jatkamaan arviontia
* FR008 Järjestelmään tulee voida rekisteröityä, jolloin omat tehdyt arviot jää itselle nähtäville
* FR009 Opinnäytetyön voi ladata itselle esim. pdf-muodossa mobiililaitteelle lukemista varten
* FR010 Ohjaaja 1 voi määritellä uudelleen opinnäytetyön arvioijat (esim. vertaisarvioijan)

[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

* NFR001 Arviointityökalun tulee toimia riippumatta selaimesta
* NFR002 Arviointityökalu toimii myös mobiilina
* NFR003 Kirjautuminen/rekisteröityminen ei ole välttämättömyys
* NFR004 Opinnäytetyö on ladattavissa pdf-muodossa
* NFR005 Opinnäytetyön arviointityökalun näkökulmat ovat erilaisia kun arvioija on tilaaja, ohjaaja tai opiskelija


[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)

### Suorituskyky? (Performance)

* P001 Järjestelmä toimii sulavasti selaimella
* P002 Mopo keulii


### Tietoturva?

* T001 Rekisteröityminen vaatii varmenteen
* T002 Arvioitsijoille lähetettävä linkki on tarpeeksi pitkä ettei muita linkkejä voisi arvata.

### Käytettävyys

* K001 Palvelu halutaan toimivan sujuvasti verkossa tietokoneella sekä tabletilla.
* K002 Järjestelmä on ulkoasu on yhtenäinen 

## Ominaisuudet

[ylös](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#vaatimusm%C3%A4%C3%A4rittely)

## Palvelu MockUp-prototyyppi


Palvelun mockup-prototyyppi on luotu FluidUI-työkalulla, missä näytetään pääasialliset toiminnallisuudet.

[Linkki Fluidui](https://www.fluidui.com/editor/live/preview/p_eqgAwa2cqXoGmnuBvByrVHKO1FAmrseB.1487420784764)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/k5928/testirepo/wiki/Ominaisuus-1) | | |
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


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)


### Yleinen tietokantakuvaus (Database ER-diagram)



# Testauksen vaatimukset (Testing requirements)

### Testattavuus


# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*



