# Functions

**module\_iam\_check\_root\_account**()

Attempts to call a few IAM functions to see if the account has root or IAM \[elevated\] permissions  
`python3 weirdAAL.py -m iam_check_root_account -t yolo`

**module\_iam\_get\_account\_authorization_details**()

Retrieves information about all IAM users, groups, roles, and policies in your AWS account, including their relationships to one another. Use this API to obtain a snapshot of the configuration of IAM permissions (users, groups, roles, and policies) in your account.  
`python3 weirdAAL.py -m iam_get_account_authorization_details -t yolo`

**module\_iam\_get\_account\_summary**()

Retrieves information about IAM entity usage and IAM quotas in the AWS account  
`python3 weirdAAL.py -m iam_get_account_summary -t yolo`

**module\_iam\_get\_password\_policy**()

Retrieves the password policy for the AWS account.  
`python3 weirdAAL.py -m iam_get_password_policy -t yolo`

**module\_iam\_get_user**()

Retrieves information about the specified IAM user, including the user's creation date, path, unique ID, and ARN.  
`python3 weirdAAL.py -m iam_get_user -t yolo`

**module\_iam\_list\_attached\_user_policies**(*text)

List attached user policies for specified user  
`python3 weirdAAL.py -m iam_list_attached_user_policies -a python -t yolo`

**module\_iam\_list\_entities\_for_policy**(*text)

`python3 weirdAAL.py -m iam_list_entities_for_policy -a 'arn:aws:iam::...' -t yolo`

**module\_iam\_list_groups**()

Lists the IAM groups.  
`python3 weirdAAL.py -m iam_list_groups -t yolo`

**module\_iam\_list_policies**()

Lists all the managed policies that are available in your AWS account, including your own customer-defined managed policies and all AWS managed policies.  
`python3 weirdAAL.py -m iam_list_policies -t yolo`

**module\_iam\_list\_policies\_attached**()

Lists all the managed policies that are available in your AWS account, including your own customer-defined managed policies and all AWS managed policies.  
adds the OnlyAttached=True flag (you probably want to run this one to see what's actually applied to the account)  
`python3 weirdAAL.py -m iam_list_policies_attached -t yolo`

**module\_iam\_list_roles**()

Lists the IAM roles that have the specified path prefix. If there are none, the operation returns an empty list.  
`python3 weirdAAL.py -m iam_list_roles -t yolo`

**module\_iam\_list\_user\_policies**(*text)

Lists the names of the inline policies embedded in the specified IAM user.  
`python3 weirdAAL.py -m iam_list_user_policies -a python -t yolo`

**module\_iam\_list_users**()

Lists the IAM users that have the specified path prefix. If no path prefix is specified, the operation returns all users in the AWS account. If there are none, the operation returns an empty list.  
`python3 weirdAAL.py -m iam_list_users -t yolo`