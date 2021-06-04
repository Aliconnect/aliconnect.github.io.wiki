# Learn-OData
<!-- DOCGEN START -->
Volgend artikel [Learn Open API Standard](Learn-Open-API-Standard)  
Voorgaand artikel [Learn Mastering the URL](Learn-Mastering-the-URL)  
Hoofd artikel [Develop-Learn](Develop-Learn)  
<!-- DOCGEN END -->
Toelichting Learn-OData
<!-- CHAPTER START -->
## [Basic Tutorial](Learn-OData-Basics)

A cookie associated with a cross-site resource at http://auth.aliconnect.nl/ was set without the `SameSite` attribute. A future release of Chrome will only deliver cookies with cross-site requests if they are set with `SameSite=None` and `Secure`. You can review cookies in developer tools under Application>Storage>Cookies and see more details at https://www.chromestatus.com/feature/5088147346030592 and https://www.chromestatus.com/feature/5633521622188032. [Lees verder...](Learn-OData-Basics)

## [OData JSON Format](Learn-OData-JSON-Format)

An OData JSON payload may represent: [Lees verder...](Learn-OData-JSON-Format)

## [Object ID definition](Learn-OData-Object-ID-Definition)

- Een item heeft een automatisch identifier `ID` die oplopend is. Vanaf 2019 heet dit de `ID` van een item conform OData.
- Een item heeft een `schema` naam. Deze is bekend onder property `schema` van een item. Het schema volgt uit de `classID` of de `srcID`. Is een object afgeleid van een `class` item dan krijgt dit item de schema naam van het class item.
- Een verwijzing in een JWT als aud, sub is altijd een integer (bv `123`) als het een AIM item verwijzing is. Schema kan weggelaten worden. Is er sprake van een verwijzing naar een ander object dan is het een `@id` dus schema + ID b.v. `Contact(123)`
- `@id` was eerst `@odata.id`. Is een combinatie van schema + ID. Bijvoorbeeld `Contact(123)`
- we kunnen nu dus zeggen dat de id een verwijzing is idem als sub en aud. Is dit een integer dat is het een AIM item. Anders is het een `@id`. Nu kunnen alle objecten opgenomen worden in aim.ref. Hierbij komen AIM objecten dubbel voor. Als id en als `@id`,
- Dus een NIET AIM object mag geen propertie id hebben (lastig). Dus een AIM opject heeft een property schema, alles heeft een schema anders kan ik niet configureren. STOP. AIm objecten hebben een masterID enz. ook niet altijd.
- Afspraak AI objecte dan is `@id` gelijk aan integer. Nee wijken we teveel af van standaard.
- kunnen we wat met de uid, deze is ook overal beschikbaar???
- AIM oitem heeft altijd een ID en id die gelijk is.
- er is een itemID, AI objectal tijd een itemID. redundantie van ID.
- Alleen een AIM object heeft een ID, andere niet. Probleem tegenstrijdig met standaard
- Alleeen AIM items hebben een classID en dus wordt hij aangemaakt met ID. Hoe weet een get dat het een AIM object is. ALs een get geen schema heeft dan is hget een aim object [Lees verder...](Learn-OData-Object-ID-Definition)

## [Extend aim](Learn-OData-Protocol-Details)

# Modify data [Lees verder...](Learn-OData-Protocol-Details)

## [Overview](Learn-OData-Protocol)

- Metadata: a machine-readable description of the data model exposed by a particular service.
- Data: sets of data entities and the relationships between them.
- Querying: requesting that the service perform a set of filtering and other transformations to its data, then return the results.
- Editing: creating, updating, and deleting data.
- Operations: invoking custom logic
- Vocabularies: attaching custom semantics [Lees verder...](Learn-OData-Protocol)

## [Introduction](Learn-OData-URL-Conventions)

The [OData-JSON] document specifies the format of the resource representations that are exchanged using OData and the [OData-Protocol] document describes the actions that can be performed on the URLs (optionally constructed following the conventions defined in this document) embedded in those representations. [Lees verder...](Learn-OData-URL-Conventions)

<!-- CHAPTER END -->