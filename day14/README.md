# **Day 14 — Linux Users, Groups, Permissions & Access Control**

Aaj hum Linux ka ek bahut important production topic padhenge: **kaun user kisi file ya directory ko access, read, modify ya execute kar sakta hai — aur kyun?**

DevOps mein ye topic directly kaam aata hai:

- Application `Permission denied` error de rahi ho.
- Docker container mein application wrong user se run ho rahi ho.
- Kubernetes pod ko mounted volume par write permission nahi mil rahi ho.
- Nginx ya Jenkins kisi file ko access nahi kar paa raha ho.
- Security audit mein unnecessary root access mil raha ho.

**Aaj ka target:** Linux permissions ko sirf commands se nahi, internally samajhna aur production issue troubleshoot karna.

## **1. Linux user aur group kya hote hain?**

Linux multi-user operating system hai. Ek hi server par multiple users aur services chal sakti hain.

Har process kisi user ki identity ke under execute hota hai.

Example:

```
ps aux
```

Output:

```
USER       PID  %CPU  COMMAND
root         1   0.0  /sbin/init
www-data   850   0.1  nginx
jenkins   1200   0.5  java
ubuntu    1500   0.0  bash
```

Yahan:

- `root`: administrative user.
- `www-data`: Nginx service user.
- `jenkins`: Jenkins service user.
- `ubuntu`: normal login user.

**Important:** Linux permission checking mein username se zyada UID aur GID important hote hain.

Check karo:

```
id
id root
id www-data
```

Example output:

```
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)
```

- UID = User ID
- GID = Primary Group ID
- Supplementary groups = additional groups jinka user member hai.

System internally numeric UID/GID ke basis par ownership aur permissions check karta hai.

## **2. Linux users ke types**

| User type       | Purpose                               |
| --------------- | ------------------------------------- |
| Root            | Full administrative privileges        |
| Regular user    | Human login and daily operations      |
| System user     | Services and applications             |
| Service account | Jenkins, Nginx, application processes |

User database:

```
cat /etc/passwd
```

Example:

```
ubuntu:x:1000:1000:Ubuntu:/home/ubuntu:/bin/bash
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
```

Format:

```
username:password_placeholder:UID:GID:comment:home:shell
```

Password hashes normally `/etc/shadow` mein stored hote hain. Is file ko casually expose nahi karna chahiye.

```
sudo cat /etc/shadow
```

Normal users ko iska access nahi hota.

## **3. User create, modify aur delete karna**

Commands:

```
sudo useradd -m devops
sudo passwd devops
id devops
```

`-m` home directory create karta hai.

Ubuntu par interactive user creation ke liye:

```
sudo adduser devops
```

User modify:

```
sudo usermod -s /bin/bash devops
```

User delete:

```
sudo userdel devops
```

Home directory ke saath delete:

```
sudo userdel -r devops
```

Production warning: `userdel -r` se pehle user ke running processes, owned files aur service dependencies check karo.

## **4. Groups kya hain?**

Group ek collection hai jisse multiple users ko common permissions di ja sakti hain.

Example: `developers` group ke members ko ek shared project directory par access dena.

```
sudo groupadd developers
sudo usermod -aG developers ubuntu
```

**Important:** `-aG` ka use karo. Sirf `-G` existing supplementary groups ko replace kar sakta hai.

Verify:

```
id ubuntu
groups ubuntu
getent group developers
```

Current shell mein new group membership reflect karne ke liye logout/login karo, ya lab mein:

```
newgrp developers
```

User ko group se remove karne ka example:

```
sudo gpasswd -d ubuntu developers
```

## **5. Linux file permissions — r, w, x**

Command:

```
ls -l
```

Example:

```
-rwxr-x--- 1 ubuntu developers 1200 Nov 14 10:00 deploy.sh
```

Permission string:

```
- rwx r-x ---
  |   |   |
  |   |   └── Others
  |   └────── Group
  └────────── Owner
```

First character file type batata hai:

- `-` = regular file
- `d` = directory
- `l` = symbolic link

Permissions:

