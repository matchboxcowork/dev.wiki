## 14 June 2016

- Set up the github org. Both of you are invited as collaborators, and the source code for the main website is at matchboxcowork/matchboxstudio.org. I'm waiting on Amanda (just emailed her tonight) to help us obtain a nonprofit GitHub account so that we can have private repositories if needed.

- Wrote changes workflow in the README of that GitHub repository. This is the procedure I think we should be using to stay organized and make changes to the codebase.

- Removed sensitive data (usernames and passwords) from the site php files, and places them into a separate config/ directory. You can see an example at <https://github.com/matchboxcowork/matchboxstudio.org/blob/master/config/dev.php>. There's a server-side configuration file prod.php that looks like this but has actual passwords in it. This is also useful because it allows you to use the same codebase on your local machine and control which config file you use via an environment variable (see conf/build.php)

- Worked on breaking up the index.html monolith into partials that get rendered together on the server. In other words, there will be separate template files for the signup form, sponsor list, hero video, etc, and index.html will be include references to these templates. I suggest we use Haml <http://haml.info> as a templating language for this — it's html, but a much shorter syntax that's easier-to-read syntax once you're used to it, and it allows for things like partial includes and list interpolation. It's been popular in the Ruby community for a long time and I think it'd work well here. Basically, changing the matchboxstudio.org website would require a change in one or more haml templates, and then there'd be a build step (a command run in the shell) that would regenerate html to be served by the AWS server.

- I have *NOT* deployed any changes onto our production server. Everything now is just in the repo.

- Started toying with a way to display sponsors. See the github issue <https://github.com/matchboxcowork/matchboxstudio.org/issues/4> for what it looked like when I stopped work today.