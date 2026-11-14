# **Day 13 — Advanced Linux Process & Service Troubleshooting**

Day 3 aur Day 4 mein humne processes, threads, signals, CPU scheduling aur memory fundamentals cover kiye the. Isliye aaj unhi basics ko repeat nahi karenge.

Aaj un concepts ko **production troubleshooting level** par apply karenge:

- Linux process aur service ke beech relationship
- `systemd` service lifecycle
- Process hang, crash aur restart loop
- CPU, memory aur file descriptor troubleshooting
- `journalctl` se root cause analysis
- Signals aur graceful shutdown
- Production incident investigation

**Aaj ka target:** Agar production server par service down, stuck ya repeatedly restart ho rahi ho, toh tum systematically root cause identify kar sako.

## **1. Process vs Service**

Sabse pehle dono ka difference samjho.

**Process:** Running program ka instance.

Example:

```
python3 app.py
```

Is command se ek process create ho sakta hai.

**Service:** Background mein manage hone wala application/process, usually `systemd` jaise service manager ke through.

Example:

```
systemctl status nginx
```

Relationship:

```
systemd (PID 1)
      |
      | manages
      v
nginx.service
      |
      | starts
      v
nginx master process
      |
      | creates
      v
nginx worker processes
```

Important: Har process service nahi hota, aur har service ek single process tak limited nahi hoti.

## **2. systemd service lifecycle**

Service ke common states:

| State            | Meaning                                                  |
| ---------------- | -------------------------------------------------------- |
| active (running) | Service running hai                                      |
| inactive (dead)  | Service currently running nahi hai                       |
| activating       | Start hone ki process mein hai                           |
| deactivating     | Stop ho rahi hai                                         |
| failed           | Start ya execution fail hua                              |
| active (exited)  | Command complete hui, service unit active state mein hai |

Commands:

```
systemctl status nginx
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx
systemctl enable nginx
systemctl disable nginx
```

`restart`**&#x20;vs&#x20;**`reload`**:**

- `restart`: Service stop hoti hai aur phir start hoti hai.
- `reload`: Service configuration dobara load karti hai, agar application reload support karti ho.

Production mein reload aksar less disruptive hota hai, lekin har application reload support nahi karti.

## **3. Service fail hone par investigation**

Maan lo:

```
systemctl status nginx
```

Output:

```
Active: failed (Result: exit-code)
```

Ab immediately restart mat karo. Pehle evidence collect karo:

```
systemctl status nginx -l
journalctl -u nginx -n 100 --no-pager
journalctl -u nginx -b --no-pager
```

Configuration test:

```
sudo nginx -t
```

Port check:

```
sudo ss -lntp | grep ':80'
```

Process check:

```
ps aux | grep '[n]ginx'
```

Investigation ka objective:

1. Service start hui thi?
2. Kis point par fail hui?
3. Configuration invalid hai?
4. Port already occupied hai?
5. Dependency unavailable hai?
6. Permission ya resource issue hai?

## **4. systemd unit file internally kaise kaam karti hai?**

Service definitions generally yahan milti hain:

```
/etc/systemd/system/
/usr/lib/systemd/system/
/lib/systemd/system/
```

Inspect:

```
systemctl cat nginx
```

Example simplified unit:

```
[Unit]
Description=Example Application
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /opt/app/app.py
Restart=on-failure
RestartSec=5
User=appuser
WorkingDirectory=/opt/app

[Install]
WantedBy=multi-user.target
```

Samjho:

| Directive          | Purpose                                 |
| ------------------ | --------------------------------------- |
| `Description`      | Service ka description                  |
| `After`            | Startup ordering                        |
| `Type`             | systemd service startup behavior        |
| `ExecStart`        | Start command                           |
| `Restart`          | Restart policy                          |
| `RestartSec`       | Restart se pehle delay                  |
| `User`             | Kis user ke under run hogi              |
| `WorkingDirectory` | Process ka working directory            |
| `WantedBy`         | Enable hone par kis target se link hogi |

