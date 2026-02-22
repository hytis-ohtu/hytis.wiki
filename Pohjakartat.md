## Toimintaperiaate

Pohjakartat on toteutettu sovelluksessa SVG-tiedostoina.

Pohjakartat sisältävät kolme `SVG`-ryhmää (`<g>`):

- `Arkkitehtitaso`

  Sisältää kerroksen kaikki arkkitehtuuripiirrokset.

- `1`

  Sisältää kaikkien huoneiden seinät. Seiniä ei ole ryhmitelty huoneiden mukaan.

- `AR-----H0_RASTERIT`

  Sisältää kaikkien huoneiden täytöt (fill). Tämä ryhmä tarjoaa kartan interaktiivisuuden.

> [!NOTE]
> Ryhmien nimet poistuvat minifioinnissa.

Jokaisen huoneen täytöllä on data-attribuutti `data-room`, jonka arvo on huoneen nimi (esim. `A232`). Tämän attribuutin avulla sovellus tunnistaa huoneet kartalla. Karttalle on lisätty tapahtumakäsittelijä hiiren eventeille, jonka perusteella tapahtuvat hover-efekti sekä huoneen tietojen näyttäminen.

Tasot `Arkkitehtitaso` sekä `1` eivät sisällä interaktiivisuutta.

## Konvertointi

Pohjakarttojen lähdemateriaali on AutoCAD-ohjelmiston tukemassa `DWG`-tiedostomuodossa.

Jotta pohjakarttaa voi käyttää sovelluksessa, tulee se muuntaa `SVG`-tiedostoksi. Konvertointi sisältää seuraavat vaiheet

1. `EXPORTTOAUTOCAD`

   Lähdemateriaalin `DWG`-tiedosto sisältää dataa, joka ei säily konvertoidessa `DXF`-tiedostoformaattiin. Tämän vuoksi tulee alkuperäisellä `DWG`-tiedostolla ajaa `EXPORTTOAUTOCAD`-komento AutoCAD-ohjelmassa. Tämä komento muuttaa yhteensopimattoman datan yksinkertaisempaan muotoon, joka säilyy konvertoidessa.

2. `DXF`-konvertointi

   Ensimmäinen vaihe tuottaa `DWG`-tiedoston, joka tulee muuttaa `DXF`-tiedostoformaattiin. Tämä onnistuu sopivalla konvertointiohjelmalla. Esimerkiksi [ODA File Converter](https://www.opendesign.com/guestfiles/oda_file_converter) on hyvä työkalu.
   `DXF`-formaatista on monia eri versioita. Ainakin `2018 ASCII DXF`-versio toimii, mutta todennäköisesti muutkin versiot toimivat.

3. `SVG`-konvertointi

   Seuraavaksi `DXF`-tiedosto tulee konvertoida `SVG`-formaattiin. Tähän voi käyttää esim. [Inkscape](https://inkscape.org/)-vektorinkäsittelyohjelmaa. Avatessa `DXF`-muotoisen tiedoston, kysyy ohjelma kerrointa koordinaattien konvertointiin. Koska alkuperäisen tiedoston yksiköt ovat millimetrejä, ja kyseessä on kokonaisen rakennuksen pohjakartta, tuottaa 1:1-konversio erittäin suuren kuvan. Vektorigrafiikan skaalautuvuuden vuoksi tämä ei vaikuta kuvan käyttöön sovelluksessa, mutta hyvin suuria kuvia on vaikea käsitellä monissa kuvankäsittely- ja katseluohjelmissa. Tämän vuoksi on suositeltavaa, että kertoimeksi asetetaan `0.01`. Tällöin lopullinen kuva on järkevän kokoinen ja helpompi käsitellä.

4. Ylimääräisten ryhmien poistaminen

   Seuraavaksi tulee `SVG`-kuvasta poistaa ylimääräiset ryhmät. Sovellus tarvitsee toimiakseen vain kolme ryhmää, joiden nimet ovat
   - `Arkkitehtitaso`
   - `1`
   - `AR-----H0_RASTERIT`

5. `SVG`-tiedoston optimointi

   Seuraavaksi `SVG`-tiedosto tulee optimoida. Tämä vaihe helpottaa huomattavasti seuraavaa vaihetta, eli data-attribuuttien lisäämistä.
   Optimointiin käytetään `SVGO`-työkalua. Työkalua voi käyttää helposti esim. [SVGOMG](https://svgomg.net/)-verkkosivun kautta.

   > TODO: Lisää `SVGO`-konfiguraatio optimointivaiheelle

6. Data-attribuuttien lisääminen

   Jotta sovellus voi tunnistaa kunkin huoneen, tulee niille lisätä karttatiedostoon tunniste. Tunniste lisätään ryhmän `AR-----H0_RASTERIT`-poluille, sillä ne sisältävät huoneiden täytöt. Tunnisteiden lisääminen on helpointa esim. [Inkscape](https://inkscape.org/)-vektorinkäsittelyohjelmassa. Vaihtoehtoisesti attribuutit voi lisätä myös selaimen kehittäjätyökalujen avulla. Jokaiselle `AR-----H0_RASTERIT`-kerroksen polulle tulee lisätä `data-room`-niminen attribuutti, jonka arvoksi asetetaan huoneen nimi (esim. `A232`).

7. `SVG`-tiedoston minifiointi

   Kun kaikkiin huoneisiin on lisätty data-attribuutit, on `SVG` valmis käytettäväksi. Ennen sovellukseen lisäämistä, tulee `SVG`-tiedosto minifioida. Minifiointi poistaa kaiken ylimääräisen datan, jolloin tiedoston koko pienenee ja sovelluksen toiminta nopeutuu. Minifiointi tehdään myös `SVGO`-työkalulla.

   > TODO: Lisää `SVGO`-konfiguraatio minifioinnille.

8. `SVG`-tiedoston lisääminen sovellukseen

   `SVG`-tiedoston lisääminen sovellukseen automaattisesti ei ole tällä hetkellä mahdollista. `SVG`-tiedostot sijaitsevat sovelluksen hakemistossa `frontend/src/assets/`.
