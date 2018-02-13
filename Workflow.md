# Open the Cloud IDE #

Open up the [AWS Cloud9 IDE](https://us-west-2.console.aws.amazon.com/cloud9/ide/7a2a0a4f61d04d0488d26e5702ca18dd)

You may be taken to a login screen:

```
Sign in
Email address of your AWS account
To sign in as an IAM user, enter your account ID or account alias instead.
[    ]
[Next]
```

Enter our account alias, **jlym** and click **Next**.
  
This should take you to another login form that looks something like:

```
Account ID or alias
[jlym]

IAM user name
[    ]

Password
[    ]

[Sign in]
```

Log in using your IAM user name, **jaclyn**, and your password.

You should then be redirected into the IDE.  If not, you can navigate to the IDE from the Console by searching for Cloud9, and selecting **Open IDE** on the Jackie Python environment.

# Update your Working Copy

Our machine has a local copy, or **working copy** of this GitHub repository at `/home/ec2-user/environment/practice-python`.  You'll want to start work by pulling in any upstream changes - commits that are in the repository in Github, but not in our working copy.

To do this, we change to our working copy's directory, and run `git pull`:
```
$ pwd # Print the path of the current directory
/home/ec2-user/environment

$ cd practice-python

$ git pull
Already up-to-date.
```

# Start the assignment

Create a directory for the week's work.

```
$ cd hw
$ mkdir week2
$ cd week2
```

Create files using the editor and write the code.  Test the code by running `python3 <file>`.

```
$ python3 ch2num1.py 
hello world
```

# Committing Changes

When you're done a problem, or reached a stopping point you should commit your changes, and push them to Github.  The process consists of the following steps:

1. Tell git the files that you want to include within the commit.  This is called **staging**.
2. Create a local commit.
3. Push your commit to Github.

## Listing Changes

You can run `git status` to get a summary of the uncommitted changes in your working copy.

```
$ git status

On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   hw/week2/ch2num1.py

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        problems.md
        tests/
```

`git status` groups files in three sections:

1. Changes that have been staged, and will be included in the next commit.  This can include new files that are to be added, modified files and files that are to be deleted.  In this case, `hw/week2/ch2num1.py` is a new file that has been staged.
2. Files that exist in the repository, but have been modified.  In this case, `README.md` has been modified, but is not staged.
3. Files that have been created in the working directory, but are not part of the repository.  In this case, `problems.md` is a new file that doesn't exist in the repository, and has not been staged.

## Staging Changes

Use `git add` to stage changes.

E.g. 
```sh
$ git add README.md
```

## Create the commit 
After we've staged all files to include in the commit, we create the commit by running `git commit`

```
$ git commit -m "Implement chapter 2, problem 1"
```
