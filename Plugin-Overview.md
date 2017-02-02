## Introduction
This wiki includes resources for developers working on custom plugins for the modified version of CKEditor being developed for the A11y First project.

Specifically, this document links to the feature specifications for each custom plugin, which in turn include visual information on layout, user interface controls, and behaviors.  

## Features Overview
New features are being implemented as **plugins** (a.k.a. add-ons) that modify the behavior of, and add functionality to CKEditor such that authors produce documents that are accessible to all users, including those with disabilities.

Typically, these new features either prompt authors to provide accessibility information for particular components (e.g. images, tables) as they are being added to the document, and which typically lack such information, or guide them to insert elements with the proper semantics (e.g. heading, list), such that readers using assistive technologies are provided with relevant semantic information (e.g. "heading level 3" or "list with 7 items").

## Custom Plugins Specifications
* [[Heading|Plugin: Heading]]
* [[List|Plugin: List]]
* [[Link|Plugin: Link]]
* [[Image|Plugin: Image]]
* [[Table|Plugin: Table]]
* [[Block Format|Plugin: Block Format]]
* [[A11y Checker|A11y Checker]]

## Plugins of Interest from CKSource
* Accessibility Checker (can use the engine of your choice)
* Balloon Panel (used in Accessibility Checker)
* Basic Styles
* Blockquote
* Code Snippet
* Content Templates
* Dropdown menu manager
* Editor Toolbar
* Find / Replace (later)
* Indent List
* Language
* List Style (later)
* Menu Button
* Menu
* Panel Button
* Show Blocks
* Special Characters

## Third-party Plugins
* Fixed toolbar on top
* Format buttons
* List Block ?
* Placeholder
* Remove Format
* Scribens
* Tab Key Handling (table cell navigation)
