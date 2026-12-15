# Zestaw Zadań 001

Ten zestaw zadanian zawiera przykładowe zadania do rozwiazania przez uczestnika szkolenia.
Uczestnik powinien samodzielnie spróbować rozwiązać każde z zadań, korzystając z wiedzy zdobytej podczas szkolenia.
W przypadku trudności, uczestnik może skonsultować się z prowadzącym lub skorzystać z dodatkowych materiałów szkoleniowych.

## Legenda:

- **Proxmox01** 
  - Hostname: `pvedemo01` 
  - Adres IP: `192.168.254.100` 
  - Interfejs sieciowy: `vmbr0`

- **Proxmox02**
  - Hostname: `pvedemo02`
  - Adres IP: `192.168.254.101`
  - Interfejs sieciowy: `vmbr0`

- **Proxmox03**
  - Hostname: `pvedemo03`
  - Adres IP: `192.168.254.102`
  - Interfejs sieciowy: `vmbr0`

- **Proxmox Backup Server**
  - Hostname: `ppvedemo01pbs`
  - Adres IP: `192.168.254.103`
  - Interfejs sieciowy: `enp1s0`

---


## Zadanie 1

W tym zadaniu będziemy konfigurować `NFS` storage dla naszych trzech instancji standalone (`Proxmox01`, `Proxmox02`, `Proxmox03`). 
Obecnie nie mamy jeszcze naszych wezłów w konfiguracji Klaster Proxmox, dlatego będziemy działać na pojedynczych instancjach. Zatem na każdej instancji skonfigurujemy `NFS` storage niezależnie.

Dane do konfiguracji NFS storage:
  - Adres servera NFS: `192.168.254.1`
  - Ścieżka eksportu NFS: `/srv/nfs/shared`
  - Content type: `Backup, ISO image, Container template`

Utworzony storage wykorzystamy do przechowywania:
  - backupów, 
  - obrazów ISO,
  - oraz szablonów kontenerów na każdej z naszych instancji Proxmox.

Po utworzeniu tego storage, pobierz:
  - CT (Container Template) Ubuntu 26.04,
  - CT (Container Template) Ubuntu 24.04
i zapisz na utworzonym NFS storage.

---


## Zadanie 2

Na bazie pobranego CT:
 - Ubuntu 26.04
 - Ubuntu 24.04
utwórz nowe kontenery na każdej z naszych instancji Proxmox (`Proxmox01`, `Proxmox02`, `Proxmox03`), korzystając z utworzonego wcześniej `NFS` storage jako źródła szablonów. 
Maszyny CT:
 - Ubuntu 26.04
 - Ubuntu 24.04
jako miejsce przechowywania ich dysku wybierz lokalny storage `local-lvm`. Dyski utworz z `5GB` każda.

Na proxmox01 utworz dwa kontenery o nazwach:
- `ct-ubuntu-26-proxmox01`
- `ct-ubuntu-24-proxmox01`

Na proxmox02 utworz dwa kontenery o nazwach:
- `ct-ubuntu-26-proxmox02`
- `ct-ubuntu-24-proxmox02`

Na proxmox03 utworz dwa kontenery o nazwach:
- `ct-ubuntu-26-proxmox03`
- `ct-ubuntu-24-proxmox03`

Na każdym systemie operacyjnym zainstaluj pakiety `nginx`:

```bash
apt update
apt install -y nginx
```

Możesz w tym celu wykorzystać template z jednego naszego kontenera jako wzorzec do tworzenia kolejnych kontenerów.
Jak stworzyć template z istniejącego kontenera:
1. Zatrzymaj kontener, który chcesz użyć jako wzorzec.
2. W Proxmox VE przejdź do zakładki `CT` i wybierz kontener.
3. Kliknij `More` -> `Convert to Template`.
4. Template zostanie zapisany na wybranym storage i będzie dostępny do tworzenia nowych kontenerów.

---


## Zadanie 3

W tym zadaniu stwórz backup kazdego kontenera utworzonego w poprzednim zadaniu. 
Backupy przechowuj na storage `local`:
Na proxmox01 wykonaj backupy dla kontenerów na storage `local`:
- `ct-ubuntu-26-proxmox01`
- `ct-ubuntu-24-proxmox01`

