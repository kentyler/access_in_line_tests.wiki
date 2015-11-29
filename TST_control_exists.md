TST_control_exists(form_name As String, control_name As String) As Boolean

This function is used to test that a control exists on a form. I used in in any function that refers to a form control other than the control that called it.

The error this would catch would be if a control were renamed on a form that was being used by some function that either read or set its value.