First, get the repository:

```
git clone git://github.com/timrdf/vsr.git
```

Then set your `CLASSPATH` and `PATH` environment variables to include those that VSR needs:

```
export CLASSPATH=$CLASSPATH`vsr/src/vsr-situate-classpaths.sh`
export PATH=$PATH`vsr/src/vsr-situate-paths.sh`
```