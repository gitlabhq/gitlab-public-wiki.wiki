# Purpose
This guide should help locate and resolve issues you might have with Gitlab.
If you don't know where to start you should begin with the *General* section below.

## Help Refining this Guide
Any help is welcome.

1. You have encountered a problem that is not mentioned here?
2. Create a new [issue](https://github.com/gitlabhq/gitlab-public-wiki/issues) and get it resolved.
3. Add a problem description and the solution to this Wiki.


# Sections

## General
Gitlab tries to be helpful in setting it up properly and locating potential sources of problems.
The easiest way is by running the `gitlab:app:status` Rake task:
```
sudo -u gitlab bundle exec rake gitlab:app:status RAILS_ENV=production
```

The output should be similar to this:
```
Starting diagnostic
config/database.yml............exists
config/gitlab.yml............exists
/home/git/repositories/............exists
/home/git/repositories/ is writable?............YES
remote: Counting objects: 603, done.
remote: Compressing objects: 100% (466/466), done.
remote: Total 603 (delta 174), reused 0 (delta 0)
Receiving objects: 100% (603/603), 53.29 KiB, done.
Resolving deltas: 100% (174/174), done.
Can clone gitolite-admin?............YES
UMASK for .gitolite.rc is 0007? ............YES
```
If you have all _YES_ you should have eliminated some of the most obvious error sources.
If not you should go to the appropriate section below and follow the steps to fix the issue.

For the time being please consult the [installation guide](https://github.com/gitlabhq/gitlabhq/blob/master/doc/installation.md).

## Resque

**Error:** `Forbidden` when accessing Resque admin page <br/>
**Problem:** incorrect proxy settings in Nginx <br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/1158#issuecomment-7390383

## Gitlab

**Error:** `Missing setting 'web' in /home/gitlabhq/gitlabhq/config/gitlab.yml (Settingslogic::MissingSetting)` <br/>
**Problem:** configuration file needs update <br/>
**Solution:** see https://github.com/gitlabhq/gitlabhq/blob/master/config/gitlab.yml.example for an up-to-date config file

---

**Error:** `ActionView::Template::Error (could not find any magic files!)` <br/>
**Problem:** CharlockHolmes was not installed correctly <br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/679#issuecomment-5282141
