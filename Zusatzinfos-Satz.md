# Allgemein (neue Ausgabe)

* nicht vergessen: 
  - Git-Repo pro Ausgabe clonen! (clonen des gesamten Libreas-Repos vermutlich nicht ausreichend, nur wenn Repo der Ausgabe separat geclont wird, klappt es auch mit HTML-Vorschau in localhost)
  - Pandoc aktualisieren (via homebrew auf Mac OSX: `brew upgrade pandoc`), s. auch [Pandoc manual](https://pandoc.org/MANUAL.html)
* 1 Ordner pro Artikel anlegen (+ ggf. Unterordner `img` für Abbildungen); standardmäßig gibt es folgende Dateien pro Artikel (mitunter fehlt Abstract):
  - Artikel (docx -> MD -> HTML / TEX>PDF)
  - Abstract (MD -> HTML / TEX>PDF)
  - Vita (MD -> HTML / TEX>PDF)
  - Metadaten (YAML, tex)

### Markdown: besondere Hinweise

* Überschriften: oberste Ebene sollte Überschrift 3. Ebene in .md-Datei sein (gekennzeichnet mit `###`)
* DLDL: einzelne Beiträge in einer Rubrik sollen durch horizontale Linie getrennt sein (in markdown ggf. ergänzen "---")
* in markdown können auch Unicode character direkt genutzt werden -- dazu [decimal form nutzen] (https://stackoverflow.com/questions/34538879/unicode-in-github-markdown) (s.&#8239;a. [Unicode explorer](https://unicode-explorer.com/)
  - schmales geschütztes Leerzeichen (z.&#8239;B. zwischen Zahl und Prozentzeichen) geht mit `&#8239;` (`100&#8239;%` => 100&#8239;%)

# Meta-Dateien

* Metadaten werden separat angelegt `meta.yaml` für HTML-Ansicht, `meta.tex` für PDF
* in YAML beachten (sonst fehlerhafte HTML-Ausgabe, ohne dass es richtige Fehlermeldung gibt)
  * `date` immer vollständig angeben, z.B. `2018-01-01`
  * immer nur eine Sprache angeben, z.B. `lang: "de"` -- auch falls Artikel zweisprachig ist
  * **Achtung** bei Anführungszeichen im Titel - in YAML ersetzen: `"` -> `<q>`
* besondere Zeichen in `meta.tex` auch tex-konform schreiben (z.B. em-dash als `--`)

Folgende Felder gibt's in YAML Datei: 
<details>

```
---

layout: page
lang: "de"
journal: "LIBREAS. Library Ideas"
issue: ".."
year: "YYYY"
contributor: 
- "Nachname, Vorname"
title: "Titel"
subtitle:"Zusatztitel" (optional)
abstract:"Abstract in Hauptsprache" (optional)
abstractalt:"zusätzlicher Abstract" (optional)
pdf: "https://doi.org/10.18452/..." (bzw. "main.pdf")
doi: "10.18452/..."
date: YYYY-MM-TT
comments: false
sharing: true
footer: true

---
```
</details>

# Bekannte Fehlerquellen

* index.html sollte mit `---` beginnen (keine Leerzeile!)

# Abbildungen

* Markdown Syntax, um Abb. einzubinden: `![caption](img/$filename)`
  * wenn es (was besser wäre) zusätzlich richtige ALT-Texte gibt (statt nur Abb.beschriftung), besser so: `![alt text](<image_url> “Your image caption”)` [Quelle](https://www.docstomarkdown.pro/add-image-captions-to-images-in-jekyll-blog-posts-with-markdown/)
* Label + Nr. in Markdown ergänzen -- "Abbildung 1" oder "Figure 2" 
* ggf. prüfen: muss Datei noch gedreht/beschnitten werden?
* Datei zu groß? Lässt sich mit [ImageMagick](https://www.imagemagick.org/) (CL tool) leicht bearbeiten – z.B.

```
magick convert image.jpg -resize 50% image.jpg
```

# Tabellen

* i.d.R und für kleinere Tabellen funktioniert Konvertierung recht gut
* in Markdown table caption ergänzen? unter Tabelle setzen `Table: $Beschriftung`
* LaTeX: Pandoc 'übersetzt' Tabellen als `longtable` (Tabelle, die sich über mehrere Seiten ziehen kann) - häufig, aber nicht in allen Fällen gut
* ggf. nützlich, wenn pandoc-Konviertierung ungünstig: [Tables Generator](https://www.tablesgenerator.com/) oder [TableConvert](https://tableconvert.com/) (versch. Input/Output-Optionen – u.a. tex + MD)

# Besonderheiten LaTeX / PDF

* pandoc scheint ab Version 2 für MD/TEX standardmäßig smart quotes zu setzen, der Zusatz `--smart` erscheint nicht mehr erforderlich
* nach Konvertierung in tex muss Überschriftenebene angepasst werden (mit `sed`: "subsection" ersetzen mit "section")
* Grund: Überschriften in Markdown starten bei Ebene 3 (Ebene 1+2 werden als etwas anderes interpretiert); um korrekte Ebene in PDF zu erzeugen, muss Ebene angepasst werden - z.B. md: level 3 = tex: section

# Korrekturlesen

* Redaktion liest idR via proseo Korrektur und nimmt ggf. Änderungen in Markdown vor (daher: so wenig wie möglich manuell an HTML/PDF frickeln!)