# PVA4 — PHP 09: Databáze

Obsahem repozitáře je cvičení k přednáškám *PHP a databáze* a *Vkládání dat
z formuláře*. Navazuje na `PHP_08_Formulare` — pokračujete ve fiktivní
aplikaci **Maturita**, portálu pro maturitní témata a konzultace.

Aplikace zatím drží data v polích přímo v kódu a odeslaný dotaz z kontaktního
formuláře se nikam neuloží. Dnes data přesunete do databáze **MySQL**: témata
a konzultace se budou načítat z tabulek, kontaktní formulář začne dotazy
ukládat a nová stránka *Dotazy* je vedoucímu práce vypíše. Pro práci
s databází si napíšete knihovnu `includes/databaze.php` podle přednášky.

## Struktura projektu

```
/includes
  config.php        ← Než začnete
  db.example.php    ← vzor připojení k databázi (Než začnete)
  db.php            ← vaše přihlašovací údaje, vytvoříte si ho (do gitu nepatří)
  databaze.php      ← knihovna pro databázi (ÚKOL 1)
  formular.php      ← knihovna pro formuláře (z PHP_08)
  functions.php     ← funkce aplikace (z PHP_08)
/sql
  maturita.sql      ← databáze s ukázkovými daty (neměňte)
/templates
  header.php, footer.php, menu.php, metric-card.php   ← beze změny
/uploads            ← fotky z PHP_08
index.php           ← Přehled: ÚKOL 1–3
aboutme.php         ← Profil: ÚKOL 1, 6
contact.php         ← Kontakt: ÚKOL 1, 4
dotazy.php          ← Dotazy: ÚKOL 1, 5, 7
odpovedi.md         ← odpovědi na otázky z úkolů
```

## Jak postupovat

Zadání úkolů je níže v tomto README. V kódu najdete **značky**
`// --- ÚKOL N: … ---` (v PHP) a `<!-- ÚKOL N: … -->` (v HTML), které
ukazují, kam řešení patří. Když je úkol hotový, značku smažte.

| Úkol | Soubor | Co děláte |
| --- | --- | --- |
| 1 | `databaze.php`, všechny stránky | Knihovna a připojení k databázi |
| 2 | `index.php` | Historická témata z databáze |
| 3 | `index.php` | Vyhledávání a filtry v SQL **[+ odpověď]** |
| 4 | `contact.php` | Kontaktní formulář ukládá dotaz **[+ odpověď]** |
| 5 | `dotazy.php` | Stránka Dotazy |
| 6 | `aboutme.php` | Konzultace z databáze |
| 7 | `dotazy.php` | **Bonus:** stránkování dotazů |

Úkoly označené **[+ odpověď]** chtějí kromě kódu i krátkou odpověď do
souboru `odpovedi.md` pod nadpis daného úkolu.

**Názvy, parametry, typy funkcí i texty na stránkách dodržte přesně podle
zadání** — automatická kontrola funkce volá, posílá formuláře, porovnává,
co se zobrazí, a dívá se, co se uložilo do databáze.

## Pravidla pro knihovnu `databaze.php`

Platí všechna pravidla pro funkce z PHP_07 a PHP_08, navíc:

- Hodnoty se do SQL dostanou **jen přes pojmenované parametry**: v dotazu
  `:nazev`, v poli parametrů `'nazev' => hodnota`. Proměnnou nikdy
  nevlepujte do SQL řetězce — ani „ošetřenou“.
- Pole parametrů musí mít přesně ty názvy, které jsou v dotazu, a každý
  název smí být v jednom dotazu jen jednou. Jinak PDO skončí chybou
  `SQLSTATE[HY093]: Invalid parameter number`.
- Data se ukládají **v původní podobě**, jak je uživatel napsal. Escapuje se
  až při výpisu do HTML přes `escapuj()`.
- Funkce nic nevypisují, jen vrací hodnotu, a na `$_GET` ani `$_POST`
  nesahají.

## Než začnete

1. V `includes/config.php` přepište `yourName` na své jméno a verzi
   aplikace zvyšte na `1.6`.
