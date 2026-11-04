---
type: Note
status: Active
related_to: "[[macos]]"
_width: normal
_organized: true
---

# macOS — togliere la preview delle finestre ridotte nella Dock

Quando si riduce una finestra a icona, la Dock crea un riquadro di anteprima separato accanto al cestino: occupa spazio, si accumula e rende la Dock confusa. Si disattiva con una singola opzione nelle impostazioni della Dock.

## Soluzione

1. Aprire **Impostazioni di Sistema**.
2. Andare in **Dock** (in alcune versioni la voce è **Desktop e Dock**).
3. Attivare **"Contrai le finestre nell'icona dell'applicazione"** (in inglese: *Minimize windows into application icon*).

Da quel momento le finestre ridotte a icona collassano nell'icona dell'app e non generano più il riquadro di anteprima separato.

## Verifica

Ridurre una finestra con `⌘M` o con il pulsante giallo: nella Dock resta solo l'icona dell'applicazione, senza anteprima affiancata al cestino.

## Alternativa da terminale

```sh
defaults write com.apple.dock minimize-to-application -bool true
killall Dock
```

`killall Dock` fa riavviare la Dock per applicare subito la modifica; le finestre aperte restano dove sono. Per tornare al comportamento precedente, ripetere il comando con `-bool false`.
