Workflow für die Umwandlung der begutachteten Dokumente.

LIBREAS bietet zwei Ausgaben, eine [html-Ausgabe](http://libreas.eu/) und die [pdf-Veröffentlichung](http://edoc.hu-berlin.de/browsing/libreas/) über das EDOC Repositorium der HU Berlin.

In der Redaktionspraxis bedeutet dies, dass die finale Version, die in `doc` vorliegt, das html aufwendig gesetzt werden muss. Problematisch wird der Workflow ebenfalls, wenn Änderungen vorgenommen werden. 

### Ziel

Mit dem Git-basierten Webauftritt soll auch der Redaktionsworkflow der LIBREAS harmonisiert werden. Unser Ziel ist, dass es ein Master-Dokument gibt, aus dem möglichst automatisch die `html`und das `pdf`erstellt werden können.

Erfahrungen haben gezeigt, dass EINE Vorlage für die AutorInnen weitgehend ignoriert wird: Entweder fehlt das Know-How oder die Gattung ist nicht adäquat umgesetzt.

### Methode

Für Ausgabe 24 wollen wir folgendes versuchen:

```                                            

                                           --- >   Web (*.html)
                                           | 
 Final (*.doc)   --- >  Master (*.md)  ---- 
                                           |
                                           --- >   EDOC (*.pdf)

```

#### doc to md

```
$ textutil -convert html artikel.doc -stdout | pandoc -f html -t markdown -o artikel.md
```

bekannte Probleme:

- [textutils](http://ss64.com/osx/textutil.html) läuft nur auf Mac OS
- Fußnoten werden nicht vollständig übernommen.

Fußnoten in ```markdown```

```
im Text.[1^]

[^1]: Klaus Gantert (2011): Elektronische Informationsressourcen für
Historiker (= Bibliotheks- und Informationspraxis ; 43). Berlin ; Boston
MA : De Gruyter Saur. Rezension:
http://libreas.eu/ausgabe20/texte/16wiederkehr.htm.
```

#### md to pdf

Mittels tex

```
pandoc --template=../header.sty --include-in-header=meta.tex  --smart --include-before=abstractTex.tex --include-after=author.tex -N  --toc master.md -o master.tex
```

Änderung der `section`:

```
sed -i.bak 's/subsubsection*/section*/g' master.tex
````

TeX-Vorlage für LIBREAS entwickeln: `header.sty`

#### md to html

```
pandoc -S --include-before=meta.yaml --html-q-tags --toc master.md -o index.html
```

submodule update

```
$ git submodule foreach git pull origin master
````

