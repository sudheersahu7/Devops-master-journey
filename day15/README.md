# **Day 15 — Linux Security Hardening, Capabilities, SELinux & AppArmor**

Aaj hum Linux security ko production DevOps/SRE perspective se samjhenge.

Day 14 mein humne padha tha ki Linux users, groups aur permissions ke through access control kaise karta hai. Aaj usse aage badhenge:

**Agar kisi process ko root access diye bina specific administrative kaam karwana ho, ya file permissions correct hone ke bawajood application access deny ho raha ho, toh troubleshoot kaise karoge?**

Ye topic Docker, Kubernetes, AWS EC2, Jenkins aur production Linux servers mein bahut important hai.

## **Aaj ka learning target**

1. Linux security hardening
2. Principle of Least Privilege
3. Linux capabilities
4. Root vs non-root containers
5. SELinux
6. AppArmor
7. Seccomp
8. Audit logs and security troubleshooting
9. Production security incident

## **1. Linux Security Hardening kya hai?**

Security hardening ka matlab hai server ke attack surface ko reduce karna.

Attack surface = server ke woh components, services, ports, users aur permissions jinhe attacker exploit karne ki koshish kar sakta hai.

Example: Tumhare EC2 server par ye services chal rahi hain:

```
systemctl --type=service --state=running
```

Agar server par unnecessary services chal rahi hain, toh unhe investigate karna chahiye.

Production server hardening ke main areas:

| Area         | Security objective                  |
| ------------ | ----------------------------------- |
| Users        | Unnecessary accounts remove/disable |
| Permissions  | Least privilege                     |
| SSH          | Secure remote access                |
| Firewall     | Restrict network access             |
| Services     | Disable unnecessary services        |
| Updates      | Security patches                    |
| Logs         | Monitor suspicious activity         |
| Kernel       | Restrict dangerous operations       |
| Applications | Non-root execution                  |

**Important:** Hardening ka matlab randomly services disable karna nahi hai. Pehle dependency aur impact samjho.

## **2. Principle of Least Privilege**

Ye security ka fundamental principle hai.

Kisi user, process ya application ko sirf utni permissions do jitni uske kaam ke liye zaroori hain.

Example:

Tumhare paas ek Python application hai jo port 8080 par run hoti hai.

Bad approach:

```
sudo python3 app.py
```

Isse application root privileges ke saath chalegi.

Better approach:

```
sudo useradd --system --no-create-home appuser
sudo -u appuser python3 app.py
```

Ab application `appuser` ke privileges ke under run hogi.

Verify:

```
ps aux | grep app.py
```

**Senior mindset:** Application compromise hone par attacker ko kitni privileges milengi? Ye question har production deployment mein poochna chahiye.

## **3. Linux Capabilities — Root privileges ko divide karna**

Linux mein traditional root user ke paas bahut saare administrative privileges hote hain.

Lekin har application ko complete root access ki zaroorat nahi hoti.

Linux capabilities root privileges ko smaller units mein divide karti hain.

Examples:

| Capability             | Purpose                                                                  |
| ---------------------- | ------------------------------------------------------------------------ |
| `CAP_NET_BIND_SERVICE` | 1024 se neeche privileged ports bind karna                               |
| `CAP_NET_ADMIN`        | Network interfaces/routes/firewall administration                        |
| `CAP_SYS_ADMIN`        | Broad system administration operations                                   |
| `CAP_CHOWN`            | File ownership change                                                    |
| `CAP_KILL`             | Permission checks ke kuch rules ke according processes ko signals bhejna |
| `CAP_DAC_OVERRIDE`     | Normal file permission checks bypass karna                               |

### **Capabilities inspect karna**

Current shell:

```
capsh --print
```

Process capabilities:

```
grep Cap /proc/1/status
```

Human-readable decoding:

```
capsh --decode=00000000a80425fb
```

Yahan hexadecimal value example hai. Apne process ki actual value use karna.

File capabilities:

```
getcap -r /usr/bin 2>/dev/null
```

Specific binary ko capability dena:

```
sudo setcap cap_net_bind_service=+ep /path/to/application
```

Inspect:

```
getcap /path/to/application
```

Remove:

```
sudo setcap -r /path/to/application
```

Iska use tab hota hai jab application ko privileged port bind karna ho, lekin root user ke under run nahi karna ho.

**Production warning:** Capability dene se pehle binary aur application behavior verify karo. `CAP_SYS_ADMIN` especially broad aur powerful hai.

## **4. Root vs Non-root Docker Containers**

DevOps engineers ke liye ye bahut important topic hai.

