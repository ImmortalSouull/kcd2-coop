<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance%20II-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · **Polski** · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance 2** — kooperacja w **Kingdom Come: Deliverance II**: zwiedzajcie Czechy razem, do 4 graczy. **Główny wątek nie jest jeszcze wspólny:** każdy przechodzi go w swojej grze.

> **Beta (v0.1.28) — możliwe błędy.** Zwiedzajcie Czechy razem: do 4 graczy widzi, jak inni chodzą, biegają, skradają
> się, jeżdżą konno, walczą (ciosy i bloki są powtarzane) i noszą własne ubrania. NPC i zwierzęta w pobliżu są wspólne,
> łup ze skrzyń i ciał może być wspólny, doświadczenie dzieli się z przyjaciółmi obok, sen/czekanie i szybka podróż
> działają grupowo, znaczniki i kompas pokazują, gdzie są przyjaciele. Zadania poboczne gospodarza mogą toczyć się też w
> twojej grze (nowość, wyłączone, dopóki nie włączysz w F7); główny wątek i zapisy nie są jeszcze wspólne. Zgłoszenia z
> bety bardzo pomagają: F7 albo komentarz na stronie Nexus.

## Co już działa
- Do 4 graczy. Dołączanie przez zaproszenie Steam lub krótki kod lobby, także w trakcie gry.
- Jeden świat wokół was: NPC, zwierzęta, wrogowie i łup są wspólne z przyjaciółmi obok.
- Zadania poboczne gospodarza mogą toczyć się też w twojej grze (wyłączone, dopóki nie włączysz w F7).
- Wybory w dialogach przez głosowanie z przyjaciółmi, którzy stoją obok.
- Gdy host wyjdzie, jego rolę przejmuje inny gracz.
- Realistyczny HUD: bez pasków zdrowia nad przyjaciółmi, imiona widoczne tylko z bliska.
- Twoje zapisy są bezpieczne: w grze przyjaciela nie można zapisywać. Żeby zachować to, co tam zrobisz, najpierw wyjdź z sesji, potem zapisz grę. Z włączonymi zadaniami pobocznymi gospodarza to nie zadziała: zapis pozostaje zablokowany, dopóki nie wczytasz zapisu.

## Czego jeszcze nie ma, ale jest w planach
- Wspólny główny wątek. Na razie każdy robi zadania główne w swojej grze, a o tym, co robi gospodarz, dostajesz krótkie wiadomości.
- Wspólne przerywniki z odliczaniem na pozostałych graczy.
- Własna postać albo towarzysz z fabuły zamiast kopii Henryka.
- Lista publicznych gier do wyboru.
- Osobny slot zapisu kooperacji.
- Sprawdzanie przedmiotów i pieniędzy „znikąd”.

## Instalacja
1. Pobierz najnowsze wydanie i rozpakuj w dowolnym miejscu.
2. Uruchom `install.bat` (sam znajdzie grę przez Steam).
3. Uruchamiaj grę ze Steam jak zwykle.

Odinstalowanie: `uninstall.bat`. Zapisy nie są ruszane.

## Jak grać (na razie)
Otwórz konsolę klawiszem `~`:
- `coop_host` tworzy sesję dla znajomych (`coop_host public` na publiczną listę), `coop_invite` otwiera zaproszenia Steam.
- `coop_join KOD` dołącza z kodem, który widzi host.
- `coop_status` · `coop_leave`.

