# Zestaw zadań 001

Ten zestaw zawiera przykładowe zadania do samodzielnego wykonania przez uczestników szkolenia. Rozwiązując je, korzystaj z wiedzy zdobytej podczas zajęć. W razie trudności skonsultuj się z prowadzącym lub sięgnij do dodatkowych materiałów szkoleniowych.

## Środowisko szkoleniowe

| Instancja | Nazwa hosta (hostname) | Adres IP | Interfejs sieciowy |
| --- | --- | --- | --- |
| Proxmox01 | `pvedemo01` | `192.168.254.100` | `vmbr0` |
| Proxmox02 | `pvedemo02` | `192.168.254.101` | `vmbr0` |
| Proxmox03 | `pvedemo03` | `192.168.254.102` | `vmbr0` |
| Proxmox Backup Server | `ppvedemo01pbs` | `192.168.254.103` | `enp1s0` |

## Spis zadań

1. [Magazyn NFS](#zadanie-1-magazyn-nfs)
2. [Kontenery LXC](#zadanie-2-kontenery-lxc)
3. [Kopie zapasowe kontenerów](#zadanie-3-kopie-zapasowe-kontenerów)
4. [Weryfikacja kopii zapasowych](#zadanie-4-weryfikacja-kopii-zapasowych)
5. [Aktualizacja Proxmox Backup Server](#zadanie-5-aktualizacja-proxmox-backup-server)
6. [Konta użytkowników i 2FA](#zadanie-6-konta-użytkowników-i-2fa)
7. [Limity przepustowości](#zadanie-7-limity-przepustowości)
8. [Magazyny danych na PBS](#zadanie-8-magazyny-danych-na-pbs)
9. [Przestrzenie nazw](#zadanie-9-przestrzenie-nazw)
10. [Uprawnienia do przestrzeni nazw](#zadanie-10-uprawnienia-do-przestrzeni-nazw)
11. [Integracja PBS z Proxmox VE](#zadanie-11-integracja-pbs-z-proxmox-ve)

---
<br />
<br />

## Zadanie 1: Magazyn NFS

Skonfiguruj magazyn NFS na trzech samodzielnych instancjach: **Proxmox01**, **Proxmox02** i **Proxmox03**. Węzły nie tworzą jeszcze klastra Proxmox VE, dlatego konfigurację wykonaj osobno na każdej instancji.

Użyj następujących ustawień:

| Parametr | Wartość |
| --- | --- |
| Adres serwera NFS | `192.168.254.1` |
| Ścieżka eksportu NFS | `/srv/nfs/shared` |
| Typy zawartości (Content type) | `Backup`, `ISO image`, `Container template` |

Magazyn będzie służył do przechowywania kopii zapasowych, obrazów ISO oraz szablonów kontenerów.

Po dodaniu magazynu pobierz i zapisz na nim szablony kontenerów (CT):

- Ubuntu 26.04;
- Ubuntu 24.04.

---
<br />
<br />

## Zadanie 2: Kontenery LXC

Na każdej instancji Proxmox VE utwórz po dwa kontenery, korzystając z szablonów Ubuntu 26.04 i Ubuntu 24.04 zapisanych na magazynie NFS.

Dyski kontenerów umieść na lokalnym magazynie `local-lvm`. **Rozmiar dysku każdego kontenera: 5 GB.**

| Instancja | Kontener z Ubuntu 26.04 | Kontener z Ubuntu 24.04 |
| --- | --- | --- |
| Proxmox01 | `ct-ubuntu-26-proxmox01` | `ct-ubuntu-24-proxmox01` |
| Proxmox02 | `ct-ubuntu-26-proxmox02` | `ct-ubuntu-24-proxmox02` |
| Proxmox03 | `ct-ubuntu-26-proxmox03` | `ct-ubuntu-24-proxmox03` |

W każdym kontenerze zainstaluj pakiet `nginx`:

```bash
apt update
apt install -y nginx
```

### Opcjonalnie: przygotowanie szablonu kontenera

Możesz wykorzystać skonfigurowany kontener jako wzorzec do tworzenia kolejnych kontenerów z tą samą wersją Ubuntu.

1. Zatrzymaj kontener, który ma posłużyć jako wzorzec.
2. W interfejsie Proxmox VE wybierz ten kontener (CT).
3. Wybierz **More → Convert to Template**.
4. Wykorzystaj utworzony szablon do tworzenia kolejnych kontenerów.

---
<br />
<br />

## Zadanie 3: Kopie zapasowe kontenerów

Wykonaj kopie zapasowe wszystkich sześciu kontenerów utworzonych w zadaniu 2.

1. Na każdej instancji wykonaj kopie jej kontenerów na lokalnym magazynie `local`.
2. Następnie wykonaj kopie tych samych kontenerów na magazynie `NFS`.

| Instancja | Kontenery do uwzględnienia w kopiach zapasowych |
| --- | --- |
| Proxmox01 | `ct-ubuntu-26-proxmox01`, `ct-ubuntu-24-proxmox01` |
| Proxmox02 | `ct-ubuntu-26-proxmox02`, `ct-ubuntu-24-proxmox02` |
| Proxmox03 | `ct-ubuntu-26-proxmox03`, `ct-ubuntu-24-proxmox03` |

---
<br />
<br />

## Zadanie 4: Weryfikacja kopii zapasowych

Sprawdź integralność kopii zapasowych utworzonych w poprzednim zadaniu. Upewnij się, że wszystkie kopie są dostępne i poprawnie zapisane na magazynach `local` oraz `NFS`.

> **Pytanie:** Co możesz zrobić, aby usprawnić tworzenie kopii zapasowych na magazynie NFS?

---
<br />
<br />

## Zadanie 5: Aktualizacja Proxmox Backup Server

Przygotuj Proxmox Backup Server (PBS) do dalszych ćwiczeń:

1. Przejdź do **Administration → Repositories** i skonfiguruj repozytorium `no-subscription`.
2. Następnie przejdź do **Administration → Updates** i wykonaj aktualizację systemu.

---
<br />
<br />

## Zadanie 6: Konta użytkowników i 2FA

W Proxmox Backup Server przejdź do **Configuration → Access Control** i utwórz następujące konta:

| Przeznaczenie | Nazwa użytkownika |
| --- | --- |
| Dostęp dla Proxmox01 | `user-proxmox01` |
| Dostęp dla Proxmox02 | `user-proxmox02` |
| Dostęp dla Proxmox03 | `user-proxmox03` |
| Globalne konto administracyjne | `user-global-admin` |

Dla każdego konta ustaw **silne i unikalne hasło**.

Następnie skonfiguruj uwierzytelnianie dwuskładnikowe (2FA) dla wszystkich użytkowników w sekcji **Configuration → Access Control → Two-Factor Authentication**.

```bash
0: 2435-74b5-a469-6d2b
1: 3786-61e7-63a6-a2c7
2: 8ae5-3a1a-c008-ffa5
3: 7393-f5e0-dba1-da74
4: 9228-4ddf-c218-ea09
5: 09b5-2aeb-e943-b518
6: 58b4-929a-13ad-1e2e
7: 78ed-9e15-3f8c-19ec
8: 4e59-543a-a2cf-63e8
9: 8e1d-5d0d-075f-25e2
```

---
<br />
<br />

## Zadanie 7: Limity przepustowości

W Proxmox Backup Server przejdź do **Configuration → Traffic Control**. Przygotuj reguły kontroli ruchu (Traffic Control Rule) dla użytkowników zgodnie z poniższymi wartościami:

| Użytkownik | Rate In | Rate Out | Burst In | Burst Out |
| --- | --- | --- | --- | --- |
| `user-proxmox01` | 150 MiB/s | 150 MiB/s | 150 MiB/s | 150 MiB/s |
| `user-proxmox02` | 150 MiB/s | 150 MiB/s | 150 MiB/s | 150 MiB/s |
| `user-proxmox03` | 150 MiB/s | 150 MiB/s | 150 MiB/s | 150 MiB/s |
| `user-global-admin` | 200 MiB/s | 200 MiB/s | 200 MiB/s | 200 MiB/s |

---
<br />
<br />

## Zadanie 8: Magazyny danych na PBS

W Proxmox Backup Server przejdź do **Administration → Storage / Disks** i skonfiguruj dwa magazyny danych dla kopii zapasowych.

### Magazyn Directory

Dodaj magazyn typu **Directory** na dysku `/dev/vde`:

| Parametr | Wartość |
| --- | --- |
| Filesystem | `ext4` |
| Name | `backup-vde` |
| Add as Datastore | Zaznaczone |
| Removable datastore | Niezaznaczone |

### Magazyn ZFS

Dodaj magazyn typu **ZFS** z poziomem RAID **RAIDZ1**, wykorzystując dyski `/dev/vdb`, `/dev/vdc` i `/dev/vdd`:

| Parametr | Wartość |
| --- | --- |
| Name | `backup-zfs` |
| Add as Datastore | Zaznaczone |
| Compression | `on` |
| ashift | `12` |

---
<br />
<br />

## Zadanie 9: Przestrzenie nazw

W obu magazynach danych — `backup-vde` i `backup-zfs` — przejdź do sekcji **Content** i utwórz następujące przestrzenie nazw (Namespace):

- `proxmox01`;
- `proxmox02`;
- `proxmox03`;
- `test`;
- `dev`;
- `prod`.

---
<br />
<br />

## Zadanie 10: Uprawnienia do przestrzeni nazw

W Proxmox Backup Server wybierz odpowiedni **Datastore → Permissions** i dodaj reguły uprawnień zgodnie z tabelą.

| Ścieżka (Path) | Użytkownik (User) | Rola (Role) |
| --- | --- | --- |
| `/datastore/backup-vde/proxmox01` | `user-proxmox01` | `DatastoreAdmin` |
| `/datastore/backup-vde/proxmox01` | `user-global-admin` | `Admin` |
| `/datastore/backup-vde/proxmox02` | `user-proxmox02` | `DatastoreAdmin` |
| `/datastore/backup-vde/proxmox02` | `user-global-admin` | `Admin` |
| `/datastore/backup-vde/proxmox03` | `user-proxmox03` | `DatastoreAdmin` |
| `/datastore/backup-vde/proxmox03` | `user-global-admin` | `Admin` |
| `/datastore/backup-vde/test` | `user-global-admin` | `Admin` |
| `/datastore/backup-vde/dev` | `user-global-admin` | `Admin` |
| `/datastore/backup-vde/prod` | `user-global-admin` | `Admin` |
| `/datastore/backup-zfs/proxmox01` | `user-proxmox01` | `DatastoreAdmin` |
| `/datastore/backup-zfs/proxmox01` | `user-global-admin` | `Admin` |
| `/datastore/backup-zfs/proxmox02` | `user-proxmox02` | `DatastoreAdmin` |
| `/datastore/backup-zfs/proxmox02` | `user-global-admin` | `Admin` |
| `/datastore/backup-zfs/proxmox03` | `user-proxmox03` | `DatastoreAdmin` |
| `/datastore/backup-zfs/proxmox03` | `user-global-admin` | `Admin` |
| `/datastore/backup-zfs/test` | `user-global-admin` | `Admin` |
| `/datastore/backup-zfs/dev` | `user-global-admin` | `Admin` |
| `/datastore/backup-zfs/prod` | `user-global-admin` | `Admin` |

---
<br />
<br />

## Zadanie 11: Integracja PBS z Proxmox VE

Podłącz utworzone magazyny danych PBS do instancji Proxmox VE. Przypisz do nich odpowiednie przestrzenie nazw:

| Instancja | Dedykowana przestrzeń nazw | Wspólne przestrzenie nazw |
| --- | --- | --- |
| Proxmox01 | `proxmox01` | `test`, `dev`, `prod` |
| Proxmox02 | `proxmox02` | `test`, `dev`, `prod` |
| Proxmox03 | `proxmox03` | `test`, `dev`, `prod` |

Po dodaniu magazynów wykonaj kopie zapasowe kontenerów w dedykowanych przestrzeniach nazw:

| Instancja | Przestrzeń nazw | Kontenery |
| --- | --- | --- |
| Proxmox01 | `proxmox01` | `ct-ubuntu-26-proxmox01`, `ct-ubuntu-24-proxmox01` |
| Proxmox02 | `proxmox02` | `ct-ubuntu-26-proxmox02`, `ct-ubuntu-24-proxmox02` |
| Proxmox03 | `proxmox03` | `ct-ubuntu-26-proxmox03`, `ct-ubuntu-24-proxmox03` |

Wykonaj również kopie zapasowe wszystkich kontenerów w przestrzeni nazw `test`:

| Instancja | Przestrzeń nazw | Kontenery |
| --- | --- | --- |
| Proxmox01 | `test` | `ct-ubuntu-26-proxmox01-test`, `ct-ubuntu-24-proxmox01-test` |
| Proxmox02 | `test` | `ct-ubuntu-26-proxmox02-test`, `ct-ubuntu-24-proxmox02-test` |
| Proxmox03 | `test` | `ct-ubuntu-26-proxmox03-test`, `ct-ubuntu-24-proxmox03-test` |

Po utworzeniu Kopii zaposowych sprawdz po stronie PBS, czy kopie zostały poprawnie zapisane i są dostępne w odpowiednich przestrzeniach nazw.
Dodaj tez opcje szyfrowania i wersyfikacje automatyczna kopii w PBS.

---