Important distinction:

`After=network.target` ka matlab ye nahi ki internet connectivity guaranteed hai. Ye primarily systemd startup ordering define karta hai.

### **Custom service ka configuration reload**

Agar unit file change karte ho:

```
sudo systemctl daemon-reload
```

Uske baad:

```
sudo systemctl restart example-app
```

`daemon-reload` systemd ko unit definitions dobara read karne ke liye bolta hai. Ye application ki apni configuration reload nahi karta.

## **5. Service restart loop**

Production scenario:

```
example-app.service
       |
       v
Starts
       |
       v
Crashes
       |
       v
systemd restarts
       |
       v
Crashes again
       |
       v
Restart loop
```

Check:

```
systemctl status example-app
journalctl -u example-app -n 100 --no-pager
```

Restart counter aur timestamps bhi inspect karo:

```
systemctl show example-app \
  -p NRestarts \
  -p ExecMainStatus \
  -p ExecMainCode \
  -p ActiveState \
  -p SubState
```

Possible root causes:

- Invalid application configuration
- Missing environment variable
- Database unavailable
- Permission denied
- Port already in use
- Application crash
- Memory exhaustion

**Senior approach:** Restart loop ko symptom samjho, root cause nahi.

## **6. Process hang vs process crash**

Dono different problems hain.

### **Case A: Process crash**

Process terminate ho gaya.

```
ps -ef | grep '[a]pp.py'
```

Process nahi milta, aur systemd status failed show kar sakta hai.

Investigate:

```
journalctl -u example-app
dmesg -T | tail -50
```

### **Case B: Process hang**

Process exist karta hai, lekin response nahi de raha.

```
ps -p PID -o pid,ppid,stat,%cpu,%mem,etime,cmd
```

Possible state:

- `R`: Running/runnable
- `S`: Interruptible sleep
- `D`: Uninterruptible sleep
- `Z`: Zombie
- `T`: Stopped

Thread-level investigation:

```
ps -L -p PID
top -H -p PID
```

Agar application hang hai, check karo ki:

- CPU continuously consume ho raha hai?
- Thread blocked hai?
- Disk I/O wait ho raha hai?
- Network/database response ka wait hai?
- Deadlock ho sakta hai?

## **7. CPU troubleshooting**

Scenario:

```
Production API latency: 12 seconds
Server CPU: 100%
```

First commands:

```
uptime
top
```

Top CPU processes:

```
ps -eo pid,ppid,stat,%cpu,%mem,etime,cmd \
  --sort=-%cpu | head -15
```

Process details:

```
ps -p PID -o pid,ppid,stat,%cpu,%mem,etime,cmd
```

Thread-level CPU:

```
top -H -p PID
```

Agar ek thread high CPU consume kar raha hai, poore process ke bajay thread-level investigation karo.

Useful command:

```
pidstat -u -p PID 1
```

`pidstat` available na ho toh `sysstat` package install karna pad sakta hai.

**Interpretation:**

| Observation              | Possible direction                        |
| ------------------------ | ----------------------------------------- |
| One process high CPU     | Application workload or loop              |
| One thread high CPU      | Thread-specific bottleneck                |
| High system CPU          | Kernel/system activity                    |
| High I/O wait            | Storage bottleneck investigate karo       |
| High load, low CPU usage | Blocked tasks / I/O wait investigate karo |

## **8. Memory troubleshooting**

Commands:

```
free -h
```

```
ps aux --sort=-%mem | head -15
```

```
ps -p PID -o pid,%mem,rss,vsz,cmd
```

Important:

- `RSS`: Process ke resident physical memory ka approximate amount.
- `VSZ`: Process ka virtual address space size.
- `%MEM`: Physical memory usage ka percentage.

Example:

```
PID    %MEM    RSS       VSZ
1234   25.0    2.0 GB    8.0 GB
```

VSZ 8 GB hone ka matlab ye nahi ki process ne 8 GB physical RAM consume kar li.

### **OOM investigation**