Menu co-op: **F7** (utwórz grę, zaproś, dołącz kodem, wyjdź, głos). Menu i powiadomienia są w języku gry.
Ping: **środkowy przycisk myszy** zaznacza dla wszystkich to, na co patrzysz. Dalecy towarzysze są widoczni pod kompasem.
Sen / czekanie (**T** lub łóżko): czas mija tylko, gdy potwierdzą wszyscy; ostatni potwierdzający uruchamia go dla wszystkich.
Szybka podróż: towarzysze stojący obok mogą w ciągu 30 s nacisnąć **F8**, aby podążyć za tobą.
Kości: stań obok towarzysza, **F7** → „Zagraj w kości: ...” (zasady z gry, stawka opcjonalna).
Wyścig: stań obok towarzysza, **F7** → „Wyścig: ...” (pieszo lub konno, do pobliskiej wsi albo zapamiętanego miejsca, stawka opcjonalna; metę widać pod kompasem).
Rozmowa z przyjacielem: podejdź do towarzysza i naciśnij **E** przy podpowiedzi gry „Porozmawiaj”: prosto z rozmowy możesz dać pieniądze lub przedmiot, zagrać w kości albo urządzić wyścig. Wymiana: "Wymiana: ..." (z rozmowy lub w **F7**): obaj wystawiacie rzeczy i pieniądze, obaj się zgadzacie i wszystko zmienia właściciela.
Perki drużynowe: gałąź „Braterstwo” rośnie tylko od wspólnej gry (walka obok przyjaciela, kości i wyścigi, podnoszenie towarzysza, wspólny czas): 8 poziomów, za każdy perk do wyboru w **F7** → „Braterstwo”. Wspólna szybka podróż: zasada hosta w **F7** („Szybka podróż: razem”, z innymi graczami głosowanie) zabiera od razu wszystkich w promieniu 30 m.
Łucznictwo: na strzelnicy (obóz Zikmunda, Bylany koło Kutnej Hory, ...) stań obok towarzysza, **F7** → „Łucznictwo: ...” (pieszo lub konno, 5 lub 10 strzał, stawka opcjonalna; punkty jak w zawodach z gry: 5 za środek, 2 za wewnętrzny pierścień, 1 za tarczę).
Rozmowy: inni widzą, z kim rozmawiasz, i mogą w tym samym czasie rozmawiać z tą samą osobą, bo każdy ma własną fabułę. (Jeśli masz włączone zadania poboczne hosta, NPC, z którym rozmawia host, będzie wolny, gdy host skończy.)
Odpowiedzi w rozmowach: towarzysze w promieniu 30 m głosują na odpowiedź (**F7**, rozmawiający może też nacisnąć **1-9**); wygrywa większość. Przy każdej odpowiedzi widać, kto ją wybrał.
Ogłuszeni NPC: NPC ogłuszony w grze przyjaciela leży nieprzytomny także u ciebie i wstaje razem z nim; NPC, którego ogłuszysz przy przyjacielu, pada też w jego grze.
Zadania poboczne gospodarza: włącz w **F7** "Zadania poboczne hosta u mnie", a zadania poboczne gospodarza zaczną się, potoczą i zakończą także w twojej grze, z komunikatami i dziennikiem gry. To, co już masz ukończone, zostaje ukończone. Twoje zapisy pozostają twoje: potem zapis jest zablokowany, dopóki nie wczytasz gry. Bez tej opcji, i przy głównym wątku, widzisz krótkie wiadomości o tym, co robi gospodarz. Gdy zadanie przyniesie zapłatę, gospodarz ma w **F7** "Część nagrody" i może dać każdemu przyjacielowi, który stoi obok, równą część.
Walki: ciosy przyjaciela w przeciwnika liczą się w grze u wszystkich, przeciwnik zabity przez jednego gracza pada martwy w tym samym miejscu na każdym ekranie, a łup z ciała jest dla wszystkich ten sam. Powalenie: jesteś powalony przez 60 s, ciosy już cię nie ranią, a przyjaciel obok może cię podnieść (potem 5 s ochrony). Przeciwnicy atakują teraz także przyjaciół: w walce rozdzielają się na wszystkich graczy, którzy stoją na nogach, a walka w grze jednego gracza zaczyna się też u pozostałych. Przeciwnicy zwykle walczą z tym samym graczem na wszystkich ekranach, więc stoją u wszystkich mniej więcej w tym samym miejscu; przeciwnik z obozu może jeszcze uspokoić się na jednym ekranie, gdy na drugim walczy. Jeszcze nie wspólne: pojedyncze ciosy, każda gra pokazuje je po swojemu.

Czat: naciśnij **Y**, wpisz wiadomość, **Enter** wysyła, **Esc** anuluje.

## Raporty błędów
Po awarii lub błędzie mod wysyła raport (stos wywołań, wersje gry i moda, bez danych osobowych),
żeby dało się go naprawić. Aby to wyłączyć, utwórz `Bin\Win64MasterMasterSteamPGO\co_deliverance.ini`:
```
[telemetry]
send_reports=0
```

## Wymagania
Kingdom Come: Deliverance II na Steam (wersja gry 1.5.6). Wszyscy gracze muszą mieć tę samą wersję moda.
Starsze wersje gry (np. 1.5.0) nie są obsługiwane: zaktualizuj grę. Jeśli `coop_host` odpowiada, że mod nie jest aktywny, brakuje `dinput8.dll` albo wersja gry nie pasuje: zajrzyj do `Bin\Win64MasterMasterSteamPGO\co_deliverance.log`.

## Licencja
© 2026 ImmortalSouull. Wszelkie prawa zastrzeżone — ten mod **nie jest open source**. Publikuję go tylko tutaj, na GitHubie, i na [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073). Możesz w niego grać, pokazywać go w filmach i na streamach (podając nazwę moda, autora ImmortalSouull i link do strony, z której go pobrano) oraz dodawać go do kolekcji Nexus. Ponowne wrzucanie, zmienione wersje, tłumaczenia i używanie kodu wymagają mojej zgody — Discord: **immortal_souul**. Pełne warunki: [LICENSE](LICENSE); komponenty innych autorów: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