Default Docker container agar `USER` specify nahi karta, toh aam taur par process root ke roop mein run hota hai.

Example insecure Dockerfile:

```
FROM python:3.12
WORKDIR /app
COPY . .
CMD ["python", "app.py"]
```

Is image mein process default root user se run ho sakta hai.

Improved Dockerfile:

```
FROM python:3.12-slim

WORKDIR /app

RUN useradd --system --uid 10001 appuser

COPY --chown=appuser:appuser . /app

USER 10001

CMD ["python", "app.py"]
```

Container inspect:

```
docker run --rm myapp id
```

Expected:

```
uid=10001(appuser) gid=...
```

### **Docker security options**

```
docker run --rm \
  --user 10001:10001 \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  myapp
```

Meaning:

- `--user`: non-root UID/GID se run.
- `--cap-drop ALL`: Linux capabilities remove.
- `no-new-privileges`: process ko execution ke through additional privileges gain karne se rokta hai.

Agar application ko specific capability ki zaroorat ho, toh sirf required capability add karo:

```
--cap-add NET_BIND_SERVICE
```

### **Docker security inspection**

```
docker inspect myapp
docker top myapp
docker exec myapp id
```

**Important:** Non-root container mein writable directories aur mounted volumes ka ownership sahi hona chahiye. Warna application `Permission denied` de sakti hai.

## **5. SELinux — Mandatory Access Control**

Day 14 mein humne traditional Linux permissions padhi thi.

Ab maan lo:

```
File owner: nginx
File permissions: 755
Application user: nginx
```

Traditional permissions ke hisaab se access allowed hona chahiye.

Lekin application phir bhi access deny kar rahi hai.

Reason SELinux policy ho sakti hai.

SELinux = Security-Enhanced Linux.

Ye Mandatory Access Control (MAC) implement karta hai.

Traditional Linux permissions ko Discretionary Access Control (DAC) kaha jata hai.

Difference:

| DAC                                    | MAC                                             |
| -------------------------------------- | ----------------------------------------------- |
| Owner permissions define karta hai     | System security policy access control karti hai |
| chmod/chown important                  | Security labels and policies important          |
| Owner permissions change kar sakta hai | Normal owner policy bypass nahi kar sakta       |

### **SELinux modes**

```
getenforce
```

Possible output:

```
Enforcing
Permissive
Disabled
```

- Enforcing: Policy violations block hoti hain.
- Permissive: Violations log hoti hain, block nahi.
- Disabled: SELinux active nahi hota.

Detailed status:

```
sestatus
```

### **SELinux context**

```
ls -Z /var/www/html
```

Example:

```
system_u:object_r:httpd_sys_content_t:s0
```

Ismein:

- User
- Role
- Type
- Level

SELinux troubleshooting mein type enforcement bahut important hota hai.

### **SELinux logs**

```
sudo ausearch -m AVC -ts recent
```

Ya:

```
sudo journalctl -t setroubleshoot
```

SELinux denial ko investigate karne ke liye:

```
sudo sealert -a /var/log/audit/audit.log
```

`sealert` har distribution par installed nahi hota.

### **SELinux booleans**

Available booleans:

```
getsebool -a
```

Specific boolean:

```
getsebool httpd_can_network_connect
```

Temporary change:

```
sudo setsebool httpd_can_network_connect on
```

Persistent change:

```
sudo setsebool -P httpd_can_network_connect on
```

**Production rule:** SELinux ko disable karna first solution nahi hai. Pehle denial logs, labels aur policy investigate karo.

## **6. AppArmor — Linux Application Security**

AppArmor bhi Mandatory Access Control provide karta hai.

Ye application-specific profiles use karta hai.

Example: Nginx ko sirf required files read karne aur required network operations karne ki permission dena.

Check status:

```
sudo aa-status
```

Common modes:

- Enforce: Profile restrictions apply hoti hain.
- Complain: Violations log hoti hain, generally block nahi hoti.

Profiles location:

```
/etc/apparmor.d/
```

Profile list:

```
ls /etc/apparmor.d/
```

Logs:

```
sudo journalctl -k | grep -i apparmor
```

AppArmor mein application ko profile se associate kiya jata hai. Profile application ke permitted file paths, capabilities aur operations define karta hai.

SELinux vs AppArmor:

| SELinux                        | AppArmor                         |
| ------------------------------ | -------------------------------- |
| Label-based policy model       | Path/profile-based model         |
| Labels and types               | Application profiles             |
| RHEL-based systems mein common | Ubuntu-based systems mein common |
| Powerful fine-grained controls | Profile-oriented controls        |

