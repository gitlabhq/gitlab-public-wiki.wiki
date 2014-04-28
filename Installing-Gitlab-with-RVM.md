# Method 1 : Using wrappers

For anyone having trouble using gitlab with an RVM installation of Ruby, it is easy to do using wrappers:

Create a wrapper for the bundle command and RVM ruby you want:

```bash
wil@wilhall:/home/git/gitlab$ which ruby
/usr/local/rvm/rubies/ruby-1.9.3-p448/bin/ruby
wil@wilhall:/home/git/gitlab$ rvm wrapper ruby-1.9.3-p448 ext_1.9.3 bundle
Saving wrappers to '/usr/local/rvm/bin'.
wil@wilhall:/home/git/gitlab$ ls /usr/local/rvm/bin/ext_1.9.3_bundle
/usr/local/rvm/bin/ext_1.9.3_bundle
```

Once you have created the wrapper, simply replace the ```bundle``` command anywhere you see it in the gitlab installation guide with your wrapper ```/usr/local/rvm/bin/ext_1.9.3_bundle```.

Make sure to also replace the ```bundle``` command inside the provided init.d script. I usually do this by creating a variable for the bundle path:
```bash
BUNDLE=/usr/local/rvm/bin/ext_1.9.3_bundle
```
And using it throughout the script. (Example: https://gist.github.com/WilHall/6276436)

If you perform setup and launch (via init.d) of gitlab using a bundle, you can target any specific RVM install and not have to worry about changing the active version via ``rvm use``` - GitLab will always run under the same version of ruby.

# Method 2 : using .rvmrc and rvm hook
NOTICE : This method is not fully tested (Only on [CentOS](https://gitlab.com/gitlab-org/gitlab-recipes/tree/master/install/centos) 6.4 ), wish offer more test by you.

For "git" user login and using "bundle" command

```sh
[root@localhost ~]# sudo -u git -H vi /home/git/gitlab/.rvmrc
rvm use 2.1.1 2>&1 >/dev/null
```

For [gitlab](https://gitlab.com/gitlab-org/gitlab-recipes/raw/master/init/sysvinit/centos/gitlab-unicorn) init.d script

```sh
[root@localhost ~]# vi /etc/init.d/gitlab
# Add `cd \"$APP_PATH\";` 
# Evaluate the real path for the user (should already have RVM)
PATH_PATCH="PATH=$(su $USER -s /bin/bash -l -c "cd \"$APP_PATH\"; echo \"\$PATH\"") && export PATH && "
```

