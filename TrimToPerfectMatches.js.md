## Purpose

Often times an API Command will allow players to specify things by keywords, but other times they want to specify something by its exact name. This method trims down all the matching objects to the first exact matches, but only if there is an exact match.

## Usage

#### trimToPerfectMatches(objs, phrase)
* `objs` is an array of objects.
* `phrase` is a single string, before they were split into an array of keywords.

If any objects with a `name` (or `_displayname` for players) that exactly matches the phrase, only an array of the first exact match will be returned. If none of the objects are an exact match, the original `objs` array will be returned unmodified.

Example

    var Phrase = "cat dog";
    var results = matchingObjs("character", Phrase.split(" "), function(possibleMatch){
      return possibleMatch.get("controlledby") == "all";
    });
    
    results = trimToPerfectMatches(results, Phrase);

If the character 'DogCat' existed, it would be returned in the results from the `matchingObjs` array. As long as there are no characters with the exact title 'cat dog', 'DogCat' would survive the `trimToPerfectMatches()`.