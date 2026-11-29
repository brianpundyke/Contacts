# call-contact

Search your phone's contacts from your Linux desktop and start a phone call or a WhatsApp chat on the phone, using [KDE Connect](https://kdeconnect.kde.org/).

It reads the vCards that KDE Connect copies from the phone, so it doesn't need Akonadi.

## Requirements

- `kdeconnect-cli` with a paired phone that has the Contacts plugin turned on
- `qdbus` (used only by `--refresh`)
- Python 3 with PyQt6 or PySide6, for example `sudo dnf install python3-pyqt6`

## Install

Link the script and its desktop entry from a clone of this repo, so updates take effect straight away:

```sh
ln -s "$PWD/call-contact" ~/.local/bin/call-contact
ln -s "$PWD/call-contact.desktop" ~/.local/share/applications/call-contact.desktop
```

`~/.local/bin` must be on the PATH of your desktop session; it is by default on Fedora.

The desktop entry adds **Call contact** to the application menu and KRunner (Alt+Space, type "call"). To open it with a key, go to System Settings → Keyboard → Shortcuts → Add New → Application and pick Call contact.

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
| Ctrl+D or right-click | add or remove a favourite |
| F5 | refresh contacts from the phone |
| Esc | close |

### Favourites and last call

Favourites are marked ★ and listed first, in the window and in `--list`. They are kept on the laptop in `~/.config/call-contact/favourites`: KDE Connect doesn't send the phone's starred contacts. Each one is stored by the contact's id from the phone, so it survives a refresh or a rename.

With the search box empty, the last number you called or opened in WhatsApp from call-contact is shown first, in italics, so Enter calls it again. Only calls started here count: KDE Connect can't read the phone's call log. It is stored in `~/.local/state/call-contact/last-call`.

## Settings

Edit the constants at the top of the script:

- `DEFAULT_COUNTRY`: country code added to numbers that start with a single `0` when opening WhatsApp (default `44`)
- `SPAIN_COUNTRY`: country code added to bare 9-digit numbers starting with 6, 7, 8 or 9 (default `34`)
- `CLOSE_AFTER_SEND`: close the window after sending a call or chat

Set the `CALL_CONTACT_DIR` environment variable to read vCards from a different folder.

## License

MIT. See [LICENSE](LICENSE).
