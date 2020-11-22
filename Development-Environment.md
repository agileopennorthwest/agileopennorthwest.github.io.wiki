# Intro
The goal is to be able to run the AONW website locally so that you can test changes before deploying them. This requires a fair bit of setup, as outlined below.

# Overview
This website is deployed to the GitHub Pages environment whenever the code contained in the GitHub repository (the one associated with this wiki) is merged into the `master` branch. The site itself is configured to use [Jekyll](https://jekyllrb.com/). GitHub Pages is set up to understand a Jekyll site, and automatically build and deploy the contained website. Jekyll is a framework that lets you combine [Liquid](https://github.com/Shopify/liquid/wiki/Liquid-for-Designers), [Markdown](https://kramdown.gettalong.org/quickref.html) (we use Kramdown, a Markdown variant), and standard HTML/CSS within a simple templating framework to make the building and deployment of websites easy. So the goal is to get Jekyll running on a localhost web server. Fortunately that's not too hard.

# Instructions for setting up your development environment
These instructions assume you are running a fairly recent version of MacOS. If that's not the case, then you will still probably find these helpful as a general guide, but as to the specifics you are on your own!

These instructions are set up so that you don't have to follow the links provided - those are for deeper reading in case you run into trouble, or if you just want a better understanding of something. Otherwise just execute the commands shown in a shell.

1. Get the code into a local git repository.
    1. In the terminal of your choice, create a parent directory where you intend to install the repository and `cd` to that directory. You might consider using [iterm2](https://iterm2.com/) instead of the default terminal program on the mac. iterm2 is very nice.
    1. Install the Apple command line tools.

        `xcode-select --install`
    1. Clone the repository. The following command is for the SSH style clone, which I recommend so that you're not constantly having to type passwords. However, you can also use the HTTP style. If you need to get set up for SSH cloning, follow the instructions at [Connecting to GitHub with SSH](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh). You can also find more GitHub introductory information at [Which remote URL should I use?](https://docs.github.com/en/free-pro-team@latest/github/using-git/which-remote-url-should-i-use).

        ```git clone git@github.com:agileopennorthwest/agileopennorthwest.github.io.git```
1. Install the correct version of Ruby.
    1. Install Homebrew. [Homebrew](https://brew.sh/) is a Mac and Linux package manager that makes it easy to install programs and utilities from the command line. 

        `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
    1. Check the Homebrew installation.

        `brew doctor`
    1. Install rbenv. [rbenv](https://github.com/rbenv/rbenv) is a simple Ruby version and environment manager. If you prefer RVM you can use it instead to install the correct version of Ruby (see below to figure out the which version is the correct one.) 
        
        `brew install rbenv`

    1. Set up rbenv integration with your shell.

        `rbenv init`
        
        This command may complete with a few more instructions on how to finish integrating rbenv with your shell. Follow these instructions. For example, I had to add the line `eval "$(rbenv init -)"` to the end of my `~/.zshrc` file.
    1. Check your installation

        `curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-doctor | bash`
    1. Close and restart your shell to complete the rbenv installation and integration.
    1. Determine the correct version of Ruby to install. You can find this near the top of the file `Gemfile` in the root directory of this repository. At the time of this writing (Nov. 2020) the Gemfile contained the line `ruby '2.7.2'`, specifying 2.7.2, the latest stable version, as the ruby version.
    1. Install the correct version of ruby. For example, if it is 2.7.2:
        
        `rbenv install 2.7.2`

        `rbenv global 2.7.2`
    1. Check that the correct version of ruby is being used:

        `ruby -v`
        > ruby 2.7.2p137 (2020-10-01 revision 5445e04352) [x86_64-darwin19]
        `rbenv version`
        > 2.7.2 (set by /Users/troy.frever/.rbenv/version)
1. Install [bundler](https://bundler.io/). This is a ruby dependency manager (it handles all your gems.)

    `gem install bundler`
1. If you are not already at the root directory of the project, use the `cd` command to move there now. The name of the directory is `agileopennorthwest.github.io` - it should be located where you executed the `git clone` command from. For example, if you had just run `git clone`, then next you need to run:
    
    `cd agileopennorthwest.github.io`
    The remaining commands in these instructions assume you are in this directory.
1. Configure the ruby gems and ruby programs used by the project.

    `bundle install`
1. Check that Jekyll installed correctly.

    `which jekyll` 
    > /Users/troy.frever/.rbenv/shims/jekyll
    If jekyll isn't found, try restarting your shell again. This pokes rbenv into copying your newly installed ruby-based executables (things installed by the `bundle install` command above) into your path.
1. Install [lessc](http://lesscss.org/usage/). This is a css utility used in our system.
    1. Install Node.js (this installs the npm utility, needed for less).

        `brew install node`
    1. Install less.

        `npm install less --global`
        You should have to enter your system password at this point. If you have problems, you can try to install less using `sudo npm install less --global`.

Whew! Everything is now set up. 

# Run the local server

`make serve`

You will probably see a bunch of warnings that all looks pretty much the same, like:
> /Users/troy.frever/.rbenv/versions/2.7.2/lib/ruby/gems/2.7.0/gems/jekyll-3.8.5/lib/jekyll/tags/include.rb:194: warning: Using the last argument as keyword parameters is deprecated

Those are fine. The last few lines in your console should be something like:
>   Server address: http://127.0.0.1:4000

>  Server running... press ctrl-c to stop.

Now open a browser tab and navigate to `http://127.0.0.1:4000`. You should see the AONW home page. 

**You are done!**
