# FreeDesk

Acesso remoto gratuito, sem limite de tempo, com tema escuro e versão portátil
(abrir → controlar → fechar). Funciona em Windows, Linux, Android e macOS; no iPhone
apenas como controle (restrição da Apple).

FreeDesk é uma versão renomeada do [RustDesk](https://github.com/rustdesk/rustdesk)
1.5.3, distribuída sob a mesma licença **AGPL-3.0** (veja `LICENCE`). Não tem
relação com a AnyDesk Software GmbH nem com a equipe do RustDesk.

## Baixar

Vá em **Releases** deste repositório e baixe:

| Sistema | Arquivo |
|---|---|
| Windows (portátil, sem instalar) | `rustdesk-*-x86_64.exe` |
| Linux (portátil) | `rustdesk-*-x86_64.AppImage` |
| Android | `rustdesk-*-universal-signed.apk` ou `*-universal.apk` |
| macOS | `rustdesk-*-x86_64.dmg` / `aarch64.dmg` |

(Os nomes dos arquivos ainda começam com `rustdesk-`; o app instalado aparece como **FreeDesk**.)

## Como usar

1. Abra o FreeDesk no aparelho que será controlado: aparece **ID** e **senha**.
2. No outro aparelho, digite o ID, clique em **Conectar** e informe a senha.
3. Para acesso sem ninguém do outro lado: Configurações → Segurança → senha permanente.

## Recursos

ID + senha, favoritos, sessões recentes, descoberta na rede local, acesso
autônomo, transferência de arquivos, chat, área de transferência, gravação de
tela, áudio, múltiplos monitores, modo privacidade, reinício remoto, túnel TCP.

## O que mudou em relação ao RustDesk

- Nome do app: `FreeDesk` (`libs/hbb_common/src/config.rs` → `APP_NAME`).
- Tema escuro por padrão (`flutter/lib/common.dart` → `themeModeFromString`).
- Ícones e logotipo próprios.
- Títulos de janela / rótulos (Windows `Runner.rc`, `main.cpp`; Linux `my_application.cc`; Android `AndroidManifest.xml`).
- CI: `freedesk-release.yml` compila tudo no GitHub Actions; jobs de iOS, Sciter e DRM desativados.

## Compilar uma nova versão

GitHub → **Actions** → **FreeDesk Release** → **Run workflow** (gera a release
`freedesk-nightly`), ou crie uma tag `v1.0.0` para uma release com versão.
