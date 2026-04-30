When receiving data from the panel application this is made available in one of the Panel variables.
The Variables are publicly available from the panel. They must be copied to a local variable
while handling the event. The value is not available after a next event.<br>
example:<br>
` myValue = Panel.cydr_int;`<br>

The variable type is made available in the Panel.vpr_type variable (of vp_type::).
In most cases there is no need to check the type of an incoming value since there can only be one.<br>


Example:<br>
`if (Panel.cydr_type == cyd_int) myInt = Panel.cydr_int;`

At this time only two variable types are used: cyd_void (button, display) and cyd_int (slider).<br>

|Variable name| Type |Type Name|
|:------------|:-------|:--------|
|Panel.cydr_void |void|cyd_void|
|Panel.cydr_int |int16_t|cyd_int|

In Panel.vpr_type you can find the type oft the variable received. As shown in the example you can check the type before handling.

|Variable name| Holds|
|:------------|:-------|
|Panel.cydr_type |cyd_type (of received value)|


Types indicated in cydr_type.
|cyd_type| variable type|
|:------------|:-------|
|CYD_void |indicates void event|
|CYD_int |indicates int16_t|






