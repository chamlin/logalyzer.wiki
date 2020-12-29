# combining log files

This is very rough, you need to be able to play a little with the perl.

## problem

Sometimes you'll get multiple days of files, and multiple (sometimes overlapping) versions of the same files.  It can be a pain to manage.

## setup

You can copy the `combine-logs.pl` script near the logs.

Then edit it.

The script will do a recursive find on any directory you pass on the command line.

You can change filename_match in $options to limit what filenames you want to match as log files.  This is a perl regex, not sh wildcards.

Go to the get_node_name function and edit is so that the return value gives the node name you want to use.  $dirname and $filename will be passed in, so you can base it off either of those.

Set `debug_node_name` to 1 and run the script passing any directory(s) to search from.

    ./combine-logs.pl .

It will show

    (dir,file) => node-name

Make sure you get the right node names from all the files you want, and no files you don't want.

Now run without debug and redirect stdout to a file

    ./combine-logs.pl . > combiner

Look at the output, which is just shell commands, and if it looks OK, run it.

## shell script output

Example output is:

    # node: dv0062

    ## file: ./dv0062
    ### 2020-09-10 00:03:36.552 -> 2020-09-21 23:59:58.505
    cat ./dv0062 >> combined-logs/dv0062


So, for each node, it shows each file for that node, the start and end timestamps, and what is to be done with it.  In this case, there isn't anything interesting.  If I got two submissions, both named ErrorLog.txt, but they were identical, I'd get

    # node: nodea

    ## file: ./sub1/nodea/ErrorLog.txt
    ### 2020-09-10 00:00:29.520 -> 2020-09-21 23:59:58.422
    #### subset, ignoring

    ## file: ./sub2/nodea/ErrorLog.txt
    ### 2020-09-10 00:00:29.520 -> 2020-09-21 23:59:58.422
    cat ./sub2/nodea/ErrorLog.txt >> combined-logs/nodea

The first is ignored because it's wholly covered by the next.

If there is partial overlap, it punts and leaves commments for you to read.

Run the shell script and you get combined logs in order.  They will be in the combined-logs subdir which is created by the perl script.

