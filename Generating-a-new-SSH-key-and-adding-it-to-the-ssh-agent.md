After you've checked for existing SSH keys, you can generate a new SSH key to use for authentication, then add it to the ssh-agent.

9. Open a shell.
9. Paste the text below, substituting in your short name in the email address.
 
```shell
$ ssh-keygen -t rsa -b 2048 -C "your_email_short@zhaw.ch"
# Creates a new ssh key, using the provided email as a label
Generating public/private rsa key pair.
```
9. When you're prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.

```shell
Enter a file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]
```
9. At the prompt, type a secure passphrase. For more information, see "[[Working with SSH key passphrases]]".

```shell
Enter passphrase (empty for no passphrase): [Type a passphrase]
Enter same passphrase again: [Type passphrase again]
```
If you are under Windows and use putty, read how to [[Generating a SSH key on Windows]].
## Adding your SSH key to the ssh-agent
Before adding a new SSH key to the ssh-agent, you should have [[checked for existing SSH keys|Checking for existing SSH keys]] and [[generated a new SSH key|Generating a new SSH key and adding it to the ssh agent]].