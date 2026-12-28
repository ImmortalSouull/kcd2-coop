<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance%20II-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · **Deutsch** · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance 2** — Koop für **Kingdom Come: Deliverance II**: erkundet Böhmen gemeinsam, bis zu 4 Spieler. **Die Hauptgeschichte wird noch nicht geteilt:** jeder spielt sie in seinem eigenen Spiel.

> **Beta (v0.1.28) — mit Fehlern ist zu rechnen.** Erkundet Böhmen gemeinsam: bis zu 4 Spieler sehen einander gehen,
> laufen, schleichen, reiten, kämpfen (Angriffe und Blocks werden übertragen) und ihre eigene Kleidung tragen. NPCs und
> Tiere in eurer Nähe sind gemeinsam, Beute aus Truhen und Leichen kann geteilt werden, Erfahrung wird mit Freunden in
> der Nähe geteilt, Schlafen/Warten und Schnellreise funktionieren als Gruppe, Markierungen und der Kompass zeigen, wo
> eure Freunde sind. Die Nebenquests des Hosts können auch in deinem Spiel weiterlaufen (neu, aus, bis du es in F7
> einschaltest); Hauptgeschichte und Spielstände werden noch nicht geteilt. Meldungen aus der Beta helfen sehr: drückt
> F7 oder schreibt auf der Nexus-Seite.

## Was schon funktioniert
- Bis zu 4 Spieler. Beitritt per Steam-Einladung oder kurzem Lobby-Code, auch mitten im Spiel.
- Eine Welt um euch herum: NPCs, Tiere, Gegner und Beute teilt ihr mit den Freunden in eurer Nähe.
- Die Nebenquests des Hosts können auch in deinem Spiel weiterlaufen (aus, bis du es in F7 einschaltest).
- Dialogentscheidungen per Abstimmung mit den Freunden, die in der Nähe stehen.
- Verlässt der Host das Spiel, übernimmt ein anderer Spieler.
- Realistisches HUD: keine Lebensbalken über Freunden, Namen nur aus der Nähe.
- Deine Spielstände sind sicher: Im Spiel eines Freundes kannst du nicht speichern. Um zu behalten, was du dort getan hast, verlasse erst die Sitzung und speichere dann. Mit eingeschalteten Nebenquests des Hosts geht das nicht: Dann bleibt das Speichern gesperrt, bis du einen Spielstand lädst.

## Was noch fehlt, aber geplant ist
- Eine gemeinsame Hauptgeschichte. Bis dahin erledigt jeder die Hauptquests in seinem eigenen Spiel; was der Host tut, siehst du als kurze Nachricht.
- Gemeinsame Zwischensequenzen mit „auf alle warten“-Timer.
- Ein eigener Charakter oder ein Begleiter aus der Geschichte statt einer Kopie von Henry.
- Eine Liste öffentlicher Spiele zum Auswählen.
- Ein eigener Koop-Speicherplatz.
- Eine Prüfung von Gegenständen und Geld, die aus dem Nichts auftauchen.

## Installation
1. Ladet das neueste Release herunter und entpackt es an einen beliebigen Ort.
2. Startet `install.bat` (es findet das Spiel über Steam).
3. Startet das Spiel wie gewohnt über Steam.

Deinstallation: `uninstall.bat`. Eure Spielstände bleiben unberührt.

## So wird gespielt (vorerst)
Öffnet die Konsole mit `~`:
- `coop_host` erstellt eine Sitzung nur für Freunde (`coop_host public` für die öffentliche Liste), `coop_invite` öffnet den Steam-Einladungsdialog.
- `coop_join CODE` tritt mit dem Code bei, den der Host sieht.
- `coop_status` · `coop_leave`.

