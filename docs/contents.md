| [Home](../README.md) |
 | -------------------------------------------- |

# Contents

The **Outbreak Response - NemesIIS** solution pack contains the following resources.

## Outbreak Alerts Record Set

| Name | Description |
|:-------------------------|:------------------|
| NemesIIS | FortiGuard Labs is monitoring active exploitation of NemesIIS (CVE-2026-142748), a critical pre-authentication remote code execution (RCE) vulnerability affecting Microsoft Internet Information Services (IIS) servers running classic ASP.NET on the .NET Framework.

The vulnerability resides in ASP.NET's dynamic compilation process, which converts requested web pages into executable code. By sending a specially crafted HTTP request, an unauthenticated remote attacker can inject malicious code into the compilation process and execute commands on a vulnerable server with the privileges of the affected application pool. |

## Threat Hunt Rules Record set

| Name | Rule Type |
|:-------------------------|:------------------|
| FortiAnalyzer Threat Hunting - NemesIIS Event-Handler | Fortinet Fabric |


 <table><th>NOTE</th><td>These SIGMA and Yara rules are sourced from public community repositories are not independently verified or validated by Fortinet. While community-contributed rules can be valuable for timely threat detection, they may vary in quality, accuracy, and relevance. Fortinet is not responsible for any inaccuracies, errors, or omissions in these rules, nor for any damage or loss that may result from their application. We encourage users to conduct their own validation and adapt these rules as necessary to meet specific security needs and contexts</td></table> 

# Next Steps
| [Installation](./setup.md#installation) | [Configuration](./setup.md#configuration) | [Usage](./usage.md) |
| ----------------------------------------- | ------------------------------------------- | --------------------- |