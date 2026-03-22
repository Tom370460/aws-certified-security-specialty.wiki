
AWS Security Token Service (STS) AssumeRole is an API operation that lets you temporarily take on the permissions of an IAM role. You will be given temporary credential consisting of
* Access Key
* Secret Access Key
* Session Token
There are many ways to assume role, for this example I have chosen to do it via CloudShell. To do this, you will need to run he following command in CloudShell, replacing the `ACCOUNT` with the account ID and `ROLE` with the role name. Note that this command cannot be ran on the root account

`aws sts assume-role --role-arn arn:aws:iam::ACCOUNT:role/ROLE --role-session-name smm-assessment`

Running this command alone will likely result in an error due to there not being a Policy to allow this user to Assume this role
Firstly, lets create this role and allow the user to assume it. Replace the account ID and user with your own one

<img width="564" height="216" alt="image" src="https://github.com/user-attachments/assets/10a69111-6e6e-482d-a2dd-5b02790f5aed" />

Now, under Users, create this inline policy to allow said user to assume role.

<img width="617" height="176" alt="image" src="https://github.com/user-attachments/assets/4fd423a0-897e-4fea-9f80-c2a5a46fe0bb" />

After this when running the command, you should be presented with the Access Key, Secret Access Token and Session Token.
**DO NOT SHARE THIS INFO WITH ANYONE**