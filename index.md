# Kresse Wachstumsoptimierung
[Plakat PDF](pdfs/prozess_begleitung.pdf)
## Einleitung
Dieser Versuch untersucht, ob einfache Haushaltsreste als natürliche Düngemittel das Wachstum von Kresse signifikant fördern können. Getestet wurden drei organische Dünger – Bananenschalenwasser, Espressosatzwasser und Teesatzwasser – im direkten Vergleich mit Leitungswasser als Kontrollgruppe. Ziel war es, die Wirksamkeit dieser nachhaltigen Alternativen zu alltäglichen Düngemitteln zu bewerten.

## Experimentaufbau
Über genau 13 Tage wurde der Einfluss der Haushaltsdünger systematisch auf Kresse getestet. Zwölf Töpfe mit jeweils 50 Samen wurden in vier Gruppen à drei Töpfe aufgeteilt:

- **Gruppe A (Kontrollgruppe):** Leitungswasser
- **Gruppe B:** Espressosatzwasser (15 g/200 ml, aufgekocht)
- **Gruppe C:** Teesatzwasser (15 g/200 ml, aufgekocht)  
- **Gruppe D:** Bananenschalenwasser (15 g/200 ml, aufgekocht)

Alle Töpfe standen unter identischen Bedingungen bei Raumtemperatur und erhielten täglich etwa sechs Stunden Sonneneinstrahlung. Alle zwei Tage wurden sie mit 10 ml der jeweiligen Lösung gegossen. Gemessen wurden kontinuierlich die **maximale Pflanzenhöhe** und die **Keimrate**.

## Hypothesen
Basierend auf den für Kresse-Wachstum entscheidenden Nährstoffen (Stickstoff, Phosphor, Kalium, Calcium) wurden folgende Hypothesen aufgestellt:

1. **Bananenschalenwasser** fördert das Höhenwachstum am stärksten durch hohen Kaliumgehalt.
2. **Kaffeesatzwasser** wirkt moderat wachstumsfördernd durch Stickstoff und Phosphor.
3. **Teesatzwasser** zeigt gemischte Effekte, da Tannine und andere Inhaltsstoffe teilweise hemmend wirken können.

## Auswertung der Wachstumsraten
![Δ Keimrate / Tag](diagrams/plakat_delta_keimrate_tag.png)
*Abb. 1: Tägliche Veränderung der Keimrate*

![Δ Max. Höhe / Tag](diagrams/plakat_delta_max_hoehe_tag.png)  
*Abb. 2: Tägliche Veränderung der maximalen Höhe*

Das Wachstum zeigte in allen Gruppen ein typisches Muster: rasches anfängliches Wachstum mit anschließender Abflachung (Abb. 1, 2). Besonders auffällig war die **Gruppe D (Bananenschalenwasser)** mit dem stabilsten und gleichmäßigsten Wachstumsverlauf über die gesamte Versuchsdauer.

### Keimrate
![Finale Keimrate](diagrams/plakat_keimrate.png)
*Abb. 3: Finale Keimraten nach 13 Tagen*

![Anteil Keimrate vs. Zeit](diagrams/plakat_anteil_keimrate_vs_zeit.png)
*Abb. 4: Kumulativer Keimfortschritt (t50-Marker)*

Alle Düngergruppen erreichten deutlich höhere Keimraten als die Kontrollgruppe: Während Gruppe A nur ca. 25 % erreichte, lagen die Düngemittel 19–27 % höher. **Bananenschalenwasser** führte mit ca. 50 % und zeigte die geringste Varianz (Abb. 3). Der Zeitpunkt t50 (50 % der finalen Keimrate) lag bei allen Düngern etwa **zwei Tage früher** als in der Kontrollgruppe – ein klares Zeichen für beschleunigte Keimung (Abb. 4).

### Wachstumshöhe
![Finale Maximalhöhe](diagrams/plakat_max_hoehe.png)
*Abb. 5: Finale Pflanzenhöhen*

