Setting up and Initialize Terraform
Programs used: Gitbash(admin) and  Vscode
Do not use: Powershell

In Gitbash, verfiy that you have AWSCLI connected to the terminal by entering "aws configure"
You should see you access keys, region, and json assigned to you AWS console account



Step 1: Create a folder in your computers directory using Gitbash in the correct directory by using Mkdir "name folder"
Step 2: Create a the initial terraform file by using Touch 0-auth.tf in gitbash terminal
Step 3: Open VScode using gitbash by using the call "code ." This will open your VScode program, you should see the file 0-auth.tf on the right side.
Step 4: Create Gitignore file by using Curl-0 to download file into your terraform
Step 5: Go to www.Github.com/ aaron-dm-mcdonald to copy the URL to import the gitignore file into your VsCODE
Enter Curl-0 https://github.com/aaron-dm-mcdonald/Class7-notes/blob/main/101425/.gitignore
In Gitbash terminal, Enter "Terraform init" This will initialize terraform to connect to your AWS console
When you see a all green response from your Gitbash terminal, you have successfully iniitiated the Terraform
