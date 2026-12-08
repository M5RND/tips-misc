# TLDR :: ASDF

## Plugins (~ LIST WHAT IS POSSIBLE):

* Docs: [https://asdf-vm.com/manage/plugins.html]
* Repo with plugins is here: [https://github.com/asdf-vm/asdf-plugins]

* List all plugins in short-name Repository:

  `asdf plugin list all`

## More commands (~ INSTALL WORKFLOW):

  ```
  asdf plugin add <name>
  asdf plugin add <name> <git_url>

  asdf list all <name>         # list version available
  asdf latest <name>           # show latest version

  asdf install <name> latest   # install something
  asdf list <name>             # show versions installed                                                                                                                                                      
  asdf set -u <name> <version-number>  # set default
  ```
