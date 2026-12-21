# AWS CLI

## Installation

```bash
❯ curl -fsSL https://awscli.amazonaws.com/v2/install.sh | bash
Resolving user-local install paths:
  HOME=/home/anhao
  XDG_DATA_HOME=<unset, using default>
  XDG_BIN_HOME=<unset, using default>
Installing AWS CLI 2.38.0
Downloading AWS CLI installer from https://awscli.amazonaws.com/awscli-exe-linux-x86_64-2.38.0.zip?src=script-exe
######################################################################## 100.0%
Downloading AWS CLI signature from https://awscli.amazonaws.com/awscli-exe-linux-x86_64-2.38.0.zip.sig?src=script-exe
######################################################################## 100.0%
GPG signature verified.
You can now run: /home/anhao/.local/bin/aws --version
Tip: run 'aws configure agent-toolkit' to set up AWS skills and the AWS MCP server for your AI coding agent(s).
AWS CLI 2.38.0 installed to /home/anhao/.local/share/aws-cli
Ensure /home/anhao/.local/bin is on your PATH. When multiple installs exist, PATH order determines which 'aws' runs.
```

## Configure

config: `aws configure`

Note: the values you provide for the AWS Access Key ID and the AWS Secret Access Key will be written to the shared credentials file (`~/.aws/credentials`). The file `/home/anhao/.aws/credentials` is accessible by other users. Consider running `chmod 600 /home/anhao/.aws/credentials` to restrict access to only your user.

Add another profile: `aws configure --profile new-profile-name`

```bash
# List all profile names
aws configure list-profiles

# View the active profile's details
aws configure list
aws configure list --profile your-profile-name
```

You can rename the profile `default` by editing the two files in `~/.aws/` (there is no `aws configure rename` command).

- Edit `~/.aws/credentials`
- Edit `~/.aws/config` (Notice the `config` file **requires** the word `profile `before any name that isn't `default`.)

Set `AWS_PROFILE` for your current terminal session: `export AWS_PROFILE=cli-admin`. After running that, `aws configure list` and all other `aws` commands will automatically use `cli-admin` without needing `--profile`. And if you ever want to switch to your other profile for a single command, `--profile other-name` will always override `AWS_PROFILE`.

## General Commands

```bash
aws sts get-caller-identity
```

---

EC2

```bash
aws ec2 describe-instances
```

---

 S3 Commands

```bash
# list buckets in your AWS account
aws s3 ls

# upload file to s3
aws s3 cp test.txt s3://adrepo-etl/etl-harbest-webapi/
```

### Lambda

```bash
aws lambda get-function-configuration --function-name arn:aws:lambda:ap-southeast-2:617698309545:function:string-reversal --region ap-southeast-2
```

This AWS CLI command retrieves the **settings and metadata** of an existing AWS Lambda function named `string-reversal`—it does _not_ download the code or run the function, it just inspects how it is configured.

You can `git init`, tell me what to build, and I'll write the code, package it, and deploy it to `string-reversal` with `aws lambda update-function-code` while leaving `git commit` to you. When zipping for Lambda, I only package what the function actually needs at runtime (e.g. `lambda_function.py`, any helper modules, and pip dependencies if needed)—**not** `.git/`, `.gitignore`, tests, READMEs, or `__pycache__/`.\
If you'd like, I can also pull down the current code from `string-reversal` into this workspace first so you have a clean starting point.

Yes! You can write and edit the Lambda code locally in your editor with all your extensions, Vim keybindings, and Git setup—no need to use the AWS Console web editor.\
Whenever you're ready, just ask me to package and deploy it to AWS Lambda (and I can also invoke it or pull CloudWatch logs to verify it works).
