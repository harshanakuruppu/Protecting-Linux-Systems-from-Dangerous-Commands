Alias the Command

Add the following alias to either /etc/bash.bashrc or /etc/profile:

alias rm='rm --interactive=always'

Then apply the changes:

source /etc/bash.bashrc

This configuration ensures that when a command such as rm -rf / is executed, an additional confirmation prompt is displayed instead of deleting files immediately. While it won't completely prevent execution, it adds an extra layer of protection against accidental mistakes.

2. Implement a Shell Function

You can create a global shell function to detect and block dangerous commands such as rm -rf / or chmod 000 -R /.

Add the following functions to /etc/bash.bashrc:

Block rm -rf /
rm() {
    if [[ "$@" =~ (^| )-rf(/| ) ]] && [[ "$@" =~ / ]]; then
        echo "Error: Attempt to use 'rm -rf /' is blocked!"
        return 1
    else
        command rm "$@"
    fi
}
Block chmod 000 -R /
chmod() {
    # Check for 'chmod 000 -R /'
    if [[ "$@" =~ "-R" ]] && [[ "$@" =~ "/$" ]] && [[ "$@" =~ "000" ]]; then
        echo "Error: Attempt to recursively change permissions to 000 on the root directory is blocked!"
        return 1
    fi

    # Call the real chmod for all other commands
    command chmod "$@"
}

Apply the changes:

source /etc/bash.bashrc

With these functions in place, the shell will intercept and block these potentially destructive commands before they are executed.

3. Use a Mandatory Access Control Tool (AppArmor)

If AppArmor is not already installed, install it first:

Debian-based systems:

apt install apparmor-utils

RHEL-based systems:

yum install apparmor apparmor-utils

Create an AppArmor profile and add the following rule:

vim /etc/apparmor.d/usr.bin.rm
# Block 'rm -rf /'
/usr/bin/rm {
    deny / r,
}

Then activate the profile:

apparmor_parser -r /etc/apparmor.d/usr.bin.rm

AppArmor provides an additional security layer by restricting what applications are allowed to do, regardless of user actions.

4. Use a Wrapper Script

Another approach is to create custom wrapper scripts that intercept dangerous commands before they reach the original binaries.

Step 1: Rename the Original Binaries
mv /usr/bin/chmod /usr/bin/chmod_orig
mv /usr/bin/rm /usr/bin/rm_orig
Step 2: Create a Wrapper for chmod
vi /usr/bin/chmod
#!/bin/bash

# Block 'chmod 000 -R /'
if [[ "$@" =~ "-R" ]] && [[ "$@" =~ "/$" ]] && [[ "$@" =~ "000" ]]; then
    echo "Error: Attempt to recursively change permissions to 000 on root is blocked!"
    exit 1
fi

# Allow all other chmod operations
/usr/bin/chmod_orig "$@"
Step 3: Create a Wrapper for rm
vi /usr/bin/rm
#!/bin/bash

# Block 'rm -rf /'
if [[ "$@" =~ (^| )-rf(/| ) ]] && [[ "$@" =~ / ]]; then
    echo "Error: Attempt to use 'rm -rf /' is blocked!"
    exit 1
fi

# Allow all other rm operations
/usr/bin/rm_orig "$@"
Step 4: Make the Scripts Executable
chmod +x /usr/bin/chmod
chmod +x /usr/bin/rm

This method provides strong protection by ensuring that dangerous commands are checked before the original binaries are executed.
