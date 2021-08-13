In Eidos, [Attachments](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/attachments/EidosAttachment.scala) are used to contain additional mention meta-data that is relevant to the use case. A list of the supported Attachments is given [here](https://github.com/clulab/eidos/wiki/Anatomy-of-Mentions#attachments).

Attachments get attached in various ways, from declaratively in rules to imperatively in methods that apply post-extraction.  Further, sometimes Attachments are actually attached to mentions which are _substrings_ of the final mention to be saved (e.g., in a span like _The rain in Spain..._, the location attachment may only be attached to _Spain_).  To make sure that the _final_ output mentions have all the appropriate attachments we have a series of complicated attachment handling methods, spread in several places (read: code that grew, mutated, adapted, became sentient, and likely needs to be told who is boss).  This is Becky's least favorite part of Eidos (as of 2021-08-12).

Here are some places where attachments are _created_ and attached:
- [Document Creation Time (DCT)](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/expansion/ArgumentExpander.scala#L92): if no time expression was found, the DCT is added as an attachment to the mention.

TODO

Here are some places where attachments are "handled" (ha):
- [during argument expansion](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/expansion/ArgumentExpander.scala#L91): the new (expanded) argument mentions are given the attachments that the original, subsumed mentions had. (See [this](https://github.com/clulab/eidos/wiki/Expanders) for info on expansion).
- After expansion, attachments for overlapping mentions are [merged](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/refiners/OdinRefiner.scala#L17): this happens with methods owned by the [`AttachmentHandler`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/attachments/AttachmentHandler.scala)

So -- if you need to debug weird or missing or extra attachments, this will hopefully get you started, though YMMV.  Note that these are _entry points_ for your search/digging.  These pointers are by no means a full roadmap.  However, if you are motivated to consolidate/improve this stuff, then yay! :)
