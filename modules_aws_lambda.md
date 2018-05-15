# Functions

**module\_lambda\_get\_account\_settings**()

Returns a customer's account settings.  
`python3 weirdAAL.py -m lambda\_get\_account_settings -t demo`

**module\_lambda\_get_function**(*text)

get specfied function. Takes function name from list_functions and region the function exists in  
`python3 weirdAAL.py -m lambda\_get\_function -a 'MY\_LAMBDA\_FUNCTION','us-west-2' -t yolo`

**module\_lambda\_list\_event\_source_mappings**()

List Lambda event source mappings  
`python3 weirdAAL.py -m lambda\_list\_event\_source\_mappings -t demo`

**module\_lambda\_list_functions**()

List Lambda functions  
`python3 weirdAAL.py -m lambda\_list\_functions -t demo`