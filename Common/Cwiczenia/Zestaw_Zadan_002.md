# Zestaw zadań 002

Ten zestaw zawiera przykładowe zadania do samodzielnego wykonania przez uczestników szkolenia. Rozwiązując je, korzystaj z wiedzy zdobytej podczas zajęć. W razie trudności skonsultuj się z prowadzącym lub sięgnij do dodatkowych materiałów szkoleniowych.

## Środowisko szkoleniowe

| Instancja | Nazwa hosta (hostname) | Adres IP | Interfejs sieciowy |
| --- | --- | --- | --- |
| Proxmox01 | `pvedemo01` | `192.168.254.100` | `vmbr0` |
| Proxmox02 | `pvedemo02` | `192.168.254.101` | `vmbr0` |
| Proxmox03 | `pvedemo03` | `192.168.254.102` | `vmbr0` |
| Proxmox Backup Server | `ppvedemo01pbs` | `192.168.254.103` | `enp1s0` |

## Spis zadań

1. [Most sieciowy vmbr1](#zadanie-1-most-sieciowy-vmbr1)
2. [Firewall na poziomie Datacenter](#zadanie-2-firewall-na-poziomie-datacenter)
3. [Firewall kontenerów](#zadanie-3-firewall-kontenerów)
4. [Klaster Proxmox VE](#zadanie-4-klaster-proxmox-ve)
5. [Magazyny ZFS i LVM-Thin](#zadanie-5-magazyny-zfs-i-lvm-thin)
6. [Użytkownicy, grupy i uprawnienia](#zadanie-6-użytkownicy-grupy-i-uprawnienia)
7. [Pule zasobów](#zadanie-7-pule-zasobów)
8. [Maszyna wirtualna z cloud-init](#zadanie-8-maszyna-wirtualna-z-cloud-init)
9. [Migracja maszyny wirtualnej](#zadanie-9-migracja-maszyny-wirtualnej)
10. [Replikacja](#zadanie-10-replikacja)

---

## Zadanie 1: Most sieciowy vmbr1

Na każdej instancji Proxmox VE utwórz most sieciowy `vmbr1`, który będzie służył do komunikacji w sieci wewnętrznej. Połącz go z interfejsem `enp1s0` i przypisz mu odpowiedni adres IP:

| Instancja | Most sieciowy | Interfejs fizyczny | Adres IP mostu |
| --- | --- | --- | --- |
| Proxmox01 | `vmbr1` | `enp1s0` | `192.168.255.100/24` |
| Proxmox02 | `vmbr1` | `enp1s0` | `192.168.255.101/24` |
| Proxmox03 | `vmbr1` | `enp1s0` | `192.168.255.102/24` |

Po utworzeniu mostów sprawdź komunikację między instancjami w obu sieciach:

- `192.168.254.0/24`;
- `192.168.255.0/24`.

---

## Zadanie 2: Firewall na poziomie Datacenter

Skonfiguruj firewall tak, aby:

- komunikacja między instancjami **Proxmox01**, **Proxmox02** i **Proxmox03** była dozwolona;
- komunikacja z **Proxmox Backup Server** była dozwolona;
- komunikacja z innych hostów w sieci była zablokowana.

Przejdź do konfiguracji firewalla na poziomie **Datacenter** i wykorzystaj **IPSet**, aliasy oraz **Security Group**.

Przykładowy sposób przygotowania konfiguracji:

1. Utwórz IPSet zawierający adresy IP wszystkich instancji Proxmox VE.
2. Utwórz alias dla Proxmox Backup Server.
3. Utwórz Security Group dla Proxmox VE i dodaj reguły zezwalające na komunikację między instancjami oraz z PBS.
4. Aktywuj firewall na poziomie Datacenter.

Na koniec sprawdź działanie reguł, testując komunikację między instancjami Proxmox VE, z Proxmox Backup Server oraz z pozostałych hostów.

---

## Zadanie 3: Firewall kontenerów/maszyn wirtualnych

Skonfiguruj firewall uruchomionych kontenerów znajdujących się na **Proxmox01**. Zezwól na komunikację tych kontenerów wyłącznie z hostem **Proxmox01**, a komunikację z innymi hostami zablokuj.

Po zastosowaniu reguł sprawdź, czy kontenery mogą komunikować się z Proxmox01 oraz czy połączenia z innych hostów są blokowane.

---

## Zadanie 4: Klaster Proxmox VE

Utwórz klaster złożony z trzech węzłów: **Proxmox01**, **Proxmox02** i **Proxmox03**.

W Proxmox VE nie ma podziału na węzły typu master i slave. Wybierz jednak pierwszy węzeł, na którym zainicjujesz klaster:

1. Utwórz klaster na **Proxmox01**.
   1. Jezeli wybierzasz **Proxmox01** jako pierwszy węzeł, zainicjuj na nim klaster to pamietaj ze adresem klastra do ktorego sie laczysz bedzie jego adres IP a adres wezła do ktorego sie przyłaczasz bedzie jego adres IP. Pamietaj tez o poprwnym wskazaniu adresu IP w tej sieci w ktorej bedzie on wymagany.
2. Dołącz do niego **Proxmox02** 
3. Dołącz do niego **Proxmox03**.
4. Wykorzystaj adresy z obu sieci — `192.168.254.0/24` i `192.168.255.0/24` — do skonfigurowania redundantnego połączenia między węzłami.
5. Dostosuj reguły firewalla, aby zezwalały na wymagany ruch przez oba interfejsy i ich adresy IP.

> **Uwaga:** To ćwiczenie ma dodatkowe utrudnienie — na poszczególnych węzłach działają już kontenery. Uwzględnij to przy planowaniu dołączania węzłów do klastra.

Po utworzeniu klastra sprawdź:

- jego status oraz obecność wszystkich trzech węzłów;
- poprawność komunikacji między węzłami;
- działanie wcześniej skonfigurowanych magazynów, szczególnie magazynów kopii zapasowych z szyfrowaniem;
- poprawność działania kontenerów.

---

## Zadanie 5: Magazyny ZFS i LVM-Thin

Na wszystkich trzech węzłach działającego klastra — **Proxmox01**, **Proxmox02** i **Proxmox03** — skonfiguruj następujące magazyny:

| Typ magazynu | Konfiguracja | Dyski | Nazwa |
| --- | --- | --- | --- |
| `ZFS` | `Single Disk` | 1 dysk o pojemności 100 GB | `zfs-single-disk` |
| `ZFS` | `RAIDZ1` | 3 dyski o pojemności 160 GB każdy | `zfs-raidz1` |
| `LVM-Thin` | `Single Disk` | 1 dysk o pojemności 100 GB | `lvm-thin-single-disk` |

Na każdym węźle uruchom po jednym kontenerze testowym, korzystając z przygotowanych magazynów. Sprawdź, czy konfiguracja magazynów działa poprawnie.

---

## Zadanie 6: Użytkownicy, grupy i uprawnienia

Utwórz w klastrze użytkowników i grupy, aby przetestować zarządzanie dostępem do zasobów.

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

1. Dla wszystkich użytkowników wybierz realm **Proxmox VE Authentication Server**.
2. Dla każdego konta ustaw silne hasło.
3. Dobierz wbudowane role PVE najlepiej odpowiadające funkcjom użytkowników i ich grup.
4. Przypisz uprawnienia **grupom**.

---

## Zadanie 7: Pule zasobów

W sekcji **Datacenter → Pools** utwórz kilka pul zasobów. Przypisz do nich odpowiednie maszyny wirtualne, kontenery i magazyny, a następnie skonfiguruj dostęp dla użytkowników.

Porównaj widoczność zasobów dla:

- użytkownika mającego dostęp do danej puli;
- użytkownika bez dostępu do tej puli;
- użytkownika mającego dostęp do tej samej puli, ale z innymi uprawnieniami.

---

## Zadanie 8: Maszyna wirtualna z cloud-init

Utwórz maszynę wirtualną z cloud-init, umieszczając jej dysk na magazynie `lvm-thin-single-disk`.

Wykorzystaj [skrypt Multi-CloudInit do tworzenia maszyn wirtualnych](https://bitbucket.org/helppointit/proxmox_quick_configuration/src/main/Virtual%20Machine/cloud-init-configuration/Multi-CloudInit/).

Przed uruchomieniem skryptu:

1. Skonfiguruj magazyn NFS lub lokalny, aby umożliwiał przechowywanie plików typu `snippet` dla cloud-init.
2. Upewnij się, że magazyn jest dostępny na wszystkich węzłach klastra i zawiera na nich tę samą zawartość.

Następnie utwórz maszynę wirtualną za pomocą skryptu, wykorzystując cloud-init zamiast instalacji z obrazu ISO.

---

## Zadanie 9: Migracja maszyny wirtualnej

### Migracja między węzłami

1. Wykorzystaj maszynę wirtualną utworzoną w poprzednim zadaniu.
2. Przetestuj migrację na żywo (live migration) między węzłami klastra. Jako magazyn docelowy wybierz `lvm-thin-single-disk`.
3. Sprawdź, czy maszyna działa poprawnie po migracji i czy ustawienia cloud-init zostały zachowane.

### Zmiana magazynu

Oddzielnie przetestuj zmianę magazynu maszyny wirtualnej bez korzystania z live migration. Przenieś jej dysk z `lvm-thin-single-disk` do jednego z magazynów:

- `zfs-single-disk`;
- `zfs-raidz1`.

---

## Zadanie 10: Replikacja

Przetestuj replikację maszyny wirtualnej i kontenerów:

1. Skonfiguruj replikację maszyny wirtualnej.
2. Spróbuj również skonfigurować i wykonać replikację kontenera, którego dysk znajduje się na magazynie innym niż ZFS.
