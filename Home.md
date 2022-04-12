# Welcome to the logalyzer wiki

This is just some basic operational stuff, maybe mixed in with reminders to me-self.

## scripts

### log analyzer

See https://github.com/chamlin/logalyzer/wiki/Log-analyzer

### log combiner

To get files ready for log analyzer, if needed.  

See https://github.com/chamlin/logalyzer/wiki/Log-combining

### plot stats from log analyzer

See https://github.com/chamlin/logalyzer/wiki/Plotting

### ongoing merges

Super rough, but since you may see it, ongoing-merges.pl.  Calculates the number and size of ongoing merges at each moment of a log file.

### all-sorted one-liner

If you have a bunch of files like node1, node2, etc., then

    grep -H 2021 node* | perl -p -e "s/:/ /" | sort -k2,3 > all-sorted

creates a file all-sorted with all the lines sorted by timestamp, and with the file/node name in the line.

## use

Usually I will do this type of thing:

  - get logs ready, if needed
  - run the log analyzer
    - (re)move the forest files
  - start the plotter
  - look at the output files while the plotter is running
    - look for higher log levels
    - look for hung/canary/restart
    - look for timestamp lags, journal stuff
    - check the messages
  - look at the pdfs
    - check anything wacky, look for correlations with noted problem times
    - 'zoom in' if needed, by time or node
  - If there is a particular time of interest, I'll look at the all-sorted file at that time to see all the nodes' logging at that time
  - Check for misc (unclassified) to see if anything missed/new needs to be handled.
  - Check for sys.  Stack trace details can become detached and end up here.
