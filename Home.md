Welcome to the Eidos wiki!  Below is a roadmap to Eidos documentation with brief descriptions and links to other wiki pages, source code files, and a minimal Eidos website.

## Table of Contents

* Top-level description

  [Brief Description of World Modelers Readers](./Brief-Description-of-World-Modelers-Readers) describes Eidos and other readers from a high level.

  [README](https://github.com/clulab/eidos) is part of the source code and provides significant background information.  You may have to scroll down to see the contents of the document.

* Mid-level description

  [JSON-LD](./JSON-LD) describes in detail the main output format that is used for import by modelers.

  [Anatomy of Mentions](./Anatomy-of-Mentions) explains the class hierarchy and fields of Mentions and how they are converted into the JSON-LD representation.

  [API output examples](./API-output-examples) shows output from the code snippets that are part of the document above.

* Low-level description
  
  [Scaladoc](./Scaladoc) includes a link to the automatically generated Scala/Java documentation for the system and also explains how to generate it.

  * Extraction

    [Extraction flow](./Extraction-flow) summary

    [Finders](./Finders) summary

    [Expanders](./Expanders) summary

  [Exporters](./Exporters) summary

  [Attachment handling](./Attachment-handling) summary

  [Stateful mentions](./Stateful-mentions) summary

  * Grounding

    [Grounding flow](./Grounding-flow) summary

    [Grounders](./grounders) summary
   

* Behind the scenes

  [Unit-Test-Protocol](./Unit-Test-Protocol) details the testing procedure for Eidos developers.

  [How to run Eidos on the Arizona HPC cluster](./How-to-run-Eidos-on-the-Arizona-HPC-cluster) does what it says.

  [Using brat annotation tool](./Using-brat-annotation-tool) is similarly to the point.

  [Season normalization](./Season-normalization) describes briefly the behavior of `SeasonFinder` and how to update the season database.

* Other

  [FAQ](./FAQ) addresses frequently asked questions.