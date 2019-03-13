## Mentions

|Type|Trigger|Arguments|Attachments|Notes|
|---|---|---|---|---|
|TextBoundMention|false|false|true||
|EventMention|true|true|true||
|RelationMention|false|true|true||
|CrossSentenceMention|false|true|true|Includes anchor and neighbor at construction|


Both trigger and attachments must be provided at object construction time as they are essential
to the identity of the mention.  Attachments can be added and removed later via the `newWithAttachment`
and `newWithoutAttachment` methods.  However, as the names imply, new objects are created and
references to their older versions will not be updated.


## Attachments


## Quantifiers