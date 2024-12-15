Configure session and profile

```shell
aws configure sso
SSO session name (Recommended): <session_name>
SSO start URL [None]: <start_url>
SSO region [None]: <region>
SSO registration scopes [None]: sso:account:access

If the browser does not open or you wish to use a different device to 
authorize this request, open the following URL:
https://device.sso.ap-southeastasia-1.amazonaws.com/
Then enter the code:
<code>

CLI default client Region [None]: ap-southeastasia-1
CLI default output format [None]: json
CLI profile name [123456789011_ReadOnly]: <profie_name>
```

List profiles

```shell
aws configure list-profiles
```

Sign in with profile

```shell
aws sso login --profile <profile_name>
```

Authenticate Docker to ECR

```shell
aws ecr-public get-login-password --profile <profile_name> --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws
```