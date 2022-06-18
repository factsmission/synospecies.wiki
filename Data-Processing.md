This page describes how data gets into the RDF stores used by SynoSpecies. Some links in this document point to private repositories, they are provided as a convenience for those who have access to these repositories but the referred contents are not needed to understand this document.

## From the TreatmentBank to GitHub repository

The starting point are RDF/XML documents provided by Plazi TreatmentBank, for example, this resource: http://tb.plazi.org/GgServer/lodRdf/03A587ED3239FFD383E9FC842CD7FB02

<details><summary><i>Caveat<i></summary>
<blockquote>The Plazi TreatmentBank provides two RDF representations for each treatment. For example for the treatment http://treatment.plazi.org/id/03A587ED-3239-FFD3-83E9-FC842CD7FB02 two different RDF representation can be retrieved from the following URIs:
<ul><li>
http://tb.plazi.org/GgServer/rdf/03A587ED3239FFD383E9FC842CD7FB02
</li><li>
http://tb.plazi.org/GgServer/lodRdf/03A587ED3239FFD383E9FC842CD7FB02
</li></ul>
The second one more frequently uses URIs (IRIs) rather than literals and is thus better suited for Linked Data applications. This representation is the one returned when requesting (i.e. setting the `Accept`-Header to) `application/rdf+xml` on the main URI representing the treatment (http://treatment.plazi.org/id/03A587ED-3239-FFD3-83E9-FC842CD7FB02).
</blockquote></details>

These RDF/XML documents are uploaded automatically into the [treatments-xml](https://github.com/plazi/treatments-rdf/) GitHub repository.

From there, they are converted using a GitHub action into [Turtle](https://www.w3.org/TR/turtle/)—a relatively human-readable RDF format—and deposited into the [treatments-rdf](https://github.com/plazi/treatments-rdf/) repository. This takes about ten minutes.

## From the GitHub Repository to the Triple Store

There are three components relevant here:

1. AllegroGraph as the triple store containing the data and computing the answers to SPARQL queries.
1. [Turtle Hook](https://github.com/plazi/turtle-hook), which imports the data onto our server.
1. [PSPS](https://github.com/factsmission/psps/), which serves as "glue", providing web access to the triple store and allowing for complete re-imports if necessary.

Every commit of [treatments-rdf](https://github.com/plazi/treatments-rdf/) triggers a webhook sent by GitHub to Turtle Hook, which then loads only the changes of this commit into the triple store. This is very fast and the updated data is available on SynoSpecies within seconds at most.

To facilitate autocomplete for search, all taxon names are regularly (every ~24h) indexed through a [script](https://github.com/plazi/ld.plazi.org-config/tree/master/daily-sparql) running on the server. This was previously coupled to each data import, but has been moved as to simultaneously make imports faster and distribute server load more evenly.

## Publication of the Data to Lindas

An [ldbar-deploy-cron](https://github.com/plazi/ld.plazi.org-config/tree/master/ldbar-deploy-cron) docker container provides a cron-job executed daily. The executed script gets all the triples (i.e. the quads without the `graph`-element) from Allegro, uses the unix commands `sort` and `uniq` to remove duplicates, and uploads the data to [Lindas](https://lindas.admin.ch/)