```
dmesg -T | grep -i -E 'oom|out of memory|killed process'
```

```
journalctl -k | grep -i -E 'oom|killed process'
```

Agar process OOM killer se terminate hua, logs mein evidence mil sakta hai.

Kubernetes mein bhi similar issue hota hai:

```
kubectl describe pod POD_NAME -n NAMESPACE
```

`Reason: OOMKilled` ko investigate karo. Container memory limit, actual usage aur application memory behavior check karo.

## **9. File descriptor exhaustion**

Ye production mein kaafi important issue hai.

Linux mein file descriptor (FD) ek process ke open resource ka handle hota hai.

Examples:

- Open files
- Network sockets
- Pipes
- Other file-like resources

Check process limits:

```
ulimit -n
```

Specific process:

```
cat /proc/PID/limits
```

Open FD count:

```
ls /proc/PID/fd | wc -l
```

FD details:

```
ls -l /proc/PID/fd
```

System error:

```
Too many open files
```

Possible reason:

Application bahut saare files/sockets open kar rahi hai aur close nahi kar rahi, ya configured FD limit hit ho gayi.

Investigate:

```
sudo lsof -p PID
```

`lsof` installed hona chahiye.

Important: Limit badhana hamesha solution nahi hota. Agar application file descriptors leak kar rahi hai, toh leak fix karna zaroori hai.

## **10. Signals and graceful shutdown**

Day 3 mein humne signals cover kiye the. Aaj unka production use samjho.

```
kill -TERM PID
```

Graceful termination request.

```
kill -KILL PID
```

Forceful termination.

```
kill -HUP PID
```

SIGHUP. Kuch applications ise configuration reload ke liye use karti hain, lekin behavior application-dependent hai.

Inspect signal support:

```
kill -l
```

### **systemd service stop hone par kya hota hai?**

Common default behavior mein systemd service ke main process ko `SIGTERM` bhejta hai, aur configured stop timeout ke baad remaining process ko forcefully terminate kar sakta hai.

Relevant settings:

```
[Service]
KillSignal=SIGTERM
TimeoutStopSec=30
```

Application ko graceful shutdown handle karna chahiye:

```
Receive SIGTERM
      |
      v
Stop accepting new requests
      |
      v
Finish in-flight requests
      |
      v
Close DB connections
      |
      v
Flush logs
      |
      v
Exit
```

Ye concept Kubernetes mein bhi important hai. Kubernetes container termination ke time graceful shutdown signal bhejta hai aur grace period ke baad process forcefully terminate ho sakta hai.

## **11. journalctl — production log investigation**

`journalctl` systemd journal logs read karne ke liye use hota hai.

Commands:

```
journalctl -b
```

Current boot logs.

```
journalctl -b -1
```

Previous boot logs, agar available hain.

```
journalctl -u nginx
```

Specific service logs.

```
journalctl -u nginx -f
```

Live logs.

```
journalctl -p err
```

Error priority and higher severity logs.

```
journalctl --since "1 hour ago"
```

Recent logs.

```
journalctl -u nginx --since "2026-11-14 14:00:00"
```

Specific time window.

Production tip: Incident ka exact time note karo. Us time ke aas-paas service logs, kernel logs aur application logs correlate karo.

## **12. systemd dependencies**

Suppose:

```
Application
   |
   v
Database service
```

Application ko database service ke baad start karna hai.

Unit file:

```
[Unit]
After=network.target
Wants=network-online.target
```

Yahan important distinction:

- `After=` startup ordering set karta hai.
- `Wants=` weak dependency add karta hai.
- `Requires=` stronger dependency define karta hai.

Lekin service startup ordering ka matlab ye nahi ki database application connections accept karne ke liye ready bhi hai.

Application ko retry logic aur connection handling implement karni chahiye.

## **13. Production incident — complete example**

Scenario:

```
Application: payment-api
Service: payment-api.service
Problem: API unavailable
```

Investigation sequence:

**Step 1 — Service status**

