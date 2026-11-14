# Day 12 — Linux Firewall: iptables, nftables, NAT & Connection Tracking

Day 11 tak tumne DNS tak complete flow dekha. Aaj hum **firewall ko deeply + practically** samjhenge.

Ye topic important hai because real DevOps me tumhe issues milenge:

```text
Application → Server
             ↓
          Firewall
             ↓
        Port blocked
```

Aur AWS/Kubernetes me isi concept ka connection milega:

```text
Linux Firewall
iptables/nftables
        ↓
AWS Security Group / NACL
        ↓
Kubernetes networking
        ↓
Pod-to-Pod / Service traffic
```

Aaj ka goal sirf commands yaad karna nahi hai. Goal hai:

> **Packet ko dekhkar predict karna ki firewall uske saath kya karega.**

---

# 1. Firewall kya hai?

Firewall ek security mechanism hai jo network traffic ko rules ke basis par:

```text
ALLOW
DROP
REJECT
```

kar sakta hai.

Example:

```text
Client
10.0.1.20
   |
   | TCP/22
   ↓
Server
10.0.1.50
   |
 Firewall
   |
   ↓
SSH service
```

Firewall rule:

```text
Allow TCP 22
```

to SSH connection allowed.

Agar:

```text
Drop TCP 22
```

to SSH traffic block.

---

# 2. Firewall exactly kya inspect karta hai?

Firewall rules traffic ke different attributes ko inspect kar sakte hain:

```text
Source IP
Destination IP
Protocol
Source port
Destination port
Interface
Connection state
```

Example:

```text
Source:      10.0.1.20
Destination: 10.0.1.50
Protocol:    TCP
Destination: 22
```

Rule:

```text
Allow TCP from 10.0.1.20 to port 22
```

---

# 3. DROP vs REJECT

Ye interview me bahut poocha jata hai.

## DROP

Packet silently discard.

```text
Client
  |
  | SYN
  ↓
Firewall
  X
```

Client generally timeout experience kar sakta hai.

---

## REJECT

Firewall explicitly response bhejta hai.

Conceptually:

```text
Client
  |
  | SYN
  ↓
Firewall
  |
  | rejection
  ↓
Client
```

Result usually much faster failure hota hai.

### Remember

```text
DROP   → silently discard
REJECT → actively reject
```

---

# 4. iptables kya hai?

`iptables` Linux firewall rules manage karne ka traditional interface/tool hai.

Check:

```bash
sudo iptables -L -n -v
```

Example:

```text
Chain INPUT
target     prot source      destination
ACCEPT     tcp  0.0.0.0/0   0.0.0.0/0 tcp dpt:22
```

Meaning:

```text
TCP destination port 22
→ ACCEPT
```

---

# 5. nftables kya hai?

`nftables` modern Linux packet filtering framework hai.

Command:

```bash
sudo nft list ruleset
```

Modern distributions me nftables underlying packet filtering framework ho sakta hai, aur `iptables` command compatibility layer ke through nftables backend use kar sakta hai.

Isliye production system par blindly assume mat karo:

> "iptables command hai = old iptables backend hi hai."

Check the actual system.

```bash
iptables --version
```

---

# 6. iptables vs nftables

High-level:

| iptables | nftables |
|---|---|
| Older interface/ecosystem | Modern Linux firewall framework |
| Widely encountered in older systems | Preferred modern framework |
| Many existing production systems use it | Cleaner rule management |
| Legacy compatibility remains important | Native modern design |

As a DevOps engineer:

> **Dono ko understand karo.**

Because production environments mixed ho sakte hain.

---

# 7. iptables tables

Traditional iptables has multiple tables.

Important:

```text
filter
nat
mangle
raw
security
```

For now focus on:

```text
filter
nat
```

---

# 8. Filter table

Filtering ka main purpose:

```text
ALLOW
DROP
REJECT
```

Commands:

```bash
sudo iptables -t filter -L -n -v
```

Actually default table `filter` hoti hai, so:

```bash
sudo iptables -L -n -v
```

