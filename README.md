# Release Information 

- **Version**: 1.0.0 
- **Certified**: No 
- **Publisher**: Fortinet 
- **Compatible Version**: FortiSOAR 7.6.4 and later 

# Overview 

FortiGuard Labs is monitoring active exploitation of NemesIIS (CVE-2026-142748), a critical pre-authentication remote code execution (RCE) vulnerability affecting Microsoft Internet Information Services (IIS) servers running classic ASP.NET on the .NET Framework.

The vulnerability resides in ASP.NET's dynamic compilation process, which converts requested web pages into executable code. By sending a specially crafted HTTP request, an unauthenticated remote attacker can inject malicious code into the compilation process and execute commands on a vulnerable server with the privileges of the affected application pool. 

 The **Outbreak Response - NemesIIS** solution pack works with the Threat Hunt rules in [Outbreak Response Framework](https://github.com/fortinet-fortisoar/solution-pack-outbreak-response-framework/blob/release/2.3.0/docs/background-information.md#threat-hunt-rules) solution pack to conduct hunts that identify and help investigate potential Indicators of Compromise (IOCs) associated with this vulnerability within operational environments of *FortiSIEM*, *FortiAnalyzer*.

 The [FortiGuard Outbreak Page](https://www.fortiguard.com/outbreak-alert/nemesiis) contains information about the outbreak alert **Outbreak Response - NemesIIS**. 

## Background: 

Microsoft released security updates for the vulnerability on December 8, 2026. However, exploitation attempts were observed shortly after the vulnerability was publicly disclosed, with Huntress reporting attacks beginning on December 9.

The vulnerability has a CVSS score of 9.8 (Critical) and has been added to CISA's Known Exploited Vulnerabilities (KEV) catalog

According to Huntress, its investigation identified exploitation involving more than 1,500 servers across approximately 1,400 organizations. Observed attacker activity included remote command execution and system reconnaissance using commands to identify the compromised server, network configuration, running processes, and user accounts. 

## Announced: 

The vulnerability affects:
- Microsoft IIS servers running classic ASP.NET on the .NET Framework.
- .NET Framework versions including 3.5 and 4.6.2 through 4.8.1, subject to Microsoft's affected-version guidance.
- Applications and services hosted on vulnerable IIS servers, potentially including Microsoft Exchange, SharePoint, RD Web Access, WSUS, and third-party ASP.NET applications. 

## Latest Developments: 

December 9, 2026: CISA adds vulnerability to KEV

December 8, 2026: Microsoft publicly disclosed the vulnerability as part of its December security updates, assigning it a CVSS score of 9.8 (Critical). The vulnerability was initially listed without known exploitation

December 2, 2026: Searchlight Cyber and OpenAI reported the vulnerability to Microsoft for investigation and remediation.
https://www.circl.lu/pub/tr-106 

# Next Steps
 | [Installation](./docs/setup.md#installation) | [Configuration](./docs/setup.md#configuration) | [Usage](./docs/usage.md) | [Contents](./docs/contents.md) | 
 |--------------------------------------------|----------------------------------------------|------------------------|------------------------------|