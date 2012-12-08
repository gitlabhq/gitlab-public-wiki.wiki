# Purpose
This guide should help locate and resolve issues you might have with Gitlab.
If you don't know where to start you should begin with the *General* section below.

## Help Refining this Guide
Any help is welcome.

1. You have encountered a problem that is not mentioned here?
2. Create a new [issue](https://github.com/gitlabhq/gitlab-public-wiki/issues) and get it resolved.
3. Add the problem description and the solution to this Wiki.


# Sections

## General
Gitlab tries to be helpful in setting it up properly and locating potential sources of problems.
The easiest way is by running the `gitlab:app:status` Rake task:
```
sudo -u gitlab bundle exec rake gitlab:app:status RAILS_ENV=production
```

The output should be similar to this:
```
Starting diagnostics
config/database.yml............exists
config/gitlab.yml............exists
/home/git/repositories/............exists
/home/git/repositories/ is writable?............YES
remote: Counting objects: 34, done.
remote: Compressing objects: 100% (25/25), done.
remote: Total 34 (delta 6), reused 0 (delta 0)
Receiving objects: 100% (34/34), done.
Resolving deltas: 100% (6/6), done.
Can clone gitolite-admin?............YES
UMASK for .gitolite.rc is 0007? ............YES
/home/git/.gitolite/hooks/common/post-receive exists? ............YES
Validating projects repositories:
Project 1.....post-receive file ok
Another Project.....post-receive file ok
Project 3.....post-receive file ok
```
If you have all _YES_ you should have eliminated some of the most obvious error sources.
If not you should go to the appropriate section below and follow the steps to fix the issue.

For the time being please consult the [installation guide](https://github.com/gitlabhq/gitlabhq/blob/master/doc/install/installation.md).

## SSH

**Error:** `git clone git@localhost:gitolite-admin.git /tmp/gitolite-admin` failing <br/>
**Problem:** running SSH on an non-standard port (i.e. not 22) <br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/1063#issuecomment-6854410

## Gitolite

**Error:** `/home/git/.gitolite/hooks/common/post-receive exists? ............NO` <br />
**Problem:** `/home/git/.gitolite` has wrong permissions <br />
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/1766#issuecomment-9760429

---

**Error:** `remote: FATAL: git config 'core.sharedRepository' not allowed` when pushing <br/>
**Error:** `error: insufficient permission for adding an object to repository database ./objects` after pushing over HTTP <br/>
**Error:** adding/removing projects and SSH keys fail <br/>
**Problem:** Gitolite is not configured properly, so file permissions are not set correctly.<br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/pull/1719

## PostgreSQL

**Error:** `ERROR:  operator does not exist: character varying = integer at character 59` <br/>
**Error:** `ActionView::Template::Error (PG::Error: ERROR:  operator does not exist: character varying = integer ...` <br/>
**Problem:** comparting integer values (in queries) to a text column (`notes.noteable_id`)<br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/1957#issuecomment-10213437 <br/>
**Note:** this is a hack/temporary solution (see https://github.com/gitlabhq/gitlabhq/issues/1957#issuecomment-10372071)

## Resque

**Error:** Notification emails are not sent <br/>
**Error:** Project Activity page is always blank (as seen in [#918](https://github.com/gitlabhq/gitlabhq/issues/918)) <br/>
**Error:** System Hooks not firing (as seen in [#1205](https://github.com/gitlabhq/gitlabhq/issues/1205)) <br/>
**Error:** `no such file to load -- rb-inotify` when running rake (as seen in [#1752](https://github.com/gitlabhq/gitlabhq/issues/1752)) <br/>
**Problem:** Resque is not running or the PID file has wrong file permissions/ownership <br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/1068#issuecomment-6904135

## GitLab

**Error:** `Missing setting 'web' in /home/gitlabhq/gitlabhq/config/gitlab.yml (Settingslogic::MissingSetting)` <br/>
**Problem:** your configuration file needs to be updated <br/>
**Solution:** see [config/gitlab.yml.example](https://github.com/gitlabhq/gitlabhq/blob/master/config/gitlab.yml.example) for how an up-to-date config file looks

---

**Error:** `RuntimeError: Satellite doesn't exist` <br/>
**Problem:** satellite repos don't exists <br/>
**Solution:** run `sudo -u gitlab -H bundle exec rake gitlab:app:enable_automerge RAILS_ENV=production`. Maybe you also need to remove the `tmp/repo_satellites` directory and rerun the rake task.

---

**Error:** Merge requests stuck at `Checking for ability to automatically merge` <br/>
**Problem:** automatic merges are not enabled <br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/1104#issuecomment-7056318

---

**Error:** `--broken encoding: unknown` in views <br />
**Error:** `ActionView::Template::Error (could not find any magic files!)` <br/>
**Problem:** CharlockHolmes was not installed correctly <br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/679#issuecomment-5282141 (please note that the required version for CharlockHolmes as of GitLab 3.1 is **0.6.9**)

---

**Error:** `.../gems/charlock_holmes-0.6.8/ext/charlock_holmes/charlock_holmes.so: undefined symbol: ucsdet_open_46` <br/>
**Problem:** your ICU library is outdated <br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/1587#issuecomment-8999065. Also see https://github.com/gitlabhq/gitlabhq/issues/679#issuecomment-5282141 for reinstalling CharlockHolmes.

---

**Error:** `ActionView::Template::Error (Failed to get header.)` when navigating to a directory with a README or a showing a file <br/>
**Error:** `ActionView::Template::Error (EPIPE)` in `app/models/tree.rb:5:in 'colorize'` <br/>
**Problem:** GitLab can't find Python <br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/2214#issuecomment-11137058 

---

**Error:** `Forbidden` when accessing Resque admin page <br/>
**Problem:** incorrect proxy settings in Nginx <br/>
**Solution:** described in https://github.com/gitlabhq/gitlabhq/issues/1158#issuecomment-7390383

---

**Error:** commits pushed to Gitlab not showing (as seen in [#365](https://github.com/gitlabhq/gitlabhq/issues/365))<br/>
**Problem:** gitlab user and group not setup properly <br/>
**Solution:** follow the appropriate steps in the [Installation Guide](https://github.com/gitlabhq/gitlabhq/blob/master/doc/installation.md#3-install-gitolite).
