Specs for a text adventure game/Twine clone. For a basic idea of what I have in mind, check out [Twine 2](https://twinery.org/2/#!/stories), which is browser-based. 

# Table of contents
* [Features](#features)
* [Data structures/Objects](#data-structuresobjects)

# Features
Text adventure games are a form of interactive fiction - by clicking on certain hyperlinks or choices, the player can influence the plot of the game.

This game engine will allow users to create their own text adventure game.

(You will often see the acronym, CRUD. It just stands for create, read, update, and delete.)

## Users should be able to:
* CRUD a [passage](#passages). A passage is a discrete chunk of text that can lead to other passages through triggers.
* CRUD [tags](#tags) on a passage. Tags will help the user remember what is going on in their passage and help users search different passages. For example, maybe they only want to see the passages they wrote involving a certain character.
* CRUD a [trigger](#triggers). A trigger is a hyperlink that leads to another passage. Passages have multiple triggers, but a trigger can only lead to one passage.
* Compile their finished story into an .HTML page
* Import an existing story from an .HTML page... or some other file type.
* CRUD custom JavaScript. Users should be able to add custom behaviors.
* CRUD custom CSS. Users should be able to override existing styles.

## A couple of things that are undecided:
* Custom syntax for creating triggers? Should passages with appropriate titles be automatically created after the triggers are created? OR
* Should triggers be created through the UI - for example, maybe right clicking on a passage will bring up a menu that will allow users to create a new passage that is connected to the first passage?
* Multiple templates: sometimes we want to see all our history - the passages we have seen already. Sometimes we only want to see one passage at a time. Maybe sometimes we want to hide the history behind a button. Users should also be able to mix and match multiple templates with their project. 
* Template API/syntax so that people can make their own?

# Data structures/Objects
High-level descriptions of data structures

## Passages
On the front-end, passages will appear as rectangles with text inside of them. Clicking on a rectangle will open a modal window where users can edit the passage.

* `title` - The title of the passage. The title should only be visible to the user, and it has to be unique as it will be used to identify the passage.
* `body` - The body of the passage.
  * Should the body contain some sort of syntax to create a trigger? This sounds right because we want to have the option of having inline hyperlinks or a list of choices.
* `tags` - The tags that the passage is filed under.
* `template` - The template being used to render the passage. It will default to the default template. [_(still not sure about this)_](#a-couple-of-things-that-are-undecided)

## Triggers
On the front-end, triggers will appear as directed lines that start from one passage and lead to another.

* `passage` - The title of the passage that the trigger points to.
* `text` - The text of the trigger, similar to the text of a hyperlink.

## Tags
Users will be able to view tags when they click on a passage to edit it. They will also be able to search for passages by their tags.

* `passages` - The passages filed under the tag.
* `title` - A unique title for the tag.