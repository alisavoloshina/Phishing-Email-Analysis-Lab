# Phishing Email Analysis Lab

## 1. Overview

This project demonstrates a simulated phishing campaign in an isolated virtual lab environment.

The objective was to create a phishing email, open the embedded link, and investigate the interaction using email headers, Wireshark, browser history, and web server logs.

**Important:** This is a controlled educational simulation. The email and website use a fictional company, Meridian Corp. No real credentials were collected or transmitted.

## 2. Lab Objectives

- Create and deliver a simulated phishing email.
- Understand the structure and security implications of email headers.
- Identify social engineering techniques used in phishing emails.
- Examine suspicious URLs and website characteristics.
- Capture and analyze HTTP traffic using Wireshark.
- Correlate network traffic with web server logs.
- Collect evidence from the Windows endpoint.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Kali Linux | Phishing email sender and web server |
| Windows 11 | Target endpoint |
| Thunderbird | Email client |
| swaks | SMTP email testing tool |
| Wireshark | Network traffic analysis |
| Python HTTP Server | Hosting the simulated website |
| VirtualBox | Virtualization platform |

### Network Configuration

| Machine | IP Address | Role |
|---|---|---|
| Kali Linux | 192.168.56.105 | Email sender and web server |
| Windows 11 | 192.168.56.102 | Email recipient and target |

A local DNS mapping was configured through the Windows `hosts` file:

```text
192.168.56.105 meridian-corp.lab
```

This allowed Windows to resolve the fictional domain to the Kali Linux web server without using an external DNS server.

## 4. Phishing Email Creation

The email was generated using `swaks`. The message was delivered to the local Windows mail environment.

### Email Configuration

```bash
swaks \
--server 192.168.56.102 \
--port 25 \
--from security@meridian-corp.lab \
--to manager@corp.lab \
--header "From: Meridian Corp IT Support <security@meridian-corp.lab>" \
--header "Reply-To: meridian.support@meridian-corp.lab" \
--header "Subject: [ACTION REQUIRED] Meridian Corp - Corporate Portal Security Update" \
--header "X-Priority: 1 (Highest)" \
--header "Importance: High" \
--header "X-Mailer: Microsoft Outlook 16.0" \
--header "X-Notice-Type: Account Verification" \
--header "Content-Type: text/html; charset=UTF-8" \
--body "<html><body>
<p>Dear Employee,</p>
<p><b>IMPORTANT:</b> Meridian Corp is introducing an updated employee authentication procedure.</p>
<p>To complete account verification, visit:
<a href=\"http://meridian-corp.lab\">http://meridian-corp.lab</a></p>
<p>Please sign in using your corporate credentials.</p>
<p><b>DEADLINE: Today, 17:00 CET.</b></p>
<p>Failure to complete this procedure may result in temporary restrictions on access to internal corporate resources.</p>
<p>Best regards,<br>Meridian Corp IT Support Team</p>
</body></html>"
```

### Email Evidence

![Phishing Email](evidence/01_phishing-email.png)

*Figure 1. Phishing email received in Thunderbird.*

## 6. Phishing Email Analysis

The email was designed to reproduce common social engineering techniques.

### 6.1 Sender Analysis

**From:**

`Meridian Corp IT Support <security@meridian-corp.lab>`

The sender display name impersonates a corporate IT support department.

A display name is not proof of sender identity. It can be freely specified by the sender.

**Reply-To:**

`meridian.support@meridian-corp.lab`

The Reply-To address differs from the sender's email address. This is worth checking during an investigation because replies may be directed to a different mailbox.

**To:**

`manager@corp.lab`

The intended recipient was a fictional corporate employee account.

### 6.2 Subject Analysis

`[ACTION REQUIRED] Meridian Corp - Corporate Portal Security Update`

The subject uses urgency and an action-oriented message to encourage the recipient to open the email and follow the instructions.

### 6.3 Social Engineering Indicators

| Indicator | Description | Security Risk |
|---|---|---|
| Urgent language | ACTION REQUIRED, IMPORTANT | Creates pressure |
| Deadline | Today, 17:00 CET | Encourages rushed decisions |
| Account verification | Requests corporate credential verification | May lead to credential theft |
| Threat of restrictions | Warns about limited access to resources | Creates fear of consequences |
| Corporate impersonation | Claims to represent IT Support | Exploits organizational trust |
| Embedded link | Directs the recipient to a corporate-looking portal | Encourages interaction with a potentially malicious website |

### 6.4 URL Analysis

Embedded URL:

`http://meridian-corp.lab`

The URL uses HTTP rather than HTTPS.

This means the connection does not provide TLS encryption or server authentication.

In this lab, the domain was deliberately mapped to the Kali Linux host using the Windows `hosts` file.

The website was hosted locally and was not an external phishing website.

## 7. Email Header Analysis

The original email was saved for further investigation and inspected in Thunderbird.

![Email Headers](evidence/02_email-headers.png)

*Figure 2. Raw email headers and message content.*

### Important Email Headers

