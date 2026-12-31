# WristBowling-sovelluksen tietosuojakäytäntö

**Voimaantulopäivä:** 31. joulukuuta 2026

**Päivitetty viimeksi:** 31. joulukuuta 2026

## Lyhyesti

WristBowling ei kerää eikä siirrä tietojasi. Se on Apple Watch -sovellus, jossa ei ole
omaa verkkokoodia: ei palvelinta, ei tiliä, ei analytiikkaa, ei mainontaa, ei seurantaa
eikä kolmannen osapuolen SDK:ta. Se tallentaa pelisi ja asetuksesi kelloosi. Sen sisällä
ei ole mitään ostettavaa. Verkko-osoitteet, joihin se linkittää, ovat tämä
tietosuojakäytäntö, sovelluksen tukisivu ja Applen käyttöehdot, ja ne avautuvat vain,
jos napautat niitä.

## Keitä olemme

WristBowling-sovelluksen (”sovellus”) kehittäjä on **IVAN CAYABYAB** (”me”, ”meidät”).

Jos sinulla on kysyttävää tästä käytännöstä tai yksityisyydestäsi, ota meihin yhteyttä
osoitteessa
**ivnsjdev@gmail.com**.

## Mitä WristBowling tallentaa ja minne

Sovellus säilyttää seuraavat tiedot omassa tallennustilassaan kellossasi. Me emme
koskaan saa niistä mitään.

| Mitä WristBowling tallentaa | Ensisijainen tallennuspaikka | Lähetetäänkö meille automaattisesti? |
| --- | --- | --- |
| Asetuksesi — Controls, Swing sensitivity, Invert aim, Sound ja Haptics | Kellossasi | Ei |
| Oletko sulkenut ensimmäisen käynnistyksen ohjeet | Kellossasi | Ei |
| Kesken oleva peli — kullakin heitolla kaadetut keilat, vielä pystyssä olevat keilat ja kyseisen pelin satunnainen tunniste | Kellossasi | Ei |
| 20 viimeisintä päättynyttä peliäsi — päivämäärä, heitot, tulos ja pelin satunnainen tunniste | Kellossasi | Ei |
| Kokonaistilastosi — pelatut pelit, paras tulos, kaadot ja paikot | Kellossasi | Ei |
| Pallokaappisi — mitkä pallot on avattu ja mikä on valittuna | Kellossasi | Ei |

Jos sovellus joskus toteaa, että tallennettuja tuloksia ei voi lukea, se siirtää
kyseisen tiedoston sivuun kellossasi ja aloittaa alusta. Harjoitusheittoja ei
tallenneta.

Sovellus ei siirrä mitään näistä meille eikä muulle yritykselle, emmekä me kerää, myy,
vuokraa tai jaa niitä. Laitteen varmuuskopioita hallitsee käyttöjärjestelmä, eikä
WristBowling käynnistä niitä.

## Ei tiliä, ei kirjautumista, ei pilveä

WristBowling-sovelluksessa ei ole käyttäjätilejä, eikä mihinkään tarvitse rekisteröityä.
Se ei pyydä sähköpostiosoitetta, puhelinnumeroa eikä muuta tilitunnistetta. Se ei käytä
iCloudia, CloudKitiä eikä muuta synkronointipalvelua. Se on itsenäinen kellosovellus,
jolla ei ole iPhone-kumppanisovellusta. Käyttöjärjestelmän tekemä laitteen varmuuskopio
saattaa sisältää sovelluksen tiedot, jos olet päättänyt varmuuskopioida laitteen.

## Ranteen liike

Kun **Controls**-asetuksena on **Wrist**, WristBowling lukee kellosi liiketunnistimia
kalibroidakseen sen, miten pidät kelloa, tähdätäkseen, kun kallistat, ja havaitakseen
nytkäytyksen, joka vapauttaa pallon, sekä sen voimakkuuden. Se lukee niitä vain vuorosi
aikana ja lopettaa, kun pallo on vapautettu, kun keskeytät pelin ja kun poistut pelistä.

