# Kromon Fonte

[![Versão](https://img.shields.io/github/v/release/RodrigoFlawkes/kromon-fonte-atualizacoes)](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/RodrigoFlawkes/kromon-fonte-atualizacoes/total)](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases)

Baixe vídeo e áudio a partir de links do YouTube, Instagram, TikTok e X, e use ferramentas de PDF e documentos.

O **Kromon Fonte** (antes **NEXO - Fonte**) tem aplicativo para Windows, Linux e Android. Este repositório público reúne os instaladores e os arquivos de atualização. O código-fonte é privado.

**Versão atual:** [1.0.14](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases/tag/v1.0.14) · 2 de dezembro de 2026

[Baixar a versão mais recente](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases/latest)

## O que o app faz

- **Mídia.** Salve o vídeo ou só o áudio a partir do link. Dá para escolher a qualidade; no MP3 e no M4A entram capa, título e artista. Quando o link é de uma playlist, o app avisa uma vez, no fim.
- **Documentos.** Ferramentas de PDF e arquivos, entre elas girar PDF, remover páginas, numerar páginas, imagem para PDF (JPG, PNG e HEIC), PDF para imagem, dividir, comprimir e compactar em ZIP.
- **Conta Kromon.** No computador, você entra com a mesma conta Kromon que usa na web e nos outros apps Kromon.
- **Suporte.** Dá para abrir um chamado pelo próprio Fonte, com anexos, e acompanhar os chamados.
- **Chrome e Edge.** Você escolhe uma pasta e os arquivos prontos vão direto para ela.

## Download

Abra a [última versão](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases/latest) e escolha o arquivo do seu sistema. Na 1.0.14, os nomes são estes:

| Sistema | Arquivo | Como usar |
| --- | --- | --- |
| Windows | [`Kromon-Fonte-Setup-1.0.14.exe`](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases/download/v1.0.14/Kromon-Fonte-Setup-1.0.14.exe) | Instalador para o dia a dia. Nas próximas versões, o nome segue `Kromon-Fonte-Setup-<versão>.exe`. |
| Linux (Ubuntu) | [`Kromon-Fonte-1.0.14-amd64.deb`](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases/download/v1.0.14/Kromon-Fonte-1.0.14-amd64.deb) | Pacote recomendado. A atualização pede a senha de administrador. |
| Linux | [`Kromon-Fonte-1.0.14-x86_64.AppImage`](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases/download/v1.0.14/Kromon-Fonte-1.0.14-x86_64.AppImage) | Precisa do pacote `libfuse2t64`. |
| Android | [`Kromon-Fonte-1.0.14.apk`](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases/download/v1.0.14/Kromon-Fonte-1.0.14.apk) | O APK da 1.0.14 está nesta página. Nas próximas versões, o arquivo segue `Kromon-Fonte-<versão>.apk` e só aparece depois de publicado. |

O instalador com `teste` no nome (`Kromon-Fonte-teste-Setup-<versão>.exe`) é só para testes e não entra com a sua conta.

Os arquivos `latest.yml`, `latest-linux.yml`, `teste.yml` e `*.blockmap` servem ao atualizador do app. Os ZIPs da release [`ferramentas-1`](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases/tag/ferramentas-1) (Ghostscript e LibreOffice) são baixados pelo próprio Fonte na primeira vez que uma ferramenta de Documentos precisa deles; você não precisa instalá-los.

## Atualizações

O aplicativo do computador usa as releases deste repositório. Cada versão publica `latest.yml` no Windows e `latest-linux.yml` no Linux, com o instalador correspondente.

Em **Atualizações**, você escolhe quando instalar: quando quiser, ao fechar o app, de madrugada ou logo depois do download. Depois de atualizar, o Fonte mostra o que mudou, e a tela lista a data de cada versão.

No Ubuntu, o pacote `.deb` se atualiza pedindo a senha de administrador.

## Histórico de versões

As notas de cada versão ficam na [página de releases](https://github.com/RodrigoFlawkes/kromon-fonte-atualizacoes/releases).
