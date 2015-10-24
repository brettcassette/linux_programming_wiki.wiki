# Jobs

The term "job" in Linux is totally overloaded. In most formal contexts (ie. if you read a good book on Linux programming), it is intended to be synonymous with a [[process group | Process Groups]] that has a controlling terminal (ie. no daemons allowed).

Since the simplest process group is a single process, you'll also see descriptions of jobs that list a job as a single process with a controlling terminal. You can manage the jobs of a given controlling terminal using various [[job control | Job Control]] utilities.

To see a very simple example, you can use the `jobs` program to list the jobs controlled by a given terminal session:

```
> irb
```

Hit `CTRL-Z` to suspend the job.

```
> jobs -l

[1]  + 4378 suspended  irb
```