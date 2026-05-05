## Codecov

Projektissa käytetään [Codecov](https://about.codecov.io/)-alustaa testikattavuuden seurantaan.

### Testit

Codecov seuraa sekä yksikkö/komponentti- että integraatiotestejä. Backend- ja frontend-testien CI-workflow:t lähettävät `./coverage/lcov.info`-tiedostot Codecoviin.

### Konfiguraatio

Codecovin konfiguraatio on määritelty `.github/codecov.yml`-tiedostossa.

Testikattavuus on jaettu kahteen osaan käyttämällä `Flag`-toiminnallisuutta: backend- ja frontend-testeihin. Codecov erittelee niiden kattavuuden toisistaan.

### Pull Requestit

Codecov tuottaa automaattisesti kaksi checkiä jokaiselle PR:lle:

- `frontend`/`patch`
- `backend`/`patch`

Lisäksi Codecov lisää kommentin jokaiseen PR:n. Kommentissa on tiedostokohtainen kattavuus niiden tiedostojen osalta, joiden kattavuus ei ole 100%.
