## Subdomain Enumeration Project (OSINT, Bruteforce, and Virtual Hosts)

### Overview

In this project, I systematically explored multiple techniques to discover subdomains and expand the potential attack surface for a target. Subdomain enumeration helps identify additional applications, environments, and services that may contain vulnerabilities. I focused on three complementary methods:

- **OSINT**: Certificate Transparency logs and search engine footprinting
- **DNS Bruteforce**: Enumerating common names with `dnsrecon`
- **Virtual Host Enumeration**: Identifying name‑based hosts with `ffuf`

This writeup documents my goals, workflow, tooling, and results alongside annotated screenshots for each step.

Note: IPs shown are lab-only and ephemeral.

### Goals

- **Understand why** subdomain enumeration matters in real-world assessments.
- **Practice** diverse discovery techniques that yield different visibility into a target.
- **Correlate** OSINT and active enumeration results to build a more complete asset inventory.

---

### OSINT Method 1: Certificate Transparency (CT) Logs

Certificate Authorities publish newly issued SSL/TLS certificates into public CT logs. These logs often include Subject Alternative Names and Common Names that reveal subdomains—even when they aren’t obvious from public websites.

- I queried CT logs via `crt.sh` for `tryhackme.com` and reviewed historical entries.

![crt.sh results for tryhackme.com](../screenshots/crtsh-tryhackme-results.png)

Zooming into entries logged on 2020‑12‑26 revealed the subdomain `store.tryhackme.com`.

![CT entries logged 2020-12-26 highlighting store.tryhackme.com](../screenshots/crtsh-tryhackme-2020-12-26-store.png)

Key takeaway: CT logs are a high-signal OSINT source for discovering both current and historical subdomains.

### OSINT Method 2: Search Engine Footprinting

Search engines index billions of pages and can surface subdomains through targeted queries. Using advanced operators such as `site:` and wildcarding helps narrow results to a domain’s subspaces while excluding known hosts.

- Example query: `site:*.tryhackme.com -site:www.tryhackme.com`
- This revealed the same asset: `store.tryhackme.com`.

![Google result showing store.tryhackme.com](../screenshots/google-site-operator-store-tryhackme.png)

Key takeaway: Search engines complement CT by catching indexed marketing sites, docs, and other assets exposed to crawlers.

---

### DNS Bruteforce with dnsrecon

Bruteforcing tries likely names from curated wordlists to find valid DNS records. It’s fast and effective for common patterns like `api`, `dev`, or `admin`.

I used `dnsrecon` against the simulated target `acmeitsupport.thm`:

```bash
dnsrecon -t brt -d acmeitsupport.thm
```

Results identified `api.acmeitsupport.thm` and `www.acmeitsupport.thm` resolving to `10.10.10.10`.

![dnsrecon brute-force results](../screenshots/dnsrecon-bruteforce-acmeitsupport..png)

Key takeaway: Wordlist-based DNS enumeration reliably uncovers predictable subdomains that may not appear through OSINT alone.

### Accelerated OSINT with Sublist3r

To speed up open-source discovery, I ran `Sublist3r`, which aggregates findings from multiple search engines and data sources.

```bash
./sublist3r.py -d acmeitsupport.thm
```

![Sublist3r running across data sources](../screenshots/sublist3r-running-acmeitsupport.png)

The run produced two unique subdomains: `web55.acmeitsupport.thm` and `www.acmeitsupport.thm`.

![Sublist3r results: web55 and www](../screenshots/sublist3r-results-web55-www.png)

Key takeaway: Sublist3r quickly broadens coverage by consolidating multiple OSINT feeds.

---

### Virtual Host Enumeration with ffuf

Some environments do not expose every subdomain via public DNS. Name‑based virtual hosting allows a single IP to serve multiple sites selected via the HTTP `Host` header. By fuzzing this header, we can discover additional virtual hosts.

I targeted the simulated host at `http://10.201.17.20` and fuzzed the `Host` header with a DNS wordlist. First run establishes the common page size; the second run filters that baseline so only anomalies are shown.

```bash
# Establish baseline and common size
ffuf -w /usr/share/wordlists/SecLists/Discovery/DNS/namelist.txt \
     -H "Host: FUZZ.acmeitsupport.thm" \
     -u http://10.201.17.20

# Filter by most frequent response size (example: 2395)
ffuf -w /usr/share/wordlists/SecLists/Discovery/DNS/namelist.txt \
     -H "Host: FUZZ.acmeitsupport.thm" \
     -u http://10.201.17.20 -fs 2395
```

![ffuf host header fuzzing with -fs 2395](../screenshots/virtual-host-fuzzing.png)

This technique surfaced additional valid virtual hosts that were not evident in public DNS, strengthening overall coverage.

---

### Findings and Impact

- **OSINT (CT + Search)** exposed `store.tryhackme.com` as a historical and indexed asset for `tryhackme.com`.
- **dnsrecon** identified `api.acmeitsupport.thm` and `www.acmeitsupport.thm` resolving to `10.10.10.10`.
- **Sublist3r** discovered `web55.acmeitsupport.thm` and confirmed `www.acmeitsupport.thm`.
- **ffuf virtual host fuzzing** on `10.201.17.20` revealed additional hostnames by filtering default-size responses.

Collectively, these methods expanded the target’s footprint from a single known hostname to multiple distinct surfaces, each a potential entry point for further assessment.

### Lessons Learned

- No single technique is sufficient—combining OSINT, DNS bruteforce, and virtual host discovery gives the best coverage.
- Filtering (e.g., by response size) is essential to surface meaningful `ffuf` results from noise.
- Historical CT data frequently uncovers legacy or auxiliary subdomains that remain reachable.

### Tools Used

- `crt.sh` (Certificate Transparency)
- Google advanced operators (`site:` and exclusions)
- `dnsrecon` for DNS brute force
- `Sublist3r` for aggregated OSINT
- `ffuf` for Host-header fuzzing

### Reproducibility

All screenshots in `screenshots/` correspond to the exact steps above. Commands and queries are included for replication in a lab environment.
