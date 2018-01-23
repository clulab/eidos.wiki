## Unit Tests Protocol

We want tests to cover:

- MITRE & GAGS
- RAPs
- At least 1 unit test per rule

### Protocol 
**Rule 1: `master` branch should always pass!**

**Rule 2: never work in `master`**!

**Rule 3: always work in a short-lived branch**!

Once you've implemented a passing test in your branch, make a PR to Keith and Becky. (You can a "assign" it to them in your pull request on github).

![Workflow ](https://github.com/clulab/eidos/blob/passing-tests/src/test/scala/org/clulab/wm/testprotocol.jpg)

**What to do about overlap?**

If someone has fixed something that you have also fixed, you will have to resolve the conflict. 

**If you don't know how to fix something?**

If you need help, reach out to someone who is familiar with ODIN (Mihai, Becky, Gus, etc.)

**When should I make a github issue?**

Usually you will not need to make an issue. If there is a more serious issue, talk to someone who is familiar with ODIN (e.g. Becky) and they will make a github issue. 

### Example of writing a unit test:

* Each Unit Test is a triple. 
* See [here](https://github.com/clulab/eidos/blob/00141dc0a1a199c5f17830a122d8a497905e50c7/src/test/scala/org/clulab/wm/TestCagP1.scala) for an example!

```scala
package org.clulab.wm

import CAG._
import TestUtils._

import org.clulab.odin.Attachment
import org.clulab.odin.Mention

class TestCagP1 extends AgroTest {
  val mentions = extractMentions(p1s1)
  "p1s1" should "have correct nodes" in {
    val poorRainfall = newNodeSpec("poor rainfall in southeastern areas", newQuantification("poor"))
    val cerealProduction = newNodeSpec("cereal production", newQuantification("low"), newDecrease("low"))
    
    poorRainfall.test(mentions) shouldBe empty
    cerealProduction.test(mentions) shouldBe empty
  }
  
  // These are examples from the entire paragraph, just for syntax
  "p1" should "have tests that compile" in {
    val conflict = newNodeSpec("conflict")
    val economy = newNodeSpec("economy", newDecrease("collapsing"))
    val foodInsecurityLevels = newNodeSpec("food insecurityLevels") // what is +alarming(extremely)?
    val cerealProduction = newNodeSpec("cereal production", newDecrease("low"))
    val copingCapacities = newNodeSpec("coping capacities", newDecrease("exhaustion"))
    val rainfall = newNodeSpec("rainfall", newDecrease("poor"))
    
    // This will be OutEdge and then will also test for InEdge
    // Alternatively, add to Node the number of expected edges in and out?
     val conflict_foodInsecurityLevelsEdge = newEdgeSpec(conflict, foodInsecurityLevels)
     // conflict_foodInsecurityLevelsEdge.test(mentions) shouldBe empty
     
     val economy_foodInsecurityLevelsEdge = newEdgeSpec(economy, foodInsecurityLevels)
     // economy_foodInsecurityLevelsEdge.test(mentions) shouldBe empty
  }
}

```

**Q: What if the test fails? What do you do to understand what is wrong?** 

Using the **visualizer** will help you!
How to run the visualizer:

1) Go to the console and navigate to the `/eidos` main dir.

2) Run `sbt webapp/run` from the `eidos` main directory. (E.g. `YourComputer:eidos user$ sbt webapp/run`)

3) Go to `http://localhost:9000/` in your browser

4) Enter your sentence into the box and hit "submit!" The first time it might be a little slow, as it is loading all of the parsers, taggers, etc. If it doesn't work, you may need to check how much memory you are allocating to sbt (check `sbt_opts`). 

Look at the BRAT visualization to see what entities are captured, what dependencies are present, etc. Compare this with what you are trying to capture. Is it not finding the entity? Is the grammar missing a trigger? Etc. 

5) Once you fix a rule, you can see if the webapp has refreshed if you see "compiling...". There is another way to do this, that Becky will add here where you can force it to refresh :)  

**AND/OR**

Using the `RAPShell` will help you see what is and isn't being captured by the grammar. You can run this by running `sbt run` in the `eidos` home dir, and selecting the `RAPShell` option. (TODO: don't call it "RAPShell" anymore, in addition to getting rid of any instances of "agro").  