enough hai.

---

# 9. Important chains

Filter table ke common chains:

```text
INPUT
OUTPUT
FORWARD
```

### INPUT

Traffic **local machine ke liye**.

```text
Internet
   ↓
Server
   ↓
INPUT
```

Example:

```text
SSH → Server
```

---

### OUTPUT

Traffic local machine se **bahar ja raha hai**.

```text
Server
  ↓
OUTPUT
  ↓
Internet
```

---

### FORWARD

Packet server ke through **pass ho raha hai**, but destination server khud nahi hai.

```text
Machine A
    ↓
 Firewall/Router
    ↓
Machine B
```

Forwarding case.

---

# 10. Most important distinction

Suppose:

```text
Client → Linux Server:22
```

Server khud destination hai.

Therefore:

```text
INPUT
```

Suppose:

```text
Linux Router → Backend Server
```

Linux router packet ko sirf forward kar raha hai.

Therefore:

```text
FORWARD
```

Suppose:

```text
Linux Server → Internet
```

Therefore:

```text
OUTPUT
```

---

# 11. Packet flow mental model

Incoming traffic:

```text
Network
   ↓
NIC
   ↓
Firewall processing
   ↓
INPUT
   ↓
Application
```

Outgoing:

```text
Application
   ↓
OUTPUT
   ↓
NIC
   ↓
Network
```

Forwarded:

```text
NIC
 ↓
FORWARD
 ↓
NIC
```

Actual Linux netfilter packet traversal has more hooks/tables than this simplified diagram, especially when NAT is involved. For Day 12, first master the three filter chains.

---

# 12. Read existing rules

Run:

```bash
sudo iptables -L -n -v --line-numbers
```

Example:

```text
num  pkts bytes target  prot source       destination
1    1000 80000 ACCEPT  tcp  0.0.0.0/0    0.0.0.0/0 tcp dpt:22
2     100 12000 DROP    tcp  0.0.0.0/0    0.0.0.0/0 tcp dpt:23
```

Important columns:

```text
num
pkts
bytes
target
prot
source
destination
```

`pkts` and `bytes` are especially useful during troubleshooting because they tell you whether traffic is matching the rule.

---

# 13. Rule order matters

Suppose:

```text
1. ACCEPT TCP 22
2. DROP all TCP
```

SSH:

```text
TCP/22
```

matches rule 1.

Therefore:

```text
ACCEPT
```

Now reverse:

```text
1. DROP all TCP
2. ACCEPT TCP 22
```

SSH matches rule 1 and gets dropped.

Therefore:

> **Rule ordering matters.**

This is one of the most important firewall concepts.

---

# 14. Default policy

Check:

```bash
sudo iptables -L -n
```

You may see:

```text
Chain INPUT (policy ACCEPT)
```

or:

```text
Chain INPUT (policy DROP)
```

Meaning if no rule matches, what happens?

```text
ACCEPT → allow
DROP   → drop
```

---

# 15. Dangerous mistake

Imagine you're connected through SSH.

You run:

```bash
sudo iptables -P INPUT DROP
```

without first allowing SSH.

You can potentially lock yourself out.

Production rule:

> **Never change firewall policy blindly on a remote production server.**

Always understand:

```text
Current rules
SSH access
Console/recovery access
Existing sessions
Rollback plan
```

before changing firewall rules.

---

# 16. Allow SSH example

Conceptually:

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

Meaning:

```text
-A INPUT
→ add rule to INPUT

-p tcp
→ TCP

--dport 22
→ destination port 22

-j ACCEPT
→ accept
```

But **do not blindly execute firewall changes on a remote production machine**.

Use a lab VM/container or controlled test environment.

---

# 17. Allow HTTP

Conceptually:

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
```

HTTPS:

```bash
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

---

# 18. Source-specific rule

Suppose only:

```text
10.0.1.20
```

should access SSH.

Rule:

```bash
sudo iptables -A INPUT \
  -p tcp \
  -s 10.0.1.20 \
  --dport 22 \
  -j ACCEPT
```

