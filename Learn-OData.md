# Learn OData

<!-- DOCGEN START --><nav class='doctop'><a href='Learn-Mastering-the-URL' class='prev'><span>←</span> <small>Learn-Mastering-the-URL</small></a><span> | </span><a href='Learn-Open-API-Standard' class='next'><small>Learn Open API Standard</small> <span>→</span></a></nav><!-- DOCGEN END -->

Toelichting Learn-OData
<!-- DOCGEN START CHAPTER -->
## [Basic Tutorial](Learn-OData-Basics)

The Open Data Protocol (OData) is a data access protocol built on core protocols like HTTP and commonly accepted methodologies like REST for the web. There are various kinds of libraries and tools can be used to consume OData services. But for beginners and those who want to write their own libraries, the pure HTTP requests and responses are also very important. This documentation will not cover every feature details for OData V4 services but will try to cover various typical scenarios. If you want to have a more detailed understanding, please refer to OData Documentation. [Lees verder...](Learn-OData-Basics)

## [OData JSON Format](Learn-OData-JSON-Format)


- a single primitive value
- a collection of primitive values
- a single complex type value
- a collection of complex type values
- a single entity or entity reference
- a collection of entities or entity references
- a collection of changes
- a service document describing the top-level resources exposed by the service
- an error. [Lees verder...](Learn-OData-JSON-Format)

## [Object ID definition](Learn-OData-Object-ID-Definition)

- Een itme heeft een unique identifier `UID` [Lees verder...](Learn-OData-Object-ID-Definition)

## [Extend aim](Learn-OData-Protocol-Details)

```JS
Aim.load({
  api: this.schema + '(' + this.id + ')', patch: { [attributeName]: patchValue }, onload: function (event) {
    console.log(this.responseText);
    Aim.wss.send({ value: this.patch.value });
  }
});
``` [Lees verder...](Learn-OData-Protocol-Details)

## [Overview](Learn-OData-Protocol)


The OData Protocol is different from other REST-based web service approaches in that it provides a uniform way to describe both the data and the data model. This improves semantic interoperability between systems and allows an ecosystem to emerge. [Lees verder...](Learn-OData-Protocol)

## [Introduction](Learn-OData-URL-Conventions)


Services are encouraged to follow the URL construction conventions defined in this specification when possible as consistency promotes an ecosystem of reusable client components and libraries. [Lees verder...](Learn-OData-URL-Conventions)

<!-- CHAPTER DOCGEN END --><!-- DOCGEN START --><nav class='doctop'><a href='Learn-Mastering-the-URL' class='prev'><span>←</span> <small>Learn-Mastering-the-URL</small></a><span> | </span><a href='Learn-Open-API-Standard' class='next'><small>Learn Open API Standard</small> <span>→</span></a></nav><!-- DOCGEN END -->

