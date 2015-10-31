Process groups are, intuitively, groups of related processes. What does it mean to be related? And how exactly do processes become related?

"Related" processes generally work together on some shared task. A parent process can divide a larger problem into chunks, and fork off children to handle each chunk. 

Whenever a process [[forks | Forking]] off a child process, the child process will be in the same process group as its parent--the process that forked it.

## References

[1] https://www.cs.utexas.edu/ftp/techreports/tr91-27.pdf