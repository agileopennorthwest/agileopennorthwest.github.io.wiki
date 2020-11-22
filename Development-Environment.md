# Intro
The goal is to be able to run the AONW website locally so that you can test changes before deploying them. This requires a fair bit of setup, as outlined below.

# Overview
This website is deployed to the Github Pages environment whenever the code contained in this Github repository (the one associated with this wiki) is merged into the `master` branch. The site itself is configured to use [Jekyll](https://jekyllrb.com/). Github Pages is set up to understand a Jekyll site, and automatically build and deploy the contained website. Jekyll is a framework that lets you combine [Liquid](https://github.com/Shopify/liquid/wiki/Liquid-for-Designers), [Markdown](https://kramdown.gettalong.org/quickref.html) (we use Kramdown, a Markdown variant), and standard HTML/CSS within a simple templating framework to make the building and deployment of websites easy. So the goal is to get Jekyll running on a localhost web server. Fortunately that's not too hard.

# Instructions for setting up your development environment
These instructions assume you are running a fairly recent version of MacOS. If that's not the case, then you will still probably find these helpful as a general guide, but as to the specifics you are on your own!

1. Get the code into a local git repository.
    1. Install the Apple command line tools.

        `some install command`

    1. Second inner instruction.
1. Next outer instruction.
