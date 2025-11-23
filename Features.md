# Newly Added

**2025/11/22:**
Just added for IP Search:
- Query an instance of [C2 Live](https://github.com/YoNixNeXRo/C2Live)
- Query Shodan
  - If identified as Cobalt Strike also shows some of the cs config



**2025/10/19:**
Recently added 
- LolBin 
- LolDriver 
- MITRE ATT&CK Enterprise


# Existing Features

- [X] ~~Automatic epoch timestamp conversion~~
- [ ] IP Addresses:
     - [X] ~~IP Whois~~
     - [X] ~~Abuse IP DB~~
     - [X] ~~Virus Total~~- Query Shodan
     - [X] ~~Alienvault OTX~~
     - [X] ~~Ability to check OTX if IP is in a pulse for specific contributors~~    	
     - [X] ~~OpenCTI Search Support~~
     - [x] ~~[C2Live](https://github.com/YoNixNeXRo/C2Live) Local Instance search~~
     - [x] ~~Shodan~~
       - [x] ~~If identified as Cobalt Strike also shows some of the CS config.~~

- [ ] Hashes:
     - [X] ~~Virus Total~~
     - [X] ~~OpenCTI Search Support~~
     - [X] ~~Alienvault OTX~~
     - [X] ~~Ability to check OTX if Hash is in a pulse for specific contributors~~
- [ ]  Domains:
     - [X] ~~Virus Total~~
     - [X] ~~OpenCTI Search Support~~
     - [X] ~~Alienvault OTX~~
     - [X] ~~Ability to check OTX if Domain is in a pulse for specific contributors~~
- [ ] URLs:
     - [x] ~~VirusTotal Support~~
     - [x] ~~AlienVault OTX Suppport~~
     - [X] ~~Ability to check OTX if URL is in a pulse for specific contributors~~
     - [X] ~~OpenCTI Search Support~~
- [X] ~~[MITRE ATT&CK Lookup](https://attack.mitre.org/)~~
     - [X] ~~Tactic  Prints tactic details as well as a clickalbe link to Mitre~~
     - [X] ~~Technique: Prints technique as well as a clickable link to Mitre.~~
     - [X] ~~Sub Technique: Prints sub-technique as well as a clickable link to Mitre.~~
- [ ] Count of lookups with warning once a certain threshold is reached of daily allowances for that API
     - [X] ~~Abuse IP DB~~
     - [X] ~~VirusTotal~~
- [X] ~~AlienVault OTX Pulse ID lookup~~
- [X] ~~Linux Support~~
- [X] ~~lolbins lookup~~
- [X] ~~loldrivers lookup~~


# Planned Features
- [ ] IP Addresses: 	
     - [ ] Bulk IP Lookup
     - [ ] Censys
     - [ ] Shodan
- [ ] Hashes:
     - [ ] Pull out Mitre ATT&CK tags from a pulses
     - [ ] Bulk hash lookup
     - [ ] Flag malicious imports
     - [ ] Brief description of what malicious import does
     - [ ] Additional context & lookups
- [ ]  Domains:
     - [ ] Pulls out Mitre ATT&CK tags from a pulse
     - [ ] Bulk Domain lookup
     - [ ] Better domain validation
     - [ ] Additional context & lookups
- [ ] URLs:
     - [ ] URLScan
- [ ] [Common Windows Security Identifier Decoding](https://docs.microsoft.com/en-us/windows/security/identity-protection/access-control/security-identifiers)
- [ ] [Windows filename lookup](https://www.echotrail.io/)
- [ ] [CVE Detail lookup](https://nvd.nist.gov/vuln/detail/CVE-2022-23307)
- [ ] Sysmon ID Lookup & explanation
- [ ] Snort Sig lookup
- [ ] Suricata sig lookup
- [ ] Logging of daily activity/lookups
- [ ] Display info about WEVID's and Option codes.  Not just a link
- [ ] Display info about ports and not just a link.
- [ ] Color coding for expired certificates
- [ ] Color coding for newly created certificates
- [ ] Email reputation checks
- [ ] gtfobins lookup