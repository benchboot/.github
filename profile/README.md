<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="benchboot-horizontal-escuro.svg">
  <img src="benchboot-horizontal.svg" alt="BenchBoot" width="300" height="64">
</picture>

**O pendrive de serviço da assistência técnica, em código aberto.**

Um pendrive que dá boot em qualquer PC, em BIOS ou UEFI e com Secure Boot, com um Windows Live
completo, um Linux de diagnóstico de hardware e as ferramentas de recuperação da bancada.
Nada pirata: só software livre, gratuito para uso comercial ou licenciado.

[benchboot.com](https://benchboot.com) ·
[Repositório](https://github.com/benchboot/benchboot) ·
[Releases](https://github.com/benchboot/benchboot/releases) ·
[Como contribuir](https://github.com/benchboot/benchboot/blob/main/CONTRIBUTING.md) ·
[English](https://github.com/benchboot/benchboot/blob/main/README.en.md)

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18317/badge)](https://www.bestpractices.dev/projects/18317)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/benchboot/benchboot/badge)](https://scorecard.dev/viewer/?uri=github.com/benchboot/benchboot)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](https://github.com/benchboot/benchboot/blob/main/LICENSE)

</div>

## A família BB

| | Produto | O que é |
| --- | --- | --- |
| <img src="bb-live-simbolo.svg" alt="" width="32" height="32"> | **BB Live** | Windows Live (WinPE) com Explorer, menu Iniciar e as ferramentas que o técnico já conhece, mais os testes de GPU, bateria e fonte. Já rodou o BB Live? |
| <img src="bb-diag-simbolo.svg" alt="" width="32" height="32"> | **BB Diag** | Debian Live com o `bb-diag`: testes de GPU, bateria, fonte, CPU e RAM, com laudo gravado no próprio pendrive. |
| <img src="bb-maker-simbolo.svg" alt="" width="32" height="32"> | **BB Maker** | App de Windows que monta o pendrive: instala o Ventoy, baixa as imagens e confere o SHA-256 de cada uma antes de gravar. |

## Como participar

- Relate bugs e peça melhorias nas [issues](https://github.com/benchboot/benchboot/issues).
- Falhas de segurança: use o [relato privado](https://github.com/benchboot/benchboot/security/advisories/new), nunca uma issue pública.
- Código sob a licença MIT, mantido pela Fabrintek.
