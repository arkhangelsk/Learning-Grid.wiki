**Search for a specific pattern (literal match) by giving exact string**

```javascript
let myString = "Hello, Welcome to STT!";
let myRegex = /STT/;
let result = myRegex.test(myString); 
```
**Search for multiple patterns using OR operator `|`**

For example, if you want to match "true" or  "false", the regex you use is /true|false/

```javascript
let carString = "Tom has a Nissan Car.";
let carRegex = /Honda|Toyota|Nissan/; 
let result = carRegex.test(carString);
```

**Ignore Case while matching a pattern by using `i` flag**

```javascript
let myString = "Software Testing Trends";
let sttRegex = /testing/i; 
let result = sttRegex.test(myString);
```

**How to extract matched value?**

Use .match()method. You need to apply the method on a string and pass in the regex inside the parentheses.

```javascript
let sttStr = "Welcome to STT";
let sttRegex = /stt/i;
sttStr.match(sttRegex);
// Returns ["STT"]
```

**Search or extract a pattern more than once by using `g` flag**

You can use the `g` flag to search or extract a pattern more than once.

```javascript
let searchStr = "Try, Try, & Try Again";
let matchRegex = /Try/g;
searchStr.match(matchRegex);
// Returns ["Try", "Try", "Try"]
```

**Match using Wildcard Period** `.` 

* The wildcard character . will match any one character except the newline. 

```javascript
let searchStr = "Try, Try, & Try Again until you Succeed, ";
let matchRegex = /.ucceed/; 
let result = matchRegex.test(searchStr);
//Return Succeed
```

**Match using character classes**

Character classes allow you to define a group of characters that you wish to match by placing them inside the square brackets `[`and `]`.

```javascript
let sampleString = "This is just a try to learn regex expressions.";
let vowelRegex = /[aeiou]/gi;
let result = sampleString.match(vowelRegex);
```

**Matching a range of characters by using a hyphen character** `-`

```javascript
let quoteSample = "Automation does not make optimism obsolete.";
let alphabetRegex = /[a-z]/gi; 
let result = quoteSample.match(alphabetRegex); 
```
**Return a collection of both numbers and letters extracted from a string**

```javascript
let sampleString = "This is just a try to learn regex expressions having numbers and characters yf24rwrwdy2424 .";
let mixedRegex = /[j-p1-3]/gi;
let result = sampleString.match(mixedRegex);
```

**Handling characters that you don't want to match (aka `negated character sets`)**

Place a caret character `^` after the opening bracket and before the characters you do not want to match. For example, `/[^aeiou]/gi` matches all characters that are not a vowel. 

```javascript
let sampleString = "This is just a try to learn regex expressions.";
let notVowelRegex = /[^aeiou]/gi;
let result = sampleString.match(notVowelRegex);
```

### Matching One or More with the Plus `+` sign
**Find matches when a letter or sequence of letters occurs one or more times in search string**

* You can match a letter or sequence of letters that occur one or more times by writing a regex that uses the `+` sign.
* The group preceding a plus must appear at least once. It is not optional. 

```javascript
let searchString = "Mississauga";
let matchRegex = /s+/; 
let result = searchString.match(myRegex);
```

### Matching Zero or More with the Star `*` sign
**Find matches when a letter or sequence of letters occurs zero or more times in search string**
* The * (called the star or asterisk) means “match zero or more”.
* The group that precedes the star can occur any number of times in the text. 
* It can be completely absent or repeated over and over again.
* If you need to match an actual star character, prefix the star in the regular expression with a backslash `\*`

```javascript
//Example 1:
let searchStr = "Wooooooooooah!";
let matchRegex = /Wo*/; 
let result = searchStr.match(matchRegex);
//Returns Woooooooooo

```
```javascript
//Example 2:
let spelling = "Superwoman";
let spellingRegex = /Super(wo)*man/; 
let result = spellingRegex.test(spelling);

```

**Find Characters with Lazy Matching**

A lazy match finds the smallest possible part of the string that satisfies the regex pattern.  You can use the `?` character to perform lazy matching. 

Note: The opposite is a greedy match that finds the longest possible part of a string that fits the regex pattern and returns it as a match. 

```javascript
let searchStr = "<h1>Testing is fun</h1>";
let matchRegex = /<.*?>/; 
let result = searchStr.match(matchRegex);
// This will find <h1> begining tag instead of matching complete h1 tag statement.
```
```javascript
let sampleStr = "HeyHeyHey just do it";
let strRegex = /(Hey){1,3}?/;
let result = strRegex.test(sampleStr);
```
**Match beginning string Patterns**

