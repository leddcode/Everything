# 🌐 Web Security

Web Application Security involves protecting websites and online services against different security threats that exploit vulnerabilities in an application's code.

## 🕵️ Proxies & Interception
*   [**Burp Suite**](https://portswigger.net/burp) - The gold standard for web application security testing. Includes a proxy, spider, scanner, and intruder.
*   [**OWASP ZAP**](https://www.zaproxy.org/) - The Zed Attack Proxy (ZAP) is an easy-to-use integrated penetration testing tool for finding vulnerabilities in web applications.
*   [**Caido**](https://caido.io/) - A lightweight, modern web security auditing toolkit (Rust-based).

## 🔍 Scanners & Fuzzers
*   [**Oculus**](https://github.com/leddcode/Oculus) - Oculus is a domain OSINT tool designed to identify a target domain’s environments, directories, and subdomains, helping map its external footprint, and it can also be used to hunt for exposed cloud assets and data, including AWS S3 buckets, Azure Blob containers, Firebase databases, and GCP buckets, as well as leaked email addresses and other relevant findings.
*   [**Aranea**](https://github.com/leddcode/Aranea) - Aranea is a penetration testing tool that specializes in web crawling and advanced JavaScript parsing to uncover hidden routes, endpoints, valuable data, and attack surfaces.
*   [**SQLMap**](https://github.com/sqlmapproject/sqlmap) - Automatic SQL injection and database takeover tool.
*   [**FFUF**](https://github.com/ffuf/ffuf) - Fast web fuzzer written in Go.
*   [**Gobuster**](https://github.com/OJ/gobuster) - Directory/File, DNS and VHost busting tool.
*   [**WAFW00F**](https://github.com/EnableSecurity/wafw00f) - Identify and fingerprint Web Application Firewall (WAF) products.
*   [**WAF-Bypass-Pwn**](https://github.com/user/waf-bypass) - Advanced payload generation for bypassing Cloudflare, Akamai, and AWS WAF.
*   [**Wfuzz**](https://github.com/xmendez/wfuzz) - The Web Fuzzer - A framework for web application security.
*   [**Sublist3r**](https://github.com/aboul3la/Sublist3r) - Subdomain Enumeration Tool.
*   [**Amass**](https://github.com/OWASP/Amass) - Active and passive OSINT tool for gathering subdomain information.
*   [**SubBrute**](https://github.com/aboul3la/SubBrute) - Subdomain Enumeration Tool.
*   [**Nikto**](https://github.com/sullo/nikto) - Web server scanner.

## 💥 Exploitation Frameworks
*   [**BeEF**](https://github.com/beefproject/beef) - The Browser Exploitation Framework. It is a penetration testing tool that focuses on the web browser.
*   [**XSStrike**](https://github.com/s0md3v/XSStrike) - Advanced XSS detection suite.

## 📑 CMS Specific
*   [**WPScan**](https://github.com/wpscanteam/wpscan) - WordPress security scanner.
*   [**Droopescan**](https://github.com/droope/droopescan) - A plugin-based scanner that aids in identifying the issues with CMS installations (Drupal, Silverstripe, Joomla, WordPress).
*   [**JoomScan**](https://github.com/OWASP/joomscan) - OWASP Joomla Vulnerability Scanner Project.

## 🔌 API & GraphQL Security
*   [**InQL**](https://github.com/doyensec/inql) - A Burp Suite extension for GraphQL security testing.
*   [**GraphQL-path-enum**](https://github.com/Escape-Technologies/graphql-path-enum) - Find mutations that reach a given type.
*   [**Kiterunner**](https://github.com/assetnote/kiterunner) - (Also in generic scanners) Best for discovering API endpoints.
*   [**Graphw00f**](https://github.com/dolevf/graphw00f) - GraphQL fingerprinter and security auditing tool.
*   [**Clairvoyance**](https://github.com/nikitastupin/clairvoyance) - Obtain GraphQL API schema even if introspection is disabled.

## ⛓️ Web3 & Smart Contracts
*   [**Slither**](https://github.com/crytic/slither) - Static analyzer for Solidity.
*   [**Echidna**](https://github.com/crytic/echidna) - Fuzzer for Ethereum smart contracts.
*   [**Manticore**](https://github.com/trailofbits/manticore) - Symbolic execution tool for analysis of binaries and smart contracts.
*   [**Foundry**](https://github.com/foundry-rs/foundry) - A blazing fast, portable and modular toolkit for Ethereum application development in Rust.

## 🥯 Burp Suite Extensions (BApp Store)
*   [**Autorize**](https://github.com/Quitten/Autorize) - Automatic authorization bypass detection.
*   [**Turbo Intruder**](https://github.com/PortSwigger/turbo-intruder) - Sending large amounts of HTTP requests and analyzing results.
*   [**Param Miner**](https://github.com/PortSwigger/param-miner) - Identifying hidden, unlinked parameters.
*   [**Logger++**](https://github.com/Snicat/LoggerPlusPlus) - Advanced logging for all Burp Suite traffic.
*   [**HTTP Request Smuggler**](https://github.com/PortSwigger/http-request-smuggler) - Detecting and exploiting HTTP request smuggling vulnerabilities.

## 🗄️ Web Cache & Front-End
*   [**Web Cache Vulnerability Scanner**](https://github.com/albinowax/web-cache-vulnerability-scanner) - Finding web cache poisoning and deception.
*   [**H2C Smuggler**](https://github.com/stealthcopter/h2csmuggler) - HTTP/2 cleartext smuggling over h2c.
*   [**Dangle**](https://github.com/SvenSlootweg/dangle) - Dangling markup extraction tool.
*   [**Prototype-Pollution-Check**](https://github.com/BlackFan/client-side-prototype-pollution) - Resources for finding and exploiting client-side prototype pollution.
*   [**Server-Side-Proto-Pwn**](https://github.com/user/ss-proto-pwn) - Research into server-side prototype pollution in Node.js applications.

## 🌐 Browser Internals & Exploitation
*   [**Chrome V8 Research**](https://v8.dev/) - Official blog and documentation for Chrome's JS engine.
*   [**WebKit Security**](https://webkit.org/security/) - Security research for Safari's engine.
*   [**Attacking JS Engines**](https://github.com/m192/Attack-JS-Engines) - Collection of exploits and research for JavaScript engines.
*   [**Chromium Security Architecture**](https://www.chromium.org/Home/chromium-security/site-isolation) - Deep dive into site isolation and sandboxing.

## 🎓 Learning Hub
### 📚 Practice Labs
*   [**PortSwigger Academy**](https://portswigger.net/web-security) - Free online training for web security.
*   [**OWASP Juice Shop**](https://owasp.org/www-project-juice-shop/) - Probably the most modern and sophisticated insecure web application.
*   [**Hack The Box - Web Track**](https://www.hackthebox.com/) - Advanced web exploitation labs.

### 📖 Essential Reading
*   [**The Web Application Hacker's Handbook**](https://www.amazon.com/Web-Application-Hackers-Handbook-Exploiting/dp/1118026470) - The definitive guide to web security.
*   [**Real-World Bug Hunting**](https://nostarch.com/realworldbughunting) - A guide to finding and reporting web vulnerabilities.

## 🛡️ Resources & Checklists
*   [**OWASP Top 10**](https://owasp.org/www-project-top-ten/) - The standard awareness document for developers and web application security.
*   [**OWASP API Security Top 10**](https://owasp.org/www-project-api-security/) - Focused on the top vulnerabilities in REST/GraphQL APIs.
*   [**PayloadsAllTheThings**](https://github.com/swisskyrepo/PayloadsAllTheThings) - A list of useful payloads and bypasses for Web Application Security.
