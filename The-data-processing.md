The starting point are RDF/XML documents provided by Plazi TreatmentBank, for example, this resource: http://tb.plazi.org/GgServer/lodRdf/03A587ED3239FFD383E9FC842CD7FB02

> **Caveat**
>
> The Plazi TreatmentBank provides two RDF representations for each treatment. For example for the treatment http://treatment.plazi.org/id/03A587ED-3239-FFD3-83E9-FC842CD7FB02 two different RDF representation can be retrieved from the following URIs:
> * http://tb.plazi.org/GgServer/rdf/03A587ED3239FFD383E9FC842CD7FB02
> * http://tb.plazi.org/GgServer/lodRdf/03A587ED3239FFD383E9FC842CD7FB02
> The second one more frequently uses URIs (IRIs) rather than literals and is thus better suited for Linked Data applications. This representation is the one returned when requesting (i.e. setting the `Accept`-Header to) `application/rdf+xml` on the main URI representing the treatment (http://treatment.plazi.org/id/03A587ED-3239-FFD3-83E9-FC842CD7FB02).

This RDF/XML documents are harvested every 24h by the [plazi-havester](https://github.com/plazi/plazi-harvester).
