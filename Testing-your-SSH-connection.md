After you've set up your SSH key and added it to your GitHub account, you can test your connection.

Before testing your SSH connection, you should have:

* 
*

When you test your connection, you'll need to authenticate this action using your password, which is the SSH key passphrase you created earlier. For more information on working with SSH key passphrases, see "[[Working with SSH key passphrases]]".

9. Open a shell
9. Enter the following y substituting the address of your Login-Node:

```shell
$ ssh -T my_short_name@login.node.server
# Attempts to ssh to Login Node Server
```