## Goal
This wiki includes resources for developers working on plugins for the modified version of CKEditor being developed for A11y First project.

Specifically, this document links to the feature specifications for each plugin, which in turn include visual information on layout, user interface controls, and behaviors.  

## Development Overview
Feature specifications are being implemented as modifications to the behavior of CKEditor that guide users to either provide additional accessibility information, or that limit their choices per specific accessibility requirements, as they add various (typically block) elements to a document.

In other words, the features we are adding either prompt users to provide accessibility information for particular components (e.g. images, tables) as they are being added to the document, and that typically lack such information, or guide users to insert elements with the proper semantics (e.g. heading, list).

## Plugin Specifications
* [[Heading|Plugin: Heading]]
* [[List|Plugin: List]]
* [[Link|Plugin: Link]]
* [[Image|Plugin: Image]]
* [[Table|Plugin: Table]]
* [[Block Format|Plugin: Block Format]]
* [[A11y Checker|A11y Checker]]
