\# DNS Security Investigation — DNS Log Analysis with Splunk SIEM



\*\*Author:\*\* Gaurav Kamble  

\*\*Institution:\*\* Indian Cyber Club  

\*\*Role:\*\* SOC Analyst Level 1 (L1)  

\*\*Project Date:\*\* 12 December 2026



\---



\## 1. Project Overview



This project demonstrates a practical DNS security investigation using Splunk Enterprise. The objective was to analyse DNS logs, identify unusual DNS activity, investigate NXDOMAIN responses, and document findings from a Security Operations Centre (SOC) Analyst Level 1 perspective.



The investigation uses Search Processing Language (SPL) to examine DNS traffic patterns, identify high-volume clients, investigate unusual query behaviour, and support evidence-based security analysis.



\## 2. Project Objectives



\- Ingest and analyse DNS logs using Splunk Enterprise.

\- Identify frequently queried domains and active DNS clients.

\- Analyse DNS query types and response codes.

\- Investigate NXDOMAIN activity and unusual DNS patterns.

\- Examine client-to-domain relationships.

\- Perform additional domain reputation checks using VirusTotal.

\- Document investigation findings and security recommendations.



\## 3. Tools and Technologies



| Tool | Purpose |

|---|---|

| Splunk Enterprise | DNS log analysis and investigation |

| SPL | Searching, filtering and analysing events |

| VirusTotal | Additional domain reputation checks |

| GitHub | Project documentation and version control |



\## 4. Dataset Information



\- \*\*Dataset source:\*\* Indian Cyber Club

\- \*\*Log type:\*\* DNS logs

\- \*\*Total analysed events:\*\* 422,130

\- \*\*Splunk index:\*\* `main`

\- \*\*Sourcetype:\*\* `ICC\_DNS`

\- \*\*Event period:\*\* 16–17 March 2012



The original dataset is included in the `Dataset` directory.



\## 5. Investigation Performed



The investigation covered:



1\. Total DNS event analysis.

2\. Top 20 queried DNS names.

3\. Top 20 DNS clients.

4\. DNS query type distribution.

5\. DNS response code analysis.

6\. DNS activity over time.

7\. Client and domain relationship analysis.

8\. Rare DNS query investigation.

9\. Detailed NXDOMAIN investigation.

10\. Domain reputation validation.



\## 6. Key Findings



\- Analysed \*\*422,130 DNS events\*\*.

\- Identified \*\*49,923 NXDOMAIN responses\*\*.

\- Identified `10.10.117.210` as the highest-volume DNS client, with 75,943 queries.

\- Observed different NXDOMAIN patterns across DNS clients.

\- Identified a concentrated NXDOMAIN spike of 2,072 events within a five-minute interval for client `192.168.202.138`.

\- Investigated `data.t00ls.org` using VirusTotal and observed mixed reputation results.



These observations were treated as investigation leads rather than automatic confirmation of malicious activity.



\## 7. Repository Contents



| File / Directory | Description |

|---|---|

| `DNS LOG ANALYSIS.docx` | Detailed investigation report with evidence screenshots |

| `Dataset/` | Original DNS log dataset |

| `SPL-Queries/` | SPL queries used during the investigation |

| `Investigation-Questions/` | Completed investigation questions and answers |



\## 8. Security Recommendations



\- Monitor repeated NXDOMAIN responses.

\- Investigate unusual DNS query patterns.

\- Review clients generating unusually high DNS activity.

\- Correlate DNS findings with endpoint, firewall and network logs.

\- Use threat intelligence as supporting evidence.

\- Escalate findings when sufficient evidence supports further investigation.



\## 9. Conclusion



This project provided practical experience in DNS log analysis, Splunk SPL, anomaly investigation, domain reputation checking, and SOC investigation reporting.



It demonstrates how a SOC Analyst Level 1 can use DNS telemetry to identify unusual activity, investigate potential security concerns, and communicate findings using supporting evidence.



\---



\*\*Disclaimer:\*\* This project is intended for educational and cybersecurity learning purposes. Findings are based on the available dataset and should not be treated as confirmation of malicious activity without further investigation.

