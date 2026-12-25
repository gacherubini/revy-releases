# Revy Agents installers

The installers of [Revy Agents](https://github.com/gacherubini/revy-agents), an open source assistant, team of AI agents and software
factory that runs on your own computer. The source code, the docs and the issues are in
[gacherubini/revy-agents](https://github.com/gacherubini/revy-agents), and the website is [revyapp.com.br](https://revyapp.com.br).

**[Download the latest version](https://github.com/gacherubini/revy-releases/releases/latest)**

- **Windows:** `Revy-<version>-instalador.exe`. Windows warns you the first time: click "More info", then "Run anyway".
- **Mac:** `Revy-<version>-arm64-mac.dmg` for Apple chips, `Revy-<version>-x64-mac.dmg` for Intel. Open it and drag Revy to
  Applications. On macOS 15 or later, open it once, then go to System Settings, Privacy & Security, and click "Open Anyway". On macOS
  14 or earlier, right-click the app, choose "Open", then "Open" again.

After that the app updates itself. On Linux, use
[Docker](https://github.com/gacherubini/revy-agents#install).

To uninstall, use the system's settings on Windows, or move the app to the Trash on Mac.

## Why the warning

The installers aren't signed yet, so Windows and macOS don't know the publisher. They are built by
[GitHub Actions](https://github.com/gacherubini/revy-agents/blob/main/.github/workflows/desktop-release.yml) from the public source
code. The files named `codigo-fonte-de-terceiros` are the source code of Git and the other free programs inside the app: you don't need
them to use it.

## Privacy

No telemetry. What leaves your computer, and when, is in the
[privacy policy](https://github.com/gacherubini/revy-agents/blob/main/PRIVACY.md).

---

**Em português:** estes são os instaladores do [Revy Agents](https://github.com/gacherubini/revy-agents/blob/main/README.pt.md). Eles
ainda não são assinados, então o sistema avisa na primeira vez: no Windows, "Mais informações" e "Executar assim mesmo"; no Mac, "Abrir
Mesmo Assim" em Ajustes do Sistema, Privacidade e Segurança. Depois disso o app se atualiza sozinho. Veja a
[política de privacidade](https://github.com/gacherubini/revy-agents/blob/main/PRIVACY.pt.md).