2. Spusťte databázový server (FlyEnv nebo XAMPP) a nahrajte databázi ze
   souboru `sql/maturita.sql`. Nejjednodušší je phpMyAdmin: záložka
   *Import*, vyberte soubor a potvrďte *Importovat*. V terminálu ve složce
   cvičení (funguje v PowerShellu, cmd i bashi):

   ```sh
   mysql -u root -p -e "source sql/maturita.sql"
   ```

   - Na výzvu `Enter password:` zadejte heslo uživatele `root`. V XAMPP je
     prázdné, stačí Enter.
   - Když terminál příkaz `mysql` nezná, není jeho složka v PATH. Spusťte
     ho celou cestou (u XAMPP `C:\xampp\mysql\bin\mysql.exe`), nebo
     použijte phpMyAdmin.
   - Zápis `mysql -u root -p < sql/maturita.sql` z návodů na internetu
     v PowerShellu nefunguje, znak `<` tam neznamená čtení ze souboru.

   Vznikne databáze `maturita` se třemi tabulkami (`topics`,
   `consultations`, `messages`) a uživatel `maturita` s heslem `maturita`,
   který smí data jen číst a měnit (`SELECT`, `INSERT`, `UPDATE`,
   `DELETE`), ne mazat tabulky. Skript můžete spustit kdykoli znovu —
   databázi vrátí do původního stavu.
3. Zkopírujte `includes/db.example.php` jako `includes/db.php`. Soubor
   `db.php` je v `.gitignore`, přihlašovací údaje do repozitáře nepatří.
   Pokud máte databázi jinde nebo pod jiným uživatelem, údaje v něm upravte.

Automatická kontrola si databázi zakládá sama ze `sql/maturita.sql`
a vytvoří si vlastní `includes/db.php` — soubor `sql/maturita.sql`
proto neměňte.

## Zadání

### ÚKOL 1 · Knihovna `databaze.php` (`databaze.php`, všechny stránky)

Soubor `includes/databaze.php` je připravený, zatím prázdný. Napište do něj
pět funkcí podle přednášky:

| Funkce | Vrací |
| --- | --- |
| `pripojDatabazi(array $config): PDO` | připojení `new PDO(...)` podle pole `['dsn' => …, 'uzivatel' => …, 'heslo' => …]` s volbami: chyba = výjimka (`PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION`), řádek = asociativní pole (`PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC`) a bez emulace (`PDO::ATTR_EMULATE_PREPARES => false`) |
| `proved(PDO $db, string $sql, array $parametry = []): PDOStatement` | dotaz připravený přes `prepare()` a provedený přes `execute($parametry)` |
| `vyberRadky(PDO $db, string $sql, array $parametry = []): array` | všechny řádky výsledku (`fetchAll()`), `[]` když nic |
| `vyberRadek(PDO $db, string $sql, array $parametry = []): ?array` | jeden řádek (`fetch()`), `null` když nic |
| `vyberHodnotu(PDO $db, string $sql, array $parametry = []): mixed` | hodnotu prvního sloupce (`fetchColumn()`), `false` když nic |

Na stránkách `index.php`, `aboutme.php`, `contact.php` a `dotazy.php`
knihovnu načtěte pod načtením `formular.php` a připojte se:

```php
require_once __DIR__ . '/includes/databaze.php';

$db = pripojDatabazi(require __DIR__ . '/includes/db.php');
```

**Očekávaný výsledek:** `vyberHodnotu($db, 'SELECT COUNT(*) FROM topics')`
vrátí `9`, `vyberRadek($db, 'SELECT title FROM topics WHERE id = :id', ['id' => 999])`
vrátí `null`.

### ÚKOL 2 · Historická témata z databáze (`index.php`)

Pole `$topics` nahraďte jedním dotazem:

```php
$topics = vyberRadky($db, 'SELECT title, author, year, grade FROM topics ORDER BY id');
```

Sloupce tabulky se jmenují stejně jako klíče pole, takže zbytek stránky
(statistiky i tabulka) funguje beze změny.

**Očekávaný výstup:** v databázi je o jedno téma víc než v původním poli —
tabulka ukazuje `Nalezeno: 9` včetně tématu *Mobilní aplikace pro školní
jídelníček* a průměrná známka je `2.33`.

### ÚKOL 3 · Vyhledávání a filtry v SQL (`index.php`) [+ odpověď]

Funkce `filterTopics()` z PHP_08 prochází témata v PHP. S databází je
správnější nechat hledat databázi — vrátí jen to, co je potřeba.

1. SQL dotaz poskládejte z podmínek a hodnoty sbírejte do pole parametrů:

   ```php
   $sql = 'SELECT title, author, year, grade FROM topics WHERE title LIKE :hledat';
   $parametry = ['hledat' => '%' . $search . '%'];
   ```

   Je-li vybraný rok (`$year !== 0`), přidejte `' AND year = :rok'` a rok do
   pole: `$parametry['rok'] = $year;`.
