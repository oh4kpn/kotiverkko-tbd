# Verkkokaavio

## Internet / WAN
| Provider | WAN | UXG Max Port |
|----------|-----|--------------|
| DNA | WAN 1 | Port 5 |
| Elisa | WAN 2 | Port 4 |
| Telia | WAN 3 | Port 3 |

---

## UXG Max
| Port | Connection |
|------|------------|
| 5 | WAN 1 (DNA) 2.5GbE  |
| 4 | WAN 2 (Elisa) 2.5GbE |
| 3 | WAN 3 (Telia) 2.5GbE  |
| 2 | WAN 4 Trunk → Vintti-Runko 2.5GbE  |
| 1 | Empty |

---

## Vintti-Runko
| Port | Connection | Type |
|------|------------|------|
| 1 |  |  |
| 2 | 2,5GE SFP to UXG MAX | Trunk 2.5GbE |
| 3 |  | |
| 4 | 2,5GE SFP to Olohuone | Trunk 2.5GbE |
| 5 | | |
| 6 | 2,5GE SFP to Työhuone | Trunk 2.5GbE |
| 7 | |  |
| 8 | 2,5GE SFP to Suurkeittiö | Trunk 2.5GbE |
| 9 |  |  |
| 10 | 10GE SFP to Proxmox Asus | Trunk 10GbE |
| 11 |  | |
| 12 | 0GE DAC to Vintti 52 | Trunk 10GbE |

---

## SW-Vintti-52
| Ports | Device |
|------|--------|
| 1-12 | Reolink |
| 13-24 | Unifi Protect |
| 25-26 | Lennostin |
| 27-28 | Linnustin |
| 29-30 | Axis |
| 52 | |

---

## Asus 
| Port | Device |
|------|--------|
| 1 | pve-hp 2,5GbE |
| 2 | pve-dell-1 2,5GbE |
| 3 | pve-dell-2 2,5GbE |
| 4 | macmini-m1 2,5GbE |
| 5 | |
| 6 | |
| 7 | UPS GbE |
| 9 | Kaapisto-120 10GbE |
| 10 | Trunk to Vintti-runkko 10GbE |


---

## SW-Olo
| Port | Device |
|------|--------|
| 1 | RuuviGW |
| 6 | AP-Olohuone (Trunk) GbE|
| 7 | SW-Olohuone-AV (Trunk) GbE |
| 8 | Trunk → Vintti-8 GbE |

---

## SW-Olohuone-AV
| Port | Device |
|------|--------|
| 1 | SW-Olo-8 (Trunk) GbE|
| 2 | PS3 GbE|
| 3 | Samsung |
| 4 | Strong Streamer |
| 5 | Onkyo |

---

## SW-Tyo
| Port | Device |
|------|--------|
| 1 | UPS |
| 2 | Hamy-Work |
| 3 | Gisu-Work |
| 4 | Levypurkki 60 GbE |
| 5 | Levypurkki 120 GbE |
| 6 | Pelikone |
| 7 | AP-Tyohuone (Trunk) GbE |
| 8 | Trunk → Vintti-8 GbE |

---

## Topologia

```
Internet
   │
   └── UXG Max
        │
        └── Vintti-Runko
             ├── Olohuone (2.5G)
             ├── Työhuone (2.5G)
             ├── Suurkeittiö (2.5G)
             ├── Proxmox Asus (10G)
             ├── Vintti-52 (10G)
                 ├── Cloudkey
                 ├── Sisu
                 └── Reolink
