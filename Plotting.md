# do_plots.pl

## requirements

perl and gnuplot on your path

## running

Run it direct from the repo while in the logalyzer-out directory with the csv files:

    ~/git/logalyzer/logalyzer/do_plots.pl 

If you have huge logs and/or a lot of nodes, this may take a while.

If you want to 'zoom in' on a time range, you can specify a start and/or end:

    ~/git/logalyzer/logalyzer/do_plots.pl -start 2020-09-21T15:30:00  -end 2020-09-21T16:00:00 -plots XDMP-NOHOST

To limit it to just one plot use -plots:

    ~/git/logalyzer/logalyzer/do_plots.pl -plots XDMP-NOHOST

To limit it to just one node ('key') use -keys:

    ~/git/logalyzer/logalyzer/do_plots.pl -keys dv0c92

Use -nokey to not create a key in the plots (for big clusters) and -nonodes to not plot the node graphs (count of log messages for each).

Ignore warnings about undefined/empty stuff.


## output

pdfs are created for each stat with a key for the nodes.

You'll see the names of the pdfs being produced, for example:

    <Event-Rebalancer-State><Notice><SVC-EXTIME><SVC-SOCACC><Warning><XDMP-FORESTERR><XDMP-INMMINDXFULL><XDMP-INMMLISTFULL><XDMP-INMMTRPLFULL>...

and at the end a list of all the stats.  Not all stats create files of log lines; you'll get more plots than log files.

## viewing

Just open the svg files.  Chrome works fine, so on Mac

    open -a 'Google Chrome' */*.svg

Click on a particular call to zoom (unzoom on upper left), or search (upper right).
