# RemoteOps Desktop — feed público de atualizações

Este repositório contém **apenas** os instaladores e o feed de auto-update (Velopack) do
**RemoteOps Desktop**. O código-fonte é privado.

O app lê este repositório para verificar e baixar novas versões automaticamente
(Configurações → Atualização). Cada release traz:

- `RemoteOpsDesktop-win-Setup.exe` — instalador (primeira instalação / máquina nova)
- `releases.win.json`, `RELEASES`, `*.nupkg` — feed de auto-update consumido pelo app
- `RemoteOpsDesktop-win-Portable.zip` — versão portátil (sem auto-update)

Suporte: suporte@innet.tec.br