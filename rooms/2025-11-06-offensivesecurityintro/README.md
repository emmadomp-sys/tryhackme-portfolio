# Offensive Security Intro (TryHackMe)
- **Date:** 2025-11-06
- **Room URL / Share:** https://tryhackme.com/room/offensivesecurityintro?sharerId=68c4aae3da198de4e569e20a
- **Difficulty:** Beginner
- **Used:** AttackBox (or Local Kali)

## 3-line summary (fill these in)
- Got user by: <replace with one-line — e.g., "found creds on web / SSH'd as user">
- Root by: <replace — e.g., "not attempted / user only">
- Main learning: <replace — e.g., "basic scanning & web enumeration">

## Key commands (replace with the few commands you ran)
```bash
# examples — replace with the real commands you used
nmap -sC -sV -oN nmap_initial.txt <TARGET-IP>
gobuster dir -u http://<TARGET-IP>/ -w /usr/share/wordlists/dirb/common.txt
<img width="1363" height="677" alt="Screenshot 2025-11-06 224729" src="https://github.com/user-attachments/assets/5ac3df26-3445-4706-b0cf-8637dcc69a41" />
