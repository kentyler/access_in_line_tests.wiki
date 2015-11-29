TST_subform_control_exists(form_name As String, subform_name As String, control_name As String)

This function checks that a control exists on a subform on a specific form. It will fail if the subform cannot be found on the main form, or if the control cannot be found on the subform.

The subform is found by its control_name, not by the name of the form that is the subform control's source object.