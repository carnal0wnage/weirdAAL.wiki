# Set a AWS key pair

* WeirdAAL uses boto3 and it handles standard AWS keypair setups.  This means that WeirdAAL will also support STS tokens via the boto3 library.

* copy env.sample to .env and put in a AWS keypair

```
$cat env.sample
[default]
aws_access_key_id = <insert key id>
aws_secret_access_key = <insert secret key>

$cp env.sample .env
```
* WeirdAAL overwrites the local AWS_SHARED_CREDENTIALS_FILE environment variable with .env
* .env contains the key we want to test/use
```
os.environ['AWS_SHARED_CREDENTIALS_FILE'] = '.env'
```




# TLDR
1. cp env.sample to .env and put in a key pair
2. python3 weirdAAL.py -m recon_all -t MyTarget
3. python3 weirdAAL.py -m list_services_by_key -t MyTarget
4. pivot from there based on available services