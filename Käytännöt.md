## Git

### Commitit

Projektissa käytetään [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) -formaattia.

**Tyypit:**

| Tyyppi      | Kuvaus                                                                  |
| ----------- | ----------------------------------------------------------------------- |
| `feat:`     | Uudet ominaisuudet                                                      |
| `fix:`      | Bugikorjaus                                                             |
| `docs:`     | Dokumentaatio                                                           |
| `style:`    | Muotoilu (ei vaikuta koodin toimintaan)                                 |
| `refactor:` | Refaktorointi                                                           |
| `test:`     | Testien lisääminen tai muokkaaminen                                     |
| `build:`    | Riippuvuuksien muokkaaminen tai staging/production-ympäristön muutokset |
| `chore:`    | Projektin ylläpito ja muut sekalaiset toimet                            |

**Esimerkki:**

```
feat: add user authentication

Implement JWT-based authentication system with login and logout functionality.
Includes password hashing with bcrypt and token refresh mechanism.
```

### Haarat

`main`-haaralle lisätään vain toimivaa koodia. Kaikki muutokset `main`-haaraan tulevat PR:ien kautta muilta haaroilta.

Kaikki toiminnallisuus toteutetaan erillisissä haaroissa. Haarojen tulee olla mahdollisimman pieniä ja lyhytkestoisia.

Haarat nimetään Conventional Commits -tyyppisesti: `<tyyppi>/<nimi>`, esim. `feat/initialize-project`

## GitHub

### Pull Requestit (PR)

PR:iä käytetään `main`-haaran päivittämiseen. Jokaisesta Taskista luodaan PR, kun Task on valmis arvioitavaksi, tai tarvittaessa sen kehityksen aikana. Tällöin tulee tehdä **draft** PR. Jos PR arvioinnissa tulee ilmi isompia muutoksia ja niiden toteuttaminen tulee kestämään hieman enemmän, tulee silloin siirtää PR draftiksi.

PR:n Otsikko kirjoitetaan Conventional Commits -tyyppisesti: `<tyyppi>: <kuvaus>`, esim. `test: add playwright and page title test`.

PR:n kuvaus kirjoitetaan PR-templaten mukaisesti. Jokaisen otsikon alle tulee kirjoittaa kuvaus PR:n toiminnasta, paitsi jos se ei ole asianmukaista (esim. `Testing`-osio dokumentaation muutoksiin tms.). Tällöin voi kirjoittaa esim. `Ei uusia testejä, koska toiminnallisuus ei liity sovellukseen`.

Jokaiseen PR:n tulee lisätä siihen liittyvä Task sivupalkin `Development`-osiosta. Tällöin PR:n merge automaattisesti sulkee Taskin.

## Koodi

### TypeScript

#### Tyypitys

Funktioiden parametreille ja paluuarvoille tulee määritellä eksplisiittiset tyypit.

```typescript
function getUser(id: UserId): UserData {
  // ...
}
```

```typescript
const [user, setUser] = useState<UserData | null>(null);
const [count, setCount] = useState<number>(0);
```

#### Nimeäminen

- Muuttujat ja funktiot: `camelCase`.

  Käytä kuvaavia nimiä muuttujille ja funktioille.

  Huono:

  ```typescript
  function calc(x: number, y: number): number {
    return x + y;
  }
  const d = new Date();
  ```

  Hyvä:

  ```typescript
  function calculateTotalPrice(price: number, tax: number): number {
    return price + tax;
  }
  const currentDate = new Date();
  ```

- Interfacet: `PascalCase`.

  ```typescript
  interface UserData {
    id: string;
    name: string;
    email: string;
  }
  ```

- Tyypit: `PascalCase`.

  ```typescript
  type UserId = string;
  type UserRole = "admin" | "user" | "guest";
  ```

- Vakiot: `UPPER_SNAKE_CASE`.

  ```typescript
  const BASE_URL: string = "http://localhost:3000";
  ```

- Funktiot: `camelCase`.

  Käytä `function()` syntaksia nimetyissä funktioissa.

  ```typescript
  function calculateSum(a: number, b: number): number {
    return a + b;
  }
  ```

  Käytä arrow (`() => {}`) syntaksia callback-funktioissa.

  ```typescript
  const numbers: number[] = [1, 2, 3, 4, 5];
  const doubled = numbers.map((num: number): number => num * 2);
  ```

### HTML

Käytä aina mahdollisuuksien mukaan semanttisia HTML-elementtejä:

`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<button>`, `<form>`, `<label>`, `<table>`.

Vältä pelkkien `<div>` ja `<span>`-elementtien käyttöä.

Huono:

```html
<div>
  <div>
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/portfolio">Portfolio</a></li>
      <li><a href="/contact">Contact</a></li>
    </ul>
  </div>
</div>
```

Hyvä:

```html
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

### CSS

Käytä ensisijaisesti luokkia (class) tyylien kohdistamiseen.

- Luokat: `kebab-case`.

  ```css
  .nav-items {
    /* ... */
  }
  ```

### Markdown

Markdown kirjoitetaan [CommonMark](https://commonmark.org/)-spesifikaation mukaisesti.

Markdown-dokumentit formatoidaan Prettierillä. Prettier noudattaa CommonMarkia.
