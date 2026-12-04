# Change Log

Change Logs of Wider are are kept in [GNU Style](https://www.gnu.org/prep/standards/html_node/Style-of-Change-Logs.html#Style-of-Change-Logs).

Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Tue Jan 30 21:46:39 2024 +0300

    imp: fixed characters in regex and string literals
         yielding false delimiters
    fix: activator logic at updateActivators() fnc.
         isInComment(txt,pos) fnc. breaks with url
    add: comma-first support for .json files
    rem: unnecessary functions and some parts
    ver: 0.0.2
_________________________________________________

Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Wed Jan 31 22:37:29 2024 +0300

    imp: comma-first support for .json files included
         in the README.md
         pacjage.json now uses comma-first layout
         some tabs replaced with spaces in extension.js
    ver: 0.1.0
_________________________________________________

Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Fri Feb 02 2024 14:11:21 GMT+0300 (GMT+03:00)

    fix: false event checks moved to event handlers.
         isFromKbd boolean disables the text change
         event that originates from the inserts and
         replaces done in fixOnType to invoke itself.
         isFromKbd resets at editor.edit() and sets
         back at .finally() in fixOnType. It gets
         checked in onDidChangeTextDocument handler
         to prevent fixOnType to be invoked for the
         text changes originated from itself.
    ver: 0.1.2
_________________________________________________

Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sat Feb 03 2024 17:01:45 GMT+0300 (GMT+03:00)

    fix: language gets assigned if editor is defined.
         simplified relative image paths in README.md
    ver: 0.1.3
_________________________________________________

Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sat Feb 03 2024 17:35:58 GMT+0300 (GMT+03:00)

    fix: removed editor check which prevented
         disposables to subscribe at installation.
    ver: 0.1.4
_________________________________________________

Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sat Feb 03 2024 21:03:57 GMT+0300 (GMT+03:00)

    fix: false delimiters in comments are eliminated.
         some overlooked formatting in extension.js
    imp: README.md includes issue link to repo
    ver: 0.1.5
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Mon Feb 05 2024 15:34:40 GMT+0300 (GMT+03:00)

    fix: comma-first should disable when no space
         follows the left delimiter and we are on
         lower lines still typing the object.
    imp: README.md
    ver: 0.1.6
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Tue Feb 06 2024 00:39:14 GMT+0300 (GMT+03:00)

    fix: delimiters in regexes and comments should be
         working better now.
    imp: README.md
    ver: 0.1.7
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sun Feb 11 2024 17:36:42 GMT+0300 (GMT+03:00)

    fix: multiple delimiters at the end of the line
         confusing comma-first.
         when a ternary contains objects the colons
         inside the object confuse ternary layout.
         variable name can start with $ in let|var
         regex.
         comma-first is ok with irrelevant characters.
    add: convert selected object in to comma first
         layout menu command.
         README.md includes selected to comma-first
         feature.
         selection_to_comma-first.gif to ./images
         SUPPORT.md for marketplace integrity
    ver: 0.2.0
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Mon Feb 12 2024 17:02:48 GMT+0300 (GMT+03:00)

    fix: single item/property arrays/objects shouldn't
         extend to the next line with comma-first.
    ver: 0.2.1
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Wed Feb 14 2024 21:43:08 GMT+0300 (GMT+03:00)

    add: offsetOfRightPair() function
    fix: comma at first line of the block could break
    rem: unused variable
    ver: 0.2.2
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sat Feb 17 2024 15:04:31 GMT+0300 (GMT+03:00)

    fix: made ternary to not work in objects due to
         conflicting colon operator in objects.
         ternary question mark can have text after
    rem: forgotten unused variable and some renamings
    ver: 0.2.3
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sun Feb 18 2024 13:36:20 GMT+0300 (GMT+03:00)

    fix: menu typos and remove unnecessary parens.
         moved UNDO & REDO check to event listener.
         invoked the dispose function :))
    rem: unnecessary const UNDO
    ver: 0.2.4
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Mon Feb 19 2024 22:24:01 GMT+0300 (GMT+03:00)

    fix: removed needless assignment to pos argument
         of indexOfIndent for ternaries. This way pos
         stays constant. This might be useful if and
         when i decide to overload this function with
         an alignment job for variable assignments and
         object colons. Then i might decide to rewrite
         the whole thing to work on a better structure
         rather than the text in the editor for a much
         more efficient formatting. I think that will
         mark the v1.0.0
    add: declaration alingment is ok when terminated
         with ";" token. However it's getting more and
         more complex to handle this way. As mentioned
         above it's best to come up with a better
         mapping of the code text to solve all kinds
         of token based relationships. Road to v1.0.0
    mod: dix, the declaration index replaced with dps;
         the declaration position.
    ver: 0.2.5
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sat Feb 24 2024 16:30:22 GMT+0300 (GMT+03:00)

    fix: ";" breaks bad. Seems fixed.
    ver: 0.2.6
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sat Feb 24 2024 17:41:33 GMT+0300 (GMT+03:00)

    fix: Breaking Selection to Comma First when there
         are single line comments in the selection is
         now working at the cost of removing the
         comments as a quick fix. Keeping the comments
         is a backlog and will be implemented in next
         releases.
    ver: 0.2.7
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sun Feb 25 2024 18:55:41 GMT+0300 (GMT+03:00)

    fix: .alignDeclaration() fixed.
         Breaking Selection to Comma First when there
         are single line comments in the selection is
         now properly working at the cost of removing
         the comments as a quick fix. In next releases
         a better fix will be implemented.
    rem: unused variables and logs.
    ver: 0.2.8
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Mon Feb 26 2024 16:34:12 GMT+0300 (GMT+03:00)

    fix: restored .suppressIrrelevantCharacters() and
         .isDontCare() functions to previous state.
         removing comments in .commaFirstSelection()
         function considers file:///some.txt type url.
         typo in README:md
    mod: package.json with new version
    ver: 0.2.9
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Mon Feb 26 2024 22:28:29 GMT+0300 (GMT+03:00)

    fix: .commaFirstSelection() function is more
         stable.
    ver: 0.2.10
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Thu Feb 29 2024 18:02:34 GMT+0300 (GMT+03:00)

    fix: alignDeclaration() takes cursor to correct
         position when declarations end with ";".
         restored commaFirstSelection() final line to
         it's previous state.
    mod: alignDeclaration() function moved in code to
         formatting functions section
    ver: 0.2.11
