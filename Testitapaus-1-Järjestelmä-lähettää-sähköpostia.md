### Testitapaus ID  : TCID0001

  * Testitapauksen suunnittelija: Antti
  * Testitapauksen hyväksyjä: Antti
  * Luontipvm : 20.03.2017

### Päivityshistoria

* versio 0.1 - 20.03.2017 - Antiman - testitapaus luotu

### Testitapauksen kuvaus

Pyritään testaamaan, että järjestelmä lähettää kaikille arvioitsijoille sähköpostin

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* [Use Case](https://github.com/k5928/testirepo/wiki/USE-CASE-1:-Opinn%C3%A4ytety%C3%B6n-siirt%C3%A4minen-arviointivaiheeseen)
* [FR001](https://github.com/k5928/testirepo/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* Järjestelmä kutsuu sähköpostilla arvioitsijoita tekemään arvion

### Alkutilanne (Pre-state): 

* Ohjaaja 1 on hyväksynyt opinnäytetyön valmiiksi?

### Testiaskeleet (Test Steps)

 1. Ohjaaja 1 merkitsee opinnäytetyön valmiiksi.
 2. Ohjaaja 1 Siirtää opinnäytetyön arviointivaiheeseen 
 3. Järjestelmä lähettää sähköpostin jokaiselle arviotsijaksi merkityn henkilön sähköpostiin 
 4. Jokainen henkilö saa sähköpostin järjestelmästä 

### Huomioitava testin aikana

* Tarkistetaan että sähköpostiosoitteet pysyvät muuttumattomina
* Sähköposti on oikeassa muodossa
* Sähköposti lähtee välittömästi, eikä sitä tulkita roskapostiksi

### Testin lopputilanne (End-State)


### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: 
* FAIL: 