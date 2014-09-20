First and foremost is the `#gitlab` channel on freenode motto.

> Have a question? Don't ask to ask! Just ask, and wait to see if anyone answers.

That being said please review [How To Ask Questions The Smart Way](http://www.catb.org/~esr/faqs/smart-questions.html) by Eric S. Raymond.  Our IRC community is open, friendly, and helpful.  This community is not operated by GitLab staff but by users of GitLab just like you.  Some guidelines follow.

* We treat each other with respect as peers and ask you to do the same.
* Some members hang out in this channel 24x7 which means there can be significant delays (usually no more than 24 hours) before you see an answer to your question.  If that is the case please be patient and come back to your chat client later.
* When sharing logs or version information about your installation be sure to use an online paste service and providing a link so other channel users can review your information.  It is recommended that you edit your pastes to remove personal information.
* If you have a [registered nickname with freenode](http://freenode.net/faq.shtml#nicksetup) then we can use [`MemoServ`](http://freenode.net/faq.shtml#memoserv) to contact you if you log out before your issue can be addressed.  Be aware that this will not always be the case.  Hanging out in the channel will be your most reliable form of getting help.

# Frequently Asked Questions

## Have issues with the GitLab channel?

Contact one of the community managers who hang out in the channel: newton, dblessing, [sag47](https://github.com/samrocketman).

## My GitLab installation isn't working!

If you're having trouble visualizing the overall architecture of GitLab then see the [GitLab Architectural Overview doc](https://github.com/gitlabhq/gitlabhq/blob/master/doc/development/architecture.md).

gitlabhq provides rake tasks with which you can provide users in the IRC channel with version information and run a quick check on your configuration to ensure it is configured properly within the application.  See [maintenance rake tasks](https://github.com/gitlabhq/gitlabhq/blob/master/doc/raketasks/maintenance.md).  In a nutshell we ask that you do the following.

```text
sudo -i -u git
cd gitlab
bundle exec rake gitlab:env:info RAILS_ENV=production
bundle exec rake gitlab:check RAILS_ENV=production
```

Make sure that all tasks in the check pass.  If you have trouble then paste the output of `gitlab:env:info` and `gitlab:check` to a paste site and link us in the channel so we may look it over.  It is recommended to remove any sensitive information from these tasks or logs that you post should you feel the need.  While security through obscurity is not a method to rely on you don't want to give out LDAP users or the name of your server.  Such things should be edited before posting unless you otherwise are not concerned.

### Check your permissions in addition to the gitlab check

If you're still getting `repository is empty` for lots of repositories in `gitlab:check` when you know they exist (and imported) then it is likely a permissions issue.  The following command will find any files or directories not owned by the `git` user.  If the result of the following command is no output then it ran successfully.

    find /home/git \( ! -uid $(id -u git) -a ! -gid $(id -g git) \)

If files are found by the above command then some of your files have incorrect permissions.  To correct the issue run the following command.

    find /home/git \( ! -uid $(id -u git) -a ! -gid $(id -g git) \) -exec chown git\: {} \;

## What are common locations for GitLab logs?

### General useful system logs

ssh

* `/var/log/auth.log` auth log (on Ubuntu).
* `/var/log/secure` auth log (on RHEL/CentOS).

### Log locations when GitLab installed via package

If you're using omnibus-gitlab (as in you installed GitLab via package rather than from source) then your logs are as follows:

* `/var/log/gitlab/gitlab-shell/gitlab-shell.log`
* `/var/log/gitlab/gitlab-rails/satellites.log`
* `/var/log/gitlab/gitlab-rails/application.log`
* `/var/log/gitlab/gitlab-rails/production.log`
* `/var/log/gitlab/unicorn/unicorn_stdout.log`
* `/var/log/gitlab/unicorn/unicorn_stderr.log`
* `/var/log/gitlab/nginx/error.log`
* `/var/log/gitlab/nginx/gitlab_error.log`
* `/var/log/gitlab/nginx/gitlab_access.log`

### Log locations when GitLab installed via source

Note: `~git/` is shorthand for `/home/git`.  If you have used a binary package, your logs will be in `/var/log/gitlab` for gitlabhq and gitlab-shell logs.

gitlabhq (includes unicorn and sidekiq logs)

* `~git/gitlab/log/` contains `application.log`, `production.log`, `sidekiq.log`, `unicorn.stdout.log`, `githost.log`, `satellites.log`, and `unicorn.stderr.log` normally.

gitlab-shell

* `~git/gitlab-shell/gitlab-shell.log`

nginx

* `/var/log/nginx/` contains error and access logs.

Apache httpd

* [Explanation of apache logs](http://httpd.apache.org/docs/2.2/logs.html).
* `/var/log/apache2/` contains error and output logs (on Ubuntu).
* `/var/log/httpd/` contains error and output logs (on RHEL/CentOS).

redis

* `/var/log/redis/redis.log` there are also logrotated logs there.

## clone over ssh asks for git password or permission denied

There's likely an issue with the permissions on `~git/.ssh/authorized_keys`.  See [OpenSSH F.A.Q. 3.14](http://www.openssh.org/faq.html#3.14).  In a nutshell assuming you set up GitLab with default settings you should set/have the following permissions.

```text
chmod go-w /home/git /home/git/.ssh
chmod 600 /home/git/.ssh/authorized_keys
chown git\: $HOME/.ssh/authorized_keys
```

You can test your GitLab ssh connection with the following commands and output.

```text
$ ssh git@gitlab.example.com
PTY allocation request failed on channel 0
Welcome to GitLab, Sample User!
Connection to gitlab.example.com closed.
```

If you get a `Welcome to GitLab, Anonymous!` message then it is likely because you manually modified `authorized_keys` for the `git` user.  You should only add SSH keys through the GitLab web interface.  In Ubuntu users have experienced the `Welcome to GitLab, Anonymous!` by having multiple versions of ruby installed.  To check for multiple versions of ruby run the following one liner.

    echo "$PATH" | tr ':' '\n' | sort -u | while read x;do [ -f "$x/ruby" ] && ( echo -n "$x/ruby - ";$x/ruby --version );done

It is recommended to attempt to remove versions other than what is intended.

There are times when `Welcome to GitLab, Anonymous!` is not an error.  When deploy keys are used ssh to gitlab will respond with `Welcome to GitLab, Anonymous!`.  This is actually intended because it's a readonly anonymous deploy key.

Since you're on the topic of hacking SSH it is recommended to implement sag47's solution for [denying passwords over SSH](https://gist.github.com/sag47/7255904) and giving users a friendly message as to what they did wrong.

There is also an issue with [keys being out of sync](https://github.com/gitlabhq/gitlabhq/issues/3120) for unknown reasons.  One can check `authorized_keys` against MySQL.

    select id,user_id,title from gitlab.keys;

There is a rake task to fix that.

    bundle exec rake gitlab:shell:setup RAILS_ENV=production

## SSH connection closes immediately with no message

If you have a shell set other than bash then gitlab-shell will not work either.  Check `/etc/passwd` and see what shell the git user is using.  If not bash then run the following command.

    usermod -s /bin/bash git

# Can I run multiple instances of GitLab on the same server?

Yes, some steps are required to do so.

* Each instance must be in a different user.  This way each instance can manage `authorized_keys`.
* Must have separate databases.  MySQL/Postgres database must be different for each server.
* Must have separate queues.  Connect to redis on each server in different keyspaces using connection strings like, `redis://localhost:6379/0` and `redis://localhost:6379/1`.  In this is lightly documented in redis [SELECT](http://redis.io/commands/SELECT) and [redis.conf](https://raw.github.com/antirez/redis/2.6/redis.conf) (search for databases).
* The `repositories` locations `gitlab-satellites` must be different between the two instances.
* Other than that Apache and nginx both support multiple virtual hosts and server name indication for SSL.

See [GitLab Architecture Overview](https://github.com/gitlabhq/gitlabhq/blob/master/doc/development/architecture.md) for a more thorough description of GitLab and the processes it uses.

## Running GitLab with SELinux enabled

The original SELinux web stuff can be viewed in [gitlab-recipes apache help doc](https://github.com/gitlabhq/gitlab-recipes/tree/master/web-server/apache#selinux-modifications).  Please note some of these SELinux commands are redundant in that there's already a context for them if you are using the default `/home/git` scheme.  However, these commands will not hurt it and if you have your git `$HOME` set to be some place other than the default then you must run all of these commands.  These settings are required whether using Apache or nginx.

```
setsebool -P httpd_can_network_connect on
setsebool -P httpd_can_network_relay on
setsebool -P httpd_enable_homedirs on
setsebool -P httpd_read_user_content on
semanage fcontext -a -t user_home_dir_t '/home/git(/.*)?'
semanage fcontext -a -t ssh_home_t '/home/git/.ssh(/.*)?'
semanage fcontext -a -t httpd_sys_content_t '/home/git/gitlab/public(/.*)?'
semanage fcontext -a -t httpd_sys_content_t '/home/git/repositories(/.*)?'
restorecon -R /home/git
```

**Note:** semanage is part of the `policycoreutils-python` package.

Additionally, every time a user adds or removes an SSH key the `gitlab-shell` program will modify `~git/.ssh/authorized_keys`.  Since a program is modifying it the context will change.  You must add `~git/.ssh/authorized_keys` to the `restorecond` daeomon so that the context is restored any time it is modified.  Modify `/etc/selinux/restorecond.conf` and append the following line to it.

    /home/git/.ssh/authorized_keys

`restorecond` is part of the `policycoreutils` package.  Be sure that the service is enabled and started.

```
#if it is not running
/etc/init.d/restorecond status
/etc/init.d/restorecond start
#be sure it autostarts with system startup
chkconfig | grep restorecond
chkconfig restorecond on
```