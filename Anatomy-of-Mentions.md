## Mentions

The mapping between what in Scala is a Mention and what in JSON-LD is an Extraction is
detailed in the table below.

<table>
  <tr>
    <th colspan=4>Scala</th>
    <th colspan=3>JSON-LD</th>
  </tr>
  <tr>
    <th colspan=4>Mention</th>
    <th colspan=2>Extraction</th>
    <th>Argument</th>
  </tr>
  <tr>
    <th>Class</th>
    <th>Trigger</th>
    <th>Arguments</th>
    <th>Label</th>
    <th>Type</th>
    <th>Subtype</th>
    <th>Type</th>
  </tr>
  <tr>
    <td>TextBound</td>
    <td>-</td>
    <td>-</td>
    <td>N/A</td>
    <td>concept</td>
    <td>entity</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Event<sup>+</sup></td>
    <td>TextBound</td>
    <td>cause<br>effect</td>
    <td>Causal</td>
    <td>relation</td>
    <td>causation</td>
    <td>source<br>destination</td>
  </tr>
  <tr>
    <td>Event<sup>+</sup></td>
    <td>TextBound</td>
    <td>cause<br>effect</td>
    <td>Correlation</td>
    <td>relation</td>
    <td>correlation</td>
    <td>argument<br>argument</td>
  </tr>
  <tr>
    <td>Event<sup>+</sup></td>
    <td>TextBound</td>
    <td>group<br>groupModifier<br>moveTo<br>moveFrom<br>moveThrough<br>timeStart<br>timeEnd<br>time</td>
    <td>HumanMigration</td>
    <td>relation</td>
    <td>migration</td>
    <td>group<br>groupModifier<br>moveTo<br>moveFrom<br>moveThrough<br>timeStart<br>timeEnd<br>time</td>
  </tr>
  <tr>
    <td>Relation</td>
    <td>-</td>
    <td>true</td>
    <td>N/A</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>CrossSentence*</td>
    <td>-</td>
    <td>cause<br>effect</td>
    <td>Coreference</td>
    <td>relation</td>
    <td>coreference</td>
    <td>anchor<br>reference</td>
  </tr>
  <tr>
  </tr>
</table>

<sup>+</sup>Including the CrossSentenceEventMention that may describe an event.<br>
*The CrossSentenceMention includes an anchor and neighbor at construction.

Both trigger and arguments must be provided at object construction time as they are essential
to the identity of the mention.  All mentions support attachments.  They can be added and removed
later via the `newWithAttachment` and `newWithoutAttachment` methods.  However, as the names imply,
new objects are created and references to their older versions will not be forwarded.

## Attachments

There is a similar mapping between Scala Attachment objects and JSON-LD State.

<table>
  <tr>
    <th colspan=3>Scala</th>
    <th>JSON</th>
    <th>JSON-LD</th>
  </tr>
  <tr>
    <th>Class</th>
    <th>Category</th>
    <th>Optional Argument</th>
    <th>Label</th>
    <th>State type</th>
  </tr>
  <tr>
    <td>Quantification</td>
    <td>Triggered</td>
    <td>"adverb"</td>
    <td>Quantification</td>
    <td>QUANT</td>
  </tr>
  <tr>
    <td>Property</td>
    <td>Triggered</td>
    <td>"quantifier"</td>
    <td>Property</td>
    <td>PROP</td>
  </tr>
  <tr>
    <td>Increase</td>
    <td>Triggered</td>
    <td>"quantifier"</td>
    <td>Increase</td>
    <td>INC</td>
  </tr>
  <tr>
    <td>Decrease</td>
    <td>Triggered</td>
    <td>"quantifier"</td>
    <td>Decrease</td>
    <td>DEC</td>
  </tr>
  <tr>
    <td>Hedging</td>
    <td>Triggered</td>
    <td>-</td>
    <td>Hedging</td>
    <td>HEDGE</td>
  </tr>
  <tr>
    <td>Negation</td>
    <td>Triggered</td>
    <td>-</td>
    <td>Negation</td>
    <td>NEGATION</td>
  </tr>
  <tr>
    <td>Time</td>
    <td>Context</td>
    <td>-</td>
    <td>Time</td>
    <td>TIMEX</td>
  </tr>
  <tr>
    <td>Location</td>
    <td>Context</td>
    <td>-</td>
    <td>Location</td>
    <td>LocationExp</td>
  </tr>
  <tr>
    <td>DCTime</td>
    <td>Context</td>
    <td>-</td>
    <td>Time</td>
    <td>TIMEX</td>
  </tr>
  <tr>
    <td><b>CountAttachment</b></td>
    <td><b>Context</b></td>
    <td><b>-</b></td>
    <td><b>Count</b></td>
    <td><b>COUNT</b></td>
  </tr>
</table>

A category of Triggered implies both a trigger and quantifications in Scala.  The context category involves neither.
Attachments are called State in JSON-LD and an attachment's quantifier is called a Modifier.  An argument can optionally
be converted to an attachment using the quoted string key shown.

## Others

Not all fields are written to the JSON-LD files.  When objects are re-read from the files, they may not be
identical to the original version.  This table itemizes the unwritten fields and specifies the new values that
are used instead of the originals.

<table>
  <tr>
    <th>Class</th>
    <th>Field</th>
    <th>Type</th>
    <th>Value</th>
  </tr>
  <tr>
    <td>Sentence</td>
    <td>syntacticTree</td>
    <td>Option[Tree]</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Sentence</td>
    <td>relations</td>
    <td>Option[Array[RelationTriple]]</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Mention</td>
    <td>keep</td>
    <td>Boolean</td>
    <td>true</td>
  </tr>
  <tr>
    <td>EventMention</td>
    <td>paths</td>
    <td>Map[String, Map[Mention, SynPath]]</td>
    <td>Map.empty</td>
  </tr>
  <tr>
    <td>RelationMention</td>
    <td>paths</td>
    <td>Map[String, Map[Mention, SynPath]]</td>
    <td>Map.empty</td>
  </tr>
  <tr>
    <td>EidosMention</td>
    <td>canonicalNameParts</td>
    <td>Array[String]</td>
    <td>recalculated version*</td>
  </tr>
  <tr>
    <td>EidosMention</td>
    <td>grounding</td>
    <td>Map[String, OntologyGrounding]</td>
    <td>recalculated version*</td>
  </tr>
</table>

*These are each a `lazy val` which cannot be initialized through the constructor.  They are typically only
used for JSON-LD output at which time the values are calculated with the help of a `Canonicalizer` and a
`MultiOntologyGrounding` which are part of `EidosSystem`.  Neither of these is serialized to JSON-LD.
However, assuming that `EidosSystem` is configured the same way when it reads the JSON-LD as when it
wrote it, the recalculated version will match the original version.  The deserializer reads Odin mentions
and then converts them to Eidos mentions in the usual way (`EidosMention.asEidosMentions`) without attempting
to fill in these two specialized Eidos fields. 