2. Filtr podle známek z bonusu PHP_08 převeďte také. Seznam hodnot nejde
   předat jedním parametrem, každá známka potřebuje vlastní
   (`:znamka0`, `:znamka1`, …). `array_values()` zajistí, že se do názvu
   parametru (a tím do SQL) nedostane klíč pole, který poslal uživatel:

   ```php
   if ($grades !== []) {
       $nazvy = [];
       foreach (array_values($grades) as $i => $znamka) {
           $nazvy[] = ':znamka' . $i;
           $parametry['znamka' . $i] = $znamka;
       }
       $sql .= ' AND grade IN (' . implode(', ', $nazvy) . ')';
   }
   ```

3. Nalezená témata načtěte
   `$foundTopics = vyberRadky($db, $sql . ' ORDER BY id', $parametry);`
   a volání `filterTopics()` z `index.php` smažte.

Hledaný text píše uživatel — do SQL ho **nikdy nevlepujte**
(`"… LIKE '%$search%'"`), jen jako parametr.

**Očekávaný výstup:** `index.php?hledat=škol` → `Nalezeno: 6`,
`index.php?hledat=ŠKOL&rok=2025` → `Nalezeno: 2` (databáze s porovnáním
`utf8mb4_czech_ci` nerozlišuje velká a malá písmena),
`index.php?hledat=' OR '1'='1` → `Nalezeno: 0` a žádná chyba.

**Do `odpovedi.md`:** Co aplikace ukáže pro hledání `' OR '1'='1` a proč se
dotaz nerozbil? Co by se stalo, kdybyste hodnotu do SQL vlepili?

### ÚKOL 4 · Kontaktní formulář ukládá dotaz (`contact.php`) [+ odpověď]

Platný dotaz zatím jen přesměruje na poděkování. Uložte ho do tabulky
`messages` (sloupce `name`, `email`, `type`, `message`; čas `created_at`
doplní databáze sama):

1. Uvnitř `if ($chyby === [])`, **před** `presmeruj(…)`, zavolejte
   `proved()` s dotazem
   `INSERT INTO messages (name, email, type, message) VALUES (:jmeno, :email, :typ, :zprava)`
   a polem `['jmeno' => $jmeno, 'email' => $email, 'typ' => $typ, 'zprava' => $zprava]`.
2. Hodnoty před uložením neupravujte ani neescapujte. Kontrola CSRF tokenu
   zůstává úplně na začátku zpracování.

**Očekávaný výstup:** po odeslání formuláře je v tabulce `messages` nový
řádek (ověřte v phpMyAdminu). Jméno `Jan O'Brien` je uložené i s apostrofem
a zpráva `<b>ahoj</b>` přesně tak, jak byla napsaná. Chybný formulář ani
požadavek bez tokenu nic neuloží.

**Do `odpovedi.md`:** Pošlete dotaz se zprávou `<b>ahoj</b>` a podívejte se
do tabulky `messages`. Jak je zpráva uložená a proč ji neescapujeme už při
ukládání?

### ÚKOL 5 · Stránka Dotazy (`dotazy.php`)

V menu přibyla stránka *Dotazy* — přehled dotazů pro vedoucího práce.

1. Počet dotazů načtěte přes
   `vyberHodnotu($db, 'SELECT COUNT(*) FROM messages')` a vypište ho do
   úvodní karty jako `Celkem dotazů: 7`.
2. Dotazy načtěte **od nejnovějšího**:

   ```sql
   SELECT name, email, type, message, DATE_FORMAT(created_at, '%e. %c. %Y %H:%i') AS created
   FROM messages ORDER BY created_at DESC, id DESC
   ```

3. Každý dotaz vypište jako `<article>` se jménem, e-mailem, typem (popis
   z pole `$typy`), datem a zprávou. Všechno, co zadal uživatel, vypisujte
   **jen přes `escapuj()`**.
4. Když dotaz žádný není, ukažte `Zatím žádné dotazy.`

**Očekávaný výstup:** `Celkem dotazů: 7`, první je dotaz *Petra
Svobodová*. Zpráva od *Tereza Nováková* ukáže
`<script>alert('xss')</script>` jako text, nic se nespustí. Dotaz odeslaný
z kontaktu se objeví jako první.

### ÚKOL 6 · Konzultace z databáze (`aboutme.php`)

