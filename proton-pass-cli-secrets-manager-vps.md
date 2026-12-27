---
type: Runbook
status: Active
trigger: Serve configurare Proton Pass CLI come secrets manager su VPS con un PAT limitato in sola lettura a una cassaforte, o verificare quali ID usare nei riferimenti pass://.
verified_against: Proton Pass CLI 2.8.2 su Ubuntu VPS, 2026-12-23
---

# Proton Pass CLI come secrets manager con PAT viewer

Procedura per identificare i valori corretti di un riferimento `pass://` e usare un Personal Access Token (PAT) con permesso minimo.

I tre valori da identificare sono:

1. **`SHARE_ID`** della cassaforte
2. **`ITEM_ID`** dell'item
3. **nome del campo** (`password`, `username`, `note`, oppure il nome di un campo personalizzato)

> [!important] Share ID, non Vault ID
> In `pass://SHARE_ID/ITEM_ID[/CAMPO]` e in `--share-id` va messo lo **`share_id`** della cassaforte, **non** il `vault_id`.
>
> - La documentazione ufficiale del comando `item` indica `pass://SHARE_ID/ITEM_ID[/FIELD]`; la documentazione `vault` dice che ogni cassaforte ha uno Share ID univoco.
> - In `pass-cli vault list --output json` compaiono sia `share_id` sia `vault_id`: sono due campi distinti. Nel codice `ItemReference` assegna il primo segmento dell'URI a `share_id` e `view_item` lo passa come `ShareId`.
>
> Riferimenti: [item command](https://protonpass.github.io/pass-cli/commands/item), [vault command](https://protonpass.github.io/pass-cli/commands/vault), sorgenti `protonpass/pass-cli` tag `2.8.2` (`secret_resolver.rs`, `pass/src/item/find.rs`, `pass/src/item/get_one.rs`, `pass/src/share/list.rs`).

## Regole di sicurezza

- Eseguire i comandi di amministrazione (creazione PAT e grant) da una macchina fidata, non sulla VPS se non necessario.
- Non stampare mai token, password o username: l'output di `pat create` e `login` va soppresso o salvato in file con permessi `600`.
- Non mettere token o `.env` in git, cron, argomenti da riga di comando o log.
- Il PAT deve avere scadenza breve e permesso `viewer` sulla sola cassaforte necessaria.
- Il token è mostrato **una sola volta** al momento della creazione: se perso, va rinnovato o ricreato.
- La sessione creata con un PAT dura **2 ore**; il token PAT può avere scadenza più lunga. Alla scadenza della sessione si rifà `login` con lo stesso token.

## 1. Identificare lo Share ID della cassaforte

Da una sessione amministrativa di `pass-cli`:

```bash
pass-cli login
pass-cli vault list --output json \
  | jq -r '.vaults[] | [.name, .share_id, .vault_id] | @tsv'
```

Scegliere il valore nella colonna `.share_id` della cassaforte desiderata, non `.vault_id`.

Per estrarlo in modo non interattivo:

```bash
SHARE_ID="$(pass-cli vault list --output json \
  | jq -r --arg name "NOME_CASSAFORTE" \
    '.vaults[] | select(.name == $name) | .share_id')"

test -n "$SHARE_ID" && test "${#SHARE_ID}" -eq 88 && echo "SHARE_ID trovato"
```

**Verifica:** il comando stampa `SHARE_ID trovato`; la variabile contiene l'ID della cassaforte, non il `vault_id`.

## 2. Creare il PAT e limitarlo a viewer sulla cassaforte

Con la sessione amministrativa ancora attiva:

```bash
umask 077

PAT_NAME="vps-viewer-$(date +%Y%m%d)"
pass-cli pat create \
  --name "$PAT_NAME" \
  --expiration 3m \
  --output json > "$HOME/.pat-create.json"

PAT_ID="$(jq -r '.pat_id' "$HOME/.pat-create.json")"
```

Concedere l'accesso `viewer` alla sola cassaforte:

```bash
pass-cli pat access grant \
  --personal-access-token-id "$PAT_ID" \
  --share-id "$SHARE_ID" \
  --role viewer

pass-cli pat access list-access \
  --personal-access-token-id "$PAT_ID"
```

**Verifica:** `list-access` deve mostrare un solo grant sulla cassaforte scelta, con `Type=Vault` e `Role=Viewer` (nessun accesso ad altre cassaforti o item).

Salvare il token in un file protetto, senza stamparlo a schermo:

```bash
jq -r '.env_var | sub("^PROTON_PASS_PERSONAL_ACCESS_TOKEN="; "")' \
  "$HOME/.pat-create.json" > "$HOME/.proton-pass-token"
chmod 600 "$HOME/.proton-pass-token"
```

Copiarlo sulla VPS e rimuoverlo dalla macchina locale:

```bash
VPS="<utente>@<indirizzo-vps>"
scp -p "$HOME/.proton-pass-token" "$VPS:.proton-pass-token"
shred -u "$HOME/.pat-create.json" "$HOME/.proton-pass-token"
```

Su macOS, al posto di `shred -u`, usare `rm -P`. In alternativa conservare il token nel password manager e copiarlo sulla VPS con un canale sicuro.

## 3. Login sulla VPS con il PAT

Sulla VPS, il file deve avere permessi `600` e contenere solo il token:

```bash
chmod 600 "$HOME/.proton-pass-token"

export PATH="$HOME/.local/bin:$PATH"
export PROTON_PASS_KEY_PROVIDER=fs

stat -c '%a %n' "$HOME/.proton-pass-token"
pass-cli logout --force >/dev/null 2>&1 || true

pat="$(<"$HOME/.proton-pass-token")"
PROTON_PASS_PERSONAL_ACCESS_TOKEN="$pat" pass-cli login >/dev/null
unset pat
```

`PROTON_PASS_KEY_PROVIDER=fs` e `PATH` vanno impostati anche negli script e nei cron che usano `pass-cli` (non sono segreti). Su VPS il provider `fs` evita problemi con il keyring di sistema.

**Verifica:** il login termina senza errori e `pass-cli vault list --output json` elenca solo la cassaforte autorizzata.

```bash
pass-cli vault list --output json | jq -r '.vaults[] | [.name, .share_id] | @tsv'
```

## 4. Identificare l'Item ID e il campo

Con la sessione viewer (o admin) attiva:

```bash
pass-cli item list --share-id "$SHARE_ID" --output json \
  | jq -r '.items[] | [.title, .id] | @tsv'
```

Scegliere l'`id` dell'item; se più item hanno lo stesso titolo, usare l'ID esatto invece del titolo:

```bash
ITEM_ID="$(pass-cli item list --share-id "$SHARE_ID" --output json \
  | jq -r --arg title "TITOLO_ITEM" \
    '.items[] | select(.title == $title) | .id')"

test -n "$ITEM_ID" && echo "ITEM_ID trovato"
```

Campi standard di un login: `password`, `username`, `email`, `urls`, `totp`, `note`, `title`. Per i campi personalizzati usare il nome del campo così come è nell'item; il controllo del nome è case-insensitive.

Comporre il riferimento e verificare che si risolva **senza stamparne il valore**:

```bash
REF="pass://$SHARE_ID/$ITEM_ID/password"
pass-cli item view "$REF" >/dev/null && echo "riferimento OK"
```

**Verifica:** exit code `0` e `riferimento OK`; nessun valore segreto viene mostrato.

## 5. Uso nel file `.env`

Usare solo ID nei riferimenti, evitando nomi di cassaforte e item:

```dotenv
MYSQL_PASSWORD=pass://SHARE_ID/ITEM_ID/password
RCLONE_SECRET_KEY=pass://SHARE_ID/ITEM_ID/password
```

Backup consigliato prima di modificare `.env`:

```bash
umask 077
cp -a ~/deploy/.env ~/deploy/.env.bak-$(date +%Y%m%d-%H%M%S)
```

Verifica che tutti i riferimenti si espandano e che Compose sia valido, senza stampare i valori:

```bash
pass-cli run --env-file ~/deploy/.env -- true
(cd ~/deploy && pass-cli run --env-file .env -- docker compose config --quiet)
```

**Verifica:** entrambi i comandi escono con codice `0`.

## 6. Rotazione e revoca del PAT

```bash
# Elencare PAT (ID, nome, scadenza; non mostra il token)
pass-cli pat list --output json

# Rinnovare: stampa un nuovo token una sola volta, da salvare subito senza mostrarlo
umask 077
pass-cli pat renew --personal-access-token-name "$PAT_NAME" --expiration 3m --output json > "$HOME/.pat-renew.json"
jq -r '.env_var | sub("^PROTON_PASS_PERSONAL_ACCESS_TOKEN="; "")' "$HOME/.pat-renew.json" > "$HOME/.proton-pass-token"
chmod 600 "$HOME/.proton-pass-token"
shred -u "$HOME/.pat-renew.json"   # su macOS: rm -P "$HOME/.pat-renew.json"

# Revocare l'accesso alla cassaforte
pass-cli pat access revoke --personal-access-token-name "$PAT_NAME" --share-id "$SHARE_ID"

# Eliminare definitivamente il PAT
pass-cli pat delete --personal-access-token-id "$PAT_ID"
```

Dopo `renew`, aggiornare `~/.proton-pass-token` sulla VPS; il vecchio token smette di funzionare.

## Failure modes

| Sintomo | Causa | Fix |
|---|---|---|
| `Invalid reference format` o item non trovato | Primo segmento uguale al `vault_id` invece dello `share_id` | Usare `.share_id` da `pass-cli vault list --output json` |
| `Field does not exist` | Nome campo errato o campo personalizzato con nome diverso | Usare i nomi standard o il nome esatto del campo dell'item |
| `Already authenticated` al login | Sessione precedente ancora presente | `pass-cli logout --force` prima del nuovo login |
| `401`/`403` o item non visibile | PAT senza grant o con grant su altra cassaforte | `pat access grant ... --share-id "$SHARE_ID" --role viewer` |
| Sessione scaduta dopo circa 2 ore | Scadenza sessione PAT | Rifare `login` con lo stesso token finché il PAT è valido |
| Token perso | `pat create` lo mostra una sola volta | `pat renew` o creare un nuovo PAT e aggiornare il file |
| Errori di decifratura sulla VPS | Key provider diverso tra login e `run` | Esportare `PROTON_PASS_KEY_PROVIDER=fs` in entrambi |