| Permission | Regular file        | Directory                                              |
| ---------- | ------------------- | ------------------------------------------------------ |
| `r`        | Read file content   | List directory entries                                 |
| `w`        | Modify file content | Create/delete/rename entries (subject to other checks) |
| `x`        | Execute file        | Traverse/access directory                              |

**Directory ka&#x20;**`x`**&#x20;bahut important hai.** Kisi directory mein file read karne ke liye generally us directory par traverse permission bhi chahiye.

Example:

```
chmod 750 deploy.sh
```

Iska meaning:

- Owner: `rwx`
- Group: `r-x`
- Others: `---`

## **6. Numeric permissions — chmod**

Linux permissions ka numeric representation:

| Permission    | Value |
| ------------- | ----- |
| Read (`r`)    | 4     |
| Write (`w`)   | 2     |
| Execute (`x`) | 1     |

Values add hoti hain:

- `7 = 4+2+1 = rwx`
- `6 = 4+2 = rw-`
- `5 = 4+1 = r-x`
- `4 = r--`
- `0 = ---`

Examples:

```
chmod 755 script.sh
chmod 644 config.yaml
chmod 700 private.sh
chmod 750 deploy.sh
```

Typical meanings:

| Mode | Owner | Group | Others |
| ---- | ----- | ----- | ------ |
| 755  | rwx   | r-x   | r-x    |
| 644  | rw-   | r--   | r--    |
| 700  | rwx   | ---   | ---    |
| 750  | rwx   | r-x   | ---    |
| 600  | rw-   | ---   | ---    |

Symbolic permissions:

```
chmod u+x deploy.sh
chmod g-w config.yaml
chmod o-r secret.txt
chmod u=rw,g=r,o= file.txt
```

- `u` = owner
- `g` = group
- `o` = others
- `a` = all

Recursive permissions:

```
chmod -R 750 /opt/myapp
```

Production warning: `chmod -R 777` kabhi blanket fix mat banana. Isse unnecessary access mil sakta hai aur security risk badhta hai.

## **7. Ownership — chown and chgrp**

File ka owner aur group check:

```
ls -l
stat deploy.sh
```

Owner change:

```
sudo chown ubuntu deploy.sh
```

Owner aur group dono:

```
sudo chown ubuntu:developers deploy.sh
```

Sirf group change:

```
sudo chgrp developers deploy.sh
```

Recursive ownership:

```
sudo chown -R ubuntu:developers /opt/myapp
```

`chown -R` bhi carefully use karna. Application ke system-owned directories ko galat owner dene se service fail ho sakti hai.

## **8. SUID, SGID aur Sticky Bit**

Ye advanced permissions hain. Production Linux mein samajhna important hai.

### **SUID — Set User ID**

Executable file par SUID set hone par process executable file ke owner ki effective UID ke under run hota hai, subject to filesystem and execution rules.

Example:

```
ls -l /usr/bin/passwd
```

Typical output:

```
-rwsr-xr-x
```

Owner execute position mein `s` SUID indicate karta hai.

Set:

```
sudo chmod u+s file
```

Remove:

```
sudo chmod u-s file
```

SUID executable security-sensitive ho sakta hai. Unknown binaries par SUID set mat karo.

### **SGID — Set Group ID**

Executable file par SGID set hone par process executable file ke group ki effective GID use karta hai.

Directory par SGID ka useful behavior alag hai: us directory mein create hone wali files/subdirectories parent directory ka group inherit karti hain.

Example:

```
sudo mkdir -p /opt/team
sudo chgrp developers /opt/team
sudo chmod 2775 /opt/team
```

Ab directory listing mein group execute position par `s` dikhega:

```
drwxrwsr-x
```

Team shared directories mein ye kaafi useful hai.

### **Sticky Bit**

Shared writable directory mein sticky bit ensure karta hai ki normal users generally sirf apni files delete/rename kar saken, chahe directory writable ho.

Example:

```
ls -ld /tmp
```

Typical:

```
drwxrwxrwt
```

Set:

```
sudo chmod +t /opt/shared
```

