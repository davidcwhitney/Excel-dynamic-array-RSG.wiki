Welcome to the Excel-dynamic-array-RSG wiki!

=Random_String_Generator(,,,,,,)
(intMinANSI, intMaxANSI, intMinLength, intMaxLength, intCountOfStrings, strCaseSelection, strANSIRangeSelection) 

You can restrict the output by selecting min/max ANSI, min/max string length, alpha case (Both, Upper, Lower) and/or a predefined range of characters (Alpha, Numeric, Alphanumeric, All).  No parameter is “optional” but all have defaults so may be passed empty.

For example, one million strings of ASCII printing characters between length 3 and 100 is written
=Random_String_Generator(33,126,3,100,1000000,,)

Another example, five thousand strings of upper case letters fixed length 10
=Random_String_Generator(,,10,10,5000,”Upper”,”Alpha”)

In practice the formula's intermediate result is a single array of random characters within the user selected range having the selected count of rows and max string length count of columns.  A second array is generated having random numbers between min/max string length.  The first array is concatenated by row to contain the random count of characters, all other characters in the row are discarded.