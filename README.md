<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:0B3D0B,100:0D1117&height=190&section=header&text=KARTHIKEYAN&fontColor=39FF14&fontSize=54&fontAlignY=36&animation=fadeIn&desc=M.Tech+Cybersecurity+%C2%B7+Amrita+Vishwa+Vidyapeetham&descAlignY=62&descSize=16&descColor=9AFF9A" alt="Karthikeyan"/>
</div>

<div align="center">
  <img src="https://readme-typing-svg.vercel.app?font=Share+Tech+Mono&weight=600&size=17&duration=3200&pause=900&color=39FF14&center=true&vCenter=true&width=760&lines=Zero+Trust+Architecture+%7C+Cloud+Security+%7C+IAM;OPA+%2B+Linkerd+%7C+Service+Mesh+Security;SOC+Operations+%7C+Threat+Intelligence+%7C+Malware+RE;Defense+Protocols+Online.+Zero+Trust+Enforced." alt="Typing SVG"/>
</div>

<br/>

<div align="center">

```
╔════════════════════════════════════════════════════════════╗
║ STATUS: ONLINE  ·  ZERO TRUST: ENFORCED  ·  THREATS: 0     ║
╚════════════════════════════════════════════════════════════╝
```

</div>

```text
[ OK ] mounted   /research        policy enforcement, service mesh
[ OK ] started   opa.service      rego policies loaded
[ OK ] started   linkerd-proxy    mTLS between every pod
[ OK ] started   splunk-forwarder logs flowing, alerts armed
[WARN] pending   malware-re.lab   behavioural analysis, in progress
[ OK ] reached   target           curiosity.target
```

---

## `> whoami`

```yaml
name       : Karthikeyan
degree     : M.Tech Cybersecurity
institute  : Amrita Vishwa Vidyapeetham
focus      : Zero Trust · IAM · Cloud & Service Mesh Security
research   : Policy Enforcement (OPA + Linkerd), OT Security, GIS Data Security
interests  : Threat Intelligence · SOC · IR · Malware RE · SIEM
doctrine   : "Evolve. Adapt. Secure. Repeat."
powered_by : Curiosity, Caffeine & OPA
```

---

## `> nmap -sV karthikeyan`

```text
PORT     STATE  SERVICE            VERSION / DEPTH
443/tcp  open   zero-trust         OPA, Linkerd, mTLS, SPIFFE ......... research
8443/tcp open   cloud-security     AWS, IBM Cloud, Kubernetes, Docker . advanced
636/tcp  open   iam-auth           OAuth 2.0, OIDC, SAML, Okta ........ advanced
502/tcp  open   ot-ics             IEC 62443, PLC forensics, SCADA .... research
514/udp  open   soc-ir             Splunk, SPL, SIEM, playbooks ....... practitioner
1337/tcp open|f malware-re         static + dynamic analysis .......... learning
```

<div align="center">

| Domain | Depth |
|--------|-------|
| 🛡️ **Zero Trust Architecture** | ████████░░ Research |
| ☁️ **Cloud Security** | ███████░░░ Advanced |
| 🔑 **IAM & Auth** | ████████░░ Advanced |
| 🏭 **OT / ICS Security** | ██████░░░░ Research |
| 🔍 **SOC & IR** | ███████░░░ Practitioner |
| 🦠 **Malware RE** | █████░░░░░ Learning |

</div>

---

## `> cat policy.rego`

A small example of the kind of rule my research enforces in a service mesh: a request is allowed only when the caller proves its identity over mTLS and sits in the right namespace.

```rego
package mesh.authz

import rego.v1

default allow := false

allow if {
	input.mtls.verified
	startswith(input.source.spiffe_id, "spiffe://cluster.local/ns/payments/")
	input.request.method in {"GET", "POST"}
	input.request.path in allowed_paths
}

allowed_paths := {"/v1/charge", "/v1/status"}
```

---

## `> ls -la /tech-arsenal/`

### 🖥️ Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Rego](https://img.shields.io/badge/Rego_(OPA)-1E90FF?style=flat-square&logo=open-policy-agent&logoColor=white)