| Header | Value | Analysis |
|---|---|---|
| Return-Path | security@meridian-corp.lab | Return address recorded for the message |
| Received | from kali (meridian-corp.lab [192.168.56.105]) | Shows the message was received from Kali |
| Date | Thu, 10 Dec 2026 15:31:27 +0100 | Message date specified by the sender |
| To | manager@corp.lab | Recipient |
| From | Meridian Corp IT Support | Sender display name and address |
| Reply-To | meridian.support@meridian-corp.lab | Address used for replies |
| Subject | [ACTION REQUIRED] Meridian Corp - Corporate Portal Security Update | Urgent subject |
| Message-ID | 20261210153127.011694@kali | Message identifier |
| X-Mailer | Microsoft Outlook 16.0 | Client identifier declared in the header |
| X-Priority | 1 (Highest) | High priority indicator |
| Importance | High | Importance indicator |
| X-Notice-Type | Account Verification | Custom header |
| Content-Type | text/html; charset=UTF-8 | HTML email content |

### Key Findings

**1. Sender infrastructure**

The Received header indicates that the message originated from:

`192.168.56.105` — Kali Linux.

It was received by `MY-PC` using ESMTP.

This is consistent with the controlled laboratory setup.

**2. Sender identity**

The From header contains the display name Meridian Corp IT Support.

However, email display names and sender addresses can be forged. They do not independently establish the legitimacy of an organization or sender.

**3. Reply-To**

The Reply-To address differs from the From address.

This is an additional attribute to investigate when analyzing unexpected messages.

**4. Urgency indicators**

The message contains X-Priority and Importance headers indicating high priority.

These values can be manually configured and should not be treated as proof of legitimacy or actual message priority.

**5. Email client identification**

The X-Mailer header declares Microsoft Outlook 16.0.

This is a sender-supplied value and does not independently prove which application generated the message.

**6. Timestamp inconsistency**

The Date header uses `+0100`, while the Received header uses `+0200`.

The timestamps therefore have different timezone offsets. The laboratory machine clocks and timezone settings should be checked before using these values to establish an accurate event timeline.

**7. Authentication information**

The displayed headers do not contain SPF, DKIM or DMARC authentication results.

Therefore, no conclusion about successful domain authentication can be made from this evidence.

## 8. Simulated Phishing Website

A one-page corporate portal was created on Kali Linux using HTML, CSS and JavaScript.

The website imitated a fictional Meridian Corp employee authentication portal.

![Phishing Website](evidence/03_phishing-website.png)

*Figure 3. Simulated Meridian Corp corporate portal opened in Windows.*

### Website Behavior

The website contained:
- Fictional company branding.
- A corporate-looking login interface.
- Username and password input fields.
- A login button.

The form was intentionally designed to be non-functional.

JavaScript used:

`event.preventDefault()`

This prevented the default form submission behavior.

The implementation did not use:
- `fetch()`
- XMLHttpRequest (XHR)
- A backend authentication service.
- Credential storage.
- External data transmission.

The login button displayed an explanatory message instead of submitting the entered information.

**Security note:** The page was created exclusively for educational purposes. No credentials were collected or transmitted.

## 9. Network Traffic Analysis — Wireshark

Wireshark was used to capture and inspect HTTP traffic between Windows and Kali Linux.

![Wireshark HTTP Request](evidence/04_wireshark-http-request.png)

*Figure 4. HTTP traffic generated when Windows accessed the simulated website.*

### Wireshark Filter

```text
http.request
```

### Observed HTTP Information

The captured request contained the following information:

| Field | Description |
|---|---|
| Source IP | 192.168.56.102 — Windows |
| Destination IP | 192.168.56.105 — Kali |
| Host | meridian-corp.lab |
| HTTP Method | GET |
| User-Agent | Browser identification |
| Request URI | Requested website resource |
| Timestamp | Time of the HTTP request |

The HTTP request demonstrates that the Windows browser communicated with the simulated website hosted on Kali Linux.

The initial email link points to the website root (`/`). Any additional request to `/login` should be treated as a separate HTTP request and documented according to the actual packet capture.

### Security Observation

The website used HTTP rather than HTTPS.

Consequently, HTTP requests and responses were not protected by TLS encryption.

In a real phishing investigation, this would be an important factor when assessing the security of the connection.

## 10. Web Server Log Analysis

The website was hosted on Kali Linux using Python's built-in HTTP server.

### Server Command

```bash
sudo python3 -m http.server 80
```

The server listened on port 80 and accepted HTTP requests from the Windows machine.

![Kali Web Server Logs](evidence/05_kali-web-server-logs.png)

*Figure 5. Kali Linux web server access log.*

### Observed Log Entry

```text
Serving HTTP on 0.0.0.0 port 80 (http://0.0.0.0:80/) ...

192.168.56.102 - - [10/Dec/2026 15:33:53] "GET / HTTP/1.1" 304 -
```

### Log Analysis