Dono ka purpose application access ko restrict karna hai.

## **7. Seccomp — System Call Filtering**

Linux application kernel se interact karne ke liye system calls use karti hai.

Examples:

- `openat()`
- `read()`
- `write()`
- `socket()`
- `execve()`
- `mount()`

Seccomp process ke allowed system calls restrict kar sakta hai.

Docker mein:

```
docker run --security-opt seccomp=default.json myapp
```

Yahan `default.json` valid seccomp profile hona chahiye.

Docker default seccomp profile bhi provide karta hai.

Kubernetes example:

```
securityContext:
  seccompProfile:
    type: RuntimeDefault
```

Meaning: Container runtime ka default seccomp profile use hoga.

**Senior concept:** Capabilities Linux privileges restrict karti hain; Seccomp system calls restrict karta hai. Dono ek doosre ke alternatives nahi hain.

## **8. Linux Security Auditing**

Production mein sirf security configure karna enough nahi hai. Humein events investigate bhi karne hote hain.

### **Failed login attempts**

Distribution ke according logs alag ho sakte hain:

```
sudo journalctl -u ssh -n 100
```

RHEL systems par:

```
sudo journalctl -u sshd -n 100
```

Traditional auth logs:

```
sudo tail -f /var/log/auth.log
```

RHEL-based systems:

```
sudo tail -f /var/log/secure
```

### **Listening ports inspect karo**

```
sudo ss -tulpn
```

### **SUID binaries identify karo**

```
sudo find / -type f -perm -4000 2>/dev/null
```

### **World-writable files identify karo**

```
sudo find / -xdev -type f -perm -0002 2>/dev/null
```

Ye investigation commands hain. Har result vulnerability nahi hota. Pehle ownership, package origin aur operational requirement verify karo.

### **Security updates**

Ubuntu:

```
sudo apt update
apt list --upgradable
```

RHEL-based:

```
sudo dnf check-update
```

Production mein patching se pehle maintenance window, compatibility aur rollback plan define karo.

## **9. Kubernetes Security Context**

Ab Linux security concepts ko Kubernetes se connect karte hain.

Example:

```
apiVersion: v1
kind: Pod
metadata:
  name: secure-app
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: app
      image: nginx:stable
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

Important fields:

| Field                      | Purpose                                      |
| -------------------------- | -------------------------------------------- |
| `runAsNonRoot`             | Root user ke roop mein run hone se prevent   |
| `runAsUser`                | Process UID                                  |
| `runAsGroup`               | Process primary GID                          |
| `allowPrivilegeEscalation` | Additional privileges gain karne ko restrict |
| `readOnlyRootFilesystem`   | Container root filesystem read-only          |
| `capabilities.drop`        | Unnecessary Linux capabilities remove        |
| `seccompProfile`           | System calls restrict                        |

Note: Ye example security configuration demonstrate karta hai. Nginx image ke required writable paths, PID files, cache directories aur port behavior ko validate kiye bina ise production mein deploy mat karna.

## **10. Practical Labs**

Hands-on practice

Saare labs test VM ya disposable environment par karo. Production machine par security policies change mat karna.

### **Lab 1 — Non-root user**

```
sudo useradd --system --no-create-home labapp

id labapp

sudo -u labapp whoami
sudo -u labapp id
```

Observe karo ki process kis UID se run ho raha hai.

### **Lab 2 — Capabilities**

```
capsh --print
getcap -r /usr/bin 2>/dev/null
```

Find karo:

- Current shell ke paas kaunsi capabilities hain?
- `CAP_NET_BIND_SERVICE` ka purpose kya hai?
- `CAP_SYS_ADMIN` ko risky kyun maana jata hai?

### **Lab 3 — Docker non-root**

Dockerfile:

```
FROM python:3.12-slim

RUN useradd -u 10001 -m appuser

WORKDIR /app

COPY --chown=10001:10001 . /app

USER 10001

CMD ["python3", "--version"]
```

Build:

```
docker build -t day15-secure .
```

Run:

```
docker run --rm day15-secure
```

Container user verify karo.

### **Lab 4 — SELinux status**

RHEL-based test VM:

```
getenforce
sestatus
ls -Z /etc
```

Ubuntu par SELinux installed ya enabled hona guaranteed nahi hai. Agar available nahi hai toh lab skip karo; SELinux install ya enable karne ke liye production server use mat karo.

### **Lab 5 — AppArmor status**

Ubuntu:

```
sudo aa-status
ls /etc/apparmor.d/
```

Check karo kaunse profiles enforce mode mein hain.

### **Lab 6 — Seccomp**

Kubernetes environment mein:

```
kubectl get pod secure-app -o yaml
```

Verify:

```
seccompProfile:
  type: RuntimeDefault
