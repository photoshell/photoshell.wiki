## Goals

This document defines a proposed syntax for a simple query language to be used
in PhotoShell's search bar. The query language should meet the following goals:

 - Be usable by "normal" people (ie. non-engineers)
 - Allow for simple bare-string search **or** be distinguishable from it
 - Be easy to type
 - Be succinct
 - Be easy to auto-complete (don't require look-behind)

## Syntax

### Overview

The proposed query language has several special classes of tokens:

 - Selectors ("iso", "summary", "tags", etc.)
 - Operators ("is", "contains", etc.)
 - Keywords ("and", "or", "orderby", "not")
 - Values (numbers, strings)

A query will comprise one or more "components" separated by keywords (where a
component comprises a selector, an operator, and a value). The following
are all valid queries:

    tags contains "Landscape" # Has a tag which exactly matches "Landscape"
    tags ~ "Landscape" # Same as above
    tag is "Landscape" # Same as above, searches any tag for exact match
    tag ~ "Landscape" # Any tag contains "Landscape" (eg. "Landscapes")
    tags contains "Landscape" and date < 1431883806
    tags !~ "Daytime" and iso < 800 orderby iso asc

### Formal definition

    TODO
