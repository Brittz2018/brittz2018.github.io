# brittz2018.github.io
# Dataset 1: Brute Force → Successful Login
🔍 Incident Scenario
# An attacker performs repeated failed logins against a Windows account, then successfully logs in from a suspicious IP.
timestamp,hostname,username,event_id,logon_type,source_ip,status
2025-01-10T02:01:15,WIN-DC01,jsmith,4625,3,185.92.17.10,Failed
2025-01-10T02:01:22,WIN-DC01,jsmith,4625,3,185.92.17.10,Failed
2025-01-10T02:01:31,WIN-DC01,jsmith,4625,3,185.92.17.10,Failed
2025-01-10T02:01:40,WIN-DC01,jsmith,4625,3,185.92.17.10,Failed
2025-01-10T02:02:05,WIN-DC01,jsmith,4624,3,185.92.17.10,Success