Meaning:

```text
Source IP = 10.0.1.20
Protocol = TCP
Destination port = 22
Action = ACCEPT
```

This is much safer than allowing SSH from everywhere when the operational requirement doesn't need it.

---

# 19. Stateful firewall

Now we reach an important senior-level concept.

Suppose:

```text
Client → Server
TCP/443
```

Client sends:

```text
SYN
```

Server responds:

```text
SYN-ACK
```

Client:

```text
ACK
```

A stateful firewall tracks the connection.

Linux connection tracking is commonly exposed through:

```text
conntrack
```

Conceptually:

```text
NEW
ESTABLISHED
RELATED
```

---

# 20. ESTABLISHED rule

A common firewall pattern:

```bash
-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

Meaning:

> Allow packets belonging to already established or related connections.

This is extremely common in real firewall configurations.

---

# 21. Why ESTABLISHED matters

Suppose server initiates:

```text
Server → Internet
```

The response comes back:

```text
Internet → Server
```

A stateful firewall can identify that the incoming packet belongs to an existing outbound connection.

Therefore you don't necessarily need to allow every arbitrary inbound ephemeral port from the internet.

Conceptually:

```text
Outbound connection
       ↓
Connection tracking
       ↓
Return traffic
       ↓
ESTABLISHED
       ↓
ALLOW
```

---

# 22. RELATED

`RELATED` is used for traffic associated with an existing connection in protocols/features where connection tracking can identify such relationships.

Think:

```text
Existing connection
      ↓
Related traffic
      ↓
RELATED
```

You don't need to memorize every protocol today.

Understand the concept.

---

# 23. Connection tracking

Linux can maintain state like:

```text
Source IP
Source port
Destination IP
Destination port
Protocol
Connection state
```

Example:

```text
10.0.1.20:45132
       ↓
10.0.2.50:443
```

Connection tracking can recognize the flow.

Useful command if installed:

```bash
sudo conntrack -L
```

You may need the `conntrack` package.

---

# 24. NAT

Now firewall + NAT.

NAT changes addressing information.

Common use:

```text
Private IP
   ↓
NAT
   ↓
Public IP
```

Example:

```text
10.0.1.20:45132
       ↓
NAT
       ↓
54.x.x.x:50000
```

The NAT device tracks the translation so return traffic can be mapped back.

---

# 25. SNAT

SNAT = **Source NAT**

Source address gets changed.

Example:

```text
10.0.1.20
    ↓
NAT
    ↓
54.x.x.x
```

The packet's source changes.

---

# 26. MASQUERADE

`MASQUERADE` is commonly used when the outgoing interface's IP can change dynamically.

Example conceptual rule:

```bash
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

This is common on Linux routers/gateways.

But don't execute it on your production server without understanding its routing role.

---

# 27. DNAT

DNAT = **Destination NAT**

Destination address gets changed.

Example:

```text
Public IP
   ↓
DNAT
   ↓
10.0.1.50
```

Common use:

```text
Internet
   ↓
Public server
   ↓
Port forwarding
   ↓
Internal server
```

---

# 28. Port forwarding

Example:

```text
Public:
54.x.x.x:8080

Internal:
10.0.1.50:80
```

DNAT can translate:

```text
54.x.x.x:8080
        ↓
10.0.1.50:80
```

This is commonly called port forwarding.

---

# 29. NAT vs Firewall

Don't mix these concepts.

### Firewall

Decides:

```text
Allow?
Drop?
Reject?
```

### NAT

Changes:

```text
Source/Destination IP
and potentially ports
```

They can operate together, but they solve different problems.

---

# 30. AWS Security Group connection

You already use AWS.

Think:

```text
Client
 ↓
AWS networking
 ↓
Security Group
 ↓
EC2 ENI
 ↓
Application
```

Security Group provides stateful traffic filtering.

Example:

```text
Inbound TCP 443
Source: 0.0.0.0/0
```

means:

```text
Internet → EC2 TCP/443
```

is permitted by the SG rule.

But that doesn't automatically mean the application is reachable.

