## Mentions

<table>
  <tr>
    <th colspan=3>Scala</th>
    <th colspan=2>JSON-LD</th>
    <th></th>
  </tr>
  <tr>
    <th>Class</th>
    <th>Trigger</th>
    <th>Arguments</th>
    <th>Type</th>
    <th>Subtype</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>TextBoundMention</td>
    <td>false</td>
    <td>false</td>
    <td>concept</td>
    <td>entity</td>
    <td></td>
  </tr>
  <tr>
    <td>EventMention</td>
    <td>true</td>
    <td>true</td>
    <td>relation</td>
    <td>causation<br>correlation</td>
    <td></td>
  </tr>
  <tr>
    <td>RelationMention</td>
    <td>false</td>
    <td>true</td>
    <td>-</td>
    <td>-</td>
    <td></td>
  </tr>
  <tr>
    <td>CrossSentenceMention</td>
    <td>false</td>
    <td>true</td>
    <td>relation</td>
    <td>coreference</td>
    <td>Includes anchor and neighbor at construction</td>
  </tr>
  <tr>
  </tr>
</table>



Both trigger and arguments must be provided at object construction time as they are essential
to the identity of the mention.  

## Attachments

All mentions support attachments.  They can be added and removed later via the `newWithAttachment`
and `newWithoutAttachment` methods.  However, as the names imply, new objects are created and
references to their older versions will not be forwarded.

## Quantifiers