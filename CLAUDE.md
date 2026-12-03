# FreeDesk — contexto do projeto

Leia também `AGENTS.md` (regras técnicas herdadas do RustDesk) e `FREEDESK.md` (visão do usuário).

## O que é
Versão renomeada do RustDesk 1.5.3 (AGPL-3.0) chamada **FreeDesk**: acesso remoto
gratuito, sem limites, tema escuro, portátil. Uso pessoal do dono entre os próprios
dispositivos (Windows, Linux, Android, macOS; iOS só controla).
Repositório: https://github.com/brunocesarmrosa-rgb/FREEDESK

## Decisões (não reabrir sem o dono pedir)
- Não fazer engenharia reversa do AnyDesk; não usar marca/logo do AnyDesk.
- Custo zero: sem VPS; usa os servidores públicos de rendezvous do RustDesk.
- Compilação somente via GitHub Actions (`.github/workflows/freedesk-release.yml`
  chama `flutter-build.yml`). Não há toolchain Rust/Flutter na máquina local.
- `libs/hbb_common` foi vendorizado (não é submódulo) para permitir o rename.
- Responder ao dono em português (pt-BR).

## Alterações feitas sobre o upstream
Ver seção "O que mudou" em `FREEDESK.md`. Ícones gerados por script Python (Pillow):
gradiente #00C896 → #006EFF com "F" branco e arcos de sinal.

## Próximos passos possíveis
- Renomear os arquivos de saída `rustdesk-*` para `freedesk-*` no workflow.
- Assinar o APK Android (secrets ANDROID_SIGNING_KEY etc.) para atualizações sem desinstalar.
- Servidor próprio opcional (hbbs/hbbr) se os servidores públicos ficarem lentos.
