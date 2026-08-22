# End-to-end story-driven testing

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/End-to-end+story-driven+testing](https://cwiki.apache.org/confluence/display/OODT/End-to-end+story-driven+testing)
> Confluence page id: `44303958`; version: `2`; updated: `2014-08-08T16:11:19.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

# Story

As a developer I find it far more efficient writing stories and utilizing Behaviour Driven Development & [Living documentation](http://wakaleo.com/thucydides-sample-reports/) to make sure the code is tested rather than individual JUnit tests. Utilising frameworks like [JBehave](http://jbehave.org/reference/stable/getting-started.html), Cucumber etc allow developers to write Stories (like this one), add them to the test suite and write tests against the individual sections, this also aids reusability.

# Details

## Scenario

Why should BDD be used?

### Given

OODT's procedural and workflow based design and utilization

### When

Tests are written

### Then

They could be described in stories and used to create [living documentation](http://wakaleo.com/thucydides-sample-reports/) and tests, this would also provide specifications for various components.

 

## Scenario

We decided to use JBehave alongside JUnit

### Given

OODT's existing test framework

### When

JBehave would be implemented alongside existing JUnit tests

### Then

It would provide an alternative method of end to end testing and segmenting tests into individual stories, these can also often be easier to imagine and write when adding new blocks of code.
