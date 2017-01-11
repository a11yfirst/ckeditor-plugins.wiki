## Overview
The list feature allows a user to either insert a list or convert one or more existing contiguous paragraphs to a list. Conversely, it allows a user to convert an existing list to a sequence of plain paragraphs. It also provides help documentation on working with lists.

## Accessibility Requirement
Lists should convey iterative structures in the document. List items may be indented, but indentation levels should be consistent throughout a given list. Namely, the first item (or set of items) in a list may not be indented, whereas subsequent items may be, but only by one indentation level.

## User Interface Components

### 1. Menu Button

#### Appearance
* Label: ```List```
* To the right of the label: a down arrow to indicate that the button displays a menu when activated

#### Behavior
When the menu button is activated it displays a menu

### 2. Menu

#### Menu items
* ```Numbered list```
* ```Bulleted list```
* ```Decrease indentation```
* ```Increase indentation```
* --------
* ```Remove format```
* --------
* ```Help```

#### Behavior
When the menu button is activated, the menu it displays the items enumerated above, but only those that are valid in the current context (determined by cursor location).

#### Example 1
User positions cursor on a blank line. Menu displays all items listed above, but items ```Increase indentation``` and ```Decrease indentation``` are disabled, since there are no list items in the current context.

#### Example 2
The closest previous heading has level 2. Menu displays level 2 and level 3 enabled.

## Task Descriptions

### Task 1 — Insert heading

#### User Actions
* Position cursor on a blank line within the document.
* Select Heading menu button: menu is displayed (see Menu — Behavior)
* Select desired heading level from menu
* Type heading text and optionally press return to end heading block and start a new paragraph.

#### Result
A new block of text formatted as a heading with the select level is created.

### Task 2 — Convert an existing text block to a heading

#### User Actions
* Position cursor at the beginning or end of, or within, a block of text.
* Select Heading menu button: menu is displayed (see Menu — Behavior)
* Select desired heading level from menu

#### Result
The block of text defined by the cursor location is converted to a heading element of the selected level.

### Task 3 — Remove heading format from existing heading

#### User Actions
* Position cursor at the beginning or end of, or within, a heading block.
* Select Heading menu button: menu is displayed (see Menu — Behavior)
* Select ```Remove format``` from menu

#### Result
The block of text defined by the cursor location is converted from a heading element to a plain paragraph.

### Task 4 — Get help on adding headings to a document

#### User Actions
* Select Heading menu button: menu is displayed
* Select Help from menu

#### Result
A dialog box is displayed that contains help documentation for the Heading feature.
