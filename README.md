# Przydział brygad — zakłady i przewoźnicy WTP

https://436.pl/przydzial-brygad/ (także https://mccartney.github.io/przydzial-brygad/)

Codziennie budowana strona: karta na linię autobusową lub tramwajową, a w niej brygady
pogrupowane po obsługującym je zakładzie (`R-1: 1, 5, 8, 10, 13, 14, 017 · R-2: 2, 3, 4, 6, 7, …`).
Bez linii lokalnych `L-*`, metra i SKM.

Na górze ramka ze zmianami przydziału (o nich niżej), a pod nią panel wyboru — wiersze **linie**, **dzień**, **zakład / przewoźnik**, **tabor**, **szukaj** —
z przełącznikiem **autobusy / tramwaje** (domyślnie autobusy, wybór zapamiętywany
w przeglądarce; link do zajezdni tramwajowej, np. `#Wola`, sam przełącza na tramwaje). Zajezdnie tramwajowe mają nazwy zamiast numerów
(`Wola`, `Praga`, `Mokotów`, `Żoliborz`, `Annopol`), bo numeracja R-1…R-5 Tramwajów
Warszawskich koliduje z numeracją zajezdni MZA. Przy tramwajach typ taboru to wprost
`fleet_type` z feedu (`120N`, `DUO`, `2w` = dwa wagony).

Nad kartami wybór dnia, domyślnie dziś. Obejmuje dni od dziś do najnowszej edycji rozkładu
w feedzie (ok. tygodnia) — dalsze daty feed tylko powtarza z poprzednich tygodni, więc ich
nie pokazujemy. Kolejne dni z identycznym przydziałem w całej sieci są złączone w jeden
przycisk, np. `wt–czw 3–5 listopada`; święto w dzień roboczy jest oznaczone
(`śr 11 listopada rozkład świąteczny`).

Zmiany przydziału mają osobną stronę `zmiany.html`: listę zapowiedzi, najnowsze na górze
(`Zmiany od 2026-12-07 DP`, `Zmiany od 2026-12-05 DŚ`, …), a każda swoją stronę
`zmiany/2026-12-07.html`, np. `116/01: R-1 → R-2` albo `116/M6: likwidacja`. Strona główna
pokazuje je na samej górze, w wyróżnionej ramce nad przełącznikami: zapowiedzi jeszcze przed
nami z liczbą zmienianych brygad i link do pełnej listy.

Zapowiedź to dzień, od którego coś się zmienia, osobno dla dni powszednich (DP: pon–pt) i
świątecznych (DŚ: sob, nd i święta) — bez dzielenia na pon–czw i pt ani na sob i nd:

- Każdy dzień porównujemy z tym samym dniem tygodnia na tym samym rozkładzie tydzień
  wcześniej (żeby brygada kursująca np. tylko w czwartki nie „znikała” co tydzień), a gdy
  tamten dzień był świętem — z kolejnym tygodniem wstecz (czw 31.12 z 17.12, bo 24.12 jedzie
  rozkładem świątecznym). Święto w dzień roboczy porównujemy z ostatnim dniem na tym samym
  rozkładzie.
- Zmianę datujemy od pierwszego dnia, od którego obowiązuje, przechodząc wstecz przez
  wszystkie dni jej grupy (DP albo DŚ), nie tylko przez ten sam rozkład — więc zmiana od
  poniedziałku nie wraca jako nowa w piątek, a sobotnia w niedzielę.
- Brygada kursująca tylko w niektóre dni (np. tylko w piątki) trafia do najbliższej zapowiedzi
  w swoim oknie z dopiskiem, np. `(od pt 11.12)` — chyba że w jej pierwszym dniu i tak jest
  zapowiedź, wtedy trafia do niej (nowe brygady rozkładu piątkowego w śr 23.12 są pod 23.12,
  nie pod zmianami od poniedziałku 21.12); zapowiedzi jest tak mało, jak się da, ale
  zmiana naprawdę od innego dnia (np. linia 135 od środy po zmianach od wtorku) dostaje własną.
- Zmiana cofnięta w ciągu dwóch tygodni jest pokazana raz, jako czasowa: `R-3 → R-4 (do wt 1.12)`,
  `zawieszenie do czw 31.12` zamiast likwidacji; jej powrót nie jest osobną zmianą.