Remove:

```
sudo chmod -t /opt/shared
```

Note: Directory permissions, file ownership, ACLs aur privileged capabilities milkar actual access decide karte hain; ek permission bit ko alag se dekhna sufficient nahi hota.

## **9. ACL — Access Control Lists**

Ab maan lo:

- Owner: `ubuntu`
- Group: `developers`
- Others: no access
- Lekin ek additional user `tester` ko bhi read access dena hai.

Traditional permissions mein additional individual user ko directly specify nahi kar sakte. ACL isi problem ko solve karta hai.

Check ACL:

```
getfacl deploy.sh
```

Specific user ko read access:

```
sudo setfacl -m u:tester:r deploy.sh
```

Specific group ko read/write:

```
sudo setfacl -m g:developers:rw deploy.sh
```

ACL remove:

```
sudo setfacl -x u:tester deploy.sh
```

All extended ACL entries remove:

```
sudo setfacl -b deploy.sh
```

Default ACL directory par:

```
sudo setfacl -m d:g:developers:rwx /opt/team
```

Isse directory ke andar newly created items ke liye default ACL inheritance configure hota hai. Actual effective access ko `getfacl` se verify karna zaroori hai.

**ACL mask:** ACL mein `mask` named users/groups ki effective permissions ko limit kar sakta hai. Isliye `getfacl` mein `effective:` entry ko ignore mat karna.

## **10. sudo — Controlled administrative access**

Root user ke roop mein har command chalana safe practice nahi hai.

`sudo` authorized user ko controlled administrative command run karne deta hai.

Check:

```
sudo -l
```

Sudo configuration:

```
sudo visudo
```

Sudoers files:

```
/etc/sudoers
/etc/sudoers.d/
```

Example sudoers entry:

```
devops ALL=(ALL:ALL) /usr/bin/systemctl status nginx
```

Is example mein `devops` ko specified command ke liye permission milti hai. Real paths `command -v systemctl` se verify karo.

Best practice:

- Least privilege follow karo.
- `NOPASSWD: ALL` avoid karo.
- Direct sudoers file ko editor se modify mat karo; `visudo` use karo.
- User ko sudo group mein add karne se broad privileges mil sakte hain.

## **11. Linux permission check internally kaise hota hai?**

Jab koi process file access karne ki koshish karta hai, Linux kernel broadly ye check karta hai:

1. Process ki credentials: effective UID, primary GID aur supplementary groups.
2. File/directory ka owner UID aur group GID.
3. Traditional permissions aur applicable ACL entries.
4. Requested operation: read, write, execute ya directory traversal.
5. Additional security controls, jaise SELinux/AppArmor, bhi access deny kar sakte hain.

Example:

```
ls -l /opt/myapp/config.yaml
id jenkins
namei -l /opt/myapp/config.yaml
getfacl /opt/myapp/config.yaml
```

`namei -l` particularly useful hai, kyunki ye path ke har directory component ki permissions dikhata hai.

Maan lo file ki permission `644` hai, lekin parent directory par user ke paas execute (`x`) permission nahi hai. Tab bhi file access fail ho sakta hai.

**Senior troubleshooting rule:** Sirf file ki permission mat dekho; complete path ki permissions check karo.

## **12. Production mein common permission errors**

| Error                       | Possible cause                            | Investigation               |
| --------------------------- | ----------------------------------------- | --------------------------- |
| `Permission denied`         | Missing read/write/execute permission     | `ls -l`, `namei -l`         |
| `Operation not permitted`   | Ownership/capability/security restriction | `id`, `getfacl`, audit logs |
| `Read-only file system`     | Filesystem mounted read-only              | `findmnt`, `dmesg`          |
| `No such file or directory` | Missing file or path component            | `ls`, `namei -l`            |
| Application cannot write    | Wrong service user or directory ownership | `ps`, `id`, `stat`          |

Docker/Kubernetes mein bhi ye problem aa sakti hai:

