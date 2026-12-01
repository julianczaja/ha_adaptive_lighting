# Adaptive Lighting dla Home Assistant

Oświetlenie, które przez całą dobę podąża za słońcem: rano się rozjaśnia i ochładza barwę,
w dzień świeci jasno i neutralnie, a wieczorem stopniowo ciemnieje i robi się ciepłe.
Każdy pokój ma własny przełącznik, a ręczna zmiana jasności lub barwy wstrzymuje
automatykę w danym pokoju.

System działa na zwykłych automatyzacjach, skryptach i pomocnikach Home Assistant,
bez dodatkowych integracji. Jest dopasowany do żarówek IKEA TRÅDFRI w Zigbee2MQTT,
także tych podłączonych pod zwykłe (niesmart) wyłączniki ścienne.

**Konfigurator krzywych:** https://julianczaja.github.io/ha_adaptive_lighting/

## Jak to działa

### Zadane wartości

Dwa pomocniki typu template liczą, jaka jasność (%) i temperatura barwowa (K)
powinny być w danej chwili. Bazują na godzinach wschodu i zachodu z `sun.sun`.
Przejścia między nocą a dniem są płynne (funkcja smoothstep).

| Pomocnik | Wartość |
|---|---|
| `sensor.zadana_jasnosc_swiatla` | jasność w %, od `min_b` w nocy do `max_b` w dzień |
| `sensor.zadana_temperatura_swiatla` | barwa w K, od `min_t` w nocy do `max_t` w dzień |

Każdy pomocnik ma cztery własne parametry: wartość nocną, wartość dzienną, czas przejścia
rano (`dawn_dur`) i czas przejścia wieczorem (`dusk_dur`). Dwie godziny graniczne są wspólne:

| Parametr | Znaczenie |
|---|---|
| `dawn_latest` | rozjaśnianie zaczyna się o wschodzie, ale nie później niż o tej godzinie |
| `dusk_earliest` | ściemnianie zaczyna się o zachodzie, ale nie wcześniej niż o tej godzinie |

Przy `dusk_earliest = '20:00'` ściemnianie startuje zimą o 20:00, a latem o zachodzie.
Godzina `00:00` w `dusk_earliest` albo `23:59` w `dawn_latest` wyłącza daną granicę.

Parametry krzywych najwygodniej dobrać w konfiguratorze. Wygenerowany kod wkleja się
do pomocników bez zmian.

### Sterowanie

Sterowanie jest w dwóch automatyzacjach. **Sterowanie cykliczne** obsługuje częste,
okresowe przebiegi (ok. 560 na dobę), a **sterowanie** zdarzenia. Dzięki temu ślady
zdarzeń (zapalenia, pauzy, `device_announce`) nie giną wśród przebiegów okresowych.

| Automatyzacja | Zdarzenie | Co robi |
|---|---|---|
| sterowanie cykliczne | zmiana zadanych wartości, co 5 min, start HA (po 30 s) | skrypt **dopasuj wszystkie żarówki** ustawia zadane wartości świecącym żarówkom w pokojach w trybie `on`. Zgaszonym żarówkom na smart switchach zapisuje barwę i poziom włączenia (`on_level`), żeby zapaliły się od razu z właściwym światłem. Kontrola co 5 min robi ten zapis tylko co 30 min, bo między zmianami celu wartości się nie zmieniają |
| sterowanie | zapalenie żarówki (zmiana stanu albo `device_announce` z Z2M po podaniu zasilania) | skrypt **dopasuj zapaloną żarówkę** dopasowuje ją od razu (żarówkę na smart switchu po 0,5 s) i ponownie po 3 s. Po `device_announce` zapala ją tylko wtedy, gdy jest pod zwykłym wyłącznikiem (żarówka na smart switchu zgłasza się też wtedy, gdy jest zgaszona) |
| sterowanie | zmiana trybu pokoju | przy przełączeniu na `on` od razu dopasowuje światło. Przy przełączeniu na `off` przywraca żarówkom na smart switchach poziom włączenia „jak ostatnio” |
| sterowanie | zgaszenie wszystkich świateł w pokoju | zdejmuje pauzę: od razu, gdy gasi użytkownik (HA, wyłącznik), więc szybkie ponowne zapalenie wraca do adaptacji; po 3 s, gdy gasi automatyzacja lub scena (np. tryb kino przechodzi chwilowo przez „wszystko zgaszone”). W trybie pełnego światła pauza zostaje |
| sterowanie | próg: 3 h przed początkiem ściemniania | świecącym żarówkom pod zwykłymi wyłącznikami (poza pokojami z adaptacją `off`) ustawia start 3000 K / 60% |
| sterowanie | 30 min po początku ściemniania | to samo, ale start z minimum krzywej |
| sterowanie | przełącznik pełnego światła | patrz niżej |

