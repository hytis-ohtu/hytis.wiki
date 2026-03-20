## Openshift

Openshift on kubernetespohjainen konttipalvelu. HYTiS toimii tietotekniikkakeskuksen hallinnoimalla klusterilla. Openshift deployment koostuu podeista. Podien määrä on muutettavissa. Jos podi kaatuu, se käynnistyy uudestaan automaattisesti. Podin sisällä on yksi docker kontti, mikä on määritelty docker imagessa. Openshiftissä ei käsitellä docker imageja vaan kaikki konfigurointi tapahtuu joko imagen build vaiheessa tai deploymentin omissa .yaml tiedostoissa.

### Hakemistot

Kaikki Openshiftiin liittyvät tiedostot ovat `manifest/` kansion alla

- `deployment.yaml` päätiedosto mikä luo deploymentin minkä sisällä itse sovellus on
- `imagestream.yaml` docker imagen päivittäminen
- `route.yaml` antaa deploymentille url osoitteen ja uudelleenohjaa liikenteen oikeaan porttiin
- `service.yaml` yhdistää kaksi porttia keskenään. Tämän sovelluksen tapauksessa sitä ei oikeastaan käytetä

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
  - `types/` Sisältää Typescriptin tyyppien määrittelystä vastaavat tiedostot
    - `express.ts` Määrittää tyypit Expressin Request- ja User-objekteille
  - `tests/` Sisältää yksikkö- ja integraatiotestit

### API-reitit

| Reitti                | Metodi | Tiedosto          | Kuvaus                                                       | Vastaus                                                                                                |
| --------------------- | ------ | ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `/api/user`           | GET    | `authRouter.ts`   | Palauttaa kirjautuneen käyttäjän tiedot                      | `200 + käyttäjä` tai `401` jos käyttäjä ei ole kirjautunut                                             |
| `/api/login`          | GET    | `authRouter.ts`   | Aloittaa kirjautumisen (mock kehityksessä, OIDC tuotannossa) | Ohjaus frontendiin                                                                                     |
| `/api/login/callback` | GET    | `authRouter.ts`   | OIDC callback-käsittelijä (vain tuotanto)                    | Ohjaus frontendiin tai `501` kehityksessä                                                              |
| `/api/logout`         | POST   | `authRouter.ts`   | Tuhoaa session ja kirjaa käyttäjän ulos                      | `200 + onnistumisviesti` tai `500` jos uloskirjautuminen epäonnistuu                                   |
| `/api/rooms`          | GET    | `roomsRouter.ts`  | Palauttaa listan kaikista huoneista                          | `200 + huoneet`                                                                                        |
| `/api/rooms/:id`      | GET    | `roomsRouter.ts`  | Palauttaa yksittäisen huoneen tiedot käyttäjineen            | `200 + huone` tai `404` jos huonetta ei löydy                                                          |
| `/api/people`         | POST   | `peopleRouter.ts` | Luo uuden henkilön tietokantaan                              | `201 + käyttäjä` tai `400` jos etunimi tai sukunimi puuttuu, tai `500` jos luominen muuten epäonnistuu |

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
│   │   ├── MainView.tsx        # Pääikkunanäkymä
│   │   ├── MainView.css         # Tyylit pääikkunalle
│   │   └── AuthProvider.tsx     # Autentikaation tilanhallinta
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

### Api reitit

| Endpoint              | Method                         | Purpose           | Service File         |
| --------------------- | ------------------------------ | ----------------- | -------------------- |
| `GET /api/user`       | Tarkasta kirjautuminen         | `authService.ts`  | Kyllä (cookies)      |
| `POST /api/logout`    | Uloskirjautuminen              | `authService.ts`  | Kyllä (cookies)      |
| `GET /api/login`      | Uudelleenohjaus kirjautumiseen | `authService.ts`  | Ei (uudelleenohjaus) |
| `GET /ping`           | Yhteyden tarkastus             | `pingService.ts`  | Ei                   |
| `GET /api/rooms/{id}` | Huonetiedon haku               | `roomsService.ts` |                      |

###  Frontend-komponentit (11 kappaletta)

| Komponentti | Sijainti | Tarkoitus | Käyttöpaikka |
|-------------|----------|-----------|--------------|
| **App.tsx** | `src/components/` | Juurikomponentti, reititys ja todennus | main.tsx |
| **AuthProvider.tsx** | `src/components/` | Todennuksen kontekstipalvelin | App.tsx |
| **TopBar.tsx** | `src/components/` | Sovelluksen yläpalkki | App.tsx |
| **TopBarMenu.tsx** | `src/components/` | Käyttäjän pudotusvalikko | TopBar.tsx |
| **MainView.tsx** | `src/components/` | Pääkäyttönäkymä | App.tsx |
| **Legend.tsx** | `src/components/` | Kartan väriselite | MainView.tsx |
| **RoomDetails.tsx** | `src/components/` | Huonetietojen sivupaneeli | MainView.tsx |
| **PersonModal.tsx** | `src/components/` | Lisää/muokkaa henkilöä-ikkuna | RoomDetails.tsx |
| **PersonForm.tsx** | `src/components/` | Henkilötietojen lomake | PersonModal.tsx |
| **SettingsModal.tsx** | `src/components/` | Käyttäjäasetukset | TopBarMenu.tsx |
| **ConfirmationButton.tsx** | `src/components/` | Vahvistusikkuna | PersonModal.tsx |

### Komponenttihierarkia

```
App
├── AuthProvider (konteksti)
└── AppContent
    ├── TopBar (Yläpalkki)
    │   └── TopBarMenu (Valikko)
    │       ├── SettingsModal (Asetukset)
    │       └── ConfirmationButton (Vahvistus)
    └── MainView (Pääkäyttönäkymä)
        ├── Legend (Selite)
        └── RoomDetails (Huonetiedot)
            └── PersonModal (Henkilöikkuna)
                └── PersonForm (Lomake)
```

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
