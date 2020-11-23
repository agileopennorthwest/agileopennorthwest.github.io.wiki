# Running and using the local server

## Starting the server
Make sure that you are in the root directory of the project (`agileopennorthwest.github.io`) in a terminal window, then run:

`make serve`

The last few lines in your console should be something like:
>   Server address: http://127.0.0.1:4000

>  Server running... press ctrl-c to stop.

Now open a browser tab and navigate to `http://127.0.0.1:4000`. You should see the AONW home page. 

## Notes on using the local server
* Most changes you make to website files will automatically deploy immediately as soon as you make an edit. This is nice for rapid testing. You will typically need to refresh the page in the browser though.
* Global variables (aka site variables) are found in the file `_config.yml`. Edits to this file *do not* deploy immediately. Instead you have to manually stop the server (ctrl-c in the terminal) and restart it again with `make serve`.
* If you make a change, particularly around the usage of a [variable](https://jekyllrb.com/docs/variables/), and things are suddenly really broken - or you see no change at all and you were expecting one, take a look at the terminal window where you are running `make serve`. If there are new error messages there then they will point you to the problem in your code. For Liquid syntax, take a look at the Jekyll summary info on how it lets you use [Liquid](https://jekyllrb.com/docs/liquid/).
