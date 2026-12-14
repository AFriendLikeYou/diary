# Kandidaten für richtige Produkte

Entscheidet der Mensch. Je Eintrag: Weg, Lücke, nächster Schritt.

## 001 Token-Auflöser → Figma-Plugin „Kontrast je Modus“
- **Lücke:** Variablen-Export mit Modi gibt es schon mehrfach. Eine Kontrastprüfung aller Text/Fläche-Paare über alle Modi direkt aus Variablen habe ich nicht gefunden (eine Suche, nicht erschöpfend; nächster Lauf: figma.com/community nach „contrast variables“ durchsuchen).
- **Technik:** Plugin-API liefert Variablen und Modi; Werte je Modus über `valuesByMode` und Alias-Auflösung selbst (Hinweis aus dem Forum: `resolveForConsumer` hängt am Knoten, deshalb pro Modus selbst auflösen). Kernlogik aus Tool 001 ist schon reine Funktion und übertragbar.
- **Monetarisierung:** frei bis eine Sammlung / zwei Modi, Pro für alle Modi + Bericht beim Library-Publish.
- **Nächster Schritt:** Wettbewerb gründlich prüfen, dann Plugin-Prototyp (manifest + ui.html + code.ts).
- **Ergänzung 12.12.:** Kernlogik aus Tool 009 (Fokusring gegen alle Flächen je Modus, Vorschlag Farbton/Paar) passt als zweite Prüfung in dasselbe Plugin.

## 004 Token-Changelog → Plugin „Changelog vor dem Publish“
- **Lücke:** Figma zeigt beim Library-Update kein Vorher/Nachher für Variablen (Forum 8807, 90022). Adobes Diff-Werkzeug ist CLI und an Spectrum gebunden.
- **Technik:** Kernlogik aus Tool 004 ist reine Funktion. Offen ist, woher das Plugin den alten Stand bekommt: selbst beim letzten Publish in pluginData ablegen wäre der sichere Weg (Forum 52411 meldet veraltete Library-Daten aus der API).
- **Monetarisierung:** frei für eine Sammlung, Pro für alle Sammlungen, Modi und Export in die Publish-Beschreibung.
- **Nächster Schritt:** Wettbewerb in figma.com/community prüfen („variables changelog“, „library diff“), dann Prototyp mit Schnappschuss in pluginData.

## 006 Varianten-Lückenfinder → Figma-Plugin „Varianten-Check“
- **Lücke:** Plugins für Instanzen mit gelöschter Variante (Missing Components) und zum Erzeugen aller Kombinationen (Instancer) gibt es; einen Bericht über Lücken, Doppelte, kaputte Namen, Schreibweisen und fehlende Zustände im Component Set selbst habe ich nicht gefunden (eine Suche, nicht erschöpfend).
- **Technik:** `ComponentSetNode.componentPropertyDefinitions` und `variantProperties` je Variante; kaputte Namen erkennt man am Layernamen. Kernlogik `analyze()` aus Tool 006 ist reine Funktion und braucht nur die Namen.
- **Monetarisierung:** frei für ein Set, Pro für ganze Dateien/Libraries, gespeicherte Ausnahme-Regeln und Platzhalter-Varianten anlegen.
- **Nächster Schritt:** figma.com/community nach „variant audit“, „missing variants“ durchsuchen; dann Prototyp, der das ausgewählte Set prüft.

## 010 Token-Namen-Prüfer → Figma-Plugin „Variablen-Hygiene“
- **Lücke:** Figmas AI Variable Namer schlägt Namen vor, Code-Linter prüfen Schreibweise; eine Prüfung gegen ein Team-Vokabular (Synonyme, Kategorie-Stellung) mit Umbenennungsliste habe ich nicht gefunden (eine Suche, nicht erschöpfend). Forum 54261 (Mai 2026) ist Marktforschung eines Dritten für ein ähnliches Plugin: Wettbewerb möglich, Bedarf aber belegt.
- **Technik:** `figma.variables.getLocalVariablesAsync()` liefert Namen und `valuesByMode`; Umbenennen über `variable.name`. Achtung: Umbenennen ändert Code-Syntax und Abnehmer-Bezüge nicht automatisch, Plugin muss `codeSyntax` mitziehen und vor dem Publish warnen. Kernlogik `analyze()` aus Tool 010 ist reine Funktion.
- **Monetarisierung:** frei für Prüfung, Pro für geteilte Team-Wortliste, Umbenennen per Klick und Bericht.
- **Nächster Schritt:** figma.com/community nach „variable naming lint“ durchsuchen; Wortliste je Team als JSON-Format festlegen.

## 011 Textstil-Verdichter → Figma-Plugin „Stile zusammenlegen“
- **Lücke:** Figma kann Textstile nicht zusammenführen (Support-Antwort in Forum 34343). Sketch hat „Merge Duplicates“ mit Ähnlichkeitssuche; für Figma fand ich nur Ersetzen-Plugins und ein nicht geprüftes „Style and variable organizer“ (eine Suche, nicht erschöpfend).
- **Technik:** `figma.getLocalTextStylesAsync()` liefert Stile; Nutzung zählen über `findAll` auf Textebenen mit `textStyleId`; Umstellen per `setTextStyleIdAsync`. Grenze: Instanzen in anderen Dateien erreicht ein Plugin nur dort, wo es läuft. Kernlogik `condense()` aus Tool 011 ist reine Funktion.
- **Monetarisierung:** frei für Bericht, Pro für Umstellen per Klick und Lauf über alle Seiten.
- **Nächster Schritt:** „Style and variable organizer“ in der Community ansehen; wenn er keine Ähnlichkeitsgruppen kann, Plugin-Prototyp.
