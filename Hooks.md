For more information consult the [Hooks section of the Git online documentation](http://git-scm.com/book/en/Customizing-Git-Git-Hooks).

# An Example

This commit hook will scan commit messages for a line like "closes #123" or "fixes #456" and automatically close that issue.
It will use Gitlab's built-in API to do that.

Installation:
* Get the script from http://pastebin.com/meF2mB67 and put it in your _[local_git_dir]/.git/hooks_ directory into a file named _commit-msg_ .
* Fill in your `GITLAB_URL` and your `PRIVATE_TOKEN` (you can find it in your profile on the _Token_ tab).
* Try it. ;)
