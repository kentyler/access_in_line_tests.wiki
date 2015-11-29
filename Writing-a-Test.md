To write a test add 2 lines inside any function or sub.

The first line starts with '>>>   that is the sign to the parser that the line is a test.
This markup is followed by the test function itself

The second line gives the expected results (usually one or more booleans)

>'>>>TST_field_list_exists("tbl_event_register","event_register_id,form_name,event_name,control_name")

>'true,true,true,true

I write my tests at the top of my functions or subs.
I write the test first in the immediate window (to check my syntax) and run it.
If it runs ok i copy and paste it into the function behind the "test" markup.
Then i copy and paste the results (helpful when its a long list of "true" values).