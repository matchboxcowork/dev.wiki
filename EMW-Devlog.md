## 26 July 2016

All my work today was committed to matchboxstudio.org, so:
- [`83151af`] removed mercurial repository that (afaik) nobody is using
- [`0bf1e27`] Restore slide panel quotes (closes #6)
- [`46102ac`] Remove old, unused files from root of the repo (closes #7)
- [`1c991cd`] removed old, unused files from root
- [`11492f4`] Updated pricing to match new scheme, fixed missing fonts (closes #9)

## 19 July 2016

- Added urls to sponsors
- Pushed the [sponsors redesign](https://github.com/matchboxcowork/matchboxstudio.org/pull/8) code to production.
- In doing so, I set up the ruby environment and build configuration on prod

## 28 June 2016

- Updated matchboxstudio.org [README][0] with dev environment setup guide
- Merged my branch converting page templates to Haml, closed issue #5
- Still waiting on documentation to obtain nonprofit account from Amanda
- Waiting to hear back from @patnir --- I may continue helping him get a dev environment set up, or I may try to set up a general-purpose dev environment on AWS 

[0]: https://github.com/matchboxcowork/matchboxstudio.org/blob/master/README.md

## 23 June 2016

- Helped @patnir set up a dev instance of matchboxstudio.org on his Windows computer. For the curious, we used [WPN-XM](http://wpn-xm.org/index.html), along with [RubyInstaller](http://rubyinstaller.org).

- Continuing to work on splitting up index.html into haml partials. I set up the requisite Ruby dependencies so that all devs can run the Haml compiler, and wrote a command to build all haml files. See my [`5_hamlify`](https://github.com/matchboxcowork/matchboxstudio.org/tree/5_hamlify) branch for current work. Basically, generating all the html for the site will look like this:

    ```sh
    # First time you clone the repository, run:
    bundle install # `gem install bundler` if you don't have it installed yet

    # To watch for haml changes and constantly recompile:
    bin/guard

    # To compile all haml once and exit:
    bin/rake
    ```

- Next, now that our haml setup is pretty much done: I'll be finishing up sponsors presentation

## 14 June 2016

- Set up the github org. Both of you are invited as collaborators, and the source code for the main website is at matchboxcowork/matchboxstudio.org. I'm waiting on Amanda (just emailed her tonight) to help us obtain a nonprofit GitHub account so that we can have private repositories if needed.

- Wrote changes workflow in the README of that GitHub repository. This is the procedure I think we should be using to stay organized and make changes to the codebase.

- Removed sensitive data (usernames and passwords) from the site php files, and places them into a separate config/ directory. You can see an example at <https://github.com/matchboxcowork/matchboxstudio.org/blob/master/config/dev.php>. There's a server-side configuration file prod.php that looks like this but has actual passwords in it. This is also useful because it allows you to use the same codebase on your local machine and control which config file you use via an environment variable (see conf/build.php)

- Worked on breaking up the index.html monolith into partials that get rendered together on the server. In other words, there will be separate template files for the signup form, sponsor list, hero video, etc, and index.html will be include references to these templates. I suggest we use Haml <http://haml.info> as a templating language for this — it's html, but a much shorter syntax that's easier-to-read syntax once you're used to it, and it allows for things like partial includes and list interpolation. It's been popular in the Ruby community for a long time and I think it'd work well here. Basically, changing the matchboxstudio.org website would require a change in one or more haml templates, and then there'd be a build step (a command run in the shell) that would regenerate html to be served by the AWS server.

- I have *NOT* deployed any changes onto our production server. Everything now is just in the repo.

- Started toying with a way to display sponsors. See the github issue <https://github.com/matchboxcowork/matchboxstudio.org/issues/4> for what it looked like when I stopped work today.