# Quo Vadimus — „Wohin gehen wir."

**Deutsch** · [English](./README.en.md)

Quo Vadimus ist eine interaktive Karte möglicher gesellschaftlicher Entwicklungen. Jede gerichtete Kante erklärt, über welchen Mechanismus eine Veränderung auf eine andere Größe wirken könnte. Das Vorzeichen zeigt, ob die Zielgröße dabei steigt oder fällt. Die Farbe bezeichnet die Einschätzung der Evidenz oder eine rechnerische Definition.

Die überarbeitete **V0.5** umfasst 62 Knoten und 135 signierte Kanten. 99 Kanten tragen einen Quellenhinweis. Im Versionsmenü sind V0 bis V0.4 weiterhin abrufbar. Die Karte funktioniert auch als lokale HTML-Datei. [Karte öffnen](https://3lc4pt41n.github.io/quo-vadimus/quo-vadimus.html) · [HTML-Datei](./quo-vadimus.html)

## Was das System untersucht

Automation und medizinischer Fortschritt können Wohlstand schaffen. Ob ein Haushalt davon profitiert, hängt unter anderem von Beschäftigung, Eigentum und Sozialpolitik ab. Steigen gleichzeitig die Wohnkosten oder wird das Einkommen unsicher, kann die gefühlte Sicherheit trotz wachsender Wirtschaftsleistung sinken. Die Karte fragt, unter welchen Bedingungen solche Erfahrungen Solidarität, politische Entscheidungen und internationale Zusammenarbeit verändern.

## Vergleichsfall Frankreich und Deutschland

Ende 2025 lag die Staatsschuldenquote in Frankreich bei 115,7 % des BIP, in Deutschland bei 62,8 %. Der Vergleichsfall zeigt, über welche Entscheidungen französischer Haushaltsdruck über die Grenze wirken kann. [Vergleichsfall in der Karte öffnen](./quo-vadimus.html#case=FR-DE) · [Eurostat, Haushaltsdaten 2025](https://ec.europa.eu/eurostat/en/web/products-euro-indicators/w/2-21102026-ap)

- **Nachfrage und deutsche Exporte.** Kürzt Frankreich Ausgaben für Güter mit hohem Importanteil, können deutsche Anbieter weniger Aufträge erhalten. 2025 lieferte Deutschland Waren im Wert von 118,8 Mrd. Euro nach Frankreich. Wie viele Bestellungen durch eine bestimmte Kürzung ausfallen, bleibt offen. [Destatis, Warenhandel nach Ländern](https://genesis.destatis.de/datenbank/online/statistic/51000/table/51000-0003)
- **Gemeinsame Investitionen.** Fehlt der französischen Seite Geld für ihren Projektanteil, kann sich der Bau verzögern. Ein EU-Zuschuss kann die Finanzierung erleichtern. Die Eurométropole de Strasbourg und die Stadt Kehl trugen die Verlängerung der Tramlinie D über den Rhein. Interreg IV steuerte 2 Mio. Euro bei. Die Strecke bis zum Kehler Bahnhof wurde am 28. April 2017 eröffnet. [Rechnungshof Grand Est, Abschnitt 4.4.1](https://www.ccomptes.fr/sites/default/files/2023-10/GER202018.pdf#page=18)

**TARGET als Indikator.** Am 31. Oktober 2026 betrug die Nettoposition gegenüber der EZB für die Bundesbank +1.050,4 Mrd. Euro und für die Banque de France −222,7 Mrd. Euro. Die Salden entstehen aus Zahlungen im gesamten System und lassen sich keinem einzelnen Länderpaar zuordnen. Zur Einordnung möglicher Finanzspannungen sind auch Einlagenbewegungen, Renditeaufschläge und geldpolitische Geschäfte relevant. [EZB-Monatsdaten für beide Länder](https://data-api.ecb.europa.eu/service/data/TGB/M.DE+FR.N.A094T.U2.EUR.E?startPeriod=2026-10&endPeriod=2026-10&format=csvdata) · [EZB zur Interpretation](https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/target-balances.de.html)

## Wie viel kommt bei wem an?

Die Karte unterscheidet drei Größen, bezogen auf dieselbe Region, Periode und Bevölkerungsgruppe, beispielsweise die unteren 90 Prozent nach Einkommen.

| Größe | Bedeutung |
| --- | --- |
| `SURP` · Überschuss | Wie viel zusätzlicher realer Ertrag steht insgesamt zur Verteilung? |
| `DIST` · Anteil | Welcher Anteil dieses Ertrags fließt der betrachteten Gruppe zu? |
| `GAIN` · Materieller Zugewinn | Welcher reale Betrag kommt bei der Gruppe an? Er ergibt sich aus Überschuss mal Anteil. |

Erhält die Gruppe 20 Prozent von 100 Einheiten, kommen 20 Einheiten bei ihr an. Wächst der Überschuss auf 150, erhält sie beim gleichen Anteil 30. Erhält sie weiterhin 20, fällt ihr Anteil auf rund 13 Prozent. Die beiden Pfeile von `SURP` und `DIST` zu `GAIN` sind deshalb als **Definition** gekennzeichnet. Für den nächsten Schritt (`GAIN → SEC`) liefern Experimente mit regelmäßigen Geldzahlungen Hinweise darauf, wie sich Empfänger finanziell einschätzen.

Der Verteilungsregler variiert `DIST` bei gleichbleibendem Gesamtüberschuss. Marktmacht, Belegschaftseigentum und internationale Koordination können den Anteil beeinflussen. Sie lassen sich über ihre Knoten untersuchen. Bei der Absicherung lohnt eine weitere Unterscheidung. `PRESS` steht für den politischen Druck, etwas zu tun. `Dp` steigt, wenn finanzierte Maßnahmen die Haushalte tatsächlich erreichen.

## Die Karte ausprobieren

1. Wähle einen Knoten über die Suche oder direkt auf der Karte. **Ursachen** und **Folgen** zeigen, welche Größen mit ihm verbunden sind. Eine Kante öffnet den Mechanismus und vorhandene Quellenangaben.
2. Öffne **Analyse** und stell den Verteilungsgrad auf **breiter verteilt** oder **stärker konzentriert**. Wähle unter **Wirkung auf** zum Beispiel die umgesetzte Absicherung (`Dp`). Über **Mechanismen lesen** kannst du jeden Schritt nachvollziehen, über **Auf der Karte zeigen** den jeweiligen Pfad verfolgen.
3. Probiere einen Filter aus. Jeder berücksichtigte Pfad besucht einen Knoten höchstens einmal. Je möglicher Wirkungsrichtung zeigt die Karte ein kürzestes Beispiel. Sind sowohl ↑ als auch ↓ möglich, bleibt die Nettowirkung offen. Auch bei einer einzigen angezeigten Richtung lassen sich Stärke, Zeitpunkt und Wahrscheinlichkeit daraus nicht bestimmen.

## Rückkopplungen und Gegenkräfte

Die **Utopie-Route** verfolgt, wie ein breiter verteilter Überschuss materielle Gewinne und gefühlte Sicherheit erhöhen könnte. Wenn sich der Kreis der Solidarität weitet, kann das gemeinsame Regeln und soziale Absicherung erleichtern. Die **Dystopie-Route** verfolgt, wie konzentrierte Gewinne mit prekärer Beschäftigung, sozialer Erosion und politischer Abschottung zusammenwirken könnten.

Die aktuelle Karte enthält **179 einfache gerichtete Zyklen**. Bei 148 ergibt das Produkt der Vorzeichen eine verstärkende Rückkopplung, bei 31 eine balancierende. Das beschreibt die Verbindungen. Für Aussagen über stabile Zustände, Kippschwellen oder dauerhafte Schwingungen bräuchte das Modell unter anderem Wirkungsstärken und Verzögerungen. Die gegenläufigen Mechanismen lassen sich schon auf der Karte prüfen. So kann Arbeitskräfteknappheit die Verdrängung durch Automation dämpfen, während der berufliche Einstieg für einzelne Gruppen schwieriger wird.

## Zwei Wirkungsannahmen im Quellencheck

- **Staatsschulden und Wachstumsdruck (`S4 → WZ`).** Ein höherer effektiver Zins als das nominale BIP-Wachstum erschwert die Stabilisierung der Schuldenquote. Ein hinreichender Primärüberschuss, also höhere Einnahmen als Ausgaben vor Zinsen, kann die Quote dennoch stabilisieren. Italien gab 2021 in seinem Finanzplan Wachstum durch Investitionen und Reformen ausdrücklich Vorrang, um seine Schuldenquote zu senken. Damit ist die politische Reaktion für diesen Fall belegt. [Italienischer Finanzplan, S. V](https://www.dt.mef.gov.it/export/sites/sitodt/modules/documenti_it/analisi_progammazione/documenti_programmatici/nadef_2021/NADEF_2021.pdf#page=7) · [IWF, Schuldendynamik, S. 53](https://www.imf.org/external/np/pp/eng/2013/050913.pdf#page=53)
- **KI und Berufseinstieg (`A → ENT`).** Die Dallas Fed beobachtet bei jungen Menschen in den USA geringere Zugänge zu stark KI-exponierten Tätigkeiten. Wie viel davon die Automatisierung von Junioraufgaben erklärt, bleibt offen. Dieser Mechanismus ist als plausibel eingestuft. [Untersuchung der Dallas Fed](https://www.dallasfed.org/research/economics/2026/0106)

## Quellenprüfung zu Wachstumsdruck, Wirtschaftswachstum und ökologischer Degeneration

Die fünfte Prüfung umfasste alle zwölf zuvor plausiblen Kanten am politischen Druck, die Schuldenquote durch Wachstum zu stabilisieren (`WZ`), am tatsächlichen realen BIP-Wachstum (`GROW`) oder an der ökologischen Degeneration (`ECO`). Sieben Kanten erhielten erstmals eine Quellenangabe. Wo es für den Befund entscheidend ist, nennen die Kantentexte Wachstumsmaß, Zeitraum und Region.

| Einstufung | Anzahl | Kanten |
| --- | ---: | --- |
| Belegt im beschriebenen Fall | 5 | `S4→WZ`, `ECO→GROW`, `R→ECO`, `FIN→GROW`, `CYBER→GROW` |
| Plausibel | 6 | `AUT→GROW`, `GROW→SEC`, `GROW→R`, `GROW→C`, `ECO→SEC`, `GROW→FIN` |
| Umstritten | 1 | `DEM→GROW` |

**Wann ein Umweltschaden die Produktion bremst.** Fielen die heißesten fünf Tage des Jahres außergewöhnlich heiß aus, wuchs in warmen Regionen das reale BIP je Einwohner im selben Jahr langsamer. In manchen kalten Regionen war die kurzfristige Wirkung positiv. Den Anteil der menschengemachten Erwärmung an diesen Extremen schätzten die Forschenden mit Klimamodellen. Die gemessene Wachstumswirkung gilt für Hitze unter den jeweiligen örtlichen Bedingungen. [Callahan und Mankin, Abb. 1–3](https://ccallahan45.github.io/pdfs/Callahan-and-Mankin-SciAdv-2022.pdf#page=2) · [Dell, Jones und Olken, Tabelle 2](https://economics.mit.edu/sites/default/files/publications/120626%20Climate%20Published.pdf#page=2)

**Was nach einer Kreditklemme bleibt.** Das reale BIP wuchs 2009 und 2010 in deutschen Kreisen langsamer, die stärker von den Kreditkürzungen der Commerzbank betroffen waren. Danach glichen sich die Wachstumsraten wieder an. Der Rückstand beim Produktionsniveau bestand bis 2012. Damit ist die Wirkung der Kreditklemme auf das regionale Wachstum belegt. Die Gegenrichtung, in der Wachstum selbst finanzielle Verwundbarkeit erzeugt, bleibt plausibel. [Deutsche Kreisstudie, Abb. 6](https://kilianhuber.github.io/website/huber_bank_crisis.pdf#page=21) · [Internationaler Vergleich von Kreditbooms](https://www.nber.org/system/files/working_papers/w18379/w18379.pdf#page=22)

## Quellenprüfung zu Standortwettbewerb, Haushaltsdruck und sozialer Absicherung

Die vierte Prüfung umfasste alle 16 zuvor plausiblen Kanten rund um Standortwettbewerb (`LK`), Finanzierungsdruck im Staatshaushalt (`FS`) und soziale Absicherung. Die Karte unterscheidet den politischen Druck für eine Reform (`PRESS`), ihre Finanzierbarkeit bei erhaltener Wettbewerbsfähigkeit (`T2`), die bei Haushalten ankommenden Leistungen (`Dp`) und deren Schutz vor finanziellen Belastungen (`SPROT`). Sechs Kanten erhielten erstmals eine Quellenangabe.

| Einstufung | Anzahl | Kanten |
| --- | ---: | --- |
| Belegt im beschriebenen Fall | 6 | `PRESS→Dp`, `T3→LK`, `FS→C`, `FS→SPROT`, `C→FS`, `MERC→LK` |
| Plausibel | 8 | `C→PRESS`, `T2→Dp`, `S2→LK`, `LK→Dp`, `LK→DIST`, `E→LK`, `S4→FS`, `D→PRESS` |
| Umstritten | 1 | `S2→FS` |
| Spekulativ | 1 | `P→LK` |

**Wann Standortwettbewerb eine Entscheidung beeinflusst.** Für die Erweiterung eines Batteriewerks verglich LG Chem Standorte in Polen und China. Anhand der Firmenunterlagen und eines Förderangebots für den chinesischen Standort stellte die EU-Kommission fest, dass die polnische Beihilfe die Standortwahl beeinflusste. Das belegt `MERC→LK` für diesen Förderwettbewerb. Bei `LK→Dp` reicht die Evidenz weniger weit. Unter US-Countys mit hoher Zinslast gaben die Gewinner eines subventionierten Firmenprojekts danach pro Kopf weniger für Gesundheit und Sozialhilfe aus, als der Vergleich mit den unterlegenen Bewerbern erwarten ließ. Ob einzelne Haushalte dadurch weniger Leistungen erhielten, bleibt offen. [Kommissionsbeschluss, Rn. 65–77](https://publications.europa.eu/resource/cellar/161da0ac-91a0-11ef-a130-01aa75ed71a1.0006.01/DOC_1#page=12) · [US-Studie, Tabelle 10](https://www.aeaweb.org/conference/2022/preliminary/paper/r8fiHAhR#page=64)

**Wie Haushaltsdruck die Absicherung schwächen kann.** Tennessee schränkte 2005 den Zugang zu TennCare ein, weil der Bundesstaat die Krankenversicherung in ihrer damaligen Form nicht mehr finanzieren konnte. In stärker von den Kürzungen betroffenen Bezirken sank die Bonität der untersuchten Erwachsenen anschließend deutlicher. Das stützt `FS→SPROT` für den finanziellen Schutz durch dieses Programm. [Programmunterlagen aus Tennessee](https://www.medicaid.gov/Medicaid-CHIP-Program-Information/By-Topics/Waivers/1115/downloads/tn/TennCare-II/tn-tenncare-ii-pending-app-ext-req-12222015.pdf#page=19) · [Studie mit Kreditregisterdaten](https://fraser.stlouisfed.org/files/docs/historical/frbatl/wp/frbatl_wp_2017-06a.pdf#page=30)

**Wann aus einer Forderung eine Leistung wird.** In Idaho stimmten 2018 bei einem verbindlichen Volksentscheid 60,6 % für den Ausbau von Medicaid. Über diese Erweiterung waren im Dezember 2023 rund 94.600 Menschen krankenversichert. Das belegt `PRESS→Dp` für ein Verfahren, in dem die Bevölkerung die Reform selbst beschließen konnte. Ob die Versicherten dadurch finanziell weniger belastet waren, ist eine eigene Frage, die in der Karte zu `SPROT` gehört. [Amtliches Abstimmungsergebnis](https://canvass.sos.idaho.gov/eng/ballot_questions/view/5913/) · [Versichertenzahlen der Gesundheitsbehörde](https://healthandwelfare.idaho.gov/dhw-voice/dhw-director-dave-jeppesen-helping-implement-medicaid-expansion-was-one-my-first-and)

## Quellenprüfung zu Präkarisierung, Radikalisierung und Renationalisierung

Die dritte Prüfung erfasste alle 27 zuvor plausiblen Kanten, die bei unsicherer Beschäftigung oder unsicherem Einkommen (`C`), politischer Radikalisierung (`D`) oder Renationalisierung (`E`) beginnen oder enden. Bei 16 Kanten kam erstmals eine Quellenangabe hinzu. Bei jeder Kante steht, ob die Studie einzelne Menschen, Betriebe oder politische Entscheidungen untersuchte. Die Tabelle dokumentiert den Stand nach der dritten Prüfung.

| Einstufung | Anzahl | Kanten |
| --- | ---: | --- |
| Belegt im beschriebenen Fall | 5 | `Bw→C`, `Dp→C`, `C→SOZ`, `ADL→C`, `FIN→C` |
| Plausibel | 18 | `Bs→C`, `C→D`, `C→PRESS`, `D→E`, `E→C`, `T1→C`, `J→C`, `E→LK`, `P→E`, `C→SEC`, `GROW→C`, `FS→C`, `TRUST→D`, `C→FS`, `D→PRESS`, `ENT→C`, `MERC→C`, `MERC→E` |
| Umstritten | 3 | `SOZ→D`, `DIST→C`, `VAC→C` |
| Spekulativ | 1 | `P→D` |

**Die politische Rückkopplung.** Nach einem Arbeitsplatzverlust ordneten sich Befragte in den Niederlanden im Durchschnitt etwas weiter links ein. Ob sich eine Person damit einem politischen Rand nähert, hängt von ihrer Ausgangsposition ab. Beim Brexit ist der Austritt selbst dokumentiert. Welchen Anteil eine Radikalisierung daran hatte, bleibt offen. Alle drei Kanten der Schleife `C→D→E→C` bleiben plausibel. [Niederländische Panelstudie](https://eprints.lse.ac.uk/114285/1/Wiertz_Rodon_SER_2019_Political_Ideology_in_the_Face_of_Job_Loss_and_Unemployment.pdf#page=2) · [EU–UK-Austrittsabkommen](https://commission.europa.eu/strategy-and-policy/relations-united-kingdom/eu-uk-withdrawal-agreement_en)

**Warum `DIST→C` jetzt umstritten ist.** In Stockton schwankte das monatliche Einkommen mit einem festen Zuschuss im ersten Jahr relativ zu seinem Mittelwert weniger. In Frankreich erhöhte eine Gewinnbeteiligung die Gesamtvergütung geringer Qualifizierter. Bei den Beschäftigten der untersuchten Großbetriebe schwankte das Wachstum der Gesamtvergütung einschließlich Gewinnanteil etwas stärker als das Wachstum der Löhne allein. Wie regelmäßig das Geld ankommt, ist für die Sicherheit ebenso relevant wie die Höhe des Gruppenanteils. [Stockton-Experiment](https://link.springer.com/article/10.1007/s11524-023-00723-0) · [Französische Gewinnbeteiligung, Abschnitt 6.2](https://www.nber.org/system/files/working_papers/w31804/w31804.pdf#page=35)

## Quellenprüfung zu Verteilung, Zugewinn und Sicherheit

Die zweite Prüfung umfasste alle 25 zuvor plausiblen Kanten, die am Verteilungsgrad (`DIST`), am materiellen Zugewinn (`GAIN`) oder an der wahrgenommenen Sicherheit (`SEC`) beginnen oder enden. Bei 18 kam erstmals eine Quellenangabe hinzu. Nach dieser Prüfung zeigte der Filter „belegt“ insgesamt sieben Kanten. Die Tabelle gibt den damaligen Stand wieder. Die beiden rechnerischen Eingänge in `GAIN` sind weiterhin als Definition gekennzeichnet.

| Einstufung | Anzahl | Kanten |
| --- | ---: | --- |
| Belegt im beschriebenen Fall | 2 | `GAIN→SEC`, `SPROT→SEC` |
| Plausibel | 16 | `S2→DIST`, `LK→DIST`, `C→SEC`, `GROW→SEC`, `ECO→SEC`, `DIST→SOZ`, `MED→SEC`, `DIST→C`, `SEC→TRUST`, `MPWR→DIST`, `ADL→DIST`, `FUND→DIST`, `OWN→DIST`, `VAC→DIST`, `FIN→SEC`, `CYBER→SEC` |
| Umstritten | 2 | `SEC→P`, `AUT→SEC` |
| Spekulativ | 5 | `ORD→DIST`, `WZ→DIST`, `SOZ→SEC`, `EDU→DIST`, `Au→DIST` |

**Was bei einem Haushalt ankommt.** In einem randomisierten Versuch in zwei US-Bundesstaaten schätzten Menschen mit höheren monatlichen Zahlungen ihre finanzielle Lage zeitweise besser ein. In Stockton fühlten sich Empfänger vor der Pandemie eher in der Lage, eine unerwartete Ausgabe von 400 Dollar zu tragen. In späteren Befragungen war der Unterschied statistisch nicht mehr nachweisbar. Das stützt `GAIN→SEC` für Geld, das die untersuchten Haushalte tatsächlich erhielten. [Bartik et al., Tabelle 10](https://www.nber.org/system/files/working_papers/w32784/w32784.pdf#page=61) · [West und Castro, Tabellen 6 und 7](https://link.springer.com/article/10.1007/s11524-023-00723-0#Tab6)

**Welchen Anteil eine Gruppe erhält.** Im US-Programm WorkAdvance stieg der Durchschnittsverdienst der Teilnehmenden. Für `ADL→DIST` müsste man zudem wissen, wie viel zusätzlicher realer Ertrag insgesamt entstand und wie viel davon der vorab festgelegten Haushaltsgruppe zufloss. Die Kante bleibt plausibel. [WorkAdvance-Langzeitstudie](https://www.mdrc.org/work/publications/long-term-effects-sectoral-advancement-strategy)

**Wie weit Solidarität reicht.** Für `SEC→P` hängt der Befund davon ab, welche Gruppen man vergleicht. In einem Feldexperiment mit thailändischen Reisbauern führte die finanziell knappere Zeit vor der Ernte zu keiner stärkeren Bevorzugung des eigenen Dorfes in Kooperationsspielen. Ob finanzielle Sicherheit die Solidarität generell ausweitet, ist daher als umstritten eingestuft. [Boonmanunt und Meier, Feldexperiment](https://docs.iza.org/dp12919.pdf#page=15)

## Erste Quellenprüfung der 19 ursprünglich als „belegt“ markierten Kanten

Die Prüfung umfasste alle 19 Kanten, die vor der ersten Quellenprüfung als „belegt“ eingestuft waren. Alle 19 verweisen jetzt auf Primärquellen. Damals trugen die Quellen bei fünf Kanten die Wirkungsrichtung im beschriebenen Fall. Bei 13 blieb ein wesentlicher Übergang eine Annahme. Bei einer Kante war die Richtung offen. Der jeweilige Kantentext nennt Befund, Geltungsbereich und offene Frage.

| Bereich | Belegt im beschriebenen Fall | Auf plausibel herabgestuft |
| --- | --- | --- |
| Beschäftigung, soziale Lage und Politik | Wohnungsunsicherheit → gefühlte Sicherheit (`HOU→SEC`) | `Bs→C`, `C→D`, `D→E`, `C→SOZ` |
| Steuern, Staatsfinanzen und Demografie | Abgaben → Arbeitskosten (`S2→L`), Haushaltsdruck → umgesetzte Absicherung (`FS→Dp`) | `LK→Dp`, `S4→FS`, `DEM→S4`, `DEM→VAC` |
| Ressourcen und Umwelt | Subventionierter Pumpstrom → Grundwasserentnahme (`S2→R`) | `R→ECO` |
| Marktmacht und internationale Beziehungen | Machtpolitik → Einsatz von Exportkontrollen in Verhandlungen (`G→CHOKE`) | `MPWR→DIST`, `G→ORD`, `G→MERC`, `MERC→C` |

Bei der Wohnungsunsicherheit stützt sich die Einstufung auf ein konkretes Experiment. US-Familien in Notunterkünften, die per Los Vorrang für einen langfristigen Mietzuschuss erhielten, berichteten später von geringerem finanziellem Stress. Bei der Verteilung liegt die Grenze an anderer Stelle. Branchenstudien messen eine sinkende Lohnquote bei steigender Konzentration. Welcher Anteil des Überschusses nach Steuern und Transfers einzelnen Haushaltsgruppen zufließt, bleibt damit offen. [Family Options Study, Tabelle 3-12](https://www.abtglobal.com/sites/default/files/2024-09/Family-Options-Study-Full-Report.pdf#page=77) · [Autor et al. zur Lohnquote](https://www.ddorn.net/papers/ADKPV-SuperstarFirms.pdf)

**Umstritten** ist der Pfeil von der internationalen Machtordnung zur autokratischen Machtkonzentration (`ORD→SYS`). Historische Machtverschiebungen gingen sowohl mit demokratischen Übergängen als auch mit autoritären Wellen einher. Der Pluspfeil zeigt hier einen möglichen Verlauf. [Gunitsky, From Shocks to Waves](https://doi.org/10.1017/S0020818314000113)

## Empirische Mediatoren (Evidenz-Schicht)

Messbare Größen machen einzelne Annahmen überprüfbar. Dazu gehören die Belastung durch Wohnkosten (`HOU`), institutionelles Vertrauen (`TRUST`), Marktmacht (`MPWR`), die Wirksamkeit sozialer Sicherung (`SPROT`), Zugang zu Weiterbildung (`ADL`) und Arbeitskräfteknappheit (`VAC`). Zu den Verbindungen dieser Größen sind unter anderem Studien von Eurofound und OECD im Detailfenster der Karte hinterlegt.

## Versionsgeschichte

Die folgenden Abschnitte halten die Entwicklung der damaligen Szenarien fest. Einzelne frühere Kanten, Bezeichnungen und empirische Einschätzungen wurden in der überarbeiteten V0.5 präzisiert.

### V0.1 — was Schleifen-Zensus und Reddit-Diskussion ergänzt haben

Die erste Außenrunde ([r/SocialDemocracy](https://www.reddit.com/r/SocialDemocracy/comments/1u19nlw/)) und eine maschinelle Strukturanalyse haben die Karte an fünf Stellen verändert:

**Verstärkende Rückkopplung.** Der Schleifen-Zensus ergab in V0.1 178 einfache Zyklen, davon 148 verstärkende. Im damaligen Graphen verband `LK→DIST→SEC→P→LK` den Standortwettbewerb mit Verteilung und Sicherheit. Heute führt der materielle Wirkungspfad über `GAIN`. Ob mehrere stabile Zustände entstehen, lässt sich aus dieser Schleife allein nicht ableiten.

**Der Bürgerfonds-Fork (`CFT→FUND`).** Der konkreteste neue Ausweg: eine Cashflow-Steuer mit Personalabzug im Inland — eine Robotersteuer ohne Roboterdefinition, wer automatisiert zahlt, wer beschäftigt schirmt ab — speist einen breit gestreuten Bürgerfonds mit universeller Dividende. Selbstfinanzierend (umgeht `FS`), exit-resistent (inländischer Cashflow flieht nicht), politisch gepanzert nach Alaska-Vorbild. Verbleibender Riegel: Hegemonie-Vergeltung (`ORD→CFT`, umstritten).

**Wirtschaftsdemokratie (`OWN`).** Belegschaftseigenes Kapital kann nicht fliehen — es umgeht den Standortriegel. Aber Stimme ist nicht Eigentum, und Mandate werden per Rechtsformwechsel arbitriert (SE-Flucht). Praktikabel als finanzierte Option: Vorkaufsrecht der Belegschaft, Buyout-Fonds (Marcora), Genossenschaftsbank.

**Die Bismarck-Schleife.** V0.1 ergänzte mit `D→Dp` die Hypothese, dass politische Radikalisierung Reformen zur Absicherung begünstigen kann. In der heutigen Fassung verläuft dieser Weg über den politischen Druck (`D→PRESS→Dp`). Der gegenläufige Finanzierungsweg (`C→FS`) beschreibt, wie eine brüchige Lohnbasis die Finanzierung erschwert.

**Gegenkanten & Evidenz 2026.** V0.1 nahm an, dass billigere Güter die Sicherheit erhöhen und Arbeitskräfteknappheit die Gewinne breiter verteilt. Die heutige Einordnung dieser Pfade steht im Quellencheck. V0.1 diskutierte auch den historischen Zusammenhang zwischen Massenmobilisierung und progressiver Besteuerung (`G→DIST`, Scheve/Stasavage, umstritten). Und drei „umstrittene" helle Forks sind laufende Empirie geworden: globale Mindeststeuer in Kraft (Side-by-Side-Carve-out statt Kollaps), CBAM scharf seit 1.1.2026, SAFE/Readiness 2030 von 18 Staaten gezeichnet.

### V0.2 — der Finanz-Externalitäts-Motor

Eine Außenrunde (r/wallstreetbets, Private-Credit-These) hat eine echte Lücke geschlossen: Die Karte hatte keinen Knoten für **endogene Finanzfragilität**. Kette 4 modelliert *Staats*verschuldung (g vs. r), nicht private Leverage- und Liquiditätsdynamik. Neu in V0.2: **`FIN` — kreditfinanzierte Automations-/Asset-Blase → Boom-Bust**, der **dritte Externalitäts-Motor** neben der ökologischen (`ECO`) und der sozialen (`SOZ`) Erosion. Gemeinsame Signatur: privatisierte Gewinne, sozialisierte Verluste, Rückschlag über `SEC` auf alle.

Der neue Knoten ergänzte die möglichen Produktivitätsgewinne um einen Finanzkanal. Steigende Vermögenspreise können reale Erträge vortäuschen. Eine Kreditklemme kann Investitionen, Beschäftigung und Sicherheit mindern. Neben `AUT→FIN`, `FIN→GROW−`, `FIN→SEC−`, `FIN→C+` und der umstrittenen Kante `FIN→DIST−` schloss `GROW→FIN+` die Minsky-Schleife. Ihr negatives Vorzeichenprodukt kennzeichnet eine balancierende Rückkopplung. Ob sie tatsächlich Schwingungen erzeugt, hängt unter anderem von Reaktionsstärken und Kreditlaufzeiten ab. V0.2 zählte **179 Zyklen (148 verstärkend, 31 balancierend)**.

Belegt, nicht spekuliert: IMF GFSR 2024 (fünf Vulnerabilitäten, „bad PIK" = 57 % des BDC-PIK, > 40 % negativer Cashflow) und reales Gating in Q1 2026 (Blue Owl auf 5 % gedeckelt, Blackstone +400 Mio. Eigenkapital, Cliffwater auf 7 %; Fed 6/2026 Dot-Plot auf Hike). Bewusst *nicht* zu Knoten gemacht, weil unter der Abstraktionsebene: PIK, synthetische PIK via DDTL, Private-Credit-CLOs, mark-to-model/Level-3-Opazität, Liquiditäts-Mismatch — sie leben als Detail in der `note` von `FIN`. Ebenso draußen: „schlimmer als 2008 / ab 2027" ist Timing-Spekulation, nicht verkabelt.

### V0.3 — die gebrochene Karriereleiter

V0.3 ergänzte mit `ENT` den erschwerten Berufseinstieg als möglichen KI-Effekt. Während `B` die Beschäftigung bereits etablierter Kräfte betrifft, beschreibt `ENT`, ob junge Menschen erstmals in diese Tätigkeiten gelangen. Die Fassung verband erschwerte Einstiege mit Präkarisierung (`C`), sozialer Erosion (`SOZ`) und einem kleineren Nachwuchspool für Aufsichtsrollen (`Au`). Arbeitskräfteknappheit (`VAC`) kann gegenläufig wirken.

Die heutige Karte kennzeichnet den vermuteten Automatisierungsmechanismus `A→ENT` als plausibel. Das beobachtete US-Beschäftigungsmuster und seine möglichen Ursachen sind oben im Quellencheck erläutert. `ENT` schloss keinen neuen Zyklus.

### V0.4 — die ökonomische Staatskunst eines Rivalen

Die Karte nannte die Bühne der Machtpolitik (`G` = „China/Taiwan…", `ORD` = machtbasierte Ordnung, `SYS` = Autokratie, `RES` = Rüstung/Prestige), aber nicht die *ökonomischen Waffen*. Der Riegel `LK` wurde nur *intern* getrieben (`S2`); ein externer subventionierter Rivale fehlte ganz, und der originale **Autor-China-Schock** (Importkonkurrenz → lokaler Jobkollaps) war nirgends verkabelt — `MPWR` zitiert Autor nur für *Markups*, nicht für den Handelsschock. Neu in V0.4: zwei Knoten.

**`MERC` — Subvention & Yuan-Unterbewertung (China-Schock 2.0).** Der externe Treiber von `LK` *und* `C`: `MERC→LK+` (gegen einen subventionierten Rivalen matcht kein Alleingang → der Riegel beißt härter), `MERC→C+` (Deindustrialisierung handelbarer Sektoren → Präkarisierung), `MERC→E+` (protektionistischer Backlash → Renationalisierung). Dazu ein **Leck** wie `AUT→SEC`: `MERC→SEC+ (umstritten)` — billige subventionierte Güter heben den Konsumboden, *während* sie Jobs zerstören. Die damalige Fassung führte Schätzungen zur Yuan-Unterbewertung an. Die Quellenprüfung der heutigen Karte trennt die beobachteten Handelswirkungen von der Frage, welchen Anteil Wechselkurspolitik daran hatte.

**`CHOKE` — Ressourcen-/Lieferketten-Chokepoints (seltene Erden).** Das **geopolitische Analogon zu `FIN`**: eine Drossel am hellen Überschuss-Motor. `CHOKE→AUT−` (Automation/Energiewende hängen an Magneten/Chips, die ein Rivale lizenziert → bremst den Motor an der Wurzel), `CHOKE→T3−` (Hebel statt Regeln → Koordination unmöglich), `CHOKE→ORD+` (demonstrierter Zwang verfestigt die Machtordnung) und der Gegen-Fork `CHOKE→BLOC+ (umstritten)` (kann europäische strategische Autonomie zünden — CRMA). Für den Einsatz der Exportkontrollen in den Handelsgesprächen 2025 verweist die aktuelle Kante auf die Erklärungen beider Regierungen. Die Folgen für einzelne Lieferungen hängen von den gelisteten Materialien und den erteilten Lizenzen ab.

Beide hängen an `G` und schließen keinen neuen Zyklus — der Schleifen-Zensus bleibt **179 (148 verstärkend, 31 balancierend)**. Bewusst getrennt gehalten (Preis-/Handelswaffe vs. Liefer-Waffe), wie die Karte auch `S2`/`LK`/`MPWR` trennt.

### V0.5 — digitale Fragilität (Offense-Dominanz)

Die Karte modellierte KI bisher als Arbeits- (`A→B`/`ENT`) und Überschuss-Kraft (`A→AUT`), nie als *offensive*. Neu in V0.5: **`CYBER` — digitale Fragilität**, die vierte Janus-Fläche von `A` und der **dritte Fragilitäts-Motor** neben `FIN` (finanziell) und `CHOKE` (physisch). Die map-distinkte Aussage, die keiner der anderen trägt: der gesamte helle Überschuss läuft auf einem vernetzten Software-Untergrund, und KI kippt die Offense-Defense-Balance.

Bewusst *eng* geschnitten — vier Kanten: `A→CYBER+ (umstritten)` (KI senkt die Kosten der Offensive drastisch — aber treibt zugleich die Defensive; das Netto-Vorzeichen ist der Knackpunkt), `CYBER→SEC−` (angreifbare Infrastruktur senkt die wahrgenommene Sicherheit — Motor-Signatur), `CYBER→GROW−` („Flash-Attacks" zerstören Kapital, wie `ECO`/`FIN→GROW`) und `CYBER→AUT−` (Offense-Dominanz diskontiert den Automations-Stack — digitaler Zwilling von `CHOKE→AUT`). *Nicht* verkabelt, um nicht zu verwässern: die Staatenwaffe (trägt `G`/`ORD`/`CHOKE`), Desinformation/Deepfakes (anderer Mechanismus, ggf. eigener Knoten über `TRUST`), die Finanz-Kaskade (trägt `FIN`).

Belegt, nicht Hype: Claude Mythos Preview (Anthropic, 7.4.2026) — tausende Zero-Days (271 in Firefox, 181 mit Exploit), autonom geknackte 17-Jahre-FreeBSD-Lücke, zurückgehalten weil zu mächtig; General Rudd: NSA-Classified-Systeme im autorisierten Red-Team „in Stunden, nicht Wochen" (11.6.2026). Die Offense-Defense-Balance ist laut CNAS *umstritten* — deshalb trägt `A→CYBER` das Vorzeichen-Risiko und ist ein erstklassiger „an welchem Link glaubst du nicht?"-Kandidat. `CYBER` hängt an `A` und schließt keinen neuen Zyklus — Zensus bleibt **179 (148 verstärkend, 31 balancierend)**.

## An welchem Link glaubst du nicht?

Der Widerspruch am Knoten ist der Motor. Drei Annahmen, an denen ich selbst zuerst ansetzen würde.

1. **„KI macht Jobs netto obsolet" (`A → B`, plausibel).** Historisch hat Automation Jobs umgebaut statt vernichtet (Webstuhl, ATMs → *mehr* Bankangestellte). Kippt diese Kante, bricht die erste Kette an der Wurzel.

2. **„Hoher Steuerkeil → weniger Jobs" (`L → J`, umstritten).** Deutschlands niedrige Arbeitslosigkeit trotz hoher Abgabenlast ist das lebende Gegenbeispiel. Die Beschäftigungs-Elastizität ist umkämpft.

3. **Das Substrat selbst (der enge moralische Kreis, `P`).** Wenn der Kreis sich in guten Zeiten nachweislich *weitet* (EU-Erweiterung, globale Kooperation 1990–2010), dann ist „enger Kreis" kein Naturgesetz, sondern nur der Stressmodus — und das ganze dunkle Szenario ist konditional, kein Verhängnis.

## Die Karte lesen

- **Kantenfarbe** kennzeichnet als belegt, plausibel, umstritten oder spekulativ eingestufte Mechanismen. Die Kategorie **Definition** kennzeichnet die beiden rechnerischen Eingänge in den materiellen Zugewinn (`GAIN`).
- **Vorzeichen** geben die Richtung bei einer Zunahme der Ausgangsgröße an. Ein Plus steht für eine Zunahme der Zielgröße, ein Minus für eine Abnahme. Eine gebogene Rückkante schließt eine hervorgehobene Schleife.
- **Knotensymbole** kennzeichnen unter anderem Verzweigungen (◇), mehrere zusammenlaufende Wirkungen (◎), mögliche Kipppunkte (★), eingeschränkte Handlungsmöglichkeiten (🔒) und Prämissen (⊙).

Die Modellgrößen und ihre Verbindungen stehen in den Datenobjekten `NODES` und `EDGES`. Jede Kante hat ein Vorzeichen (`pol`), einen Mechanismus in beiden Sprachen und eine Einstufung (`conf`).

---

*Quo Vadimus ist eine Frage, kein Urteil — es hält Utopie und Dystopie offen. Wenn du der Karte an einem konkreten Knoten widersprichst, hat sie ihren Zweck erfüllt.*
