# Koodauskäytänteet

## Työkalut

### Frontend

- **[React](https://react.dev/) + [Vite](https://vitejs.dev/)** - Käyttöliittymä ja build-työkalu
- **[Vitest](https://vitest.dev/)** - Testit

### Backend

- **[Node.js](https://nodejs.org/) + [Express](https://expressjs.com/)** - Runtime-ympäristö ja palvelin
- **[Node Test Runner](https://nodejs.org/api/test.html)** - Testit

### Tietokanta

- **[PostgreSQL](https://www.postgresql.org/)** - Relaatiotietokanta

### E2E

- **[Playwright](https://playwright.dev/)** - End-to-end testit

### Kehitystyökalut

- **[Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)** - Koodin formatointi
- **[ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)** - Koodin linttaus

### Deployment

- **[OpenShift](https://github.com/HY-TKTL/TKT20007-Ohjelmistotuotantoprojekti/tree/master/openshift)** - Sovelluksen julkaisu

## Git-käytännöt

### Commitit

- Käytä [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) -formaattia

**Formaatti:**

```
<tyyppi>: <kuvaus>

[valinnainen body]

[valinnainen footer]
```

**Yleisimmät tyypit:**

- `feat:` - Uusi ominaisuus
- `fix:` - Bugikorjaus
- `docs:` - Dokumentaation muutokset
- `style:` - Koodin muotoilun muutokset (ei vaikuta koodin toimintaan)
- `refactor:` - Koodin refaktorointi
- `test:` - Testien lisääminen tai muokkaaminen
- `chore:` - Muut muutokset (esim. build-prosessi, dependencyt)

**Esimerkki:**

```
feat: add user authentication

Implement JWT-based authentication system with login and logout functionality.
Includes password hashing with bcrypt and token refresh mechanism.
```

### Branchit

- **Main-branch**: Vain toimiva koodi
- Kaikki päivitykset main-branchiin pull requestien kautta
- Nimeämiskäytäntö: `<tyyppi>/<nimi>`
  - Esimerkki: `feat/initialize-project`

## Pull Request -vaatimukset

### Pakolliset kentät

1. **Otsikko**
   - Tarkempi kuin pelkkä branchin nimi
   - Korkeintaan yksi lause
2. **Kuvaus**
   - Lyhyt ja ytimekäs
   - Vastaa kysymykseen: "Mitä teit?"

### Esimerkki

1. **Otsikko**

```
Add user authentication system with JWT tokens
```

2. **Kuvaus**

```markdown
- Added login and logout endpoints
- Implemented password hashing with bcrypt
- Added token refresh mechanism
- Updated database schema with user tables
```

## Koodi

### TypeScript-käytännöt

- **Tyypitys**
  - Määrittele eksplisiittiset tyypit funktioiden parametreille ja paluuarvoille

    ```typescript
    function getUser(id: UserId): UserData {
      // ...
    }

    const [user, setUser] = useState<UserData | null>(null);
    const [count, setCount] = useState<number>(0);
    ```

- **Nimeäminen**
  - Muuttujat ja funktiot: `camelCase`
  - Käytä kuvaavia nimiä muuttujille ja funktioille

    ```typescript
    // Huono
    function calc(x: number, y: number): number {
      return x + y;
    }
    const d = new Date();

    // Hyvä
    function calculateTotalPrice(price: number, tax: number): number {
      return price + tax;
    }
    const currentDate = new Date();
    ```

  - Interfaces: `PascalCase` (esim. `UserData`)

    ```typescript
    interface UserData {
      id: string;
      name: string;
      email: string;
    }
    ```

  - Types: `PascalCase` (esim. `UserId`)

    ```typescript
    type UserId = string;
    type UserRole = "admin" | "user" | "guest";
    ```

  - Konstantit: `UPPER_SNAKE_CASE`
    ```typescript
    const BASE_URL: string = "http://localhost:3000";
    ```

- **Funktiot**
  - Käytä `function()` syntaksia nimetyissä funktioissa
    ```typescript
    // Nimetty funktio
    function calculateSum(a: number, b: number): number {
      return a + b;
    }
    ```
  - Käytä arrow funktioita callback-funktioissa

    ```typescript
    // Arrow funktio callbackissa
    const numbers: number[] = [1, 2, 3, 4, 5];
    const doubled = numbers.map((num: number): number => num * 2);
    ```

### HTML-käytännöt

- **Semanttinen HTML**
  - Käytä aina mahdollisuuksien mukaan semanttisia HTML-elementtejä (esim. `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<button>`, `<form>`, `<label>`, `<table>`, jne.)
  - Vältä pelkkien `<div>` ja `<span>`-elementtien käyttöä, jos parempi vaihtoehto on olemassa

    ```html
    <!-- Huono -->
    <div>
      <div>
        <ul>
          <li><a href="/">Home</a></li>
          <li><a href="/portfolio">Portfolio</a></li>
          <li><a href="/contact">Contact</a></li>
        </ul>
      </div>
    </div>

    <!-- Hyvä -->
    <header>
      <nav>
        <ul>
          <li><a href="/">Home</a></li>
          <li><a href="/portfolio">Portfolio</a></li>
          <li><a href="/contact">Contact</a></li>
        </ul>
      </nav>
    </header>
    ```

### CSS-käytännöt

- Käytä ensisijaisesti luokkia (class) tyylien kohdistamiseen.
- Luokat: `kebab-case` (esim. `nav-items`)

  ```css
  .nav-items {
    /* ... */
  }
  ```