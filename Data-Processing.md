This page describes how data gets into the RDF stores used by SynoSpecies. Some links in this document point to private repositories, they are provided as a convenience for those who have access to these repositories but the referred contents are not needed to understand this document.

## From the TreatmentBank to GitHub repository

The starting point are RDF/XML documents provided by Plazi TreatmentBank, for example, this resource: http://tb.plazi.org/GgServer/lodRdf/03A587ED3239FFD383E9FC842CD7FB02

> **Caveat**
>
> The Plazi TreatmentBank provides two RDF representations for each treatment. For example for the treatment http://treatment.plazi.org/id/03A587ED-3239-FFD3-83E9-FC842CD7FB02 two different RDF representation can be retrieved from the following URIs:
> * http://tb.plazi.org/GgServer/rdf/03A587ED3239FFD383E9FC842CD7FB02
> * http://tb.plazi.org/GgServer/lodRdf/03A587ED3239FFD383E9FC842CD7FB02
> The second one more frequently uses URIs (IRIs) rather than literals and is thus better suited for Linked Data applications. This representation is the one returned when requesting (i.e. setting the `Accept`-Header to) `application/rdf+xml` on the main URI representing the treatment (http://treatment.plazi.org/id/03A587ED-3239-FFD3-83E9-FC842CD7FB02).

This RDF/XML documents are harvested using the [plazi-harvester](https://github.com/plazi/plazi-harvester). The harvesting is triggered every 24h by a cron-job. The harvested documents are stored in the [Turtle](https://www.w3.org/TR/turtle/#language-features) language which provides relatively human-readable RDF documents. These documents are committed and pushed to the [treatments-rdf repository](https://github.com/plazi/treatments-rdf/).

The above steps are all run in a docker-container running on ld.plazi.org  using this [docker image](https://github.com/plazi/ld.plazi.org-config/tree/master/harvester-cron). 

> **Note:**
> An SSH keypair register as GitHub deploy key is used for `git push` operation. When there were too many changes since the last update this operation fails. In this case manual intervention is required to perform the `git push` via HTTPS rather than SSH and personal credentials instead of the deploy-key.

## From the GitHub repository to the AllegroRDF Store

The [treatments-rdf repository](https://github.com/plazi/treatments-rdf/) notifies a webhook exposed by a [PSPS](https://github.com/factsmission/psps/) instance on ld.plazi.org whenever data has been pushed to the repository. The PSPS instance is configured in [config.ttl](https://github.com/plazi/ld.plazi.org-config/blob/master/config-psps-treatments/config.ttl) to:

- use the repository `treatments` on the AllegroGraph server (which is launched in the same docker-compose as PSPS).
- set a `psps:postUploadStatement` SPARQL Update statement that adds prefix properties (e.g. `tp:genusPrefix2`) to allow for faster queries.

With this configuration, PSPS will get the new data from the GitHub repository and update the Triple Store (the AllegroGraph instance) whenever new data is pushed to the repository. PSPS creates one named graph per RDF file in the GitHub repository. The default graph exposed by the SPARQL endpoint is the union of all these graphs. As soon as the data is processed by PSPS it can be queried and used in the [synospecies webapp](https://synospecies.plazi.org/) by setting `https://treatment.ld.plazi.org/sparql` as *Sparql endpoint serving the Plazi Treatment Data* in the *Settings* tab.

## Publication of the Data to Lindas

An [ldbar-deploy-cron](https://github.com/plazi/ld.plazi.org-config/tree/master/ldbar-deploy-cron) docker container provides a cron-job executed daily. The executed script gets all the triples (i.e. the quads without the `graph`-element) from Allegro, uses the unix commands `sort` and `uniq` to remove duplicates, and uploads the data to [Lindas](https://lindas.admin.ch/)

