# 05 ServiceNow: projektipyyntöjen hallinta
### Abdirahman Mire

Sähköpostilla kulkeneet projektipyynnöt korvattiin yhdellä lomakkeella ja automaattisella hyväksyntäreitillä. Hyväksytystä pyynnöstä syntyy valmis projekti.

## Lähtötilanne

Kurssin case-yritys Nordic Future Advisory on kuvitteellinen konsulttiyritys. Projektipyynnöt lähetettiin sähköpostilla ja Excel-liitteinä. Tietoja puuttui usein, hyväksyntä riippui siitä kenelle viesti meni, eikä kukaan nähnyt pyynnön tilaa. Hyväksytyt projektit kirjoitettiin käsin projektiohjelmaan.

## Roolini

Toimin liiketoiminta-analyytikkona viiden hengen tiimissä Haaga-Helian ServiceNow/ITIL-kurssilla, joka toteutettiin yhteistyössä Sofigaten kanssa. Keräsin ja kirjasin vaatimukset asiakashaastattelussa. Tiimi teki ratkaisusta ensimmäisen version, mutta portaalia siinä ei vielä ollut. Kokeilin rakentaa sen itse omaan kehitysinstanssiini Claude Coden avulla REST API:n kautta. Kokeilu onnistui, ja loppuesityksessä demottiin minun versiotani. Tarkistin muutokset, rakensin hyväksyntäflow'n itse Flow Designerissa ja testasin ratkaisun eri rooleilla.

Keräsin tiimiltä lisäysehdotuksia ja toteutin ne.

---

## Mitä rakennettiin

![prosessikaavio](images/prosessi.png)

*Pyynnön kulku lomakkeesta projektiksi. Kesto ratkaisee hyväksyjän, ja puutteellinen pyyntö palaa konsultille täydennettäväksi.*

- **Yksi pyyntölomake** (record producer), jossa kaikki tiedot kysytään kerralla.
- **Hyväksyntäreitti keston mukaan:** alle 30 päivää automaattisesti, 30–90 päivää esihenkilö, yli 90 päivää esihenkilö ja sen jälkeen CFO.
- **Täydennä ja lähetä uudelleen:** hyväksyjä voi pyytää lisätietoja, pyytäjä täydentää, ja muutokset jäävät historiaan.
- **Roolipohjainen Service Portal:** konsultti näkee omat pyyntönsä ja sen kenellä pyyntö on, esihenkilö näkee odottavat hyväksynnät vanhimmasta alkaen ja siirtovalmiit projektit.
- **Projekti hyväksytystä pyynnöstä:** projekti saa oman numeron. Tiedot voi kopioida tai viedä CSV:nä projektiohjelmaan.

## Kuvat

**Esihenkilön etusivu**

![esihenkilo-etusivu](images/esihenkilo-etusivu.png)

*Testidataa.*

**Konsultin etusivu**

![konsultti-etusivu](images/konsultti-etusivu.png)

*Testidataa.*

**Projektisivu**

![projektisivu](images/projektisivu.png)

*Testidataa.*

## Miten käytin Claude Codea

- Annoin Claude Codelle kontekstin: kurssin tehtävänannon, tiimin siihen asti tekemän suunnitelman ja ServiceNow'n dokumentaation, jonka latasin GitHubista sen käyttöön.
- Claude Code rakensi portaalin, lomakkeen, roolit ja oikeudet ServiceNow'n REST API:n kautta. Tarkistin muutokset ja testasin ne selaimessa.
- Hyväksyntäflow'n rakensin itse uudelleen Flow Designerissa Clauden ohjeiden mukaan.
- Tunnukset pidin .env-tiedostossa, ja käytössä oli vain testidataa.

## Ulkoasu

Ulkoasun suunnittelussa käytin design-skillejä (taste-skill, Emil Kowalskin skills ja Impeccable). Kuvailin Claude Codelle mahdollisimman tarkasti, millaista portaalia haen: ammattimaista ja selkeää mutta silti visuaalisesti näyttävää. Skillit tarkistivat lisäksi muun muassa kontrastin, välistykset ja hierarkian. Lähtökohtana oli, että jokainen rooli näkee tärkeimmän ensin: hillitty väripaletti, selkeät tilamerkinnät ja ohjaavat tekstit lomakkeessa.

Lopuksi kävin portaalin läpi testikäyttäjillä ja korjasin havaitut ongelmat, esimerkiksi tiivistin lomaketta ja poistin tuplakentät.

## Tekniikka

- Service Portal ja omat widgetit
- Record producer
- Flow Designer ja hyväksyntäsäännöt
- Roolit ja käyttöoikeudet
- Scoped app
- REST API
- Claude Code

ITIL-käytäntö: Service Request Management.

## Mitä tekisin tuotannossa

Lisäisin hyväksynnöille sijaisuudet ja eskalaation, budjetin hyväksyntäperusteeksi keston rinnalle, asiakkaan valinnan listalta CRM:stä ja integraation projektiohjelmaan CSV-viennin tilalle. Kehitys tehtäisiin dev-, test- ja prod-ympäristöissä, ja ratkaisulle nimettäisiin ylläpitäjä.

## Mitä opin

- Miten vaatimuksista tehdään toimiva prosessi, joka kestää myös poikkeustilanteet.
- Miten ServiceNow'n roolit ja käyttöoikeudet määrittävät, kuka näkee mitäkin.
- Miten tekoälylle annetaan riittävä konteksti ja miten sen tuotos tarkistetaan ennen kuin siihen luotetaan.
