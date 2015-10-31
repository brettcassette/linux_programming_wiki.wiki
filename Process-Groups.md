Process groups are, intuitively, groups of related processes. What does it mean to be related? And how exactly do processes become related?

"Related" processes generally work together on some shared task. A parent process can divide a larger problem into chunks, and fork off children to handle each chunk. 

Whenever a process [[forks | Forking]] off a child process, the child process will be in the same process group as its parent--the process that forked it. Process groups receive a process group ID, or `PGID`. A PGID will be the same data type as a PID (a process ID); this data type is called `pid_t`, and on most Linux distributions, `pid_t` is an `int`.

Let's see an example of processes sharing a PGID. This example is named `process_groups/pgid.rb` in the main repo:

```ruby
#!/usr/bin/env ruby

require "pty"
require "rake"

@logfile = "/tmp/pgids"

FileUtils.touch(@logfile)

# Fork off processes to test
#
fork do

  # The parent being tested forks off a child to test
  #
  fork do

    # The child process will report is PGID over and over to the logfile
    #
    loop do
      sleep 2

      File.open(@logfile, "w") do |f|
        f.puts "child | pgid: #{Process.getpgid(Process.pid)}"
      end
    end
  end

  # The parent being tested will also report its PGID
  #
  loop do
    sleep 2

    File.open(@logfile, "w") do |f|
      f.puts "parent | pgid: #{Process.getpgid(Process.pid)}"
    end
  end
end

# The parent of the tests is still running too; it
# will tail the logfile so that we can see the results
#
r, _, @pty_pid = PTY.spawn("tail -f #{@logfile}")

trap "INT" do
  get_child_info.keys.each do |pid|
    begin
      Process.kill("KILL", pid)
      Process.wait(pid)
    rescue Errno::ESRCH
    end
  end

  puts "Process | pid #{Process.pid} | ppid #{Process.ppid} | pgid #{Process.getpgid(Process.pid)}"

  exit
end

r.each { |line| print line }
```

When you run the program, you should see something like:

```bash
parent | pgid: 15236
child | pgid: 15236
```

The important point here is that both processes have the same PGID. The parent doing the testing (were we reporting its PGID) would also have the same PGID, since it spawned the children. 

Something else you'll notice, when you interrupt the program, the testing parent process will report out its `pid`, `ppid`, and `pgid`. Both its `pid` and `pgid` should be the same as the `pgid` the other processes have been reporting all along. That's because, as the parent all the processes in the group, it was the `process group leader`. The process group leader's `pid` becomes the `pgid` for all the processes in the group, including itself. A new process inherits its parent's `pgid`.

Process groups live on for as long as any member of the group lives on. The process group leader need not be the last standing process in the group.

## What's next?

A [[session | Sessions]] is a group of related `process groups`.

## References

[1] https://www.cs.utexas.edu/ftp/techreports/tr91-27.pdf