Na proxmox02 wykonaj backupy dla kontenerów na storage `local`:
- `ct-ubuntu-26-proxmox02`
- `ct-ubuntu-24-proxmox02`

Na proxmox03 wykonaj backupy dla kontenerów:
- `ct-ubuntu-26-proxmox03`
- `ct-ubuntu-24-proxmox03`

Jak będziesz miał utworzone backupy na storage `local`, przejdź do utworzenia backupów dla tych wszystkich kontenerów na storage `NFS`:
Przejdź do utworzenia backupów dla tych wszystkich kontenerów na storage `NFS`:

Na proxmox01 wykonaj backupy dla kontenerów na storage `NFS`:
- `ct-ubuntu-26-proxmox01`
- `ct-ubuntu-24-proxmox01`

Na proxmox02 wykonaj backupy dla kontenerów na storage `NFS`:
- `ct-ubuntu-26-proxmox02`
- `ct-ubuntu-24-proxmox02`

Na proxmox03 wykonaj backupy dla kontenerów:
- `ct-ubuntu-26-proxmox03`
- `ct-ubuntu-24-proxmox03`

---


## Zadanie 4

Sprawdź integralność backupów utworzonych w poprzednim zadaniu. 
Upewnij się, że wszystkie backupy są dostępne i poprawnie zapisane na storage `local` oraz `NFS`. 
Co powinieneś zrobić by poprawić backup dla storage `NFS`.

---


## Zadanie 5

Popracujmy z naszym Proxmox Backup Server. 
W tym zadaniu skonfigurujemy nasz proxmox backup server. 
Wykonaj na poczatku aktualizację systemu i podepnij pakiety non-subscription. 
Zrobisz to w: 
  - `Administration` -> `Repositories`. Potem `Administration` -> `Updates` 
i wykonaj aktualizację systemu.

---


## Zadanie 6

Skonfigurujmy użytkowników na naszym Proxmox Backup Server. 
Utwórz nowych użytkowników. 
Zrobisz to w `Configuration` -> `Access Control`

Utwórz następujących użytkowników:
- Dla `proxmox01` w **Proxmox Backup Server** utwórz użytkownika: 
  - `user-proxmox01`
- Dla `proxmox02` w **Proxmox Backup Server** utwórz użytkownika: 
  - `user-proxmox02`
- Dla `proxmox03` w **Proxmox Backup Server** utwórz użytkownika: 
  - `user-proxmox03`
- Utworz tez globalnego uzytkownika z uprawnieniami administracyjnymi:
  - `user-global-admin`

Pamietaj tylko o utwoirzeniu silnego hasla dla wszystkich użytkowników.
Upewnij się, że hasła są unikalne i trudne do odgadnięcia.

Dla kazdego uzytkownika skonfiguruj Two-Factor Authentication (2FA) w celu zwiększenia bezpieczeństwa konta.
Możesz to zrobić w `Configuration` -> `Access Control` -> `Two-Factor Authentication`.

## Zadanie 7

W `Proxmox Backup Server` w sekcji `Configuration` -> `Traffic Control` możesz skonfigurować limity przepustowości dla ruchu sieciowego.
Przygotuj Traffic Control Rule dla naszych uzytkownikow, określając limity przepustowości dla każdego z nich:
- `user-proxmox01`
   Rate In: 150 MiB/s
   Rate Out: 150 MiB/s
   Brust in: 150 MiB/s
   Brust out: 150 MiB/s
- `user-proxmox02`
   Rate In: 150 MiB/s
   Rate Out: 150 MiB/s
   Brust in: 150 MiB/s
   Brust out: 150 MiB/s
- `user-proxmox03`
   Rate In: 150 MiB/s
   Rate Out: 150 MiB/s
   Brust in: 150 MiB/s
   Brust out: 150 MiB/s
- `user-global-admin`
   Rate In: 200 MiB/s
   Rate Out: 200 MiB/s
   Brust in: 200 MiB/s
   Brust out: 200 MiB/s

---


## Zadanie 8

