## OpenShift

OpenShift on kubernetes-pohjainen Docker-konttien orkestraatiojärjestelmä. OpenShift deploymentit koostuvat podeista, joiden määrä on mukautettavissa. Jos podi kaatuu, se käynnistyy uudestaan automaattisesti. Podin sisällä on yksi docker kontti, joka on konfiguroitu docker-imagessa. OpenShift ei ota kantaa docker-imageihin, vaan kaikki konfigurointi tapahtuu joko imagen build-vaiheessa tai deploymentin omissa .yaml-tiedostoissa.

Sovellus on tuotannossa yliopiston tietotekniikkakeskuksen (TIKE) hallinnoimalla OpenShift-klusterilla.

### Hakemistot

Kaikki OpenShiftiin liittyvät tiedostot ovat `manifests`-kansion alla.

| Tiedosto                  | Kuvaus                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------ |
| `deployment.yaml`         | Päätiedosto joka luo deploymentin ja jonka sisällä sovellus ajetaan.                 |
| `imagestream.yaml`        | Imagestream josta sovelluksen Docker-imagen päivitetään.                             |
| `route.yaml`              | Antaa deploymentille URL-osoitteen ja uudelleenohjaa liikenteen oikeaan porttiin.    |
| `service.yaml`            | Yhdistää portit keskenään (ei käytössä)                                              |
| `redis-deployment.yaml`   | Määrittelee Redis-tietokannan sovelluksen kirjautumisen istunnonhallintaa varten     |
| `redis-service.yaml`      | Mahdollistaa yhteydenottamisen Redis-tietokantaan palvelun nimellä klusterin sisältä |
| `configmap-example`       | Esimerkkikonfiguraatio sovelluksen käyttämistä ympäristömuuttujista                  |
| `redis-configmap-example` | Esimerkkikonfiguraatio Redis-tietokannan käyttämistä ympäristömuuttujista            |

### Konfiguraatio

Ennen sovelluksen ja Redis-tietokannan lisäämistä OpenShift-klusterille, tulee niiden käyttämille ympäristömuuttujille luoda `configmap.yaml` ja `redis-configmap.yaml` tiedostot `manifests` kansioon.

OpenShift-klusterilla käynnissä olevan sovelluksen ja sen käyttämän Redis-tietokannan `ConfigMap`-tiedostojen arvot voi nähdä seuraavasti:

```bash
oc describe configmaps hytis-config
```

```bash
oc describe configmaps hytis-redis-config
```

### Sovelluksen käyttöönotto

1. Lisää sovellus ja sen käyttämä Redis-tietokanta OpenShift-klusterille.

```bash
oc apply -f manifests
```

2. Poista olemassa oleva sovellus ja sen käyttämä Redis-tietokanta OpenShift-klusterilta.

```bash
oc delete -f manifests
```

Sovellus käyttää TIKEn ylläpitämää yhteiskäyttöistä tietokantaa. Sovelluksen ollessa käynnissä OpenShift-klusterilla, sen tietokannan alustaminen seed-datalla onnistuu seuraavasti

```bash
oc exec -it $(oc get pods -l app=hytis -o jsonpath='{.items[0].metadata.name}') -- sh -c 'SEED_DB=true node build/src/seed.js'
```