| Field | Value | Explanation |
|---|---|---|
| Source IP | 192.168.56.102 | Windows client |
| Timestamp | 10/Dec/2026 15:33:53 | Request time recorded by the server |
| Method | GET | HTTP request method |
| Resource | / | Requested website root |
| Protocol | HTTP/1.1 | HTTP protocol version |
| Status Code | 304 | Not Modified |

**HTTP 304 — Not Modified**

The server returned HTTP status code 304, indicating that the requested resource had not changed relative to the browser's cached copy.

This is not an error. It is a normal HTTP caching response.

The log confirms that the Windows machine sent an HTTP request to the Kali web server.

The source IP in the server log is consistent with the Windows virtual machine's configured IP address.

## 11. Windows Browser History

After opening the link, the browser history on Windows was inspected.

![Windows Browser History](evidence/06_windows-browser-history.png)

*Figure 6. Browser history showing access to the simulated Meridian Corp website.*

The browser history provides additional endpoint-side evidence that the website was visited.

When correlated with the Wireshark capture and Kali web server logs, it supports the conclusion that the recipient opened the link and accessed the simulated website.

## 12. Evidence Correlation

The investigation used multiple independent sources of evidence.

| Evidence Source | Finding | Investigation Value |
|---|---|---|
| Saved email (.eml) | Original phishing message | Email content and metadata |
| Email headers | Sender and delivery information | Email origin and routing |
| Website screenshot | Simulated corporate login page | Visual inspection |
| Wireshark | HTTP request from Windows to Kali | Network communication |
| Kali server logs | GET request from Windows | Server-side confirmation |
| Browser history | Website visit recorded | Endpoint-side confirmation |

### Reconstructed Event Timeline

1. The email was created and sent from Kali Linux.
2. The message was received by Thunderbird on Windows.
3. The recipient opened the email.
4. The recipient clicked the embedded link.
5. Windows resolved the local domain to the Kali IP address.
6. The browser sent an HTTP request to the Kali web server.
7. Wireshark recorded the HTTP communication.
8. The Kali server recorded the incoming request.
9. The browser history recorded the website visit.

The timeline is based on the observed laboratory activity. Exact timestamps should be normalized to a common timezone before comparing events across different machines.

## 13. MITRE ATT&CK Mapping

The simulated activity can be mapped to the following MITRE ATT&CK techniques:

| Technique | Name | Relevance |
|---|---|---|
| T1566.002 | Spearphishing Link | Email contained a link to a simulated phishing website |
| T1204.001 | Malicious Link | User interaction with the embedded link |

These techniques describe the simulated phishing scenario and user interaction.

No credential theft, malware execution or successful compromise was demonstrated.

Reference: https://attack.mitre.org/

## 14. SOC Analyst Assessment

### Incident Classification

**Incident type:** Phishing simulation

**Severity:** Informational / Low

**Affected endpoint:** Windows 11 virtual machine

**Source:** Kali Linux — 192.168.56.105

**Target:** Windows 11 — 192.168.56.102

**Observed activity:** Phishing email delivery and user interaction with a simulated website.

### Indicators of Phishing

- Impersonation of a corporate IT support department.
- Urgent subject and deadline.
- Request for account verification.
- Threat of temporary access restrictions.
- Embedded link to a login page.
- HTTP connection without TLS encryption.

### Confirmed Findings

- A simulated phishing email was delivered successfully.
- The recipient opened the email.
- The recipient followed the embedded link.
- Windows communicated with the Kali web server.
- HTTP traffic was captured in Wireshark.
- The server recorded a request from the Windows IP address.
- The browser history contained the website visit.

### Actions Not Observed

- No attachment was delivered or executed.
- No credentials were submitted.
- No credential collection or storage occurred.
- No external data transmission was implemented.
- No malware execution was part of the scenario.
- No successful account compromise was demonstrated.

## 15. Conclusion

This laboratory exercise demonstrated a simulated phishing scenario and the investigation process from a SOC analyst's perspective.

The investigation combined email header analysis, website inspection, network traffic analysis, web server logs and browser history.

The collected evidence confirmed that the Windows endpoint received the simulated phishing email, followed the embedded link and established an HTTP connection with the Kali Linux web server.

The website was intentionally designed as a safe simulation. Its login form did not transmit or store user input.

**Final assessment:** User interaction with a simulated phishing link was confirmed. Credential compromise and further malicious activity were not demonstrated.

## 16. Skills Demonstrated

- Phishing email creation and analysis.
- Email header investigation.
- Identification of social engineering indicators.
- URL and website inspection.
- SMTP fundamentals.
- HTTP protocol analysis.
- Wireshark packet inspection.
- Linux web server administration.
- Windows endpoint investigation.
- Evidence collection and correlation.
- MITRE ATT&CK mapping.
- SOC incident documentation.

## 17. Tools Used

- Kali Linux
- Windows 11
- VirtualBox
- Thunderbird
- swaks
- Wireshark
- Python HTTP Server
- HTML, CSS and JavaScript
- MITRE ATT&CK Framework

---

**Disclaimer:** This project was conducted in an isolated virtual laboratory environment for educational and cybersecurity training purposes. Meridian Corp is a fictional organization. No real users, credentials or external systems were targeted.