W Proxmox Backup Server w sekcji `Administration` -> `Storage / Disks` skonfiguruj storage dla backupów. 
Dodaj `Directory` dla dysku /dev/vde
  - Filesystem: ext4
  - Name: backup-vde
  - Add as Datastore - zaznaczone
  - Removable datastore - nie zaznaczone

Dodaj `ZFS` RAID Level `RAIDZ1` dla dysków /dev/vdb, /dev/vdc, /dev/vdd
  - Name: backup-zfs
  - Add as Datastore - zaznaczone
  - Compression - on
  - ashift: 12

---


## Zadanie 9

W utworzonych storage'ach skonfigurujmy ustawienia:
- Dla `backup-vde`:
  - Content:
    - Dodajmy nastepujące `Namespace`:
      - `proxmox01`
      - `proxmox02`
      - `proxmox03`
      - `test`
      - `dev`
      - `prod`
- Dla `backup-zfs`:
  - Content:
    - Dodajmy nastepujące `Namespace`:
      - `proxmox01`
      - `proxmox02`
      - `proxmox03`
      - `test`
      - `dev`
      - `prod`

---


## Zadanie 10

W Proxmox Backup Server na utworzonych namespace skonfigurujmy uprawnienia dla użytkowników. Robi sie to na danym `Datastore` -> `Permissions`.
  - Dodaj użytkownika i przypisz odpowiednią rolę dla każdego namespace.
    - Path: /datastore/backup-vde/proxmox01
        - User: user-proxmox01
          - Role: DatastoreAdmin
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-vde/proxmox02
        - User: user-proxmox02
          - Role: DatastoreAdmin
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-vde/proxmox03
        - User: user-proxmox03
          - Role: DatastoreAdmin
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-vde/test
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-vde/dev
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-vde/prod
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-zfs/proxmox01
        - User: user-proxmox01
          - Role: DatastoreAdmin
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-zfs/proxmox02
        - User: user-proxmox02
          - Role: DatastoreAdmin
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-zfs/proxmox03
        - User: user-proxmox03
          - Role: DatastoreAdmin
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-zfs/test
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-zfs/dev
        - User: user-global-admin
          - Role: Admin
    - Path: /datastore/backup-zfs/prod
        - User: user-global-admin
          - Role: Admin
  
---


## Zadanie 11

W tym zadaniu bedziemy teraz podłaczac utworzone storage'y Backup do naszych serwerów Proxmox.

Podepminjmy odpwoednie namespace do naszych serwerów Proxmox.

- Dla `proxmox01`:
  - Namespace: `proxmox01`
- Dla `proxmox02`:
  - Namespace: `proxmox02`
- Dla `proxmox03`:
  - Namespace: `proxmox03`
- Dla `proxmox01`,`proxmox02`,`proxmox03`:
  - Namespace: `test`
  - Namespace: `dev`
  - Namespace: `prod`

Po dodaniu tego staorage do serwerów Proxmox, będziemy mogli korzystać z utworzonych namespace do wykonywania backupów kontenerów.
Wykonajmy teraz backupy kontenerów.

- Dla `proxmox01` na namespace `proxmox01`:
  - Backup kontenera: `ct-ubuntu-26-proxmox01`
  - Backup kontenera: `ct-ubuntu-24-proxmox01`
- Dla `proxmox02` na namespace `proxmox02`:
  - Backup kontenera: `ct-ubuntu-26-proxmox02`
  - Backup kontenera: `ct-ubuntu-24-proxmox02`
- Dla `proxmox03` na namespace `proxmox03`:
  - Backup kontenera: `ct-ubuntu-26-proxmox03`
  - Backup kontenera: `ct-ubuntu-24-proxmox03`

Wykonaj tez backupy wszystkich kontnerow na namespace `test`.

- Dla `proxmox01`:
  - Backup kontenera: `ct-ubuntu-26-proxmox01-test`
  - Backup kontenera: `ct-ubuntu-24-proxmox01-test`
- Dla `proxmox02`:
  - Backup kontenera: `ct-ubuntu-26-proxmox02-test`
  - Backup kontenera: `ct-ubuntu-24-proxmox02-test`
- Dla `proxmox03`:
  - Backup kontenera: `ct-ubuntu-26-proxmox03-test`
  - Backup kontenera: `ct-ubuntu-24-proxmox03-test`
