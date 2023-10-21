### "Local" Testing
While you can run the web app and database locally, some components don't currently have local options.
If you really want to do the work, here is how:

1. Install [Docker Engine](https://docs.docker.com/engine/install/)
1. Install [Visual Studio Code](https://code.visualstudio.com)
1. Install [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
1. Setup a PostgreSQL server
    - *ENV: DB_HOST, DB_PORT, DB_PASSWORD, DB_USER, DB_NAME*
1. Create a new [AWS VPC](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-getting-started.html), which will be used to isolate the lambda function
    - Give it one subnet, and no access to other networks
1. Create a new [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) function
    - *ENV: PYTEST_REGION*
    - Attach the lambda function to the newly created VPC
    - Modify the automatically created [execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html), which the lambda function will assume
        - Set the role to have one policy, [AWSDenyALL](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AWSDenyAll.html). \
        This will limit any damage that can occur if malicious user manages to escape isolation. 
    - Upload the [code for the lambda function](aws/lambda/lambda_function.py)
    - Create a [resource based policy](https://docs.aws.amazon.com/lambda/latest/dg/access-control-resource-based.html) that allows invoking this lambda function
    - Create a user, and assign it the policy you just created
        - [Setup an access key](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)
        - *ENV: PYTEST_KEY_ID, PYTEST_KEY_SECRET*
1. Setup [OpenAI API](https://platform.openai.com/docs/introduction) key
    - *ENV: OPENAI_API_KEY*
1. Setup [Mailjet](https://www.mailjet.com) account
    - *ENV: MJ_APIKEY_PUBLIC, MJ_APIKEY_SECRET*
    - [create a template for transactional email](https://documentation.mailjet.com/hc/en-us/articles/360042952713-Mailjet-s-Email-Editor-for-Transactional-Emails)
        - *ENV: MJ_TEMPLATE_ID*
    - the template must:
        - accept one variable: "VERIFICATION_CODE"
        - include default subject and sender
1. Clone this project to your workstation
1. Change directory to project root
1. Copy the template for environment variables from [this template](.devcontainer/devcontainer.env.example)
    - Paste the template values in a new file, located in `.devcontainer/devcontainer.env`
    - Place secret values in the newly created file
1. In VS Code, press F1
1. Enter command `>dev containers: open folder in container`
    - Select the project root folder
    - This will build and start the image
1. Change to `app` directory
1. Run `gunicorn -c gunicorn_config.py qcl:app`
    - This will make the app available at http://localhost:8000