Lisää tietoa muista kommennoista sekä yliopiston OpenShift-klusterin käyttämisestä löytyy [kurssin dokumentaatiosta](https://github.com/HY-TKTL/TKT20007-Ohjelmistotuotantoprojekti/tree/master/openshift).

### CD

Projektilla on CD-pipeline GitHub Actionsissa. `Build and Push`-workflow buildaa sovelluksen Docker-kontin ja lataa sen projektin ghcr-rekisteriin. Tämä workflow ajetaan jokaisen main-commitin sekä releasen yhteydessä. Imagelle annetaan joko tagi `:staging` tai `:release` riippuen siitä, onko kyseessä main-committi vai release. OpenShift hakee automaattisesti sovelluksen uusimman version ghcr-rekisteristä `imagestream.yaml`-tiedostossa määritellyn osoitteen mukaisesti.

## Backend

### Teknologiat

| Teknologia                                | Kuvaus             |
| ----------------------------------------- | ------------------ |
| [TypeScript](https://typescriptlang.org/) | Ohjelmointikieli   |
| [Node.js](https://nodejs.org/)            | Runtime-ympäristö  |
| [Express](https://expressjs.com/)         | Palvelin           |
| [Passport](https://passportjs.org/)       | Autentikaatio      |
| [Redis](https://redis.io/)                | Sessionhallinta    |
| [PostgreSQL](https://www.postgresql.org/) | Relaatiotietokanta |
| [Sequelize](https://sequelize.org/)       | Tietokanta-ORM     |
| [Jest](https://jestjs.io/)                | Integraatiotestit  |
| [ESLint](https://eslint.org)              | Linttaus           |
| [Prettier](https://prettier.io)           | Formatointi        |

### Hakemistorakenne

```
.
├── src
│   ├── config
│   │   ├── environmentConfig.ts    # Keskeiset ympäristömuuttujat
│   │   ├── oidcConfig.ts    # Passport-kirjaston OIDC-konfiguraatio
│   │   └── sessionConfig.ts    # Session-middlewaren ja Passport-session konfiguraatiot
│   ├── data    # Testidata
│   │   ├── contracts.ts
│   │   ├── departments.ts
│   │   ├── people.ts
│   │   ├── personSupervisors.ts
│   │   ├── researchGroups.ts
│   │   ├── rooms.ts
│   │   ├── roomTypes.ts
│   │   └── titles.ts
│   ├── middleware
│   │   ├── mockAuth.ts    # Väliaikaisen käyttäjän luominen testausta varten
│   │   └── validatePersonInput.ts    # Henkilön tietojen validointi
│   ├── models    # Sequelize-tietokantamallit
│   │   ├── contract.ts
│   │   ├── department.ts
│   │   ├── index.ts    # Mallien väliset suhteet
│   │   ├── person.ts
│   │   ├── personSupervisor.ts
│   │   ├── researchGroup.ts
│   │   ├── room.ts
│   │   ├── roomType.ts
│   │   └── title.ts
│   ├── routes    # HTTP-reittien määrittelyt
│   │   ├── authRouter.ts
│   │   ├── contractsRouter.ts
│   │   ├── peopleRouter.ts
│   │   ├── referenceDataRouter.ts
│   │   ├── roomsRouter.ts
│   │   └── testingRouter.ts
│   ├── types    # TypeScript-tyyppien määrittelyt
│   │   ├── express.d.ts    # Tyypit Expressin Request- ja User-objekteille
│   │   └── other.ts
│   ├── app.ts    # Express-palvelimen alustus
│   ├── db.ts    # Sequelize-tietokantayhteyden muodostaminen
│   ├── index.ts    # Express-palvelimen käynnistys
│   ├── seed.ts    # Testidatan seedaus tietokantaan
│   └── utils.ts    # Skeeman validaatiot
├── tests    # HTTP-reittien integraatiotestit
│   ├── authentication.dev.test.ts
│   ├── authentication.hy.test.ts
│   ├── contracts.test.ts
│   ├── mockData.ts
│   ├── people.test.ts
│   ├── referenceData.test.ts
│   ├── rooms.test.ts
│   └── testHelpers.ts
├── .env.example    # Esimerkki
├── .gitignore
├── database.yaml    # PostgreSQL Docker-kontin konfiguraatio
├── eslint.config.mjs    # ESLintin konfiguraatio
├── jest.config.js    # Jestin konfiguraatio
├── package-lock.json
├── package.json    # Riippuvuudet ja komennot
└── tsconfig.json    # TypeScriptin konfiguraatio
```

### API-reitit

#### `authRouter.ts`

- `GET` `/api/user`

  Palauttaa kirjautuneen käyttäjän.

  | Status | Vastaus     | Syy                         |
  | ------ | ----------- | --------------------------- |
  | `200`  | `User`      | Käyttäjä on kirjautunut     |
  | `401`  | Virheviesti | Käyttäjä ei ole kirjautunut |

- `GET` `/api/login`

  Aloittaa kirjautumisen. Kehityksessä reitti käyttää `mockAuth`-middlewarea, tuotannossa OIDC-kirjautumista.

  | Status | Vastaus         | Syy |
  | ------ | --------------- | --- |
  | `302`  | Uudelleenohjaus | -   |

- `GET` `/api/login/callback`

  OIDC callback-käsittelijä. Käytössä vain tuotannossa.

  | Status | Vastaus         | Syy                         |
  | ------ | --------------- | --------------------------- |
  | `302`  | Uudelleenohjaus | -                           |
  | `501`  | Virheviesti     | Sovellus ei ole tuotannossa |

- `POST` `/api/logout`

  Tuhoaa session ja kirjaa käyttäjän ulos.

  | Status | Vastaus          | Syy                           |
  | ------ | ---------------- | ----------------------------- |
  | `200`  | Onnistumisviesti | Uloskirjautuminen onnistui    |
  | `500`  | Virheviesti      | Uloskirjautuminen epäonnistui |

#### `roomsRouter.ts`

- `GET` `/api/rooms`

  Palauttaa kaikki huoneet.

  | Status | Vastaus  | Syy |
  | ------ | -------- | --- |
  | `200`  | `Room[]` | -   |

- `GET` `/api/rooms/:id`

  Palauttaa huoneen tiedot.

  | Status | Vastaus     | Syy                  |
  | ------ | ----------- | -------------------- |
  | `200`  | `Room`      | Huone löytyi         |
  | `404`  | Virheviesti | Huonetta ei löytynyt |

- `PUT` `/api/rooms/:id`

  Päivittää huoneen tiedot.

  | Status | Vastaus     | Syy                                 |
  | ------ | ----------- | ----------------------------------- |
  | `200`  | `Room`      | Huoneen päivitys onnistui           |
  | `400`  | Virheviesti | Huoneen tiedot ovat virheelliset    |
  | `404`  | Virheviesti | Huonetta ei löytynyt                |
  | `500`  | Virheviesti | Virhe huoneen tietojen käsittelyssä |

#### `peopleRouter.ts`

- `GET` `/api/people`

  Palauttaa kaikki henkilöt vapaavalintaisella haulla.

  | Status | Vastaus     | Syy                     |
  | ------ | ----------- | ----------------------- |
  | `200`  | `Person[]`  | Haku onnistui           |
  | `400`  | Virheviesti | Hakusana on liian pitkä |
  | `500`  | Virheviesti | Haku epäonnistui        |

- `POST` `/api/people`

  Luo uuden henkilön tietokantaan.

  | Status | Vastaus     | Syy                         |
  | ------ | ----------- | --------------------------- |
  | `201`  | `Person`    | Luominen onnistui           |
  | `400`  | Virheviesti | Esihenkilöä ei ole olemassa |
  | `500`  | Virheviesti | Luominen epäonnistui        |

- `PUT` `/api/people/:id`

  Päivittää henkilön tiedot tietokannassa.

  | Status | Vastaus     | Syy                      |
  | ------ | ----------- | ------------------------ |
  | `200`  | `Person`    | Päivitys onnistui        |
  | `404`  | Virheviesti | Henkilöä ei ole olemassa |
  | `500`  | Virheviesti | Päivitys epäonnistui     |

#### `referenceDataRouter.ts`

- `GET` `/api/reference-data/departments`

  Palauttaa kaikki osastot.

  | Status | Vastaus        | Syy              |
  | ------ | -------------- | ---------------- |
  | `200`  | `Department[]` | Haku onnistui    |
  | `500`  | Virheviesti    | Haku epäonnistui |

- `GET` `/api/reference-data/titles`

  Palauttaa kaikki tittelit.

  | Status | Vastaus     | Syy              |
  | ------ | ----------- | ---------------- |
  | `200`  | `Title[]`   | Haku onnistui    |
  | `500`  | Virheviesti | Haku epäonnistui |

- `GET` `/api/reference-data/research-groups`

  Palauttaa kaikki tutkimusryhmät.

  | Status | Vastaus           | Syy              |
  | ------ | ----------------- | ---------------- |
  | `200`  | `ResearchGroup[]` | Haku onnistui    |
  | `500`  | Virheviesti       | Haku epäonnistui |

- `GET` `/api/reference-data/room-types`

  Palauttaa kaikki huonetyypit.

  | Status | Vastaus      | Syy              |
  | ------ | ------------ | ---------------- |
  | `200`  | `RoomType[]` | Haku onnistui    |
  | `500`  | Virheviesti  | Haku epäonnistui |

#### `contractsRouter.ts`

- `DELETE` `/api/contracts/:id`

  Poistaa yksittäisen sopimuksen.

  | Status | Vastaus     | Syy                       |
  | ------ | ----------- | ------------------------- |
  | `204`  | -           | Poisto onnistui           |
  | `404`  | Virheviesti | Sopimusta ei ole olemassa |
  | `500`  | Virheviesti | Poisto epäonnistui        |

- `POST` `/api/contracts`

  Luo uuden sopimuksen olemassa olevalle henkilölle.

  | Status | Vastaus     | Syy                                                                     |
  | ------ | ----------- | ----------------------------------------------------------------------- |
  | `201`  | `Contract`  | Luominen onnistui                                                       |
  | `400`  | Virheviesti | `PersonId` tai `roomId` puuttuu, tai henkilöllä on jo sopimus huoneessa |
  | `404`  | Virheviesti | Henkilöä tai huonetta ei ole olemassa                                   |
  | `500`  | Virheviesti | Luominen epäonnistui                                                    |

## Frontend

### Teknologiat

| Teknologia                                | Kuvaus                        |
| ----------------------------------------- | ----------------------------- |
| [TypeScript](https://typescriptlang.org/) | Ohjelmointikieli              |
| [React](https://react.dev/)               | Käyttöliittymä                |
| [Vite](https://vite.dev/)                 | Build-työkalu                 |
| [Vitest](https://vitest.dev/)             | Yksikkö- ja komponenttitestit |
| [ESLint](https://eslint.org)              | Linttaus                      |
| [Prettier](https://prettier.io)           | Formatointi                   |

### Hakemistorakenne

```
.
├── src
│   ├── assets
│   │   └── exactum-2.min.svg    # Pohjakartta
│   ├── components    # UI-komponentit
│   │   ├── AuthProvider    # AuthContext tilanhallinta
│   │   │   └── AuthProvider.tsx
│   │   ├── ConfirmationDialog    # Vahvistusikkuna
│   │   │   ├── ConfirmationDialog.css
│   │   │   └── ConfirmationDialog.tsx
│   │   ├── MapView    # Karttanäkymä
│   │   │   ├── ColorToggle    # Kartan väritystilan vaihtonappi
│   │   │   │   ├── ColorToggle.css
│   │   │   │   └── ColorToggle.tsx
│   │   │   ├── Legend    # Kartan värien selite
│   │   │   │   ├── Legend.css
│   │   │   │   └── Legend.tsx
│   │   │   ├── ZoomButtons    # Zoomausnapit
│   │   │   │   ├── ZoomButtons.css
│   │   │   │   └── ZoomButtons.tsx
│   │   │   ├── MapView.css
│   │   │   └── MapView.tsx
│   │   ├── PersonModal    # Henkilön lisäys- ja muokkausikkuna
│   │   │   ├── PersonForm    # Henkilön lisäyksen ja muokkauksen lomake
│   │   │   │   ├── PersonForm.css
│   │   │   │   └── PersonForm.tsx
│   │   │   ├── PersonModal.css
│   │   │   └── PersonModal.tsx
│   │   ├── PersonSearch    # Henkilön haku yläpalkissa
│   │   │   ├── PersonSearch.css
│   │   │   └── PersonSearch.tsx
│   │   ├── PersonSelector    # Henkilön valinta lomakkeissa
│   │   │   ├── PersonSelector.css
│   │   │   └── PersonSelector.tsx
│   │   ├── RoomModal    # Huoneen muokkausikkuna
│   │   │   ├── RoomForm    # Huoneen muokkauksen lomake
│   │   │   │   ├── RoomForm.css
│   │   │   │   └── RoomForm.tsx
│   │   │   ├── RoomModal.css
│   │   │   └── RoomModal.tsx
│   │   ├── RoomSelectionProvider    # RoomSelectionContext tilan hallinta
│   │   │   └── RoomSelectionProvider.tsx
│   │   ├── Sidepanel    # Sivupaneeli
│   │   │   ├── RoomInfo    # Huoneen tiedot
│   │   │   │   └── RoomInfo.tsx
│   │   │   ├── RoomPeople    # Huoneeseen sijoitetut henkilöt
│   │   │   │   ├── RoomPersonCard    # Henkilön tiedot
│   │   │   │   │   └── RoomPersonCard.tsx
│   │   │   │   └── RoomPeople.tsx
│   │   │   ├── SidePanel.css
│   │   │   └── SidePanel.tsx
│   │   └── TopBar    # Yläpalkki
│   │       ├── SettingsModal    # Asetusikkuna
│   │       │   ├── SettingsModal.css
│   │       │   └── SettingsModal.tsx
│   │       ├── UserMenu    # Käyttäjätietojen menu
│   │       │   ├── UserMenu.css
│   │       │   └── UserMenu.tsx
│   │       ├── TopBar.css
│   │       └── TopBar.tsx
│   ├── contexts    # React-kontekstit
│   │   ├── AuthContext.ts    # Kirjautumisen konteksti
│   │   └── RoomSelectionContext.tsx    # Valitun huoneen konteksti
│   ├── hooks    # React-hookit
│   │   ├── useAuth.ts
│   │   ├── useMapTransform.ts
│   │   ├── useRoomProperties.ts
│   │   └── useRoomSelection.ts
│   ├── services    # API-palvelut
│   │   ├── authService.ts
│   │   ├── contractsService.ts
│   │   ├── peopleService.ts
│   │   ├── referenceDataService.ts
│   │   └── roomsService.ts
│   ├── utils
│   │   ├── contractDates.ts
│   │   ├── mapFontSize.ts
│   │   ├── motionTransitions.ts
│   │   └── renderValue.tsx
│   ├── App.tsx    # Sovelluksen juurikomponentti
│   ├── constants.ts    # Vakiot
│   ├── env.d.ts    # Ympäristömuuttujat
│   ├── index.css    # CSS custom propertyt ja utility-luokat
│   ├── main.tsx    # Sovelluksen entry-point
│   ├── reset.css    # CSS-reset
│   ├── types.ts    # Jaetut tyypit
│   └── vite-env.d.ts    # Vite-ympäristömuuttujat
├── tests    # Yksikkö- ja komponenttitestit
│   ├── components    # Komponenttitestit
│   │   ├── legend.test.tsx
│   │   ├── mapView.test.tsx
│   │   ├── personForm.test.tsx
│   │   ├── personModal.test.tsx
│   │   ├── personSearch.test.tsx
│   │   ├── roomForm.test.tsx
│   │   ├── roomModal.test.tsx
│   │   ├── roomSelectionProvider.test.tsx
│   │   ├── settingsModal.test.tsx
│   │   ├── sidePanel.test.tsx
│   │   └── topBar.test.tsx
│   ├── services    # Yksikkötestit
│   │   ├── authService.test.ts
│   │   ├── contractsService.test.ts
│   │   ├── peopleService.test.ts
│   │   ├── referenceData.test.tsx
│   │   └── roomsService.test.ts
│   ├── testData.ts    # Testidata
│   └── testSetup.ts    # Testien alustus
├── .gitignore
├── eslint.config.js    # ESLintin konfiguraatio
├── index.html
├── package-lock.json
├── package.json    # Riippuvuudet ja komennot
├── README.md
├── tsconfig.app.json    # Sovelluksen TypeScript-konfiguraatio
├── tsconfig.json    # TypeScriptin konfiguraatio
├── tsconfig.node.json    # Ympäristön TypeScript-konfiguraatio
└── vite.config.ts    # Viten konfiguraatio
```

### Servicet

#### `authService.ts`

| Funktio            | Päätepiste         | Kuvaus                |
| ------------------ | ------------------ | --------------------- |
| `getCurrentUser()` | `GET /api/user`    | Hae nykyinen käyttäjä |
| `logout()`         | `POST /api/logout` | Kirjaudu ulos         |
| `login()`          | `GET /api/login`   | Kirjaudu sisään       |

#### `peopleService.ts`

| Funktio           | Päätepiste                       | Kuvaus              |
| ----------------- | -------------------------------- | ------------------- |
| `findAllPeople()` | `GET /api/people`                | Hae kaikki henkilöt |
| `searchPeople()`  | `GET /api/people?q=...&type=...` | Etsi henkilöitä     |
| `addPerson()`     | `POST /api/people`               | Lisää henkilö       |
| `editPerson()`    | `PUT /api/people/{id}`           | Muokkaa henkilöä    |

#### `contractsService.ts`

| Funktio            | Päätepiste                   | Kuvaus         |
| ------------------ | ---------------------------- | -------------- |
| `createContract()` | `POST /api/contracts`        | Luo sopimus    |
| `removeContract()` | `DELETE /api/contracts/{id}` | Poista sopimus |

#### `roomsService.ts`

| Funktio          | Päätepiste            | Kuvaus                        |
| ---------------- | --------------------- | ----------------------------- |
| `findAllRooms()` | `GET /api/rooms`      | Hae kaikki huoneet            |
| `findRoomById()` | `GET /api/rooms/{id}` | Hae huone tietyllä id-arvolla |
| `editRoom()`     | `PUT /api/rooms/{id}` | Muokkaa huonetta              |

#### `referenceDataService.ts`

| Funktio                   | Päätepiste                                | Kuvaus             |
| ------------------------- | ----------------------------------------- | ------------------ |
| `findAllDepartments()`    | `GET /api/reference-data/departments`     | Hae osastot        |
| `findAllTitles()`         | `GET /api/reference-data/titles`          | Hae nimikkeet      |
| `findAllResearchGroups()` | `GET /api/reference-data/research-groups` | Hae tutkimusryhmät |
| `findAllRoomTypes()`      | `GET /api/reference-data/room-types`      | Hae huonetyypit    |

## Monorepo

| Teknologia                                | Kuvaus           |
| ----------------------------------------- | ---------------- |
| [TypeScript](https://typescriptlang.org/) | Ohjelmointikieli |
| [Playwright](https://playwright.dev/)     | E2E-testit       |

## Hakemistorakenne

```
.
├── .github
│   ├── ISSUE_TEMPLATE    # Issue-templatet
│   │   ├── CHORE.yml
│   │   ├── TASK.yml
│   │   └── USER-STORY.yml
│   ├── workflows    # CI- ja CD-workflowt
│   │   ├── cd-build-and-push.yaml
│   │   ├── cd-production.yaml    # Production CD-workflow (GitHub Releaset)
│   │   ├── cd-staging.yaml    # Staging CD-workflow (main)
│   │   ├── ci-app.yaml    # E2E-testit
│   │   ├── ci-backend.yaml
│   │   ├── ci-frontend.yaml
│   │   └── ci.yaml    # Pää-CI-workflow
│   ├── codecov.yml    # Codecovin konfiguraatio
│   └── pull_request_template.md    # PR-template
├── e2e-tests
│   ├── add-person.spec.ts
│   ├── change-settings.spec.ts
│   ├── edit-person.spec.ts
│   ├── edit-room.spec.ts
│   ├── floor-map.spec.ts
│   ├── legend.spec.ts
│   ├── profile-menu.spec.ts
│   ├── remove-person.spec.ts
│   ├── search-person.spec.ts
│   └── testHelper.ts
├── manifests    # OpenShiftin konfiguraatiot
│   ├── .gitignore
│   ├── configmap-example
│   ├── deployment.yaml
│   ├── imagestream.yaml
│   ├── redis-configmap-example
│   ├── redis-deployment.yaml
│   ├── redis-service.yaml
│   ├── route.yaml
│   └── service.yaml
├── .dockerignore
├── .eslintignore
├── .gitignore
├── Dockerfile    # Sovelluksen Docker-imagen build-konfiguraatio
├── LICENSE
├── package-lock.json
├── package.json    # Riippuvuudet ja komennot
├── playwright.config.ts    # Playwrightin konfiguraatio
└── README.md
```

## OIDC-kirjautuminen

OpenID Connect (OIDC) on moderni autentikointiprotokolla, jota käytetään sovelluksessa Helsingin yliopiston käyttäjätunnuksilla kirjautumiseen. OIDC:n käytölle on neljä syytä:

- Se on yliopiston virallinen kirjautumismenetelmä.
- Se mahdollistaa turvallisen kirjautumisen (OAuth 2.0 -laajennus).
- Käyttäjät voivat käyttää yliopiston tunnuksiaan.
- Ei tarvitse hallita salasanoja.

### Toimintaperiaate käyttäjän näkökulmasta

1. Käyttäjä avaa sovelluksen.
2. Sovellus ohjaa yliopiston kirjautumissivulle.
3. Käyttäjä kirjautuu sisään yliopiston tunnuksilla.
4. Yliopiston kirjautumissivulta ohjataan takaisin sovellukseen.
5. Käyttäjä on kirjautunut sisään ja voi käyttää sovellusta.

### Komponentit

#### Yliopiston kirjautumispalvelin

- Hoitaa varsinaisen käyttäjän tunnistamisen.
- Palauttaa käyttäjätiedot sovellukseen.
- Test-ympäristö: `https://login-test.it.helsinki.fi`
- Tuotanto: `https://login.it.helsinki.fi`

#### Backend

- Ohjaa käyttäjän yliopiston kirjautumiseen.
- Vastaanottaa käyttäjätiedot yliopistolta.
- Luo ja hallinnoi sessioita.
- Tiedostot: `environmentConfig.ts`, `oidcConfig.ts`, `sessionConfig.ts`, `authRoutes.ts`

#### Frontend

- Tarkistaa onko käyttäjä kirjautunut (`GET /api/user`).
- Ohjaa kirjautumissivulle jos ei ole (`window.location.href = '/api/login'`).
- Näyttää käyttäjätiedot kirjautumisen jälkeen.

#### Session-tallennus (Redis)

- Tallentaa kirjautuneiden käyttäjien sessiot.
- Mahdollistaa session säilymisen palvelimen uudelleenkäynnistyksessä.
- Toimii usean palvelin-instanssin kanssa.
- Hostataan OpenShiftissä.

### SP-Registry

Yliopiston kirjautumisen käyttäminen sovelluksessa vaati sovelluksen rekisteröimistä yliopiston [sovellusrekisteriin](https://sp-registry.it.helsinki.fi/) (SP-registry).

Rekisteristä saadaan sovelluksen kirjautumisessa vaaditut `Client ID` ja `Client Secret`.
