## Codecov

Projektissa käytetään [Codecov](https://about.codecov.io/)-alustaa testikattavuuden seurantaan.

### Testit

Codecov seuraa sekä yksikkö- että integraatiotestejä. Backend- ja frontend-testien CI-workflow:t lähettävät `./coverage/lcov.info`-tiedostot Codecoviin.

### Konfiguraatio

Codecovin konfiguraatio on määritelty `.github/codecov.yml`-tiedostossa.

Testikattavuus on jaettu kahteen osaan käyttämällä `Flag`-toiminnallisuutta: backend- ja frontend testeihin. Codecov erittelee niiden kattavuuden toisistaan.

### Pull Requestit

Codecov tuottaa automaattisesti checkit PR:ille. Näitä checkejä on 4:

- `frontend`/`patch`
- `backend`/`patch`
- `frontend`/`project`
- `backend`/`project`

Lisäksi Codecov lisää kommentin jokaiseen PR:n. Kommentissa on samat kattavuudet kuin yllä.
