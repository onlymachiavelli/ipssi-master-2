FROM kalilinux/kali-rolling

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      # network basics
      iproute2 iputils-ping net-tools dnsutils netcat-traditional curl wget telnet ftp \
      openssh-client smbclient nano vim less ca-certificates \
      # recon / scanning
      nmap masscan whatweb nikto gobuster dirb enum4linux nbtscan \
      # exploitation
      metasploit-framework exploitdb sqlmap hydra \
      # passwords
      john hashcat wordlists \
      # python for exploit scripts
      python3 python3-pip \
    && (gunzip -f /usr/share/wordlists/rockyou.txt.gz || true) \
    && rm -rf /var/lib/apt/lists/*

# OSINT tools (Exemple 02)
RUN apt-get update && apt-get install -y --no-install-recommends \
      whois jq theharvester \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /root/work
CMD ["bash"]
