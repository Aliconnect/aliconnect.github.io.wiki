# Object ID definition
<!-- DOCGEN START -->
Volgend artikel [Learn OData Protocol Details](Learn-OData-Protocol-Details)  
Voorgaand artikel [Learn OData JSON Format](Learn-OData-JSON-Format)  
Hoofd artikel [Learn-OData](Learn-OData)  
<!-- DOCGEN END -->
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
- Alleeen AIM items hebben een classID en dus wordt hij aangemaakt met ID. Hoe weet een get dat het een AIM object is. ALs een get geen schema heeft dan is hget een aim object


- Een itme heeft een unique identifier `UID`
