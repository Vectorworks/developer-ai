[English](../../MCP/v2027.2/ObjectsAnnotation.md) • **Deutsch** • [日本語](../../MCP.ja/v2027.2/ObjectsAnnotation.md)

# ObjectsAnnotation — Beschriftungen und Bemaßungen

> **Server:** Vectorworks MCP · **Version:** Vectorworks 2027 Update 2

[Zurück zum Inhaltsverzeichnis](README.md)

Werkzeuge für Beschriftungen: Datenstempel, Plankopf und Plankopf-Projektdaten sowie Bemaßungen mit Achsenkreuzen.

## Inhaltsverzeichnis

- [Überblick](#überblick)
- [Annotation](#annotation)
  - [createDataTag](#createdatatag)
  - [createTitleBlock](#createtitleblock)
  - [getAnnotationObject](#getannotationobject)
  - [setAnnotationObject](#setannotationobject)
  - [tagObject](#tagobject)
  - [getObjectTags](#getobjecttags)
  - [getProjectData](#getprojectdata)
  - [setProjectData](#setprojectdata)
- [Dimensioning](#dimensioning)
  - [createLinearDimension](#createlineardimension)
  - [createAngularDimension](#createangulardimension)
  - [createArcLengthDimension](#createarclengthdimension)
  - [createRadialDimension](#createradialdimension)
  - [createCenterMark](#createcentermark)
  - [getDimension](#getdimension)
  - [setDimension](#setdimension)
  - [getObjectDimensions](#getobjectdimensions)

## Überblick

Dieser Ordner enthält 2 Werkzeuggruppen mit insgesamt 16 Werkzeugen.

| Gruppe | Gruppen-ID | Standardmäßig aktiv | Risikostufe | Werkzeuge | Zusammenfassung |
|---|---|---|---|---|---|
| [Annotation](#annotation) | `annotation` | Nein | mittel | 8 | Datenstempel, Plankopf und die Plankopf-Projektdaten des Dokuments. |
| [Dimensioning](#dimensioning) | `dimensioning` | Nein | mittel | 8 | Lineare, Winkel-, Bogen- und Radiusbemaßungen sowie Achsenkreuze. |

## Annotation

> **Gruppe:** `Annotation` · **Gruppen-ID:** `annotation` · **Standardmäßig aktiv:** Nein · **Risikostufe:** mittel · **Werkzeuge:** 8

**Datenstempel, Plankopf und die Plankopf-Projektdaten des Dokuments.**

Die Zeichnung mit Datenstempeln und Planköpfen beschriften. Ein Datenstempel beschriftet ein Objekt mit daraus ausgelesenen Daten (Datensatzfelder, Parameter Intelligenter Obekte, Klasse usw.); ein Plankopf zeichnet den Planrahmen, das Raster und den Plankopf, in dem Projekt-, Plan-, Änderungs- und Ausgabedaten gedruckt werden. Beide Objekte übernehmen ihre grafische Darstellung aus einem Objektstil, den diese Werkzeuge bei Bedarf aus dem Vectorworks-Inhalt importieren.

Jede Änderung wird als eigener benannter, rückgängig zu machender Vectorworks-Vorgang ausgeführt.

| Werkzeug | Auswirkung | Risikostufe | Zusammenfassung |
|---|---|---|---|
| [`createDataTag`](#createdatatag) | Bearbeiten | mittel | Erstellt einen Datenstempel, optional einem Objekt zugeordnet. |
| [`createTitleBlock`](#createtitleblock) | Bearbeiten | mittel | Erstellt einen Plankopf. |
| [`getAnnotationObject`](#getannotationobject) | Nur lesen | niedrig | Liest einen Datenstempel oder Plankopf aus. |
| [`setAnnotationObject`](#setannotationobject) | Bearbeiten | mittel | Bearbeitet einen Datenstempel oder Plankopf. |
| [`tagObject`](#tagobject) | Bearbeiten | mittel | Ordnet einem Objekt einen Datenstempel zu oder löst die Zuordnung. |
| [`getObjectTags`](#getobjecttags) | Nur lesen | niedrig | Listet die einem Objekt zugeordneten Datenstempel auf. |
| [`getProjectData`](#getprojectdata) | Nur lesen | niedrig | Liest die Plankopf-Projektdaten des Dokuments aus. |
| [`setProjectData`](#setprojectdata) | Bearbeiten | mittel | Schreibt die Plankopf-Projektdaten des Dokuments. |

### createDataTag

Erstellt einen Datenstempel, optional einem Objekt zugeordnet.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: createDataTag" · **Bei runToolBatch:** Ja

**Details**

Erstellt einen Datenstempel an `position`. `taggedObjectUuid` gibt das Objekt an, aus dem der Datenstempel seine Daten ausliest (ohne Angabe bleibt er zunächst leer; später mit tagObject zuweisen). Das optionale `style` benennt den Datenstempelstil (eine Symboldefinition), der das Textlayout des Stempels vorgibt; wenn der Stil noch nicht in der Zeichnung vorhanden ist, wird er aus den Vectorworks-Bibliotheken importiert. Wird der Stil ausgelassen oder nicht gefunden, wird ein verfügbarer Stil verwendet – der tatsächlich angewendete Stil wird unter `style` zurückgegeben.

Optional sind `useLeader`, `leaderLength`, `leaderAngle` (Bogenmaß), `leaderEnd` (der Punkt, auf den die Hinweislinie zeigt) und rohe Plug-in-`params`.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `position` | [Punkt](Common.md#punkte) | Ja | Einfügepunkt. |
| `taggedObjectUuid` | string |  | UUID des Objekts, dessen Daten der Datenstempel ausliest. Nur UUIDs werden akzeptiert. |
| `style` | string |  | Eine Symboldefinition. |
| `useLeader` | boolean |  | Gibt an, ob der Datenstempel eine Verweislinie hat. |
| `leaderLength` | number |  | Länge der Führungslinie in maßstabsunabhängigen Einheiten. |
| `leaderAngle` | number |  | Bogenmaß. |
| `leaderEnd` | [Punkt](Common.md#punkte) |  | Der Punkt, auf den die Verweislinie zeigt. |
| `params` | object |  | Rohe Plug-in-Parameter `{ "ParamName": value }`. Siehe [Parameter für Intelligente Objekte](Common.md#plug-in-parameter). |
| `class` | string |  | Erstellungsoption: Klasse des neuen Objekts; wird angelegt, falls sie noch nicht vorhanden ist. Siehe [Optionen zur Erstellung](Common.md#optionen-zur-erstellung). |
| `name` | string |  | Erstellungsoption: Name des neuen Objekts. |
| `select` | boolean |  | Erstellungsoption: neues Objekt auswählen. |
| `useClassAttributes` | boolean |  | Erstellungsoption: mit `class` auch die Attribute des neuen Objekts anhand der Klasse festlegen. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `style` | Name des angewendeten Stils. Weicht vom angeforderten `style` ab, wenn dieser nicht gefunden wurde. Wird ausgelassen, wenn der Name nicht gelesen werden kann. |
| `taggedObject` | Referenz des Objekts, an das der Datenstempel angefügt ist. Nur vorhanden, wenn eine Verknüpfung besteht. |


### createTitleBlock

Erstellt einen Plankopf.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: createTitleBlock" · **Bei runToolBatch:** Ja

**Details**

Erstellt einen Plankopf an `position`, normalerweise auf einer Layoutebene. Das optionale `style` benennt den Plankopfstil, der die Plankopfgrafik vorgibt; wenn der Stil noch nicht in der Zeichnung vorhanden ist, wird er aus der Vectorworks-Plankopf-Bibliothek importiert. Wird der Stil ausgelassen oder nicht gefunden, wird ein verfügbarer Stil verwendet – der tatsächlich angewendete Stil wird unter `style` zurückgegeben.

Optional sind `sheetSize` (z. B. "ANSI D", "ISO A1"), `sheetWidth`/`sheetHeight` für eine benutzerdefinierte Größe, `showGrids`, ein Objekt `sheetData` mit Feldnamen/Wert-Paaren (Plantitel, Plannummer, gezeichnet von usw.) und rohe Plug-in-`params`.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `position` | [Punkt](Common.md#punkte) | Ja | Einfügepunkt. |
| `style` | string |  | Name des Plankopfstils (einer Symboldefinition). Wird bei Bedarf aus der Plankopf-Bibliothek von Vectorworks importiert. Wenn der Stil fehlt oder nicht gefunden wird, wird ein verfügbarer Stil verwendet. |
| `sheetSize` | string |  | Name eines vordefinierten Papierformats, zum Beispiel `ANSI D` oder `ISO A1`. |
| `sheetWidth` | number |  | Breite eines benutzerdefinierten Papierformats in maßstabsunabhängigen Einheiten. Nur relevant, wenn das Objekt ein benutzerdefiniertes Format verwendet. |
| `sheetHeight` | number |  | Höhe eines benutzerdefinierten Papierformats in maßstabsunabhängigen Einheiten. Nur relevant, wenn das Objekt ein benutzerdefiniertes Format verwendet. |
| `showGrids` | boolean |  | Gibt an, ob die Raster der Papierzonen angezeigt werden. |
| `sheetData` | object |  | Plandaten `{ "<field name>": value }`. Geschrieben werden nur Felder des Plandatenformats des Dokuments; [`getAnnotationObject`](#getannotationobject) führt sie als `sheetDataFieldNames` auf. Ein Wert, der keine Zeichenfolge ist, wird als JSON-Text gespeichert. |
| `params` | object |  | Rohe Plug-in-Parameter `{ "ParamName": value }`. Siehe [Plug-in-Parameter](Common.md#plug-in-parameter). |
| `class` | string |  | Erstellungsoption: Klasse des neuen Objekts; wird angelegt, falls sie noch nicht vorhanden ist. Siehe [Optionen zur Erstellung](Common.md#optionen-zur-erstellung). |
| `name` | string |  | Erstellungsoption: Name des neuen Objekts. |
| `select` | boolean |  | Erstellungsoption: neues Objekt auswählen. |
| `useClassAttributes` | boolean |  | Erstellungsoption: mit `class` auch die Attribute des neuen Objekts anhand der Klasse festlegen. |

**Ergebnis**

Die Objektreferenz des neuen Plankopfs (siehe [Objektreferenzen](Common.md#objektreferenzen)) und `style`, der Name des angewendeten Stils. Weicht vom angeforderten `style` ab, wenn dieser nicht gefunden wurde; wird ausgelassen, wenn der Name nicht gelesen werden kann. Es gibt kein `applied`. Fehler: `failed to create title block border: no title block border style is available in the drawing or in the Vectorworks content (a title block needs a style to get its graphics from)`. Ein fehlgeschlagener Aufruf wird zurückgerollt (`rolledBack`).


### getAnnotationObject

Liest einen Datenstempel oder Plankopf aus.

> **Auswirkung:** Nur lesen · **Risikostufe:** niedrig · **Rückgängig:** keiner · **Bei runToolBatch:** Zulässig

**Details**

Liest einen Datenstempel oder Plankopf anhand von UUID, Name oder Index aus. Beide melden den Namen `style`, `isStyled` und das Stil-Zubehör (eine Symboldefinition) unter `styleResource`. Ein Datenstempel meldet seine Verweislinie (`useLeader`, `leaderType`, `leaderLength`, `leaderAngle`, `shoulderLength`, `useMarker`, `leaderEnd`), seine Platzierung (`offset`, `horizontalPosition`, `moveBehaviour`, `alignToWalls`), Eignungskriterien, das beschriftete Objekt und die aktuell gedruckten `data`.

Ein Plankopf meldet seine Plangröße und `margins`, das Raster (`showGrids`, `horizontalZones`, `verticalZones`, `drawCropMarks`), `useAsTitleBlock`, `isActiveTitleBlock`, den Nordpfeil (`displayNorthArrow`, `northAngle`), den Zeichnungsstempel (`displayDrawingStamp`, `drawingStampText`), Plan-ID, -titel und -datum, `sheetData` mit den `sheetDataFieldNames` des Plandatensatzes sowie die `projectData` und `revisions` des Dokuments.

Einstellungen verwenden dieselben Schlüssel, Einheiten und Enum-Werte wie setAnnotationObject.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `uuid` | string |  | Referenz über UUID (bevorzugt). Siehe [Objektreferenzen](Common.md#objektreferenzen). |
| `name` | string |  | Referenz über Namen. |
| `index` | integer |  | Referenz über internen Index. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `kind` | `DataTag` oder `TitleBlockBorder`. |
| `style`, `isStyled`, `styleResource` | Der Stilname, die Angabe, ob das Objekt über einen Stil verfügt, und das Stil-Zubehör (eine Symboldfinition). |
| `taggedObject` | Nur für Datenstempel und nur bei bestehender Verknüpfung: Referenz des markierten Objekts. |
| `data` | Nur für Daten-Tags: `{ "<label>": "<printed text>" }`, die aktuell vom Stempel ausgegebenen Daten. |
| `sheetID`, `sheetTitle`, `sheetDate` | Nur Plankopf. |
| `latestIssueDate` | Nur für Planköpfe und nur, wenn eine Ausgabe erstellt wurde. |
| `sheetData` | Nur für Planköpfe: `{ "<field>": "<value>" }` des Plandatensatzes. `sheetDataFieldNames` listet die Feldnamen auf. |
| `projectData` | Nur für Planköpfe: dokumentweite Projektdaten, dieselben `projectData`, die [`getProjectData`](#getprojectdata) zurückgibt. |
| `revisions` | Nur für Planköpfe: Array aus `{ number, date, note, publishDate, recipients }`. |


### setAnnotationObject

Bearbeitet einen Datenstempel oder Plankopf.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: setAnnotationObject" · **Bei runToolBatch:** Ja

**Details**

Bearbeitet einen Datenstempel oder Plankopf anhand von UUID.

**Beide Arten:** `style` (wird bei Bedarf importiert) oder `removeStyle`: true, um das Objekt vom Stil zu lösen – dies wird zuerst angewendet; danach behält jeder Parameter seinen aktuellen Wert und kann für die einzelne Instanz bearbeitet werden.

**Datenstempel:** `useLeader`, `leaderType`, `leaderLength`, `leaderAngle` (Bogenmaß), `shoulderLength`, `useMarker` (Endzeichen am Ende der Verweislinie), `leaderEnd`, `offset`, `horizontalPosition` (Seite der Verweislinie, auf der der Text steht), `moveBehaviour` (was beim Ziehen des Stempels verschoben wird), `alignToWalls`, `useCriteria`, `criteria`.

**Plankopf:** `sheetSize`, `sheetWidth`, `sheetHeight`, `margins` (eine ausgelassene Seite behält ihren Wert), `showGrids`, `horizontalZones`, `verticalZones`, `drawCropMarks`, `useAsTitleBlock`, `isActiveTitleBlock` (der Plankopf, dessen Plandaten das Dokument ausliest; einer je Seite), `displayNorthArrow`, `northAngle` (Bogenmaß), `displayDrawingStamp`, `drawingStampText` (wird gedruckt, wenn der Parameter 'Stamp Text' den benutzerdefinierten Eintrag auswählt), die Objekte `sheetData` und `projectData` mit Feldnamen/Wert-Paaren. Ein Objekt `params` legt rohe Plug-in-Parameter fest. `applied` gibt für jede Einstellung an, ob sie geschrieben wurde.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `uuid` | string |  | Referenz über UUID (bevorzugt). Siehe [Objektreferenzen](Common.md#objektreferenzen). |
| `name` | string |  | Referenz über Namen. |
| `index` | integer |  | Referenz über internen Index. |
| `style` | string |  | Wird bei Bedarf importiert. |
| `useLeader` | boolean |  | Wird für Datenstempel verwendet. |
| `leaderLength` | number |  | Wird für Datenstempel verwendet. |
| `leaderAngle` | number |  | Wird für Datenstempel verwendet. Bogenmaß. |
| `shoulderLength` | number |  | Wird für Datenstempel verwendet. |
| `leaderEnd` | [Punkt](Common.md#punkte) |  | Wird für Datenstempel verwendet. |
| `offset` | [Punkt](Common.md#punkte) |  | Wird für Datenstempel verwendet. |
| `useCriteria` | boolean |  | Wird für Datenstempel verwendet. |
| `criteria` | string |  | Wird für Datenstempel verwendet. |
| `removeStyle` | boolean |  | Für beide Objekttypen. `true` löst das Objekt vor dem Schreiben der übrigen Einstellungen von seinem Stil: Jeder Parameter behält seinen Wert und kann danach für die Instanz bearbeitet werden. `false` bewirkt nichts. Ein `style` im selben Aufruf wendet erneut einen Stil an. |
| `leaderType` | string |  | Wird für Datenstempel verwendet. Einer von: `line`, `arc`, `bezier`. |
| `useMarker` | boolean |  | Wird für Datenstempel verwendet. Endzeichen am Ende der Verweislinie. |
| `horizontalPosition` | string |  | Wird für Datenstempel verwendet. Einer von: `left`, `right`, `auto`. |
| `moveBehaviour` | string |  | Wird für Datenstempel verwendet. Einer von: `entireTag`, `leaderEnd`. |
| `alignToWalls` | boolean |  | Wird für Datenstempel verwendet. |
| `sheetSize` | string |  | Wird für Planköpfe verwendet. |
| `sheetWidth` | number |  | Wird für Planköpfe verwendet. |
| `sheetHeight` | number |  | Wird für Planköpfe verwendet. |
| `showGrids` | boolean |  | Wird für Planköpfe verwendet. |
| `horizontalZones` | integer |  | Wird für Planköpfe verwendet. |
| `verticalZones` | integer |  | Wird für Planköpfe verwendet. |
| `useAsTitleBlock` | boolean |  | Wird für Planköpfe verwendet. |
| `northAngle` | number |  | Wird für Planköpfe verwendet. Bogenmaß. |
| `margins` | [Rechteck](Common.md#rechtecke) |  | Wird für Planköpfe verwendet. Eine ausgelassene Seite behält ihren Wert. |
| `drawCropMarks` | boolean |  | Wird für Planköpfe verwendet. |
| `isActiveTitleBlock` | boolean |  | Wird für Planköpfe verwendet. Der Plankopf, dessen Plandaten das Dokument ausliest; einer je Seite. |
| `displayNorthArrow` | boolean |  | Wird für Planköpfe verwendet. |
| `displayDrawingStamp` | boolean |  | Wird für Planköpfe verwendet. |
| `drawingStampText` | string |  | Wird für Planköpfe verwendet. Wird gedruckt, wenn der Parameter 'Stamp Text' den benutzerdefinierten Eintrag auswählt. |
| `sheetData` | object |  | Wird für Planköpfe verwendet. |
| `projectData` | object |  | Für den Planköpfe. Name-Wert-Paare der dokumentweiten Projektdaten, die alle Planköpfe gemeinsam haben. Schreibt dieselben Daten wie [`setProjectData`](#setprojectdata): Nur Felder des Projektdatensatzes werden geschrieben; Werte, die keine Zeichenfolgen sind, werden als JSON-Text gespeichert. |
| `params` | object |  | Rohe Plug-in-Parameter `{ "ParamName": value }`. Siehe [Parameter für Intelligente Objekte](Common.md#plug-in-parameter). |

**Ergebnis**

| Eintrag | Beschreibung |
|---|---|
| `<setting>` | `true`, wenn Vectorworks den Wert übernommen hat; `false`, wenn der Wert abgelehnt oder nicht in den Typ der Einstellung konvertiert werden konnte. |
| `removeStyle` | Nur wenn `removeStyle` `true` war: Gibt an, ob das Objekt von seinem Stil gelöst wurde. |
| `sheetData` | Nur für Planköpfe: `{ "<field name>": true or false }`, ein Eintrag pro angegebenem Feld. |
| `projectData` | Nur für Planköpfe: dasselbe für die Projektdaten. |
| `params` | `{ "<name>": true or false }` für die rohen Plug-in-Parameter. |


### tagObject

Ordnet einem Objekt einen Datenstempel zu oder löst die Zuordnung.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: tagObject" · **Bei runToolBatch:** Ja

**Details**

Ordnet den anhand von UUID/Name/Index angegebenen Datenstempel dem durch `objectUuid` angegebenen Objekt zu, damit der Stempel seine Daten daraus ausliest, oder löst die Zuordnung mit `action` gleich "detach" wieder.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `uuid` | string |  | Referenz über UUID (bevorzugt). Siehe [Objektreferenzen](Common.md#objektreferenzen). |
| `name` | string |  | Referenz über Namen. |
| `index` | integer |  | Referenz über internen Index. |
| `objectUuid` | string |  | UUID des Zielobjekts. |
| `action` | string |  | Einer von: `attach`, `detach`. |

**Ergebnis**

| Aktion | Ergebnis |
|---|---|
| attach | `{ "attached": true, "taggedObject": <object reference> }`. Der Stempel liest nun seine Daten aus dem Objekt aus; die bisherige Zuordnung wird ersetzt. |
| detach | `{ "detached": <boolean> }`: `true` wenn der Stempel ein zu trennendes Objekt enthielt (Vectorworks gibt keine Auskunft darüber, ob es getrennt wurde); `false` wenn er keins hatte. |


### getObjectTags

Listet die einem Objekt zugeordneten Datenstempel auf.

> **Auswirkung:** Nur lesen · **Risikostufe:** niedrig · **Rückgängig:** keiner · **Bei runToolBatch:** Zulässig

**Details**

Listet die Datenstempel auf, die dem anhand von UUID, Name oder Index angegebenen Objekt zugeordnet sind, und meldet, ob Objekte dieser Art überhaupt beschriftet werden können.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `uuid` | string |  | Referenz über UUID (bevorzugt). Siehe [Objektreferenzen](Common.md#objektreferenzen). |
| `name` | string |  | Referenz über Namen. |
| `index` | integer |  | Referenz über internen Index. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `object` | Objektreferenz (siehe [Objektreferenzen](Common.md#objektreferenzen)). |
| `canBeTagged` | Gibt an, ob ein Datenstempel an Objekte dieser Art angefügt werden kann. |
| `tags` | Array der Referenzen von Datenstempel, die an das Objekt angefügt sind; leer, wenn keine vorhanden sind. |


### getProjectData

Liest die Plankopf-Projektdaten des Dokuments aus.

> **Auswirkung:** Nur lesen · **Risikostufe:** niedrig · **Rückgängig:** keiner · **Bei runToolBatch:** Zulässig

**Details**

Liest die Plankopf-Projektdaten des Dokuments aus: benannte Felder, die von allen Planköpfen gemeinsam verwendet werden, z. B. Projektname, Auftraggeber und Adresse. Gibt `projectData` (Feldnamen/Wert-Paare) und `projectDataFieldNames` (die Felder des Projekt-Datenformats des Dokuments in der Formatreihenfolge) zurück. Das Werkzeug benötigt keine Argumente.

**Parameter**

Dieses Werkzeug benötigt keine Parameter.

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `projectData` | Name-Wert-Paare der Projektdaten. |
| `projectDataFieldNames` | Array der Feldnamen des Projektdatenformats in Formatreihenfolge. |


### setProjectData

Schreibt die Plankopf-Projektdaten des Dokuments.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: setProjectData" · **Bei runToolBatch:** Ja

**Details**

Schreibt die Plankopf-Projektdaten des Dokuments. `projectData` ist ein Objekt aus Feldnamen/Wert-Paaren; es werden nur Felder geschrieben, die bereits im Projekt-Datensatz vorhanden sind (siehe getProjectData). Anschließend werden alle Planköpfe in der Zeichnung aktualisiert.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `projectData` | object | Ja | Name-Wert-Paare der Felder `{ "<field name>": value }`. Geschrieben werden nur Felder des Projektdatensatzes (siehe [`getProjectData`](#getprojectdata)). Werte, die keine Zeichenfolgen sind, werden als JSON-Text gespeichert. |

**Ergebnis**

`{ "applied": { "<field name>": true or false } }`, ein Eintrag pro angegebenem Feld. Ein Feld, das nicht im Projektdatensatz vorkommt, hat den Wert `false` und wird nicht erstellt. Fehler: `provide 'projectData' as an object of field name / value pairs` (das Argument fehlt oder ist kein Objekt). Ein fehlgeschlagener Aufruf wird zurückgerollt (`rolledBack`).


## Dimensioning

> **Gruppe:** `Dimensioning` · **Gruppen-ID:** `dimensioning` · **Standardmäßig aktiv:** Nein · **Risikostufe:** mittel · **Werkzeuge:** 8

**Lineare, Winkel-, Bogen- und Radiusbemaßungen sowie Achsenkreuze.**

Die Zeichnung mit Bemaßungen versehen: lineare (gebundene, horizontale, vertikale, ungebundene/diagonale und Ordinatenbemaßungen), Winkel-, Bogen- und Radius-/Durchmesserbemaßungen sowie Achsenkreuze. Eine Bemaßung ist ein natives Vectorworks-Objekt, kein Intelligentes Objekt: Sie misst zwei Weltpunkte (bei einer Winkelbemaßung einen Scheitelpunkt und zwei Schenkel, bei einer Radiusbemaßung einen Mittelpunkt und einen Kreis) und gibt den Messwert anhand eines Bemaßungsstandards aus.

Die Art einer Bemaßung wird beim Erstellen festgelegt – eine lineare Bemaßung kann nicht nachträglich zu einer Winkelbemaßung werden. Wählen Sie daher von Anfang an das passende Erstellungswerkzeug. Der Bemaßungsstandard (eine im Dokument gespeicherte ISO-/ANSI-/Architektur- oder benutzerdefinierte Vorgabe) bestimmt die Maßlinien-Endzeichen, Hilfslinienlängen, Textgröße und Formatierung des Werts. Diese Längen sind Papiermaße, sodass eine Bemaßung unabhängig vom Ebenenmaßstab dieselbe Druckgröße beibehält; `offset`, Punktkoordinaten und Messwert werden immer in maßstabsunabhängigen Einheiten angegeben.

Mit `unit` wird festgelegt, welche Dokumenteinstellung für Bemaßungseinheiten den Wert formatiert. Text kann mit `leaderText`/`trailerText`/`noteText` ersetzt oder ergänzt werden; außerdem kann neben dem ersten Wert ein zweiter Wert in einer sekundären Einheit ausgegeben werden. Eine Bemaßung kann assoziativ sein: Mit `associate` wird sie an die Geometrie unter ihren Endpunkten gebunden (`associateSelectedOnly` beschränkt dies auf die ausgewählten Objekte) und folgt ihr, wenn diese Geometrie verschoben wird.

Alle Winkel in dieser Gruppe werden im Bogenmaß angegeben. Eine Achsenkreuz ist kein Bemaßungsobjekt, sondern eine Gruppe von Liniensegmenten in der Bemaßungsklasse; sie wird daher mit den allgemeinen Objektwerkzeugen ausgelesen und bearbeitet. Jede Änderung wird als eigener benannter, rückgängig zu machender Vectorworks-Vorgang ausgeführt. Die Erstellungswerkzeuge geben außerdem `applied` (true/false je geschriebener Einstellung, einschließlich `associate`) zurück, wenn Einstellungen angegeben wurden.

| Werkzeug | Auswirkung | Risikostufe | Zusammenfassung |
|---|---|---|---|
| [`createLinearDimension`](#createlineardimension) | Bearbeiten | mittel | Erstellt eine gebundene, horizontale, vertikale, ungebundene oder Ordinatenbemaßung. |
| [`createAngularDimension`](#createangulardimension) | Bearbeiten | mittel | Erstellt eine Winkelbemaßung. |
| [`createArcLengthDimension`](#createarclengthdimension) | Bearbeiten | mittel | Erstellt eine Bogenbemaßung. |
| [`createRadialDimension`](#createradialdimension) | Bearbeiten | mittel | Erstellt eine Radius- oder Durchmesserbemaßung. |
| [`createCenterMark`](#createcentermark) | Bearbeiten | mittel | Erstellt ein Achsenkreuz für ein rundes Element. |
| [`getDimension`](#getdimension) | Nur lesen | niedrig | Liest Art, Messpunkte, Wert und Texteinstellungen einer Bemaßung aus. 
| [`setDimension`](#setdimension) | Bearbeiten | mittel | Bearbeitet eine Bemaßung. |
| [`getObjectDimensions`](#getobjectdimensions) | Nur lesen | niedrig | Listet die einem Objekt zugeordneten Bemaßungen auf. |

### createLinearDimension

Erstellt eine gebundene, horizontale, vertikale, ungebundene oder Ordinatenbemaßung.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: createLinearDimension" · **Bei runToolBatch:** Ja

**Details**

Erstellt eine lineare Bemaßung des Abstands zwischen `start` und `end`; die Maßlinie liegt im Abstand `offset` (maßstabsunabhängigen Einheiten) von den Punkten. `mode` legt die Art fest: "constrained" (Standardwert) misst den auf eine feste Richtung projizierten Abstand – `angle` (Bogenmaß) gibt diese Richtung an, andernfalls folgt sie von start nach end; "horizontal" und "vertical" sind die achsenparallelen Kurzformen; "unconstrained" (diagonal) misst den tatsächlichen Abstand entlang start → end; "ordinate" misst `end` vom Bezugspunkt `start` entlang `angle`.

Die beiden Punkte dürfen nicht zusammenfallen.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `start` | [Punkt](Common.md#punkte) | Ja | Erster Messpunkt in maßstabsunabhängigen Einheiten. |
| `end` | [Punkt](Common.md#punkte) | Ja | Zweiter Messpunkt in maßstabsunabhängigen Einheiten. |
| `offset` | number |  | Abstand der Maßlinie von der gemessenen Geometrie in maßstabsunabhängigen Einheiten. |
| `angle` | number |  | Winkel im Bogenmaß, gegen den Uhrzeigersinn. |
| `mode` | string |  | Einer von: `constrained`, `horizontal`, `vertical`, `unconstrained`, `ordinate`. |
| `startWitness` | boolean |  | Hilfslinie am Anfang anzeigen. |
| `endWitness` | boolean |  | Hilfslinie am Ende anzeigen. |
| `witnessOverride` | integer |  | Hilfslinien: 0 gemäß Standard, 1 eine benutzerdefinierte Länge, 2 Länge je Hilfslinie, 3 einen benutzerdefinierten Abstand, 4 Abstand je Hilfslinie. |
| `startWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Anfang. |
| `endWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Ende. |
| `startWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Anfang. |
| `endWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Ende. |
| `arrowsInside` | boolean |  | Pfeile innerhalb der Hilfslinien platzieren. |
| `leaderLine` | boolean |  | Maßlinie anzeigen. |
| `showValue` | boolean |  | Messwert ausgeben. |
| `leaderText` | string |  | Vor dem Wert ausgegebener Text. |
| `trailerText` | string |  | Nach dem Wert ausgegebener Text. |
| `boxText` | boolean |  | Wert mit einem Rahmen versehen. |
| `precision` | integer |  | Dezimalstellen; Bruchmaße: 0–6 = 1/1 bis 1/64; Winkel: 1 Grad, 2 Grad/Minute, 3 Grad/Minute/Sekunde. |
| `showSecondaryValue` | boolean |  | Wert zusätzlich in der sekundären Einheit ausgeben. |
| `secondaryLeaderText` | string |  | Vor dem sekundären Wert ausgegebener Text. |
| `secondaryTrailerText` | string |  | Nach dem sekundären Wert ausgegebener Text. |
| `secondaryBoxText` | boolean |  | Sekundären Wert mit einem Rahmen versehen. |
| `secondaryPrecision` | integer |  | Genauigkeit des sekundären Werts (wie `precision`). |
| `noteText` | string |  | Der Bemaßung hinzugefügter Hinweistext. |
| `textPositionAutomatic` | boolean |  | Textposition automatisch festlegen. |
| `textInside` | boolean |  | Text innerhalb der Hilfslinien platzieren. |
| `textFlipped` | boolean |  | Text spiegeln. |
| `textRotation` | integer |  | Textdrehung: 0 ausgerichtet, 1 horizontal, 2 horizontal/vertikal. |
| `textOffsetAlongLine` | number |  | Textabstand entlang der Maßlinie. |
| `textOffsetAboveLine` | number |  | Textabstand oberhalb der Maßlinie. |
| `fontSize` | number |  | Schriftgröße in Punkten. |
| `fontStyle` | integer |  | Summe aus 1 fett, 2 kursiv, 4 unterstrichen. |
| `textStyle` | string |  | Name oder Ressourcen-UUID eines Textstils; eine leere Zeichenfolge bedeutet keinen Stil. |
| `toleranceType` | integer |  | Toleranz: 0 keine, 1 einfach, 2 doppelt, 3 Grenzmaß. |
| `tolerancePlus` | number |  | Oberer Toleranzwert. |
| `toleranceMinus` | number |  | Unterer Toleranzwert. |
| `standard` | string |  | Name des Bemaßungsstandards. |
| `standardIndex` | integer |  | Bemaßungsstandard nach Index: größer 0 integriert, kleiner 0 benutzerdefiniert. |
| `unit` | integer |  | 0 für Dokumenteinheiten, andernfalls der Index einer Einstellung für Bemaßungseinheiten. |
| `associate` | boolean |  | Bemaßung an die Geometrie unter ihren Endpunkten binden. |
| `associateSelectedOnly` | boolean |  | Mit `associate`: nur an ausgewählte Objekte binden. |
| `params` | object |  | Rohe Plug-in-Parameter `{ "ParamName": value }`. Siehe [Parameter für Intelligente Objekte](Common.md#plug-in-parameter). |
| `class` | string |  | Erstellungsoption: Klasse des neuen Objekts; wird angelegt, falls sie noch nicht vorhanden ist. Siehe [Optionen zur Erstellung](Common.md#optionen-zur-erstellung). |
| `name` | string |  | Erstellungsoption: Name des neuen Objekts. |
| `select` | boolean |  | Erstellungsoption: neues Objekt auswählen. |
| `useClassAttributes` | boolean |  | Erstellungsoption: mit `class` auch die Attribute des neuen Objekts anhand der Klasse festlegen. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `value` | Ausgegebener Wert: Abstand zwischen den Punkten, bei einer gebundenen Bemaßung auf die Richtung der Maßlinie projiziert. |
| `direction` | Richtung der Maßlinie in Radiant von der X-Achse (bei ungebundenen Bemaßung von `start` nach `end`). |
| `applied` | Für jede geschriebene Einstellung; `start` und `end` werden gemeinsam als `points` gemeldet. |


### createAngularDimension

Erstellt eine Winkelbemaßung.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: createAngularDimension" · **Bei runToolBatch:** Ja

**Details**

Erstellt am `vertex` eine Winkelbemaßung des gegen den Uhrzeigersinn gemessenen Winkels zwischen den beiden Schenkeln; der Bogen liegt im Abstand `offset` (maßstabsunabhängige Einheiten) vom Eckpunkt. Die Schenkel werden entweder als `firstLegPoint`/`secondLegPoint` (ein beliebiger Punkt auf dem jeweiligen Schenkel) oder als `startAngle`/`endAngle` im Bogenmaß zusammen mit einer `legLength` angegeben. Bei `referenceAngle` true misst die Bemaßung einen einzelnen Schenkel zum Bezugswinkel und zeichnet nur eine Hilfslinie. Der Messwert wird als `value` im Bogenmaß zurückgegeben.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `vertex` | [Punkt](Common.md#punkte) | Ja | Bei Winkelbemaßungen: der Eckpunkt des Winkels. |
| `firstLegPoint` | [Punkt](Common.md#punkte) |  | Beliebiger Punkt auf dem ersten Schenkel. |
| `secondLegPoint` | [Punkt](Common.md#punkte) |  | Ein beliebiger Punkt auf dem jeweiligen Schenkel. |
| `startAngle` | number |  | Startwinkel im Bogenmaß, gegen den Uhrzeigersinn. |
| `endAngle` | number |  | Endwinkel im Bogenmaß, gegen den Uhrzeigersinn. |
| `legLength` | number |  | Bei Angabe von `startAngle` und `endAngle`: Schenkellänge in maßstabsunabhängigen Einheiten. Standard 1; muss größer als 0 sein. |
| `offset` | number |  | Abstand der Maßlinie von der Messgeometrie in maßstabsunabhängigen Einheiten. |
| `referenceAngle` | boolean |  | Bei Winkelbemaßungen: einen einzelnen Schenkel zum Bezugswinkel messen. |
| `startWitness` | boolean |  | Hilfslinie am Anfang anzeigen. |
| `endWitness` | boolean |  | Hilfslinie am Ende anzeigen. |
| `witnessOverride` | integer |  | Hilfslinien: 0 gemäß Standard, 1 eine benutzerdefinierte Länge, 2 Länge je Hilfslinie, 3 einen benutzerdefinierten Abstand, 4 Abstand je Hilfslinie. |
| `startWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Anfang. |
| `endWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Ende. |
| `startWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Anfang. |
| `endWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Ende. |
| `arrowsInside` | boolean |  | Pfeile innerhalb der Hilfslinien platzieren. |
| `leaderLine` | boolean |  | Maßlinie anzeigen. |
| `showValue` | boolean |  | Messwert ausgeben. |
| `leaderText` | string |  | Vor dem Wert ausgegebener Text. |
| `trailerText` | string |  | Nach dem Wert ausgegebener Text. |
| `boxText` | boolean |  | Wert mit einem Rahmen versehen. |
| `precision` | integer |  | Dezimalstellen; Bruchmaße: 0–6 = 1/1 bis 1/64; Winkel: 1 Grad, 2 Grad/Minute, 3 Grad/Minute/Sekunde. |
| `showSecondaryValue` | boolean |  | Wert zusätzlich in der sekundären Einheit ausgeben. |
| `secondaryLeaderText` | string |  | Vor dem sekundären Wert ausgegebener Text. |
| `secondaryTrailerText` | string |  | Nach dem sekundären Wert ausgegebener Text. |
| `secondaryBoxText` | boolean |  | Sekundären Wert mit einem Rahmen versehen. |
| `secondaryPrecision` | integer |  | Genauigkeit des sekundären Werts (wie `precision`). |
| `noteText` | string |  | Der Bemaßung hinzugefügter Hinweistext. |
| `textPositionAutomatic` | boolean |  | Textposition automatisch festlegen. |
| `textInside` | boolean |  | Text innerhalb der Hilfslinien platzieren. |
| `textFlipped` | boolean |  | Text spiegeln. |
| `textRotation` | integer |  | Textdrehung: 0 ausgerichtet, 1 horizontal, 2 horizontal/vertikal. |
| `textOffsetAlongLine` | number |  | Textabstand entlang der Maßlinie. |
| `textOffsetAboveLine` | number |  | Textabstand oberhalb der Maßlinie. |
| `fontSize` | number |  | Schriftgröße in Punkten. |
| `fontStyle` | integer |  | Summe aus 1 fett, 2 kursiv, 4 unterstrichen. |
| `textStyle` | string |  | Name oder Zubehör-UUID eines Textstils; eine leere Zeichenfolge bedeutet keinen Stil. |
| `toleranceType` | integer |  | Toleranz: 0 keine, 1 einfach, 2 doppelt, 3 Grenzmaß. |
| `tolerancePlus` | number |  | Oberer Toleranzwert. |
| `toleranceMinus` | number |  | Unterer Toleranzwert. |
| `standard` | string |  | Name des Bemaßungsstandards. |
| `standardIndex` | integer |  | Bemaßungsstandard nach Index: größer 0 integriert, kleiner 0 benutzerdefiniert. |
| `unit` | integer |  | 0 für Dokumenteinheiten, andernfalls der Index einer Einstellung für Bemaßungseinheiten. |
| `associate` | boolean |  | Bemaßung an die Geometrie unter ihren Endpunkten binden. |
| `associateSelectedOnly` | boolean |  | Mit `associate`: nur an ausgewählte Objekte binden. |
| `params` | object |  | Rohe Plug-in-Parameter `{ "ParamName": value }`. Siehe [Parameter für Intelligente Objekte](Common.md#plug-in-parameter). |
| `class` | string |  | Erstellungsoption: Klasse des neuen Objekts; wird angelegt, falls sie noch nicht vorhanden ist. Siehe [Optionen zur Erstellung](Common.md#optionen-zur-erstellung). |
| `name` | string |  | Erstellungsoption: Name des neuen Objekts. |
| `select` | boolean |  | Erstellungsoption: neues Objekt auswählen. |
| `useClassAttributes` | boolean |  | Erstellungsoption: mit `class` auch die Attribute des neuen Objekts anhand der Klasse festlegen. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `vertex` | Scheitelpunkt in maßstabsunabhängigen Einheiten. |
| `startAngle` | Anfangswinkel des gemessenen Winkels in Radiant. |
| `endAngle` | Endwinkel des gemessenen Winkels in Radiant. |
| `value` | Gemessener Winkel in Radiant, gegen den Uhrzeigersinn vom ersten zum zweiten Schenkel, im Bereich [0, 2π). |
| `referenceAngle` | Gibt an, ob die Bemaßung relativ zur Bezugsrichtung gemessen wird. |
| `applied` | Für jede geschriebene Einstellung. |


### createArcLengthDimension

Erstellt eine Bogenbemaßung.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: createArcLengthDimension" · **Bei runToolBatch:** Ja

**Details**

Erstellt eine Bogenbemaßung der Länge entlang eines Bogens; der Bemaßungsbogen liegt im Abstand `offset` (maßstabsunabhängige Einheiten) außerhalb des Bogens. Der Bogen wird entweder mit `start`, `end` und `center` angegeben (`clockwise` bestimmt, welcher der beiden Bögen zwischen den Punkten gemessen wird) oder mit `center`, `radius`, `startAngle` und `sweepAngle` im Bogenmaß (ein negativer Drehwinkel verläuft im Uhrzeigersinn).

`witnessPerpendicularToChord` zeichnet die Hilfslinien senkrecht zur Sehne statt radial; `arcIndicator` (Standardwert true) setzt das Bogensymbol vor den Wert.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `start` | [Punkt](Common.md#punkte) |  | Erster Messpunkt in maßstabsunabhängigen Einheiten. |
| `end` | [Punkt](Common.md#punkte) |  | Zweiter Messpunkt in maßstabsunabhängigen Einheiten. |
| `center` | [Punkt](Common.md#punkte) | Ja | Mit `clockwise` wird festgelegt, welcher der beiden Bögen zwischen den Punkten gemessen wird. |
| `radius` | number |  | Radius in maßstabsunabhängigen Einheiten. |
| `startAngle` | number |  | Startwinkel im Bogenmaß, gegen den Uhrzeigersinn. |
| `sweepAngle` | number |  | Drehwinkel im Bogenmaß; positive Werte drehen gegen den Uhrzeigersinn. |
| `offset` | number |  | Abstand der Maßlinie von der gemessenen Geometrie in maßstabsunabhängigen Einheiten. |
| `clockwise` | boolean |  | Den Bogen zwischen den Punkten im Uhrzeigersinn messen. |
| `witnessPerpendicularToChord` | boolean |  | Hilfslinien senkrecht zur Sehne statt radial zeichnen. Standard `false`. |
| `arcIndicator` | boolean |  | Das Bogensymbol vor dem Wert ausgeben. Standard `true`. |
| `startWitness` | boolean |  | Hilfslinie am Anfang anzeigen. |
| `endWitness` | boolean |  | Hilfslinie am Ende anzeigen. |
| `witnessOverride` | integer |  | Hilfslinien: 0 gemäß Standard, 1 eine benutzerdefinierte Länge, 2 Länge je Hilfslinie, 3 einen benutzerdefinierten Abstand, 4 Abstand je Hilfslinie. |
| `startWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Anfang. |
| `endWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Ende. |
| `startWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Anfang. |
| `endWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Ende. |
| `arrowsInside` | boolean |  | Pfeile innerhalb der Hilfslinien platzieren. |
| `leaderLine` | boolean |  | Maßlinie anzeigen. |
| `showValue` | boolean |  | Messwert ausgeben. |
| `leaderText` | string |  | Vor dem Wert ausgegebener Text. |
| `trailerText` | string |  | Nach dem Wert ausgegebener Text. |
| `boxText` | boolean |  | Wert mit einem Rahmen versehen. |
| `precision` | integer |  | Dezimalstellen; Bruchmaße: 0–6 = 1/1 bis 1/64; Winkel: 1 Grad, 2 Grad/Minute, 3 Grad/Minute/Sekunde. |
| `showSecondaryValue` | boolean |  | Wert zusätzlich in der sekundären Einheit ausgeben. |
| `secondaryLeaderText` | string |  | Vor dem sekundären Wert ausgegebener Text. |
| `secondaryTrailerText` | string |  | Nach dem sekundären Wert ausgegebener Text. |
| `secondaryBoxText` | boolean |  | Sekundären Wert mit einem Rahmen versehen. |
| `secondaryPrecision` | integer |  | Genauigkeit des sekundären Werts (wie `precision`). |
| `noteText` | string |  | Der Bemaßung hinzugefügter Hinweistext. |
| `textPositionAutomatic` | boolean |  | Textposition automatisch festlegen. |
| `textInside` | boolean |  | Text innerhalb der Hilfslinien platzieren. |
| `textFlipped` | boolean |  | Text spiegeln. |
| `textRotation` | integer |  | Textdrehung: 0 ausgerichtet, 1 horizontal, 2 horizontal/vertikal. |
| `textOffsetAlongLine` | number |  | Textabstand entlang der Maßlinie. |
| `textOffsetAboveLine` | number |  | Textabstand oberhalb der Maßlinie. |
| `fontSize` | number |  | Schriftgröße in Punkten. |
| `fontStyle` | integer |  | Summe aus 1 fett, 2 kursiv, 4 unterstrichen. |
| `textStyle` | string |  | Name oder Zubehör-UUID eines Textstils; eine leere Zeichenfolge bedeutet keinen Stil. |
| `toleranceType` | integer |  | Toleranz: 0 keine, 1 einfach, 2 doppelt, 3 Grenzmaß. |
| `tolerancePlus` | number |  | Oberer Toleranzwert. |
| `toleranceMinus` | number |  | Unterer Toleranzwert. |
| `standard` | string |  | Name des Bemaßungsstandards. |
| `standardIndex` | integer |  | Bemaßungsstandard nach Index: größer 0 integriert, kleiner 0 benutzerdefiniert. |
| `unit` | integer |  | 0 für Dokumenteinheiten, andernfalls der Index einer Einstellung für Bemaßungseinheiten. |
| `associate` | boolean |  | Bemaßung an die Geometrie unter ihren Endpunkten binden. |
| `associateSelectedOnly` | boolean |  | Mit `associate`: nur an ausgewählte Objekte binden. |
| `params` | object |  | Rohe Plug-in-Parameter `{ "ParamName": value }`. Siehe [Parameter für Intelligente Objekte](Common.md#plug-in-parameter). |
| `class` | string |  | Erstellungsoption: Klasse des neuen Objekts; wird angelegt, falls sie noch nicht vorhanden ist. Siehe [Optionen zur Erstellung](Common.md#optionen-zur-erstellung). |
| `name` | string |  | Erstellungsoption: Name des neuen Objekts. |
| `select` | boolean |  | Erstellungsoption: neues Objekt auswählen. |
| `useClassAttributes` | boolean |  | Erstellungsoption: mit `class` auch die Attribute des neuen Objekts anhand der Klasse festlegen. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `center` | Mittelpunkt des Bogens in maßstabsunabhängigen Einheiten. |
| `radius` | Radius des Bogens in maßstabsunabhängigen Einheiten. |
| `startAngle` | Anfangswinkel des gemessenen Bogens in Radiant. |
| `sweepAngle` | Signierter Winkelbereich des gemessenen Bogens in Radiant (negativ bedeutet im Uhrzeigersinn). |
| `value` | Ausgegebener Wert: Bogen in maßstabsunabhängigen Einheiten. |
| `applied` | Für jede geschriebene Einstellung. |


### createRadialDimension

Erstellt eine Radius- oder Durchmesserbemaßung.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: createRadialDimension" · **Bei runToolBatch:** Ja

**Details**

Erstellt eine Radiusbemaßung für einen Kreis mit Mittelpunkt `center`; die Maßlinie liegt im Abstand `offset` (maßstabsunabhängige Einheiten) außerhalb des Kreises. `mode` "radial" (Standardwert) gibt den Radius aus, "diametrical" den Kreisdurchmesser. Der Kreis wird entweder mit `radius` (oder `diameter`) und dem Winkel `angle` im Bogenmaß angegeben, in dem die Maßlinie vom Mittelpunkt ausgeht, oder mit `pointOnCircle`, auf den die Maßlinie zeigt. `compact` zeichnet die verkürzte Radiusdarstellung, die am Kreis endet, statt bis zum Mittelpunkt zu verlaufen.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `center` | [Punkt](Common.md#punkte) | Ja | Mittelpunkt. |
| `radius` | number |  | Radius in maßstabsunabhängigen Einheiten. |
| `diameter` | number |  | Durchmesser in maßstabsunabhängigen Einheiten. |
| `angle` | number |  | Winkel im Bogenmaß, gegen den Uhrzeigersinn. |
| `pointOnCircle` | [Punkt](Common.md#punkte) |  | Punkt auf dem Kreis, auf den die Führungslinie zeigt, in maßstabsunabhängigen Einheiten. Hat Vorrang vor `radius`, `diameter` und `angle`. |
| `offset` | number |  | Abstand der Maßlinie von der gemessenen Geometrie in maßstabsunabhängigen Einheiten. |
| `compact` | boolean |  | Radiusbemaßungen: verkürzte Darstellung, die am Kreis endet. |
| `mode` | string |  | Einer von: `radial`, `diametrical`. |
| `startWitness` | boolean |  | Hilfslinie am Anfang anzeigen. |
| `endWitness` | boolean |  | Hilfslinie am Ende anzeigen. |
| `witnessOverride` | integer |  | Hilfslinien: 0 gemäß Standard, 1 eine benutzerdefinierte Länge, 2 Länge je Hilfslinie, 3 einen benutzerdefinierten Abstand, 4 Abstand je Hilfslinie. |
| `startWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Anfang. |
| `endWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Ende. |
| `startWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Anfang. |
| `endWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Ende. |
| `arrowsInside` | boolean |  | Pfeile innerhalb der Hilfslinien platzieren. |
| `leaderLine` | boolean |  | Maßlinie anzeigen. |
| `showValue` | boolean |  | Messwert ausgeben. |
| `leaderText` | string |  | Vor dem Wert ausgegebener Text. |
| `trailerText` | string |  | Nach dem Wert ausgegebener Text. |
| `boxText` | boolean |  | Wert mit einem Rahmen versehen. |
| `precision` | integer |  | Dezimalstellen; Bruchmaße: 0–6 = 1/1 bis 1/64; Winkel: 1 Grad, 2 Grad/Minute, 3 Grad/Minute/Sekunde. |
| `showSecondaryValue` | boolean |  | Wert zusätzlich in der sekundären Einheit ausgeben. |
| `secondaryLeaderText` | string |  | Vor dem sekundären Wert ausgegebener Text. |
| `secondaryTrailerText` | string |  | Nach dem sekundären Wert ausgegebener Text. |
| `secondaryBoxText` | boolean |  | Sekundären Wert mit einem Rahmen versehen. |
| `secondaryPrecision` | integer |  | Genauigkeit des sekundären Werts (wie `precision`). |
| `noteText` | string |  | Der Bemaßung hinzugefügter Hinweistext. |
| `textPositionAutomatic` | boolean |  | Textposition automatisch festlegen. |
| `textInside` | boolean |  | Text innerhalb der Hilfslinien platzieren. |
| `textFlipped` | boolean |  | Text spiegeln. |
| `textRotation` | integer |  | Textdrehung: 0 ausgerichtet, 1 horizontal, 2 horizontal/vertikal. |
| `textOffsetAlongLine` | number |  | Textabstand entlang der Maßlinie. |
| `textOffsetAboveLine` | number |  | Textabstand oberhalb der Maßlinie. |
| `fontSize` | number |  | Schriftgröße in Punkten. |
| `fontStyle` | integer |  | Summe aus 1 fett, 2 kursiv, 4 unterstrichen. |
| `textStyle` | string |  | Name oder Zubehör-UUID eines Textstils; eine leere Zeichenfolge bedeutet keinen Stil. |
| `toleranceType` | integer |  | Toleranz: 0 keine, 1 einfach, 2 doppelt, 3 Grenzmaß. |
| `tolerancePlus` | number |  | Oberer Toleranzwert. |
| `toleranceMinus` | number |  | Unterer Toleranzwert. |
| `standard` | string |  | Name des Bemaßungsstandards. |
| `standardIndex` | integer |  | Bemaßungsstandard nach Index: größer 0 integriert, kleiner 0 benutzerdefiniert. |
| `unit` | integer |  | 0 für Dokumenteinheiten, andernfalls der Index einer Einstellung für Bemaßungseinheiten. |
| `associate` | boolean |  | Bemaßung an die Geometrie unter ihren Endpunkten binden. |
| `associateSelectedOnly` | boolean |  | Mit `associate`: nur an ausgewählte Objekte binden. |
| `params` | object |  | Rohe Plug-in-Parameter `{ "ParamName": value }`. Siehe [Parameterfür Intelligente Objekte](Common.md#plug-in-parameter). |
| `class` | string |  | Erstellungsoption: Klasse des neuen Objekts; wird angelegt, falls sie noch nicht vorhanden ist. Siehe [Optionen zur Erstellung](Common.md#optionen-zur-erstellung). |
| `name` | string |  | Erstellungsoption: Name des neuen Objekts. |
| `select` | boolean |  | Erstellungsoption: neues Objekt auswählen. |
| `useClassAttributes` | boolean |  | Erstellungsoption: mit `class` auch die Attribute des neuen Objekts anhand der Klasse festlegen. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `diametrical` | `true` für eine Durchmesserbemaßung. |
| `center` | Mittelpunkt des Kreises in maßstabsunabhängigen Einheiten. |
| `radius` | Radius in maßstabsunabhängigen Einheiten. |
| `diameter` | Durchmesser in maßstabsunabhängigen Einheiten. |
| `angle` | Richtung der Bemaßung in Radiant von der X-Achse. |
| `value` | Ausgegebener Wert: Durchmesser bei einer Durchmesserbemaßung, andernfalls Radius. |
| `applied` | Für jede geschriebene Einstellung. |


### createCenterMark

Erstellt ein Achsenkreuz für ein rundes Element.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: createCenterMark" · **Bei runToolBatch:** Ja

**Details**

Erstellt ein Achsenkreuz: ein Kreuz, optional mit vier Verlängerungssegmenten, das den Mittelpunkt eines runden Elements kennzeichnet. Es ist eine Gruppe von Linien in der Bemaßungsklasse, kein Bemaßungsobjekt. Mit `objectUuid` wird der Mittelpunkt des Begrenzungsrahmens eines vorhandenen Objekts markiert; alternativ werden `center` und `radius` des Elements angegeben. Ohne explizite Größen stammen die Längen von Kreuz, Lücke und Verlängerungen aus dem aktiven Bemaßungsstandard und werden auf den Ebenenmaßstab umgerechnet.

`spokeLength`, `gap` und `extension` überschreiben diese Werte mit Längen in maßstabsunabhängigen Einheiten; die Verlängerungssegmente entfallen, wenn der Kreis zu klein für sie ist.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `center` | [Punkt](Common.md#punkte) |  | Mittelpunkt. |
| `radius` | number |  | Radius in maßstabsunabhängigen Einheiten. |
| `objectUuid` | string |  | UUID des Zielobjekts. |
| `spokeLength` | number |  | Länge jedes Kreuzarms vom Mittelpunkt aus (das gesamte Kreuz ist doppelt so lang), in maßstabsunabhängigen Einheiten; muss größer als 0 sein. Ohne diesen Wert werden `gap` und `extension` ignoriert. |
| `gap` | number |  | Abstand zwischen dem Ende eines Kreuzarms und dem Anfang eines Verlängerungssegments, in maßstabsunabhängigen Einheiten. Nur mit `spokeLength` verwendet; ein fehlender Wert gilt als 0. |
| `extension` | number |  | Überstand der Verlängerungssegmente über den Kreis hinaus, in maßstabsunabhängigen Einheiten. Nur mit `spokeLength` verwendet; ein fehlender Wert gilt als 0. |
| `class` | string |  | Erstellungsoption: Klasse des neuen Objekts; wird angelegt, falls sie noch nicht vorhanden ist. Siehe [Optionen zur Erstellung](Common.md#optionen-zur-erstellung). |
| `name` | string |  | Erstellungsoption: Name des neuen Objekts. |
| `select` | boolean |  | Erstellungsoption: neues Objekt auswählen. |
| `useClassAttributes` | boolean |  | Erstellungsoption: mit `class` auch die Attribute des neuen Objekts anhand der Klasse festlegen. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `center` | Mittelpunkt der Achsenkreuzes in maßstabsunabhängigen Einheiten. |
| `segmentCount` | Anzahl der Liniensegmente in der Gruppe: 2 nur für das Kreuz, 6 mit den vier Verlängerungssegmenten. |


### getDimension

Liest Art, Messpunkte, Wert und Texteinstellungen einer Bemaßung aus.

> **Auswirkung:** Nur lesen · **Risikostufe:** niedrig · **Rückgängig:** keiner · **Bei runToolBatch:** Zulässig

**Details**

Liest eine Bemaßung anhand von UUID, Name oder Index aus: ihre Art `kind` (constrainedLinear, unconstrainedLinear, ordinate, radial, diametrical, angular oder arcLength), Messpunkte, `offset` und `measuredLength`, die Einstellungen für Hilfslinien und Pfeile, den ausgegebenen Text und die Genauigkeit für primären und sekundären Wert, Textposition und Schrift, Toleranz, Bemaßungsstandard und Einheiteneinstellung (Ganzzahlcodes wie in setDimension) sowie die artspezifischen Felder: `value` und `direction` bei einer linearen Bemaßung, `vertex`/`startAngle`/`endAngle` bei einer Winkelbemaßung, `center`/`radius`/`sweepAngle` bei einer Bogenbemaßung und `center`/`radius`/`diameter`/`angle` bei einer Radiusbemaßung.

Alle Winkel werden im Bogenmaß angegeben. Achsenkreuze sind nicht gekennzeichnete Gruppen und können mit dieser Abfrage nicht erkannt werden.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `uuid` | string |  | Referenz über UUID (bevorzugt). Siehe [Objektreferenzen](Common.md#objektreferenzen). |
| `name` | string |  | Referenz über Namen. |
| `index` | integer |  | Referenz über internen Index. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `kind` | `constrainedLinear`, `unconstrainedLinear`, `ordinate`, `radial`, `diametrical`, `angular`, `arcLength` oder `unknown`. |
| `start`, `end` | Die Messpunkte, in maßstabsunabhängigen Einheiten. Bei einer Winkelabmessung sind dies die beiden Endpunkte; bei einer radialen oder diametralen Abmessung ist `start` der Mittelpunkt und `end` der Punkt auf dem Kreis; bei einer Bogenbemaßung sind es die beiden Punkte auf dem Bogen. |
| `offset` | Abstand zwischen den gemessenen Punkten und der Maßlinie in maßstabsunabhängigen Einheiten. Positiv: Maßlinie links von der Richtung `start` nach `end`; negativ: rechts davon. |
| `measuredLength` | Geradliniger Abstand zwischen `start` und `end` in maßstabsunabhängigen Einheiten. Eine gebundene lineare Bemaßung gibt die Projektion dieses Abstands auf ihre Richtung aus (siehe `value`). |
| the settings | Jede Einstellung, die [`setDimension`](#setdimension) schreibt, unter dem Namen ihres Parameters: `startWitness`, `endWitness`, `witnessOverride`, `startWitnessLength`, `endWitnessLength`, `startWitnessOffset`, `endWitnessOffset`, `arrowsInside`, `leaderLine`, `showValue`, `leaderText`, `trailerText`, `boxText`, `precision`, `showSecondaryValue`, `secondaryLeaderText`, `secondaryTrailerText`, `secondaryBoxText`, `secondaryPrecision`, `noteText`, `textPositionAutomatic`, `textInside`, `textFlipped`, `textRotation`, `textOffsetAlongLine`, `textOffsetAboveLine`, `fontSize`, `fontStyle`, `textStyle`, `toleranceType`, `tolerancePlus`, `toleranceMinus`, `standard`, `standardIndex`, `unit`. `textStyle` ist der Name des Textstils (ein leerer String, wenn kein Stil vorhanden ist oder der Stil nicht gefunden werden kann). `witnessOverride`, `precision`, `secondaryPrecision`, `textRotation`, `fontStyle`, `toleranceType`, `standardIndex` und `unit` sind Ganzzahlcodes, wie bei [`setDimension`](#setdimension). |
| linear dimensions | `constrained` (Boolean), `direction` (Radiant) und `value` (die gemessene Entfernung, projiziert auf die Richtung der Maßlinie, in maßstabsunabhängigen Einheiten). |
| angular dimensions | `vertex`, `startAngle` und `endAngle` (radians), `value` (Radiant, gegen den Uhrzeigersinn vom ersten Schenkel zum zweiten, von 0 bis 2π) und `referenceAngle`. |
| arc length dimensions | `center`, `radius`, `startAngle`, `sweepAngle` (Radiant; negative: im Uhrzeigersinn), `value` (die Länge entlang des Bogens, in maßstabsunabhängigen Einheiten), `clockwise`, `witnessPerpendicularToChord` und `arcIndicator`. |
| radial dimensions | `diametrical`, `center`, `radius`, `diameter`, `angle` (Radiant, von der X-Achse), `value` (bei einer Durchmesserbemaßung der Durchmesser, ansonsten der Radius) und `compact`. |


### setDimension

Bearbeitet eine Bemaßung.

> **Auswirkung:** Bearbeiten · **Risikostufe:** mittel · **Rückgängig:** ein Schritt "MCP: setDimension" · **Bei runToolBatch:** Ja

**Details**

Bearbeitet eine Bemaßung anhand von UUID, Name oder Index. Jede gemeinsame Einstellung kann geschrieben werden: Messpunkte `start`/`end`, `offset`, Hilfslinien, `arrowsInside`/`leaderLine`, der ausgegebene Text (`showValue`, `leaderText`, `trailerText`, `boxText`, `precision` und die entsprechenden Felder mit Präfix 'secondary', `noteText`), Textposition und Schrift, Toleranz, `standard` und `unit`.

**Ganzzahlcodes:** `witnessOverride`: 0 gemäß Standard, 1 eine benutzerdefinierte Länge, 2 Länge je Hilfslinie, 3 einen benutzerdefinierten Abstand, 4 Abstand je Hilfslinie; `precision`: Dezimalstellen (Bruchmaße: 0–6 = 1/1–1/64; Winkel: 1 Grad, 2 Grad/Minute, 3 Grad/Minute/Sekunde); `textRotation`: 0 ausgerichtet, 1 horizontal, 2 horizontal/vertikal; `fontStyle`: Summe aus 1 fett, 2 kursiv, 4 unterstrichen (`fontSize` wird in Punkten angegeben); `toleranceType`: 0 keine, 1 einfach, 2 doppelt, 3 Grenzmaß; `standardIndex` &gt; 0 integrierter, &lt; 0 benutzerdefinierter Standard; `unit`: 0 Dokumenteinheiten, andernfalls der Index einer Einstellung für Bemaßungseinheiten.

**Artspezifische Felder:** `direction` (Bogenmaß) bei einer linearen Bemaßung, `vertex` und `referenceAngle` bei einer Winkelbemaßung, `center`/`radius`/`diameter`/`angle`/`compact` bei einer Radiusbemaßung. `associate`: true bindet die Bemaßung an die Geometrie unter ihren Endpunkten (`associateSelectedOnly` beschränkt dies auf die ausgewählten Objekte; eine Zuordnung kann nicht entfernt werden). Die Art einer Bemaßung kann nicht geändert werden. Ein Objekt `params` legt rohe Plug-in-Parameter fest.

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `uuid` | string |  | Referenz über UUID (bevorzugt). Siehe [Objektreferenzen](Common.md#objektreferenzen). |
| `name` | string |  | Referenz über Namen. |
| `index` | integer |  | Referenz über internen Index. |
| `start` | [Punkt](Common.md#punkte) |  | Erster Messpunkt in maßstabsunabhängigen Einheiten. |
| `end` | [Punkt](Common.md#punkte) |  | Zweiter Messpunkt in maßstabsunabhängigen Einheiten. |
| `offset` | number |  | Abstand der Maßlinie von der Messgeometrie in maßstabsunabhängigen Einheiten. |
| `startWitness` | boolean |  | Hilfslinie am Anfang anzeigen. |
| `endWitness` | boolean |  | Hilfslinie am Ende anzeigen. |
| `witnessOverride` | integer |  | Hilfslinien: 0 gemäß Standard, 1 eine benutzerdefinierte Länge, 2 Länge je Hilfslinie, 3 einen benutzerdefinierten Abstand, 4 Abstand je Hilfslinie. |
| `startWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Anfang. |
| `endWitnessLength` | number |  | Benutzerdefinierte Länge der Hilfslinie am Ende. |
| `startWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Anfang. |
| `endWitnessOffset` | number |  | Benutzerdefinierter Abstand der Hilfslinie am Ende. |
| `arrowsInside` | boolean |  | Pfeile innerhalb der Hilfslinien platzieren. |
| `leaderLine` | boolean |  | Maßlinie anzeigen. |
| `showValue` | boolean |  | Messwert ausgeben. |
| `leaderText` | string |  | Vor dem Wert ausgegebener Text. |
| `trailerText` | string |  | Nach dem Wert ausgegebener Text. |
| `boxText` | boolean |  | Wert mit einem Rahmen versehen. |
| `precision` | integer |  | Dezimalstellen; Bruchmaße: 0–6 = 1/1 bis 1/64; Winkel: 1 Grad, 2 Grad/Minute, 3 Grad/Minute/Sekunde. |
| `showSecondaryValue` | boolean |  | Wert zusätzlich in der sekundären Einheit ausgeben. |
| `secondaryLeaderText` | string |  | Vor dem sekundären Wert ausgegebener Text. |
| `secondaryTrailerText` | string |  | Nach dem sekundären Wert ausgegebener Text. |
| `secondaryBoxText` | boolean |  | Sekundären Wert mit einem Rahmen versehen. |
| `secondaryPrecision` | integer |  | Genauigkeit des sekundären Werts (wie `precision`). |
| `noteText` | string |  | Der Bemaßung hinzugefügter Hinweistext. |
| `textPositionAutomatic` | boolean |  | Textposition automatisch festlegen. |
| `textInside` | boolean |  | Text innerhalb der Hilfslinien platzieren. |
| `textFlipped` | boolean |  | Text spiegeln. |
| `textRotation` | integer |  | Textdrehung: 0 ausgerichtet, 1 horizontal, 2 horizontal/vertikal. |
| `textOffsetAlongLine` | number |  | Textabstand entlang der Maßlinie. |
| `textOffsetAboveLine` | number |  | Textabstand oberhalb der Maßlinie. |
| `fontSize` | number |  | Schriftgröße in Punkten. |
| `fontStyle` | integer |  | Summe aus 1 fett, 2 kursiv, 4 unterstrichen. |
| `textStyle` | string |  | Name oder Ressourcen-UUID eines Textstils; eine leere Zeichenfolge bedeutet keinen Stil. |
| `toleranceType` | integer |  | Toleranz: 0 keine, 1 einfach, 2 doppelt, 3 Grenzmaß. |
| `tolerancePlus` | number |  | Oberer Toleranzwert. |
| `toleranceMinus` | number |  | Unterer Toleranzwert. |
| `standard` | string |  | Name des Bemaßungsstandards. |
| `standardIndex` | integer |  | Bemaßungsstandard nach Index: größer 0 integriert, kleiner 0 benutzerdefiniert. |
| `unit` | integer |  | 0 für Dokumenteinheiten, andernfalls der Index einer Einstellung für Bemaßungseinheiten. |
| `associate` | boolean |  | Bemaßung an die Geometrie unter ihren Endpunkten binden. |
| `associateSelectedOnly` | boolean |  | Mit `associate`: nur an ausgewählte Objekte binden. |
| `direction` | number |  | Lineare Bemaßungen: Messrichtung im Bogenmaß. |
| `vertex` | [Punkt](Common.md#punkte) |  | Winkelbemaßungen: Eckpunkt des Winkels. |
| `referenceAngle` | boolean |  | Winkelbemaßungen: einen einzelnen Schenkel zum Bezugswinkel messen. |
| `center` | [Punkt](Common.md#punkte) |  | Mittelpunkt. |
| `radius` | number |  | Radius in maßstabsunabhängigen Einheiten. |
| `diameter` | number |  | Durchmesser in maßstabsunabhängigen Einheiten. |
| `angle` | number |  | Winkel im Bogenmaß, gegen den Uhrzeigersinn. |
| `compact` | boolean |  | Radiusbemaßungen: verkürzte Darstellung, die am Kreis endet. |
| `params` | object |  | Rohe Plug-in-Parameter `{ "ParamName": value }`. Siehe [Plug-in-Parameter](Common.md#plug-in-parameter). |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `applied` | Immer vorhanden und leer, wenn keine Einstellung angegeben wurde. Ein Eintrag pro angegebener Einstellung: `true`, wenn geschrieben, andernfalls `false` bei Ablehnung (siehe Gruppenhinweise). Gemeinsam angegebene `start` und `end` werden als `points` gemeldet; einzeln als `start` oder `end`. `params` ist ein verschachteltes Objekt mit `true` oder `false` je Parametername. |


### getObjectDimensions

Listet die einem Objekt zugeordneten Bemaßungen auf.

> **Auswirkung:** Nur lesen · **Risikostufe:** niedrig · **Rückgängig:** keiner · **Bei runToolBatch:** Zulässig

**Details**

Listet die Bemaßungen auf, die dem anhand von UUID, Name oder Index angegebenen Objekt zugeordnet sind, d. h. die Bemaßungen, die dem Objekt folgen, wenn es verschoben oder in der Größe geändert wird. Jede aufgeführte Bemaßung enthält ihre Art `kind` (wie in getDimension).

**Parameter**

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---|---|
| `uuid` | string |  | Referenz über UUID (bevorzugt). Siehe [Objektreferenzen](Common.md#objektreferenzen). |
| `name` | string |  | Referenz über Namen. |
| `index` | integer |  | Referenz über internen Index. |

**Ergebnis**

| Schlüssel | Beschreibung |
|---|---|
| `object` | Objektreferenz des Objekts (siehe [Objektreferenzen](Common.md#objektreferenzen)). |
| `dimensions` | Ein Eintrag pro zugeordneter Bemaßung: ihre Objektreferenz und ihr `kind` (wie bei [`getDimension`](#getdimension)). Leer, wenn keine Bemaßung zugeordnet ist. Es gibt keine Seitennavigation. |
