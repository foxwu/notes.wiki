# Installation
1. `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`
2. `brew cask install osxfuse`
3. `brew install sshfs`

# Command
* `sshfs foxer@begundone.corp.sg3.yahoo.com:/home/y/share/htdocs/DRT-git ~/Developer/Mount`
* `umount ~/Developer/Mount`
* troubleshootings
 * sshfs mount point is itself on a osxfuse volume
  * Solution 1
   * `$ diskutil unmount [full-path]`
  * Solution 2
   * `ps -ef | grep -w sshfs`
   * `kill -9 [pid]`
   * `umount -f [full-path]`