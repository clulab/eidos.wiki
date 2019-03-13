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
to the identity of the mention.  

*The CrossSentenceMention includes an anchor and neighbor at construction.

## Attachments

All mentions support attachments.  They can be added and removed later via the `newWithAttachment`
and `newWithoutAttachment` methods.  However, as the names imply, new objects are created and
references to their older versions will not be forwarded.

## Quantifiers