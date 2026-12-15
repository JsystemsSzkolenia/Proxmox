# Zestaw zadań 002

W tym zestawie skonfigurujesz sieć i klaster Proxmox VE, przydzielisz użytkownikom dostęp do zasobów oraz przetestujesz migrację, replikację i wysoką dostępność. Ostatnie ćwiczenia dotyczą systemu Ceph i sieci SDN.

Wykonuj zadania samodzielnie. W razie trudności skorzystaj z materiałów szkoleniowych lub poproś o pomoc prowadzącego.

## Środowisko szkoleniowe

| Instancja | Nazwa hosta | Adres IP | Interfejs |
| --- | --- | --- | --- |
| Proxmox01 | `pvedemo01` | `192.168.254.100` | `vmbr0` |
| Proxmox02 | `pvedemo02` | `192.168.254.101` | `vmbr0` |
| Proxmox03 | `pvedemo03` | `192.168.254.102` | `vmbr0` |
| Proxmox Backup Server (PBS) | `ppvedemo01pbs` | `192.168.254.103` | `enp1s0` |

## Spis zadań

1. [Most sieciowy vmbr1](#zadanie-1-most-sieciowy-vmbr1)
2. [Zapora sieciowa na poziomie Datacenter](#zadanie-2-zapora-sieciowa-na-poziomie-datacenter)
3. [Zapora sieciowa kontenerów na Proxmox01](#zadanie-3-zapora-sieciowa-kontenerów-na-proxmox01)
4. [Klaster Proxmox VE](#zadanie-4-klaster-proxmox-ve)
5. [Magazyny ZFS i LVM-Thin](#zadanie-5-magazyny-zfs-i-lvm-thin)
6. [Uruchomienie klastra za pomocą Ansible](#zadanie-6-uruchomienie-klastra-za-pomocą-ansible)
7. [Użytkownicy, grupy i uprawnienia](#zadanie-7-użytkownicy-grupy-i-uprawnienia)
8. [Pule zasobów](#zadanie-8-pule-zasobów)
9. [Maszyna wirtualna z cloud-init](#zadanie-9-maszyna-wirtualna-z-cloud-init)
10. [Migracja maszyny wirtualnej](#zadanie-10-migracja-maszyny-wirtualnej)
11. [Replikacja maszyny wirtualnej i kontenerów](#zadanie-11-replikacja-maszyny-wirtualnej-i-kontenerów)
12. [Wysoka dostępność (HA) i reguły rozmieszczania zasobów](#zadanie-12-wysoka-dostępność-ha-i-reguły-rozmieszczania-zasobów)
13. [Kopie zapasowe w klastrze Proxmox VE](#zadanie-13-kopie-zapasowe-w-klastrze-proxmox-ve)
14. [Konfiguracja Ceph](#zadanie-14-konfiguracja-ceph)
15. [Strefa Simple w sieci SDN](#zadanie-15-strefa-simple-w-sieci-sdn)
16. [OPNsense w sieci SDN](#zadanie-16-opnsense-w-sieci-sdn)
17. [Sieci VLAN w strefie SDN](#zadanie-17-sieci-vlan-w-strefie-sdn)
18. [Strefa VXLAN w sieci SDN](#zadanie-18-strefa-vxlan-w-sieci-sdn)

---
<br />
<br />

## Zadanie 1: Most sieciowy vmbr1

Na każdej instancji Proxmox VE utwórz most `vmbr1` do komunikacji w sieci wewnętrznej. Do mostu podłącz interfejs fizyczny `enp1s0`. Adres IP mostu dobierz zgodnie z tabelą.

| Instancja | Most sieciowy | Interfejs fizyczny | Adres IP mostu |
| --- | --- | --- | --- |
| Proxmox01 | `vmbr1` | `enp1s0` | `192.168.255.100/24` |
| Proxmox02 | `vmbr1` | `enp1s0` | `192.168.255.101/24` |
| Proxmox03 | `vmbr1` | `enp1s0` | `192.168.255.102/24` |

Sprawdź komunikację między instancjami w obu sieciach — `192.168.254.0/24` i `192.168.255.0/24`.

---
<br />
<br />

## Zadanie 2: Zapora sieciowa na poziomie Datacenter

Na poziomie **Datacenter** skonfiguruj zaporę sieciową (**Firewall**). Wykorzystaj zestaw adresów IP (**IPSet**), aliasy oraz grupę reguł (**Security Group**).

### Wymagane reguły

| Komunikacja | Oczekiwany wynik |
| --- | --- |
| Między instancjami **Proxmox01**, **Proxmox02** i **Proxmox03** | Dozwolona |
| Między instancjami Proxmox VE a serwerem PBS | Dozwolona |
| Z pozostałych hostów w sieci do instancji Proxmox VE | Zablokowana |

### Przykładowa konfiguracja

1. Utwórz zestaw **IPSet** z adresami IP wszystkich instancji Proxmox VE.
2. Utwórz alias dla adresu IP serwera PBS.
3. Utwórz grupę **Security Group** dla Proxmox VE. Dodaj do niej reguły zezwalające na komunikację między instancjami oraz z serwerem PBS.
4. Włącz zaporę na poziomie **Datacenter**.

Przetestuj połączenia i porównaj wyniki z wymaganiami w tabeli.

---
<br />
<br />

## Zadanie 3: Zapora sieciowa kontenerów na Proxmox01

Skonfiguruj zaporę dla kontenerów uruchomionych na **Proxmox01**. Zezwól na komunikację wyłącznie między tymi kontenerami a ich hostem. Zablokuj połączenia z pozostałymi hostami.

Po zastosowaniu reguł sprawdź, czy kontenery mogą się komunikować z hostem **Proxmox01** i czy zapora blokuje połączenia z innych hostów.

---
<br />
<br />

## Zadanie 4: Klaster Proxmox VE

Utwórz klaster z trzech węzłów. W Proxmox VE wszystkie węzły klastra są równorzędne.

> **Na węzłach działają już kontenery.** Uwzględnij je, planując dołączenie węzłów do klastra.

### Tworzenie klastra

1. Utwórz klaster na **Proxmox01**.
2. Dołącz do klastra **Proxmox02**, a następnie **Proxmox03**.
   - Aby połączyć się z istniejącym klastrem, podaj adres IP węzła **Proxmox01**.
   - Dla każdego łącza wybierz adres IP dołączanego węzła z odpowiedniej podsieci.
3. Skonfiguruj redundantne połączenie między węzłami. Wykorzystaj obie sieci — `192.168.254.0/24` i `192.168.255.0/24`.
4. Dostosuj reguły zapory, aby zezwalały na wymagany ruch między adresami IP węzłów na obu interfejsach.

### Sprawdzenie konfiguracji

- Sprawdź stan klastra i upewnij się, że na liście widnieją wszystkie trzy węzły.
- Przetestuj komunikację między węzłami.
- Sprawdź działanie skonfigurowanych wcześniej magazynów, zwłaszcza tych, w których przechowujesz zaszyfrowane kopie zapasowe.
- Upewnij się, że kontenery działają poprawnie.

---
<br />
<br />

## Zadanie 5: Magazyny ZFS i LVM-Thin

Na każdym z trzech węzłów klastra skonfiguruj magazyny zgodnie z tabelą.

| Typ magazynu | Konfiguracja | Liczba dysków | Pojemność każdego dysku | Nazwa magazynu |
| --- | --- | ---: | ---: | --- |
| `ZFS` | `Single Disk` | 1 | 100 GB | `zfs-single-disk` |
| `ZFS` | `RAIDZ1` | 3 | 160 GB | `zfs-raidz1` |
| `LVM-Thin` | `Single Disk` | 1 | 100 GB | `lvm-thin-single-disk` |

Uruchom po jednym kontenerze testowym na każdym węźle. Umieść dyski kontenerów w przygotowanych magazynach i sprawdź, czy magazyny działają poprawnie.

---
<br />
<br />

## Zadanie 6: Uruchomienie klastra za pomocą Ansible

Uruchom klaster za pomocą Ansible. Skorzystaj z repozytorium przygotowanego na maszynie `STUDENT`.

Po zakończeniu konfiguracji sprawdź, czy na każdym węźle Proxmox VE pojawił się interfejs `clusterbr1` w sieci `192.168.255.0/24`. Porównaj adresy IP i nazwy interfejsów z tabelą.

| Instancja | Nazwa hosta | Adres IP | Interfejs |
| --- | --- | --- | --- |
| Proxmox01 | `pvedemo01` | `192.168.254.100` | `vmbr0` |
| Proxmox02 | `pvedemo02` | `192.168.254.101` | `vmbr0` |
| Proxmox03 | `pvedemo03` | `192.168.254.102` | `vmbr0` |
| Proxmox Backup Server | `ppvedemo01pbs` | `192.168.254.103` | `enp1s0` |
| Proxmox01 | `pvedemo01` | `192.168.255.100` | `clusterbr1` |
| Proxmox02 | `pvedemo02` | `192.168.255.101` | `clusterbr1` |
| Proxmox03 | `pvedemo03` | `192.168.255.102` | `clusterbr1` |

---
<br />
<br />

## Zadanie 7: Użytkownicy, grupy i uprawnienia

Utwórz w klastrze konta użytkowników i grupy. Przypisz każdego użytkownika do grupy wskazanej w tabeli.

| Użytkownik | Grupa |
| --- | --- |
| `user-admin01` | `Administrator` |
| `user-operator01` | `Operator` |
| `user-viewer01` | `Guest` |
| `user-guest01` | `Guest` |
| `userpdev01` | `Developers` |
| `user-tester01` | `Testers` |
| `user-manager01` | `Managers` |
| `user-auditor01` | `Auditors` |

1. W polu **Realm** wybierz dla wszystkich kont **Proxmox VE Authentication Server**.
2. Ustaw silne hasło dla każdego użytkownika.
3. Dobierz wbudowane role Proxmox VE do obowiązków użytkowników w poszczególnych grupach.
4. Nadaj uprawnienia **grupom**.

Na każdym węźle klastra utwórz po jednym dodatkowym kontenerze. Skorzystaj ze skonfigurowanych wcześniej magazynów.

---
<br />
<br />

## Zadanie 8: Pule zasobów

1. W sekcji **Datacenter → Pools** utwórz kilka pul zasobów.
2. Przypisz do nich odpowiednie **maszyny wirtualne, kontenery i magazyny**.
3. Skonfiguruj dostęp użytkowników do poszczególnych pul.

Porównaj widoczność zasobów na trzech kontach. Wybierz dwa konta z różnymi uprawnieniami do tej samej puli oraz jedno konto bez dostępu do niej.

---
<br />
<br />

## Zadanie 9: Maszyna wirtualna z cloud-init

Utwórz maszynę wirtualną z cloud-init bez instalowania systemu z obrazu ISO. Użyj [skryptu Multi-CloudInit](https://bitbucket.org/helppointit/proxmox_quick_configuration/src/main/Virtual%20Machine/cloud-init-configuration/Multi-CloudInit/).

1. Przygotuj magazyn NFS lub magazyn lokalny do przechowywania plików typu `snippet` dla cloud-init.
2. Upewnij się, że wszystkie węzły klastra mają dostęp do magazynu i widzą w nim te same pliki.
3. Uruchom skrypt. Jako magazyn dysku maszyny wirtualnej wybierz `lvm-thin-single-disk`.

---
<br />
<br />

## Zadanie 10: Migracja maszyny wirtualnej

Do obu testów wykorzystaj maszynę wirtualną z [zadania 9](#zadanie-9-maszyna-wirtualna-z-cloud-init).

### Migracja między węzłami

1. Przeprowadź migrację na żywo (*live migration*) między węzłami klastra. Jako magazyn docelowy wybierz `lvm-thin-single-disk`.
2. Sprawdź, czy po migracji maszyna działa poprawnie i czy zachowała ustawienia cloud-init.

### Zmiana magazynu

W osobnym teście przenieś dysk maszyny z magazynu `lvm-thin-single-disk` do `zfs-single-disk` lub `zfs-raidz1`. Wykonaj tę operację bez migracji maszyny na żywo.

---
<br />
<br />

## Zadanie 11: Replikacja maszyny wirtualnej i kontenerów

W tym ćwiczeniu replikacja wymaga magazynów ZFS. Przygotuj taki magazyn na każdym węźle klastra.

### Replikacja na magazynach ZFS

1. Sprawdź, czy wszystkie dyski maszyny wirtualnej przeznaczone do replikacji znajdują się w magazynach ZFS. Jeśli któryś dysk znajduje się w magazynie innego typu, przenieś go do magazynu ZFS.
2. Skonfiguruj i przetestuj replikację maszyny wirtualnej oraz kontenerów, których dyski znajdują się w magazynach ZFS.

### Próba replikacji kontenera poza ZFS

Wybierz kontener, którego dysk znajduje się w magazynie innego typu niż ZFS. Spróbuj skonfigurować i uruchomić replikację tego kontenera. Porównaj wynik z poprzednim testem.

---
<br />
<br />

## Zadanie 12: Wysoka dostępność (HA) i reguły rozmieszczania zasobów

Skonfiguruj wysoką dostępność (*High Availability*, HA) dla maszyn wirtualnych i kontenerów w klastrze Proxmox VE.

Utwórz sześć kontenerów z systemem **Ubuntu 26.04**. Nie musisz instalować w nich dodatkowego oprogramowania.

| Kontener | Wymagane rozmieszczenie |
| --- | --- |
| `ct-ubuntu-26-04-1` | Wyłącznie na węźle **Proxmox01** |
| `ct-ubuntu-26-04-2` | Wyłącznie na węźle **Proxmox02** |
| `ct-ubuntu-26-04-3` | Wyłącznie na węźle **Proxmox03** |
| `ct-bazadanych-01` | Na innym węźle niż `ct-bazadanych-02` |
| `ct-bazadanych-02` | Na innym węźle niż `ct-bazadanych-01` |
| `ct-ubuntu-26-04-4` | Na dowolnym węźle klastra |

1. Dodaj wszystkie sześć kontenerów w sekcji **HA → Resources**.
2. Skonfiguruj reguły **Node Affinity Rules** lub **Resource Affinity Rules** tak, aby kontenery uruchamiały się zgodnie z wymaganiami w tabeli.

---
<br />
<br />

## Zadanie 13: Kopie zapasowe w klastrze Proxmox VE

### Konfiguracja w Proxmox VE

1. Ponownie dodaj magazyn PBS do klastra.
2. W sekcji **Datacenter** skonfiguruj zadania tworzenia kopii zapasowych maszyn wirtualnych i kontenerów.
3. Określ harmonogram, wybierz docelowy magazyn PBS i ustaw zasady przechowywania kopii.
4. Włącz szyfrowanie kopii zapasowych.

### Konfiguracja na serwerze PBS

Skonfiguruj weryfikację kopii zapasowych oraz usuwanie nieużywanych danych (*Garbage Collection*, GC).

### Test przywracania

Sprawdź, czy kopie powstają zgodnie z harmonogramem i czy obowiązują ustalone zasady przechowywania. Przetestuj przywracanie danych z kopii.

---
<br />
<br />

## Zadanie 14: Konfiguracja Ceph

Skonfiguruj system pamięci masowej Ceph w klastrze Proxmox VE.

---
<br />
<br />

## Zadanie 15: Strefa Simple w sieci SDN

1. W klastrze Proxmox VE utwórz strefę SDN typu **Simple**.
2. Uruchom w niej kontenery i sprawdź, jak działa komunikacja między nimi.

---
<br />
<br />

## Zadanie 16: OPNsense w sieci SDN

Skonfiguruj i uruchom maszynę wirtualną z systemem **OPNsense**. Przetestuj jej działanie w sieci SDN.

---
<br />
<br />

## Zadanie 17: Sieci VLAN w strefie SDN

1. Skonfiguruj kilka sieci VLAN w strefie SDN.
2. Przypisz kontenery i maszyny wirtualne do odpowiednich sieci VLAN.
3. Przetestuj komunikację w obrębie każdego VLAN-u oraz izolację ruchu między sieciami VLAN.

---
<br />
<br />

## Zadanie 18: Strefa VXLAN w sieci SDN

1. Skonfiguruj strefę SDN typu **VXLAN**.
2. Podłącz wybrane kontenery i maszyny wirtualne do sieci w tej strefie.
3. Sprawdź, czy kontenery i maszyny wirtualne mogą się ze sobą komunikować w sieci rozproszonej.

---
<br />
<br />