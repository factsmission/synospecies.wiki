**Status**: sketch

## Usage example

```
const synonymGroup = new SynonymGroup(sparqlEndpoint, "Sadayoshia acamar");

for await (const justifiedSynonim of synonymGroup) {
  //do something with synonym
  for await (const justifications of justifiedSynonim.hustifications) {
    //do something with synonym
  }
}

myStopButton.on("click", () => synonymGroup.abortSearch())

```