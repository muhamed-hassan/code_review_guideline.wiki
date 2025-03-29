![adoptable_dark_horseman___open__by_lunaflows7_dj0iq6u-fullview](https://github.com/user-attachments/assets/f5832eb6-dfbc-4f1b-8d50-e7df53e40e77)

# [Download git](https://git-scm.com/downloads) and install it on your machine:

![image](https://github.com/user-attachments/assets/ba65f2eb-5fb3-4378-9da2-cfaedc2c326a)

![image X](https://github.com/user-attachments/assets/be4f7d8a-689e-49e5-8017-fd60a3aa714c)

# Set [global username/email configuration](https://git-scm.com/docs/git-config) to identify yourself (dev.machine) from git-server POV:

* Set your **username** using `git config --global user.name "FIRST_NAME LAST_NAME"`
  - Verify **username** using `git config --global user.name`
* Set your **email address** using `git config --global user.email "MY_NAME@example.com"`
  - Verify **email address** using `git config --global user.email`

# Setup ssh keys in both local-development-machine and git-server as Github:

### Generating a new SSH key and adding it to the ssh-agent

Open the command prompt pointing to your windows-user-account-name.

```
ssh-keygen -t ed25519 -C "your_email@example.com"

# a new ssh-key will be generated, for instance it'll be named id_ed25519
```

### Adding your SSH key to the ssh-agent

```
ssh-add "C:\Users\YOUR_WINDOWS_USER_ACCOUNT_NAME\.ssh\id_ed25519"

# id_ed25519 => the name of the generated ssh-key
```

### Copy the SSH's public-key to your clipboard. 

It's be opened in a notepad file after navigating to the `.ssh` folder.

```
cd "C:\Users\YOUR_WINDOWS_USER_ACCOUNT_NAME\.ssh"

notepad id_rsa.pub
```

### Add the contents of the SSH's public-key into your Github account:

1. In the upper-right corner of any page on GitHub, click your profile photo, then click **`Settings`**.

2. In the "Access" section of the sidebar, click **`SSH and GPG keys`**.

3. Click **`New SSH key`**.

4. In the "Title" field, add a descriptive label for the new key. For example, if you're using a personal laptop, you might call this key "Personal laptop".

5. Select the type of key: **`Authentication Key`**.

6. In the "Key" field, paste your public key.

7. Click **`Add SSH key`**.

8. If prompted, confirm access to your account on GitHub.

![image](https://github.com/user-attachments/assets/3d862c70-df21-41d7-b7f6-ee6248de5791)

***
***

# Flow of thinking during work:

* Create new folder (directory) inside any partition other than `C`, and call it `Workspace`.

* [Cloning an existing git repository](https://git-scm.com/docs/git-clone) happens once using `git clone <repository-url>` inside your local `Workspace` folder. ![1](https://github.com/muhamed-hassan/code_review_guideline/assets/17825804/4feafd98-fa88-4b3a-9090-931fba2ba19e) ![2](https://github.com/muhamed-hassan/code_review_guideline/assets/17825804/339b6df3-9235-4c7a-8989-f00b9fe35719)

* Before start working on a git repository locally after cloning it on the first time, you have to [bring the latest updates](https://git-scm.com/docs/git-pull) to this repository that have been made so far via other co-workers using `git pull` that is executed inside the folder of this repository. ![3](https://github.com/muhamed-hassan/code_review_guideline/assets/17825804/c513bd4f-deba-4ed5-99d1-12817fe40336)

* Then you have to [create a new feature-branch, and switching to it](https://git-scm.com/docs/git-checkout) using `git checkout -b feature-branch_ticket-number`. ![4](https://github.com/muhamed-hassan/code_review_guideline/assets/17825804/27a868d5-3a3e-4f46-90c3-e34761b4e46e)

* On completing the work on this ticket, you have to do the below procedures:
  - [Add](https://git-scm.com/docs/git-add) the completed work to the staging area using `git add .`
  - [Prepare the completed work to be moved to the remote-git-server](https://git-scm.com/docs/git-commit) by adding a descriptive message using `git commit -m "message goes here"`.
  - [Move the latest changes you have made locally so far to the remote-git-server](https://git-scm.com/docs/git-push) using `git push -u origin feature-branch_ticket-number`.
  - ![5](https://github.com/muhamed-hassan/code_review_guideline/assets/17825804/f1bdff5e-740f-4730-818e-4be458e8c2e3) 
  
* Then you have to open a [PR](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) following this [guideline](https://github.com/muhamed-hassan/code_review_guideline/wiki/Guideline-%F0%9F%91%8C) and wait till it be approved ✅, then you can start working on a new ticket. ![6](https://github.com/muhamed-hassan/code_review_guideline/assets/17825804/f53e9f05-51de-4efc-9d0b-891f7357f5bc) ![7](https://github.com/muhamed-hassan/code_review_guideline/assets/17825804/e9278192-1220-4364-8848-4b616a24e4cf) ![8](https://github.com/muhamed-hassan/code_review_guideline/assets/17825804/9c96e2b4-4842-419a-a2d6-439f1ba5ce4e)

***
***

# If a malfunctioning is detected during testing the ticket from QA staff, then you have to follow this [guideline](https://github.com/muhamed-hassan/safe_planet/wiki/Testing-notes-(QA-Tester)).

![Finding And Fixing Bugs (1)-1](https://github.com/user-attachments/assets/361f0110-a9a8-43ac-88cd-f9c27d4b1ca3)
