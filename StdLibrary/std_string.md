# Fully Qualified Name
`::std::String`

# Uses
* [[::std::array|std_array]]

# Functions
* _Constructor_ ()

 > Creates a new instance of this object
* _Constructor_ ([[string|Native_Types]] initialString)

 > Creates a new instance of this object
* _Constructor_ ([[::std::String|std_string]] initialString)

 > Creates a new instance of this object
* [[scalar|Native_Types]] **length** ()

 > Returns the length of this string
* [[::std::String|std_string]] **subString** ([[scalar|Native_Types]] offset, [[scalar|Native_Types]] length)

 > Creates a new substring from this string starting at _offset_ and ending at _offset_ + _length_
* [[scalar|Native_Types]] **indexOf** ([[string|Native_Types]] searchString)
* [[scalar|Native_Types]] **indexOf** ([[::std::String|std_string]] searchString)

 > Returns first occurance of _searchString_ or -1 if the string could not be found
* [[bool|Native_Types]] **contains** ([[string|Native_Types]] searchString)
* [[bool|Native_Types]] **contains** ([[::std::String|std_string]] searchString)

 > Checks if given _searchString_ can be found in this string
* [[::std::array<scalar>|std_array]] **toArray** ()

 > Converts this string to a scalar array where each number represents a single character
* [[::std::String|std_string]] **append** ([[string|Native_Types]] stringToAppend)
* [[::std::String|std_string]] **append** ([[::std::String|std_string]] stringToAppend)

 > Creates new string out of this string and _stringToAppend_
*[[::std::array|std_array]] **split** ([[string|Native_Types]] delimiter)
*[[::std::array|std_array]] **split** ([[::std::String|std_string]] delimiter)

 > Creates a new string array out of this string where the elements are cut via each character in the _delimiter_ (each character in the _delimiter_ can cut a string! thus split("foo") would split the example string "barfoobar" like follow: `{ "bar, "", "", "", "bar" }`)
* [[bool|Native_Types]] **equals** ([[::std::String|std_string]] searchString)

 > Checks if this string is equal to given string (Case sensitive)
* [[::std::String|std_string]] **toUpper** ()

 > Returns a new string where all characters are uppercase
* [[::std::String|std_string]] **toLower** ()

 > Returns a new string where all characters are lowercase