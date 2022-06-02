# Vorarbeiten

* beim ersten Artikel: GitRepo Ausgabe clonen
* Pandoc aktualisieren
* neuen Ordner pro Artikel anlegen (Ordnername: idR Nachname Erstautor)
* ggf. Unterordner `img` anlegen und dort Abbildungen speichern
* s. auch [Zusatzinfos Satz](https://github.com/libreas/libreas.github.io/wiki/Zusatzinfos-Satz)

# Markdown-Datei erstellen (Artikel)

```
pandoc -s main.docx -t markdown -o main.md
```
Markdown nachbearbeiten:

* löschen: `—-- title stuff —--`
* Anführungszeichen: (single + double) 'smart quotes' mit 'normalen' Anführungszeichen ersetzen
* Links zu Abb. editieren
* Hierarchie Überschriften: oberste Ebene sollte `###` sein (h1 (`===` oder `#`) + h2 (`---` oder `##`) ersetzen und ggf. weitere Ebenen entsprechend anpassen
* _Pandoc_ konvertiert Links aus docx in md manchmal auf eine Weise, die für uns nicht hilfreich ist (Unterstreichung `[[link].{.ul}](linktext)` wollen wir so nicht - Soll: `[link](linktext)`). (Bitte vorher in Drive/Word vorab prüfen, ob *zufällig* "[[" als Text auftaucht, es ist doch sehr unwahrscheinlich, dass "{.ul}]" im Text auftaucht.) In Texteditor suchen/ersetzen -- oder mit sed global in Terminal:

```
sed -i.bak 's/\[\[/\[/g' main.md
sed -i.bak 's/{.ul}\]//g' main.md
sed -i.bak 's/{.underline}\]//g' main.md
```

# Metadaten / Zusatzdateien

`meta.yaml` + `meta.tex` von anderem Artikel kopieren + bearbeiten (author, title, issue no, ...)

Zusatzdateien anlegen (s. Workflow-Dokument pro Ausgabe) und konvertieren:
```
pandoc vita.md -o vita.tex
pandoc vita.md -o vita.html

pandoc abstract.md -o abstract.tex
```

bitte beachten: Mailadressen/Links sollten aktiv sein (in Markdown eckige Klammern -> `<so@richtig.de>` bzw. `<https://libreas.eu>`); ORCID IDs enden **nicht** auf Slash (mit Slash am Ende: redirect auf Login page, Stand Okt. 2021) -> korrekt wäre z.B. `<https://orcid.org/0000-0002-9540-5371>`

# Latex/PDF

zu Dokumentationszwecken: Befehl bis einschl. Ausgabe 35:

```
pandoc --template=../header.sty --include-in-header=meta.tex --include-before=abstract.tex --include-after=vita.tex -N --toc main.md -o main.tex
```

seit Ausgabe 36 (Änderung Dez. 2019): enforce `\enquote{text}` für typografisch korrekte Anführungszeichen:

```
pandoc --template=../header.sty --include-in-header=meta.tex --include-before=abstract.tex --include-after=vita.tex -N --variable csquotes="true" --toc main.md -o main.tex
```
(für DLDL bzw. andere Beiträge ohne Vita/Abstract)

```
pandoc --template=../header.sty --include-in-header=meta.tex -N --variable csquotes="true" --toc main.md -o main.tex
```

Überschriftenebene anpassen (in dieser Reihenfolge!):
```
sed -i.bak 's/subsubsection*/section/g' main.tex
sed -i.bak 's/subparagraph*/subsubsection/g' main.tex
sed -i.bak 's/paragraph*/subsection/g' main.tex
```
*(Hinweis bzgl. Überschriftenebene: wir machen damit aus unnummerierten Überschriften formal nummerierte Überschriften, Nummerierung wird aber durch globalen Befehl unterdrückt. damit wird sichergestellt, dass auch PDF bookmarks angelegt werden)*

PDF kompilieren:
```
pdflatex main.tex
```

PDF prüfen: Werden alle Bilder korrekt dargestellt? Tabellen ok? Muss bei Umbrüchen manuell nachgeholfen werden?


# HTML erstellen

```
pandoc --include-before=meta.yaml --include-after=vita.html --html-q-tags --toc main.md -o index.html
```

Wenn Überschriften auf der zweiten Ebene im Inhaltsverzeichnis dargestellt werden sollen, ist folgende pandoc Option hilfreich: `--toc-depth=4`. 
:exclamation: für DLDL nutzen wir:

```
pandoc --include-before=meta.yaml --html-q-tags --toc --toc-depth=4 main.md -o index.html 
```

Option `--toc` entfernen, wenn kein Inhaltsverzeichnis dargestellt werden soll.

# HTML nachbearbeiten: 

* head / closing tags löschen (alles bis `---`und `</body></html>`
* index.html sollte mit `---` beginnen (keine Leerzeile!)

# HTML kompilieren

Dateien erstellen:

`bundle exec rake generate`

Vorschau generieren:

`bundle exec rake preview`

Preview in Browser (URL-Struktur z.B. `localhost:4000/ausgabe34/editorial`): sieht Artikel so ok aus?

# in Git-Repo ablegen

vor Push ins Git-Repo letztes Mal nachdenken/prüfen:

* Metadaten vollständig und korrekt, wirklich? (Schreibweise Titel, Autor*innen!)
* index.html korrekt nachbearbeitet?
* sieht PDF ok aus?

dann mal los:

```
$ git add .
$ git commit -m "useful commit message"
$ git pull origin master
$ git push origin master
```