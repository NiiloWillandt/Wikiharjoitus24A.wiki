# Wiki-sivut koodin dokumentointiin
Sivut tehdään Markdown sivunkuvauskielellä. Niiden tietotyyppi `.md`. Kieli perustuu erikoismerkkien käyttämiseen tekstin muotoiluun. Tärkeimmät tagit ilmenevät seuraavasta taulukosta:

| Tagit | Käyttötarkoitus | Näppäinkomento | Suomi | Englanti |
|---|---|---|---|---|
`#` | Otsikko | `VAIHTO` + `3` | Risuaita | Hash
`*` | Ranskalainen viiva (luettelomerkki)| `VAIHTO` + `'` | Asteriski | Star
`**` | Lihavointi| `VAIHTO` + `'`, VAIHTO` + `'` | | |
`_` | Kursivointi | `VAIHTO` + `-` | Alaviiva | Underline
`>` | Kursivointi | `VAIHTO` + `<` | Oikea kulmasulku | Right angle bracket
`:` | Emoji| `VAIHTO` + `.` | kaksoispiste | Colon
` | Koodi | `VAIHTO` + `´`, `VÄLI`| Grav | Back tick

Kun tarvitaan pidempi koodilohko se tehdään kirjoittamalla 3 back tick -merkkiä ja niiden perään ohjelmointikielen nimi. Kun koodilohko päättyy, sen perään tulee taas 3 back tick -merkkiä. Seuraavassa esimerkissä on Python-koodia:

```python
etunimi_sukunimi = input("Etunimi Sukunimi ")
muutettu_nimi = ""
for kirjain in etunimi_sukunimi:
    if kirjain == "ä":
        kirjain = kirjain.replace("ä", "a")
    elif kirjain == "ö":
        kirjain = kirjain.replace("ö", "o")
    elif kirjain == "Ö":
        kirjain = kirjain.replace("Ö", "o")
    elif kirjain == "Ä":
        kirjain = kirjain.replace("Ä", "a")
    elif kirjain == " ":
        kirjain = kirjain.replace(" ", ".")
    muutettu_nimi = muutettu_nimi + kirjain
sahkoposti = muutettu_nimi.lower() + "@domain.fi"
print(sahkoposti)
```