Process groups are, intuitively, groups of related processes. What does it mean to be related? And how exactly do processes become related?

"Related" processes generally work together on some shared task. A parent process can divide a larger problem into chunks, and fork off children to handle each chunk. 

Whenever a process [[forks | Forking]] off a child process, the child process will be in the same process group as its parent--the process that forked it. Let's see an example. This example is named `process_groups/pgid.rb` in the main repo:

```ruby
#!/usr/bin/env ruby

require "pty"

@logfile = "/tmp/pids"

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
        f.puts "child | pid: #{Process.pid} | pgid: #{Process.getpgid(Process.pid)}"
      end
    end
  end

  # The parent being tested will also report is PGID
  #
  loop do
    sleep 2

    File.open(@logfile, "w") do |f|
      f.puts "parent | pid: #{Process.pid} | pgid: #{Process.getpgid(Process.pid)}"
    end
  end
end

# The parent of the tests is still running too; it
# will tail the logfile so that we can see the results
#
PTY.spawn("tail -f #{@logfile}") do |r, _, _|
  r.each { |line| print line }
end
```

```bash
parent | pid: 15264 | pgid: 15236
child | pid: 15265 | pgid: 15236
```

## References

[1] https://www.cs.utexas.edu/ftp/techreports/tr91-27.pdf