## Installation
1. Add repositories with gitlab packages
 * For **squeeze** create */etc/apt/sources.list.d/gitlab.list* with the following content:
   ```
   deb http://debian.fastlaneventures.ru/gitlab squeeze/
   deb-src http://debian.fastlaneventures.ru/gitlab squeeze/
   ```
   ***broken for squeeze***
   gitlab : gitlab-bundle (= 3.0.1-1) but it is not installable
   **looks like a dependency issue where gitlab-bundle needs to be updated**
 * For **wheezy** create */etc/apt/sources.list.d/gitlab.list* with the following content:
   ```
   deb http://debian.fastlaneventures.ru/gitlab wheezy/  
   deb-src http://debian.fastlaneventures.ru/gitlab wheezy/
   ```
   ***broken for wheezy***  
   gitlab-bundle : Depends: bundler (= 1.1.4-5) but 1.1.4-6 is to be installed
   **looks like dependency for gitlab-bundle needs to be updated**
1. Install packages
 * repositories **is not signed** and apt-get wil warn you about installing packages from an untrusted source.
 ```
 sudo apt-get update
 sudo apt-get install gitlab
 ```

## Differences from official installation
1. Application root is /usr/share/gitlab.
1. Repositories installed into /var/lib/git/repositories
1. SQLite3 database placed under /var/lib/gitlab/
1. Config files in /etc/gitlab
1. Logs in /var/log/gitlab
1. Temporary files in /var/cache/gitlab
1. Use some ruby libraries from system packages, not from gems in bundle.
 * currently only sqlite3, mysql and charlock_holmes, but there are plans to add other libraries.
1. no mysql2 support. use mysql library intead.
1. Use system gitolite


## Some useful information
1. If your ssh server listens on a non-standard port, create /var/lib/gitlab/.ssh/config with content "Port=<port>"
1. If the package installation breaks, you can continue with "dpkg --configure -a"
1. Package purging removes the database, but no Git repositories
1. If you install package on systems with previously installed Gitlab by instruction, you should delete users git and gitlab.
1. For migrating from manual installation (not tested)
 * copy database from /home/gitlab/gitlab/db/production.sqlite3 to /var/lib/gitlab/production.sqlite3
 * copy repositories from /home/git/repositories to /var/lib/git/repositories 
 * change config files in /etc/gitlab