### Testitapaus ID  : TCID0004

  * Testitapauksen suunnittelija: Antti
  * Testitapauksen hyväksyjä: Antti
  * Luontipvm : 22.03.2017

### Päivityshistoria

* versio 0.1 - 20.03.2017 - Antiman - testitapaus luotu

### Testitapauksen kuvaus

Testataan, että järjestelmä luo uniikin linkin, jonka avulla henkilöt pääsevät antamaan arvion opinnäytetyölle ilman rekisteröintiä. Linkistä ei ole perusteltavissa toisen henkilön saama linkki.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* [Ominaisuus 2 Arviointi on tehtävissä ilman rekisteröintiä](https://github.com/k5928/testirepo/wiki/Ominaisuus-2-Vertaisarviointi-on-teht%C3%A4viss%C3%A4-ilman-ett%C3%A4-kirjautuu-j%C3%A4rjestelm%C3%A4%C3%A4n)

### Alkutilanne (Pre-state): 

* Kaikille arvioitsijoille on mennyt pyyntö arvioida opinnäytetyö?

### Testiaskeleet (Test Steps)

 1. Ohjaaja 1 merkitsee opinnäytetyön valmiiksi.
 2. Ohjaaja 1 Siirtää opinnäytetyön arviointivaiheeseen 
 3. Järjestelmä lähettää sähköpostin jokaiselle arviotsijaksi merkityn henkilön sähköpostiin 
 4. Jokainen henkilö saa sähköpostin järjestelmästä jossa on henkilökohtainen linkki 
 5. Linkistä pääsee jokainen antamaan henkilökohtaisen arvion.


### Huomioitava testin aikana

* Tarkistetaan että sähköpostiosoitteet pysyvät muuttumattomina
* Ilmoitus tulee oikeassa muodossa ja on selkokielinen.
* Linkin tulee ole riittävän pitkä ja randomgeneroitu, ettei siitä voi päätellä toista linkkiä.

### Testin lopputilanne (End-State)


### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: 
* FAIL: 