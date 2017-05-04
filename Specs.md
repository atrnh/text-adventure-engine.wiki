Specs for a text adventure game/Twine clone. For a basic idea of what I have in mind, check out [Twine 2](https://twinery.org/2/#!/stories), which is browser-based. 

# Table of contents
* [Features](#features)
* [Data structures/Objects](#data-structures)
* templates

# Features
Text adventure games are a form of interactive fiction - by clicking on certain hyperlinks or choices, the player can influence the plot of the game.

This game engine will allow users to create their own text adventure game.

(You will often see the acronym, CRUD. It just stands for create, read, update, and delete.)

Users should be able to:
* CRUD a [passage](#passages). A passage is a discrete chunk of text that can lead to other passages through triggers.
* CRUD tags on a passage. Tags will help the user remember what is going on in their passage and help users search different passages. For example, maybe they only want to see the passages they wrote involving a certain character.
* CRUD a trigger. A trigger is a hyperlink that leads to another passage. Passages have multiple triggers, but a trigger can only lead to one passage.
* Compile their finished story into an .HTML page
* Import an existing story from an .HTML page... or some other file type.
* CRUD custom JavaScript. Users should be able to add custom behaviors.
* CRUD custom CSS. Users should be able to override existing styles.

# Data structures/Objects
High-level descriptions of data structures

## Passages
ddd