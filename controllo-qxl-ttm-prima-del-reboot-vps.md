---
type: Runbook
status: Active
trigger: Prima di eseguire sudo reboot su VPS Ubuntu (o periodicamente) per verificare che il driver video qxl non stia bloccando il kernel/systemd
verified_against: Ubuntu 26.04.1 LTS (kernel 7.0.0-48-generic), 2026-12-13
---

# Controllo QXL/TTM e stato reboot su server Linux

Procedura rapida per verificare che il driver grafico virtuale `qxl` non sia entrato in sofferenza prima di lanciare un `sudo reboot` (evitando che `systemd` PID 1 resti bloccato in stato `D` su `fbcon`/`qxl_fence_wait` durante lo shutdown).

## Passaggi

### 1. Controllare errori QXL/TTM o task bloccati in questo boot

```bash
sudo dmesg -T | grep -iE 'Buffer eviction failed|blocked for more than|qxl_fence_wait'
```

- **Verifica:** nessun output significa che in questo avvio non ci sono stati errori `TTM` né task bloccati.

### 2. Controllare che non ci siano processi in stato `D` ora

```bash
ps -eo pid,stat,comm | grep ' D'
```

- **Verifica:** nessun output significa che nessun processo è bloccato in attesa kernel in questo momento.

### 3. Verificare se `qxl` è attivo e se SSH parte al riavvio

```bash
lsmod | grep qxl
systemctl is-enabled ssh.socket
```

- **Verifica:**
  - Se `lsmod | grep qxl` non restituisce nulla, il modulo `qxl` è già disabilitato (fix permanente attivo).
  - `systemctl is-enabled ssh.socket` deve restituire `enabled` (su Ubuntu recente SSH parte via socket anche se `ssh.service` risulta `disabled`).

### 4. (Solo dopo un reboot fallito) Controllare cosa è successo nel boot precedente

```bash
sudo journalctl -b -1 --no-pager | grep -iE 'blocked for more than|qxl_fence_wait|Stopping ssh.service' | tail -n 30
```

- **Verifica:** permette di confermare se `ssh.service` si è fermato regolarmente e se `systemd:1` è rimasto bloccato su `qxl_fence_wait`.

## Failure modes

| Sintomo | Causa | Fix |
|---|---|---|
| `dmesg` mostra `[TTM] Buffer eviction failed` o `blocked for more than` | La VRAM virtuale di `qxl` è satura o il driver non riceve risposta dall'hypervisor | Disabilitare `qxl` prima di riavviare (vedi sotto) |
| `sudo reboot` non fa tornare online il server e SSH va in timeout | `ssh.service` è stato chiuso allo shutdown, ma PID 1 (`systemd`) è bloccato in stato `D` su `qxl` | Eseguire un reset/power-cycle forzato dal pannello VPS, poi applicare `blacklist qxl` |
| `lsmod \| grep qxl` mostra il modulo caricato e si vuole risolvere definitivamente | Driver `qxl` ancora attivo sul kernel corrente | Applicare il fix permanente qui sotto |

### Fix permanente (disabilitare `qxl` su VPS senza GUI)

```bash
echo "blacklist qxl" | sudo tee /etc/modprobe.d/blacklist-qxl.conf
sudo update-initramfs -u
```

*(Reversibile rimuovendo `/etc/modprobe.d/blacklist-qxl.conf` e rieseguendo `sudo update-initramfs -u`.)*

## Stato finale

Il controllo è superato quando:
- il passo 1 e il passo 2 non restituiscono errori o processi in stato `D`;
- `ssh.socket` è `enabled`;
- (se applicato il fix permanente) `lsmod | grep qxl` non restituisce nulla.
