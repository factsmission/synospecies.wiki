**Status**: sketch

## Usage example

```
const synonymGroup = new SynonymGroup(sparqlEndpoint, "Sadayoshia acamar");

for await (const justifiedSynonim of synonymGroup) {
  //do something with synonym
  for await (const justification of justifiedSynonim.justifications) {
    //do something with justification 
  }
}

myStopButton.addEventListener("click", () => synonymGroup.abortSearch())

```