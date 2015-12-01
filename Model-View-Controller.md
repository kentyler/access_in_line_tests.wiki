To be able to get full test coverage you have to write your Access code in a Model-View-Controller pattern.

Any functions that manipulate forms or controls must do only that. To do any calculation they should call helper functions.

The helper functions should not have any references to forms, reports or controls. They can then be tested by recursively calling themselves as test functions. They make up your controller functions.

The functions that talk to forms or reports are your view functions. They can get values from controls, or set values of controls, or requery controls, but to do any calculation they should call helper functions.

For examples see the form frm_test and the module Test_Samples.