_________________________________________________

Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sat Mar 02 2024 19:43:02 GMT+0300 (GMT+03:00)

    fix: stacked chaining is fine when an expression
         sequencing code block in a callback function
         is chained. More in the dev branch comments.
         Ternary "?" doesn't confuse if previous text
         on line has regex or string with ":" in it.
    ver: 0.2.12
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Mon Mar 04 2024 01:42:38 GMT+0300 (GMT+03:00)

    fix: when object returning expression sequences
         (comma first type paranthesised code blocks)
         are chained the dot "." gets the opening left
         paranthesis index.
         object methods defined with curly braces are
         now fine.
         "." is ok when there is variable declarations
         in paranthesis such as .then(function(){let})
    mod: typo fix in README.md
    ver: 0.2.13
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Fri Mar 08 2024 16:00:37 GMT+0300 (GMT+03:00)

    fix: ";" works fine in variable declarations
         "{}" wont trigger if used as object parameter
         stacked chaining change introduced by commmit
         018da2a12508a373523023257a9f83214d1ea4b2 in
         v0.2.12 reverted back. Bad Idea.
    ver: 0.2.14
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Committer: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Fri Mar 08 2024 23:00:03 GMT+0300 (GMT+03:00)
 
    fix: "{}" indented correctly with shorthand object
         method definitions.
    add: const keyword also gets special powers like
         let and var.
    rem: forgotten console.log()s
    ver: 0.2.15
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sun Mar 10 2024 15:25:05 GMT+0300 (GMT+03:00)

    add: "{}" benefits from arrow functions along with
         computed keys of shorthand method definitions
    mod: README.md
    ver: 0.2.16
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sun Mar 10 2024 22:25:11 GMT+0300 (GMT+03:00)

    fix: object parameters are difficult when it comes
         to disabling them to trigger "{}" action. As
         of this version they are fixed to a level in
         order to have correct indenting first enter
         the "{}" those defining the function's scope
         and then enter the object parameters so that
         everything gets indented properly. This will
         remain as is until it receives a proper fix.
    mod: README.md to reflect object parameters fix.
    ver: 0.2.17
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Mon Mar 11 2024 00:19:33 GMT+0300 (GMT+03:00)

    fix: bypassObject() function takes "try {" case
         into account yielding ternaries to work in
         try blocks.
    ver: 0.2.18
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Wed Mar 13 2024 19:40:00 GMT+0300 (GMT+03:00)

    fix: "{}" may this time work better in all kind of
         function / method definitions, destructuring
         arguments included.
         const|let|var was breaking comma-first when
         they were defined in a function which resides
         in comma-first applicable block or object.
    ver: 0.2.19
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Thu Mar 14 2024 21:38:53 GMT+0300 (GMT+03:00)

    fix: ternary works in =>{} type arrow functions
    ver: 0.2.20
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sun Mar 17 2024 01:15:14 GMT+0300 (GMT+03:00)

    fix: in arrows "{}" only works when "{}" follows
         "=>\s*".
         arrow object methods defined under property
         names and using "{}" is ok.
         shortand methods using "{}" don't trigger for
         "fName" in "fName({ method(){} })" but aligns
         to "method". This may break if method has a
         function parameter like "method(yyz(),x)" in
         which case "yyz" would trigger the indent.
    ver: 0.2.21
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sun Mar 17 2024 02:41:13 GMT+0300 (GMT+03:00)

    fix: v2.21 fix for "fName({ method() })" was
         breaking "method({})".
    ver: 0.2.22
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Sun Mar 24 2024 22:22:04 GMT+0300 (GMT+03:00)

    fix: object parameters coming after parameterized
         functions such as "someFunc(yyz(),{})" don't
         trigger method indenting.
    add: "try {}" indenting.
    add: "class yyz {}" indenting.
    ver: 0.2.23
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Fri Jan 02 2026 22:55:11 GMT+0300 (GMT+03:00)

    fix: rewrite comma first selection so that the
         whole change can be undone at one go.
         several tiny issues
    add: virtual editor so that we can now develop
         selection based formatting similar to comma
         first
    ver: 0.3.0
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date: Mon Jan 12 2026 22:13:48 GMT+0300 ()

    fix: insert and replace methods of the virtual
         editor to be private.
         comma first selection on deep indented
         objects breaking problem.
         comma first selection now looks very solid.
    add: head and tail selections to the user defined
         selection in order to secure comma first
         selection functionality on deep indented
         object declarations such as the ones
         defined under nested function definitions
    mod: formatted some long function parameters
         into comma first
    ver: 0.3.1
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Mon Jan 19 02:18:51 2026 +0300

    fix: "??" "??=" "?." false positive controls to
         ternary formatting.
    add: formatSelectedTernary menu functionality
    mod: commaFirstSelection for unification with
         formatSelectedTernary. renamed it to
         formatSelection
    ver: 0.4.0
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Sat Jan 24 11:26:27 2026 +0300

    fix: simplification at nix assignment when
         chgtxt is ":". forgotten dps variable
         defined in fixOnType.
    add: isTernaryColon function to gain ternary
         formatting ability within object literals
         and modified fixOnType function accordingly
    mod: the getText method of the returned object
         by document accessor of the virtual editor.
    ver: 0.4.1
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Wed Jan 28 22:33:32 2026 +0300

    fix: isTernaryColon function for improved parsing
         logic to fix the broken ternary formatting.
    ver: 0.4.2
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Fri Jan 30 18:44:06 2026 +0300

    add: functionality to not leave whitespace in
         empty braces, square braces and parens.
    fix: isTernaryColon function due to ternary colon
         not formatting correcly when there is block
         starting with "{" in ternary branch. such as
         an arror function block.
         bypassObject function due to blocks
         containing object literals were breaking if
         the block opening "{"} and object literal
         opeaning "{" are on the same line.
         empty braces, square braces and parens.
    ver: 0.4.3
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Fri Jan 30 20:22:12 2026 +0300

    fix: CHANGELOG.md broken format fix
    ver: 0.4.4
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Sat Jan 31 17:04:57 2026 +0300

    fix: add getPreviousMethodIndex function for
         improved previous method index retrieval
         for stacked method chaining functionality
    ver: 0.4.5
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Sat Jan 31 22:11:18 2026 +0300

    fix: update regex in bypassObject function for
         improved ternary handling when there is
         TypeScript function return types.
    ver: 0.4.6
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Sun Feb 1 23:05:11 2026 +0300

    fix: correct indexOfIndent function to properly
         handle bracket matching for stacked method
         chaining
    ver: 0.4.7
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Sun Feb 8 18:13:09 2026 +0300

    fix: monster regex for "{}" to correct wrong
         indenting when there is whitespace between
         paranthesised arguments of arrow functions
    ver: 0.4.8
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Tue Feb 10 01:30:18 2026 +0300

    fix: add condition for text with leading colon in
         the line to allow ternary formatting for "?"
         logic when in an object literal
    ver: 0.4.9
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Wed Feb 25 22:56:24 2026 +0300

    add: comma first selection now preserves comments
    fix: preserve comments during text formatting
         operations by extracting and reattaching
         them. The previous exact key matching in
         comment reattachment failed when whitespace
         or other variations existed between code
         and comments. Now uses a variety of
         key.includes() for more flexible matching.
         Also fixes operation order where strippedText
         was referenced before computation.
         improve comment matching to use partial
         key matching. Still may behave weirdly. So
         be careful using this functionality if
         comments are involved.
    ver : 0.4.10
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Fri Feb 27 20:08:53 2026 +0300

    fix: At indexOfIndent make counter decrement
         conditional on mode not being a semicolon or
         block being zero to make allignDeclaration
         function to work with function expressions
         with braces. Now declaration allignment
         works with complex function expressions.
    ver: v0.4.11
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Wed Apr 1 02:43:39 2026 +0300

    fix: update regex in suppressIrrelevantCharacters
         to distinguish regex from "/" division
         operator characters even if there are two
         of them in a row.
         enhance comment extraction and reattachment
         support for standalone comments logic in
         Selection to Comma First
    ver: v0.4.12
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Tue Nov 10 14:28:30 2026 +0300

    fix: refactor isDontCare function to utilize
         suppressIrrelevantCharacters for improved
         logic. which also fixes the misjudgement of
         two non-consecutive division operators ("/")
         as start of line comment.
    ver: v0.4.13
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Tue Nov 10 14:46:24 2026 +0300

    fix: update indexOfIndent to return indentation
         string considering the tab characters for
         improved formatting in editor.
         refactor comment extraction and reattachment
         logic for improved accuracy.
         enhance alignment logic in declaration handling
         for improved alignment / indentation accuracy
         when declaration is a function with similar
         declarations.
         enhance indentation handling in method chaining
         for improved formatting and accuracy when there
         are leading tabs.
         enhance indentation handling by implementing
         dynamic tab size and improving visual column
         calculations
         improve indentation handling in activate
         function by adjusting position calculations for
         ternary formatting
    ver: v0.4.14
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Wed Nov 25 21:29:08 2026 +0300

    fix: enhance indentation handling by implementing
         dynamic tab size and improving visual column
         calculations.
         version bump to publish proper master branch.
    ver: v0.4.15
_________________________________________________

Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Thu Nov 26 15:38:36 2026 +0300

    fix: a tab before the opener on the same line
         (e.g. the selection's first line is tab-indented,
         or a comma on a tab-indented line) was breaking
         Selection to Comma-First
    ver: v0.4.16
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Sun Nov 29 12:06:02 2026 +0300

    fix: alignDeclarations when object destructuring at
         definition and update version to 0.4.17 in
         package.json
    ver: v0.4.17
_________________________________________________
Author: Ömer Kaşdarma <omer.kasdarma@gmail.com>
Date:   Sat Dec 5 02:22:41 2026 +0300

    fix: enhance suppression of irrelevant characters
         especially when there are multiline template
         literals those contain ternary or object specific
         characters and improve line handling in activate
         function.
    ver: v0.4.18