When the caret is used outside of a character set, it searches for patterns at the beginning of strings.

```javascript
let firstSearchStr = "Testing is fun.";
let firstRegex = /^Testing/;
firstRegex.test(firstSearchStr);// Returns true
let secondSearchStr = "Automated Testing is more fun.";
firstRegex.test(secondSearchStr);// Returns false
```

**Match Ending String Patterns**

 Use dollar sign character `$` at the end of the regex to search for patterns at the end of strings.

```javascript
let scenario = "user add the item to the cart";
let endRegex = /cart$/; 
let result = endRegex.test(scenario);
```

### Shorthand Character Classes

**Match letters, numbers & underscore**

\w -  This shortcut is equal to [A-Za-z0-9_]. This character class matches upper and lowercase letters, numbers & the underscore character (_)

```javaScript
let sampleString= "Test automation is so fun_Lets start, ready 1 2 3.";
let regexPattern = /\w/g; 
let total = sampleString.match(regexPattern).length;
console.log(total);

// output: 39
```

**Match everything other than Letters and Numbers**

\W - This shortcut is equal to  [^A-Za-z0-9_]

```javaScript
let sampleString= "Test automation is so fun_Lets start, ready 1,2,3.";
let regexPattern = /\W/g; 
let returnedCharacters = sampleString.match(regexPattern);
let total = sampleString.match(regexPattern).length;
console.log('Returned characters:', returnedCharacters)
console.log(total);

// output: 
// Returned characters: [ ' ', ' ', ' ', ' ', ' ', ',', ' ', ' ', ',', ',', '.' ]
// 11
```

**Match all numbers**

\d - This shortcut is equal to the character class [0-9]. It looks for a single character of any number between zero and nine.

```javascript
let sampleString= "Test automation is so fun_Lets start, ready 1,2,3.";
let regexPattern = /\d/g; 
let returnedNumbers = sampleString.match(regexPattern);
let total = sampleString.match(regexPattern).length;
console.log('Returned Numbers:', returnedNumbers)
console.log(total);

// output: 
// Returned Numbers: [ '1', '2', '3' ]
// 3

```

**Match all non-numbers**

\D - This shortcut is equal to the character class [^0-9]. It looks for non-digit characters

```javascript
let sampleString= "Test automation is so fun_Lets start, ready 1,2,3.";
let regexPattern = /\D/g; 
let total = sampleString.match(regexPattern).length;
console.log(total);

// output: 
// 47
```

**Match Whitespace Characters**

\s -  This shortcut is equal to [ \r\t\f\n\v]. This character class matches whitespace, carriage return, tab, form feed, and new line characters

```javaScript
let sampleString= "Test automation is so fun_Lets start, ready 1,2,3.";
let regexPattern = /\s/g; 
let returnedCharacters = sampleString.match(regexPattern);
let total = sampleString.match(regexPattern).length;
console.log('Returned characters:', returnedCharacters)
console.log(total);

//Output:
//Returned characters: [ ' ', ' ', ' ', ' ', ' ', ' ', ' ' ]
//7

```

**Match Non-Whitespace Characters**

\S -  This shortcut is equal to [^ \r\t\f\n\v]. This character class matches everything except whitespace, carriage return, tab, form feed, and new line characters

```javascript
let sampleString= "Test automation is fun;";
let regexPattern = /\S/g; 
let total = sampleString.match(regexPattern).length;
console.log(total);

//Output:
// 20
```

### Quantity Specifiers

**Specify the lower and upper number of patterns**
* used to specify a lower and upper number of patterns using curly brackets ({ and }) 
* Use two numbers between the curly brackets - for the lower and upper number of patterns.

```javascript
//Example 1:
let sampleStr = "Pleassssssssse do!";
let strRegex = /Pleas{3,7}e\sdo!/;
let result = strRegex.test(sampleStr);
console.log(result);

```
```javascript
//Example 2:
let sampleStr = "HaHaHaHaHa just do it!";
let strRegex = /(Ha){3,7}\sjust do it!/;
let result = strRegex.test(sampleStr);
```

**Specify only the lower (or upper) number of matches**
* Specify the lower number of patterns. Keep the first number followed by a comma.
* You can also leave either the first or second number in the curly brackets to leave the minimum or maximum unbounded. For example (Hey){,5} will match zero to five instances of text `Hey`.

```javascript
let sampleStr = "Pleassssse do!";
let strRegex = /Pleas{4,}e\sdo!/i;
let result = strRegex.test(sampleStr);
console.log(result);

```


