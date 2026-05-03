## Openshift

Openshift on kubernetespohjainen konttipalvelu. HYTiS toimii tietotekniikkakeskuksen hallinnoimalla klusterilla. Openshift deployment koostuu podeista. Podien määrä on muutettavissa. Jos podi kaatuu, se käynnistyy uudestaan automaattisesti. Podin sisällä on yksi docker kontti, mikä on määritelty docker imagessa. Openshiftissä ei käsitellä docker imageja vaan kaikki konfigurointi tapahtuu joko imagen build vaiheessa tai deploymentin omissa .yaml tiedostoissa.

### Hakemistot

Kaikki Openshiftiin liittyvät tiedostot ovat `manifest/` kansion alla

- `deployment.yaml` päätiedosto mikä luo deploymentin minkä sisällä itse sovellus on
- `imagestream.yaml` docker imagen päivittäminen
- `route.yaml` antaa deploymentille url osoitteen ja uudelleenohjaa liikenteen oikeaan porttiin
- `service.yaml` yhdistää kaksi porttia keskenään. Tämän sovelluksen tapauksessa sitä ei oikeastaan käytetä
- `redis-deployment.yaml` määrittelee Redis-tietokannan sovelluksen kirjautumisen istunnonhallintaa varten
- `redis-service.yaml` mahdollistaa Redis-tietokantaan yhteydenottamisen palvelun nimellä klusterin sisältä
- `configmap-example` sisältää esimerkkikonfiguraation sovelluksen käyttämistä ympäristömuuttujista
- `redis-configmap-example` sisältää esimerkkikonfiguraation Redis-tietokannan käyttämistä ympäristömuuttujista

### Konfiguraatio

Ennen sovelluksen ja redis-tietokannan lisäämistä OpenShift-klusterille, tulee niiden käyttämille ympäristömuuttujille luoda `configmap.yaml` ja `redis-configmap.yaml` tiedostot `manifests/` kansioon.

OpenShift-klusterilla käynnissä olevan sovelluksen ja sen käyttämän redis-tietokannan ConfigMapien arvot voi nähdä seuraavasti

    oc describe configmaps hytis-config

    oc describe configmaps hytis-redis-config

### Sovelluksen käyttöönotto

Lisää sovellus ja sen käyttämä Redis-tietokanta OpenShift-klusterille

    oc apply -f manifests

Poista olemassa oleva sovellus ja sen käyttämä Redis-tietokanta OpenShift-klusterilta

    oc delete -f manifests

Sovellus käyttää Tiken ylläpitämää yhteiskäyttöistä tietokantaa. Sovelluksen ollessa käynnissä OpenShift-klusterilla, sen tietokannan alustaminen alkudatalla onnistuu seuraavasti

    oc exec -it $(oc get pods -l app=hytis -o jsonpath='{.items[0].metadata.name}') -- sh -c 'SEED_DB=true node build/src/seed.js'

