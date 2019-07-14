## Megatools
Megatools is mostly needed for automatically downloading model and images files from the cloud. Because we use different CPU architectures (x86, ARMv6, ARMv7 etc) and availability of package in different distribution repos if varying, the most convenient and reliable way to install megatools is to build them from the sources. To do it you first need to install build-essentials and dependencies:
``` console
[robocik@komputer ~]$ sudo apt-get -y install build-essential libglib2.0-dev \
                      libssl-dev libcurl4-openssl-dev asciidoc
``` 
Then clone megatools repo into any folder and build it:
``` bash
git clone git://megous.com/megatools
cd megatools
make -C docs
./autogen.sh
make
sudo make install
``` 
If you are building on fast, multi-core machine, like xavier or desktop PC you can use make -j4 or even make -j8 instead of make to speed up building.

To check if everything went ok, try executing megatools command
``` console
[robocik@komputer ~]$ megatools
``` 
And see output like this
```
Usage:
  megatools dl [--no-progress] [--path <path>] <links>...
  megatools dl --path - <filelink>
  megatools df [--free|--total|--used] [--mb|--gb|-h]
  megatools ls [-e] [-h] [--header] [-l] [-R] [-n] [<remotepaths>...]
  megatools test [-f|-d] <remotepaths>...
  megatools export <remotepaths>...
  megatools get [--no-progress] [--path <path>] <remotepaths>...
  megatools get --path - <remotefile>
  megatools put [--no-progress] [--path <remotepath>] <paths>...
  megatools copy [-n] [--no-progress] --local <path> --remote <remotepath>
  megatools copy [-n] [--no-progress] --download --local <path> --remote <remotepath>
  megatools mkdir <remotepaths>...
  megatools mkdir /Contacts/<contactemail>
  megatools rm <remotepaths>...
  megatools rm /Contacts/<contactemail>
  megatools reg [--scripted] --register --email <email> --name <realname> --password <password>
  megatools reg [--scripted] --verify <state> <link>
  megatools sync [-n] [--force] [--no-progress] [--delete] [--delete-only | --always] [--ignore-errors] --local <path> --remote <remotepath>
  megatools sync [-n] [--force] [--no-progress] [--delete] [--delete-only | --always] [--ignore-errors] --download --local <path> --remote <remotepath>

Run: megatools <command> --help for detailed options for each command.

megatools 1.11.0-git - command line tools for Mega.nz
Written by Ondrej Jirman <megous@megous.com>, 2013-2018
Go to http://megatools.megous.com for more information
```


## Troubleshooting
**1. Problem with installing asciidocs or running make -C docs.**

There might be some problems with wrong tex installation on Xavier (or other systems). Try solution posted in
https://askubuntu.com/questions/882381/error-installing-tex-common-on-16-04-lts