# 🟠 Graylog Log-Server Setup
### Zentrales Log-Management für Netzwerkinfrastruktur
**Technologien:** Graylog 7.1 | OpenSearch 2.15 | MongoDB 8 | Ubuntu 22.04 | VMware vSphere | FortiGate

---

## 📌 Projektbeschreibung

Aufbau eines zentralen Log-Servers auf einer virtuellen Maschine (VMware vSphere/ESXi) zur Sammlung, Analyse und Visualisierung von Logs aus ca. 50 Netzwerkgeräten.

**Geräte die angebunden wurden:**
- 🔥 FortiGate Firewall (Multi-VDOM)
- 🖥️ Windows Server (Winlogbeat)
- 🐧 Linux Server (rsyslog)
- 🔌 Cisco Switches/Router

---

## 🏗️ Architektur

```
┌─────────────────┐     Syslog UDP/TCP 514      ┌──────────────────┐
│  FortiGate FW   │ ──────────────────────────► │                  │
│  (Multi-VDOM)   │                              │   GRAYLOG VM     │
├─────────────────┤     Windows Event Logs       │   Ubuntu 22.04   │
│  Windows Server │ ──────────────────────────► │                  │
├─────────────────┤     Syslog                   │  ┌────────────┐  │
│  Linux Server   │ ──────────────────────────► │  │ OpenSearch │  │
├─────────────────┤     Syslog                   │  │  MongoDB   │  │
│  Cisco Devices  │ ──────────────────────────► │  └────────────┘  │
└─────────────────┘                              └──────────────────┘
                                                  Web-UI: Port 9000
```

---

## 🖥️ VM-Spezifikationen

| Parameter | Wert |
|---|---|
| **Hypervisor** | VMware vSphere / ESXi |
| **OS** | Ubuntu 22.04 LTS |
| **CPU** | 4 vCPUs |
| **RAM** | 16 GB |
| **Storage** | 250 GB |
| **NICs** | 2x (Management + Internet) |

---

## 📦 Installierte Komponenten

| Komponente | Version | Port | Zweck |
|---|---|---|---|
| **MongoDB** | 8.x | 27017 | Konfigurationsdatenbank |
| **OpenSearch** | 2.15.0 | 9200 | Such-Engine / Log-Speicher |
| **Graylog** | 7.1 | 9000 | Web-UI & Log-Management |

---

## 🚀 Installation

### 1. System vorbereiten
```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo timedatectl set-timezone Europe/Amsterdam
sudo apt-get install -y gnupg curl wget apt-transport-https \
  uuid-runtime ca-certificates gnupg2
```

### 2. MongoDB installieren
```bash
# GPG-Key importieren
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor

# Repository hinzufügen
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] \
https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/8.0 multiverse" | \
sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list

# Installieren & starten
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo systemctl enable --now mongod
sudo apt-mark hold mongodb-org
```

### 3. OpenSearch installieren
```bash
# GPG-Key & Repository
curl -o- https://artifacts.opensearch.org/publickeys/opensearch.pgp | \
  sudo gpg --dearmor --batch --yes \
  -o /usr/share/keyrings/opensearch-keyring

echo "deb [signed-by=/usr/share/keyrings/opensearch-keyring] \
https://artifacts.opensearch.org/releases/bundle/opensearch/2.x/apt stable main" | \
sudo tee /etc/apt/sources.list.d/opensearch-2.x.list

# Installieren
sudo apt-get update
sudo OPENSEARCH_INITIAL_ADMIN_PASSWORD=<PASSWORT> \
  apt-get -y install opensearch=2.15.0
sudo apt-mark hold opensearch
```

### 4. OpenSearch konfigurieren
```bash
sudo nano /etc/opensearch/opensearch.yml
```
```yaml
cluster.name: graylog
node.name: ${HOSTNAME}
path.data: /var/lib/opensearch
path.logs: /var/log/opensearch
discovery.type: single-node
network.host: 0.0.0.0
action.auto_create_index: false
plugins.security.disabled: true
```
```bash
# JVM Heap = Hälfte des RAMs
sudo nano /etc/opensearch/jvm.options
# -Xms4g
# -Xmx4g

# Kernel Parameter
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf

sudo systemctl enable --now opensearch
```

### 5. Graylog installieren
```bash
wget https://packages.graylog2.org/repo/packages/graylog-7.1-repository_latest.deb
sudo dpkg -i graylog-7.1-repository_latest.deb
sudo apt-get update
sudo apt-get install graylog-server
sudo apt-mark hold graylog-server
```

### 6. Graylog konfigurieren
```bash
# password_secret generieren (min. 64 Zeichen, nur A-Za-z0-9!)
< /dev/urandom tr -dc 'A-Za-z0-9' | head -c 96; echo

# Admin-Passwort Hash generieren
echo -n "DeinPasswort" | sha256sum | cut -d" " -f1

# Konfiguration bearbeiten
sudo nano /etc/graylog/server/server.conf
```
```ini
password_secret = <GENERIERTER_SECRET>
root_password_sha2 = <SHA256_HASH>
http_bind_address = 0.0.0.0:9000
elasticsearch_hosts = http://127.0.0.1:9200
mongodb_uri = mongodb://localhost/graylog
root_timezone = Europe/Amsterdam
```
```bash
sudo systemctl enable --now graylog-server
```

---

## 🔌 Syslog-Inputs konfigurieren

