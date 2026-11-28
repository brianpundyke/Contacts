# call-contact

Search your phone's contacts from your Linux desktop and start a phone call or a WhatsApp chat on the phone, using [KDE Connect](https://kdeconnect.kde.org/).

It reads the vCards that KDE Connect copies from the phone, so it doesn't need Akonadi.

## Requirements

- `kdeconnect-cli` with a paired phone that has the Contacts plugin turned on
- `qdbus` (used only by `--refresh`)
- Python 3 with PyQt6 or PySide6, for example `sudo dnf install python3-pyqt6`

## Install

```sh
install -m 755 call-contact ~/.local/bin/
```

## Usage

```sh
call-contact            # open the window
call-contact jim        # open the window with "jim" already searched
call-contact --list jim # print matches in the terminal
call-contact --refresh  # re-pull all contacts from the phone (picks up deletions)
```

### Window keys

| Key | Action |
| --- | --- |
| type | search by name or number (accents ignored) |
| ↑ / ↓ | move through the results |
| Enter | phone call |
| Ctrl+Enter | WhatsApp chat |
| F5 | refresh contacts from the phone |
| Esc | close |

## Settings

Edit the constants at the top of the script:

- `DEFAULT_COUNTRY`: country code added to numbers that start with a single `0` when opening WhatsApp (default `44`)
- `SPAIN_COUNTRY`: country code added to bare 9-digit numbers starting with 6, 7, 8 or 9 (default `34`)
- `CLOSE_AFTER_SEND`: close the window after sending a call or chat

Set the `CALL_CONTACT_DIR` environment variable to read vCards from a different folder.

## License

MIT. See [LICENSE](LICENSE).