**Specify the exact number of matches**
* Specify a certain number of patterns. Use number between the curly brackets.

```javascript
//Example 1:
let sampleStr = "Please do!";
let strRegex = /Pleas{1}e\sdo!/i;
let result = strRegex.test(sampleStr);
console.log(result);

```
```javascript
//Example 2:
let sampleStr = "Hey just do it!";
let strRegex = /(Hey){1}\sjust do it!/;
let result = strRegex.test(sampleStr);
```

**Optional Matching with the Question Mark**
* Specify the possible existence of an element with a question mark `?`
* checks for zero or one of the preceding element. 
* previous element is optional.

```javascript
//Example !:
let spelling = "behavior";
let spellingRegex = /behaviou?r/; 
let result = spellingRegex.test(spelling);
console.log(result);

```
```javascript
//Example 2:
let spelling = "Superwoman";
let spellingRegex = /Super(wo)?man/; 
let result = spellingRegex.test(spelling);

```

###  Lookahead Patterns

Two kinds of lookaheads: 
positive lookahead 
negative lookahead.

**Positive Lookahead**
* A positive lookahead asserts that the element in the search pattern is there, but won't actually match it. 
* A positive lookahead is written as (?=...), a pair of parentheses, with the opening parenthesis followed by a question mark and an equal sign; the ... is the required part that is not matched.
* Any valid regular expression can be used inside the lookahead. 

Example: 
(?=foo)	Lookahead - Asserts that what immediately follows the current position in the string is foo

**Negative Lookahead**
* A negative lookahead will assert that the element in the search pattern is not there.  
* A negative lookahead is used as (?!...) - a pair of parentheses, with the opening parenthesis followed by a question mark and an exclamation point.   
* Any valid regular expression can be used inside the lookahead.    

(?!foo)	Negative Lookahead - Asserts that what immediately follows the current position in the string is not foo

### Mixed Grouping of Characters

Use parentheses ()  to check for groups of characters.

```
let testStr = "Automation";
let testRegex = /A(utoma|mbi)tion/g;
const result = testRegex.test(testStr);
console.log(result);

```

### Capture Groups

**Reuse Patterns Using Capture Groups**

* Search for repeat substrings using capture groups. 
* Parentheses, ( and ), are used to find repeat substrings. 
* You put the regex of the pattern that will repeat in between the parentheses.

```javascript
let repeatStr = "Automation Automation Automation";
let repeatRegex = /(\w+)(\s)\1\2\1/;
console.log(repeatRegex.test(repeatStr)); 
console.log(repeatStr.match(repeatRegex)); 
```

**Use Capture Groups to Search and Replace** 

* Search and replace text in a string using .replace() on a string.  
* The inputs for .replace() is first the regex pattern you want to search for.  
* The second parameter is the string to replace the match or a function to do something.  

```javascript
let sampleText = "Automation is difficult.";
let replaceRegex = /difficult/;
let updatedText = sampleText.replace(replaceRegex, "fun");
console.log(updatedText);
```

## Summary
`^` - Beginning of a string

`$` - End of a string

`.` - Any single character except the newline. 

`?` - Repeat previous character zero or one time. 

`*` - Zero or more of the preceding character. 

`+` - Repeat the previous character one or more times. 

`.*` - Matching Everything with Dot-Star using a greedy mode.

`.*?` - Match any and all text in a nongreedy fashion.

`\` - Escape next character. This is required for any of the special characters that are part of the syntax. For example, the `\(` and `\)` escape characters match actual parenthesis characters.

`\d` - Any numeric digit from 0 to 9.

`\D` - Any character that is not a numeric digit from 0 to 9.

`\w` - Any letter, numeric digit, or the underscore character.

`\W` - Any character that is not a letter, numeric digit, or the underscore character.

`\s` - Any space, tab, or newline character. 

`\S` - Any character that is not space, tab, or newline.

[list] - Any character in the list. For example, "[aeiou]" matches any single vowel character.

[^list] - Any character not in the list. For example, "[^q]" matches any character except `q`.

[A-Z] - Any character between 'A' and 'Z'. For example, 

[0-9] - matches any single digit.

[a-zA-Z0-9] - matches all lowercase letters, uppercase letters, and numbers.

{n} - matches exactly n of the preceding group.

{n,} - matches n or more of the preceding group.

{,m} - matches 0 to m of the preceding group.

{n,m} - matches at least n and at most m of the preceding group.

{n,m}? or *? or +? - performs a nongreedy match of the preceding group.
