Since there are multiple use cases for Duplicacy on multiple operating systems, some users have also created various automation scripts and other utilities such as ignore file templates (`filters` file). Here is a list of them:

<!--- Possible enhancement: to have a better organisation, if there are multiple repositories from the same user, we could group the links here by user first. Need other opinions on this. --->

* [Automation on Windows](https://github.com/TheBestPessimist/duplicacy-utils) contributed by [@TheBestPessimist](https://github.com/TheBestPessimist).
    * Uses Powershell and Task Scheduler to run Duplicacy on a schedule.

* [`filters` file template](https://github.com/TheBestPessimist/duplicacy-utils) contributed by [@TheBestPessimist](https://github.com/TheBestPessimist).
    * One ignore file both for Windows and MacOS.

* [duplicacy-util](https://github.com/jeffaco/duplicacy-util) contributed by [@jeffaco](https://github.com/jeffaco).
    * Cross platform utility to run `duplicacy`. Tested on Windows, Mac OS/X, and Linux. Should run on any platform supported by `duplicacy` itself, as both were written in Go. Self-contained image (does not need any packages to be installed).

* [duplicacy-autobackup](https://github.com/christophetd/duplicacy-autobackup) contributed by [@christophetd](https://github.com/christophetd)
    * Painless automated backups to multiple storage providers with Docker and duplicacy. 

* [duplicacy-script](https://github.com/mattjm/duplicacy-script) contributed by [@mattjm](https://github.com/mattjm)
    * Getting Started guide for Windows with brief explanations of command line options, basic Powershell script for local and remote backups, and a filter file specifically targeted for Windows user profiles.  