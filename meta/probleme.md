# Probleme (Vorrat)

Jedes Problem mit Quelle und Fundtag. Status: offen / gebaut → nnn / gelöst durch …

## 2026-11-14

- **Variablen-Tabelle nicht mit aufgelösten Werten exportierbar**, Aliase bleiben verborgen.
  [Figma-Forum 49513](https://forum.figma.com/ask-the-community-7/why-are-fundamental-functional-needs-ignored-e-g-export-variables-and-values-to-csv-49513)
  (nur Suchzusammenfassung) — gebaut → 001
- **Kontrastprüfer liest keine Variablen**, man muss erst abkoppeln.
  [Figma-Forum 39887](https://forum.figma.com/share-your-feedback-26/color-contrast-checker-for-variables-and-styles-39887)
  (nur Suchzusammenfassung) — gebaut → 001
- **Tokens-Studio-Export lässt Variablen „broken“**, manuelles Neuverknüpfen nötig.
  [Figma-Forum 48922](https://forum.figma.com/ask-the-community-7/figma-variables-showing-as-broken-after-token-studio-export-48922) — offen
- **Tokens als CSS aus Dev Mode exportieren** fehlt nativ.
  [Figma-Forum 42146](https://forum.figma.com/suggest-a-feature-11/feature-request-export-tokens-as-css-in-developer-mode-42146) — offen (Teilweise gelöst durch Plugins wie PRISM Tokens, prüfen)
- **Dark-Werte in semantischer Sammlung schwer sichtbar** bei drei Token-Ebenen.
  [Figma-Forum 36407](https://forum.figma.com/ask-the-community-7/approaches-to-custom-dark-mode-palette-with-a-3-tiered-token-system-36407) — offen
- **KI-Agent schreibt trotz MCP Hex-Werte statt Tokens.**
  [DEV-Artikel](https://dev.to/karthikeyan_sridhar_ecc11/my-ai-agent-guesses-design-tokens-repeatedly-mcp-doesnt-fix-it-either-570m) — offen (Idee: Hex→Token-Ersetzer für Code)
- **Schriftschnitt und Familie als „Paar“ verursachen Fehler mit Tokens Studio.**
  [Into Design Systems](https://intodesignsystems.substack.com/p/design-tokens-are-hard-theming-gets) — offen

## 2026-11-15

- **SVG-Export schreibt feste Hex-Werte statt Variablen**, gewünscht: Variablenname mit Ersatzwert.
  [Figma-Forum 57708](https://forum.figma.com/t/svg-export-add-feature-to-export-local-variable-names-into-svg-code-with-static-color-fallback/57708), [Habr](https://habr.com/ru/articles/865078) (beide nur Suchzusammenfassung) — gebaut → 002
- **Exporte müssen nachgeputzt werden** (clip-rule/evenodd, currentColor). [levimcg.com](https://levimcg.com/blog/more-control-over-figma-svg-exports), [allsvgicons.com](https://allsvgicons.com/blog/create-export-icon-library-figma/) — gebaut → 002
- **Figmas eigenes currentColor erbt unerwartet die Textfarbe.** [latenode-Community](https://community.latenode.com/t/fixing-svg-display-issues-when-importing-from-figma-to-react/27030) — offen
- **Fluid Typography: Figma-Schriftgrößen sind fest, clamp() muss man selbst rechnen.** [DEV](https://dev.to/alexandersstudi/generating-fluid-css-clamp-functions-from-static-figma-typography-tokens-3in8) — gelöst durch u. a. [Fluid Type Scale Calculator](https://www.github.com/AleksandrHovhannisyan/fluid-type-scale-calculator), nicht bauen
- **Nur 38 % der Designsysteme weit verbreitet, Doku-Vollständigkeit stärkster Faktor** (zeroheight-Report 2026, zitiert bei [Storybook](https://storybook.js.org/blog/how-to-document-your-design-system-best-practices-tools/), Primärquelle nicht gelesen) — offen, Idee: Doku-Lückenprüfer für Komponenten

## 2026-11-21

- **Benachbarte Abstandsstufen sind per Auge kaum zu unterscheiden** (12 gegen 16), Einheitlichkeit im Team leidet.
  [designsystems.com](https://designsystems.com/space-grids-and-layouts) (nur Suchzusammenfassung) — gebaut → 003
- **Zwischenwerte außerhalb der Skala** (13, 22/14) brechen den Rhythmus. [JM Family Design System](https://webgency.github.io/design-system/foundations/anti-patterns/off-scale-spacing), zufällige Skalen bremsen die Übergabe: [UX Collective](https://uxdesign.cc/spatial-scale-design-system-168d375dcbe6) (beide nur Suchzusammenfassung) — gebaut → 003 (Skala prüfen); offen: Finder für Werte außerhalb der Skala im CSS
- **Zustände fehlen in Komponenten-Specs** (Standard ist da, Hover/Fokus/Deaktiviert werden vergessen). [Salesforce Trailhead](https://trailhead.salesforce.com/de/content/learn/modules/systems-design-with-slds/document-design-guidelines-and-specifications), Checklisten bei [Carbon](https://carbondesignsystem.com/contributing/component-checklist) und [zeroheight](https://help.zeroheight.com/hc/en-us/articles/36474209315227) (nur Suchzusammenfassung; keine Forenklage gefunden) — offen, Idee: Zustands-Checkliste je Komponente
- **Feste Hex-Werte im Code statt Tokens**, Teams bauen eigene Stylelint-Regeln. [Mozilla use-design-tokens](https://firefox-source-docs.mozilla.org/code-quality/lint/linters/stylelint-plugin-mozilla/rules/use-design-tokens.html), [MetaMask stylelint.config.js](https://www.github.com/MetaMask/metamask-extension/blob/develop/stylelint.config.js) (nur Suchzusammenfassung) — offen (Linting ist gelöst; Lücke wäre die Zuordnung Hex → nächstes eigenes Token)

## 2026-11-22

- **Kein Vorher/Nachher bei Library-Updates**, ausdrücklich auch für Variablen gewünscht; Changelogs fehlen.
  [Figma-Forum 8807](https://forum.figma.com/t/preview-of-what-changes-have-been-made-exactly-to-each-component-before-publishing-them/8807), [Figma-Forum 90022](https://forum.figma.com/t/design-system-features-publishing-reviews-change-logs-variable-analytics/90022) (nur Suchzusammenfassung) — gebaut → 004 (für Token-JSON; in Figma selbst offen)
- **Breaking Changes bei Tokens von Hand erkennen** (entfernt = Major, Veraltetes zwei Minor-Versionen behalten). [Spectrum Design Data](https://opensource.adobe.com/spectrum-design-data/spec/evolution), [Design Tokens Substack](https://designtokens.substack.com/p/how-to-manage-breaking-changes-in) (nur Suchzusammenfassung) — gebaut → 004
- **„Publish changes“ für Komponenten, die niemand angefasst hat**, Ursache nicht nachvollziehbar. [Figma-Forum 39996](https://forum.figma.com/ask-the-community-7/changes-to-library-but-we-didn-t-do-anything-39996) (nur Suchzusammenfassung) — offen (in Figma, von außen kaum lösbar)
- **Liste der geänderten Elemente unter der Publish-Beschreibung fehlt** bei den Abnehmern. [Figma-Forum 56520](https://forum.figma.com/report-a-problem-6/description-of-changes-from-library-not-showing-on-design-files-56520) (nur Suchzusammenfassung) — offen, Idee: Plugin schreibt die Liste selbst in die Beschreibung
- **Plugin-API liefert nach dem Publish veraltete Library-Variablen.** [Figma-Forum 52411](https://forum.figma.com/report-a-problem-6/figma-teamlibrary-returns-stale-library-variable-data-after-library-publish-update-52411) (nur Suchzusammenfassung) — offen, wichtig für jeden Plugin-Weg mit Library-Variablen

## 2026-11-28

- **Figma-Variablen können keine relative Zeilenhöhe** (nur Pixel; 150 % oder 1,5 nicht als Variable). [Figma-Forum 21970](https://forum.figma.com/suggest-a-feature-11/allow-percentages-for-line-height-21970) (selbst gelesen), [Tokens Studio Doku](https://docs.tokens.studio/manage-tokens/token-types/typography/line-height) (nur Suchzusammenfassung) — gebaut → 005 (Umrechnung und Übergabe; in Figma selbst offen)
- **Zwei verschiedene Prozentwerte für dieselbe Zeilenhöhe** (133 % in der Ansicht, 109 % in der Tabelle), Entwickler verwirrt. [Figma-Forum 32392](https://forum.figma.com/ask-the-community-7/line-height-problem-32392) (selbst gelesen) — gebaut → 005
- **„Auto“-Zeilenhöhe und Textbox-Höhe passen nicht zum Browser** (Auto ≠ line-height: normal, Box im Code höher). [Figma-Forum 57490](https://forum.figma.com/report-a-problem-6/text-layer-height-and-vertical-trim-do-not-map-clearly-to-browser-css-line-boxes-57490), [Figma-Forum 66344](https://forum.figma.com/t/pixels-mismatch-between-figma-dev/66344) (beide selbst gelesen) — gebaut → 005 (Hinweis „auto festlegen“); offen: echte Schriftmetrik
- **Prozent-Zeilenhöhe wird beim Branch-Merge zu Pixel** (141,1 % → 1,41 px). [Figma-Forum 14889](https://forum.figma.com/t/branch-merge-line-height-bug/14889) (nur Suchzusammenfassung) — offen (Figma-Fehler)
- **Fließende Schriftgrößen (clamp) aus festen Figma-Größen** erzeugen; Figma kann keine Schriftgröße abhängig von der Rahmenbreite. [Figma-Forum 43179](https://forum.figma.com/ask-the-community-7/fluid-font-size-based-on-frame-width-43179) (nur Suchzusammenfassung) — gelöst durch [Utopia](https://utopia.fyi) (Rechner + Plugin, laut Forumsbeitrag genutzt)
- **Fokus-Zustand fehlt am häufigsten in Komponenten**; laut Level Access häufigster Befund in ihren Design-Prüfungen, Kombinationen wie readonly + focus fehlen in öffentlichen Figma-Kits. [Nathan Curtis: The Sorry State of States](https://nathanacurtis.substack.com/p/the-sorry-state-of-states-89dd4668737e), [Karen Hawkins (Vortrag)](https://noti.st/khawk27/mtxhID) (beide nur Suchzusammenfassung) — offen, stützt die Idee „Zustands-Checkliste je Komponente“ vom 21.11.

## 2026-12-09

- **Variantennamen verlieren die Eigenschaftsnamen** („Type=Regular, State=Default“ wird zu „Regular, Default“), Figma meldet „invalid name“, Auswahlfelder zeigen einen Strich. [Figma-Forum 56226](https://forum.figma.com/report-a-problem-6/component-variant-properties-break-every-time-reproducible-bug-on-double-click-rename-56226) (Juli 2026, laut Figma behoben), [Figma-Forum 55795](https://forum.figma.com/report-a-problem-6/component-variant-layer-has-invalid-name-55795) (Ursache offen) — gebaut → 006
- **„The properties and values of this variant are conflicting“** in Abnehmer-Dateien, Ursache schwer zu finden. [Figma-Forum 51633](https://forum.figma.com/report-a-problem-6/properties-and-values-of-this-variant-are-conflicting-but-they-are-not-51633) (Lösung dort: „Repair backing component set“) — teilweise gebaut → 006 (findet echte Doppelte im Set; der Fehler in Abnehmer-Dateien selbst ist Figma-seitig)
- **Zustandskombinationen fehlen in öffentlichen Kits** (readonly + Fokus, Hover + Fehler, ausgewählt + Hover), weil alles in einer Eigenschaft steckt. [Nathan Curtis: The Sorry State of States](https://nathanacurtis.substack.com/p/the-sorry-state-of-states-89dd4668737e) (Dez. 2024, selbst gelesen über Abruf) — gebaut → 006 (Hinweis „Kombination“), erledigt auch die Idee „Zustands-Checkliste“ vom 21.11. teilweise
- **Keine Übersicht aller „Missing variant“-Fehler** nach Library-Updates, man klickt Instanzen einzeln an. [Figma-Forum 24481](https://forum.figma.com/suggest-a-feature-11/the-option-to-display-all-missing-variant-errors-24481), [Figma-Forum 18064](https://forum.figma.com/t/how-to-find-missing-main-components-and-variants/18064) — gelöst durch Plugin [Missing Components](https://www.figma.com/community/plugin/1249085341246716765/Missing-Components) (laut Forum, Plugin nicht geöffnet)
- **Verschachtelte Radien passen nicht** (innen = außen − Abstand), Frage: ein Token oder zwei? [Cloud Four](https://cloudfour.com/thinks/the-math-behind-nesting-rounded-corners/), [DEV](https://dev.to/sgbp/the-concentric-border-radius-rule-why-nested-rounded-corners-look-slightly-wrong-3hog), CSS-WG-Vorschlag [csswg-drafts#7707](https://github.com/w3c/csswg-drafts/issues/7707) (alle nur Suchzusammenfassung) — gebaut → 007 (Prüfung der Skala; Rechner für Einzelwerte gibt es schon, z. B. [Nested border radius playground](https://dev.to/madsstoumann/nested-border-radius-playground-kcl))

## 2026-12-10

- **Verschachtelte Radien: ein Token oder zwei?** innen = außen − Abstand; Cloud Four lässt offen, ob man Innen-Tokens speichert oder per calc() rechnet, DEV rät zu calc() mit `max(0px, …)`. [Cloud Four (Okt. 2022)](https://cloudfour.com/thinks/the-math-behind-nesting-rounded-corners/), [DEV](https://dev.to/sgbp/the-concentric-border-radius-rule-why-nested-rounded-corners-look-slightly-wrong-3hog) (beide selbst gelesen über Abruf) — gebaut → 007
- **CSS hat keinen Wert für passende verschachtelte Radien**, Vorschlag seit Sept. 2022 offen (rund 210 Reaktionen, Randfälle: Randbreite, ungleiche Abstände, Zwischen-Elemente). [csswg-drafts#7707](https://github.com/w3c/csswg-drafts/issues/7707) (selbst gelesen über Abruf) — gebaut → 007 (Ersatz per calc())
- **Radius vererbt sich in Figma nicht auf verschachtelte Ebenen**, wird je Ebene von Hand gesetzt. [Figma-Forum 32722](https://forum.figma.com/suggest-a-feature-11/cascade-corner-radius-setting-to-nested-layers-components-32722) (nur Suchzusammenfassung) — gelöst durch Plugins für Einzelebenen ([Nested Corners](https://figma-web.pages.dev/plugins/992062770244527699), [Corner Radius Balancer](https://figma-web.pages.dev/plugins/1518516680095681018), nur Suchzusammenfassung); Skalenprüfung → 007
- **Figma-Federanimationen („Gentle“ usw.) haben keine CSS-Entsprechung in Dev Mode**; im Forum nur eine Näherung `0.47, 0, 0.23, 1.38`, Entwickler können Steifigkeit/Dämpfung/Masse nicht übernehmen. [Figma-Forum 26763](https://forum.figma.com/ask-the-community-7/recreating-gentle-easing-using-bezier-curves-26763) (selbst gelesen über Abruf), [Figma-Forum 59456](https://forum.figma.com/t/custom-spring-values-to-cubic-bezier-values/59456) (selbst gelesen, Figma: „no such option“) — gelöst durch Feder→`linear()`-Rechner, z. B. [pqina](https://pqina.nl/blog/css-spring-animation-with-linear-easing-function/), [Motion Rosetta](https://www.raycast.com/sebastiangonzales/motion-rosetta) (nur Suchzusammenfassung); Werte der Figma-Voreinstellungen sind nirgends veröffentlicht (Hilfeartikel ohne Zahlen)
- **Was steckt hinter Figmas Kurve „Slow“?** Frage nach cubic-bezier-Werten, keine Antwort. [Figma-Forum 39821](https://forum.figma.com/ask-the-community-7/understanding-the-slow-easing-curve-in-figma-what-are-its-properties-39821) (selbst gelesen, 0 Antworten) — offen
- **Easing und Dauer als Variablen im Designsystem ordnen** (Modi „Expressive/Smooth/Standard“, enter/exit?), Figma-Variablen greifen nicht in Prototyp-Übergängen. [Figma-Forum 55873](https://forum.figma.com/ask-the-community-7/easing-and-timing-variabels-on-a-design-system-55873) (Juli 2026, selbst gelesen), [Figma-Forum 52118](https://forum.figma.com/suggest-a-feature-11/variables-for-animation-properties-52118) (nur Suchzusammenfassung) — gebaut → 008

## 2026-12-11

- **Easing und Dauer im System ordnen und benennen** (Gruppen enter/exit? Namen wie gentle-slow? „faster“ klingt nach Dauer). [Figma-Forum 55873](https://forum.figma.com/ask-the-community-7/easing-and-timing-variabels-on-a-design-system-55873) (Juli 2026, selbst gelesen über Abruf) — gebaut → 008
- **Bewegungs-Variablen nicht im Prototyping nutzbar**; laut Antwort vom 30.06.2026 gibt es sie im Figma-Motion-Paket, aber nicht für Prototypen. [Figma-Forum 52118](https://forum.figma.com/suggest-a-feature-11/variables-for-animation-properties-52118) (selbst gelesen über Abruf) — teilweise gebaut → 008 (Vorschau außerhalb von Figma); in Figma offen
- **Tokens Studio hat keine Bewegungs-Tokens** (Easing, Dauer), Wunsch seit Nov. 2023 ohne Antwort. [tokens-studio/figma-plugin#2397](https://www.github.com/tokens-studio/figma-plugin/discussions/2397) (selbst gelesen über Abruf) — teilweise gebaut → 008 (DTCG-Ausgabe)
- **DTCG: Dauer-Einheit und Zusammenspiel Dauer + Kurve ungeklärt**, Vorschlag mit Gruppen „duration“ und „transition“ als Strings. [public-design-tokens-log, Okt. 2025](https://lists.w3.org/Archives/Public/public-design-tokens-log/2025Oct/0158.html) (ein Beitrag selbst gelesen, Thread nicht) — offen
- **Feste Hex-Werte im Code dem nächsten Token zuordnen** (ΔE) — gelöst durch [hardcode-replacer](https://www.pkgstats.com/pkg:hardcode-replacer) (CLI) und für Figma „Nearest Color Finder“; Erfahrungsbericht [DEV: Consolidating colors](https://dev.to/dcwither/consolidating-colors-in-a-legacy-web-project-17n1) (alle nur Suchzusammenfassung) — nicht bauen; erledigt die Idee vom 21.11.
- **Figma schlägt beim Färben keine passende vorhandene Variable vor.** [Figma-Forum 57588 „Smart color matching“](https://forum.figma.com/suggest-a-feature-11/smart-color-matching-57588), Nachsuche nach Migration: [Figma-Forum 54277](https://forum.figma.com/chat-and-connect-27/finding-hardcoded-hex-codes-after-a-token-migration-54277) (beide nur Suchzusammenfassung) — offen (Plugin-Gebiet, Konkurrenz prüfen)

## 2026-12-12

- **Jede Fokusfarbe soll in Hell und Dunkel gegen jeden Hintergrund 3:1 erreichen**, Drupal spricht von fast 200 Farbkombinationen im Admin-Theme; gewünscht mit Testabdeckung (Kommentar #12). [drupal.org #3619933](https://www.drupal.org/node/3619933) (Aug.–Okt. 2026, selbst gelesen über Abruf) — gebaut → 009
- **Fokusring mit nur 1,97:1 Kontrast**, soll auf mindestens 3:1. [GitLab Pajamas Issue 1100](https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/issues/1100) (selbst gelesen über Abruf, Datum nicht sichtbar) — gebaut → 009
- **Vier Fokus-Tokens (innen/außen × hell/dunkel)**, und ein Ring, der auf --page-bg passt, kann auf --card-bg brechen. [Dave Rupert, Jan. 2026](https://daverupert.com/2026/01/nested-contrast-color-focus-rings/) (selbst gelesen über Abruf) — gebaut → 009 (Prüfung gegen alle Flächen, Paar-Vorschlag)
- **„Double focus ring problem“**: helle Flächen in dunklen Themes machen einen einfarbigen Ring unsichtbar; die Lösung mit Komplementärfarbe ist laut Autor keine Garantie. [Eric Bailey bei Piccalilli, Sept. 2025](https://piccalil.li/blog/taking-a-shot-at-the-double-focus-ring-problem-using-modern-css/) (selbst gelesen über Abruf) — gebaut → 009 (Paar nach C40 mit ≥ 9:1 statt Komplementärfarbe)
- **Innenliegender Ring (inset) steht im Dunkelmodus auf heller Fläche**, braucht eigene on-light/on-dark-Tokens. [Red Hat Design System: Focus indicators](https://ux.redhat.com/foundations/interactions/focus-indicators/) (selbst gelesen über Abruf) — teilweise gebaut → 009 (Komponenten-Flächen bei Abstand 0)
- **Chrome DevTools prüft Kontrast nur für die Textfarbe**, nicht für Outline oder Rahmen. [WebAIM: Contrast in DevTools](https://webaim.org/articles/contrast/devtools) (nur Suchzusammenfassung) — offen (Prüfung am fertigen DOM; 009 prüft nur Tokens)
