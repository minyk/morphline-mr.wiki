While executing mapreduce program from cli(or HUE), hadoop can read common options with ToolRunner class. With this functionality, the CLI command looks like: 

```
$ yarn jar morphlines-mr.jar -Dmorphlines-mr.dirs.input=/user/vagrant/test/input -Dmorphlines-mr.dirs.output=/user/vagrant/test/output -Dmorphlines-mr.conf.filename=/user/vagrant/test/test.conf -Dmorphlines-mr.conf.morphlineid=morphline1
```

# Full option list

## Morphlines conf

- morphlines-mr.conf.filename: file name for morphlines configuration.
- morphlines-mr.conf.morphlineid: id in morphlines conf file, in case of there are many.

## Directories

- morphlines-mr.dirs.input: the input location of morphlines-mr.
- morphlines-mr.dirs.output: the output location of morphlines-mr.
- morphlines-mr.dirs.exception: the exception output location of morphlines-mr.
- morphlines-mr.dirs.counters: the job counters location of morphlines-mr. *local* directory with write permission of job running user.

## MR Job related

- morphlines-mr.conf.jobname: job name to display
- morphlines-mr.conf.reducers.normal: number of reducers of normal records.
- morphlines-mr.conf.reducers.exception: number of reducers of exceptional records.
- morphlines-mr.conf.mode: mode of MR job. `local` or `mapred` or `yarn`. default to `yarn`

## Monitoring

- morphlines-mr.metrcis.ganglia-server: server for ganglia gmetad. SERVER:PORT