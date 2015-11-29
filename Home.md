In Line Testing is made up of a module ("Test") and a form for running your tests ("frm_Tests")

The tests are written as comments inside of subs and functions using specialized test functions from the module.

When the tests are run the test code goes through all your code and the code behind forms looking for the special line prefix that sets out test lines. It then executes the functions on those lines and compares the result with the lines holding the expected result.

If the test passes the number of passed tests is incremented.

If the test fails the number of failures is incremented and a message describing which test function failed is stored in memory.

After all the tests have run the number of passed/failed tests is printed on the test form along with the messages from any failed tests.

By design one test that fails is included and always prints.