Koop-Menü: **F7** (hosten, einladen, mit Code beitreten, verlassen, Sprachchat). Menü und Meldungen folgen der Sprache des Spiels.
Markierung: die **mittlere Maustaste** markiert für alle, worauf ihr schaut. Weit entfernte Partner erscheinen unter dem Kompass.
Schlafen / Warten (**T** oder ein Bett): die Zeit springt erst, wenn alle bestätigen; wer zuletzt bestätigt, startet es für alle.
Schnellreise: Partner, die neben euch standen, können innerhalb von 30 s **F8** drücken, um zu folgen.
Würfel: stellt euch neben einen Partner, **F7** → „Würfeln mit ...“ (Regeln des Spiels, Einsatz optional).
Rennen: stellt euch neben einen Partner, **F7** → „Rennen mit ...“ (zu Fuß oder zu Pferd, zu einem nahen Dorf oder einem gemerkten Ort, Einsatz optional; das Ziel steht unter dem Kompass).
Mit Freunden reden: geht zu einem Partner und drückt **E** beim „Reden“-Hinweis des Spiels: direkt aus dem Gespräch Geld oder Gegenstände geben, würfeln oder ein Rennen starten. Tauschen: "Tausch mit ..." (aus dem Gespräch oder in **F7**): Beide bieten Gegenstände und Geld an, beide stimmen zu, dann wechselt alles den Besitzer.
Team-Perks: ein Zweig „Kameradschaft“, der nur durch gemeinsames Spielen wächst (Kämpfe mit einem Freund in der Nähe, Würfeln und Rennen, einem Partner aufhelfen, gemeinsame Zeit): 8 Stufen, je ein Perk, gewählt unter **F7** → „Kameradschaft“. Gemeinsame Schnellreise: eine Host-Regel in **F7** („Schnellreise: gemeinsam“, mit anderen Spielern per Abstimmung) nimmt alle im Umkreis von 30 m sofort mit.
Bogenschießen: an einem Schießstand (Zikmunds Lager, Bylany bei Kuttenberg, ...) stellt euch neben einen Partner, **F7** → „Bogenschießen mit ...“ (zu Fuß oder zu Pferd, 5 oder 10 Pfeile, Einsatz optional; Wertung wie beim Wettbewerb des Spiels: 5 für die Mitte, 2 für den inneren Ring, 1 für die Scheibe).
Gespräche: Die anderen sehen, mit wem du sprichst, und können gleichzeitig mit derselben Person reden, denn jeder hat seine eigene Geschichte. (Sind die Nebenquests des Hosts in deinem Spiel an, ist der NPC, mit dem der Host spricht, wieder frei, sobald der Host fertig ist.)
Antworten im Gespräch: Partner im Umkreis von 30 m stimmen über die Antwort ab (**F7**, wer spricht, kann auch **1-9** drücken); die meisten Stimmen gewinnen. Neben jeder Antwort steht, wer sie gewählt hat.
Bewusstlose NPCs: Ein NPC, der im Spiel eines Freundes bewusstlos geschlagen wurde, liegt auch bei dir bewusstlos und steht mit ihm wieder auf; schlägst du einen NPC neben einem Freund bewusstlos, geht er auch in dessen Spiel zu Boden.
Nebenquests des Hosts: Schalte in **F7** "Nebenquests des Hosts bei mir" ein, dann beginnen, laufen und enden die Nebenquests des Hosts auch in deinem Spiel, mit den Meldungen und dem Tagebuch des Spiels. Was du abgeschlossen hast, bleibt abgeschlossen. Deine Spielstände bleiben deine: Danach ist Speichern gesperrt, bis du einen Spielstand lädst. Ohne die Option und bei der Hauptgeschichte siehst du kurze Meldungen, was der Host tut. Bringt eine Quest Geld, findet der Host in **F7** "Anteil für ..." und kann jedem Freund, der neben ihm steht, einen gleichen Teil geben.
Kämpfe: Treffer eines Freundes gegen einen Gegner zählen im Spiel aller, ein von einem Spieler getöteter Gegner fällt auf jedem Bildschirm an derselben Stelle tot um, und eine Leiche trägt für alle dieselbe Beute. Niedergeschlagen: Du bist 60 s außer Gefecht, Treffer verletzen dich nicht mehr, und ein Freund neben dir hilft dir auf (danach 5 s Schutz). Gegner greifen jetzt auch deine Freunde an: Im Kampf verteilen sie sich auf alle Spieler, die noch stehen, und ein Kampf im Spiel eines Spielers beginnt auch bei den anderen. Gegner kämpfen meist auf allen Bildschirmen gegen denselben Spieler und stehen deshalb bei allen ungefähr an derselben Stelle; ein Gegner aus einem Lager kann sich noch auf einem Bildschirm beruhigen, während er auf einem anderen kämpft. Noch nicht geteilt: die einzelnen Hiebe, jedes Spiel zeigt seine eigenen.

Chat: **Y** drücken, tippen, **Enter** sendet, **Esc** bricht ab.

## Absturzberichte
Stürzt die Mod ab oder tritt ein Fehler auf, sendet sie einen Bericht (Stacktrace, Spiel- und Mod-Version, keine persönlichen
Daten), damit er behoben werden kann. Zum Abschalten tragt dies in `Bin\Win64MasterMasterSteamPGO\co_deliverance.ini` ein:
```
[telemetry]
send_reports=0
```

## Voraussetzungen
Kingdom Come: Deliverance II auf Steam (Spielversion 1.5.6). Alle brauchen dieselbe Mod-Version.
Ältere Spielversionen (z. B. 1.5.0) werden nicht unterstützt: aktualisiere das Spiel. Antwortet `coop_host`, dass die Mod nicht aktiv ist, fehlt `dinput8.dll` oder die Spielversion passt nicht: siehe `Bin\Win64MasterMasterSteamPGO\co_deliverance.log`.

## Lizenz
© 2026 ImmortalSouull. Alle Rechte vorbehalten — diese Mod ist **nicht Open Source**. Sie wird nur hier auf GitHub und auf [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance2/mods/4073) veröffentlicht. Ihr dürft sie spielen, in Videos und Streams zeigen (nennt die Mod, ihren Autor ImmortalSouull und die Seite, von der ihr sie habt, mit Link) und zu Nexus-Collections hinzufügen. Erneutes Hochladen, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes nur mit meiner Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE); Teile Dritter: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
