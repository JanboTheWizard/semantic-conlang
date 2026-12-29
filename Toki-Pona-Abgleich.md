# Toki-Pona-Abgleich

Arbeitsbeginn und Verfahrensstand: 29.12.2026. Ziel: jede Bedeutung und grammatische Funktion des gewählten Toki-Pona-Wortschatzes vorhandenen Einträgen oder Ausdrucksmöglichkeiten der eigenen Sprache zuordnen und fehlende Bedeutungen feststellen.

## Grundlage

- Remote-Quelle: [sona Linku](https://github.com/lipu-linku/sona/tree/719d83012b3c09928e77d1265052658f440b0810), Commit `719d83012b3c09928e77d1265052658f440b0810`. Vergleich anhand der englischen `translations.definition` in `data/words/*.toml`.
- Auswahl: `book = "pu"` oder `usage_category = "core"` oder `usage_category = "common"` in diesem Commit. Das sind 131 Einträge einschließlich der Aussprachevariante **ali**. Die Auswahl bleibt für den Durchgang fest; spätere Linku-Änderungen werden nicht automatisch übernommen.
- Lokale Grundlage: `Lexikon.md` und für grammatische Funktionen `Regeln.md`, Quellenstand Git-Commit `ea2e1f719357d632eab2bcf28b497e883056649a`. Die Zeilenverweise beziehen sich auf diesen Stand.
- Bei einer konkreten Unklarheit ergänzend [Lipamankas Semantic Dictionary](https://lipamanka.gay/essays/dictionary) heranziehen und Quelle samt Abrufdatum an der betreffenden Entscheidung nennen. Bislang nicht als Grundlage der Einordnungen verwendet.

Die Wörterbuchdaten bleiben remote. Lokal wird diese Markdown-Übersicht mit Zuordnungen, Belegen und offenen Bedeutungen geführt. Linku-Daten: [CC BY-SA 4.0](https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/LICENSE).

## Prüfungseinheit und Ergebnisse

Geprüft wird die **einzelne Bedeutung oder grammatische Funktion**, nicht ein Wort pauschal. Hat ein Wort die Bedeutungen x1, x2 und x3, werden sie getrennt zugeordnet. Decken vorhandene Einträge x1 und x2, aber nicht x3, stehen x1 und x2 unter **Abgedeckt** und x3 nach vollständiger Prüfung unter **Offen**. Kein Sammelstatus für teilweise abgedeckte Wörter.

| Ergebnis | Voraussetzung |
|---|---|
| **Abgedeckt** | Die betreffende Bedeutung hat eine nachgewiesene Entsprechung in einer vorhandenen Definition oder einer nachvollziehbaren Verbindung vorhandener Bedeutungen. Konkrete Stellen und die Zuordnung sind angegeben; eine bloß mögliche Verbindung wird nicht als fertige Deckung gewertet. |
| **Offen** | Das gesamte Lexikon wurde inhaltlich durchgesehen, einschließlich abweichender Formulierungen, Quellenstände und möglicher Verbindungen vorhandener Bedeutungen. Für die betreffende Bedeutung wurde keine ausreichende Entsprechung gefunden. |
| **Unklar** | Die Untersuchung einschließlich vollständiger Lexikonsichtung ist durchgeführt. Eine konkret benannte mehrdeutige oder widersprüchliche Definition verhindert die Entscheidung. Ausstehende Sucharbeit rechtfertigt diesen Status nicht. |

**Ungeprüft** ist kein Ergebnis. Es bezeichnet noch nicht nach diesem Verfahren abgeschlossene Untersuchungen. Wird ein Wort begonnen, werden seine sämtlichen ausgewählten Bedeutungen ausreichend untersucht und abschließend eingeordnet. Wörter dürfen nur aus einem konkret benannten guten Grund ungeprüft bleiben.

Status und Quellenstand der eigenen Lexikoneinträge bleiben sichtbar: Bestand, Kandidat, historische Fassung oder spätere Autorentscheidung. Eine gefundene historische Formulierung ist nicht automatisch eine geltende Definition. Eine Oberkategorie allein deckt noch keine ausdrücklich benötigte Unterkategorie. Für eine Zuordnung dürfen keine zusätzlichen Bedeutungen stillschweigend erfunden werden.

## Vorgehen für den vollständigen Abgleich

1. Die ausgewählte Linku-Definition in unterscheidbare Bedeutungen und Funktionen aufteilen. Synonyme und bloße Beispiele derselben Bedeutung nicht künstlich zu unabhängigen Anforderungen machen.
2. Im Lexikon per Volltextsuche nach passenden Wörtern, Synonymen, verwandten Begriffen und allgemeineren Bedeutungskernen suchen. Gefundene Stellen samt Definitionsgrenzen und Quellenstatus im Zusammenhang lesen.
3. Das gesamte Lexikon einmal inhaltlich gegen die gesamte Liste der gesuchten Bedeutungen durchsehen. Dabei auch Bedeutungen in Tabellen, Transkripten und unter unerwarteten Überschriften berücksichtigen. Diese gemeinsame Sichtung vermeidet 131 getrennte vollständige Lektüren.
4. Verbleibende Fälle gezielt nachprüfen. Bei Verbindungen vorhandener Einträge angeben, wie sie die gesuchte Bedeutung tatsächlich wiedergeben. Bei grammatischen Funktionen die entsprechenden Regeln heranziehen.
5. Jede Bedeutung mit Beleg und Begründung als Abgedeckt, Offen oder Unklar dokumentieren. Offene Bedeutungen und abgeschlossene positive Zuordnungen desselben Wortes getrennt führen. Erst danach die festgestellten Lücken sukzessive bearbeiten.

Eine erfolglose Stichwort- oder Synonymsuche ersetzt keine vollständige inhaltliche Lexikonsichtung. Kein separates Minilexikon anlegen; die Vergleichstabelle hält die gefundenen Zuordnungen bereits wiederverwendbar fest.

Für jede Zuordnung prüfen, ob sie die gesuchte Unterscheidung erhält: Tier allein bezeichnet noch kein Reptil, Nichtwachheit noch keinen Schlaf. Ein Gegenbeispiel widerlegt eine zu weite Gleichsetzung. Positive Ergebnisse brauchen eine konkrete Definition oder eine ausgearbeitete Verbindung vorhandener Bedeutungen; eine Liste möglicher Bausteine genügt nicht. Toki Ponas Bündelung mehrerer Bedeutungen in einem Wort muss nicht übernommen werden. Fehlende Bedeutungen begründen nicht automatisch neue Primitive.

Quellenstand, Auswahl und Bedeutungsanforderungen bleiben während des Durchgangs fest. Zusätzliche Speziallesarten werden nicht stillschweigend eingeführt. Abschlusskriterium: Für jedes begonnene Wort sind alle ausgewählten Bedeutungen mit Beleg oder konkreter Restfrage eingeordnet. Die meiste Nachprüfung gilt den negativen Befunden.

Für die Ausführung zunächst Medium verwenden; High nur gezielt für konkret schwierige Bedeutungsentscheidungen erwägen. Ein Mehrwert von High gegenüber Medium wurde an dieser Aufgabe bislang nicht gemessen.

## Erster Durchgang: 30 Einträge

Beauftragt am 29.12.2026: die ersten 30 Einträge der festgelegten alphabetischen Liste, von **a** bis **kin**, einschließlich **ali** als Aussprachevariante. Für diese Einträge sämtliche Bedeutungen und Funktionen abschließend untersuchen. Die übrigen Einträge sind nicht Gegenstand dieses Durchgangs. Das gesamte Lexikon wird als Vergleichsbestand gelesen; bei grammatischen Funktionen zusätzlich Regeln.

## Stand

Das Inventar von 131 Einträgen ist vollständig erfasst. Eine vollständige inhaltliche Lexikonsichtung hat bisher nicht stattgefunden; deshalb liegen noch keine nach dem vereinbarten Verfahren festgestellten offenen oder unklaren Bedeutungen vor.

Die vier bisherigen positiven Wortzuordnungen sind unten nach Bedeutung aufgeführt. Die bisherigen übrigen Einordnungen werden als Suchnotizen für 127 ungeprüfte Wörter weitergeführt. Die alten Gesamtzahlen und die wortweisen Statuswerte entfallen, weil sie abgeschlossene Bedeutungsprüfungen und noch ausstehende Untersuchung vermischten. Die Aktualisierung des Verfahrens ist kein neuer vollständiger Abgleich.

## Abgedeckte Bedeutungen

| Toki Pona | Bedeutung | Ergebnis | Entsprechung und Beleg |
|---|---|---|---|
| [linja][tp-linja] | Längliches flexibles Gebilde einschließlich Faden, Seil und Haar; Linie/Strang | Abgedeckt | [Faden / Strang](Lexikon.md:9963) mit Linienregister und flexibler Körperdefinition; [Haar / Faser](Lexikon.md:8244). Kandidaten/Erweiterungen im Arbeitsbestand. |
| [monsi][tp-monsi] | Hinterer Körperteil | Abgedeckt | [Hinteres](Lexikon.md:6254) nennt den hinteren Teil ausdrücklich; Kandidat. |
| [monsi][tp-monsi] | Region hinter einem Bezugsobjekt | Abgedeckt | [Hinteres](Lexikon.md:6256) nennt die Region ausdrücklich; räumliches Beispiel in Z. 6261. Kandidat. |
| [palisa][tp-palisa] | Langer fester/starrer Gegenstand, etwa Stange oder Stock | Abgedeckt | [Stab / Stange](Lexikon.md:9957): langer, relativ schmaler und überwiegend formstabiler Körper. Ergänzende Beispiele [Ast](Lexikon.md:166) und [Wirbelsäule](Lexikon.md:8308); Kandidaten/Erweiterungen. |
| [telo][tp-telo] | Flüssigkeit, Wasser als typisches Beispiel | Abgedeckt | [Flüssigkeit](Lexikon.md:3228): allgemeiner Flüssigkeitskern; Wasser ausdrücklich bestätigte Speziallesart, keine Beschränkung der allgemeinen Bedeutung auf Wasser. |

## Ungeprüfte Wörter – vorhandene Suchnotizen

Diese Liste ist der Arbeitsvorrat für den kommenden vollständigen Abgleich. Die früheren Vorarbeiten wurden nicht nach dem jetzt vereinbarten Verfahren abgeschlossen. Sie liefern Suchstellen, aber keine Ergebnisse für einzelne Bedeutungen. In dieser Verfahrensaktualisierung wird kein neuer Wortvergleich begonnen. Beim Abarbeiten eines Wortes werden die Ergebnisse nach Bedeutungen getrennt dokumentiert und die erledigte Suchnotiz entfernt.

| Toki Pona | Mögliche Stellen im Lexikon / in Regeln | Suchnotiz |
|---|---|---|
| [a][tp-a] | [Ausdruck; Ruf / Appell](Lexikon.md:1700) | Emotionale Interjektion und Verstärkung vergleichen. |
| [akesi][tp-akesi] | [Reptil; Amphibium](Lexikon.md:7834), beide Kandidaten | Breitere kriechende bzw. schuppige Lebensform gegen biologische Gruppengrenzen prüfen. |
| [ala][tp-ala] | [Nichts](Lexikon.md:4237); [Negation](Regeln.md:438) | Negation und Nichts vorhanden; Null und Ja-Nein-Frage noch prüfen. |
| [alasa][tp-alasa] | [Autorenkorrektur zu Suche](Lexikon.md:1009); [Absicht](Lexikon.md:5252); [Bemühung](Lexikon.md:1328) | Suche als Prozess zum Wissen/Haben angelegt. Jagd, Sammeln und erfolgloses Versuchen konkret ausdrücken. Kein neuer Suchkern aus diesem Vergleich abgeleitet. |
| [ale][tp-ale] | [Quantifizierung](Lexikon.md:6494); [offene Quantorenbindung](Regeln.md:200) | Alle, Ganzheit und Universum unterscheiden; Bezugsbereich und Zahl 100 noch offen. |
| [ali][tp-ali] | Wie **ale** | Aussprachevariante; dieselben offenen Bedeutungen, keine zusätzliche Lücke zählen. |
| [anpa][tp-anpa] | [Unteres](Lexikon.md:6224), Kandidat; [Widerstreit](Lexikon.md:1316) | Räumliche Lesart vorhanden; Niederlage, Demut und niedriger sozialer Rang noch nicht belegt. |
| [ante][tp-ante] | [Unterschied](Lexikon.md:6299); [Entwicklung](Lexikon.md:4851) | Verschiedenheit, Anderssein und Verändern vergleichen. |
| [anu][tp-anu] | [Alternative](Lexikon.md:6423) | Alternative als Begriff reicht noch nicht als Beleg für die Verknüpfung von Möglichkeiten. |
| [awen][tp-awen] | [Zustand](Lexikon.md:5003); [Dauer](Lexikon.md:5925); [Schale](Lexikon.md:8644) | Bleiben, Warten, Fortsetzen und Schützen getrennt vergleichen. |
| [e][tp-e] | [Grundstruktur A/B/C](Regeln.md:417) | Funktion der Objektzuordnung mit Rollen und Spezifikation vergleichen. |
| [en][tp-en] | [Zusammenziehung von Subjekten](Regeln.md:266) | Gemeinsames Subjekt mehrerer Referenten; historische Ansätze nicht als fertige Regel zählen. |
| [esun][tp-esun] | [Gegenseitigkeit, Austausch, Ersetzung](Lexikon.md:475); [Funktionsorte](Lexikon.md:10155) | Handel, Tausch sowie Markt/Laden prüfen. |
| [ijo][tp-ijo] | [Etwas](Lexikon.md:4219); [Existenz](Lexikon.md:7059) | Beliebige Entität einschließlich Vorgang, Idee und Phänomen vergleichen. |
| [ike][tp-ike] | [Unzulänglichkeit](Lexikon.md:5498); [Qualität](Lexikon.md:1836) | Negative Bewertung von Schaden, Unnötigkeit und mangelnder Ausführungsqualität unterscheiden. |
| [ilo][tp-ilo] | [Mittel](Lexikon.md:5077); [Funktion](Lexikon.md:5170) | Werkzeug, Gerät und Maschine als Typen oder funktionale Rollen prüfen. |
| [insa][tp-insa] | [Inneres](Lexikon.md:6130), Bestand; [Mittleres](Lexikon.md:6287) | Innenbereich vorhanden; Zentrum/Mitte und ihre Bezugskonstruktionen noch vergleichen. |
| [jaki][tp-jaki] | [Schmutz](Lexikon.md:3524), Kandidat; [Gift](Lexikon.md:3964), Kandidat | Verunreinigung und Gift vorhanden; Ekel, Abstoßung und Fäulnis dadurch noch nicht hinreichend belegt. |
| [jan][tp-jan] | [Mensch / Person](Lexikon.md:7613) | Mensch, menschliche Person und jemand anhand der ausgewählten Linku-Definition zuordnen; keine zusätzlichen Personenbegriffe ohne Grundlage in dieser Definition verlangen. |
| [jelo][tp-jelo] | [Farbe](Lexikon.md:2981) | Farbgrundlage vorhanden, aber keine festgelegte Bezeichnung des gelben Farbbereichs einschließlich seiner Übergänge. |
| [jo][tp-jo] | [Eigentum](Lexikon.md:6901); [Inneres](Lexikon.md:6130); [Hand / Greifer](Lexikon.md:8008) | Halten, Tragen, Enthalten und Eigentum nicht gleichsetzen. |
| [kala][tp-kala] | [Fisch](Lexikon.md:7788); [Tier](Lexikon.md:7677) | Auch schwimmende Tiere außerhalb der Fischgruppe berücksichtigen. |
| [kalama][tp-kalama] | [Klang](Lexikon.md:2825), Bestand; [Stimme](Lexikon.md:1676) | Akustische Erscheinung belegt; Erzeugen eines Klangs und die verschiedenen Tätigkeiten noch konkret prüfen. |
| [kama][tp-kama] | [Entwicklung](Lexikon.md:4851); [Zielrichtung](Lexikon.md:5987); [Erfolg](Lexikon.md:2178) | Ankommen, Werden, Zukunft und Gelingen vergleichen. |
| [kasi][tp-kasi] | [Pflanze](Lexikon.md:7708); [Kraut](Lexikon.md:7944); [Blatt](Lexikon.md:9570) | Pflanze, Vegetation und Blatt vergleichen. |
| [ken][tp-ken] | [Fähigkeit](Lexikon.md:5236); [Möglichkeit](Lexikon.md:5311); [Recht](Lexikon.md:7039) | Können, Erlaubnis, Möglichkeit und Ermöglichen unterscheiden. |
| [kepeken][tp-kepeken] | [Mittel](Lexikon.md:5077) | Instrumentale Beziehung anhand vorhandener Konstruktionen prüfen. |
| [kijetesantakalu][tp-kijetesantakalu] | [Säugetier](Lexikon.md:7756); [Raubtier](Lexikon.md:7904) | Waschbär, Wickelbär sowie Kleinbären-/Marderverwandtschaft noch nicht konkret unterscheidbar zugeordnet; Obergruppe allein genügt nicht. |
| [kili][tp-kili] | [Frucht](Lexikon.md:372); [Gemüse](Lexikon.md:7453); [Pilz](Lexikon.md:7726) | Frucht, Gemüse und Pilz sind als Fundstellen vorhanden. Die einzelnen Linku-Bedeutungen sind beim vollständigen Wortvergleich getrennt zuzuordnen. |
| [kin][tp-kin] | [Plus](Lexikon.md:6578); [Verknüpfungen](Regeln.md:266) | Additives „auch“ nicht allein durch arithmetisches Plus als abgedeckt werten. |
| [kipisi][tp-kipisi] | [Schneide / Klinge](Lexikon.md:9129); [Teil](Lexikon.md:6744); [Spitze](Lexikon.md:9931) | Schneiden, Teilen, Teilstück und Schärfe vergleichen. |
| [kiwen][tp-kiwen] | [Festigkeit](Lexikon.md:3304); [Stein](Lexikon.md:3583); [Metall](Lexikon.md:3605); [Holz](Lexikon.md:3734) | Harte Gegenstände gegen Stofftypen und Festigkeitsgrad vergleichen. |
| [ko][tp-ko] | [Mehl / Pulver / Staub](Lexikon.md:3750); [Schlamm / Brei](Lexikon.md:3791); [Ton / Knetmasse](Lexikon.md:3924); [Harz / Klebstoff](Lexikon.md:3930) | Konsistenz, Verformbarkeit und Klebrigkeit zusätzlich zu den Stoffbeispielen prüfen. |
| [kon][tp-kon] | [Gasförmigkeit](Lexikon.md:3194); [Strömung / Strom](Lexikon.md:9885); [historische Geist-/Seele-Ansätze](Lexikon.md:7161) | Luft und Strömung sowie historische Kurzansätze für Geist/Bewusstsein und Seele sind vorhanden. Deren Bedeutung und Geltung gegenüber der Linku-Definition prüfen; Atem und unsichtbaren Akteur gesondert berücksichtigen. |
| [kule][tp-kule] | [Farbe](Lexikon.md:2981); [Pigment](Lexikon.md:3946); [Eigenschaft](Lexikon.md:6354) | Farbe, Kategorie/Genre, Geschmacksrichtung und Vielfalt getrennt vergleichen. |
| [kulupu][tp-kulupu] | [Volk / Kollektiv / Verband](Lexikon.md:67); [Menge](Lexikon.md:6682) | Funktionale Gemeinschaft und bloße Sammlung unterscheiden. |
| [kute][tp-kute] | [Ohr](Lexikon.md:8142), Kandidat; [Wahrnehmung](Lexikon.md:1742); [Fokus](Lexikon.md:1716) | Hörorgan belegt; Hören, Zuhören und Gehorchen noch gesondert prüfen. |
| [la][tp-la] | [Situation](Lexikon.md:4661); [Bedingungen](Regeln.md:200) | Kontextbezug und bedingte Aussagen einschließlich Geltungsbereich prüfen. |
| [lape][tp-lape] | [Wachheit](Lexikon.md:7189) | Schlaf nur als historisches Nichtwachheitsmuster; dieses erfasst auch Bewusstlosigkeit. Ruhe und Arbeitspause zusätzlich offen. |
| [laso][tp-laso] | [Farbe](Lexikon.md:2981) | Blau-/Grünbereich noch nicht festgelegt; Grün=5 ist ausdrücklich nur eine Illustration. |
| [lawa][tp-lawa] | [Kopf](Lexikon.md:7974); [Gehirn](Lexikon.md:8356); [Führung / Lenkung](Lexikon.md:2273); [Recht](Lexikon.md:7039) | Kopf, Geist, Steuerung, Regierung und Regel/Gesetz vergleichen. |
| [leko][tp-leko] | [Konfiguration](Lexikon.md:6084); [Ecke / Winkel](Lexikon.md:1338) | Quadrat, Würfel und blockförmige Gegenstände mit Konfiguration, Winkel, Raumbereich und Anzahl vergleichen; eine fehlende Einzelüberschrift ist kein Lückennachweis. |
| [len][tp-len] | [Tuch; Kleidung](Lexikon.md:9243), Kandidaten | Stoff/Kleidung belegt; Verbergen, Geheimhaltung und Privatheit noch nicht belegt. |
| [lete][tp-lete] | [Temperatur](Lexikon.md:3336); [Eis](Lexikon.md:3822); [skalare Lesarten](Regeln.md:438) | Kalt, Gefrieren sowie roh/ungekocht unterscheiden. |
| [li][tp-li] | [Grundstruktur A/B/C](Regeln.md:417) | Prädikation und Aussagefunktion vergleichen; keine eigene Wurzel allein für die Partikel voraussetzen. |
| [lili][tp-lili] | [Raumbereich](Lexikon.md:5847); [Anzahl](Lexikon.md:6662); [Teil](Lexikon.md:6744); [Reife](Lexikon.md:323) | Klein, kurz, jung und wenig getrennt vergleichen. |
| [lipu][tp-lipu] | [Papier](Lexikon.md:3856); [Blatt](Lexikon.md:9570); [Dokument](Lexikon.md:1410); [Schrift](Lexikon.md:1434) | Flächiger biegsamer Körper sowie Dokument/Text/Website vergleichen. |
| [loje][tp-loje] | [Farbe](Lexikon.md:2981) | Roter Farbbereich einschließlich Rosa/Magenta und Übergängen noch nicht festgelegt. |
| [lon][tp-lon] | [Existenz](Lexikon.md:7059); [Wahrheit](Lexikon.md:1997); [Ort](Lexikon.md:5774); [Zeitpunkt](Lexikon.md:5899) | Existenz/Wahrheit von räumlicher, zeitlicher und kontextueller Beziehung unterscheiden. |
| [luka][tp-luka] | [Hand / Greifer](Lexikon.md:8008); [Arm](Lexikon.md:7998); [Sensorik](Lexikon.md:2916); [Zahlansätze](Lexikon.md:6510) | Greifen/Berühren und Zahl 5 zusätzlich zu den Körperteilen prüfen. |
| [lukin][tp-lukin] | [Optik](Lexikon.md:2805); [Auge](Lexikon.md:8120); [Wahrnehmung](Lexikon.md:1742); [Erprobung](Lexikon.md:1332) | Sehen, Lesen, Untersuchen und Versuchen vergleichen. |
| [lupa][tp-lupa] | [Öffnung](Lexikon.md:8492); [Grube / Mulde](Lexikon.md:9660); [Höhle](Lexikon.md:9670); [Fenster](Lexikon.md:8580) | Durchgang und geschlossene Vertiefung unterscheiden. |
| [ma][tp-ma] | [Erde / Boden](Lexikon.md:3611); [Raumbereich](Lexikon.md:5847); [Äußeres](Lexikon.md:6184) | Land, Staatsgebiet, Welt und draußen vergleichen. |
| [mama][tp-mama] | [Stamm / Ursprungsglied / Elternteil](Lexikon.md:140); [Ursache](Lexikon.md:4785) | Eltern/Vorfahren und Erzeuger gegenüber Fürsorge und Erhaltung abgrenzen. |
| [mani][tp-mani] | [Geld / Verrechnungsmedium](Lexikon.md:503); [Wert / Ressource](Lexikon.md:489) | Wertgegenstand und Investition auch außerhalb von Währung vergleichen. |
| [meli][tp-meli] | [Weiblichkeit](Lexikon.md:2714); [Geschlecht](Lexikon.md:2724); [biologische Grenze](Lexikon.md:2767) | Biologische/strukturelle Lesarten vorhanden; weibliche soziale Identität sowie Ehe-/Liebespartnerin noch nicht belegt. |
| [mi][tp-mi] | [Ich](Lexikon.md:4129); [Pluralansätze](Lexikon.md:4124) | Ich und Wir einschließlich Sprechergruppen vergleichen. |
| [mije][tp-mije] | [Männlichkeit](Lexikon.md:2700); [Geschlecht](Lexikon.md:2724); [biologische Grenze](Lexikon.md:2767) | Biologische/strukturelle Lesarten vorhanden; männliche soziale Identität sowie Ehe-/Liebespartner noch nicht belegt. |
| [misikeke][tp-misikeke] | [Medikament / Wirkstoff](Lexikon.md:3958), Kandidat; [Medizinansatz](Lexikon.md:7345) | Arznei belegt; Behandlung, Therapie, Verband, medizinische Bewegung/Meditation noch konkret zuordnen. |
| [moku][tp-moku] | [Nahrung](Lexikon.md:7433); [Körper und Versorgung](Lexikon.md:7378) | Essen, Trinken, Schlucken und Konsumieren neben dem Gegenstand Nahrung prüfen. |
| [moli][tp-moli] | [Lebendigkeit](Lexikon.md:7083); [Unbelebtheit](Lexikon.md:7165); [Ursache](Lexikon.md:4785) | Tod als Verlust von Leben, Sterben und Töten; Unbelebtheit allein genügt nicht. |
| [monsuta][tp-monsuta] | [Gefühl / Furcht](Lexikon.md:4512) | Furchtzerlegung als offene Idee vorhanden; Nervosität, Bedrohung/Gefahr und furchteinflößende Eigenschaft noch nicht tragfähig belegt. |
| [mu][tp-mu] | [Klang](Lexikon.md:2825); [Stimme](Lexikon.md:1676); [Ausdruck](Lexikon.md:1700) | Tierlaut und lautmalerische Kommunikation vergleichen. |
| [mun][tp-mun] | [Stern](Lexikon.md:9823); [Planet](Lexikon.md:9833); [Satellit](Lexikon.md:9843) | Mond und andere nächtliche Himmelskörper vergleichen. |
| [musi][tp-musi] | [Verspieltheit](Lexikon.md:1324); [Gefühl](Lexikon.md:4512); [Musik](Lexikon.md:3031) | Spaß, Spiel, Unterhaltung und Kunst; Musik allein deckt Kunst nicht ab. |
| [mute][tp-mute] | [Anzahl](Lexikon.md:6662); [Menge](Lexikon.md:6682); [Zahlansätze](Lexikon.md:6510) | Viel, mehrere, Intensität und Zahl 20 vergleichen. |
| [n][tp-n] | [Ausdruck](Lexikon.md:1700); [Gedanke](Lexikon.md:4634) | Denk-/Zögerlaut und Gesprächspause funktional prüfen. |
| [namako][tp-namako] | [Gewürz / Würze](Lexikon.md:7359), Kandidat/Prüfregister | Gezielte qualitative Anreicherung angelegt; Schmuck und beliebiger Zusatz dadurch noch nicht vollständig belegt. |
| [nanpa][tp-nanpa] | [Anzahl](Lexikon.md:6662); [Zahlansätze](Lexikon.md:6567); [Zahlengrammatik](Lexikon.md:6453) | Zahlbezeichnung und Ordinalbildung; vollständige Zahlengrammatik ausdrücklich noch nicht vorhanden. |
| [nasa][tp-nasa] | [Unterschied](Lexikon.md:6299); [Gefühl](Lexikon.md:4512); [Zustand](Lexikon.md:5003) | Seltsamkeit, Abweichung von Erwartung/Normalität, Albernheit und Rausch noch nicht konkret zugeordnet. Unterschied allein genügt nicht. |
| [nasin][tp-nasin] | [Weg / Bahn / Verlauf / Verfahren](Lexikon.md:2239); [Regelmäßigkeit](Lexikon.md:6803) | Weg und Methode sowie Lehre/Tradition vergleichen. |
| [nena][tp-nena] | [Erhebung / Höcker](Lexikon.md:9522); [Knopf / Knospe](Lexikon.md:7607); [Nase](Lexikon.md:8152) | Lokale Vorwölbungen einschließlich Hügel/Nase vergleichen. |
| [ni][tp-ni] | [Deixisansätze](Lexikon.md:4071); [Es](Lexikon.md:4169) | Demonstrativer Bezug einschließlich mehrerer Referenten prüfen. |
| [nimi][tp-nimi] | [Name](Lexikon.md:4257), Bestand; [Schrift](Lexikon.md:1434) | Name/Bezeichnung belegt; Wort als sprachliche Einheit noch separat prüfen. |
| [noka][tp-noka] | [Bein](Lexikon.md:2447); [Fuß](Lexikon.md:8034); [Wurzel](Lexikon.md:9550) | Körperteil, Fortbewegungsorgan und Wurzel vergleichen. |
| [o][tp-o] | [Ruf / Appell](Lexikon.md:1726); [Wunsch](Lexikon.md:2098); [Imperativansatz](Regeln.md:1168) | Anrede, Aufforderung, Wunsch und Sollen unterscheiden. |
| [olin][tp-olin] | [Gefühl](Lexikon.md:4512); [historisches Lieben](Lexikon.md:4584); [Präzisionsvorbehalt](Regeln.md:200) | Starke emotionale Bindung nicht mit positiver Bewertung gleichsetzen. Zuneigung, Mitgefühl und Respekt noch prüfen. |
| [ona][tp-ona] | [Es](Lexikon.md:4169); [Personalpronomen](Lexikon.md:4116) | Dritte Person für Menschen/Dinge und Gruppen vergleichen. |
| [open][tp-open] | [Beginn](Lexikon.md:1943); [Öffnung](Lexikon.md:8492) | Beginnen und Öffnen/Einschalten als Vorgänge vergleichen. |
| [pakala][tp-pakala] | [Wunde / Schaden](Lexikon.md:7302), neuer Kandidat; [Unzulänglichkeit](Lexikon.md:5498) | Beschädigung ausdrücklich vorhanden; Fehler, Misslingen und fehlerhafte Ausführung noch prüfen. |
| [pali][tp-pali] | [Tätigkeit](Lexikon.md:4911); [Folge](Lexikon.md:4671); [Bemühung](Lexikon.md:1328) | Arbeit/Tun sowie Bauen, Gestalten und Herstellen vergleichen. |
| [pan][tp-pan] | [Korn / Samen / Ei](Lexikon.md:7357); [Mehl](Lexikon.md:3750); [Brot](Lexikon.md:7563); [Brei](Lexikon.md:3791) | Getreide/Stärkenahrung und Backwaren; Herkunft und Konsistenz nicht gleichsetzen. |
| [pana][tp-pana] | [Übertragung](Lexikon.md:1670); [Folge](Lexikon.md:4671); [Eigentum](Lexikon.md:6901) | Geben, Senden, Emittieren, Platzieren und Freigeben getrennt prüfen. |
| [pi][tp-pi] | [Spezifikation und Einbettung](Regeln.md:135) | Gruppierung eines mehrteiligen Modifikators und dessen Bezugsbereich prüfen. |
| [pilin][tp-pilin] | [Gefühl](Lexikon.md:4512), Bestand; [Sensorik](Lexikon.md:2916), Bestand; [Herz / Pumpe](Lexikon.md:8346), Kandidat | Emotion und körperliches Spüren getrennt angelegt; Herzmetapher und umfassendes Erleben noch prüfen. |
| [pimeja][tp-pimeja] | [Licht](Lexikon.md:2948); [Farbe](Lexikon.md:2981) | Dunkelheit angelegt; Schwarz/Violett/Braun sowie fehlende Beleuchtung nicht allein durch geringe Helligkeit vollständig unterschieden. |
| [pini][tp-pini] | [Ende](Lexikon.md:1969); [Verschluss](Lexikon.md:8536); [Zeitpunkt](Lexikon.md:5899) | Beenden, Verhindern, Ausschalten, Vergangenheit und Rand/Abschluss vergleichen. |
| [pipi][tp-pipi] | [Insekt](Lexikon.md:7657); [Spinnentier](Lexikon.md:7667), bestätigte Kerne | Insekten und Spinnentiere belegt; weitere kleine kriechende Tiere noch gegen Gruppenbestand prüfen. |
| [poka][tp-poka] | [Seitliches](Lexikon.md:6264), Kandidat; [Ort](Lexikon.md:5774) | Seite belegt; Hüfte und allgemeine Nähe/Umgebung noch nicht konkret belegt. |
| [poki][tp-poki] | [Gefäß](Lexikon.md:8779), Bestand; [Tasche / Sack](Lexikon.md:8783) | Behälter und die aufgeführten Beispiele vergleichen. Aus dem unbestimmten Beispiel „folder“ nicht automatisch einen zusätzlich geforderten digitalen Ordnerbegriff ableiten. |
| [pona][tp-pona] | [Qualität](Lexikon.md:1836); [Funktion](Lexikon.md:5170); [Gefühl](Lexikon.md:4512) | Allgemeine positive Bewertung, Freundlichkeit, Nützlichkeit und Friedlichkeit vergleichen. |
| [pu][tp-pu] | [Dokument](Lexikon.md:1410); [Tätigkeit](Lexikon.md:4911) | Umgang mit dem konkret benannten Toki-Pona-Buch noch nicht konstruktiv belegt; eher Ausdrucksaufgabe als Anlass für einen neuen Kern. |
| [sama][tp-sama] | [Identität](Lexikon.md:6323); [Parallelzweig / Geschwister](Lexikon.md:208); [Abgrenzung](Lexikon.md:996) | Gleichheit, Ähnlichkeit, Ebenbürtigkeit und Gegenseitigkeit unterscheiden. |
| [seli][tp-seli] | [Temperatur](Lexikon.md:3336); [Feuer](Lexikon.md:3718) | Wärme, Feuer und Brennen vergleichen. |
| [selo][tp-selo] | [Schale](Lexikon.md:8644); [Kruste](Lexikon.md:9813); [Schicht](Lexikon.md:9941); [Konfiguration](Lexikon.md:6084) | Außenschicht von äußerer Form/Grenze unterscheiden. |
| [seme][tp-seme] | [Fragebezug](Lexikon.md:4193); [Fragesyntax](Lexikon.md:4012) | Fehlende Information und Fragegeltung konkret prüfen. |
| [sewi][tp-sewi] | [Oberes](Lexikon.md:6204), Kandidat; [Himmel](Lexikon.md:9431) | Oben/Himmel belegt; Göttlichkeit, Heiligkeit, Übernatürlichkeit und herausragende Wirkung noch nicht belegt. |
| [sijelo][tp-sijelo] | [Körper](Lexikon.md:7386); [Rumpf](Lexikon.md:7986); [Zustand](Lexikon.md:5003); [Konfiguration](Lexikon.md:6084) | Körper, Form, körperlicher Zustand und Substanz vergleichen. |
| [sike][tp-sike] | [Ring](Lexikon.md:9977); [Kugel](Lexikon.md:10007); [Rad](Lexikon.md:9155); [Spirale](Lexikon.md:10045); [Regelmäßigkeit](Lexikon.md:6803) | Runde Formen sowie Zyklus/Wiederholung vergleichen. |
| [sin][tp-sin] | [Beginn](Lexikon.md:1943); [Entwicklung](Lexikon.md:4851); [Wiederholungsfragen](Lexikon.md:997) | Neuheit und Frische gegenüber Aktualisierung und Wiederholung prüfen. |
| [sina][tp-sina] | [Du](Lexikon.md:4149); [Pluralansätze](Lexikon.md:4125) | Einzelne und mehrere Angesprochene vergleichen. |
| [sinpin][tp-sinpin] | [Vorderes](Lexikon.md:6234), Kandidat; [Wand](Lexikon.md:10093); [Gesicht](Lexikon.md:8104) | Vorderseite belegt; aufrechte Fläche einschließlich Tafel und Gesicht noch im Einzelnen vergleichen. |
| [sitelen][tp-sitelen] | [Zeichen](Lexikon.md:1367); [Schrift](Lexikon.md:1434); [Bild / Abbildung](Lexikon.md:10281) | Zeichen, Darstellung, Schrift und Markierung vergleichen. |
| [soko][tp-soko] | [Pilz](Lexikon.md:7726), bestätigt | Pilz einschließlich Hutpilz, Schimmel und Hefe belegt; Flechte als symbiotische Lebensform noch prüfen. |
| [sona][tp-sona] | [Nachricht / Information](Lexikon.md:1512); [Wissensansätze](Lexikon.md:4326); [Fähigkeit](Lexikon.md:5236) | Information/Wissen sowie Können durch Kenntnis und Weisheit vergleichen. |
| [soweli][tp-soweli] | [Säugetier](Lexikon.md:7756); [Tier](Lexikon.md:7677) | Pelziges Tier und Landtier nicht allein mit biologischem Säugetier gleichsetzen. |
| [suli][tp-suli] | [Raumbereich](Lexikon.md:5847); [Gewicht](Lexikon.md:3172); [Fokus](Lexikon.md:1716) | Räumliche Größe von Wichtigkeit/Relevanz unterscheiden. |
| [suno][tp-suno] | [Licht](Lexikon.md:2948), Bestand; [Stern](Lexikon.md:9823); [Lichtquelle / Lampe](Lexikon.md:10251) | Licht/Helligkeit und Sonne im Bestand; Leuchten/Strahlen und Quellbeziehung noch prüfen. |
| [supa][tp-supa] | [Sitz / Unterlage](Lexikon.md:10128), Kandidat; [Podest](Lexikon.md:10136); [Boden / Sohle](Lexikon.md:10099) | Tragende Auflagefläche belegt; waagerechte Lage sowie Tisch/Teller/Bett noch vollständig vergleichen. |
| [suwi][tp-suwi] | [Geschmack](Lexikon.md:2896); [Geruch](Lexikon.md:2876); [Zucker](Lexikon.md:3914); [Geschmacksregister](Lexikon.md:7360) | Süßer Stoff nicht gleich süßer Geschmack; Süße, Wohlgeruch und Niedlichkeit noch ausdrücklich unterscheidbar zuordnen. |
| [tan][tp-tan] | [Ursache](Lexikon.md:4785); [Herkunftsrichtung](Lexikon.md:5953) | Kausaler und räumlicher Ursprung vergleichen. |
| [taso][tp-taso] | [Alternative](Lexikon.md:6423); [Kontrastansätze](Lexikon.md:4740) | Ausschließlichkeit sowie einschränkendes/widersprechendes Aber prüfen. |
| [tawa][tp-tawa] | [Bewegung](Lexikon.md:5574); [Zielrichtung](Lexikon.md:5987); [Meinung](Lexikon.md:4438) | Bewegung, Ziel, Begünstigter und Perspektive vergleichen. |
| [tenpo][tp-tenpo] | [Zeitpunkt](Lexikon.md:5899); [Dauer](Lexikon.md:5925); [Situation](Lexikon.md:4661) | Zeitpunkt, Zeitraum, Ereignis und Situation vergleichen. |
| [toki][tp-toki] | [Übertragung](Lexikon.md:1670); [Stimme](Lexikon.md:1676); [Gedanke](Lexikon.md:4634); [Schrift](Lexikon.md:1434) | Sprechen, Denken, Gespräch, Erzählung und Sprache als System konkret zuordnen. |
| [tomo][tp-tomo] | [Haus / Raumhülle](Lexikon.md:10105); [Raum / Zimmer](Lexikon.md:10146), Kandidaten | Gebäude und Innenraum belegt; Zelt und andere Schutzunterkünfte gegen „größere gebaute Hülle“ prüfen. |
| [tonsi][tp-tonsi] | [Geschlecht](Lexikon.md:2724); [offene übrige Formen](Lexikon.md:2768) | Nichtbinäre Identität, Abweichung von Geschlechternormen und trans Identität mit dem gesamten Bestand vergleichen. Biologische/technische Anschlussrollen allein liefern noch keine Entsprechung. |
| [tu][tp-tu] | [Zahlansätze](Lexikon.md:6510); [Teil](Lexikon.md:6744); [Division](Lexikon.md:6620) | Zahl 2 sowie physisches Trennen/Teilen prüfen. |
| [unpa][tp-unpa] | [Geschlecht](Lexikon.md:2724); [Kopplung](Lexikon.md:1939) | Nach Entsprechungen für sexuelle Tätigkeit im gesamten Bestand suchen; Geschlecht oder allgemeine Verbindung allein bestimmen diese Bedeutung nicht. |
| [uta][tp-uta] | [Mund / Mündung](Lexikon.md:8158); [Lippe](Lexikon.md:8190); [Hals](Lexikon.md:8052) | Mund, Lippen, Kehle und Aufnahmeöffnung vergleichen. |
| [utala][tp-utala] | [Widerstreit / Konkurrenz / Kampf](Lexikon.md:1316); [Bemühung](Lexikon.md:1328) | Kampf, Wettbewerb, Herausforderung und Anstrengung vergleichen. |
| [walo][tp-walo] | [Licht](Lexikon.md:2948); [Farbe](Lexikon.md:2981) | Weiß/Blässe und helle Farbtöne; hohe Helligkeit allein legt Weiß nicht fest. |
| [wan][tp-wan] | [Zahlansätze](Lexikon.md:6510); [Kopplung](Lexikon.md:1939); [Gemisch](Lexikon.md:3998) | Zahl 1, Einzahl, Vereinigung und Mischung vergleichen. |
| [waso][tp-waso] | [Vogel](Lexikon.md:7770); [Flügel](Lexikon.md:8276); [Tier](Lexikon.md:7677) | Auch geflügelte/fliegende Tiere außerhalb der Vogelgruppe berücksichtigen. |
| [wawa][tp-wawa] | [Kraft](Lexikon.md:3115); [physikalische Größen](Lexikon.md:3035); [Gefühl](Lexikon.md:4512) | Kraft, Energie und Intensität gegenüber Selbstvertrauen und beeindruckender Wirkung vergleichen. |
| [weka][tp-weka] | [Ort](Lexikon.md:5774); [Äußeres](Lexikon.md:6184); [Bewegungsansätze](Lexikon.md:5591) | Abwesenheit und Entfernung sowie Entfernen/Loswerden unterscheiden. |
| [wile][tp-wile] | [Wunsch](Lexikon.md:2098); [Absicht](Lexikon.md:5252); [Modalitätsgrenzen](Regeln.md:250) | Wollen und Wunsch gegenüber Bedarf/Notwendigkeit vergleichen. |

## Kontrollen

Das gewählte Remote-Inventar wurde beim Anlegen mit der Tabelle abgeglichen: 131 Einträge, keine fehlenden, zusätzlichen oder doppelten Wörter. Die Aussprachevariante ali ist ein eigener Quelleneintrag, aber kein zusätzlicher Bedeutungsbereich. Diese Inventarkontrolle ist von der inhaltlichen Lexikonsichtung zu unterscheiden.

Bei dieser Verfahrensaktualisierung kontrolliert: alle 131 Einträge erhalten, alle 131 Remote-Quellenlinks unverändert, 127 Suchnotizen den bisherigen Wörtern zugeordnet. 120 Suchnotizen sind wortgleich übernommen; sieben wurden anhand der bereits besprochenen Befunde korrigiert oder eingegrenzt. Die fünf positiven Bedeutungszeilen betreffen vier Wörter. Alle lokalen Zeilennummern liegen innerhalb der genannten Dateien. Die SHA-256-Prüfsummen von Lexikon, Regeln und Überlegungen sind gegenüber dem Beginn dieser Aktualisierung unverändert.

<!-- Quellenlinks: fester Linku-Commit; Definitionen bleiben remote. -->

[tp-a]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/a.toml
[tp-akesi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/akesi.toml
[tp-ala]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ala.toml
[tp-alasa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/alasa.toml
[tp-ale]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ale.toml
[tp-ali]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ali.toml
[tp-anpa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/anpa.toml
[tp-ante]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ante.toml
[tp-anu]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/anu.toml
[tp-awen]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/awen.toml
[tp-e]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/e.toml
[tp-en]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/en.toml
[tp-esun]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/esun.toml
[tp-ijo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ijo.toml
[tp-ike]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ike.toml
[tp-ilo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ilo.toml
[tp-insa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/insa.toml
[tp-jaki]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/jaki.toml
[tp-jan]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/jan.toml
[tp-jelo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/jelo.toml
[tp-jo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/jo.toml
[tp-kala]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kala.toml
[tp-kalama]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kalama.toml
[tp-kama]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kama.toml
[tp-kasi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kasi.toml
[tp-ken]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ken.toml
[tp-kepeken]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kepeken.toml
[tp-kijetesantakalu]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kijetesantakalu.toml
[tp-kili]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kili.toml
[tp-kin]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kin.toml
[tp-kipisi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kipisi.toml
[tp-kiwen]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kiwen.toml
[tp-ko]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ko.toml
[tp-kon]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kon.toml
[tp-kule]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kule.toml
[tp-kulupu]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kulupu.toml
[tp-kute]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/kute.toml
[tp-la]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/la.toml
[tp-lape]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/lape.toml
[tp-laso]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/laso.toml
[tp-lawa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/lawa.toml
[tp-leko]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/leko.toml
[tp-len]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/len.toml
[tp-lete]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/lete.toml
[tp-li]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/li.toml
[tp-lili]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/lili.toml
[tp-linja]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/linja.toml
[tp-lipu]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/lipu.toml
[tp-loje]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/loje.toml
[tp-lon]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/lon.toml
[tp-luka]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/luka.toml
[tp-lukin]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/lukin.toml
[tp-lupa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/lupa.toml
[tp-ma]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ma.toml
[tp-mama]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/mama.toml
[tp-mani]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/mani.toml
[tp-meli]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/meli.toml
[tp-mi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/mi.toml
[tp-mije]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/mije.toml
[tp-misikeke]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/misikeke.toml
[tp-moku]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/moku.toml
[tp-moli]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/moli.toml
[tp-monsi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/monsi.toml
[tp-monsuta]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/monsuta.toml
[tp-mu]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/mu.toml
[tp-mun]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/mun.toml
[tp-musi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/musi.toml
[tp-mute]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/mute.toml
[tp-n]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/n.toml
[tp-namako]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/namako.toml
[tp-nanpa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/nanpa.toml
[tp-nasa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/nasa.toml
[tp-nasin]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/nasin.toml
[tp-nena]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/nena.toml
[tp-ni]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ni.toml
[tp-nimi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/nimi.toml
[tp-noka]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/noka.toml
[tp-o]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/o.toml
[tp-olin]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/olin.toml
[tp-ona]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/ona.toml
[tp-open]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/open.toml
[tp-pakala]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pakala.toml
[tp-pali]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pali.toml
[tp-palisa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/palisa.toml
[tp-pan]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pan.toml
[tp-pana]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pana.toml
[tp-pi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pi.toml
[tp-pilin]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pilin.toml
[tp-pimeja]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pimeja.toml
[tp-pini]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pini.toml
[tp-pipi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pipi.toml
[tp-poka]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/poka.toml
[tp-poki]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/poki.toml
[tp-pona]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pona.toml
[tp-pu]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/pu.toml
[tp-sama]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/sama.toml
[tp-seli]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/seli.toml
[tp-selo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/selo.toml
[tp-seme]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/seme.toml
[tp-sewi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/sewi.toml
[tp-sijelo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/sijelo.toml
[tp-sike]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/sike.toml
[tp-sin]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/sin.toml
[tp-sina]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/sina.toml
[tp-sinpin]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/sinpin.toml
[tp-sitelen]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/sitelen.toml
[tp-soko]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/soko.toml
[tp-sona]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/sona.toml
[tp-soweli]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/soweli.toml
[tp-suli]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/suli.toml
[tp-suno]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/suno.toml
[tp-supa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/supa.toml
[tp-suwi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/suwi.toml
[tp-tan]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/tan.toml
[tp-taso]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/taso.toml
[tp-tawa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/tawa.toml
[tp-telo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/telo.toml
[tp-tenpo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/tenpo.toml
[tp-toki]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/toki.toml
[tp-tomo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/tomo.toml
[tp-tonsi]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/tonsi.toml
[tp-tu]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/tu.toml
[tp-unpa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/unpa.toml
[tp-uta]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/uta.toml
[tp-utala]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/utala.toml
[tp-walo]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/walo.toml
[tp-wan]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/wan.toml
[tp-waso]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/waso.toml
[tp-wawa]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/wawa.toml
[tp-weka]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/weka.toml
[tp-wile]: https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/data/words/wile.toml
