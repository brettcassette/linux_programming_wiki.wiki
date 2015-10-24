# Jobs

The term "job" in Linux is totally overloaded. In most formal contexts (ie. if you read a good book on Linux programming), it is intended to be synonymous with a [[process group | Process Groups]] that has a controlling terminal (ie. no daemons allowed).

Since the simplest process group is a single process, you'll also see descriptions of jobs that list a job as a single process with a controlling terminal. You can manage the jobs of a given controlling terminal using various [[job control | Job Control]] utilities.

To see a very simple example, you can use the `jobs` program to list the jobs controlled by a given terminal session:

```
> irb & vim &
```

> The ampersands in the command above tell the shell to run each command in the background, and return control to the shell that started it. "Backgrounding" a job is not the same as daemonizing it; the process still belongs to the controlling shell, and can be managed using job control utilities in that shell. In contrast, an essential quality of daemons is that they immediately fork off a child and cause the parent process to exit, returning control to the shell in a different way--as though they had immediately quit, although the child process lived on to perform the work.

Hit `CTRL-Z` to suspend the job.

```
> jobs -l

[1]  + 4378 suspended  irb
[2]    4458 suspended (tty output)  vim
```

The jobs utility shows you the 