## Mentions

<table>
  <tr>
    <th colspan=4>Scala</th>
    <th colspan=3>JSON-LD</th>
  </tr>
  <tr>
    <th colspan=4></th>
    <th colspan=2>Extraction</th>
    <th>Argument</th>
  </tr>
  <tr>
    <th>Mention Class</th>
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
    <td>Event</td>
    <td>TextBound</td>
    <td>cause<br>effect</td>
    <td>Causal</td>
    <td>relation</td>
    <td>causation</td>
    <td>source<br>destination</td>
  </tr>
  <tr>
    <td>Event</td>
    <td>TextBound</td>
    <td>cause<br>effect</td>
    <td>Correlation</td>
    <td>relation</td>
    <td>correlation</td>
    <td>argument<br>argument</td>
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

Both trigger and arguments must be provided at object construction time as they are essential
to the identity of the mention.  All mentions support attachments.  They can be added and removed
later via the `newWithAttachment` and `newWithoutAttachment` methods.  However, as the names imply,
new objects are created and references to their older versions will not be forwarded.

*The CrossSentenceMention includes an anchor and neighbor at construction.

## Attachments

<table>
  <tr>
    <th colspan=2>Scala</th>
    <th>JSON</th>
    <th>JSON-LD</th>
    <th></th>
  </tr>
  <tr>
    <th>Class</th>
    <th>Category</th>
    <th>Label</th>
    <th>State type</th>
    <th>Optional Argument</th>
  </tr>
  <tr>
    <td>Quantification</td>
    <td>Triggered</td>
    <td>Quantification</td>
    <td>QUANT</td>
    <td>"adverb"</td>
  </tr>
  <tr>
    <td>Property</td>
    <td>Triggered</td>
    <td>Property</td>
    <td>PROP</td>
    <td>"quantifier"</td>
  </tr>
  <tr>
    <td>Increase</td>
    <td>Triggered</td>
    <td>Increase</td>
    <td>INC</td>
    <td>"quantifier"</td>
  </tr>
  <tr>
    <td>Decrease</td>
    <td>Triggered</td>
    <td>Decrease</td>
    <td>DEC</td>
    <td>"quantifier"</td>
  </tr>
  <tr>
    <td>Hedging</td>
    <td>Triggered</td>
    <td>Hedging</td>
    <td>HEDGE</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Negation</td>
    <td>Triggered</td>
    <td>Negation</td>
    <td>NEGATION</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Time</td>
    <td>Context</td>
    <td>Time</td>
    <td>TIMEX</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Location</td>
    <td>Context</td>
    <td>Location</td>
    <td>LocationExp</td>
    <td>-</td>
  </tr>
  <tr>
    <td>DCTime</td>
    <td>Context</td>
    <td>Time</td>
    <td>TIMEX</td>
    <td>-</td>
  </tr>
</table>

A category of Triggered implies both a trigger and quantifications in Scala.  The context category involves neither.
Attachments are called State in JSON-LD and an attachment's quantifier is called a Modifier.  An argument can optionally
be converted to an attachment using the string key from the last column.