### 🌐 Network & Protocols
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-FF6B35?style=flat-square&logo=cisco&logoColor=white)
![DNS](https://img.shields.io/badge/DNS-6C4AB6?style=flat-square&logo=cloudflare&logoColor=white)
![VPN](https://img.shields.io/badge/VPN-2ECC71?style=flat-square)
![Firewalls](https://img.shields.io/badge/Firewalls-DC143C?style=flat-square)
![SSL/TLS](https://img.shields.io/badge/SSL%2FTLS-00A86B?style=flat-square&logo=letsencrypt&logoColor=white)
![mTLS](https://img.shields.io/badge/mTLS-8A2BE2?style=flat-square&logo=cloudflare&logoColor=white)
![IPSec](https://img.shields.io/badge/IPSec-FF8C00?style=flat-square)
![OAuth2](https://img.shields.io/badge/OAuth2-FF4500?style=flat-square)
![OIDC](https://img.shields.io/badge/OpenID_Connect-32CD32?style=flat-square&logo=openid&logoColor=white)
![SAML](https://img.shields.io/badge/SAML-9932CC?style=flat-square&logo=okta&logoColor=white)
![IEC62443](https://img.shields.io/badge/IEC_62443-FF4500?style=flat-square)

### 🔧 Security Tools
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6C37?style=flat-square&logo=burp-suite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-0C5778?style=flat-square)
![Nessus](https://img.shields.io/badge/Nessus-74C23E?style=flat-square&logo=tenable&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Okta](https://img.shields.io/badge/Okta-007DC1?style=flat-square&logo=okta&logoColor=white)

### ☁️ Cloud & DevSecOps
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![IBM Cloud](https://img.shields.io/badge/IBM_Cloud-0A6ED1?style=flat-square&logo=ibmcloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Linkerd](https://img.shields.io/badge/Linkerd-00C7B7?style=flat-square&logo=linkerd&logoColor=white)
![OPA](https://img.shields.io/badge/OPA-1E90FF?style=flat-square&logo=open-policy-agent&logoColor=white)

### 💻 Operating Systems
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kali-linux&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)

---

## `> cat research_log.md`

```text
[ACTIVE]   Policy Enforcement in Service Meshes using OPA + Linkerd
[ACTIVE]   OT/ICS Security - PLC Forensics & IEC 62443 Compliance
[ACTIVE]   GIS Data Security & Geospatial Privacy Frameworks
[QUEUE]    Malware Reverse Engineering - Advanced Behavioral Analysis
```

---

## `> github --stats`

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Karthikeyan1202&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=39FF14&icon_color=39FF14&text_color=9AFF9A&border_radius=4" height="165" alt="GitHub Stats"/>
  <img src="https://streak-stats.demolab.com/?user=Karthikeyan1202&theme=tokyonight&hide_border=true&background=0D1117&ring=39FF14&fire=39FF14&currStreakLabel=39FF14&sideLabels=39FF14&dates=9AFF9A&border_radius=4" height="165" alt="GitHub Streak"/>
</div>

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Karthikeyan1202&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=39FF14&text_color=9AFF9A&border_radius=4" height="130" alt="Top Languages"/>
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Karthikeyan1202&bg_color=0D1117&color=39FF14&line=39FF14&point=FFFFFF&area=true&area_color=39FF14&hide_border=true" alt="Contribution graph"/>
</div>

---

## `> ping --connect`

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Karthikeyan-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/karthikeyan1202)
[![GitHub](https://img.shields.io/badge/GitHub-Karthikeyan1202-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Karthikeyan1202)
[![Email](https://img.shields.io/badge/Email-Encrypted_Channel-39FF14?style=flat-square&logo=protonmail&logoColor=white)](mailto:karthikeyan@amrita.edu)

</div>

---

<div align="center">

```
╔════════════════════════════════════════════════════════╗
║ Securing the digital frontier, one policy at a time    ║
║ Powered by Curiosity · Caffeine · OPA                  ║
╚════════════════════════════════════════════════════════╝
```

![Visitor Count](https://komarev.com/ghpvc/?username=Karthikeyan1202&label=Profile+Views&color=39FF14&style=flat-square)

</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:0B3D0B,100:0D1117&height=80&section=footer"/>
</div>