Jokaista lukemaa käytetään kellossasi, minkä jälkeen se hylätään. Raakaa liikedataa ei
koskaan kirjoiteta levylle eikä koskaan siirretä. Vain heiton tulos tallennetaan:
montako keilaa kaatui ja mitkä ovat vielä pystyssä.

Jos watchOS pyytää lupaa käyttää liikettä, voit kieltäytyä. Voit myös valita
**Crown**-ohjauksen, jolla pelataan samaa peliä lukematta liikettä.

WristBowling ei lue askeliasi, treenejäsi, sykettäsi tai muita terveystietoja, eikä se
tiedä, missä olet. Se ei pyydä pääsyä kameraan, kuviin, mikrofoniin, yhteystietoihin,
sijaintiin, kalenteriin, terveystietoihin eikä ilmoituksiin.

## Ostot

WristBowling-sovelluksessa ei ole sisäisiä ostoja eikä tilausta, joten mikään ei
uusiudu. Sen latauksen hoitaa Apple, eivätkä mitkään maksutiedot tai Apple-tilin
kirjautumistiedot päädy meille. Katso
[App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/) ja
[Apple Media Services Terms](https://www.apple.com/legal/internet-services/itunes/).

## Tukiviestit

Jos lähetät meille sähköpostia, saamme sähköpostiosoitteesi, viestisi ja kaiken, minkä
liität mukaan. Käytämme niitä vain vastataksemme sinulle ja korjataksemme ilmoittamasi
ongelman. Kun GDPR tai Yhdistyneen kuningaskunnan GDPR soveltuu, käsittelemme tukipostia
oikeutetun etumme perusteella, joka on vastata meille kirjoittaville ihmisille ja
korjata heidän ilmoittamansa ongelmat.

Tukisähköposti on vapaaehtoinen ja tapahtuu WristBowling-sovelluksen ulkopuolella. Sitä
käsittelevät sähköpostipalveluntarjoajasi sekä Google, joka ylläpitää
tukipostilaatikkoamme,
[Googlen tietosuojakäytännön](https://policies.google.com/privacy) mukaisesti. Googlen
sähköpostipalvelimet sijaitsevat Yhdysvalloissa, joten meille lähettämäsi tukiviesti
käsitellään siellä. Säilytämme tukiviestejä enintään 24 kuukautta ja pidempään vain, jos
lakisääteinen, turvallisuuteen liittyvä tai kirjanpidollinen velvoite sitä edellyttää.
Voit pyytää meitä poistamaan tukikirjeenvaihtosi lähettämällä sähköpostia alla olevaan
osoitteeseen.

## Ulkoiset linkit

WristBowling linkittää kohdasta **Settings → About** tähän tietosuojakäytäntöön,
sovelluksen tukisivulle ja Applen vakiokäyttöehtoihin. Jokainen osoite näkyy siellä myös
tekstinä, joten voit kirjoittaa sen toisella laitteella. Kahta sivuamme tarjoaa GitHub
Pages, joka käsittelee käynnin
[GitHubin
tietosuojalausunnon](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
mukaisesti. WristBowling ei lisää näihin linkkeihin mitään sinun tai sovelluskopiosi
tunnistetta.

## Kaikki uhkapeliä muistuttava

Sellaista ei ole. Palloja avataan vain pelaamalla, eikä niitä voi ostaa. Valuuttaa tai
palkintoja ei ole, mitään ei panosteta, eikä mitään voi voittaa tai hävitä.

## Mitä EMME tee

Selvyyden vuoksi: WristBowling **ei**:

- lähetä tuloksiasi, asetuksiasi, liikettäsi tai mitään muuta meille tai muulle
  yritykselle
- käytä analytiikka-, kaatumisraportointi- tai telemetriapalveluja
- sisällä mainontaa tai mainostunnisteita
- seuraa sinua sovellusten tai verkkosivustojen välillä eikä jaa tietoja
  datanvälittäjille
- luo käyttäjätilejä eikä vaadi sähköpostiosoitetta, puhelinnumeroa tai kirjautumista
- synkronoi iCloudin tai muun pilvipalvelun kautta
- käytä kameraasi, kuviasi, mikrofoniasi, yhteystietojasi, sijaintiasi, kalenteriasi tai
  terveystietojasi
- tallenna tai säilytä ranteesi raakaa liikedataa
- käytä tietojasi koneoppimismallien kouluttamiseen
- sisällä mitään kolmannen osapuolen SDK:ta

WristBowling-sovelluksen App Store -tietosuojamerkintä kuvastaa tätä:
**Data Not Collected (tietoja ei kerätä)**.

## Tietojen säilyttäminen ja poistaminen

Tietosi säilyvät, kunnes pyyhit ne. Päättyneiden pelien luettelossa säilytetään 20
viimeisintä.

- **Tulokset ja avatut pallot:** avaa **Settings**, napauta **Reset progress** ja sitten
  **Erase**. Tämä poistaa myös kesken olevan pelin. Asetuksesi säilyvät, samoin sivuun
  siirretty lukukelvoton tiedosto, jos sellainen on.
- **Kaikki:** poista sovellus kellostasi. Tämä poistaa kaikki sen tiedot.

Palvelimella ei ole kopiota. iCloudissa tai tietokoneella olevia laitteen
varmuuskopioita hallitsette erikseen sinä ja Apple, ja ne saattavat yhä sisältää
sovelluksen tietoja; Apple kertoo, miten
[iCloud-varmuuskopioita hallitaan](https://support.apple.com/en-us/108922).

Tukisähköpostit ovat erillään sovelluksen tiedoista. Voit pyytää niiden poistamista
edellä kuvatulla tavalla, lukuun ottamatta tietoja, jotka meidän on säilytettävä
lakisääteisistä, turvallisuuteen liittyvistä tai kirjanpidollisista syistä.

## Oikeutesi

Asuinpaikastasi riippuen sinulla voi olla GDPR:n, Yhdistyneen kuningaskunnan GDPR:n,
CCPA/CPRA:n tai vastaavien lakien mukaisia oikeuksia — mukaan lukien oikeus saada pääsy
henkilötietoihisi, oikaista, viedä tai poistaa ne sekä oikeus olla joutumatta syrjinnän
kohteeksi näiden oikeuksien käyttämisen vuoksi.

Kaiken WristBowling-sovelluksen sisällä olevan osalta käytät näitä oikeuksia suoraan:
tiedot ovat kellossasi, näet ne sovelluksessa, ja sovelluksen poistaminen pyyhkii ne.
Meillä ei ole kopiota, jonka voisimme puolestasi toimittaa, muuttaa tai pyyhkiä. Meille
lähettämäsi tukikirjeenvaihdon osalta ota meihin yhteyttä pyytääksesi pääsyä, oikaisua
tai poistamista. Emme myy emmekä jaa henkilötietoja mainontaa varten, emmekä ole koskaan
tehneet niin.

Jos uskot, että emme ole täyttäneet velvollisuuksiamme, ota meihin yhteyttä. Sinulla on
myös oikeus tehdä valitus paikalliselle tietosuojaviranomaiselle.

## Lapset

WristBowling on suurelle yleisölle suunnattu sovellus eikä lapsille suunnattu. Se ei
tietoisesti kerää henkilötietoja keneltäkään, ei myöskään alle 13-vuotiailta lapsilta
(tai heidän maassaan vastaavaa vähimmäisikää nuoremmilta) — se ei kerää niitä
keneltäkään. Siinä ei ole chattia, jakamista, sosiaalisia ominaisuuksia, sisäisiä ostoja
eikä mainontaa. Vanhemman tai huoltajan tulisi lähettää tukisähköposti lapsen puolesta.

## Muutokset tähän käytäntöön

Jos tämä käytäntö muuttuu, päivitämme tämän sivun ja muutamme yllä olevaa ”Päivitetty
viimeksi” -päivämäärää. Olennaisista muutoksista mainitaan myös sovelluksen
julkaisutiedoissa.

## Yhteystiedot

Kysymykset, huolenaiheet tai pyynnöt:

**ivnsjdev@gmail.com**