Pole `$consultations` nahraďte dotazem nad tabulkou `consultations`.
Sloupec `date` je typu `DATE` (`2026-12-03`), stránka ale ukazuje
`3. 12. 2026` — převeďte ho v SQL funkcí `DATE_FORMAT`:

```php
$consultations = vyberRadky($db, "SELECT DATE_FORMAT(date, '%e. %c. %Y') AS date, topic, state
    FROM consultations ORDER BY consultations.date");
```

Pozor na řazení: alias `date` je už text, `ORDER BY date` by řadil
abecedně (`19. 11.` před `24. 9.`). Proto `consultations.date` — skutečný
sloupec s datem.

**Očekávaný výstup:** v seznamu konzultací přibyla
`3. 12. 2026 – Testování aplikace (naplánována)`, nejbližší konzultace je
dál `5. 11. 2026 – Návrh databáze`.

### ÚKOL 7 · Bonus: stránkování dotazů (`dotazy.php`)

Dotazů bude přibývat. Ukazujte jich **5 na stránku**:

1. Číslo stránky načtěte z adresy:
   `$strana = nactiCislo($_GET, 'strana', 1, 1000) ?? 1;`
2. Do dotazu z úkolu 5 přidejte `LIMIT :limit OFFSET :offset` s parametry
   `['limit' => 5, 'offset' => ($strana - 1) * 5]`. `LIMIT :limit` funguje
   díky `PDO::ATTR_EMULATE_PREPARES => false` z úkolu 1.
3. Pod seznam přidejte odkazy
   `<a href="dotazy.php?strana=2">Další strana</a>` (jen když další stránka
   existuje: `$strana * 5 < $pocet`) a `Předchozí strana` (jen když
   `$strana > 1`).

**Očekávaný výstup:** `dotazy.php` ukáže 5 nejnovějších dotazů a odkaz
*Další strana*, `dotazy.php?strana=2` zbylé dva (*Vojtěch Dvořák*,
*Kristýna Veselá*), `dotazy.php?strana=abc` první stránku bez varování.

## Jak spustit stránku

Databázový server (FlyEnv nebo XAMPP) musí běžet.

**Přes FlyEnv:** nastavte tuto složku jako document root webu a otevřete
`http://localhost/index.php` (port si ověřte v nastavení FlyEnv).

**Bez nastavování** — vestavěný server PHP, ve složce s cvičením spusťte:

```sh
php -S localhost:8000
```

…a otevřete `http://localhost:8000/index.php`.

Když se stránka nepřipojí (`SQLSTATE[HY000] [1045] Access denied…` nebo
`[2002]`), zkontrolujte, že databázový server běží, že jste nahráli
`sql/maturita.sql` a že údaje v `includes/db.php` sedí.

## Konvence, které se od vás čekají

Stejné jako v předchozích cvičeních, navíc z přednášek o databázi:

- **Funkce knihovny** česky podle přednášky (`pripojDatabazi`,
  `vyberRadky`), tabulky a sloupce anglicky jako klíče dat aplikace
  (`title`, `author`).
- **Hodnoty do SQL jen přes pojmenované parametry** `:nazev`, nikdy
  skládáním řetězců.
- **Data ukládat neupravená, vypisovat přes `escapuj()`.**
- **Přihlašovací údaje** jen v `includes/db.php`, mimo git.

## Jak poznáte, že to máte správně

- Přehled ukazuje 9 témat a hledání funguje i s `' OR '1'='1` bez chyby.
- Odeslaný dotaz najdete v phpMyAdminu i na stránce *Dotazy*.
- Nikde se neobjeví `Warning`, `Fatal error` ani `PDOException`.

## Odevzdání

Práci odevzdáváte do svého repozitáře přes **Classroom 50**:

```sh
git add .
git commit -m "Cviceni 09 - vypracovano"
git push
```

Soubor `includes/db.php` se díky `.gitignore` neodešle — tak to má být.

Po každém pushi dostanete v pull requestu *Feedback* automatickou
zpětnou vazbu: které požadavky jsou splněné a nápovědu k těm, které ne.

## Licence

© Adam Fišer. Zadání cvičení je dostupné pod licencí [CC BY-NC-SA 4.0](LICENSE): uveďte autora a odkaz na zdroj, neužívejte komerčně, odvozená díla šiřte pod stejnou licencí.

Startovací kód a testy jsou pod licencí [MIT](LICENSE-CODE). Vlastní řešení zůstává dílem svého autora.