```

## **11. Production Incident — Compromised Application Container**

Senior-level incident challenge

Tumhare production EKS cluster mein ek application container suspicious network activity generate kar raha hai.

Investigation mein ye mila:

```
Container runs as: root
allowPrivilegeEscalation: true
Capabilities: ALL
readOnlyRootFilesystem: false
Seccomp: Unconfined
```

Application ko actually sirf:

- HTTP requests serve karni hain.
- Application logs write karne hain.
- Internal API se communicate karna hai.

### **Tumhara task**

1. Kaunse security risks tumhe dikh rahe hain?
2. Container ko non-root kaise run karoge?
3. Capabilities kaise restrict karoge?
4. `allowPrivilegeEscalation` ko false kyun karoge?
5. Seccomp `RuntimeDefault` ka kya benefit hai?
6. Read-only root filesystem enable karne ke liye kya changes karoge?
7. Agar attacker container ke andar compromise ho jaye toh blast radius kaise reduce karoge?

Ek secure Kubernetes `securityContext` YAML likho.

## **12. Interview Questions**

**Linux Security**

1. Linux hardening kya hai?
2. Least Privilege principle kya hai?
3. Root aur non-root process mein kya difference hai?
4. Linux capabilities kya hoti hain?
5. `CAP_NET_BIND_SERVICE` ka use kya hai?
6. `CAP_SYS_ADMIN` dangerous kyun hai?
7. SELinux aur AppArmor mein kya difference hai?
8. DAC aur MAC kya hain?
9. SELinux Enforcing aur Permissive modes kya hain?
10. SELinux AVC denial kaise troubleshoot karoge?

**Containers and Kubernetes**\
11\. Docker container default root kyun run ho sakta hai?\
12\. Dockerfile mein `USER` ka use kya hai?\
13\. `--cap-drop ALL` kya karta hai?\
14\. `no-new-privileges` kya hai?\
15\. Seccomp kya karta hai?\
16\. Kubernetes `runAsNonRoot` ka use kya hai?\
17\. `readOnlyRootFilesystem` kya hai?\
18\. `allowPrivilegeEscalation: false` ka purpose kya hai?\
19\. Kubernetes `RuntimeDefault` seccomp profile kya hai?\
20\. Container security aur host security ka relation kya hai?

**Production scenarios**\
21\. Application ko root ke bina port 80 bind karna hai. Kaise solve karoge?\
22\. Linux file permissions correct hain, phir bhi SELinux access deny kar raha hai. Kaise investigate karoge?\
23\. Container root user ke roop mein chal raha hai. Security risk kya hai?\
24\. Pod non-root user ke saath start nahi ho raha. Kaise troubleshoot karoge?\
25\. Compromised container ka blast radius kaise reduce karoge?

## **13. GitHub Documentation**

Apne `Devops-master-journey` repository mein:

```
01-Linux/
├── day-9-linux-security-hardening.md
└── incident-reports/
    └── compromised-container-security.md
```

Notes mein commands, lab outputs, findings aur incident RCA add karna.

## **14. Day 15 Completion Checklist**

**Day 15 progress**

### **0/10**

Least Privilege principle samjha

Non-root Linux user se process run kiya

Linux capabilities inspect ki

Docker non-root image build ki

SELinux modes aur contexts samjhe

AppArmor profiles inspect kiye

Seccomp ka role samjha

Kubernetes securityContext likha

Production incident ka secure solution banaya

GitHub notes aur incident report save ki

## **15. Test — mujhe ye 5 answers do**

1. Linux capabilities ki zaroorat kyun padi jab root user already available hai?
2. SELinux aur normal Linux permissions mein kya difference hai?
3. Docker container ko `--cap-drop ALL` dene ka benefit aur possible drawback kya hai?
4. Seccomp aur Linux capabilities mein kya difference hai?
5. Agar Kubernetes application ko root user ke bina chalana hai aur volume par write permission bhi chahiye, toh tum kaise design karoge?

**Next Day 16:** Linux SSH Security, SSH Key Authentication, SSH Hardening, Fail2ban, PAM aur secure server access.

Aaj ka focus commands yaad karna nahi hai. Har security control ke liye ye samajhna hai: *ye kis attack ko rokta hai, kya break kar sakta hai, aur production mein verify kaise karenge?*
