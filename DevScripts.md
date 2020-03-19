Some scripts may be helpful more than once but are too specific to be placed into the scripts folder. Let's collect them here.

# Search for CI failures across branches and builds

Sometimes you want to check how many builds were affected by a given issue. For example, #1954 discussed a data race in the aggregate operator:

```
SUMMARY: ThreadSanitizer: data race (/var/lib/jenkins/workspace/hyrise_hyrise_PR-1929/clang-release-thread-sanitizer/hyriseBenchmarkTPCH+0x42f31ab) in std::enable_if<(((((opossum::AggregateFunction)7) [...]
```

To check if this is still present, we want to see in which build logs `AggregateFunction` is mentioned. We can do this using:

```
$ for f in $(find /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches -name log); do grep -l AggregateFunction $f; done | xargs ls -l --full-time | awk '{print $6,$9}' | sort
2019-12-11 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/master/builds/349/log
2019-12-14 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/master/builds/354/log
2020-01-15 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/master/builds/382/log
2020-01-15 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/master/builds/383/log
2020-01-21 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/master/builds/387/log
2020-01-29 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/PR-2000/builds/1/log
2020-02-03 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/master/builds/411/log
2020-02-04 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/master/builds/416/log
2020-03-13 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/PR-2000/builds/31/log
2020-03-13 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/PR-2000/builds/32/log
2020-03-13 /var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/PR-2000/builds/33/log
```

Keep in mind that builds for non-master branches are deleted after a while. Have a look at the age of the folders in `/var/lib/jenkins/jobs/hyrise/jobs/hyrise/branches/` to see how far back our history goes.