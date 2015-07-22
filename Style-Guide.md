Style Guide
=================================

If you make any contributions to the project, you are you are agreeing that any code you have contributed will be licensed under the projects licensing.

Following this guide and formatting your code as detailed will likely get your pull request merged much faster than if you don't (assuming the written code has no mistakes in itself).

Most of the examples are C++ code, but a few are Lua script.

***

##### Using C++14 features is encouraged.

##### Try to use C++ standard data types whenever possible.

##### Try to eliminate all compiler warnings from your code.

##### Use tabs for indention, spaces for alignment. Use UNIX line endings.

##### Try to limit lines of code to a maximum of 100 characters.
- Exceptions will be made, but try. Typically with well formatted code, you won't go over 80 or so characters anyway.
- Generally up/down scrolling is preferable to left/right scrolling as long as your code isn't [smelly](https://en.wikipedia.org/wiki/Code_smell) and hard to read

##### Trim all trailing whitespace.
- Do not create excessive blank space without reason.
- Do not confuse trailing whitespace with leading whitespace.

##### Do not use Hungarian notation.
- Use UpperCamelCase whenever possible, use SNAKE_CASE (underscores) when not.
- Abbreviations should be fully uppercase.

 - OK:

    ```c++
	ENUM GoodGenericHexEnum // Note the casing.
	{
		Thing           = 0x0001,
		BiggerThing     = 0x0002,
		EvenBiggerThing = 0x0004,
		JustThing       = 0x0008
		// See how the indention was done with tabs, but the equal signs were aligned using spaces?
	}
    ```

 - Also OK:

    ```c++
	ENUM ALSO_GOOD_GENERIC_HEX_ENUM // underscores.
	{
		THING_1 = 0x0001,
		THING_2 = 0x0002,
		THING_3 = 0x0004,
		THING_4 = 0x0008
	}
    ```

 - NOT OK:
 (Tabs and spaces have been replaced with underscores and dashes for visibility)
    ```c++
____ENUM-badgenerichexenum-//-MY-EYES!
____{
________Thing________________=-0x0001,____
-----____BiggerThing________-____=____0x0002,-
____-____EvenbiggerThing________=-0x0004,________
____----JustThing____________=-0x0008----____--____
________//-Don't-do-this.-Tabs-should-not-be-used-for-alignment.
________//-Don't-mix-spaces-between-tabs-or-tabs-between-spaces...
________//-...And-don't-leave-either-trailing!
____}
    ```

##### It is preferred to fully uppercase compile time constants and use underscores to separate words.
- Example: `const int MAX_THING = 999;`

##### Braces go on the next line.
- Even if you think bracing unnecessary, it is preferred to do it anyway.
 - This is how we want things done:

    ```c++
	function()
	{
		if (condition)
		{
			DoStuff
		}
	}
    ```

 - Not like this:

    ```c++
	function(){
		DoStuff
	}
    ```

 - Acceptable but not preferred:

    ```c++
	function()
		DoStuff
    ```

 - And NEVER EVER do this:

    ```c++
	if (condition)
	{
		DoStuff
	}
	else
		DoOtherStuff
    ```

##### Don't collapse single line conditional or loop bodies.

 - Yes:

    ```c++
	if (condition)
		return 0;

	while (var != 0)
		var--;
    ```
 - No:

    ```c++
	if (condition) return 0;

	while (var != 0) var--;
    ```

##### References and pointers have the ampersand or asterisk against the type name, not the variable name.
- Example: `int* var`, not `int *var`.

##### Avoid using multi-line block commenting (`/* Comment text */`), use multiple single-line comments (`// Comment text`) instead.
- If the line + commenting is short, it is ok to place the comment on the same line as code else it must use its own line.
- Do not draw boxes to contain your comments. That is only allowed for the copyright notice.

 - OK:

    ```c++
	if (condition) // Do stuff
	{
		stuff
	}
    ```

 - Also OK:

    ```c++
	// Explaining stuff
	// Still explaining stuff
	if (condition)
	{
		stuff
	}
    ```

 - NOT OK:

    ```c++
	if (condition AND condition AND condition AND condition AND condition AND condition AND condition) // Do a really really really really really really long comment and stuff
	{
		stuff
	}
    ```

 - Also NOT OK:

    ```c++
	//--------------------------------------------------------------------------\
	//                                                                          |
	//  my comment                                                              |
	//                                                                          |
	//--------------------------------------------------------------------------/
	if (condition)
	{
		stuff
	}
    ```

 - Still NOT OK:

    ```c++
	/*--------------------------------------------------------------------------\
	|                                                                           |
	|  my comment                                                               |
	|                                                                           |
	\--------------------------------------------------------------------------*/
	if (condition)
	{
		stuff
	}
    ```

##### Please don't bunch up your code or comments tightly, some contributors are vision impaired.
- Also if you are aligning conditional, please don't put extra whitespace inside braces/brackets/parenthesis.
 - Good, easy to see:

    ```lua
	if (condition) then
	-- Lua Comment
    ```

    ```c++
	if (condition)
	// C++ Comment
    ```

 - Bad, this is harder on the eyes:

    ```lua
	if(condition)then
	--lua comment
    ```

    ```c++
	if(condition)
	//c++ comment
    ```


 - This is just weird, the person who taught you to do this needs slapped:

    ```lua
	if(  condition9 )then
	else(condition10)then
    ```
