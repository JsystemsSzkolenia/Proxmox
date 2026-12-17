# Zestaw zadań 003

Skonfigurujesz zaporę klastra `DemoCluster` i sieci SDN w Proxmox VE. W OPNsense ustawisz routing między sieciami. Na koniec zadbasz o wysoką dostępność (HA) kontenerów i kopie zapasowe ich danych.

## Spis zadań

1. [Zapora sieciowa klastra](#zadanie-1-zapora-sieciowa-klastra)
2. [Strefy Simple dla frontendu i backendu](#zadanie-2-strefy-simple-dla-frontendu-i-backendu)
3. [Komunikacja i wysoka dostępność kontenerów](#zadanie-3-komunikacja-i-wysoka-dostępność-kontenerów)
4. [Przywrócenie maszyny wirtualnej z OPNsense](#zadanie-4-przywrócenie-maszyny-wirtualnej-z-opnsense)
5. [Strefa Simple i VLAN w OPNsense](#zadanie-5-strefa-simple-i-vlan-w-opnsense)
6. [Strefa VLAN w Proxmox VE](#zadanie-6-strefa-vlan-w-proxmox-ve)
7. [Strefa VXLAN w Proxmox VE](#zadanie-7-strefa-vxlan-w-proxmox-ve)
8. [Rozmieszczenie i ochrona danych kontenerów WWW](#zadanie-8-rozmieszczenie-i-ochrona-danych-kontenerów-www)

## Środowisko szkoleniowe

### Węzły Proxmox VE (PVE)

| Węzeł | Nazwa hosta | Adres IP na `vmbr0` | Adres IP na `clusterbr1` |
| --- | --- | --- | --- |
| Proxmox01 | `pvedemo01` | `192.168.254.100` | `192.168.255.100` |
| Proxmox02 | `pvedemo02` | `192.168.254.101` | `192.168.255.101` |
| Proxmox03 | `pvedemo03` | `192.168.254.102` | `192.168.255.102` |

**Proxmox Backup Server (PBS)** działa na hoście `pvedemo01pbs`. Interfejs `enp1s0` ma adres IP `192.168.254.103`.

---
<br />
<br />

### Dostępne magazyny danych

| Magazyn | Typ | Lokalizacja |
| --- | --- | --- |
| `local` | Directory | Każdy węzeł PVE |
| `local-lvm` | LVM-Thin | Każdy węzeł PVE |
| `zfs-single-disk` | ZFS | Każdy węzeł PVE |
| `zfs-raidz1` | ZFS | Każdy węzeł PVE |
| `democeph` | Ceph | Każdy węzeł PVE |
| `pbs-raidz1` | Proxmox Backup Server | `pvedemo01pbs` |

W [zadaniu 8](#zadanie-8-rozmieszczenie-i-ochrona-danych-kontenerów-www) wykorzystasz także magazyny `lvm-thin-single-disk` i `demonfs`.

---
<br />
<br />

### Ustawieni hasla na kontnerze

Zaloguj sie do proxmox SSH:
jak root wydaj polecenie:

```bash
pct enter <ID_kontenera>
```

potem w kontnerze

```bash
passwd root
```

i ustaw swoje haslo jakie chcesz.



## Zadanie 1. Zapora sieciowa klastra

Skonfiguruj zaporę sieciową (**Firewall**) na poziomie **Datacenter** w działającym klastrze `DemoCluster`. Ogranicz dostęp z zewnątrz do Proxmox VE i zachowaj komunikację między węzłami.

1. Sprawdź, jakie usługi działają na każdym węźle i jakiego ruchu sieciowego wymagają.
2. Zezwól na komunikację między węzłami klastra oraz na dostęp do Proxmox VE z adresów IP wymienionych w tabeli.
3. Zablokuj pozostałe połączenia przychodzące z zewnątrz.

| Zaufany adres IP | Rola w sieci |
| --- | --- |
| `192.168.254.1/32` | Brama sieci podłączonej do `vmbr0` |
| `192.168.255.1/32` | Brama sieci podłączonej do `clusterbr1` |
| `192.168.254.103/32` | Proxmox Backup Server |

> **Przed włączeniem zapory** upewnij się, że reguły pozwolą Ci zachować dostęp administracyjny do klastra.

Włącz zaporę i sprawdź, czy węzły nadal się komunikują. Przetestuj dostęp z adresu zaufanego oraz z adresu spoza listy.

ROZWIAZANIE:

wklej:
```bash
nano /etc/pve/firewall/cluster.fw
```

```bash
[OPTIONS]

enable: 1

[ALIASES]

s254 192.168.254.0/24
s255 192.168.255.0/24

[IPSET gw254]

192.168.254.1 # gw254

[IPSET gw255]

192.168.255.1 # gw255

[IPSET pbs254]

192.168.254.103 # pbs

[IPSET proxmox254]

192.168.254.100 # proxmox01
192.168.254.101 # proxmox02
192.168.254.102 # proxmox03

[IPSET proxmox255]

192.168.255.100 # proxmox01
192.168.255.101 # proxmox02
192.168.255.102 # proxmox03

[RULES]

GROUP proxmox255 -i clusterbr1
GROUP proxmox254 -i vmbr0

[group proxmox254]

IN ACCEPT -source +dc/pbs254 -dest +dc/proxmox254 -log info
IN ACCEPT -source +dc/gw254 -dest +dc/proxmox254 -log info
IN ACCEPT -source +dc/proxmox254 -dest +dc/proxmox254 -log info

[group proxmox255]

IN ACCEPT -source +dc/proxmox255 -dest +dc/proxmox255 -log info
IN ACCEPT -source +dc/gw255 -dest +dc/proxmox255 -log info

```

---
<br />
<br />

## Zadanie 2. Strefy Simple dla frontendu i backendu

W sekcji **Datacenter → SDN** utwórz dwie strefy typu **Simple**. Sieć `vzfront` ma zapewniać dostęp do Internetu, a sieć `vzback` ma działać bez dostępu do Internetu.

1. W sekcji **Zones** utwórz strefy `zfront` i `zback`. W obu ustaw **IPAM** na `PVE`, włącz **Automatic DHCP** i wybierz wszystkie trzy węzły klastra.
2. W sekcji **VNets** utwórz po jednej sieci w każdej strefie. Ustaw nazwy i aliasy zgodnie z tabelą.
3. W sekcji **Subnets** dodaj do każdej sieci odpowiednią podsieć. Ustaw adres bramy, zakres DHCP i opcję **SNAT**.

| Parametr | Frontend | Backend |
| --- | --- | --- |
| Strefa (**Zone**) | `zfront` | `zback` |
| Nazwa sieci (**VNet**) | `vzfront` | `vzback` |
| Alias | `vzfront` | `vzback` |
| Podsieć (**Subnet**) | `10.0.0.0/24` | `10.1.1.0/24` |
| Brama (**Gateway**) | `10.0.0.1` | `10.1.1.1` |
| Zakres DHCP (**DHCP Range**) | `10.0.0.100-10.0.0.200` | `10.1.1.100-10.1.1.200` |
| **SNAT** | Włączony | Wyłączony |

---
<br />
<br />

## Zadanie 3. Komunikacja i wysoka dostępność kontenerów

W każdym środowisku utwórz parę kontenerów lub maszyn wirtualnych. Podłącz frontend do sieci `vzfront`, a backend do `vzback`. W tabeli znajdziesz nazwy kontenerów dla każdego środowiska.

| Środowisko | Frontend (`vzfront`) | Backend (`vzback`) |
| --- | --- | --- |
| **TEST** | `ct-frontend-test` | `ct-backend-test` |
| **DEV** | `ct-frontend-dev` | `ct-backend-dev` |
| **PROD** | `ct-frontend-prod` | `ct-backend-prod` |

### Reguły komunikacji

Dla każdej pary kontenerów zastosuj te same reguły zapory.

- **Frontend** może komunikować się ze wszystkimi hostami w sieci `vzfront`, z Internetem oraz z kontenerem backendowym z tego samego środowiska.
- **Backend** może komunikować się wyłącznie z kontenerem frontendowym z tego samego środowiska.

### Rozmieszczenie kontenerów i polityka HA

| Środowisko | Węzeł lub reguła wyboru węzła | Wymagana dostępność |
| --- | --- | --- |
| **TEST** | Oba kontenery na **Proxmox03** | Kontenery nie muszą działać przez cały czas. |
| **DEV** | **Proxmox03** (preferowany), **Proxmox02** (zapasowy) | W razie awarii **Proxmox03** oba kontenery mają automatycznie uruchomić się na **Proxmox02**. |
| **PROD** | Dowolny węzeł klastra | Oba kontenery mają działać przez cały czas. |

Skonfiguruj HA zgodnie z tabelą. Sprawdź, czy zapora zezwala na komunikację w obrębie każdej pary i blokuje dostęp do backendu z pozostałych środowisk.

---
<br />
<br />

## Zadanie 4. Przywrócenie maszyny wirtualnej z OPNsense

Wspólnie z prowadzącym przywróć maszynę wirtualną z systemem **OPNsense**. Prowadzący poda identyfikator maszyny (VMID) i omówi kolejne kroki konfiguracji.

---
<br />
<br />

## Zadanie 5. Strefa Simple i VLAN w OPNsense

### Konfiguracja w Proxmox VE

1. Utwórz strefę typu **Simple** o identyfikatorze `zsvlan`.
2. Ustaw **IPAM** na `PVE`, włącz **Automatic DHCP** i wybierz węzły **Proxmox01**, **Proxmox02** i **Proxmox03**.
3. W strefie `zsvlan` utwórz sieć **VNet** o nazwie `szvlan`. Jako alias wpisz `szvlan`.
4. Podłącz maszynę wirtualną z OPNsense do sieci `szvlan`.

### Konfiguracja w OPNsense

Utwórz VLAN dla podsieci `10.2.2.0/24`. Skonfiguruj routing tak, aby urządzenia w tej podsieci mogły komunikować się z innymi sieciami i korzystać z Internetu.

### Rozmieszczenie kontenerów

Podłącz do tego VLAN-u kontenery `ct-simplev-test`, `ct-simplev-dev` i `ct-simplev-prod`. Skonfiguruj je tak, aby każdy uruchamiał się na innym węźle Proxmox VE.

---
<br />
<br />

## Zadanie 6. Strefa VLAN w Proxmox VE

W sekcji **SDN** utwórz strefę typu **VLAN**, a następnie dodaj do niej sieć `vlan10`.

| Element | Parametr | Wartość |
| --- | --- | --- |
| Strefa | ID | `zvlan` |
| Strefa | Bridge | `vmbr0` |
| Strefa | IPAM | `PVE` |
| VNet | Nazwa i alias | `vlan10` |
| VNet | Zone | `zvlan` |
| VNet | Tag | Wybierz wartość **inną niż 10**. |
| VNet | VLAN Aware | Włącz |

1. Na moście `vmbr0` włącz opcję **VLAN Aware** i zezwól na ruch ze wszystkich VLAN-ów.
2. Podłącz maszynę wirtualną z OPNsense do sieci `vlan10`.
3. W OPNsense skonfiguruj routing i reguły zapory dla podsieci `10.10.10.0/24`. Zapewnij komunikację z innymi sieciami oraz dostęp do Internetu.
4. Podłącz do sieci `vlan10` kontenery `ct-vlan10-test`, `ct-vlan10-dev` i `ct-vlan10-prod`. Skonfiguruj je tak, aby każdy uruchamiał się na innym węźle Proxmox VE.

---
<br />
<br />

## Zadanie 7. Strefa VXLAN w Proxmox VE

W sekcji **SDN** utwórz strefę typu **VXLAN**, a następnie dodaj do niej sieć `vxlan30`.

| Element | Parametr | Wartość |
| --- | --- | --- |
| Strefa | ID | `zvxlan` |
| Strefa | Peer Address List | Wpisz adresy IP trzech węzłów Proxmox VE. |
| Strefa | IPAM | `PVE` |
| VNet | Nazwa i alias | `vxlan30` |
| VNet | Zone | `zvxlan` |
| VNet | Tag | Wybierz wartość **inną niż 30**. |
| VNet | VLAN Aware | Włącz |

1. Sprawdź, czy na moście `vmbr0` jest włączona opcja **VLAN Aware** i czy most przepuszcza ruch ze wszystkich VLAN-ów.
2. Podłącz maszynę wirtualną z OPNsense do sieci `vxlan30`.
3. W OPNsense skonfiguruj routing i reguły zapory dla podsieci `10.30.30.0/24`. Zapewnij komunikację z innymi sieciami oraz dostęp do Internetu.
4. Podłącz do sieci `vxlan30` kontenery `ct-vxlan-test`, `ct-vxlan-dev` i `ct-vxlan-prod`. Skonfiguruj je tak, aby każdy uruchamiał się na innym węźle Proxmox VE.

---
<br />
<br />

## Zadanie 8. Rozmieszczenie i ochrona danych kontenerów WWW

Skonfiguruj po trzy kontenery WWW w każdym środowisku. Nazwy kontenerów składają się z nazwy bazowej (`ct01-www`, `ct02-www` lub `ct03-www`) i oznaczenia środowiska. Umieść dyski kontenerów w magazynach wskazanych w tabeli.

| Środowisko | Kontenery | Magazyn dysków |
| --- | --- | --- |
| **TEST** | `ct01-www-test`, `ct02-www-test`, `ct03-www-test` | `lvm-thin-single-disk` |
| **DEV** | `ct01-www-dev`, `ct02-www-dev`, `ct03-www-dev` | `zfs-raidz1` |
| **PROD** | `ct01-www-prod`, `ct02-www-prod`, `ct03-www-prod` | `democeph` |

### TEST — jeden węzeł

Uruchom wszystkie trzy kontenery TEST na jednym węźle Proxmox VE.

### DEV — replikacja i wysoka dostępność

1. Włącz replikację wszystkich trzech kontenerów DEV.
2. Skonfiguruj HA tak, aby kontenery były stale dostępne i mogły działać na dowolnym węźle klastra.
3. Zaplanuj cotygodniowe tworzenie kopii zapasowych wszystkich trzech kontenerów w magazynie `demonfs`.

### PROD — rozmieszczenie i kopie zapasowe

1. Ustaw regułę HA, która wymusi uruchamianie dwóch kontenerów PROD na różnych węzłach.
2. W Proxmox VE skonfiguruj magazyn `pbs` jako miejsce docelowe kopii zapasowych. Wykorzystaj zasoby przygotowane wcześniej na serwerze PBS.
3. Zaplanuj tworzenie kopii zapasowych wszystkich kontenerów PROD **codziennie o 09:00, 12:00 i 18:00**.
4. Włącz szyfrowanie kopii zapasowych i skonfiguruj ich weryfikację.
5. Ustaw retencję kopii zapasowych zgodnie z tabelą.

| Rodzaj kopii | Ile ostatnich kopii zachować? |
| --- | ---: |
| Dzienne | 7 |
| Tygodniowe | 4 |
| Miesięczne | 12 |
| Roczne | 1 |

---
<br />
<br />

## Zadanie 9:

Skonfiguruj tak klaster w Proxmox VE, aby w przypadku wystąpienia problemów z którymś węzłem uruchamiał lub przenosił kontenery na inny dostępny węzeł.
Na przykład uruchom maitenace mode na jednym z węzłów i sprawdź, czy kontenery zostaną przeniesione na inne dostępne węzły.

Polecenie do włączenia trybu konserwacji na węźle:
```bash
ha-manager crm-command node-maintenance enable <nazwa_wezla>
```
Polecenie do wyłączenia trybu konserwacji na węźle:
```bash
ha-manager crm-command node-maintenance disable <nazwa_wezla>
```