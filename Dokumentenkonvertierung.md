Workflow für die Umwandlung der begutachteten Dokumente.

LIBREAS bietet zwei Ausgaben, eine [html-Ausgabe](http://libreas.eu/) und die [pdf-Veröffentlichung](http://edoc.hu-berlin.de/browsing/libreas/) über das EDOC Repositorium der HU Berlin.

In der Redaktionspraxis bedeutet dies, dass die finale Version, die in `doc` vorliegt, das html aufwendig gesetzt werden muss. Problematisch wird der Workflow ebenfalls, wenn Änderungen vorgenommen werden. 

### Ziel

Mit dem Git-basierten Webauftritt soll auch der Redaktionsworkflow der LIBREAS harmonisiert werden. Unser Ziel ist, dass es ein Master-Dokument gibt, aus dem möglichst automatisch die `html`und das `pdf`erstellt werden können.

Erfahrungen haben gezeigt, dass EINE Vorlage für die AutorInnen weitgehend ignoriert wird: Entweder fehlt das Know-How oder die Gattung ist nicht adäquat umgesetzt.

### Methode

Seit Ausgabe 24 machen wir Folgendes:

```                                            

                                           --- >   Web (*.html)
                                           | 
 Final (*.doc)   --- >  Master (*.md)  ---- 
                                           |
                                           --- >   EDOC (*.pdf)

```

siehe vollständigen [Workflow im Detail](https://github.com/libreas/libreas.github.io/wiki/Workflow-Satz) (s. auch [Zusatzinfos/häufige Fehler](https://github.com/libreas/libreas.github.io/wiki/Zusatzinfos-Satz))