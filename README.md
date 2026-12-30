Linux & SRE L2 Troubleshooting Cheat Sheet

Ten production failure scenarios that come up repeatedly in L2 Linux, DevOps, and SRE interviews—focused on proving root cause instead of blindly restarting services.

1. Disk Shows 100% Full (df -h), but du -sh Shows Half Used

What is happening: A running process still holds an open file descriptor to a deleted file (usually an unrotated log). Until that descriptor closes, the kernel cannot reclaim the blocks.
How to prove and fix it:
bash
lsof +L1
# Truncate the open file descriptor via /proc without killing the PID
: > /proc/<PID>/fd/<FD>
Use code with caution.
Follow up by fixing log rotation (copytruncate or sending SIGHUP/reload in logrotate postrotate).

2. Plenty of Free Disk Space (df -h), Yet Writes Fail with No space left on device

What is happening: Inode exhaustion—millions of tiny files (session files, mail queues, temp artifacts) consumed every inode on the filesystem.
How to prove and fix it:
bash
df -i
find /var -xdev -printf '%h\n' | sort | uniq -c | sort -rn | head -n 10
Use code with caution.
Delete the offending spool/cache files in batches (find <dir> -type f -delete instead of rm *, which hits Argument list too long).

3. High Load Average (uptime), Yet CPU Usage Looks Low

What is happening: Linux load average counts both runnable (R) and uninterruptible sleep (D) tasks. High load with idle CPU usually means processes are stalled waiting on disk I/O or hung NFS mounts.
How to prove and fix it:
bash
vmstat 1 5
ps -eo pid,stat,comm | awk '$2 ~ /D/'
iostat -xz 1 5
Use code with caution.
Check %iowait and device await times; if NFS is stalled, inspect mount health before touching application processes.

4. Application Fails with Cannot assign requested address Under Burst Traffic

What is happening: Outbound ephemeral ports are exhausted, typically from short-lived connections piling up in TIME_WAIT without keep-alive pooling.
How to prove and fix it:
bash
ss -s
ss -tan state time-wait | awk '{print $4}' | sort | uniq -c | sort -rn | head
sysctl net.ipv4.ip_local_port_range
Use code with caution.
Enable HTTP keep-alive / connection pooling on the client side first; widen net.ipv4.ip_local_port_range if the workload legitimately needs more concurrent outbound sockets.

5. Service Works Locally via curl 127.0.0.1:<port>, Fails from Remote Hosts

What is happening: Either the process bound only to the loopback interface (127.0.0.1), host firewall rules drop inbound traffic, or upstream routing/security groups block the port.
How to prove and fix it:
bash
ss -tlnp | grep <port>
nft list ruleset   # or: iptables -L -n -v
Use code with caution.
Confirm the socket listens on 0.0.0.0:<port> or :::<port> before debugging network hops.

6. Intermittent 5-Second DNS Timeouts on Linux Clients

What is happening: Classic UDP source-port collision race in conntrack when parallel A and AAAA queries leave from the same socket, causing one packet drop and a 5-second resolver timeout.
How to prove and fix it:
bash
cat /etc/resolv.conf
conntrack -S | grep -i insert_failed
Use code with caution.
Add options single-request-reopen (or single-request) in /etc/resolv.conf (or Pod dnsConfig in Kubernetes) so A and AAAA queries do not share the same source port simultaneously.

7. Process Vanishes Without an Application Error Log

What is happening: The kernel OOM killer terminated the process after memory pressure breached host or cgroup limits.
How to prove and fix it:
bash
dmesg -T | grep -iE 'oom|killed process'
journalctl -k --since "2 hours ago" | grep -i oom
Use code with caution.
Compare anon-rss at kill time against the service's MemoryMax (systemd) or container memory limit, then investigate heap growth or leak trends.

8. Zombie (Z) Processes Piling Up in ps

What is happening: Child processes exited, but the parent process has not called wait()/waitpid() to reap their exit status. Sending kill -9 to a zombie does nothing because it is already dead.
How to prove and fix it:
bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/'
Use code with caution.
Inspect and reload or restart the parent PID (PPID), and fix reaping logic (or run an init process like tini inside containers).

9. systemctl start <service> Succeeds, Yet App Fails to Read Config or Certs

What is happening: File ownership/permissions mismatch for the service user, or mandatory access control (SELinux/AppArmor) denying access to files moved from /tmp or /root with the wrong security context.
How to prove and fix it:
bash
sudo -u <service_user> test -r /path/to/file && echo "readable"
ls -Z /path/to/file
ausearch -m avc -ts recent
Use code with caution.
Restore default labels with restorecon -Rv /path/to/dir rather than disabling SELinux.

10. TLS Handshake Fails After Certificate Renewal

What is happening: Either the server serves only the leaf certificate without the intermediate chain, the private key does not match the renewed certificate, or the daemon was never reloaded to pick up the new files.
How to prove and fix it:
bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates -issuer -subject
openssl x509 -noout -modulus -in fullchain.pem | openssl sha256
openssl pkey -pubout -in privkey.pem | openssl sha256
Use code with caution.
Verify both hashes match, serve the full chain, and reload the proxy/web server.

Weekend Mock Interviews

If you are moving from Linux/infra support into DevOps or SRE and want to test answers like these in a live 45-minute mock panel (Sat–Sun mornings IST, blunt feedback + 30-day prep plan), you can book a slot at https://topmate.io/suyog_patil21/2494190 (code FIRST5 takes 10% off for the first 5 bookings).
