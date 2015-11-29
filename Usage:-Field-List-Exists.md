    Public Function event_is_event_registered(form_name As String, event_name As String,
     Optional control_name As String = "XXX")
    '>>>TST_field_list_exists("tbl_event_register","event_register_id,form_name,event_name,control_name")
    'true,true,true,true
    On Error GoTo log_error
        '** Called By:
        '** events.on_open
        '** events.on_click
        Dim frm As Form
            If control_name = "XXX" Then
    10          event_is_event_registered = DCount("event_register_id", "tbl_event_register",
                    "form_name='" & form_name & "'  AND event_name = '" & event_name & "'")
            Else
    20          event_is_event_registered = DCount("event_register_id", "tbl_event_register", "form_name='" 
                 & form_name & "' AND control_name = '" & control_name & "' 
                 AND event_name = '" & event_name & "'")
            End If
        Exit Function
    log_error:
        Dim location As String
       location = "events_event_is_event_registered_" & form_name & "_" & event_name
        Call log_error(Err.Number, Err.Description, Erl, location)
    End Function
