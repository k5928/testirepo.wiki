### Testitapaus ID  : TCID0003

  * Testitapauksen suunnittelija: Antti
  * Testitapauksen hyväksyjä: Antti
  * Luontipvm : 22.03.2017

### Päivityshistoria

* versio 0.1 - 20.03.2017 - Antiman - testitapaus luotu

### Testitapauksen kuvaus

Testataan, että järjestelmä luo uniikin linkin, jonka avulla henkilöt pääsevät antamaan arvion opinnäytetyölle ilman rekisteröintiä.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* [Ominaisuus 1 Ilmoitus ohjaajalle kun arvioinnit on tehty](https://github.com/k5928/testirepo/wiki/Ominaisuus-1:-J%C3%A4rjestelm%C3%A4-l%C3%A4hett%C3%A4%C3%A4-ilmoituksen-ty%C3%B6n-ohjaajalle,-kun-kaikki-arvioinnit-on-tehty)

### Alkutilanne (Pre-state): 

* Kaikille arvioitsijoille ovat tehneet arvion

### Testiaskeleet (Test Steps)

 1. Ohjaaja 1 merkitsee opinnäytetyön valmiiksi.
 2. Ohjaaja 1 Siirtää opinnäytetyön arviointivaiheeseen 
 3. Järjestelmä lähettää sähköpostin jokaiselle arviotsijaksi merkityn henkilön sähköpostiin 
 4. Jokainen henkilö saa sähköpostin järjestelmästä jossa on henkilökohtainen linkin.
 5. Linkistä pääsee jokainen antamaan henkilökohtaisen arvion.
 6. Jokainen henkilö antaa arvion työlle
 7. Järjestelmä lähettää kuittauksen Ohjaaja 1:lle, että opinnäytetyö on arvioitu

### Huomioitava testin aikana

* Tarkistetaan että sähköpostiosoitteet pysyvät muuttumattomina
* Ilmoitus tulee oikeassa muodossa ja on selkokielinen.

### Testin lopputilanne (End-State)


### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: 
* FAIL: 