Lisää tietoa muista kommennoista sekä Yliopiston OpenShift-klusterin käyttämisestä [tästä](https://github.com/HY-TKTL/TKT20007-Ohjelmistotuotantoprojekti/tree/master/openshift).

## Actions-workflow

Repositoryn actions workflow käynnistyy jos käyttäjä pushaa main-branchille tai tekee pull-requestin tai luo releasen. Se ensin pyörittää testit ja lintterit samaan aikaan erikseen frontend ja backend kansioille. Sen jälkeen se buildaa ja pushaa docker imagen. Jos kyseessä oli push tai pull request, tulee imagelle tagi `:staging` kun taas releasen julkaisemisessa tagi on `:release`

## Backend

### Teknologiat

- Node.js
- Express
- Passport
- Redis
- ESLint & Prettier

### Hakemistorakenne

- `src/` Sovelluksen juurikansio, joka sisältää päälogiikan ja käynnistystiedoston
  - `config/` Sisältää sovelluksen konfiguraatiotiedostot
    - `environmentConfig.ts` Sisältää sovelluksen keskeiset ympäristömuuttujat
    - `oidcConfig.ts` Määrittää Passport-kirjaston käyttämään OpenID Connectia (OIDC) kirjautumisen todentamiseen
    - `sessionConfig.ts` Määrittää session-middlewaren ja Passport-session käsittelyn
  - `data/`
  - `middleware/`
    - `mockAuth.ts` Luo väliaikaisen käyttäjän kehitysympäristössä. Mahdollistaa todentamisen testaamisen ilman oikeaa yliopiston kirjautumista.
  - `models/`
  - `routes/` Sisältää sovelluksen HTTP-reittien määrittelystä vastaavat tiedostot
    - `authRouter.ts` Sisältää todentamisroutet kirjautumiseen
    - `peopleRouter.ts` Sisältää henkilöihin liittyvät routet
    - `referenceDataRouter.ts` Sisältää henkilöön liittyvien tietojen käsittelyn routet
  - `types/` Sisältää Typescriptin tyyppien määrittelystä vastaavat tiedostot
    - `express.ts` Määrittää tyypit Expressin Request- ja User-objekteille
  - `tests/` Sisältää yksikkö- ja integraatiotestit

### API-reitit

| Reitti                                | Metodi | Tiedosto                 | Kuvaus                                                       | Vastaus                                                                                                                                                                                    |
| ------------------------------------- | ------ | ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/api/user`                           | GET    | `authRouter.ts`          | Palauttaa kirjautuneen käyttäjän tiedot                      | `200 + käyttäjä` tai `401` jos käyttäjä ei ole kirjautunut                                                                                                                                 |
| `/api/login`                          | GET    | `authRouter.ts`          | Aloittaa kirjautumisen (mock kehityksessä, OIDC tuotannossa) | Ohjaus frontendiin                                                                                                                                                                         |
| `/api/login/callback`                 | GET    | `authRouter.ts`          | OIDC callback-käsittelijä (vain tuotanto)                    | Ohjaus frontendiin tai `501` kehityksessä                                                                                                                                                  |
| `/api/logout`                         | POST   | `authRouter.ts`          | Tuhoaa session ja kirjaa käyttäjän ulos                      | `200 + onnistumisviesti` tai `500` jos uloskirjautuminen epäonnistuu                                                                                                                       |
| `/api/rooms`                          | GET    | `roomsRouter.ts`         | Palauttaa listan kaikista huoneista                          | `200 + huoneet`                                                                                                                                                                            |
| `/api/rooms/:id`                      | GET    | `roomsRouter.ts`         | Palauttaa yksittäisen huoneen tiedot käyttäjineen            | `200 + huone` tai `404` jos huonetta ei löydy                                                                                                                                              |
| `/api/rooms/:id`                      | PUT    | `roomsRouter.ts`         | Päivittää huoneen tiedot tietokannassa                       | `200 + huone` tai `404` jos huonetta ei löydy tai `500`/`400` jos päivitys epäonnistuu                                                                                                     |
| `/api/people`                         | POST   | `peopleRouter.ts`        | Luo uuden henkilön tietokantaan                              | `201 + henkilöt` tai `400` jos etunimi tai sukunimi puuttuu, tai `500` jos luominen muuten epäonnistuu                                                                                     |
| `/api/people`                         | GET    | `peopleRouter.ts`        | Palauttaa listan henkilöistä aakkosjärjestyksessä            | `200 + henkilöt` tai `500` jos haku epäonnistuu                                                                                                                                            |
| `/api/people`                         | PUT    | `peopleRouter.ts`        | Päivittää henkilön tiedot tietokannassa                      | `200 + henkilö` tai `400` jos etunimi tai sukunimi puuttuu, tai `500` jos päivitys epäonnistuu                                                                                             |
| `/api/reference-data/departments`     | GET    | `referenceDataRouter.ts` | Palauttaa listan kaikista osastoista                         | `200 + osastot` tai `500` jos haku epäonnistuu                                                                                                                                             |
| `/api/reference-data/titles`          | GET    | `referenceDataRouter.ts` | Palauttaa listan kaikista titteleistä                        | `200 + tittelit` tai `500` jos haku epäonnistuu                                                                                                                                            |
| `/api/reference-data/research-groups` | GET    | `referenceDataRouter.ts` | Palauttaa listan kaikista tutkimusryhmistä                   | `200 + tutkimusryhmät` tai `500` jos haku epäonnistuu                                                                                                                                      |
| `/api/contracts/:id`                  | DELETE | `contractsRouter.ts`     | Poistaa yksittäisen sopimuksen                               | `204` tai `404` jos sopimusta ei löydy, tai `500` jos poisto epäonnistuu                                                                                                                   |
| `/api/contracts`                      | POST   | `contractsRouter.ts`     | Luo uuden sopimuksen olemassa olevalle henkilölle            | `201` jos sopimus luotu, `400` jos personId tai roomId puuttuu tai henkilöllä on jo sopimus tälle huoneelle, `404` jos henkilöä tai huonetta ei löydy, tai `500` jos luominen epäonnistuu. |

## Frontend

### Teknologiat

- React 19
- TypeScript 5
- Vite 7
- Axios
- SVGR
- ESLint & Prettier

### Frontend hakemistorakenne

```
frontend/
├── src/
│   ├── assets/          # Staattiset kuvat (SVG)
│   ├── components/       # UI-komponentit
│   │   ├── AuthProvider     #
│   │   │   └── AuthProvider.tsx     # Autentikaation tilanhallinta
│   │   ├── ConfirmationDialog     #
│   │   │   ├── Confirmationdialog.tsx     #
│   │   │   └── Confirmationdialog.css     #
│   │   ├── Mapview     #
│   │   │   ├── ColorToggle     #
│   │   │   │   ├── ColorToggle.tsx     # Kartan väritystilan vaihtaminen
│   │   │   │   └── ColorToggle.css     # Väritystilan vaihtamisen tyylit
│   │   │   ├── Legend     # Kartan legenda
│   │   │   │   ├── Legend.tsx     # Legenda kartanväritykselle
│   │   │   │   └── Legend.css     # Legendan tyylit
│   │   │   ├── ZoomButtons     #
│   │   │   │   ├── ZoomButtons.tsx      # Kartan zoomaus-napit
│   │   │   │   └── ZoomButtons.css      # Zommaus-nappien tyylit
│   │   │   ├── Mapview.tsx      # Karttanäkymä
│   │   │   └── MapView.css      # Karttanäkymän tyylit
│   │   ├── PersonModal      # Henkilön muokkaus ja lisäys modaali ja sen osakomponentit
│   │   │   ├── PersonForm     #
│   │   │   │   ├── PersonForm.tsx      # Lomake henkilön lisäämiselle ja muokkaamiselle
│   │   │   │   └── PersonForm.css      # Henkilölomakkeen tyylit
│   │   │   ├── PersonModal.tsx      #
│   │   │   └── PersonModal.css      #
│   │   ├── PersonSearch      # Henkilöhaun komponetti
│   │   │   ├── PersonSearch.tsx      # Hakupalkki henkiöiden etsimiseen
│   │   │   └── PersonSearch.css      # Hakupalkin tyylit
│   │   ├── PersonSelector     #
│   │   │   ├── PersonSelector.tsx      #
│   │   │   └── PersonSelector.css      #
│   │   ├── RoomModal      # Huoneen muokkaus modaali ja sen osakomponentit
│   │   │   ├── RoomForm     #Huoneen muokkaus lomake
│   │   │   │   ├── RoomForm.tsx # Lomake huoneen tietojen muokkaamiselle
│   │   │   │   └── RoomForm.css # Huonelomakkeen tyylit
│   │   │   ├── RoomModal.tsx     #
│   │   │   └── RoomModal.css     #
│   │   ├── RoomSelectionProvider     #
│   │   │   └── RoomSelectionProvider.tsx     #
│   │   ├── SidePanel      # Sivupaneeli ja sen osakomponentit
│   │   │   ├── RoomInfo     #
│   │   │   │   └── RoomInfo.tsx      # Huoneentiedot
│   │   │   ├── RoomPeople     #
│   │   │   │   ├── RoomPersonCard     #
│   │   │   │   │   └── RoomPersonCard.tsx      # Henkilön tietojen esitys
│   │   │   │   └── RoomPeople.tsx      # Sivupaneelin henkilölista
│   │   │   ├── SidePanel.tsx      # Sivupaneeli
│   │   │   └── SidePanel.css      # Sivupaneelin tyylit
│   │   └── TopBar      # Yläpalkki ja sen osakomponentit
│   │       ├── SettingsModal     #
│   │       │   ├── SettingsModal.tsx      # Asetusvalikko
│   │       │   └── SettingsModal.css      # Asetusvalikon tyylit
│   │       ├── UserMenu     #
│   │       │   ├── UserMenu.tsx      # Käyttäjävalikko
│   │       │   └── UserMenu.css      # Käyttäjävalikon tyylit
│   │       ├── TopBar.tsx      # Yläpalkki
│   │       └── TopBar.css      # Yläpalkin tyylit
│   ├── contexts/        # React Context -tilat
│   │   └── AuthContext.ts      # Auth-contextin ja useAuth-hookin määrittelyt
│   ├── services/        # API-palvelut (backend-kutsut)
│   │   ├── authService.ts        # Autentikaatio (login, logout, session check)
│   │   ├── pingService.ts       # Backend yhteystesti
│   │   └── roomsService.ts     # Huoneiden hallinta
│   ├── types/           # TypeScript-tyypit
│   │   └── auth.ts              # UserData ja AuthContextType-rajaukset
│   ├── constants.ts      # Konstetit (API-URL)
│   ├── App.tsx          # Pääsovellus, AuthProvider-wrapper
│   └── main.tsx         # Sovelluksen sisääntulopiste
├── package.json         # Riippuvuudet ja skriptit
└── vite-env.d.ts      # Vite-ympäristömuuttujat


```

### Frontend palvelut

| Päätepiste                                  | Funktio     | Kuvaus                           | Tiedosto              |
| ------------------------------------------- | ---------- | -------------------------------- | ------------------------- |
| `GET /api/user`                             | getCurrentUser() | Tarkasta kirjautuminen           | authService.ts            |
| `POST /api/logout`                          | logout()   | Uloskirjautuminen                | authService.ts            |
| `GET /api/login`                            | login()    | Uudelleenohjaus kirjautumiseen   | authService.ts            |
| `GET /api/people`                           | findAllPeople() | Hae kaikki henkilöt               | peopleService.ts          |
| `GET /api/people?q=...&type=...`            | searchPeople() | Etsi henkilöitä                  | peopleService.ts          |
| `POST /api/people`                          | addPerson() | Lisää henkilö                    | peopleService.ts          |
| `PUT /api/people/{id}`                      | editPerson() | Muokkaa henkilöä                 | peopleService.ts          |
| `POST /api/contracts`                       | createContract() | Luo sopimus                      | contractsService.ts       |
| `DELETE /api/contracts/{id}`                | removeContract() | Poista sopimus                   | contractsService.ts       |
| `GET /api/rooms`                            | findAllRooms() | Hae kaikki huoneet               | roomsService.ts           |
| `GET /api/rooms/{id}`                       | findRoomById() | Hae huone id:llä                 | roomsService.ts           |
| `PUT /api/rooms/{id}`                       | editRoom()  | Muokkaa huonetta                 | roomsService.ts           |
| `GET /api/reference-data/departments`       | findAllDepartments() | Hae osastot                      | referenceDataService.ts   |
| `GET /api/reference-data/titles`            | findAllTitles() | Hae nimikkeet                    | referenceDataService.ts   |
| `GET /api/reference-data/research-groups`   | findAllResearchGroups() | Hae tutkimusryhmät               | referenceDataService.ts   |
| `GET /api/reference-data/room-types`        | findAllRoomTypes() | Hae huonetyypit                  | referenceDataService.ts   |

## OIDC-kirjautuminen

**OpenID Connect (OIDC)** on moderni autentikointiprotokolla, jota käytetään sovelluksessa Helsingin yliopiston käyttäjätunnuksilla kirjautumiseen. OIDC:n käytölle on neljä syytä:

- Se on yliopiston virallinen kirjautumismenetelmä
- Se mahdollistaa turvallisen kirjautumisen (OAuth 2.0 -laajennus)
- Käyttäjät voivat käyttää yliopiston tunnuksiaan
- Ei tarvitse hallita salasanoja

### Toimintaperiaate käyttäjän näkökulmasta

1. Käyttäjä avaa sovelluksen
2. Sovellus ohjaa yliopiston kirjautumissivulle
3. Käyttäjä kirjautuu sisään yliopiston tunnuksilla
4. Yliopiston kirjautumissivulta ohjataan takaisin sovellukseen
5. Käyttäjä on kirjautunut sisään ja voi käyttää sovellusta

### Komponentit

**1. Yliopiston kirjautumispalvelin**

- Hoitaa varsinaisen käyttäjän tunnistamisen
- Palauttaa käyttäjätiedot sovellukseen
- Test-ympäristö: `https://login-test.it.helsinki.fi`
- Tuotanto: `https://login.it.helsinki.fi`

**2. Backend**

- Ohjaa käyttäjän yliopiston kirjautumiseen
- Vastaanottaa käyttäjätiedot yliopistolta
- Luo ja hallinnoi sessioita
- Tiedostot: `environmentConfig.ts`, `oidcConfig.ts`, `sessionConfig.ts`, `authRoutes.ts`

**3. Frontend**

- Tarkistaa onko käyttäjä kirjautunut `(GET /api/user)`
- Ohjaa kirjautumissivulle jos ei ole `(window.location.href = '/api/login')`
- Näyttää käyttäjätiedot kirjautumisen jälkeen

**4. Session-tallennus (Redis)**

- Tallentaa kirjautuneiden käyttäjien sessiot
- Mahdollistaa session säilymisen palvelimen uudelleenkäynnistyksessä
- Toimii usean palvelin-instanssin kanssa
- Hostataan Openshiftissä

### SP-Registry

Yliopistokirjautumisen käyttäminen sovelluksessa vaati sovelluksen rekisteröimistä yliopiston SP-registryyn: https://sp-registry.it.helsinki.fi/

SP-Registrystä saadaan **Client ID** ja **Client Secret**.
