# Erstellung Artikel ab Ausgabe 23

Der Artikel beschreibt die Erstellung der LIBREAS Ausgaben ab #23

## Technik

Wir nutzen [Ocotpress](http://octopress.org/), eine [Jekyll](https://github.com/mojombo/jekyll) Implementierung für die Veröffentlichung von LIBREAS mittels [GitHub Pages](http://pages.github.com/).

Vorteile: 

* Veröffentlichen nach dem Prinzipien der Linked Open Science [(vgl Kauppinen et al., 2011)](http://kauppinen.net/tomi/linked-open-science-camera-ready-2011-03-28.pdf)
* einfache Migration des bisherigen ftp Archiv
* volle Kontrolle über URL-Struktur
* einheitliches Templating für Beiträge und eingeebnete Metadaten
* flexible Transformation von html, markdown oder tex Dokumenten in html
* Versionierung mit Git
* kommt unseren bisherigen Workflow viel näher als WYSIWYG Content Management Systemen wie Wordpress

Nachteile:

* müssen, wie bisher, lokal auf der Konsole arbeiten

Die LIBREAS-Dateien finden sich im Repository 

[https://github.com/libreas/libreas.github.io](https://github.com/libreas/libreas.github.io)

### Branches

Grundsätzlich unterscheiden wir zwischen zwei Zweigen (branch)

* [**master**](https://github.com/libreas/libreas.github.io/tree/master) enthält die Dateien des Webauftritt
*  [**source**](https://github.com/libreas/libreas.github.io/tree/source) enthält diejenigen Dateien, die für die Generierung des Webauftritts benötigt werden.

### "Make it work"

Folgt den [Installationsanweisungen für Octopress](http://octopress.org/docs/setup/). Anschließend erstellt ihr eine lokale Kopie der Branch ```source``` mittels

```shell
git clone https://github.com/libreas/libreas.github.io.git -b source libreas.github.io 

cd libreas.github.io
```

Neue Ausgaben und Artikel werden im Ordner ```source``` abgelegt. Der Ordner ```public```ist identisch mit dem ```master```branch und **im Ordner ```public```werden keine Dateien bearbeitet!**

Wichtige Befehle

```shell
rake generate
```
erstellt aus dem ```source``` Ordner den ```public``` Ordner, i.e. Dateien für die öffentliche Sicht.

```shell
rake preview
```
starte den lokalen Server, der unter [http://localhost:4000](http://localhost:4000) im Webbrowser sichtbar ist.

```shell
rake deploy
```
schickt die öffentliche Sicht zu GitHub Pages.

**Achtung**
Bevor ihr beginnt mit dem ```source```branch zu arbeiten, zuvor:

```
git pull origin source
```
aufrufen.

Die Änderungen in der ```source```branch wie folgt an GitHub schicken:

```shell
git add .
git commit -m "message für die Kollegen"
git push origin source
```



## Ordnerstruktur

Die Erstellung der URLs je Ausgabe und Artikel erfolgt wie bisher über die abgelegte Ordnerstruktur.

Eine Ausgabe besteht aus einem Ordner, der Ordner für jeden Artikel enthält. Bilder/Grafiken werden in Unterordner `img` abgelegt. Eine Ordnerstruktur sieht wie folgt aus:

```shell
- Ausgabe XX
- index.html
- - Inhalt
- -- index.html
- - Artikel1
- --- index.html
- --- img/abbildung.png
- - Artikel2
- -- index.html
…
- Ausgabe XXX

```

Ein Ordner je Artikel ist notwendig, damit wir URIs generieren können. Anstelle von

```shell
http://libreas.eu/ausgabe23/editorial.htm
```

erhalten wir

```shell
http://libreas.eu/ausgabe23/editorial/
```

Wenn Artikel in Markdown gesetzt werden, gilt die Dateiendung ```md```, für html wird ```html```verwendet.


## Metadaten

Mit der Metadatenauszeichnung beginnen wir einen Artikel. Sie ist in der YAML Syntax gehalten und enthält folgende Elemente, die sich selbst erklären:

```yaml
---

layout: page
journal: "LIBREAS. Library Ideas"
issue: "20"
year: "2012"
contributor: 
- "Ben Kaden"
- "Maxi Kindling"
- "Heinz Pampel"
title: "Stand der Informationswissenschaft 2011"
subtitle: ""
abstract: "Wandelnde Rahmenbedingungen stellen die Informationswissenschaft vor vielfältige Herausforderungen. So scheinen zwar digitale Technologien jedoch nicht deren Folgewirkungen auf die Disziplin und ihre Methoden in der Wechselbeziehung zur Gesellschaft umfassend berücksichtigt. Der Artikel dokumentiert die zähe Diskussion um den Stand und die Zukunft der Informationswissenschaft in Deutschland und formuliert Thesen zur Weiterentwicklung des Faches. Weiterhin werden Reaktionen auf diese Thesen in Clustern zusammengefasst und ein sich an diesen ausgerichteter Workshop dokumentiert."
urn: "urn:nbn:de:kobv:11-100199781"
date: 2013-08-16 10:50
comments: false
sharing: true
footer: true

---
```
Mehrere Autoren werden als Liste angeführt. Wenn Kommentare (Einbindung disqus-AddOn) gewünscht sind, dann

```yaml
comments: true
```
Aus diesen Angaben ergibt sich der Kopfteil eines Artikels und die eingebettenen Metadaten wie rdfa und schema.org.



## Hauptteil
Der Hauptteil kann in html gesetzt werden.

```html
<h3>Überschrift 1</h3>
<p>Abschnitt></p>
<h4>Überschrift 1.1</h4>
<p>…</p>
```