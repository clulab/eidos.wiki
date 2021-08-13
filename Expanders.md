## Expanders

In Eidos, we _expand_ mentions that serve as the possible cause and effect of a causal relation, as well as [stateful mentions](https://github.com/clulab/eidos/wiki/Stateful-mentions).  The reason for this it to capture the full meaning of a cause or effect.  Consider for example the sentence: _The debate over added sugar has caused many to seek information from additional sources_. Rather than simply extracting `debate -> CAUSE -> seek`, it is far closer to the intended meaning to extract something like: `debate over added sugar -> CAUSE -> seek information from other sources`.  Since we initially limit our concepts to noun and verb phrases (using syntactic chunks), to get the fuller spans we _expand_ our mentions using expanders.  These are based on specified syntactic dependencies and are configured in terms of how many dependencies can be traversed etc. 

This is enabled through the `eidos.conf`, in `actions.useExpansion`.

## Configuration

The actual configurations for the expansion are in two different config files:
- [englishActionsExpander.conf](https://github.com/clulab/eidos/blob/master/src/main/resources/englishActionsExpander.conf): settings that apply when the arguments of a Causal relation are expanded
- [englishConceptExpander.conf](https://github.com/clulab/eidos/blob/master/src/main/resources/englishConceptExpander.conf): settings that apply when non-causal Concept mentions are expanded (i.e., the [stateful mentions](https://github.com/clulab/eidos/wiki/Stateful-mentions)).

Each of these config files is used to create an [Expander](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/expansion/Expander.scala).  The former creates an [`ArgumentExpander`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/expansion/ArgumentExpander.scala), while the latter creates a [`TextboundExpander`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/expansion/TextboundExpander.scala) (selected through `expansionType` in the conf).

Both expanders expand mentions by traversing _incoming_ and _outgoing_ dependencies, licensed through the regex patterns listed in the config in each of `validIncoming, validOutgoing, invalidIncoming, invalidOutgoing`.  The number of edges that can be traversed is configured in `maxHops`.  The `ArgumentExpander` has two additional settings:
- `validLabels`: specifies which relation mentions are eligible to have their _arguments_ expanded
- `validArguments`: specifies which arguments of those mentions are eligible for expansion.

## Notes

- Within Eidos, the `TextboundExpander` is actually wrapped in a [`ConceptExpander`](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/expansion/ConceptExpander.scala#L11), which is included in the EidosComponents.  However, the real meat of the expander and how to configure it is as above.
- There is also a [`NestedArgumentExpander`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/expansion/NestedArgumentExpander.scala), whose responsibility is to dig in and get any Mentions that exist only as arguments, so that they get to be part of the state.  In that sense it isn't a true expander and doesn't extend the `Expander` trait, but it's currently in the same package.
- IMHO one of the darkest corners of the code is in the [Attachment handling](https://github.com/clulab/eidos/wiki/Attachment-handling).  One key place where Attachments get propagated from Mention to Mention is during expansion, and several of the methods is in the [`ExpansionUtils`](https://github.com/clulab/eidos/blob/master/src/main/scala/org/clulab/wm/eidos/expansion/ExpansionUtils.scala) object.
- the argument expansion (the primary expansion) happens within a [global action](https://github.com/clulab/eidos/blob/9f3c007da0096726ccb5bc5457a9fb4c93c13d40/src/main/scala/org/clulab/wm/eidos/actions/EidosActions.scala#L53). Actions are applied to specific extractions (specified in the rule itself).  The _global action_ is applied to _all_ extractions after each epoch/iteration of rule-application within Odin, before the mentions are added to the State.