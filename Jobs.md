# Jobs

The term "job" in Linux is totally overloaded. In most formal contexts (ie. if you read a good book on Linux programming), it is intended to be synonymous with a [[process group | Process Groups]] that has a controlling terminal (ie. no daemons allowed).

Since the simplest process group is a single process, you'll also see descriptions of jobs that list a job as a single process with a controlling terminal. You can manage the jobs of a given controlling terminal using various [[job control | Job Control]] utilities.

To see a very simple example, you can use the `jobs` program to list the jobs controlled by a given terminal session. First, start some processes and put them in the background.

```
> irb & vim &
```

> The ampersands in the command above tell the shell to run each command in the background, and return control to the shell that started it. "Backgrounding" a job is not the same as daemonizing it; the process still belongs to the controlling shell, and can be managed using job control utilities in that shell. In contrast, an essential quality of daemons is that they immediately fork off a child and cause the parent process to exit, returning control to the shell in a different way--as though they had immediately quit, although the child process lived on to perform the work. The child process becomes adopted by the "grandparent of all processes"--(`init` on Linux; `launchd` on OSX).

```
> jobs -l

[1]  + 4378 running  irb
[2]    4458 suspended (tty output)  vim
```

The jobs utility shows you the job ID for the given shell first in brackets. `irb` is job 1 for this terminal, and `vim` is job 2. Each terminal session will separately manage its jobs, and does not have visibility into another terminal's jobs; meaning that job counting will begin at 1 in another terminal window as well.

The next number is the process ID for each process. Process IDs are global entities on the machine, so another terminal with this information could, for instance, kill the job using its process ID.

The "running" and "suspended" keywords describe the status of each job. Seems pretty funny that they have different statuses, considering we started each the same way, right? 

The difference depends on the nature of each program. While IRB stands for `Interactive Ruby` doesn't necessarily need to be interactive in order to be running; perhaps you want it to perform some work while you do something else; `irb` therefore responds to backgrounding by continuing to run in the background.

Vim on the other hand is a text editor that doesn't make much sense to run in the background. Therefore, it responds to backgrounding the same way it responds to suspending--by suspending.

The final piece of information we see in the `jobs` command is the name of each process. `jobs` is just one of several [[job control | Job Control]] commands. For more options, see the references section below.

## References

1. http://www.cyberciti.biz/faq/unix-linux-jobs-command-examples-usage-syntax/