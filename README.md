# Pot of Greed | AWS Honeypot Project 🍯

This was honestly one of the most interesting cybersecurity projects I've done so far. I called the project **Pot of Greed** after the Yu-Gi-Oh! card — if you know, you know 😂.

I wanted to move away from just learning about cyber attacks in a controlled lab and actually see what happens when a server is exposed to the internet. The idea was to deploy a honeypot on AWS, make it look like a machine running services that people might target, and watch the connections and logs come in.

A honeypot is essentially a decoy. Instead of giving someone access to a real service, it imitates that service and records their interactions. For this project I used [T-Pot](https://github.com/telekom-security/tpotce), an open-source platform that brings several different honeypots and monitoring tools together.

I started with [this honeypot guide by ecojumper30](https://medium.com/@ecojumper30/creating-a-honeypot-f2b4cc33385a) as a starting point, then worked through the deployment, security configuration and testing in my own AWS lab. There were a few mistakes along the way, which I've included at the end because they were probably some of the most useful parts of the project.

**Technologies used:** AWS EC2, VPC, EBS, Security Groups, Ubuntu Server, Kali Linux, VirtualBox, SSH, Docker, Docker Compose, T-Pot, Elasticsearch, Logstash, Kibana, Netcat and Linux system logs.

---

## 1. Technical setup

### 1.1 - Creating my virtual machine

The first thing I did was set up a separate Kali Linux virtual machine in Oracle VirtualBox, which I also named Pot-of-Greed.

I allocated 2 GB of RAM, 2 processors and approximately 40 GB of virtual storage, with NAT networking. This was my local environment for connecting to AWS, testing the honeypot and monitoring the dashboard. The honeypot itself was hosted in AWS, not on my laptop.

Having a separate VM gave me a dedicated workspace for the experiment without using my everyday operating system as the honeypot host.

![My Pot of Greed VirtualBox virtual machine](images/01-virtual-machine.webp)

### 1.2 - Creating the AWS network

Before launching the server, I created a dedicated Virtual Private Cloud (VPC) called **Pot-of-Greed-vpc** in the N. Virginia region (us-east-1).

I configured the VPC with its own IPv4 address range, a public subnet, a route table and an internet gateway. The public subnet and internet gateway were needed so that the honeypot could receive traffic from the internet once I was ready to expose its decoy services.

I kept the experiment in a separate VPC rather than placing an internet-facing honeypot alongside any other applications or production resources.

![Creating the dedicated VPC in AWS](images/02-vpc.webp)

### 1.3 - Launching the EC2 instance

I created an Ubuntu Server EC2 instance called **The_Pot**.

| Setting | Configuration |
| --- | --- |
| Operating system | Ubuntu Server 26.04 LTS |
| AWS region | US East (N. Virginia) |
| Instance type | t3.xlarge |
| CPU | 4 vCPUs |
| Memory | 16 GB RAM |
| Storage | 256 GiB encrypted gp3 EBS |
| IAM role | None attached |

T-Pot runs multiple containers and a logging and search platform, so I wanted the server to have enough memory and storage to handle the services and the data they collected. I also enabled EBS encryption to protect the data stored on the volume.

![The Pot EC2 instance](images/03-ec2.webp)

### 1.4 - Connecting securely using SSH

When creating the EC2 instance, I generated an SSH key pair and downloaded the private key to my laptop. The corresponding public key was installed on the server.

I changed the permissions on the private key so that only its owner could read it, then connected from my Kali VM using SSH as the `ubuntu` user.

```bash
chmod 400 Pot-Of-Greed-Key.pem
ssh -i Pot-Of-Greed-Key.pem ubuntu@<EC2-PUBLIC-DNS>
```

The private key never needed to be sent to the server. SSH uses it to prove that I possess the corresponding key. This is why protecting the file is important: if someone were to obtain it, they could potentially authenticate as me, subject to the other access controls.

![Connecting to Ubuntu using my SSH key](images/04-ssh-connection.webp)

Once I was connected, I updated and upgraded the server:

```bash
sudo apt update
sudo apt upgrade
```

I wanted to make sure I had applied the available system updates before exposing the machine to suspicious network traffic. There would be little point in setting up a honeypot if I left the real operating system unnecessarily vulnerable.

### 1.5 - Preparing the inbound security rules

Before installing T-Pot, I added the ports it would need to the EC2 security group, but restricted them to my own public IP address.

| TCP port | Purpose | Initial source |
| --- | --- | --- |
| 22 | Initial SSH administration, later used by Cowrie | My IP (/32) |
| 64295 | T-Pot host administration over SSH | My IP (/32) |
| 64297 | T-Pot web interface and dashboard | My IP (/32) |

The reason I prepared ports 64295 and 64297 in advance was that once T-Pot was installed, the real SSH service would move away from port 22. I needed to be able to reconnect to the AWS server and access the monitoring interface without opening either management service to everyone.

Using a /32 source restricted each rule to one IPv4 address rather than the entire internet.

![The corrected initial inbound security group rules](images/05-initial-inbound-rules.webp)

### 1.6 - Installing T-Pot

I downloaded the T-Pot Community Edition repository onto my Ubuntu instance and ran the installation script.

```bash
git clone https://github.com/telekom-security/tpotce.git
cd tpotce
./install.sh
```

I selected the Hive installation so that the honeypots and central monitoring components would run on the same EC2 instance. The installer set up the required dependencies and Docker-based services. The images in my deployment were from the T-Pot 24.04.1 release.

![Installing T-Pot and its dependencies](images/06-tpot-installation.webp)

After installation, I checked that T-Pot's system service was running and inspected its containers:

```bash
sudo systemctl status tpot --no-pager
sudo docker ps -a --format 'table {{.Names}}\t{{.Status}}'
```

I gave the services time to initialise and checked their status again instead of assuming that a successful installation meant every component was ready.

![Checking the containers as they started](images/07-container-status.webp)

Some of the main components were:

| Component | What it does |
| --- | --- |
| Cowrie | Emulates SSH and Telnet services and records session and authentication activity. |
| Dionaea | Emulates vulnerable-looking network services, including SMB, and can collect suspicious payloads. |
| RDP Honeypot | Records activity aimed at Remote Desktop Protocol. |
| SNARE and Tanner | Web honeypot components used to capture suspicious HTTP activity. |
| CiscoASA | Emulates selected services associated with Cisco security appliances. |
| Suricata | Network intrusion detection and traffic analysis. |
| Logstash | Processes collected log data. |
| Elasticsearch | Stores and indexes the events for searching and analysis. |
| Kibana | Visualises the data through dashboards, charts and searches. |

### 1.7 - Hardening the real SSH service

Rather than allowing anyone to log in directly as root, I disabled root SSH login on the Ubuntu server. I kept the normal `ubuntu` account for management and used `sudo` when administrator permissions were needed.

I added a configuration override containing:

```text
PermitRootLogin no
```

I checked the SSH configuration for syntax errors and verified the effective settings before reloading the service.

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication) '
sudo systemctl reload ssh
```

The real SSH service was listening on port 64295, public-key authentication was enabled, and password and keyboard-interactive authentication were disabled. I tested a second SSH connection before closing the one I already had open.

![Verifying that direct root login was disabled](images/08-root-ssh-disabled.webp)

This reduced the risk of someone gaining administrative access by guessing a password. They would need an authorised key and access through the restricted management rule. I didn't delete the Linux root account itself — I disabled direct remote login as root.

### 1.8 - Controlling outbound traffic and data sharing

One of my biggest concerns was that the server could potentially be abused to connect to other machines if a honeypot or its host were compromised. I therefore wanted to limit what could leave the instance as well as what could enter it.

Before applying the outbound restriction, I made two changes to T-Pot:

- I backed up the Docker Compose configuration and removed the **ewsposter** service, which is used to submit honeypot telemetry to an external community service. For this experiment I wanted to keep the collected data local.
- I backed up the environment configuration and changed `TPOT_PULL_POLICY` from `always` to `never` so the deployment would use its existing images rather than trying to pull them every time it started.

I validated the Compose configuration before starting the services:

```bash
sudo docker compose config --quiet
```

I then removed the outbound allow-all rule from the EC2 security group. To test this, I tried to connect to a normal external website from the EC2 terminal.

```bash
curl -I --connect-timeout 5 --max-time 10 https://example.com
```

The request timed out, while T-Pot continued running.

![External connection timing out while T-Pot remains active](images/09-outbound-test.webp)

AWS security groups are stateful, so replies to allowed incoming connections can still leave the instance. This was a restriction on new outbound connections, not a guarantee of complete isolation. Preventing automatic image pulls also means future updates need to be planned and applied through controlled maintenance.

### 1.9 - Protecting the EC2 instance metadata

I also reviewed the EC2 Instance Metadata Service (IMDS). It can provide information about the instance and, when an IAM role is attached, temporary AWS credentials.

There was no IAM role attached to my honeypot. I initially required IMDSv2 and set its response hop limit to 1, then disabled the metadata endpoint altogether for the experiment.

I tested access to the metadata address over HTTP and received a 403 Forbidden response. This supported the configuration change I had made in the AWS console, rather than relying solely on the assumption that it was blocked.

I wanted to reduce the information available to applications on the honeypot and limit the potential impact of a compromise. These precautions were risk reductions, not proof that the host could never be compromised.

### 1.10 - Accessing the dashboard

I connected to the T-Pot web interface from my VM using the restricted management port:

```text
https://<EC2-PUBLIC-IP>:64297
```

The browser warned about the self-signed TLS certificate. I checked the certificate fingerprint through my trusted SSH session before accepting the specific certificate exception, rather than simply ignoring the warning.

![The T-Pot web interface](images/10-tpot-web-interface.webp)

From here, I opened Kibana. This was where I would be able to see which honeypots were receiving connections, the destination ports, source IP geolocation, event counts and other information.

At this point there was very little to see because I hadn't exposed the decoys to the wider internet yet.

![My first look at the empty monitoring dashboard](images/11-empty-dashboard.webp)

---

## 2. Testing and live monitoring

### 2.1 - Testing my own honeypot

Before exposing anything publicly, I wanted to make sure that the full logging process worked.

I used Netcat from my Kali VM to make a controlled connection to the decoy SSH service on port 22 of my own EC2 instance.

```bash
nc -v -w 5 <EC2-PUBLIC-IP> 22
```

The terminal received an SSH banner identifying itself as Dropbear, and a Cowrie event appeared in Kibana. That was the first indication that the connection had reached the honeypot instead of the real administrative SSH service.

![My controlled Netcat connection registering in Kibana](images/12-controlled-test.webp)

I then opened Cowrie's JSON log directly from the Ubuntu server:

```bash
sudo tail -n 10 ~/tpotce/data/cowrie/log/cowrie.json
sudo tail -f ~/tpotce/data/cowrie/log/cowrie.json
```

The log recorded my source IP, the destination port, a session identifier and timestamps. It also recorded when I disconnected.

![The raw Cowrie log for my controlled test](images/13-controlled-test-logs.webp)

This was important because I didn't just want to see a number going up in a dashboard. I wanted to understand how the network connection became a raw log entry and then a visualisation in Kibana.

### 2.2 - Making the honeypot public

Now that the controlled test worked, I changed the security group rule for **port 22** so that the Cowrie decoy could accept IPv4 connections from the internet. The real SSH port and dashboard port stayed restricted to my IP.

![Opening only the decoy SSH port to public traffic](images/14-public-ssh-rule.webp)

I set the Kibana dashboard to refresh every minute and started watching the live logs.

At first, I was just sitting there waiting. After a while I genuinely started wondering whether I had configured something incorrectly because nothing new was coming in.

### 2.3 - My first external connection

Then, on 23 December 2026 at around 16:38 UTC, I finally saw an external SSH session that wasn't my own test.

The dashboard showed activity associated with a source IP geolocated to Germany. I went straight to the terminal to see what Cowrie had actually recorded.

![The first external Cowrie events in Kibana](images/15-first-external-events.webp)

The session contained several different events:

| Log field / event | What I could learn |
| --- | --- |
| `cowrie.client.version` | The remote client identified itself as `SSH-2.0-Go`. |
| `cowrie.client.kex` | The client offered a list of SSH key-exchange, cipher and other cryptographic algorithms. |
| Client HASSH fingerprint | A fingerprint based on the offered algorithms that can help correlate similar SSH clients. |
| `cowrie.client.fingerprint` | The client attempted public-key authentication using the username `admin` and an RSA public key. |
| `cowrie.login.success` | Cowrie recorded an accepted login within the decoy environment. |
| `cowrie.session.closed` | The external connection closed after roughly 0.6 seconds. |

![SSH client version and key-exchange data alongside the dashboard](images/16-ssh-client-details.webp)

![Cowrie public-key attempt and decoy login-success events, with identifying fields and key material redacted](images/16b-decoy-authentication.webp)

The client version and short session made me think this might have been automated scanning or probing, although the logs alone couldn't establish who controlled the client or what their intentions were. I didn't see a command being executed in that session.

A successful login recorded by Cowrie also doesn't mean the real Ubuntu server was accessed. It means the simulated service accepted the attempted login.

This was probably my favourite part of the project: seeing the actual data behind what would otherwise have just appeared as a number on a dashboard.

### 2.4 - Opening more decoy services

After several hours, I had only around 11 events showing on the dashboard. I wanted to collect a wider range of activity, rather than only watching the SSH honeypot.

I checked the Docker port mappings so that I knew which containers were listening on which ports. I then expanded the inbound rules to expose selected decoy services.

| TCP port | Service being emulated | Honeypot |
| --- | --- | --- |
| 22 | SSH | Cowrie |
| 23 | Telnet | Cowrie |
| 80 | HTTP | SNARE / Tanner |
| 445 | SMB | Dionaea |
| 3306 | MySQL | Dionaea |
| 3389 | RDP | RDP Honeypot |

The management services on 64295 and 64297 remained restricted to my own IP address. I didn't open every port on the server; I selected the ones associated with documented honeypot containers.

![Expanded security group rules for the emulated services](images/17-expanded-inbound-rules.webp)

The difference was huge. I went from seeing only a handful of events to hundreds being recorded. A particularly large spike appeared on TCP port 445, which was being handled by Dionaea, and eventually the dashboard was showing around 1,000 events.

![The monitoring dashboard after the increase in activity](images/18-monitoring-results.webp)

### 2.5 - Checking the real server

Seeing all these attempts suddenly coming in was exciting, but it also made me a bit nervous. I wanted to check that the activity I was seeing was hitting the decoys rather than someone gaining access to the actual Ubuntu server.

I checked the real SSH service's authentication logs:

```bash
sudo journalctl -u ssh --since today --no-pager | grep Accepted
```

The successful SSH logins I reviewed all used my `ubuntu` account, the same authorised key fingerprint and my own source IP. I did not find an unexpected successful SSH login in that check.

That was reassuring, but it wasn't a full compromise assessment. A honeypot still needs to be treated as an untrusted, internet-facing lab system. I restricted the public inbound rules again and stopped the instance when I finished monitoring.

### 2.6 - Final results

By the end of the project, my final dashboard displayed **1k honeypot events**. The screenshot showed the following breakdown:

| Honeypot | Recorded events |
| --- | ---: |
| Dionaea | ~1,000 (displayed as 1k) |
| Cowrie | 95 |
| RDP Honeypot | 10 |
| Tanner | 5 |
| CiscoASA | 1 |

![Final T-Pot dashboard showing the recorded event totals](images/19-final-dashboard.webp)

The most noteworthy finding was the amount of activity directed at SMB on port 445. SSH activity was visible before I expanded the rules, but Dionaea accounted for most of the recorded events after the expansion.

The dashboard also displayed source IP geolocations across multiple countries, including Bolivia, the United States, China, Germany and the United Kingdom. IP geolocation is an estimate; it doesn't establish an individual's identity or actual location. Some of the UK events were from my own tests.

The dashboard rounds large numbers, so I can't give an exact total from the screenshot. Its “Honeypot Attacks” number represents recorded events, not necessarily unique attackers, separate attacks or successful compromises. A single session can generate more than one log event.

---

## 3. Mistakes I made and what I learnt

I definitely didn't get everything right on the first attempt, and that was part of what made this project so interesting.

### I fell for my own honeypot 😂

After using `sudo reboot` on the Ubuntu server and leaving it for a few minutes to give T-Pot time to start, I tried to SSH back into it using the same command as before. It didn't work.

I had forgotten that SSH defaults to port 22, and that T-Pot had moved the real SSH service to port 64295. Port 22 now belonged to Cowrie. I was essentially falling for my own honeypot.

The fix was to explicitly specify the correct management port:

```bash
ssh -i Pot-Of-Greed-Key.pem -p 64295 ubuntu@<EC2-PUBLIC-DNS>
```

It was a good reminder that a port being open doesn't necessarily mean it's the service you expect to be connecting to.

### I entered the wrong port for the dashboard

While creating the security group rules, I initially entered port 0 for the T-Pot web dashboard rather than 64297. The description was correct, but the actual port wasn't.

I went back into the inbound rules, corrected the port and checked that the SSH and web management rules were both restricted to my IP. This taught me to check the actual rule values rather than just relying on their names.

### I made a few terminal mistakes

I managed to type `sysemctl` instead of `systemctl`, used `{{.Name}}` instead of `{{.Names}}` in a Docker formatting command, and initially searched for the wrong spelling or capitalisation of `permitrootlogin`.

I also misspelt `cowrie.json` as `corie.json` when trying to open the logs.

They were all small mistakes, but each one produced a different error or no output. Reading the error messages and correcting the commands was much better than assuming T-Pot or Docker had stopped working.

### I used HTTPS to test an HTTP metadata endpoint

When checking EC2 metadata access, I initially used HTTPS and the request timed out. I realised that I needed to test the HTTP endpoint instead, which returned 403 Forbidden.

It reminded me that I needed to use the correct protocol and actually understand what a test was checking before drawing a conclusion from an error message.

### I thought all my attacks had disappeared

At one point, I looked at Kibana and all the attack counts had changed to N/A. I thought the data might have been lost.

The problem was the dashboard's time range. A very narrow or fixed time window excluded the events I had already collected. Once I changed the range to include the earlier activity and kept the end time current, the events were visible again.

This was a good lesson in SIEM analysis: no results on a dashboard don't automatically mean that there are no logs.

### I learnt that one connection isn't necessarily one attack

During my own test, Cowrie initially recorded the connection and then registered another event when I disconnected. I realised that the dashboard could count multiple events for the same session.

The source IP and session ID helped me link those events together and distinguish my controlled tests from external connections. It also taught me to be more careful when reporting attack statistics.

Overall, this project gave me a much better understanding of how AWS networking, Linux security, honeypots and log monitoring all fit together. It was one thing learning about these technologies separately, but seeing them working together was a completely different experience. I especially enjoyed going from wondering whether anyone would connect to watching hundreds of events appear in real time.

---

*All controlled tests were performed against my own AWS lab. The screenshots are from my deployment; personal IP addresses and infrastructure identifiers have been redacted where appropriate. The counts include test activity. No claims are made about the identity or intentions of the remote clients.*
