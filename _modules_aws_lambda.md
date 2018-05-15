# Functions

**module\_lambda\_get\_account\_settings**()

Returns a customer's account settings.  
`python3 weirdAAL.py -m lambda_get_account_settings -t demo`

**module\_lambda\_get_function**(*text)

get specfied function. Takes function name from list_functions and region the function exists in  
`python3 weirdAAL.py -m lambda_get_function -a 'MY_LAMBDA_FUNCTION','us-west-2' -t yolo`

**module\_lambda\_list\_event\_source_mappings**()

List Lambda event source mappings  
`python3 weirdAAL.py -m lambda_list_event_source_mappings -t demo`

**module\_lambda\_list_functions**()

List Lambda functions  
`python3 weirdAAL.py -m lambda_list_functions -t demo`