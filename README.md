# Coloured Petri nets to PDDL planning tasks, inside TAPAAL

This fork of [TAPAAL](https://www.tapaal.net/), the Petri net modelling and verification tool from Aalborg University, holds my MSc thesis work (Aalborg University, 2024, team of two).
The thesis is *Translating Coloured Petri Nets to lifted, numerical planning problems*, and this repository holds its translation, built into TAPAAL.
The translation turns a Coloured Petri Net (CPN) and its reachability queries into planning tasks in PDDL, the input language of AI planners, so a planner can be used to search for the state a query asks about.

It is for people who work with coloured Petri nets or with planners and want to try one on the other's problems.

![A coloured transition and the PDDL action the translation makes from it](docs/thesis/translation.svg)

*The `yes` transition of TAPAAL's referendum example and the action this translation generates for it (real output, shown in full below).*

## Why it is interesting

A coloured net is compact because one transition stands for many: in the example, `yes` fires once for each of ten voters.
Unfolding the net into an ordinary Petri net first would copy every transition once per binding of its variables.
This translation keeps the net lifted instead:

| Coloured Petri net | PDDL |
| --- | --- |
| Colour types | Types, with one object per colour |
| A place | A numeric function per colour, holding the place's token count |
| A transition, with its arc variables | One action with a parameter per variable |
| Arc expressions and guards (`=`, `!=`, `<`, `<=`, `>`, `>=`, `and`, `or`, `not`, successor and predecessor, `.all`) | Preconditions and `increase`/`decrease` effects |
| Successor and predecessor of a cyclic colour | The predicates `isSuccessor` and `isPredecessor` |
| Initial marking | The problem's `:init` |
| An `EF` reachability query | The problem's `:goal` |

The planner then sees one action schema per transition and grounds it itself, as planners are built to.

The work was done inside TAPAAL's existing Java code base: the translation reads nets and queries with TAPAAL's own PNML and query loaders, and adds two command-line options to TAPAAL's entry point.

## Run it

You need a Java 11 JDK; Gradle downloads everything else.

```bash
./gradlew assemble
cd build/distributions && unzip TAPAAL-4.0-SNAPSHOT.zip && cd ../..
TAPAAL=build/distributions/TAPAAL-4.0-SNAPSHOT/bin/TAPAAL
```

The input is a net in PNML (TAPAAL can export one) and a query file in the XML format of the Model Checking Contest.
An example is included: TAPAAL's coloured referendum net, exported to PNML, with one query asking whether a tie vote is reachable.

Check which queries the translation can handle:

```console
$ JAVA_OPTS=-Djava.awt.headless=true $TAPAAL --pddl-test docs/thesis/example/referendum-colored.pnml docs/thesis/example/queries.xml
Debug logging is enabled by default in DEV branch
Can parse pnml: true
Valid queries:
2,TieVote
```

Translate the net and its queries:

```console
$ JAVA_OPTS=-Djava.awt.headless=true $TAPAAL --pddl-out out docs/thesis/example/referendum-colored.pnml docs/thesis/example/queries.xml
$ ls out
model.pddl  TieVote.pddl
```

`out/model.pddl` is the PDDL domain, with one action per transition (shortened here):

```lisp
(define (domain ComposedModel)
	(:requirements :typing :fluents)
	(:types
		dot
		Voters
	)
	(:constants
		dot_obj - dot
		Voters1 Voters2 Voters3 Voters4 Voters5 Voters6 Voters7 Voters8 Voters9 Voters10 - Voters
	)
	(:functions
		(ready ?x - dot)
		(voted_no ?x - Voters)
		(voting ?x - Voters)
		(voted_yes ?x - Voters)
	)
	(:action yes
		:parameters ( ?v - Voters)
		:precondition (and
			(>= (voting ?v) 1))
		:effect (and
			(increase (voted_yes ?v) 1)
			(decrease (voting ?v) 1))
	)
	...
)
```

The order of effects inside an action can differ from run to run.

Each query becomes one problem file named after it, here `out/TieVote.pddl`, with the initial marking as `:init` and the query as `:goal`.

## Limits

- Research code from a thesis: it has no automated tests of its own, and it was evaluated with external planners rather than shipped as a TAPAAL feature.
- Only the first component of a net is translated, and timing is not part of the translation.
- Only `EF` queries over a conjunction of comparisons between token counts and integer constants are translated; `--pddl-test` lists the ones that are, and the rest are skipped.
- Arc or guard expressions outside the table above stop the translation with an error that names the expression.
- The translation runs from the command line only; the GUI is TAPAAL's as it was.

## My part

The thesis was written by a team of two.
My part was the formal definition of coloured Petri nets used in it, the translation itself and all of its implementation.

The code is [`src/main/java/dk/aau/cs/pddl/`](src/main/java/dk/aau/cs/pddl/) (37 files, about 2,200 lines of Java) and the `--pddl-out` and `--pddl-test` options in [`TAPAAL.java`](src/main/java/net/tapaal/TAPAAL.java), with small changes to let TAPAAL load a net without a screen.
It was developed in the team's repository, [petrinet-planning/tapaal-gui](https://github.com/petrinet-planning/tapaal-gui), and this fork holds the same history.

Everything else in this repository is TAPAAL, written by its developers at Aalborg University and licensed as described in [`tools/distribution-info/LICENSE.txt`](tools/distribution-info/LICENSE.txt).
TAPAAL's own README follows.

---

## TAPAAL GUI


This repo container the source files for the TAPAAL GUI.

### Run source

To run TAPAAL from sources make sure you have a java runtime installed. You can start tapaal by running: 

``` bash 
./gradlew run
```

On windows use `gradlew.bat`. Gradle will automatically download and configure all development dependencies. 

### IDE
Please feel free to use the IDE or editor of your choice to develop TAPAAL. Please be careful not to include any project or configuration files to source control, feel free to add files to .gitignore.
The TAPAAL development team encourages to use JetBrains IntelliJ IDEA. The IDE can be freely downloaded on https://www.jetbrains.com/idea/download/

To setup IntelliJ for TAPAAL development:

  * Check out the source locally
  * Start IntelliJ and select "Import Project"
  * Navigate to the source location, and select OK
  * Select "Import project from external model" and select "Gradle" (will be the default"), press next
  * Select "Use auto-import" and "Use default gradle wrapper (recommended)
  * Select Finish

To run TAPAAL from IntelliJ select the Gradle tab (normally in the right pane), and click on application - run.
From now on you can run and debug using the play/debug button in the tool menu.

### Gradle
To run gradle from commandline use the gradle bootstrap scripts. (gradlew for unix, gradlew.bat for Windows).
You might need to set JAVA_HOME to point to the location of your JDK.

List of commands (see gradlew tasks --all for all)
  * run - build and run the source
  * build - build the source
  * test - run unit tests
  * jar - make a jar file
  * assemble - make a release build
  * distZip - make a distribution zip file
