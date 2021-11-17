This is pseudocode that represents the compositional grounding algorithm used by the `SRLCompositionalGrounder`.

TODO: How much text explanation of the algorithm should this page include before the pseudocode block?

TODO:  Even though this is pseudocode, should the code block be formatted for a particular language (Scala or Python)?

```
if no predicatesAndArguments:
    // First try grounding to Property branch
    groundToBranches(text, Property)
    // If we use up everything, just return a Property grounding
    if (no nouns left):
        return groundings
        stop
    // Otherwise, continue trying to ground to Concept and Process branches w/ remaining text
    else:
        groundToBranches(remainingText, Seq(Concept, Process))
        return groundings
        stop

if predicatesAndArguments:
    // Try to ground entire span before grounding preds/args individually
    // If multiple matches, keep match that uses most material from mention
    exactMatchGrounding = getExactMatches(text)
    // If we use up everything, just return the exact match grounding
    if (no nouns left):
        return exactMatchGrounding
        stop
    // Otherwise, continue trying to ground the remaining text
    else:
        allGroundings = [exactMatchGrounding]
        for (item <- remainingText):
            isArgument = true if (incoming SRL edges AND no outgoing SRL edges)
            isPredicate = true if (no incoming SRL edges OR there are outgoing SRL edges)
            // try to ground to Property branch first
            groundToBranches(item, Property)
            if properties nonEmpty:
                allGroundings.append(grounding)
                continue to next item
            // if it's not a Property, move on
            else:
                // If it's an argument, ground to Concept
                if isArgument:
                    groundToBranches(item, Concept)
                    allGroundings.append(grounding)
                // If it's a predicate, ground to Process
                elif isPredicate:
                    groundToBranches(item, Process)
                    allGroundings.append(grounding)
        return allGroundings


def groundToBranches(mentionText, branches):
    // get exact matches based on node name
    val exactMatchGroundings = getExactMatches
    // get pattern matches based on regex patterns
    val patternMatchGroundings = getPatternMatches
    // proceed to w2v
    // get min edit distance for each node
    getExampleScores
    // get w2v similarity score for each node
    getEmbeddingScores
    // use function to get the combination score of edit distance and cosine similarity for each node
    val w2vGroundings = comboScore(getExampleScores, getEmbeddingScores)
    // return all matched groundings; will be filtered and sorted later
    return exactMatchGroundings ++ patternMatchGroundings ++ w2vGroundings
```