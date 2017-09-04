## Purpose

A function that can find a handout or character sheet and output an HTML link to it. It can also take an address to form an HTML link to that location with the given text. 

## Usage

#### getLink(Name, Link)

If `Link` is not given, the function searches the names of your handouts and character sheets for a close match to the `Name` input. Spaces and dashes are interchangeable. Capitalization does not matter.

If there are multiple matches, exact matches will be prioritized. If there are still multiple matches, the function will link to the first match. If no matches are found, it will instead return the string `Name` with no HTML link.

If a `Link` is given in the input, the function will create a hyperlink with the text given by `Name`, and the link given by `Link`.