This workflow aims at retrieving LIBREAS article level metadata (per issue) and prepare it for submission to DOAJ (cf. <https://doaj.org/features#xml_upload> for required/optional fields and XML schema file).

Tools needed: 

* **Openrefine** to harvest metadata from edoc, transform data and prepare the XML file (download at http://openrefine.org/) 
* any **text editor** since some minor manual edits are necessary (e.g. Sublime, TextWrangler)

😄 [Reuse commands in OpenRefine (steps 1.2.-3.6.)](#reuse-commands-in-openrefine-steps-12-36)

(workflow described here was tested with OpenRefine 3.0 + TextWrangler 5.5.2 on Mac OS X 10.10)

# 1. Get Identifiers for all Articles per Issue

## 1.1. Prepare new project

* find collection identifier for issue on edoc (edoc has a collection for each Libreas issue, collections are exposed as OAI sets)
* get list of identifier for articles: retrieve URL in browser (**replace collection identifier!**), [view xml source](view-source:https://edoc.hu-berlin.de/oai/request/?verb=ListIdentifiers&metadataPrefix=rdf&set=col_18452_20305) and copy XML
`https://edoc.hu-berlin.de/oai/request/?verb=ListIdentifiers&metadataPrefix=rdf&set=col_18452_20305`
* start OpenRefine -> `Create new project` -> `Clipboard` -> paste XML
* select section to parse (`<ListIdentifiers>`)

## 1.2. in OpenRefine 

* in new project delete columns "setSpec", "datestamp"
* rename remaining column to "identifier"
* `Facet` -> `Customized facet` -> `Facet by blank`
* in facet select "true" (i.e. empty cells)
* Column `All` -> `Edit rows` -> `Remove all matching rows`

# 2. Retrieve Article Metadata

* column "identifier" -> `Edit column` -> `Add column by fetching URLs based on column identifier`
  - New column name: "edoc xml - format=rdf"
  - Throttle delay: 20 milliseconds
  - On error: store error
  - Expression: `"https://edoc.hu-berlin.de/oai/request/?verb=GetRecord&metadataPrefix=rdf&identifier=" + value`

# 3. Parse XML to retrieve values we need only

## 3.1. retrieve title

* on column: "edoc xml - format=rdf" -> `Edit column` -> `Add column based on this column...`
  - new column name: "title"
  - Expression: `forEach(value.parseHtml().select("dc|title"),v,v.htmlText()).join("||")`

## 3.2. retrieve + format author names

* on column: "edoc xml - format=rdf" -> `Edit column` -> `Add column based on this column...`
  - new column name: "author"
  - Expression: `forEach(value.parseHtml().select("dc|creator"),v,v.htmlText()).join("||")`

* on column: "author" -> `Edit cells` -> `Transform`
  - Expression: `forEach(value.split('||'), v, v.split(', ')[1] + " " + forEach(v.split(', ')[0].split(' '), w, w).join('. ')).join('</name></author><author><name>')`

## 3.3. retrieve 1st abstract (main language)

* on column: "edoc xml - format=rdf" -> `Edit column` -> `Add column based on this column...`
  - new column name: "abstract"
  - Expression: `value.parseHtml().select("dc|description")[0].htmlText()`

## 3.4. retrieve main language

* on column: "edoc xml - format=rdf" -> `Edit column` -> `Add column based on this column...`
  - new column name: "language"
  - Expression: `value.parseHtml().select("dc|language")[0].htmlText()`

## 3.5. retrieve article DOI

* on column: "edoc xml - format=rdf" -> `Edit column` -> `Add column based on this column...`
  - new column name: "doi"
  - Expression: `value.parseHtml().select("dc|identifier")[2].htmlText().split("org/")[1]`

## 3.6 retrieve keywords

* on column: "edoc xml - format=rdf" -> `Edit column` -> `Add column based on this column...`
  - new column name: "keywords"
  - Expression: `forEach(value.parseHtml().select("dc|subject"),v,v.htmlText()).join("</keyword><keyword>")`

## 3.7. build Libreas URL

* on column: "edoc xml - format=rdf" -> `Edit column` -> `Add column based on this column...`
  - new column name: "libreasURL"
  - Expression (**edit issue number in URL accordingly!**): `"https://libreas.eu/ausgabe34/" + toLowercase(value.parseHtml().select("dc|creator")[0].htmlText().split(", ")[0])`

* on column: "libreasURL" -> `Facet` -> `Text facet` 
  - check each URL + edit manually (e.g. for Editorial, DLDL, articles for which URL does not contain 1st author's last name)

## 3.8. check data

* cross-check all values by faceting columns: "title", "author", "language", "doi", "abstract", "keywords", "libreasURL" -> edit manually if necessary
  - subtitle not exposed in edoc OAI_DC -> when checking the Libreas URL one might check title, too (DOAJ has no extra field for subtitles - just append it to main title: "$title : $subtitle")

# 4. Export in DOAJ-XML

## 4.1. create Export Template

* in Refine Project: `Export` -> `Templating`
* insert templating information (see below) 
* please note: **two values have to be edited manually!** (`<publicationDate>` + `<volume>`)

**Prefix**
```
<?xml version="1.0" encoding="UTF-8"?>
<records>
```

**Row Template**

**edit `<publicationDate>` + `<volume>` accordingly!**

```
<record>
<language>{{cells["language"].value}}</language>
    <publisher>Institut für Bibliothekswissenschaft Berlin</publisher>
    <journalTitle>Libreas : Library Ideas</journalTitle>
    <eissn>18607950</eissn>
    <publicationDate>2018-11</publicationDate>
    <volume>34</volume>
    <doi>{{cells["doi"].value}}</doi>
    <documentType>article</documentType>
    <title language="{{cells["language"].value}}">{{cells["title"].value}}</title>
    <authors><author><name>{{cells["author"].value}}</name></author></authors>
    <abstract language="{{cells["language"].value}}">{{cells["abstract"].value}}</abstract>
    <fullTextUrl format="html">{{cells["libreasURL"].value}}</fullTextUrl>
    <keywords><keyword>{{cells["keywords"].value}}</keyword></keywords>
</record>
```

**Row Separator**

leave empty!

**Suffix**

```
</records>
```

## 4.2. Edit XML file

* in Templating window: `Export`-> save as XML file
* open XML file in text editor
* search for `"    <abstract language="ger">null</abstract>"` -> delete line if no abstract available
* search for `"    <abstract language="eng">null</abstract>"` -> delete line if no abstract available
* search for `"    <keywords><keyword></keyword></keywords>"` -> delete line if no keywords available
* search for `"    <keywords><keyword>null</keyword></keywords>"` -> delete line if no keywords available
* think: HTML characters in title and/or abstract that need to be escaped? (e.g. `&` -> `&amp;`)

# 5. Upload in DOAJ 

* Cross-check xml file with DOAJ schema file ([xsd](https://doaj.org/static/doaj/doajArticles.xsd)): https://www.freeformatter.com/xml-validator-xsd.html
* log in to publisher area in DOAJ
* tab "Upload Article XML" -> Upload XML file


# Reuse commands in OpenRefine (steps 1.2.-3.6.)

* in Open Refine you can apply scripts: export operations from one project and apply to new project \o/
* we need to create new project (step 1.1.)
* to re-use OR commands for steps 1.2.-3.6.: `Undo / Redo` -> `Apply` -> Copy JSON -> `Perform Operations`

```
[
  {
    "op": "core/column-removal",
    "description": "Remove column ListIdentifiers - header - setSpec",
    "columnName": "ListIdentifiers - header - setSpec"
  },
  {
    "op": "core/column-removal",
    "description": "Remove column ListIdentifiers - header - datestamp",
    "columnName": "ListIdentifiers - header - datestamp"
  },
  {
    "op": "core/column-rename",
    "description": "Rename column ListIdentifiers - header - identifier to identifier",
    "oldColumnName": "ListIdentifiers - header - identifier",
    "newColumnName": "identifier"
  },
  {
    "op": "core/row-removal",
    "description": "Remove rows",
    "engineConfig": {
      "mode": "row-based",
      "facets": [
        {
          "omitError": false,
          "expression": "isBlank(value)",
          "selectBlank": false,
          "selection": [
            {
              "v": {
                "v": true,
                "l": "true"
              }
            }
          ],
          "selectError": false,
          "invert": false,
          "name": "identifier",
          "omitBlank": false,
          "type": "list",
          "columnName": "identifier"
        }
      ]
    }
  },
  {
    "op": "core/column-addition-by-fetching-urls",
    "description": "Create column edoc xml - format=rdf at index 1 by fetching URLs based on column identifier using expression grel:\"https://edoc.hu-berlin.de/oai/request/?verb=GetRecord&metadataPrefix=rdf&identifier=\" + value",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "newColumnName": "edoc xml - format=rdf",
    "columnInsertIndex": 1,
    "baseColumnName": "identifier",
    "urlExpression": "grel:\"https://edoc.hu-berlin.de/oai/request/?verb=GetRecord&metadataPrefix=rdf&identifier=\" + value",
    "onError": "store-error",
    "delay": 20,
    "cacheResponses": true
  },
  {
    "op": "core/column-addition",
    "description": "Create column title at index 2 based on column edoc xml - format=rdf using expression grel:forEach(value.parseHtml().select(\"dc|title\"),v,v.htmlText()).join(\"||\")",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "newColumnName": "title",
    "columnInsertIndex": 2,
    "baseColumnName": "edoc xml - format=rdf",
    "expression": "grel:forEach(value.parseHtml().select(\"dc|title\"),v,v.htmlText()).join(\"||\")",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column author at index 2 based on column edoc xml - format=rdf using expression grel:forEach(value.parseHtml().select(\"dc|creator\"),v,v.htmlText()).join(\"||\")",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "newColumnName": "author",
    "columnInsertIndex": 2,
    "baseColumnName": "edoc xml - format=rdf",
    "expression": "grel:forEach(value.parseHtml().select(\"dc|creator\"),v,v.htmlText()).join(\"||\")",
    "onError": "set-to-blank"
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column author using expression grel:forEach(value.split('||'), v, v.split(', ')[1] + \" \" + forEach(v.split(', ')[0].split(' '), w, w).join('. ')).join('</name></author><author><name>')",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "columnName": "author",
    "expression": "grel:forEach(value.split('||'), v, v.split(', ')[1] + \" \" + forEach(v.split(', ')[0].split(' '), w, w).join('. ')).join('</name></author><author><name>')",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/column-addition",
    "description": "Create column abstract at index 2 based on column edoc xml - format=rdf using expression grel:value.parseHtml().select(\"dc|description\")[0].htmlText()",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "newColumnName": "abstract",
    "columnInsertIndex": 2,
    "baseColumnName": "edoc xml - format=rdf",
    "expression": "grel:value.parseHtml().select(\"dc|description\")[0].htmlText()",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column language at index 2 based on column edoc xml - format=rdf using expression grel:value.parseHtml().select(\"dc|language\")[0].htmlText()",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "newColumnName": "language",
    "columnInsertIndex": 2,
    "baseColumnName": "edoc xml - format=rdf",
    "expression": "grel:value.parseHtml().select(\"dc|language\")[0].htmlText()",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column doi at index 2 based on column edoc xml - format=rdf using expression grel:value.parseHtml().select(\"dc|identifier\")[2].htmlText().split(\"org/\")[1]",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "newColumnName": "doi",
    "columnInsertIndex": 2,
    "baseColumnName": "edoc xml - format=rdf",
    "expression": "grel:value.parseHtml().select(\"dc|identifier\")[2].htmlText().split(\"org/\")[1]",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-addition",
    "description": "Create column keywords at index 2 based on column edoc xml - format=rdf using expression grel:forEach(value.parseHtml().select(\"dc|subject\"),v,v.htmlText()).join(\"</keyword><keyword>\")",
    "engineConfig": {
      "mode": "row-based",
      "facets": []
    },
    "newColumnName": "keywords",
    "columnInsertIndex": 2,
    "baseColumnName": "edoc xml - format=rdf",
    "expression": "grel:forEach(value.parseHtml().select(\"dc|subject\"),v,v.htmlText()).join(\"</keyword><keyword>\")",
    "onError": "set-to-blank"
  }
]
```

# how to correct metadata in DOAJ

any error in the uploaded xml? no problem, just upload corrected xml ... and wait (it might take a while until the data is updated, keep up the faith)