You still need:

```text
Correct route
Correct subnet
Correct NACL
Correct SG
Application listening
Correct bind address
OS firewall if enabled
```

---

# 31. AWS troubleshooting example

Suppose:

```text
Browser
   ↓
ALB
   ↓
EC2
   ↓
Application :8080
```

Website gives timeout.

Don't just check SG.

Check:

```text
ALB listener
      ↓
Target group
      ↓
Target health
      ↓
Security Group
      ↓
NACL
      ↓
OS firewall
      ↓
ss -lntp
      ↓
Application
```

This layered thinking is what we are building throughout these days.

---

# 32. Kubernetes connection

In Kubernetes, firewall/network filtering can involve:

```text
iptables
nftables
IPVS
eBPF
CNI
NetworkPolicy
cloud networking
```

depending on the cluster/CNI/configuration.

For example, a Kubernetes `NetworkPolicy` can restrict:

```text
Pod A → Pod B
```

Later we'll study:

```text
Pod
 ↓
Service
 ↓
CNI
 ↓
NetworkPolicy
 ↓
Node networking
```

in much greater depth.

---

# 33. Practical Lab — Safe approach

Because firewall changes can lock you out, **first inspect**.

Run:

```bash
sudo iptables -L -n -v --line-numbers
```

Then:

```bash
sudo iptables -t nat -L -n -v --line-numbers
```

Then:

```bash
sudo nft list ruleset
```

Then:

```bash
iptables --version
```

Don't change rules yet.

---

# 34. Lab — Find listening services

```bash
sudo ss -lntup
```

Create a simple test server:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Then:

```bash
ss -lntp | grep 8080
```

Test:

```bash
curl http://127.0.0.1:8080
```

Understand:

```text
Application
    ↓
127.0.0.1:8080
    ↓
Local traffic
```

---

# 35. Lab — Test external accessibility

If you have a second Linux machine in your lab/VPC:

Machine A:

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

Machine B:

```bash
nc -vz <A-IP> 8080
```

Then:

```bash
curl http://<A-IP>:8080
```

This teaches you the difference between:

```text
Service listening
        ↓
Network reachable
        ↓
Port allowed
        ↓
Application responding
```

---

# 36. Packet capture

Use:

```bash
sudo tcpdump -i any port 8080
```

Then from another machine:

```bash
nc -vz <server-ip> 8080
```

Watch the packets.

You should understand:

```text
SYN
 ↓
SYN-ACK
 ↓
ACK
```

If firewall drops SYN:

```text
Client
  |
 SYN
  ↓
Firewall
  X
```

No successful handshake.

---

# 37. Troubleshooting methodology

Suppose:

```text
Client → Server:8080
```

timeout.

Don't randomly change firewall rules.

Use:

```text
1. Is server IP correct?
        ↓
2. Is route correct?
        ↓
3. Is server reachable?
        ↓
4. Is application listening?
        ↓
5. Is port reachable?
        ↓
6. Is firewall dropping traffic?
        ↓
7. Is application responding?
```

Commands:

```bash
ip route get <server-ip>
```

```bash
ping <server-ip>
```

```bash
ss -lntp | grep 8080
```

```bash
nc -vz <server-ip> 8080
```

```bash
sudo iptables -L -n -v --line-numbers
```

```bash
sudo tcpdump -i any port 8080
```

---

# 38. Three important failure patterns

### Pattern 1

```text
ss
↓
No service listening
```

Likely application/service problem.

---

### Pattern 2

```text
ss
↓
Service listening

tcpdump
↓
No incoming SYN
```

Likely issue before server:

```text
Route
Security Group
NACL
Network
```

or client-side issue.

---

### Pattern 3

```text
tcpdump
↓
SYN arrives

No SYN-ACK
```

Investigate:

```text
Firewall
Application
TCP stack
Listening/bind configuration
```

This is how you narrow down the failure domain.

---

# 39. Day 12 Interview Questions

Answer these without notes:

### Fundamentals

