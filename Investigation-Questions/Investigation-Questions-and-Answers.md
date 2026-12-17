\# DNS Investigation — Completed Questions and Answers



\*\*Project:\*\* DNS Security Investigation with Splunk SIEM  

\*\*Role:\*\* SOC Analyst Level 1  

\*\*Author:\*\* Gaurav Kamble  

\*\*Institution:\*\* Indian Cyber Club



These answers are based on the DNS log investigation performed using Splunk Enterprise.



\---



\## Question 1. How many total DNS events are present in the dataset?



\*\*Answer:\*\* A total of \*\*422,130 DNS events\*\* were analysed in Splunk.



\## Question 3. Which source/client IP generated the most DNS queries?



\*\*Answer:\*\* Client IP `10.10.117.210` generated the highest number of DNS queries, with \*\*75,943 events\*\*.



\## Question 4. Which 10 domains were queried most frequently?



\*\*Answer:\*\* The top queried names included:



1\. `teredo.ipv6.microsoft.com`

2\. `tools.google.com`

3\. `www.apple.com`

4\. `time.apple.com`

5\. `safebrowsing.clients.google.com`

6\. `WPAD`

7\. `44.206.168.192.in-addr.arpa`

8\. `HPE8AA67`

9\. `ISATAP`

10\. `stats.norton.com`



High query frequency alone does not establish that a domain is malicious.



\## Question 6. What are the most common DNS query types?



\*\*Answer:\*\* The most common query types were:



\- A — 210,478

\- NB — 76,063

\- AAAA — 53,664

\- PTR — 52,525

\- TXT — 12,578

\- SRV — 12,035



\## Question 7. What response codes are present and how frequently does each occur?



\*\*Answer:\*\* The most frequently recorded response-code values were:



\- `-` — 366,854

\- NXDOMAIN — 49,923

\- NOERROR — 2,631

\- REFUSED — 1,764

\- NXRRSet — 728

\- SERVFAIL — 105



The `-` value indicates that no response-code value was recorded. It should not automatically be interpreted as a failed DNS request.



\## Question 8. Which clients generated the most NXDOMAIN responses?



\*\*Answer:\*\* The highest NXDOMAIN counts included:



\- `192.168.202.103` — 7,409

\- `192.168.202.138` — 4,762

\- `192.168.202.79` — 4,702

\- `192.168.202.83` — 4,424

\- `192.168.202.140` — 3,831



These clients were selected for further investigation.



\## Question 10. Are there noticeable DNS activity spikes? When do they occur?



\*\*Answer:\*\* The overall DNS activity reached its highest hourly count on \*\*16 March 2012 at 18:00\*\*, with 73,277 events.



A separate NXDOMAIN investigation identified a concentrated spike for client `192.168.202.138` on \*\*17 March 2012 between 16:35 and 16:40\*\*, with 2,072 events in that five-minute interval.



\## Question 12. Find at least 3 client/domain relationships that deserve deeper investigation. Explain why.



\*\*Answer:\*\* Three notable relationships from the client/domain analysis were:



1\. `10.10.117.210` → `teredo.ipv6.microsoft.com` — 27,425 queries.

2\. `192.168.202.93` → `www.apple.com` — 10,603 queries.

3\. `10.10.117.210` → `tools.google.com` — 10,179 queries.



These relationships were selected because of their high query volumes. Further investigation would be needed before classifying any of them as suspicious.



\## Question 14. Identify one domain that requires threat-intelligence validation. Document the validation result and source.



\*\*Answer:\*\* The domain `data.t00ls.org` was selected for additional reputation checking because it generated 582 NXDOMAIN queries from client `192.168.202.140`.



VirusTotal showed a mixed reputation assessment: some security vendors flagged the domain, while others did not identify it as malicious.



This result was treated as supporting investigation information, not proof of malicious activity. It also does not establish the domain's reputation at the time of the DNS events in March 2012.



\*\*Validation source:\*\* VirusTotal.



\## Question 17. What additional logs would you request to confirm or reject your hypothesis?



\*\*Answer:\*\* I would request:



\- Endpoint security logs to review activity on the affected systems.

\- Firewall logs to examine network connections.

\- Proxy or web access logs to identify related web activity.

\- Additional DNS logs to correlate queries and responses.

\- Network traffic records, where available, to provide further context.



Correlating these sources would help determine whether the unusual DNS activity was expected or required escalation.



\---



\*\*Note:\*\* These answers represent findings supported by the completed investigation. They should not be treated as proof of malicious activity without additional evidence.

