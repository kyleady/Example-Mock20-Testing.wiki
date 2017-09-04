## Purpose

A central place to hold recognized numerical calculations done in text.

## Usage

#### numberModifier.calc(stat, operator, modifier)
* `stat` is the string of the base value.
* `operator` is the string of the calculation type. It will search for the first recognized symbol. The following are currently recognized.
  * `'+'`
  * `'-'`
  * `'*'`
  * `'/'`
  * `'='`
* `modifier` is a string the operator uses.

Examples

    numberModifier.calc('2', '+=', '4');
    //returns 6

    numberModifier.calc('2', '?*', '4');
    //returns 8

    numberModifier.calc('2', '=', 10');
    //returns 10

    numberModifier.calc('2', '', '4');
    //returns 2
    //no recognized operator was found, so no calculation was done

#### numberModifier.regexStr()

Outputs the regex (in string form) of the recognized operators and signs.