- Container non-root user se run ho raha hai.
- Mounted volume ka owner container UID se match nahi karta.
- Kubernetes `securityContext` mein `runAsUser`, `runAsGroup` ya `fsGroup` configured hai.
- NFS/EFS par server-side ownership ya permission behavior alag ho sakta hai.

Example Kubernetes security context:

```
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 2000
```

`fsGroup` supported volume types par group access manage karne mein help karta hai; har storage driver aur volume type par behavior identical nahi hota.

## **13. Practical Lab — Commands khud run karo**

Labs apne Linux test VM, WSL ya safe development machine par karo. Production server par users, sudoers ya permissions change mat karna.

### **Lab 1: User aur group create karo**

```
sudo groupadd devteam
sudo useradd -m developer1
sudo useradd -m developer2

sudo usermod -aG devteam developer1
sudo usermod -aG devteam developer2

id developer1
id developer2
getent group devteam
```

Verify karo ki dono users `devteam` group mein hain.

### **Lab 2: Shared directory banao**

```
sudo mkdir -p /opt/devteam
sudo chown root:devteam /opt/devteam
sudo chmod 2770 /opt/devteam

ls -ld /opt/devteam
```

Expected permission:

```
drwxrws---
```

Ab group member ke roop mein file create karke uska group check karo.

```
sudo -u developer1 touch /opt/devteam/test.txt
ls -l /opt/devteam/
```

Observe karo ki file ka group `devteam` inherit hota hai ya nahi.

### **Lab 3: chmod aur chown**

```
sudo touch /opt/devteam/deploy.sh
sudo chown developer1:devteam /opt/devteam/deploy.sh
sudo chmod 750 /opt/devteam/deploy.sh

ls -l /opt/devteam/deploy.sh
stat /opt/devteam/deploy.sh
```

Ab explain karo ki developer1, devteam ka member aur other user kya kar sakta hai.

### **Lab 4: ACL**

```
sudo useradd -m tester
sudo setfacl -m u:tester:r /opt/devteam/deploy.sh

getfacl /opt/devteam/deploy.sh
```

Tester ke roop mein read test karo:

```
sudo -u tester cat /opt/devteam/deploy.sh
```

Ab ACL remove karke dobara test karo:

```
sudo setfacl -x u:tester /opt/devteam/deploy.sh
getfacl /opt/devteam/deploy.sh
```

### **Lab 5: Sticky bit**

```
sudo mkdir -p /opt/shared
sudo chmod 1777 /opt/shared

sudo -u developer1 touch /opt/shared/file1
sudo -u developer2 touch /opt/shared/file2

ls -ld /opt/shared
ls -l /opt/shared
```

Developer1 se developer2 ki file delete karne ki koshish karo:

```
sudo -u developer1 rm /opt/shared/file2
```

Sticky bit ke kaaran normal user ko doosre user ki file delete karne se roka jaana chahiye.

### **Lab 6: SUID, SGID aur special bits identify karo**

```
find /usr/bin -perm -4000 -type f 2>/dev/null
find /usr/bin -perm -2000 -type f 2>/dev/null
find / -type d -perm -1000 2>/dev/null
```

Ye commands respectively SUID files, SGID files aur sticky-bit directories search karti hain. Output ko modify mat karna.

### **Lab 7: Permission troubleshooting**

```
namei -l /opt/devteam/deploy.sh
getfacl /opt/devteam/deploy.sh
id developer1
```

Har command se kya information milti hai, apne notes mein likho.

## **14. Production Incident — Application Permission Denied**

Senior-level troubleshooting scenario

Tumhare production Kubernetes application ka deployment successful hai, lekin application startup par ye error aa raha hai:

```
PermissionError: [Errno 13] Permission denied:
'/app/logs/application.log'
```

Container ke andar:

```
Application user: 10001
Log directory owner: root
Log directory permissions: 755
```

Application ko `/app/logs/application.log` mein write karna hai.

**Tumhara investigation:**

1. Application kis UID ke under run ho rahi hai?
2. Directory ka owner aur group kya hai?
3. `755` permission mein application user write kyun nahi kar sakta?
4. Dockerfile mein `USER` instruction ka kya role hai?
5. Kubernetes mein `runAsUser` aur `fsGroup` ka kya role hai?
6. Production mein `chmod 777` lagana correct solution kyun nahi hai?

