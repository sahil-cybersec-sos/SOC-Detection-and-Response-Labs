# 🧪 SOC Splunk Lab – Real Log Analysis

## 📌 Project Overview

This project simulates a real-world Security Operations Center (SOC) environment using Splunk SIEM. The goal was to analyze Apache web server logs, detect suspicious activities, and perform incident investigation.

---

## 🎯 Objectives

* Analyze real log data
* Detect potential attacks
* Investigate suspicious IP activity
* Understand SOC workflow using Splunk

---

## 🛠️ Tools Used

* Splunk Enterprise (Free Trial)
* Apache Access Logs

---

## 📂 Dataset

* Apache access log file used for simulation
* Includes web requests, IP addresses, status codes, and user agents

---

## 🔍 Investigation Steps

### 1️⃣ Data Ingestion

* Uploaded Apache log into Splunk
* Configured source type as Apache access logs
* Stored data in `main` index



---

### 2️⃣ Viewing Logs

Query:

```
index=main
```

* Observed all incoming traffic

📸 Screenshot: screenshots/02_all_logs.png

---

### 3️⃣ Identifying Top IP

Query:

```
index=main | stats count by clientip | sort -count
```

* Found most active IP: **66.249.73.135**

📸 Screenshot: screenshots/03_top_ip.png

---

### 4️⃣ Investigating IP Behavior

Query:

```
index=main clientip=66.249.73.135
```

* Observed normal browsing activity (images, CSS, JS)

📸 Screenshot: screenshots/04_ip_investigation.png

---

### 5️⃣ Detecting Errors

Query:

```
index=main status=404 OR status=500
```

* Found some 404 errors

📸 Screenshot: screenshots/05_error_detection.png

---

### 6️⃣ Error Source Analysis

Query:

```
index=main status=404 | stats count by clientip
```

* Identified possible minor scanning activity

📸 Screenshot: screenshots/06_404_analysis.png

---

### 7️⃣ Bot Detection

Query:

```
index=main | stats count by useragent
```

* Found search engine bots (Googlebot, Baiduspider)

📸 Screenshot: screenshots/07_useragent_bots.png

---

## 🚨 Findings

* Most traffic was normal web activity
* One IP generated high requests due to loading resources
* Minor 404 errors observed (possible low-level scanning)
* Search engine bots identified (legitimate traffic)
* No brute force or major attack detected

---

## 🧠 SOC Analysis Conclusion

After analyzing logs in Splunk, the traffic was determined to be mostly normal with no significant malicious activity. Minor anomalies such as 404 errors were observed but did not indicate a strong attack pattern.

---

## 🔄 SOC Workflow Learned

1. Log Collection
2. Data Ingestion (Splunk)
3. Monitoring & Searching
4. Alerting
5. Investigation
6. Decision & Response

---

## 🚀 Skills Gained

* Log analysis
* SIEM (Splunk) usage
* Threat detection
* Incident investigation
* Security monitoring

---

## 📸 Screenshots

All screenshots are available in the `/screenshots` folder.

---

## 🔗 Future Improvements

* Use attack-based logs (brute force, SQL injection)
* Create real-time alerts
* Build advanced dashboards

---

## 💼 Author

Sahil Chougale
