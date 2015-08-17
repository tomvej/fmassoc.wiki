# Association Query Generator

This project was created to help my colleagues at work. We had the following setup: Our application had a quite large database model with more than 300 tables. Most of us were not sure what data was stored in each table, not to mention how to get records from one table associated with a record from some other table (via foreign keys or other methods). This tool loads database model into memory and searches associations for paths between tables selected by the user (user can also select forbidden tables or multiple successive destination tables). It can then convert the path into a JOIN-based SQL query which can be used to query the database for associated objects.

You can download the [linux version](https://drive.google.com/file/d/0By2NMS-JnGIxTnJuRE1qS1dhTzg/view?usp=sharing) or the [windows version](https://drive.google.com/file/d/0By2NMS-JnGIxbmNEXzVRQXlWZE0/view?usp=sharing) and try the application with an [[example data model]] which is part of the repository.

**Note: I cannot publish the original data model, nor does the example data model has the same format as the original data model had.**

This application is written in Eclipse RCP 4 and contains a [target platform file](https://github.com/tomvej/fmassoc/blob/sample/fmassoc.target). It uses a variant of [IDDFS](http://en.wikipedia.org/wiki/Iterative_deepening_depth-first_search) with pruning.

## Interesting Snippets
There are a few plug-ins worth checking out:
* [Data model](https://github.com/tomvej/fmassoc/tree/sample/org.tomvej.fmassoc.model) -- data model. Defines database model, path-related classes, interfaces for path finding algorithm and *path properties* (such as length, aggregate multiplicity, ...) which can be used in pruning.
* [Path properties examples](https://github.com/tomvej/fmassoc/tree/sample/plugins/org.tomvej.fmassoc.plugin.properties.basic). [Path width](https://github.com/tomvej/fmassoc/blob/sample/plugins/org.tomvej.fmassoc.plugin.properties.basic/src/org/tomvej/fmassoc/plugin/properties/basic/PathWidth.java) might be especially interesting.
* [Pruning-based path finder](https://github.com/tomvej/fmassoc/tree/sample/plugins/org.tomvej.fmassoc.plugin.prioritydfpathfinder) -- the key path finding algorithm.
* [Utilities for SQL transformation](https://github.com/tomvej/fmassoc/tree/sample/org.tomvej.fmassoc.transform.sql).
* [SQL transformation example](https://github.com/tomvej/fmassoc/tree/sample/org.tomvej.fmassoc.parts.sql.independent).

The architecture ([short outline](https://github.com/tomvej/fmassoc/blob/sample/architecture.txt)) could also be noted.