```
systemctl status payment-api -l
```

Question: Service active hai, failed hai, ya restart ho rahi hai?

**Step 2 — Recent logs**

```
journalctl -u payment-api -n 100 --no-pager
```

Question: Application kis error ke saath fail hui?

**Step 3 — Process**

```
pgrep -af payment-api
```

Question: Process running hai?

**Step 4 — Port**

```
sudo ss -lntp
```

Question: Application expected port par listen kar rahi hai?

**Step 5 — CPU**

```
ps aux --sort=-%cpu | head
```

Question: CPU bottleneck hai?

**Step 6 — Memory**

```
free -h
ps aux --sort=-%mem | head
```

Question: Memory pressure hai?

**Step 7 — Kernel logs**

```
dmesg -T | tail -100
```

Question: OOM, hardware, filesystem ya kernel-level error mila?

**Step 8 — Configuration**

```
systemctl cat payment-api
```

Question: Start command, user, environment aur working directory correct hain?

**Step 9 — Application logs**

Application ke configured log location ko inspect karo.

**Step 10 — Root cause**

Evidence ke basis par conclusion likho. Sirf service restart karke incident close mat karo.

# **14. Day 13 Practical Labs**

Aaj ke labs safe environment mein perform karna. Production server par service configurations ya process termination experiment mat karna.

### **Lab 1 — Process inspection**

```
ps -ef
ps aux
pstree -p
```

Identify:

- PID
- PPID
- User
- CPU usage
- Memory usage
- Command

### **Lab 2 — Process resource usage**

```
sleep 300 &
PID=$!

ps -p "$PID" -o pid,ppid,stat,%cpu,%mem,etime,cmd
cat /proc/$PID/status
```

Process terminate:

```
kill -TERM "$PID"
```

### **Lab 3 — systemd investigation**

```
systemctl --failed
systemctl list-units --type=service
systemctl status cron
```

Note: Ubuntu par service ka naam `cron` ho sakta hai; RHEL-based systems par `crond` mil sakta hai.

### **Lab 4 — Journal logs**

```
journalctl -b -n 50
journalctl -p err -b
journalctl -u cron -n 50
```

### **Lab 5 — Custom systemd service**

Ek test service create karo.

```
sudo mkdir -p /opt/day13
```

Script:

```
sudo nano /opt/day13/app.sh
```

Content:

```
#!/bin/bash

while true
do
    echo "Application running: $(date)"
    sleep 10
done
```

Permission:

```
sudo chmod +x /opt/day13/app.sh
```

Service file:

```
sudo nano /etc/systemd/system/day13-test.service
```

Content:

```
[Unit]
Description=Day 13 Test Application

[Service]
Type=simple
ExecStart=/opt/day13/app.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Start:

```
sudo systemctl daemon-reload
sudo systemctl start day13-test
```

Check:

```
systemctl status day13-test
journalctl -u day13-test -f
```

Stop:

```
sudo systemctl stop day13-test
```

Cleanup:

```
sudo rm /etc/systemd/system/day13-test.service
sudo systemctl daemon-reload
sudo rm -rf /opt/day13
```

### **Lab 6 — Restart behavior**

Test service ko temporarily crash karne ke liye script mein `while` loop ki jagah:

```
#!/bin/bash
echo "Application started"
exit 1
```

Observe:

```
systemctl status day13-test
systemctl show day13-test -p NRestarts
journalctl -u day13-test -n 50
```

Understand karo ki `Restart=on-failure` kya kar raha hai.

### **Lab 7 — File descriptor inspection**

```
sleep 300 &
PID=$!

ls -l /proc/$PID/fd
cat /proc/$PID/limits
```

Then:

```
kill "$PID"
```

### **Lab 8 — CPU and memory monitoring**

```
free -h
uptime
vmstat 1
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

Har command ka output explain karo.

# **15. Day 13 Interview Questions**

In questions ko interview mein verbally explain karne ki practice karo.

**Process and Service**