Polecenia są wysyłane tylko wtedy, gdy żarówka odbiega od celu: o co najmniej 30 K albo 3/255 jasności.

### Tryb pokoju

Każdy pokój ma pomocnik `input_select.oswietlenie_adaptacyjne_<pokój>` z opcjami:

| Stan | Znaczenie |
|---|---|
| `on` | adaptacja aktywna |
| `off` | adaptacja wyłączona – pokój jest ignorowany |
| `paused` | wstrzymana po ręcznej zmianie światła |

Automatyzacja **wykrywanie ręcznych zmian** obserwuje wywołania `light.turn_on`
(z panelu, aplikacji, asystenta głosowego, scen i innych automatyzacji). Jeśli jasność
lub barwa różni się od zadanej, wstrzymuje pokoje, których żarówki były celem.
Pauzę zdejmuje zgaszenie wszystkich świateł w pokoju albo użycie fizycznego wyłącznika.

### Żarówki pod zwykłymi wyłącznikami

Żarówka zasilana przez zwykły wyłącznik nie odbiera poleceń, dopóki jest bez prądu, więc po
włączeniu startuje z zapisanymi w niej ustawieniami startowymi. Są one ustawione na „jak ostatnio”
(`previous`). Gdy żarówka świeci, automatyka stale trzyma ją przy zadanych wartościach, dlatego
po ponownym włączeniu od razu świeci tak, jak zadano w chwili jej zgaszenia. Skrypt
**dopasuj zapaloną żarówkę** koryguje tylko różnicę, która narosła od tamtej pory.

Zwykle ta różnica jest niewielka. Duża zdarza się wtedy, gdy żarówka była długo zgaszona,
a krzywa w tym czasie mocno się zmieniła, np. ostatnio świeciła po południu, a zapalasz ją w nocy.
Wtedy przez 1–2 s świeciłaby jasno i neutralnie, zanim przyjdzie korekta.

Dlatego „jak ostatnio” obowiązuje tylko do progu: 3 h przed początkiem ściemniania, czyli
przed zachodem słońca, ale nie wcześniej niż 20:00 (`dusk_earliest`). Zimą próg wypada o 17:00,
latem później. Żarówka zapalona od progu dostaje stopień pośredni (3000 K, 60%), a zapalona
od 30 min po początku ściemniania minimum krzywej (2200 K, 20%). Świecącym w tych chwilach
sterowanie przestawia start od razu. Przed 20:00 żarówka zaczyna więc nieco ciemniej i w ciągu
1–2 s rozjaśnia się do zadanej wartości. Zostaje przypadek z błyskiem: żarówka zgaszona
przed progiem, a włączona dopiero w nocy (najwyżej 60%, jeśli zgaszono ją po progu).

Żarówkom pod zwykłymi wyłącznikami skrypt wysyła barwę i jasność od razu po zgłoszeniu się
(bez czekania 0,5 s i z przejściem 0), więc korekta trwa ok. 0,3 s. Zostaje 1–2 s, zanim
żarówka dołączy do sieci po podaniu prądu.

Kolejność poleceń zależy od kierunku (od 2026-12-01, oba skrypty dopasowania): przy rozjaśnianiu
najpierw barwa, potem jasność; przy ściemnianiu najpierw jasność, a barwa dopiero po końcu przejścia
(+150 ms), bo żarówki IKEA źle znoszą drugie polecenie w trakcie przejścia. Zmiana barwy przy
niskiej jasności jest mniej widoczna, więc np. wyłączenie pełnego światła wieczorem najpierw
przygasza, a potem ociepla. Sterowanie cykliczne wysyła małe kroki i kolejności nie zmienia.

Do 2026-11-24 progiem było stałe 12:00. Wtedy żarówki przez całe popołudnie startowały
ciemno, choć krzywa dawała 100%. Według historii z 14 dni (447 zapaleń) próg 12:00 dawał
215 ciemnych startów i 0 błysków, a próg 3 h przed ściemnianiem 94 i 1. Stopień pośredni
dodano tego samego dnia: na historii 10,5 dnia (350 zapaleń) mocnych ciemnych startów
(różnica co najmniej 60 punktów) było 97, a z nim 29, kosztem łagodnych (69 zamiast 18)
i jednego błysku więcej. Pozostałe ok. 29 to głównie zgaszenie w nocy i zapalenie rano;
tego żaden zapis startu nie usunie, pomógłby tylko przekaźnik za wyłącznikiem.

