# Toki-Pona-Abgleich

Arbeitsbeginn: 29.12.2026. Ziel: die Bedeutungen und grammatischen Funktionen des gewählten Toki-Pona-Wortschatzes mit Lexikon und Regeln vergleichen und offene Punkte schrittweise klären. Ein vollständiger Wortabgleich ist noch kein Nachweis allgemeiner Ausdrucksvollständigkeit.

## Grundlage

- Remote-Quelle: [sona Linku](https://github.com/lipu-linku/sona/tree/719d83012b3c09928e77d1265052658f440b0810), Commit `719d83012b3c09928e77d1265052658f440b0810`. Vergleich anhand der englischen `translations.definition` in `data/words/*.toml`.
- Auswahl: `book = "pu"` oder `usage_category = "core"` oder `usage_category = "common"` in diesem Commit. Auch die Aussprachevariante **ali** bleibt als eigene Quellzeile erhalten. Diese Auswahl bleibt für den Durchgang fest; spätere Linku-Änderungen werden nicht automatisch übernommen.
- Lokale Grundlage: `Lexikon.md` und `Regeln.md`, Git-Stand `ea2e1f719357d632eab2bcf28b497e883056649a`; beide beim Beginn ohne lokale Änderungen. Stellenangaben beziehen sich auf diesen Stand.
- Bei unklaren Bedeutungsgrenzen ergänzend [Lipamankas Semantic Dictionary](https://lipamanka.gay/essays/dictionary), jeweils erst nach Einzelprüfung mit Abrufdatum vermerken. Im bisherigen Abgleich noch nicht zur Entscheidung einzelner Zeilen verwendet.

Die Wörterbuchdaten bleiben remote. Die Tabelle enthält eigene knappe Zuordnungen und offene Fragen, keine Abschrift der Definitionen. Linku-Daten: [CC BY-SA 4.0](https://github.com/lipu-linku/sona/blob/719d83012b3c09928e77d1265052658f440b0810/LICENSE).

## Leseschlüssel

**Abgedeckt:** Die ausgewählte Linku-Definition hat im geprüften Arbeitsbestand eine semantische Entsprechung. Das bestätigt weder die Eigenständigkeit eines Primitivs noch sämtliche Satzverwendungen. **Teilweise:** Für einen Teil liegen passende Stellen vor, weitere Bedeutungen oder Ausdrucksweisen bleiben offen. **Offen:** Bisher keine tragfähige Zuordnung; kein Beweis der Unausdrückbarkeit. **Unklar:** Eine vorhandene Lösung oder deren Geltung ist zweifelhaft. **Ungeprüft:** Erste Suchstellen sind angegeben, aber noch kein ausreichender Einzelvergleich erfolgt.

Status und Quellenstand der Lexikoneinträge gelten weiter. Ein Kandidat kann eine vorläufige semantische Deckung liefern; er wird dadurch nicht zum bestätigten Kern. Mehrere Einträge oder vorhandene Konstruktionen dürfen gemeinsam abdecken. Eine allgemeine Kategorie allein belegt noch nicht die ausdrückbare Unterscheidung ihrer Untertypen.

Die Tabelle bleibt das Arbeitsprotokoll: erledigte Zeilen behalten ihre Belege, offene Lesarten stehen in der letzten Spalte. Bei Bedarf eine Zeile pro Lesart ergänzen. Zuerst ungeprüfte Zeilen abarbeiten, danach offene Bedeutungen klären; keine automatische Übernahme neuer Primitive.

## Übersicht

131 Wörter: **4 abgedeckt**, **30 teilweise**, **6 offen**, **10 unklar**, **81 ungeprüft**. Die Variante **ali** ist mitgezählt. Offene Bedeutungen in teilweise abgedeckten Zeilen gehören ebenfalls zur verbleibenden Arbeit.

Die Wortlinks führen jeweils zur vollständigen Remote-Quelldatei desselben Commits. Lokale Links nennen die geprüfte Stelle oder, bei **ungeprüft**, den ersten Suchbereich. `:Zeile` ist für die Navigation im Editor gedacht.

| Toki Pona | Status | Lexikon / Regeln | Offene Bedeutung oder nächster Vergleich |
|---|---|---|---|
| [a][tp-a] | Ungeprüft | [Ausdruck; Ruf / Appell](Lexikon.md:1700) | Emotionale Interjektion und Verstärkung vergleichen. |
| [akesi][tp-akesi] | Teilweise | [Reptil; Amphibium](Lexikon.md:7834), beide Kandidaten | Breitere kriechende bzw. schuppige Lebensform gegen biologische Gruppengrenzen prüfen. |
| [ala][tp-ala] | Teilweise | [Nichts](Lexikon.md:4237); [Negation](Regeln.md:438) | Negation und Nichts vorhanden; Null und Ja-Nein-Frage noch prüfen. |
| [alasa][tp-alasa] | Teilweise | [Autorenkorrektur zu Suche](Lexikon.md:1009); [Absicht](Lexikon.md:5252); [Bemühung](Lexikon.md:1328) | Suche als Prozess zum Wissen/Haben angelegt. Jagd, Sammeln und erfolgloses Versuchen konkret ausdrücken. Kein neuer Suchkern aus diesem Vergleich abgeleitet. |
| [ale][tp-ale] | Unklar | [Quantifizierung](Lexikon.md:6494); [offene Quantorenbindung](Regeln.md:200) | Alle, Ganzheit und Universum unterscheiden; Bezugsbereich und Zahl 100 noch offen. |
| [ali][tp-ali] | Unklar | Wie **ale** | Aussprachevariante; dieselben offenen Bedeutungen, keine zusätzliche Lücke zählen. |
| [anpa][tp-anpa] | Teilweise | [Unteres](Lexikon.md:6224), Kandidat; [Widerstreit](Lexikon.md:1316) | Räumliche Lesart vorhanden; Niederlage, Demut und niedriger sozialer Rang noch nicht belegt. |
| [ante][tp-ante] | Ungeprüft | [Unterschied](Lexikon.md:6299); [Entwicklung](Lexikon.md:4851) | Verschiedenheit, Anderssein und Verändern vergleichen. |
| [anu][tp-anu] | Ungeprüft | [Alternative](Lexikon.md:6423) | Alternative als Begriff reicht noch nicht als Beleg für die Verknüpfung von Möglichkeiten. |
| [awen][tp-awen] | Ungeprüft | [Zustand](Lexikon.md:5003); [Dauer](Lexikon.md:5925); [Schale](Lexikon.md:8644) | Bleiben, Warten, Fortsetzen und Schützen getrennt vergleichen. |
| [e][tp-e] | Ungeprüft | [Grundstruktur A/B/C](Regeln.md:417) | Funktion der Objektzuordnung mit Rollen und Spezifikation vergleichen. |
| [en][tp-en] | Ungeprüft | [Zusammenziehung von Subjekten](Regeln.md:266) | Gemeinsames Subjekt mehrerer Referenten; historische Ansätze nicht als fertige Regel zählen. |
| [esun][tp-esun] | Ungeprüft | [Gegenseitigkeit, Austausch, Ersetzung](Lexikon.md:475); [Funktionsorte](Lexikon.md:10155) | Handel, Tausch sowie Markt/Laden prüfen. |
| [ijo][tp-ijo] | Ungeprüft | [Etwas](Lexikon.md:4219); [Existenz](Lexikon.md:7059) | Beliebige Entität einschließlich Vorgang, Idee und Phänomen vergleichen. |
| [ike][tp-ike] | Ungeprüft | [Unzulänglichkeit](Lexikon.md:5498); [Qualität](Lexikon.md:1836) | Negative Bewertung von Schaden, Unnötigkeit und mangelnder Ausführungsqualität unterscheiden. |
| [ilo][tp-ilo] | Ungeprüft | [Mittel](Lexikon.md:5077); [Funktion](Lexikon.md:5170) | Werkzeug, Gerät und Maschine als Typen oder funktionale Rollen prüfen. |
| [insa][tp-insa] | Teilweise | [Inneres](Lexikon.md:6130), Bestand; [Mittleres](Lexikon.md:6287) | Innenbereich vorhanden; Zentrum/Mitte und ihre Bezugskonstruktionen noch vergleichen. |
| [jaki][tp-jaki] | Teilweise | [Schmutz](Lexikon.md:3524), Kandidat; [Gift](Lexikon.md:3964), Kandidat | Verunreinigung und Gift vorhanden; Ekel, Abstoßung und Fäulnis dadurch noch nicht hinreichend belegt. |
| [jan][tp-jan] | Teilweise | [Mensch / Person](Lexikon.md:7613) | Mensch ist bestätigt; Person als allgemeiner sozialer Handlungsträger bleibt laut Eintrag gesondert zu prüfen. |
| [jelo][tp-jelo] | Unklar | [Farbe](Lexikon.md:2981) | Farbgrundlage vorhanden, aber keine festgelegte Bezeichnung des gelben Farbbereichs einschließlich seiner Übergänge. |
| [jo][tp-jo] | Ungeprüft | [Eigentum](Lexikon.md:6901); [Inneres](Lexikon.md:6130); [Hand / Greifer](Lexikon.md:8008) | Halten, Tragen, Enthalten und Eigentum nicht gleichsetzen. |
| [kala][tp-kala] | Ungeprüft | [Fisch](Lexikon.md:7788); [Tier](Lexikon.md:7677) | Auch schwimmende Tiere außerhalb der Fischgruppe berücksichtigen. |
| [kalama][tp-kalama] | Teilweise | [Klang](Lexikon.md:2825), Bestand; [Stimme](Lexikon.md:1676) | Akustische Erscheinung belegt; Erzeugen eines Klangs und die verschiedenen Tätigkeiten noch konkret prüfen. |
| [kama][tp-kama] | Ungeprüft | [Entwicklung](Lexikon.md:4851); [Zielrichtung](Lexikon.md:5987); [Erfolg](Lexikon.md:2178) | Ankommen, Werden, Zukunft und Gelingen vergleichen. |
| [kasi][tp-kasi] | Ungeprüft | [Pflanze](Lexikon.md:7708); [Kraut](Lexikon.md:7944); [Blatt](Lexikon.md:9570) | Pflanze, Vegetation und Blatt vergleichen. |
| [ken][tp-ken] | Ungeprüft | [Fähigkeit](Lexikon.md:5236); [Möglichkeit](Lexikon.md:5311); [Recht](Lexikon.md:7039) | Können, Erlaubnis, Möglichkeit und Ermöglichen unterscheiden. |
| [kepeken][tp-kepeken] | Ungeprüft | [Mittel](Lexikon.md:5077) | Instrumentale Beziehung anhand vorhandener Konstruktionen prüfen. |
| [kijetesantakalu][tp-kijetesantakalu] | Offen | [Säugetier](Lexikon.md:7756); [Raubtier](Lexikon.md:7904) | Waschbär, Wickelbär sowie Kleinbären-/Marderverwandtschaft noch nicht konkret unterscheidbar zugeordnet; Obergruppe allein genügt nicht. |
| [kili][tp-kili] | Teilweise | [Frucht / Folge / Ergebnis](Lexikon.md:372); [Pilz](Lexikon.md:7726); [Nahrung](Lexikon.md:7433) | Frucht und Pilz belegt; Gemüse als essbare Pflanzenteile und Abgrenzung von beliebigem Ergebnis noch prüfen. |
| [kin][tp-kin] | Ungeprüft | [Plus](Lexikon.md:6578); [Verknüpfungen](Regeln.md:266) | Additives „auch“ nicht allein durch arithmetisches Plus als abgedeckt werten. |
| [kipisi][tp-kipisi] | Ungeprüft | [Schneide / Klinge](Lexikon.md:9129); [Teil](Lexikon.md:6744); [Spitze](Lexikon.md:9931) | Schneiden, Teilen, Teilstück und Schärfe vergleichen. |
| [kiwen][tp-kiwen] | Ungeprüft | [Festigkeit](Lexikon.md:3304); [Stein](Lexikon.md:3583); [Metall](Lexikon.md:3605); [Holz](Lexikon.md:3734) | Harte Gegenstände gegen Stofftypen und Festigkeitsgrad vergleichen. |
| [ko][tp-ko] | Ungeprüft | [Mehl / Pulver / Staub](Lexikon.md:3750); [Schlamm / Brei](Lexikon.md:3791); [Ton / Knetmasse](Lexikon.md:3924); [Harz / Klebstoff](Lexikon.md:3930) | Konsistenz, Verformbarkeit und Klebrigkeit zusätzlich zu den Stoffbeispielen prüfen. |
| [kon][tp-kon] | Teilweise | [Gasförmigkeit](Lexikon.md:3194); [Strömung / Strom](Lexikon.md:9885) | Luft/Wind als Ansatz; Atem, Wesen, Geist, Seele und unsichtbarer Akteur noch nicht belegt. |
| [kule][tp-kule] | Ungeprüft | [Farbe](Lexikon.md:2981); [Pigment](Lexikon.md:3946); [Eigenschaft](Lexikon.md:6354) | Farbe, Kategorie/Genre, Geschmacksrichtung und Vielfalt getrennt vergleichen. |
| [kulupu][tp-kulupu] | Ungeprüft | [Volk / Kollektiv / Verband](Lexikon.md:67); [Menge](Lexikon.md:6682) | Funktionale Gemeinschaft und bloße Sammlung unterscheiden. |
| [kute][tp-kute] | Teilweise | [Ohr](Lexikon.md:8142), Kandidat; [Wahrnehmung](Lexikon.md:1742); [Fokus](Lexikon.md:1716) | Hörorgan belegt; Hören, Zuhören und Gehorchen noch gesondert prüfen. |
| [la][tp-la] | Ungeprüft | [Situation](Lexikon.md:4661); [Bedingungen](Regeln.md:200) | Kontextbezug und bedingte Aussagen einschließlich Geltungsbereich prüfen. |
| [lape][tp-lape] | Unklar | [Wachheit](Lexikon.md:7189) | Schlaf nur als historisches Nichtwachheitsmuster; dieses erfasst auch Bewusstlosigkeit. Ruhe und Arbeitspause zusätzlich offen. |
| [laso][tp-laso] | Unklar | [Farbe](Lexikon.md:2981) | Blau-/Grünbereich noch nicht festgelegt; Grün=5 ist ausdrücklich nur eine Illustration. |
| [lawa][tp-lawa] | Ungeprüft | [Kopf](Lexikon.md:7974); [Gehirn](Lexikon.md:8356); [Führung / Lenkung](Lexikon.md:2273); [Recht](Lexikon.md:7039) | Kopf, Geist, Steuerung, Regierung und Regel/Gesetz vergleichen. |
| [leko][tp-leko] | Offen | [Konfiguration](Lexikon.md:6084); [Ecke / Winkel](Lexikon.md:1338) | Quadrat, Würfel und quaderförmiger Block noch nicht durch eine konkrete Spezifikation belegt. |
| [len][tp-len] | Teilweise | [Tuch; Kleidung](Lexikon.md:9243), Kandidaten | Stoff/Kleidung belegt; Verbergen, Geheimhaltung und Privatheit noch nicht belegt. |
| [lete][tp-lete] | Ungeprüft | [Temperatur](Lexikon.md:3336); [Eis](Lexikon.md:3822); [skalare Lesarten](Regeln.md:438) | Kalt, Gefrieren sowie roh/ungekocht unterscheiden. |
| [li][tp-li] | Ungeprüft | [Grundstruktur A/B/C](Regeln.md:417) | Prädikation und Aussagefunktion vergleichen; keine eigene Wurzel allein für die Partikel voraussetzen. |
| [lili][tp-lili] | Ungeprüft | [Raumbereich](Lexikon.md:5847); [Anzahl](Lexikon.md:6662); [Teil](Lexikon.md:6744); [Reife](Lexikon.md:323) | Klein, kurz, jung und wenig getrennt vergleichen. |
| [linja][tp-linja] | Abgedeckt | [Faden / Strang](Lexikon.md:9963), Kandidat/Erweiterung; [Haar / Faser](Lexikon.md:8244) | Länglicher flexibler Körper einschließlich Seil/Garn; Linienregister im Strang-Eintrag vorhanden. Deckung im Kandidatenbestand. |
| [lipu][tp-lipu] | Ungeprüft | [Papier](Lexikon.md:3856); [Blatt](Lexikon.md:9570); [Dokument](Lexikon.md:1410); [Schrift](Lexikon.md:1434) | Flächiger biegsamer Körper sowie Dokument/Text/Website vergleichen. |
| [loje][tp-loje] | Unklar | [Farbe](Lexikon.md:2981) | Roter Farbbereich einschließlich Rosa/Magenta und Übergängen noch nicht festgelegt. |
| [lon][tp-lon] | Ungeprüft | [Existenz](Lexikon.md:7059); [Wahrheit](Lexikon.md:1997); [Ort](Lexikon.md:5774); [Zeitpunkt](Lexikon.md:5899) | Existenz/Wahrheit von räumlicher, zeitlicher und kontextueller Beziehung unterscheiden. |
| [luka][tp-luka] | Ungeprüft | [Hand / Greifer](Lexikon.md:8008); [Arm](Lexikon.md:7998); [Sensorik](Lexikon.md:2916); [Zahlansätze](Lexikon.md:6510) | Greifen/Berühren und Zahl 5 zusätzlich zu den Körperteilen prüfen. |
| [lukin][tp-lukin] | Ungeprüft | [Optik](Lexikon.md:2805); [Auge](Lexikon.md:8120); [Wahrnehmung](Lexikon.md:1742); [Erprobung](Lexikon.md:1332) | Sehen, Lesen, Untersuchen und Versuchen vergleichen. |
| [lupa][tp-lupa] | Ungeprüft | [Öffnung](Lexikon.md:8492); [Grube / Mulde](Lexikon.md:9660); [Höhle](Lexikon.md:9670); [Fenster](Lexikon.md:8580) | Durchgang und geschlossene Vertiefung unterscheiden. |
| [ma][tp-ma] | Ungeprüft | [Erde / Boden](Lexikon.md:3611); [Raumbereich](Lexikon.md:5847); [Äußeres](Lexikon.md:6184) | Land, Staatsgebiet, Welt und draußen vergleichen. |
| [mama][tp-mama] | Ungeprüft | [Stamm / Ursprungsglied / Elternteil](Lexikon.md:140); [Ursache](Lexikon.md:4785) | Eltern/Vorfahren und Erzeuger gegenüber Fürsorge und Erhaltung abgrenzen. |
| [mani][tp-mani] | Ungeprüft | [Geld / Verrechnungsmedium](Lexikon.md:503); [Wert / Ressource](Lexikon.md:489) | Wertgegenstand und Investition auch außerhalb von Währung vergleichen. |
| [meli][tp-meli] | Teilweise | [Weiblichkeit](Lexikon.md:2714); [Geschlecht](Lexikon.md:2724); [biologische Grenze](Lexikon.md:2767) | Biologische/strukturelle Lesarten vorhanden; weibliche soziale Identität sowie Ehe-/Liebespartnerin noch nicht belegt. |
| [mi][tp-mi] | Ungeprüft | [Ich](Lexikon.md:4129); [Pluralansätze](Lexikon.md:4124) | Ich und Wir einschließlich Sprechergruppen vergleichen. |
| [mije][tp-mije] | Teilweise | [Männlichkeit](Lexikon.md:2700); [Geschlecht](Lexikon.md:2724); [biologische Grenze](Lexikon.md:2767) | Biologische/strukturelle Lesarten vorhanden; männliche soziale Identität sowie Ehe-/Liebespartner noch nicht belegt. |
| [misikeke][tp-misikeke] | Teilweise | [Medikament / Wirkstoff](Lexikon.md:3958), Kandidat; [Medizinansatz](Lexikon.md:7345) | Arznei belegt; Behandlung, Therapie, Verband, medizinische Bewegung/Meditation noch konkret zuordnen. |
| [moku][tp-moku] | Ungeprüft | [Nahrung](Lexikon.md:7433); [Körper und Versorgung](Lexikon.md:7378) | Essen, Trinken, Schlucken und Konsumieren neben dem Gegenstand Nahrung prüfen. |
| [moli][tp-moli] | Ungeprüft | [Lebendigkeit](Lexikon.md:7083); [Unbelebtheit](Lexikon.md:7165); [Ursache](Lexikon.md:4785) | Tod als Verlust von Leben, Sterben und Töten; Unbelebtheit allein genügt nicht. |
| [monsi][tp-monsi] | Abgedeckt | [Hinteres](Lexikon.md:6254), Kandidat | Hinterer Körperteil und Bereich dahinter ausdrücklich enthalten. Deckung im Kandidatenbestand. |
| [monsuta][tp-monsuta] | Teilweise | [Gefühl / Furcht](Lexikon.md:4512) | Furchtzerlegung als offene Idee vorhanden; Nervosität, Bedrohung/Gefahr und furchteinflößende Eigenschaft noch nicht tragfähig belegt. |
| [mu][tp-mu] | Ungeprüft | [Klang](Lexikon.md:2825); [Stimme](Lexikon.md:1676); [Ausdruck](Lexikon.md:1700) | Tierlaut und lautmalerische Kommunikation vergleichen. |
| [mun][tp-mun] | Ungeprüft | [Stern](Lexikon.md:9823); [Planet](Lexikon.md:9833); [Satellit](Lexikon.md:9843) | Mond und andere nächtliche Himmelskörper vergleichen. |
| [musi][tp-musi] | Ungeprüft | [Verspieltheit](Lexikon.md:1324); [Gefühl](Lexikon.md:4512); [Musik](Lexikon.md:3031) | Spaß, Spiel, Unterhaltung und Kunst; Musik allein deckt Kunst nicht ab. |
| [mute][tp-mute] | Ungeprüft | [Anzahl](Lexikon.md:6662); [Menge](Lexikon.md:6682); [Zahlansätze](Lexikon.md:6510) | Viel, mehrere, Intensität und Zahl 20 vergleichen. |
| [n][tp-n] | Ungeprüft | [Ausdruck](Lexikon.md:1700); [Gedanke](Lexikon.md:4634) | Denk-/Zögerlaut und Gesprächspause funktional prüfen. |
| [namako][tp-namako] | Teilweise | [Gewürz / Würze](Lexikon.md:7359), Kandidat/Prüfregister | Gezielte qualitative Anreicherung angelegt; Schmuck und beliebiger Zusatz dadurch noch nicht vollständig belegt. |
| [nanpa][tp-nanpa] | Unklar | [Anzahl](Lexikon.md:6662); [Zahlansätze](Lexikon.md:6567); [Zahlengrammatik](Lexikon.md:6453) | Zahlbezeichnung und Ordinalbildung; vollständige Zahlengrammatik ausdrücklich noch nicht vorhanden. |
| [nasa][tp-nasa] | Offen | [Unterschied](Lexikon.md:6299); [Gefühl](Lexikon.md:4512); [Zustand](Lexikon.md:5003) | Seltsamkeit, Abweichung von Erwartung/Normalität, Albernheit und Rausch noch nicht konkret zugeordnet. Unterschied allein genügt nicht. |
| [nasin][tp-nasin] | Ungeprüft | [Weg / Bahn / Verlauf / Verfahren](Lexikon.md:2239); [Regelmäßigkeit](Lexikon.md:6803) | Weg und Methode sowie Lehre/Tradition vergleichen. |
| [nena][tp-nena] | Ungeprüft | [Erhebung / Höcker](Lexikon.md:9522); [Knopf / Knospe](Lexikon.md:7607); [Nase](Lexikon.md:8152) | Lokale Vorwölbungen einschließlich Hügel/Nase vergleichen. |
| [ni][tp-ni] | Ungeprüft | [Deixisansätze](Lexikon.md:4071); [Es](Lexikon.md:4169) | Demonstrativer Bezug einschließlich mehrerer Referenten prüfen. |
| [nimi][tp-nimi] | Teilweise | [Name](Lexikon.md:4257), Bestand; [Schrift](Lexikon.md:1434) | Name/Bezeichnung belegt; Wort als sprachliche Einheit noch separat prüfen. |
| [noka][tp-noka] | Ungeprüft | [Bein](Lexikon.md:2447); [Fuß](Lexikon.md:8034); [Wurzel](Lexikon.md:9550) | Körperteil, Fortbewegungsorgan und Wurzel vergleichen. |
| [o][tp-o] | Ungeprüft | [Ruf / Appell](Lexikon.md:1726); [Wunsch](Lexikon.md:2098); [Imperativansatz](Regeln.md:1168) | Anrede, Aufforderung, Wunsch und Sollen unterscheiden. |
| [olin][tp-olin] | Unklar | [Gefühl](Lexikon.md:4512); [historisches Lieben](Lexikon.md:4584); [Präzisionsvorbehalt](Regeln.md:200) | Starke emotionale Bindung nicht mit positiver Bewertung gleichsetzen. Zuneigung, Mitgefühl und Respekt noch prüfen. |
| [ona][tp-ona] | Ungeprüft | [Es](Lexikon.md:4169); [Personalpronomen](Lexikon.md:4116) | Dritte Person für Menschen/Dinge und Gruppen vergleichen. |
| [open][tp-open] | Ungeprüft | [Beginn](Lexikon.md:1943); [Öffnung](Lexikon.md:8492) | Beginnen und Öffnen/Einschalten als Vorgänge vergleichen. |
| [pakala][tp-pakala] | Teilweise | [Wunde / Schaden](Lexikon.md:7302), neuer Kandidat; [Unzulänglichkeit](Lexikon.md:5498) | Beschädigung ausdrücklich vorhanden; Fehler, Misslingen und fehlerhafte Ausführung noch prüfen. |
| [pali][tp-pali] | Ungeprüft | [Tätigkeit](Lexikon.md:4911); [Folge](Lexikon.md:4671); [Bemühung](Lexikon.md:1328) | Arbeit/Tun sowie Bauen, Gestalten und Herstellen vergleichen. |
| [palisa][tp-palisa] | Abgedeckt | [Stab / Stange](Lexikon.md:9957), Kandidat; [Ast](Lexikon.md:166); [Wirbelsäule](Lexikon.md:8308) | Langer relativ formstabiler Körper vorhanden; Ast und Wirbelsäule zusätzlich zugeordnet. Deckung im Kandidatenbestand. |
| [pan][tp-pan] | Ungeprüft | [Korn / Samen / Ei](Lexikon.md:7357); [Mehl](Lexikon.md:3750); [Brot](Lexikon.md:7563); [Brei](Lexikon.md:3791) | Getreide/Stärkenahrung und Backwaren; Herkunft und Konsistenz nicht gleichsetzen. |
| [pana][tp-pana] | Ungeprüft | [Übertragung](Lexikon.md:1670); [Folge](Lexikon.md:4671); [Eigentum](Lexikon.md:6901) | Geben, Senden, Emittieren, Platzieren und Freigeben getrennt prüfen. |
| [pi][tp-pi] | Ungeprüft | [Spezifikation und Einbettung](Regeln.md:135) | Gruppierung eines mehrteiligen Modifikators und dessen Bezugsbereich prüfen. |
| [pilin][tp-pilin] | Teilweise | [Gefühl](Lexikon.md:4512), Bestand; [Sensorik](Lexikon.md:2916), Bestand; [Herz / Pumpe](Lexikon.md:8346), Kandidat | Emotion und körperliches Spüren getrennt angelegt; Herzmetapher und umfassendes Erleben noch prüfen. |
| [pimeja][tp-pimeja] | Unklar | [Licht](Lexikon.md:2948); [Farbe](Lexikon.md:2981) | Dunkelheit angelegt; Schwarz/Violett/Braun sowie fehlende Beleuchtung nicht allein durch geringe Helligkeit vollständig unterschieden. |
| [pini][tp-pini] | Ungeprüft | [Ende](Lexikon.md:1969); [Verschluss](Lexikon.md:8536); [Zeitpunkt](Lexikon.md:5899) | Beenden, Verhindern, Ausschalten, Vergangenheit und Rand/Abschluss vergleichen. |
| [pipi][tp-pipi] | Teilweise | [Insekt](Lexikon.md:7657); [Spinnentier](Lexikon.md:7667), bestätigte Kerne | Insekten und Spinnentiere belegt; weitere kleine kriechende Tiere noch gegen Gruppenbestand prüfen. |
| [poka][tp-poka] | Teilweise | [Seitliches](Lexikon.md:6264), Kandidat; [Ort](Lexikon.md:5774) | Seite belegt; Hüfte und allgemeine Nähe/Umgebung noch nicht konkret belegt. |
| [poki][tp-poki] | Teilweise | [Gefäß](Lexikon.md:8779), Bestand; [Tasche / Sack](Lexikon.md:8783) | Körperliche Behälter belegt; Ordner einschließlich abstrakter/digitaler Ablage noch prüfen. |
| [pona][tp-pona] | Ungeprüft | [Qualität](Lexikon.md:1836); [Funktion](Lexikon.md:5170); [Gefühl](Lexikon.md:4512) | Allgemeine positive Bewertung, Freundlichkeit, Nützlichkeit und Friedlichkeit vergleichen. |
| [pu][tp-pu] | Offen | [Dokument](Lexikon.md:1410); [Tätigkeit](Lexikon.md:4911) | Umgang mit dem konkret benannten Toki-Pona-Buch noch nicht konstruktiv belegt; eher Ausdrucksaufgabe als Anlass für einen neuen Kern. |
| [sama][tp-sama] | Ungeprüft | [Identität](Lexikon.md:6323); [Parallelzweig / Geschwister](Lexikon.md:208); [Abgrenzung](Lexikon.md:996) | Gleichheit, Ähnlichkeit, Ebenbürtigkeit und Gegenseitigkeit unterscheiden. |
| [seli][tp-seli] | Ungeprüft | [Temperatur](Lexikon.md:3336); [Feuer](Lexikon.md:3718) | Wärme, Feuer und Brennen vergleichen. |
| [selo][tp-selo] | Ungeprüft | [Schale](Lexikon.md:8644); [Kruste](Lexikon.md:9813); [Schicht](Lexikon.md:9941); [Konfiguration](Lexikon.md:6084) | Außenschicht von äußerer Form/Grenze unterscheiden. |
| [seme][tp-seme] | Ungeprüft | [Fragebezug](Lexikon.md:4193); [Fragesyntax](Lexikon.md:4012) | Fehlende Information und Fragegeltung konkret prüfen. |
| [sewi][tp-sewi] | Teilweise | [Oberes](Lexikon.md:6204), Kandidat; [Himmel](Lexikon.md:9431) | Oben/Himmel belegt; Göttlichkeit, Heiligkeit, Übernatürlichkeit und herausragende Wirkung noch nicht belegt. |
| [sijelo][tp-sijelo] | Ungeprüft | [Körper](Lexikon.md:7386); [Rumpf](Lexikon.md:7986); [Zustand](Lexikon.md:5003); [Konfiguration](Lexikon.md:6084) | Körper, Form, körperlicher Zustand und Substanz vergleichen. |
| [sike][tp-sike] | Ungeprüft | [Ring](Lexikon.md:9977); [Kugel](Lexikon.md:10007); [Rad](Lexikon.md:9155); [Spirale](Lexikon.md:10045); [Regelmäßigkeit](Lexikon.md:6803) | Runde Formen sowie Zyklus/Wiederholung vergleichen. |
| [sin][tp-sin] | Ungeprüft | [Beginn](Lexikon.md:1943); [Entwicklung](Lexikon.md:4851); [Wiederholungsfragen](Lexikon.md:997) | Neuheit und Frische gegenüber Aktualisierung und Wiederholung prüfen. |
| [sina][tp-sina] | Ungeprüft | [Du](Lexikon.md:4149); [Pluralansätze](Lexikon.md:4125) | Einzelne und mehrere Angesprochene vergleichen. |
| [sinpin][tp-sinpin] | Teilweise | [Vorderes](Lexikon.md:6234), Kandidat; [Wand](Lexikon.md:10093); [Gesicht](Lexikon.md:8104) | Vorderseite belegt; aufrechte Fläche einschließlich Tafel und Gesicht noch im Einzelnen vergleichen. |
| [sitelen][tp-sitelen] | Ungeprüft | [Zeichen](Lexikon.md:1367); [Schrift](Lexikon.md:1434); [Bild / Abbildung](Lexikon.md:10281) | Zeichen, Darstellung, Schrift und Markierung vergleichen. |
| [soko][tp-soko] | Teilweise | [Pilz](Lexikon.md:7726), bestätigt | Pilz einschließlich Hutpilz, Schimmel und Hefe belegt; Flechte als symbiotische Lebensform noch prüfen. |
| [sona][tp-sona] | Ungeprüft | [Nachricht / Information](Lexikon.md:1512); [Wissensansätze](Lexikon.md:4326); [Fähigkeit](Lexikon.md:5236) | Information/Wissen sowie Können durch Kenntnis und Weisheit vergleichen. |
| [soweli][tp-soweli] | Ungeprüft | [Säugetier](Lexikon.md:7756); [Tier](Lexikon.md:7677) | Pelziges Tier und Landtier nicht allein mit biologischem Säugetier gleichsetzen. |
| [suli][tp-suli] | Ungeprüft | [Raumbereich](Lexikon.md:5847); [Gewicht](Lexikon.md:3172); [Fokus](Lexikon.md:1716) | Räumliche Größe von Wichtigkeit/Relevanz unterscheiden. |
| [suno][tp-suno] | Teilweise | [Licht](Lexikon.md:2948), Bestand; [Stern](Lexikon.md:9823); [Lichtquelle / Lampe](Lexikon.md:10251) | Licht/Helligkeit und Sonne im Bestand; Leuchten/Strahlen und Quellbeziehung noch prüfen. |
| [supa][tp-supa] | Teilweise | [Sitz / Unterlage](Lexikon.md:10128), Kandidat; [Podest](Lexikon.md:10136); [Boden / Sohle](Lexikon.md:10099) | Tragende Auflagefläche belegt; waagerechte Lage sowie Tisch/Teller/Bett noch vollständig vergleichen. |
| [suwi][tp-suwi] | Teilweise | [Geschmack](Lexikon.md:2896); [Geruch](Lexikon.md:2876); [Zucker](Lexikon.md:3914); [Geschmacksregister](Lexikon.md:7360) | Süßer Stoff nicht gleich süßer Geschmack; Süße, Wohlgeruch und Niedlichkeit noch ausdrücklich unterscheidbar zuordnen. |
| [tan][tp-tan] | Ungeprüft | [Ursache](Lexikon.md:4785); [Herkunftsrichtung](Lexikon.md:5953) | Kausaler und räumlicher Ursprung vergleichen. |
| [taso][tp-taso] | Ungeprüft | [Alternative](Lexikon.md:6423); [Kontrastansätze](Lexikon.md:4740) | Ausschließlichkeit sowie einschränkendes/widersprechendes Aber prüfen. |
| [tawa][tp-tawa] | Ungeprüft | [Bewegung](Lexikon.md:5574); [Zielrichtung](Lexikon.md:5987); [Meinung](Lexikon.md:4438) | Bewegung, Ziel, Begünstigter und Perspektive vergleichen. |
| [telo][tp-telo] | Abgedeckt | [Flüssigkeit](Lexikon.md:3228), Bestand mit bestätigter Wasserspeziallesart | Allgemeiner Flüssigkeitskern vorhanden; Wasser ist keine Einschränkung auf Wasser allein. |
| [tenpo][tp-tenpo] | Ungeprüft | [Zeitpunkt](Lexikon.md:5899); [Dauer](Lexikon.md:5925); [Situation](Lexikon.md:4661) | Zeitpunkt, Zeitraum, Ereignis und Situation vergleichen. |
| [toki][tp-toki] | Ungeprüft | [Übertragung](Lexikon.md:1670); [Stimme](Lexikon.md:1676); [Gedanke](Lexikon.md:4634); [Schrift](Lexikon.md:1434) | Sprechen, Denken, Gespräch, Erzählung und Sprache als System konkret zuordnen. |
| [tomo][tp-tomo] | Teilweise | [Haus / Raumhülle](Lexikon.md:10105); [Raum / Zimmer](Lexikon.md:10146), Kandidaten | Gebäude und Innenraum belegt; Zelt und andere Schutzunterkünfte gegen „größere gebaute Hülle“ prüfen. |
| [tonsi][tp-tonsi] | Offen | [Geschlecht](Lexikon.md:2724); [offene übrige Formen](Lexikon.md:2768) | Nichtbinäre Identität, Abweichung von Geschlechternormen und trans Identität nicht ausdrücklich definiert. Biologische/technische Anschlussrollen belegen diese Bedeutungen nicht. |
| [tu][tp-tu] | Ungeprüft | [Zahlansätze](Lexikon.md:6510); [Teil](Lexikon.md:6744); [Division](Lexikon.md:6620) | Zahl 2 sowie physisches Trennen/Teilen prüfen. |
| [unpa][tp-unpa] | Offen | [Geschlecht](Lexikon.md:2724); [Kopplung](Lexikon.md:1939) | Sexuelle Tätigkeit bisher nicht ausdrücklich zugeordnet. Geschlecht oder allgemeine Verbindung allein reichen als Beleg nicht aus. |
| [uta][tp-uta] | Ungeprüft | [Mund / Mündung](Lexikon.md:8158); [Lippe](Lexikon.md:8190); [Hals](Lexikon.md:8052) | Mund, Lippen, Kehle und Aufnahmeöffnung vergleichen. |
| [utala][tp-utala] | Ungeprüft | [Widerstreit / Konkurrenz / Kampf](Lexikon.md:1316); [Bemühung](Lexikon.md:1328) | Kampf, Wettbewerb, Herausforderung und Anstrengung vergleichen. |
| [walo][tp-walo] | Unklar | [Licht](Lexikon.md:2948); [Farbe](Lexikon.md:2981) | Weiß/Blässe und helle Farbtöne; hohe Helligkeit allein legt Weiß nicht fest. |
| [wan][tp-wan] | Ungeprüft | [Zahlansätze](Lexikon.md:6510); [Kopplung](Lexikon.md:1939); [Gemisch](Lexikon.md:3998) | Zahl 1, Einzahl, Vereinigung und Mischung vergleichen. |
| [waso][tp-waso] | Ungeprüft | [Vogel](Lexikon.md:7770); [Flügel](Lexikon.md:8276); [Tier](Lexikon.md:7677) | Auch geflügelte/fliegende Tiere außerhalb der Vogelgruppe berücksichtigen. |
| [wawa][tp-wawa] | Ungeprüft | [Kraft](Lexikon.md:3115); [physikalische Größen](Lexikon.md:3035); [Gefühl](Lexikon.md:4512) | Kraft, Energie und Intensität gegenüber Selbstvertrauen und beeindruckender Wirkung vergleichen. |
| [weka][tp-weka] | Ungeprüft | [Ort](Lexikon.md:5774); [Äußeres](Lexikon.md:6184); [Bewegungsansätze](Lexikon.md:5591) | Abwesenheit und Entfernung sowie Entfernen/Loswerden unterscheiden. |
| [wile][tp-wile] | Ungeprüft | [Wunsch](Lexikon.md:2098); [Absicht](Lexikon.md:5252); [Modalitätsgrenzen](Regeln.md:250) | Wollen und Wunsch gegenüber Bedarf/Notwendigkeit vergleichen. |

## Bisherige Prüfung

Das ausgewählte Remote-Inventar wurde vollständig erfasst. Der erste semantische Durchgang umfasst nur die Zeilen mit einem anderen Status als **ungeprüft**: jeweils Abgleich der Linku-Definition mit den genannten Stellen; bei offenen Punkten zusätzlich gezielte Stichwortsuche im Lexikon. Die übrigen Zuordnungen sind Suchansätze aus der Abschnittsstruktur, keine geprüften Deckungsnachweise. Keine vollständige Satzprüfung und keine neuen Lexikoneinträge in diesem Durchgang.

Kontrollen: Die 131 Tabellenwörter stimmen mit der Auswahl aus dem Remote-Commit überein; keine fehlenden, zusätzlichen oder doppelten Wörter. Alle Quellenverweise sind aufgelöst, alle lokalen Zeilenangaben liegen innerhalb der genannten Dateien. Die SHA-256-Prüfsummen von Lexikon und Regeln sind vor und nach der Arbeit identisch. Diese technischen Kontrollen ersetzen keine semantische Einzelprüfung der 81 ungeprüften Zeilen.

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
