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

When you're done a problem, or reached a stopping point you should commit your changes, and push them to Github.

To make a commit, you have to tell git what files you want to include.  You can see what files are available using `git status`

```
$ pwd
/home/ec2-user/environment/practice-python/hw/week2

$ ls
ch2num1.py

$ git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)

        ../
```

Git is telling us that our directory is not in the repository.  We can tell git that we'd like to include it in the commit by running `git add`

```
$ git add ..
```

Now we can run `git status` to see that the directory and its contents are **staged**, to be included in the next commit.

```
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   ch2num1.py
```

After we've staged all files to include in the commit, we create the commit by running `git commit`

```
$ git commit -m "Implement chapter 2, problem 1"
```
