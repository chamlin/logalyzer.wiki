# logalyzer.pl

## Requirements

perl, shouldn't need anything but a normal 5.

Plotting needs gnuplot.

## Options

Run without options for a listing.  I just run it basic these days; so off that path who knows what works.

## log files

Log files should be one per node, with the same name as the node or whatever you want to call it, maybe a short name or number.

For example, 

    -rw-r--r--    1 chamlin  staff   27434001 Dec 10 14:42 dv0062
    -rw-r--r--    1 chamlin  staff   27927745 Dec 10 14:42 dv00d7
    -rw-r--r--    1 chamlin  staff   26965004 Dec 10 14:42 dv01c9
    -rw-r--r--    1 chamlin  staff   34671066 Dec 10 14:42 dv01f2
    -rw-r--r--    1 chamlin  staff   27652901 Dec 10 14:42 dv0296
    -rw-r--r--    1 chamlin  staff   27435867 Dec 10 14:42 dv059f

These are shortened names of longer hostnames.

Multiple days should be combined.  The log file lines should run from oldest to newest.

This was all set from when log files used to be huge; this helps with speed, which helps with extra runs.  logalyzer keeps all the log files open and reads the most-recent line from each.

See the log combiner if you know perl and want an easy way to create the combined files: https://github.com/chamlin/logalyzer/wiki/Log-combining

## running

Just run it from the git repo.  `--glob` will take a filename glob, so for the above filenames you can do this:

    ~/git/logalyzer/logalyzer/logalyzer.pl --glob 'dv*'

or, give the filename(s) like

    ~/git/logalyzer/logalyzer/logalyzer.pl --file dv0062,dv00d7

The default is per-minute granularity for stats.

Run it in the directory with the log files.

Note that it keeps a bunch of file handles open.  If you have a big cluster with many forests, you might need to bump up the ulimit.

## output

### directory

By default, a subdirectory called logalyzer-out gets created, and output goes there.

### stderr

You get output during the run as below.

Key is just input file and node name (identical run this way).

    dv0062 (key: dv0062)
    dv00d7 (key: dv00d7)

Then come the output files.

    logalyzer-out/XDMP-NOHOST
    logalyzer-out/Warning
    logalyzer-out/memory
    logalyzer-out/mem-size-p
    logalyzer-out/mem-size-mb
    logalyzer-out/XDMP-RANGEINDEX
    logalyzer-out/XDMP-LEXVAL
    logalyzer-out/stand-stuff
    logalyzer-out/in-memory-stand
    logalyzer-out/merging
    logalyzer-out/on-disk-stand
    logalyzer-out/merge
    logalyzer-out/merge-size
    logalyzer-out/misc
    logalyzer-out/delete
    logalyzer-out/saving
    logalyzer-out/saved
    logalyzer-out/timestamp-lag
    logalyzer-out/Forest-foo-FINAL-128
    logalyzer-out/Forest-foo-FINAL-131
    logalyzer-out/Forest-foo-FINAL-124
    logalyzer-out/Forest-foo-FINAL-123
    logalyzer-out/Forest-foo-FINAL-121
    logalyzer-out/Forest-foo-FINAL-129
    logalyzer-out/SVC-EXTIME
    logalyzer-out/journal-stuff
    logalyzer-out/XDMP-INMMLISTFULL
    logalyzer-out/config
    logalyzer-out/detecting
    logalyzer-out/Event-Rebalancer-State
    logalyzer-out/rebalancer-run
    logalyzer-out/Event-Rebalancer-Monitoring
    logalyzer-out/rebalancer-time
    logalyzer-out/rebalancer-docs
    logalyzer-out/Forest-foo-staging-TRIGGERS-20
    logalyzer-out/Event-Rebalancer-Cache
    logalyzer-out/Forest-foo-MODULES-11
    logalyzer-out/canary
    logalyzer-out/hung
    logalyzer-out/slow-count
    logalyzer-out/stats-dv0062.out
    logalyzer-out/stats-dv00d7.out
    logalyzer-out/stats-all
    logalyzer-out/event-counts.out
    logalyzer-out/Dumper.out

### files

#### merge rate vs size

In the directory with the log files is

    merge-rate-vs-size.csv

which is, as it says.

#### Files containing classified log lines

In logalyzer-out

##### format

Format for the output files with log lines is

    2020-09-10 00:03:35.589 dv00d7  2020-09-10 00:03:35.589 Warning: XDQPServerConnection::init: 10.156.241.147 XDMP-NOHOST: No host with identifier 15568229036643984512

So:

    timestamp node timestamp log-line

##### log levels

Lines will be saved, in order, to files per log level (> Info):

    Warning
    Notice

##### message codes

Lines are saved to files for each message found.  For example

    XDMP-LEXVAL

Note that a line could be in more than one file; for example, *both* a log-level file and a message-code file.

##### forest files

By forest name, as Forest-`forest-name`:

    Forest-foo-JOBS-42

Not sure this is useful or maintained these days.  I usually just move these or delete them to declutter.

##### events

Obvious by name, like

    hung

##### metrics

memory, or merging, or whatever

##### trace events

per trace event

##### sys

something that doesn't follow the usual log message format.

##### misc

Lines that are unclassified.  There should be any of these, but there will be.

#### csv files

For stats.

#### event-counts.out

Gives a count of the stats, for example:

    node-dv00d7:  285018.
    node-dv0062:  276625.
    log-messages:  201458.
    SVC-EXTIME:  87504.
    Warning:  27536.
    XDMP-RANGEINDEX:  25881.
    XDMP-LEXVAL:  25881.

Giving lines for each node, log messages (?), etc.


### stats

A lot of stats are not represented by on-disk files.

Default time bucket is minutes.  If you look at ParseState.pm for `$_event_info` you'll see the known stats.  So

    'jlag-disk-count' => { op => 'count', label => 'journal lag time, disk (message count)', no_dump => 1 },

Is journal lag due to disk (count).  The label explains it, no_dump means no file with the lines is needed (it's just a stat), and op is the operator.  There's at least sum, count, max, avg.  The label should specify op and units if any.

#### plotting

See https://github.com/chamlin/logalyzer/wiki/Plotting