Pokój z adaptacją wyłączoną (`off`) zawsze dostaje start „jak ostatnio”, także po progu,
bo nic nie podniosłoby jasności z minimum. Wyłączenie adaptacji w pokoju od razu ustawia
ten start świecącym żarówkom pod zwykłymi wyłącznikami, a gałąź progu je pomija.

Takie żarówki są oznaczone na liście `bulbs` jako `dumb: true`. Minimum w ustawieniach
startowych (`454` mired, poziom `51`) jest wpisane w skrypt i w sterowanie: po zmianie
`min_t` lub `min_b` popraw je ręcznie.

Żarówki na stałym zasilaniu (`dumb: false`) są sterowane przez SONOFF ZBMINIR2 z bindingiem
Zigbee, więc słuchają poleceń także wtedy, gdy są zgaszone.

### Pełne światło

Przełącznik `input_boolean.oswietlenie_pelne_swiatlo` („Pełne światło”) ustawia zapalone
żarówki na 100% i 4000 K (najzimniejsza biel żarówek IKEA). Zgaszonych nie zapala, ale żarówka
zapalona, gdy przełącznik jest włączony, też od razu dostaje pełne światło. Przy włączeniu
automatyka robi migawkę trybów pokoi i każdej zapalonej żarówki (`scene.create`) i wstrzymuje
pokoje w trybie `on`, żeby adaptacja nie przywróciła krzywej.

Wyłączenie przełącznika przywraca tryby pokoi. Pokoje wracające do `on` same dopasowują się
do aktualnej krzywej, a w pokojach wstrzymanych i wyłączonych zapalone żarówki wracają do stanu
z migawki. Migawki są tylko w pamięci, więc po restarcie HA wyłączenie przełącznika tylko
zdejmuje pauzy.

### Obecna instalacja

| Pokój | Żarówki | Zasilanie |
|---|---|---|
| sypialnia | `light.sypialnia` | smart switch |
| salon | `light.salon_srodek_okno`, `light.salon_srodek_wejscie` | smart switch |
| salon | `light.salon_kanapa_stol`, `light.salon_kanapa_srodek`, `light.salon_kanapa_sciana` | zwykły wyłącznik |
| łazienka | `light.lazienka` | zwykły wyłącznik |
| korytarz | `light.korytarz` | zwykły wyłącznik |
| mały pokój | `light.maly_pokoj` | zwykły wyłącznik |
| kuchnia | `light.kuchnia_wejscie` | zwykły wyłącznik |

## Pliki

| Plik | Element w Home Assistant |
|---|---|
| `automatyzacja_adaptive_lighting_wielopokojowa.yaml` | automatyzacja „Oświetlenie adaptacyjne: sterowanie” |
| `automatyzacja_adaptive_lighting_cykliczne.yaml` | automatyzacja „Oświetlenie adaptacyjne: sterowanie cykliczne” |
| `automatyzacja_adaptive_lighting_wykrywanie_recznych_zmian.yaml` | automatyzacja „Oświetlenie adaptacyjne: wykrywanie ręcznych zmian” |
| `skrypt_adaptive_lighting_dopasuj_wszystkie.yaml` | `script.oswietlenie_adaptacyjne_dopasuj_wszystkie` |
| `skrypt_adaptive_lighting_dopasuj_zapalona.yaml` | `script.oswietlenie_adaptacyjne_dopasuj_zapalona` |
| `sensor_zadana_jasnosc.jinja` | szablon pomocnika `sensor.zadana_jasnosc_swiatla` |
| `sensor_zadana_temperatura.jinja` | szablon pomocnika `sensor.zadana_temperatura_swiatla` |
| `index.html`, `konfigurator.js`, `konfigurator.css` | konfigurator krzywych (GitHub Pages) |
| `sync_ha.py` | synchronizacja plików repo z HA |
| `docs/adr/` | decyzje architektoniczne (ADR): dlaczego system jest zbudowany tak, a nie inaczej |

Źródłem prawdy jest konfiguracja w Home Assistant, a pliki w repo są jej eksportem.
Skrypt `sync_ha.py` porównuje je z HA i przenosi zmiany w obie strony:

