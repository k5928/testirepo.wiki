### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: Antti
  * Testitapauksen hyväksyjä: Antti
  * Luontipvm : 20.03.2017

### Päivityshistoria

* versio 0.1 - 20.03.2017 - Antiman - testitapaus luotu

### Testitapauksen kuvaus

Pyritään testaamaan, että järjestelmä lähettää ohjaaja 1:lle ilmoituksen mikäli kaikkia arviointeja ei ole tehty annetun ajan puitteissa. Tällä pyritään auttamaan Ohjaaja 1 jotta opinnäytetyö tulisi arvioitua kaikkien toimesta ajoissa.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* [Ominaisuus 3: Järjestelmä muistuttaa arvioinnista](https://github.com/k5928/testirepo/wiki/Ominaisuus-3:-J%C3%A4rjestelm%C3%A4-muistuttaa-arvioinnista)

### Alkutilanne (Pre-state): 

* Kaikille arvioitsijoille on mennyt pyyntö arvioida opinnäytetyö?

### Testiaskeleet (Test Steps)

 1. Ohjaaja 1 merkitsee opinnäytetyön valmiiksi.
 2. Ohjaaja 1 Siirtää opinnäytetyön arviointivaiheeseen 
 3. Järjestelmä lähettää sähköpostin jokaiselle arviotsijaksi merkityn henkilön sähköpostiin 
 4. Jokainen henkilö saa sähköpostin järjestelmästä 
 5. Henkilöt eivät arvioi opinnäytetyötä annetussa ajassa.
 6. Ohjaaja 1 saa ilmoituksen siitä, ketkä eivät ole vielä antanut opinnäytetyöstä arvosanaa

### Huomioitava testin aikana

* Tarkistetaan että sähköpostiosoitteet pysyvät muuttumattomina
* Ilmoitus tulee oikeassa muodossa ja on selkokielinen.

### Testin lopputilanne (End-State)


### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: 
* FAIL: 