Strona zapowiedzi ma dwie zakładki: **wg linii** (jak wyżej) i **wg zakładu / przewoźnika** —
blok na każdy zakład lub przewoźnika z tym, co przejmuje (`116/01: z R-1`) i co oddaje
(`… do R-2`, `likwidacja`); zmiana między dwoma zakładami pojawia się w obu blokach.
Brygada, której feed zmienia tylko zapis numeru z zerem na początku lub bez niego (`09` ↔ `9`,
ta sama linia, typ dnia i zakład), nie jest pokazywana jako likwidacja i nowa brygada, tylko
w osobnej liście **zmiany numeru brygady** w obu zakładkach, np. `111/09 → 9: R-4`, i nie
wlicza się do liczby zmienianych brygad. Gdy zmienia się też zakład, zostaje likwidacją
i nową brygadą. Brygada obsługiwana jednym pojazdem na kilku liniach (ten sam `block_id` w
feedzie) jest w liście zmian jedną pozycją, np. `411+502 / 721, 722`, a nie osobno dla każdej
linii — w kartach linii nadal widać ją przy każdej z nich.

Feed sięga tylko ok. tygodnia do przodu i zaczyna się od dnia, w którym go zbudowano, a ZTM
poprawia rozkład danego dnia aż do wieczora przed nim — więc dnia sprzed tygodnia, z którym
trzeba porównać, w feedzie już nie ma, kiedy ZTM kończy zmiany. Dlatego zmiany liczymy nie z
feedu, tylko z **migawek**: `stan/2026-12-07.json` to zakład każdej brygady w danym dniu (z
kodem rozkładu i brygadami wspólnymi dla kilku linii). Każdy przebieg nadpisuje migawki dni
z feedu, od dziś w przód (tylko gdy coś się w nich zmieniło), więc po danym dniu zostaje w
niej to, co ZTM opublikował dla niego ostatnio. Migawki starsze niż 7 tygodni są usuwane
(zostają w historii gita).

Każda zapowiedź ma plik `zmiany/2026-12-07.json`. CI po każdym przebiegu commituje `zmiany/`
i `stan/` do `main`. Zapowiedź z ostatnich dwóch tygodni lub późniejsza jest liczona od nowa
przy każdym przebiegu — zmiana opublikowana przez ZTM późno trafia pod właściwy dzień, tylko
później — a jeśli pod jej datą nic już nie zostaje, plik znika. Zapowiedź, której lista się
zmieniła od pierwszej publikacji, ma dopisek **zaktualizowano** (na stronie, w liście i w ramce).
Starsze zapowiedzi zostają bez zmian.

Zakład bierzemy wprost z pola `depot_id` w `trips.txt` — obejmuje ono zarówno zajezdnie
MZA, jak i przewoźników kontraktowych (Mobilis, PKS Grodzisk, Relobus, KMŁ) oraz zajezdnie
Tramwajów Warszawskich.

Pozycje legendy są klikalne: wybór zakładu lub przewoźnika zostawia tylko jego brygady
(karty; da się go podlinkować, np. `#Relobus`). Mobilis i Relobus mają po
kilka kodów `depot_id`, po jednym na umowę (`Mob12`, `Mob88`, `Relobus29/38/49/58`); po
wybraniu przewoźnika jego brygady w kartach są rozpisane na te kody, np. `Relobus 38` /
`Relobus 58`. Strony zmian są na poziomie przewoźnika.

`python3 build.py` buduje całą stronę w `public/` (`index.html`, `zmiany.html`,
`zmiany/*.html`; podgląd: `python3 -m http.server -d public`), zapisuje `stan/*.json`, `zmiany/*.json` oraz
`brygady.json` — maszynowy zrzut, jednocześnie awaryjne źródło, gdyby świeży feed okazał
się zepsuty. Bez zależności, sama biblioteka standardowa.

## Źródła danych i licencje

- [Zarząd Transportu Miejskiego w Warszawie](https://ztm.waw.pl)
- [GTFS: mccartney/WarsawGTFS](https://github.com/mccartney/WarsawGTFS) — `https://436.pl/gtfs/warsaw.zip`