1. What is a firewall?
2. Why do we need a firewall?
3. What is packet filtering?
4. DROP vs REJECT?
5. What is iptables?
6. What is nftables?
7. iptables vs nftables?
8. What is netfilter?

### iptables

9. What is INPUT?
10. What is OUTPUT?
11. What is FORWARD?
12. Difference between INPUT and FORWARD?
13. What is a chain?
14. What is a rule?
15. What is a policy?
16. Why does rule order matter?
17. What does `-A` mean?
18. What does `-p tcp` mean?
19. What does `--dport` mean?
20. What does `-s` mean?
21. What does `-j ACCEPT` mean?

### Stateful networking

22. What is stateful firewalling?
23. What is connection tracking?
24. What is NEW?
25. What is ESTABLISHED?
26. What is RELATED?
27. Why is `ESTABLISHED,RELATED` commonly allowed?

### NAT

28. What is NAT?
29. What is SNAT?
30. What is DNAT?
31. What is MASQUERADE?
32. NAT vs firewall?
33. What is port forwarding?
34. Give a real-world use case for DNAT.

### Troubleshooting

35. Application is listening on port 8080 but client gets timeout. What do you check?
36. `ss` shows no listener. What does that tell you?
37. tcpdump sees no SYN. What could be wrong?
38. tcpdump sees SYN but no SYN-ACK. What do you investigate?
39. How can you check whether an iptables rule is receiving traffic?
40. Why is changing firewall rules on a remote production server dangerous?

### AWS/Kubernetes

41. Security Group vs Linux firewall?
42. Security Group vs NACL?
43. Why can SG allow traffic but application still be unreachable?
44. How can firewall concepts apply to Kubernetes?
45. What is the purpose of Kubernetes NetworkPolicy?

---

# 40. Day 12 Senior Challenge

Production scenario:

```text
Internet
   ↓
AWS ALB
   ↓
EC2
   ↓
Application :8080
```

Users report:

```text
Website timeout
```

You verify:

```text
ALB is running
Target is registered
EC2 is running
Application should be on 8080
```

Now create a **complete troubleshooting sequence**.

You should cover:

```text
1. ALB listener
2. Target group
3. Security Group
4. NACL
5. EC2 routing
6. OS firewall
7. Application listener
8. Bind address
9. tcpdump
10. Application logs
```

For every step write:

```text
Command/check
        ↓
What am I testing?
        ↓
What does success mean?
        ↓
What does failure mean?
```

This exercise is much more valuable than memorizing 50 firewall commands.

---

# 41. GitHub

Update your repository:

```text
Devops-master-journey/
└── 02-Networking/
    ├── day-1-networking-model.md
    ├── day-2-subnetting-cidr.md
    ├── day-3-routing-nat-firewall.md
    ├── day-4-dns.md
    └── day-5-linux-firewall.md
```

Add:

```text
02-Networking/
└── incident-reports/
    ├── application-db-timeout.md
    ├── dns-resolution-failure.md
    └── application-port-timeout.md
```

For `application-port-timeout.md`:

```text
# Application Port Timeout

## Problem

## Architecture

## Symptoms

## Investigation

## Commands

## Firewall Analysis

## Packet Capture

## Root Cause

## Fix

## Prevention

## Lessons Learned
```

---

# Day 12 — What you must actually know

By the end of today, you should be able to look at:

```text
Client
   ↓
Network
   ↓
Firewall
   ↓
Server
   ↓
Application
```

and reason:

```text
"Is packet reaching the server?"

        ↓

"Is the firewall allowing it?"

        ↓

"Is something listening on that port?"

        ↓

"Is the application bound to the correct interface?"

        ↓

"Is the TCP handshake completing?"

        ↓

"Is the application actually responding?"
```

That's the skill we're building—not just Linux command knowledge.

**Day 13:** we'll move into **Linux processes, signals, systemd/services, CPU/memory troubleshooting, process states, zombies/orphans, `ps`, `top`, `htop`, `kill`, `nice`, `renice`, `systemctl`, `journalctl` and production process troubleshooting.**
