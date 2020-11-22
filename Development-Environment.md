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
    1. Install rbenv. [rbenv](https://github.com/rbenv/rbenv) is a simple Ruby version and environment manager. If you prefer RVM you can use it instead to install the correct version of Ruby (see below to figure out the which version is the correct one.) 
        
        `brew install rbenv`

    1. Set up rbenv integration with your shell.

        `rbenv init`