1. Process aur service mein kya difference hai?
2. systemd kya hai?
3. PID 1 ka role kya hai?
4. systemd unit file kya hoti hai?
5. `systemctl daemon-reload` kya karta hai?
6. `restart` aur `reload` mein difference?
7. `enable` aur `start` mein difference?
8. `After=` aur `Requires=` mein difference?
9. `Type=simple` kya hai?
10. `Restart=on-failure` kya karta hai?

**Troubleshooting**

11. Service failed ho toh investigation kaise karoge?
12. Service restart loop mein kyun ja sakti hai?
13. Process hang aur crash mein difference?
14. Process CPU 100% consume kar raha ho toh kya karoge?
15. Linux mein OOM Killer kya hai?
16. RSS aur VSZ mein difference?
17. File descriptor exhaustion kya hai?
18. `Too many open files` error kaise troubleshoot karoge?
19. `D` state process kya indicate karta hai?
20. Zombie process ko kaise investigate karoge?

**Signals and Logs**

21. SIGTERM aur SIGKILL mein difference?
22. Graceful shutdown kya hai?
23. systemd service stop hone par kya hota hai?
24. `journalctl -u` ka use?
25. Previous boot ke logs kaise check karoge?
26. `dmesg` kya show karta hai?
27. Process ke threads kaise inspect karoge?
28. `top -H` kya karta hai?
29. `pidstat` ka use kya hai?
30. Production service down ho toh tumhara investigation sequence kya hoga?

# **16. Senior Production Challenge**

Incident simulation

Tumhare production environment mein:

```
Service: payment-api
Server: EC2
Application Port: 8080
```

Users complain kar rahe hain:

```
Payment API is unavailable.
```

Tumhe ye observations milte hain:

```
systemctl status payment-api
Active: activating (auto-restart)
```

```
journalctl -u payment-api
Error: Too many open files
```

```
ps aux
payment-api CPU: 5%
Memory: 35%
```

Tumhara task:

1. Root cause explain karo.
2. Kaunse commands run karoge?
3. FD limit kaise investigate karoge?
4. Application FD leak aur insufficient limit mein difference kaise identify karoge?
5. Temporary recovery kaise karoge?
6. Permanent fix kya hoga?
7. Future mein monitoring kaise implement karoge?

Incident report:

```
# Payment API Restart Loop

## Problem

## Impact

## Symptoms

## Investigation

## Commands Used

## Root Cause

## Temporary Recovery

## Permanent Fix

## Prevention

## Lessons Learned
```

# **17. GitHub documentation**

Update your repository:

```
Devops-master-journey/
└── 01-Linux/
    ├── README.md
    ├── day-1-architecture.md
    ├── day-2-boot-process.md
    ├── day-3-processes.md
    ├── day-4-threads-memory.md
    ├── day-5-filesystem.md
    ├── day-6-disk-io.md
    ├── day-7-systemd-services.md
    └── incident-reports/
        ├── disk-full.md
        ├── high-io-latency.md
        └── service-restart-loop.md
```

## **Day 13 completion checklist**

**Your Day 13 progress**

# **0/10**

Process vs service explain kar sakta hoon

systemd unit file understand kar sakta hoon

Custom systemd service create aur remove kar sakta hoon

Restart loop troubleshoot kar sakta hoon

journalctl se service logs investigate kar sakta hoon

CPU aur memory bottleneck identify kar sakta hoon

File descriptor exhaustion investigate kar sakta hoon

Graceful shutdown explain kar sakta hoon

30 interview questions attempt kar liye

GitHub notes aur incident report update kar diye

**Next topic — Day 14: Linux Users, Groups, Permissions, Ownership, sudo, SUID, SGID, Sticky Bit, ACL and production permission troubleshooting.**

Meri recommendation: pehle Day 13 ke labs complete karo. Tum apne answers aur outputs bhejo; main senior DevOps interviewer ki tarah review karunga. Main kal ke liye ek fresh Day 13 troubleshooting exercise bhi bhej sakta hoon.
