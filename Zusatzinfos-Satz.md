# Allgemein (neue Ausgabe)

* nicht vergessen: Pandoc aktualisieren (via homebrew auf Mac OSX: `brew upgrade pandoc`)
* 1 Ordner pro Artikel anlegen (+ ggf. Unterordner `img` für Abbildungen)
* standardmäßig gibt es folgende Dateien pro Artikel (mitunter fehlt Abstract):
  - Artikel (docx -> MD -> HTML / TEX>PDF)
  - Abstract (MD)
  - Vita (MD)
  - Metadaten (YAML, tex)

# Bekannte Fehlerquellen

* in YAML: `date` immer vollständig angeben, z.B. `2018-01-01` (sonst Fehler bei HTML-Ausgabe)
* **Achtung** bei Anführungszeichen im Titel - in YAML ersetzen: `"` -> <q>
* index.html sollte mit `---` beginnen (keine Leerzeile!)

# Abbildungen`

* Markdown Syntax: `![caption](img/$filename)`
* ggf. prüfen: muss Datei noch gedreht/beschnitten werden?
* Datei zu groß? Lässt sich mit [ImageMagick](https://www.imagemagick.org/) (CL tool) leicht bearbeiten – z.B.

```
magick convert image.jpg -resize 50% image.jpg
```

# Tabellen

* i.d.R und für kleinere Tabellen funktioniert Konvertierung recht gut
* LaTeX: Pandoc 'übersetzt' Tabellen als `longtable` (Tabelle, die sich über mehrere Seiten ziehen kann) - häufig, aber nicht in allen Fällen gut
* ggf. nützlich, wenn pandoc-Konviertierung ungünstig: [Tables Generator](https://www.tablesgenerator.com/) (versch. Input/Output-Optionen - u.a. tex + MD)

