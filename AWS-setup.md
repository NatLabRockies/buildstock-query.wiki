# Install AWS CLI v2
These instructions are copied over from: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

## Mac

1. Download the installation package: https://awscli.amazonaws.com/AWSCLIV2.pkg
2. If you don't already have Admin right, run the tool to get admin right, or have IT perform the next step.
3. Double click the downloaded package from step 1 and follow the instruction to complete the installation.
4. Go to command line and run "aws --version" to verify successful installation. You should see version > 2.0.

## Windows
1. Download the installation package: https://awscli.amazonaws.com/AWSCLIV2.msi
2. If you don't already have admin right, have IT perform the next step.
3. Right click the downloaded installation package from step 1 and run it as administrator.
4. Go to command line and run "aws --version" to verify successful installation. You should see version > 2.0.

# Setup Credentials

## With SSO (for NREL employees)
If you are at NREL, you should be using SSO. To configure the AWS credentials when using SSO, follow these steps.

1. Go to a command line and run `aws configure sso`. This will open a browser and ask you to authorize the tool to access your AWS account. Follow the onscreen prompt and give the tool access to your aws account.

2. Next, it will ask for "SSO session name". Enter: `nrel-sso`

3. If it asks for SSO start URL. Enter: `https://nrel-ace.awsapps.com/start#/`

4. If it asks for region name, enter: `us-west-2`

5. If it asks for registration scopes, hit enter to use the default `sso:account:access`.

6. It might present you with list of accounts, as shown in screenshot below if you have multiple accounts:

<img width="955" alt="image" src="https://github.com/NREL/buildstock-query/assets/12487392/8760aabb-8229-418a-a783-8440ed8698fa">

Select the account you want to setup first. You will need to repeat the entire process and select a different account at this step to setup the credentials for all of your accounts (if you want to do that).

If you have a single account, it will automatically select that account.

7. If you have multiple roles, you will be presented with list and will be asked to pick a role.

<img width="291" alt="image" src="https://github.com/NREL/buildstock-query/assets/12487392/3f0630e6-2135-45d7-9892-8456e0fb9d22">

Select the role you want to setup SSO for, and hit enter. Typically, you would want to setup SSO for developer roles.

If you have a single role, that will be automatically picked.

8. It will ask for few more settings:

Enter `us-west-2` for region name (or any other region your data/services is in)

Enter `json` for default output format.

Enter `default` for profile name. At least one of your profile needs to be named `default`. 

This completes the SSO setup. If you want to configure other accounts and roles, please repeat the process but use a different account and role.

### Using the credential

Everytime you want to use tools that require AWS access, go to a terminal and run:

`aws sso login`

This will pop open a browser window asking for authorization. Once you authorize, all tools and software in your computer will get access to the AWS resources for a limited period of time (typically 8 - 12 hours). If you get errors saying your tokens have expired, you will need to run the command again to get new set of AWS tokens.

## With Access Key and Secret Access Key
If you have the AWS Access Key and Secret Access Key, you can simply run `aws configure` and put in the keys to complete the setup. Check the [AWS guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_CreateAccessKey) on how to create the keys if you haven't already.

<img width="460" alt="image" src="https://github.com/NREL/buildstock-query/assets/12487392/341344f2-718d-4907-b2b7-0b4a0426896d">

### Using the credential
You don't need to run anything to be able to use the credentials setup using Access Key and Secret Access Key - the software using AWS will find it automatically.