Possible investigation commands:

```
id
whoami
ls -ld /app /app/logs
stat /app/logs
namei -l /app/logs/application.log
```

Permanent fix application ke security model aur volume ownership ke according choose karna hai. Blindly root user ya `777` permission use mat karna.

## **15. Interview Questions**

In questions ke answers apne words mein prepare karo:

**Fundamentals**

1. Linux UID aur GID kya hain?
2. `/etc/passwd` aur `/etc/shadow` mein kya difference hai?
3. Primary group aur supplementary group kya hote hain?
4. `chmod 755` ka meaning kya hai?
5. File aur directory ke `r`, `w`, `x` mein kya difference hai?
6. `chown` aur `chgrp` mein kya difference hai?
7. `chmod -R` ka risk kya hai?
8. `usermod -aG` mein `-a` kyun important hai?

**Advanced**\
9\. SUID kya hai?\
10\. SGID file aur SGID directory ka behavior kaise alag hai?\
11\. Sticky bit kya karta hai?\
12\. ACL traditional permissions se kaise different hai?\
13\. ACL mask kya hota hai?\
14\. `getfacl` aur `setfacl` ka use kya hai?\
15\. `sudo` aur `su` mein kya difference hai?\
16\. `visudo` kyun use karte hain?\
17\. Linux permission checking mein effective UID kya role play karta hai?\
18\. `namei -l` troubleshooting mein kaise help karta hai?

**DevOps / Production**\
19\. Jenkins ko deployment directory mein permission denied aa raha hai. Kaise troubleshoot karoge?\
20\. Docker container root ke bina run ho raha hai, lekin mounted volume writable nahi hai. Kya investigate karoge?\
21\. Kubernetes pod mein `Permission denied` aa raha hai. `securityContext` kaise help karta hai?\
22\. Shared deployment directory mein SGID kyun useful hai?\
23\. `chmod 777` dangerous kyun hai?\
24\. Application process ko file access hai, lekin shell user ko nahi. Aisa kyun ho sakta hai?\
25\. `df` aur `ls -l` se permission issue solve na ho, toh aur kya check karoge?

## **16. Day 14 — GitHub documentation**

Apne repository `Devops-master-journey` mein ye files maintain karo:

```
01-Linux/
├── day-8-users-groups-permissions.md
└── incident-reports/
    └── application-permission-denied.md
```

Notes mein ye topics cover hone chahiye:

- Users, groups, UID/GID
- chmod, chown, chgrp
- SUID, SGID, Sticky Bit
- ACL and ACL mask
- sudo and least privilege
- Production permission troubleshooting

## **17. Day 14 completion checklist**

**Day 14 progress**

### **0/10**

Users aur groups create karke verify kiya

UID, GID aur supplementary groups samjhe

chmod numeric aur symbolic practice kiya

chown aur chgrp practice kiya

SUID, SGID aur Sticky Bit identify kiya

ACL create, inspect aur remove kiya

sudo aur visudo samjha

namei -l se directory permissions investigate ki

Production Permission Denied scenario solve kiya

GitHub par notes aur incident report save ki

## **18. Your test — answer these 5 questions**

Answers apne words mein dena. Commands ratne ki jagah reasoning explain karna.

1. `chmod 750 app.sh` mein owner, group aur others ko kya permissions milengi?
2. Directory par SGID bit lagane se kya benefit hota hai?
3. File permission `644` hone ke baad bhi application ko `Permission denied` kyun mil sakta hai?
4. `chmod 777` production mein dangerous kyun hai?
5. Kubernetes container UID `10001` se run ho raha hai aur mounted volume root-owned hai. Tum kaise troubleshoot aur fix karoge?

**Next:** Tumhare answers check karke Day 14 ka production troubleshooting test karwaunga. Uske baad Day 15 mein Linux security hardening, capabilities, SELinux aur AppArmor padhenge.
