## Running with local mode

## Running in the cluster 

* Should be supply morphline configuration file with --files option.
```
# yarn jar morphline-mr-0.1-jar-with-dependencies.jar --files conf/morphline_with_drop.conf  -f morphline_with_drop.conf -m morphline1 -i /user/root/syslog/messages -o /user/root/syslog/output
```