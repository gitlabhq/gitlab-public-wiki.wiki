Git's hooks are a great way for you to make Git automatically perform scripts for you before or after a specific action. Together with Gitlab's ability to be "remote controlled" via its built-in API, this enables you to create powerful workflows.

For more information on Git hooks consult the [Hooks section of the Git online documentation](http://git-scm.com/book/en/Customizing-Git-Git-Hooks). <br/>
You can visit _/help/api_ on your Gitlab installation for the API documentation.

# An Example

This is an example for an commit message hook.
It will scan commit messages for lines like "closes #123" or "fixes #456" and automatically close the issue mentioned. (thx @jaypikay)

Installation:
* Get the script from http://pastebin.com/meF2mB67 and put it in your `[local_git_dir]/.git/hooks` directory into a file named `commit-msg`.
* Fill in your `GITLAB_URL` and your `PRIVATE_TOKEN` (you can find it in your profile on the _Token_ tab).
* Try it. ;)