![Anteil Maximalhöhe vs. Zeit](diagrams/plakat_anteil_max_hoehe_vs_zeit.png)
*Abb. 6: Kumulativer Höhenfortschritt*

Im Gegensatz zur Keimrate waren die **finalen Höhen** in allen Gruppen nahezu identisch. Dünger beeinflussten primär die Keimung, nicht das Endwachstum. Espressosatz- und Teesatzwasser zeigten höhere Varianz, während **Bananenschalenwasser** die stabilste Höhenentwicklung ermöglichte (Abb. 5). Alle Wachstumskurven verliefen parallel, Düngemittel beschleunigten lediglich das Erreichen der halben Endhöhe (Abb. 6).

### Scatterplot-Analyse
![Keimrate vs. Max. Höhe (Convex Hull)](diagrams/plakat_keimrate_vs_max_hoehe_convex.png)
*Abb. 7: Finale Keimrate vs. Maximalhöhe pro Topf*

Die Convex-Hull-Analyse verdeutlicht: Während Höhenwerte stark streuen und sich überlappen, bilden die Düngergruppen bei der Keimrate **klare Cluster** deutlich über der Kontrollgruppe. Bananenschalenwasser zeigt die kompakteste Verteilung.

## Diskussion der Ergebnisse
Einfache Haushaltsdünger **verbessern die Keimung signifikant**, ohne das Endwachstum zu beeinflussen. Der vergleichbare Effekt aller drei Mittel deutet auf gemeinsame Wirkfaktoren hin:

1. **Kalium/Phosphor**: Fördern Energieübertragung und Wurzelentwicklung bei Keimung.[^1]
2. **Leicht saurer pH-Wert (4,8–6)**: Optimiert Kresse-Keimung vs. neutrales Leitungswasser (pH 7).[^2]  
3. **Magnesium/Calcium**: Verbessern Zellteilung und Wasseraufnahme.[^3]

## Überprüfung der Hypothesen
- **Bananenschalen**: Kein Höhenwachstum, aber beste Keimung → **teils bestätigt**
- **Kaffeesatz**: Kein Höhen-Effekt, gute Keimung → **bestätigt**  
- **Teesatz**: Kein Höhen-Effekt, Keimung mit hoher Varianz → **teils bestätigt**

## Bewertung der Düngemittel
![Performance Score](diagrams/plakat_performance_score.png)
*Abb. 8: Gesamt-Performance-Score*

**Score-Zusammensetzung**: 40 % frühes Wachstum (t50), 40 % Wachstumskurve, 20 % Endkeimrate.

| Gruppe     | Score | Rang |
|------------|-------|------|
| Banane     | 0,77  | 1    |
| Espresso   | 0,68  | 2    |
| Tee        | 0,61  | 3    |
| Kontrolle  | 0,19  | 4    |

**Biomasse-Effizienz** (Keimrate × Endhöhe): Bananenschalengruppe ist **2,14× effizienter** als Kontrolle.

## Photographische Dokumentation
![Tag 2](photos/img0.jpg)  
*Tag 2: Erste Keimlinge*

![Tag 3](photos/img1.jpg)  
*Tag 3: Unterschiede werden sichtbar*

![Tag 6](photos/img2.jpg)  
*Tag 6: Bananenschalengruppe führend*

![Tag 10](photos/img3.jpg)  
*Tag 10: Finale Höhe erreicht*

[^1]: Colipse Coffee, "Is Coffee Acidic? pH Levels, Taste, and Brewing", [colipsecoffee.com](https://colipsecoffee.com/blogs/coffee/acidity), 12.12.2025.
[^2]: Akanbi et al., "Banana peels as bioactive ingredient", *Journal of Functional Foods* 95, 2022.
[^3]: "Chapter 2: Mineral Nutrition", [scribd.com](https://de.scribd.com/document/833271679/Chapter-2), 2025.