```sh
python3 sync_ha.py                 # porównanie repo z HA, nic nie zmienia
python3 sync_ha.py pull            # zapis stanu z HA do plików, potem git diff i commit
python3 sync_ha.py push jasnosc    # wysłanie pliku do HA, po potwierdzeniu
```

Elementy to `sterowanie`, `cykliczne`, `wykrywanie`, `dopasuj_wszystkie`, `dopasuj_zapalona`,
`jasnosc` i `temperatura`. Bez nazw polecenie dotyczy wszystkich. Porównanie sprawdza też,
czy listy `bulbs` w trzech automatyzacjach są zgodne. Pomocnika `input_boolean`
pełnego światła skrypt nie synchronizuje. Nagłówki z komentarzami w plikach YAML
zostają przy `pull` bez zmian.

Skrypt potrzebuje PyYAML i tokenu dostępu. Token czyta ze zmiennej `HA_TOKEN`
albo z pliku `~/.config/ha/token`. Adres HA można zmienić zmienną `HA_URL`.

## Instalacja

Wymagania: Home Assistant 2024.10 lub nowszy (składnia `triggers:` / `actions:`)
i Zigbee2MQTT z bazowym tematem `zigbee2mqtt`. Skrypty wysyłają ustawienia startowe
bezpośrednio na `zigbee2mqtt/<friendly_name>/set`. Atrybuty `color_temp_startup`
i `level_config` są obsługiwane przez żarówki IKEA TRÅDFRI.

1. **Pomocniki zadanych wartości.** *Ustawienia → Urządzenia i usługi → Pomocnicy →
   Utwórz pomocnika → Szablon → Czujnik*. Utwórz „Zadana jasność światła” (jednostka `%`)
   i „Zadana temperatura światła” (jednostka `K`) z kodem z plików `.jinja`
   albo z konfiguratora.
2. **Przełączniki pokoi.** Dla każdego pokoju utwórz pomocnik typu `input_select`
   o identyfikatorze `oswietlenie_adaptacyjne_<pokój>` z opcjami `on`, `off`, `paused`.
3. **Skrypty.** Utwórz dwa skrypty w edytorze YAML z plików `skrypt_*.yaml`.
   Identyfikatory muszą brzmieć `oswietlenie_adaptacyjne_dopasuj_wszystkie`
   i `oswietlenie_adaptacyjne_dopasuj_zapalona`.
4. **Pełne światło.** Utwórz pomocnika *Przełącznik* (`input_boolean`) o identyfikatorze
   `oswietlenie_pelne_swiatlo`.
5. **Automatyzacje.** Utwórz trzy automatyzacje w edytorze YAML z plików `automatyzacja_*.yaml`
   i uzupełnij listę `bulbs` swoimi żarówkami.

## Dodawanie żarówki lub pokoju

Lista żarówek `bulbs` występuje w trzech automatyzacjach i musi być w nich taka sama:

```yaml
- entity: light.salon_kanapa_stol                  # encja światła
  switch: input_select.oswietlenie_adaptacyjne_salon  # przełącznik pokoju
  z2m: salon_kanapa_stol                           # friendly_name w Zigbee2MQTT
  dumb: true                                       # pod zwykłym wyłącznikiem
```

1. Dopisz żarówkę do `bulbs` w sterowaniu, sterowaniu cyklicznym i wykrywaniu ręcznych zmian.
   W automatyzacji „wykrywanie ręcznych zmian” wystarczą pola `entity` i `switch`.
2. W automatyzacji „sterowanie” dopisz encję światła do triggerów `fresh` i `off`.
3. Nowy pokój: utwórz jego `input_select` i dopisz go do triggera `mode`.

Po zmianie `friendly_name` urządzenia w Zigbee2MQTT zaktualizuj pole `z2m`.

## Konfigurator

Konfigurator to statyczna strona do strojenia krzywych jasności i barwy:

- podgląd przebiegu doby z symulacją koloru i jasności światła oraz dwoma wykresami,
- godziny wschodu i zachodu liczone dla podanej lokalizacji i wybranego dnia
  (algorytm NOAA, tak jak w HA), więc łatwo sprawdzić zimę i lato,
- godziny graniczne `dawn_latest` i `dusk_earliest`,
- godziny poszczególnych faz i aktualne wartości,
- gotowe szablony Jinja do skopiowania.

Krzywe w podglądzie są liczone dokładnie tym samym wzorem co szablony, więc wykres pokazuje
to samo, co potem zwracają pomocniki w Home Assistant. Strona działa pod adresem
https://julianczaja.github.io/ha_adaptive_lighting/ albo lokalnie po otwarciu `index.html`.
