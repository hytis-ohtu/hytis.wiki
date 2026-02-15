# Arkkitehtuuri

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
     - `authRoutes.ts` Sisältää todentamisroutet kirjautumiseen
   - `types/` Sisältää Typescriptin tyyppien määrittelystä vastaavat tiedostot
     - `express.ts` Määrittää tyypit Expressin Request- ja User-objekteille
   - `tests/` Sisältää yksikkö- ja integraatiotestit

### API-reitit

| Reitti | Metodi | Tiedosto | Kuvaus | Vastaus |
|--------|--------|----------|--------|---------|
| `/api/user` | GET | `authRoutes.ts` | Palauttaa kirjautuneen käyttäjän tiedot | `200 + käyttäjä` tai `401` jos käyttäjä ei ole kirjautunut |
| `/api/login` | GET | `authRoutes.ts` | Aloittaa kirjautumisen (mock kehityksessä, OIDC tuotannossa) | Ohjaus frontendiin |
| `/api/login/callback` | GET | `authRoutes.ts` | OIDC callback-käsittelijä (vain tuotanto) | Ohjaus frontendiin tai `501` kehityksessä |
| `/api/logout` | POST | `authRoutes.ts` | Tuhoaa session ja kirjaa käyttäjän ulos | `200 + onnistumisviesti` tai `500` jos uloskirjautuminen epäonnistuu |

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
## Api reitit

| Endpoint | Method | Purpose | Service File |
|-----------|--------|---------|--------------|
| `GET /api/user` | Tarkasta kirjautuminen | `authService.ts` | Kyllä (cookies) |
| `POST /api/logout` | Uloskirjautuminen | `authService.ts` | Kyllä (cookies) |
| `GET /api/login` | Uudelleenohjaus kirjautumiseen | `authService.ts` | Ei (uudelleenohjaus) |
| `GET /ping` | Yhteyden tarkastus | `pingService.ts` | Ei |
| `GET /api/rooms/{id}` | Huonetiedon haku | `roomsService.ts` |  |
