# Create a GitHub account
Go to https://github.com to create an account with your real name.

# Log into cisone server

## On Windows

* install or open putty
* type `10.0.97.20` as host name
* enter your username and password when prompted

## On Mac

* open the "Terminal" app
* type `ssh your_username@10.0.97.20` in the terminal window and enter your password when prompted

# Connect cisone to github
* Log into `10.0.97.20`
* Create a public/private key pair: paste the text below, substituting in your GitHub email address. Accept defaults by hitting the enter key. Don't use a passphrase.
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

* Use the following command to print your public key:
`cat ~/.ssh/id_rsa.pub `
    * Copy everything between "ssh-rsa" and your email address inclusive (control+C).
    * Log into your github account.
    * Click on your user icon (upper right corner) and select "Settings".
    * Select "SSH Keys and GPG Keys" on the left and paste your public key into a "New SSH key" box (control+V) 

demo video: https://youtu.be/GYBqB8X1xqs


# Customize your git
* Run `nano ~/.gitconfig` to open your ".gitconfig" file. 
* Replace "Your Name" with your name and "myemail@sbuniv.edu" with your school email.
```
[user]
  name = Your Name
  email = myemail@sbuniv.edu
[color]
  diff = auto
  status = auto
  branch = auto
  interactive = auto
  ui = true
  pager = true
[color "status"]
  added = green
  changed = red bold
  untracked = magenta bold
[color "branch"]
  remote = yellow
[alias]
  a = add
  s = status
  c = commit
[core]
  editor = nano
```
