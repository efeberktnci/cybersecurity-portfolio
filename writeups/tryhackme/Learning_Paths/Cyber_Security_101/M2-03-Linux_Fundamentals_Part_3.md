![Track](https://img.shields.io/static/v1?label=TRACK&message=APPSEC&color=0B7285&style=for-the-badge)
![Focus](https://img.shields.io/static/v1?label=FOCUS&message=TRYHACKME&color=1D4ED8&style=for-the-badge)
![Path](https://img.shields.io/static/v1?label=PATH&message=CYBER%20SECURITY%20101&color=7C3AED&style=for-the-badge)
![Module](https://img.shields.io/static/v1?label=MODULE&message=M2-03&color=E67700&style=for-the-badge)
![Last Update](https://img.shields.io/static/v1?label=LAST%20UPDATE&message=2026-05-21&color=334155&style=for-the-badge)

# Linux Fundamentals Part 3

Room link: https://tryhackme.com/room/linuxfundamentalspart3

## Executive Summary
- This room moves from everyday Linux commands to system administration behaviour.
- It focuses on text editors, file transfer, serving files over the web, process management, cron automation, package repositories, and log analysis.
- The flow of the screenshots teaches "verify what the command changed on the system" rather than "memorise the command".

## Evidence + Screenshot-based Analysis

### 1) Part 3 introduction: room objectives
![01](assets/M2-03-01.png)
The first screenshot shows the Tux mascot and states the scope of the room: the last part of the Linux Fundamentals series covers automation, package management, and service/application logging, all of which are used constantly in daily work. This is a more operational level than the basic commands of the earlier parts. The emphasis on "day-to-day utilities" makes it clear that the room is aimed at real system administration practice, not only CTFs.

### 2) Terminal text editors: why they are needed
![02](assets/M2-03-02.png)
The second screenshot explains why writing single lines with `echo` and pipes is not enough, then moves straight to terminal editors. Starting with Nano makes sense because it is quick to learn and lets you create and edit files right away. By showing `nano filename` and then typing text directly into the editor, the room builds the habit of editing configuration files from the terminal.

### 3) Nano shortcuts and the move to VIM
![03](assets/M2-03-03.png)
This screenshot adds Nano's Ctrl-based shortcuts (search, jump to line, exit, and so on) and then introduces VIM as a more advanced editor that is harder to learn. The teaching message is clear: first gain the minimum editing skill that gets the job done, then move to more powerful tools. Advantages such as syntax highlighting and availability across terminals show why VIM is worth learning in the long run.

### 4) Practical Nano task and verifying the edit
![04](assets/M2-03-04.png)
The fourth screenshot connects theory to practice: open the `task3` file in Nano, edit it, and verify the flag. The live terminal with Nano is on the right and the task answers are on the left. Together they show that typing the command is not enough; you have to change the right file, in the right place, with the right content, and then confirm the result.

### 5) General/useful utilities: `wget` and `scp`
![05](assets/M2-03-05.png)
This screen covers two basic file transfer scenarios: downloading over the web (`wget`) and copying securely between two machines over SSH (`scp`). The table breaks down the source and destination variables one by one, which matters because most `scp` mistakes come from confusing which side is the source and which is the destination. The lesson is to understand the direction of the transfer instead of memorising the syntax.

### 6) Reversing `scp` and serving files with a Python HTTP server
![06](assets/M2-03-06.png)
This screenshot goes a step further: it shows how the same `scp` logic works in the opposite direction, then uses `python3 -m http.server` to turn a local directory into a quick web server. The key details are the port (8000) and the need for a second terminal. While the server runs in one terminal, the client command (`wget` or `curl`) has to run in another.

### 7) Downloading from the running local web server with `wget`
![07](assets/M2-03-07.png)
The seventh screen proves the previous theory with real terminal output: HTTP request, `200 OK`, file saved, and transfer percentage. The two-terminal diagram at the bottom explains why everything cannot be done in the same session. In practice, this prevents a common lab mistake: stopping the server process before trying to download from it.

### 8) Task verification: start the server, download the file, check the content
![08](assets/M2-03-08.png)
Here the questions are on the left and the terminal evidence is on the right: the log line showing that the HTTP server is running, followed by downloading the target file and reading its content. The important part is not "I ran the command" but the chain of checks: is the server up, did the request arrive, was the file downloaded, and is the content correct?

### 9) Processes 101: PIDs and visibility with `ps`/`top`
![09](assets/M2-03-09.png)
The ninth screenshot explains processes: every running program gets a PID, and that identifier is the basis of process management. The output of `ps`, `ps aux`, and `top` shows what is running, how many resources it uses, and which user owns it. This matters for security because process lists are one of the first places to look when hunting suspicious processes or investigating a performance anomaly.

### 10) Process signals: `kill`, SIGTERM, SIGKILL, SIGSTOP
![10](assets/M2-03-10.png)
This screenshot shows that ending a process is not just brute force; the behaviour depends on the signal. SIGTERM gives the process a chance to shut down cleanly, SIGKILL stops it immediately, and SIGSTOP suspends it. It also covers the process tree that starts with PID 1 at boot and its relationship to `systemd`. Process management is therefore about the whole life cycle, not only starting and stopping.

### 11) `systemctl` and the foreground/background model
![11](assets/M2-03-11.png)
Two important operations appear together here: managing services and their start at boot (`systemctl start/stop/enable/disable/status`), and running commands in the foreground or background (`&`, `Ctrl+Z`). The long-running script example shows clearly why jobs that block the terminal should be moved to the background. This is useful for productivity and for reacting quickly during an incident.

### 12) Bringing a job back with `fg`
![12](assets/M2-03-12.png)
The twelfth screenshot shows how to make a backgrounded job (`background.sh`) interactive again. `ps aux` confirms the job, and `fg` gives terminal control back to it. This is valuable in practice because being able to find and recall a process you sent to the background by mistake keeps manual maintenance on a live system under control.

### 13) Task 5 checkpoint: process and service commands
![13](assets/M2-03-13.png)
This screen looks like a quiz, but the terminal on the right also shows real evidence with the active process list. The questions focus on how PIDs increase, the signal for a clean kill, finding a specific process, stopping a service, and starting a service at boot. All the theory is tested through operational commands.

### 14) Automation: cron/crontab basics
![14](assets/M2-03-14.png)
This screenshot explains the structure of a cron entry: the MIN/HOUR/DOM/MON/DOW/CMD fields and the `*` wildcard. The example (`0 */12 * * * ...`) sets up a periodic backup. The main gain is not memorising cron expressions but reading the time fields correctly, so you can tell how often and in what context a job runs.

### 15) Creating a cron job and verifying it on the deployed instance
![15](assets/M2-03-15.png)
This screen combines the output of a cron generator on the left, a crontab example at the bottom, and `crontab -l` in a real terminal on the right. It teaches you to check that the entry was actually written to the system, not only to generate the expression. This matters for security: when analysing persistence or scheduled tasks, the first step is to confirm which cron jobs are registered.

### 16) Package management: repository files and the `apt` workflow
![16](assets/M2-03-16.png)
This screenshot explains the source files under `/etc/apt` and how repositories work, then shows adding a GPG key, defining a new source (`sources.list.d`), and running `apt update` and `apt install`. The key idea is that defining a trusted package source comes before installing the package. The chain of trust starts at the repository level.

### 17) Adding and removing a repository
![17](assets/M2-03-17.png)
The seventeenth screen completes the steps for adding a repository and shows how to undo them. It is easy to skim past, but the practical effect is significant: you need to know the removal steps so that repositories or tools added for testing do not leave permanent traces. This is an important habit for lab hygiene and system stability.

### 18) Logs: the `/var/log` ecosystem and per-service visibility
![18](assets/M2-03-18.png)
This screenshot puts log management in context: the log files of services such as Apache, fail2ban, and UFW are visible in one directory. Log rotation is also visible through the compressed and older logs. This encourages following traces across a service's whole set of logs instead of reading a single file.

### 19) Reading Apache logs to tie an event to evidence
![19](assets/M2-03-19.png)
The last screenshot shows the task questions and live terminal output together: `access.log` is read to extract the visiting client's IP address and the file it requested. This is the room's closing message: logs are not only technical detail, they tell the story of an event. They answer who came, what they asked for, and when.

## Key Takeaways
- Part 3 takes Linux use from "knowing commands" to "running a system".
- Editors, transfers, processes, cron, repositories, and logs are parts of one operational chain.
- Pairing every command with a check (output or log) greatly reduces mistakes.
- The most valuable habit in security practice: make a change, measure its effect, and collect the evidence.