### Port-Weiterleitung (514 → 5140)
```bash
# Graylog kann keine Ports unter 1024 öffnen → Weiterleitung nötig
sudo iptables -t nat -A PREROUTING -p udp --dport 514 \
  -j REDIRECT --to-port 5140
sudo iptables -t nat -A PREROUTING -p tcp --dport 514 \
  -j REDIRECT --to-port 5141
sudo apt-get install -y iptables-persistent
sudo netfilter-persistent save
```

### In Graylog Web-UI:
```
System → Inputs → Syslog UDP → Port 5140 → Save
System → Inputs → Syslog TCP → Port 5141 → Save
```

---

## 🔥 FortiGate Multi-VDOM Syslog

> ℹ️ Bei Multi-VDOM muss Syslog **pro VDOM** konfiguriert werden!

```bash
# Pro VDOM auf der FortiGate CLI:
config vdom
edit <VDOM-NAME>
config log setting
    set syslog-override enable
end
config log syslogd override-setting
    set status enable
    set server "<GRAYLOG-IP>"
    set port 514
    set facility local1        # local1-local4 pro VDOM unterschiedlich!
    set format rfc5424
end
config log syslogd override-filter
    set severity information
    set forward-traffic enable
    set local-traffic enable
end
next
end
```

> 💡 **Tipp:** Unterschiedliche `facility` pro VDOM → In Graylog nach `facility:local1` etc. filtern

---

## 🖥️ Weitere Geräte anbinden

### Linux (rsyslog):
```bash
echo "*.* @<GRAYLOG-IP>:5140;RSYSLOG_SyslogProtocol23Format" | \
  sudo tee /etc/rsyslog.d/50-graylog.conf
sudo systemctl restart rsyslog
```

### Windows (Winlogbeat):
```yaml
output.logstash:
  hosts: ["<GRAYLOG-IP>:5044"]
```

### Cisco:
```
logging host <GRAYLOG-IP> transport udp port 514
logging trap informational
logging facility local5
```

---

## 🌐 Netzwerk-Routing (Dual-NIC)

### Problem das aufgetreten ist:
Bei zwei aktiven Netzwerk-Interfaces können **zwei Default-Routen** entstehen → DNS-Auflösung schlägt fehl!

### Lösung:
```bash
# Falsche Default-Route entfernen
sudo ip route del default via <MANAGEMENT-GW> dev ens33

# Permanent in Netplan:
sudo nano /etc/netplan/00-installer-config.yaml
```
```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses: [<MANAGEMENT-IP>/24]
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
      # KEIN Gateway auf Management-Interface!
    ens34:
      dhcp4: yes
      # Default-Route nur hier via DHCP
```
```bash
sudo netplan apply
```

---

## 📊 Dashboards & Suche

### Wichtige Suchbegriffe:
```
# Geblockte Logs
action:deny OR action:block OR action:dropped

# Nach VDOM filtern
facility:local1    → VDOM 1
facility:local2    → VDOM 2

# Kritische Logs
level:0 OR level:1 OR level:2

# Bestimmte Quell-IP
srcip:x.x.x.x AND action:deny
```

### Dashboard für geblockte Logs:
1. Search → `action:deny`
2. Add to Dashboard → **Message Count** (Anzahl)
3. Add to Dashboard → **Message Table** (Tabelle)
4. Add to Dashboard → **Aggregation** → Field: `srcip` → Bar Chart

---

## 🔔 Alerting

```
Alerts → Event Definitions → Add
→ Bedingung: message count > 100 in 5 Minuten
→ Filter: action:deny
→ Notification: E-Mail / Slack / Teams Webhook
```

---

## 🔍 Troubleshooting

### Services prüfen:
```bash
sudo systemctl status mongod opensearch graylog-server
sudo journalctl -u graylog-server -n 50 --no-pager
```

### Logs kommen nicht an:
```bash
# Testlog senden:
echo "<14>$(date '+%b %d %H:%M:%S') test app: Testmessage" | \
  nc -u 127.0.0.1 5140

# Ports prüfen:
sudo ss -tlnp | grep 9000
sudo ss -ulnp | grep 5140
```

### OpenSearch prüfen:
```bash
curl -X GET "http://localhost:9200/_cluster/health?pretty"
```

---

## ✅ Was ich dabei gelernt habe

- 🔧 Installation & Konfiguration eines komplexen Log-Stacks (Graylog + OpenSearch + MongoDB)
- 🌐 Netzwerk-Routing Probleme bei Dual-NIC Systemen diagnostiziert und behoben
- 🔥 FortiGate Multi-VDOM Syslog-Konfiguration
- 📊 Dashboards und Alerting konfiguriert
- 🖥️ VM-Deployment auf VMware vSphere/ESXi
- 🐛 Systematisches Troubleshooting (Logs, Ports, Routing, Konfiguration)
- 📝 Technische Dokumentation erstellt

---

## 📚 Verwendete Technologien

![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-orange)
![Graylog](https://img.shields.io/badge/Graylog-7.1-blue)
![OpenSearch](https://img.shields.io/badge/OpenSearch-2.15-yellow)
![MongoDB](https://img.shields.io/badge/MongoDB-8.x-green)
![VMware](https://img.shields.io/badge/VMware-vSphere-blue)
![FortiGate](https://img.shields.io/badge/FortiGate-7.4-red)

---

*Projekt durchgeführt in einer Lab-Umgebung*
*Alle IPs, Hostnamen und sensible Daten wurden anonymisiert*
 
Ausgabe
 

{
  "status": "success",
  "id": "740e5d25-cb26-4cc3-9fe6-1a9b4b28662d",
  "title": "GitHub – Graylog Setup (Anonymisiert / Portfolio)",
  "created_at": 1784650724514663200
}
