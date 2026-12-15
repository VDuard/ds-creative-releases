<p align="center">
  <img src="docs/banner.png" alt="DS Creative · softwares para fotógrafos e filmmakers" width="820">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/3%20apps-191B1E?style=for-the-badge&labelColor=0B0C0D" alt="3 apps">
  <img src="https://img.shields.io/badge/macOS-191B1E?style=for-the-badge&labelColor=0B0C0D" alt="macOS">
  <img src="https://img.shields.io/badge/catálogo%20Ed25519-7FD4FF?style=for-the-badge&labelColor=0B0C0D" alt="catálogo assinado">
  <img src="https://img.shields.io/badge/catálogo%20#6-FFB86B?style=for-the-badge&labelColor=0B0C0D" alt="catálogo 6">
</p>

<p align="center">
  <b>Os apps da DS Creative para o dia a dia de fotógrafos e filmmakers.</b><br>
  Backup de cartões conferido, áudio dos gravadores Zoom, discos externos em ordem,<br>
  tudo instalado, atualizado e licenciado num lugar só: o <b>DS Hub</b>.
</p>

<p align="center"><a href="https://github.com/VDuard/ds-creative-releases/releases/download/dshub-v0.2.1/dshub-0.2.1-macos-arm64.pkg"><img src="https://img.shields.io/badge/Baixar%20o%20DS%20Hub%200.2.1-C6F432?style=for-the-badge&labelColor=0B0C0D" alt="Baixar o DS Hub 0.2.1"></a></p>

---

## Comece pelo DS Hub

| | |
|---|---|
| **1 · Baixe** | O instalador do DS Hub (botão acima) e abra. Ele vai para Aplicativos. |
| **2 · Escolha** | Na tela **Apps**, instale os que quiser. O DS Hub baixa, confere e instala. |
| **3 · Ative** | Em **Licença**, digite a chave `DSC-XXXX-XXXX-XXXX-XXXX` recebida por e-mail. |
| **4 · Pronto** | Atualizações chegam sozinhas. Dá para voltar de versão e escolher o canal Beta por app. |

## Apps

<table>
<tr>
<td align="center" width="96"><img src="icones/dshub.png" width="72" alt="DS Hub"></td>
<td><b>DS Hub</b><br><sub>DS Hub · central dos apps DS Creative</sub><br><br>Instala, atualiza e controla as versões dos apps DS.</td>
<td align="center"><img src="https://img.shields.io/badge/v0.2.1-C6F432?style=for-the-badge&labelColor=0B0C0D" alt="versão 0.2.1"><br><sub>15/12/2026</sub></td>
<td><a href="https://github.com/VDuard/ds-creative-releases/releases/download/dshub-v0.2.1/dshub-0.2.1-macos-arm64.pkg">macOS · instalador (Apple Silicon)</a> <sub>37 MB</sub><br><a href="https://github.com/VDuard/ds-creative-releases/releases/download/dshub-v0.2.1/dshub-0.2.1-macos-arm64.zip">macOS · app (Apple Silicon)</a> <sub>38 MB</sub></td>
</tr>
<tr>
<td align="center" width="96"><img src="icones/dsarca.png" width="72" alt="DS ARCA"></td>
<td><b>DS ARCA</b><br><sub>DS ARCA · Card Backup & Verification</sub><br><br>Backup de cartões com conferência arquivo por arquivo.</td>
<td align="center"><img src="https://img.shields.io/badge/v1.8.0-C6F432?style=for-the-badge&labelColor=0B0C0D" alt="versão 1.8.0"><br><sub>15/12/2026</sub></td>
<td><a href="https://github.com/VDuard/ds-creative-releases/releases/download/dsarca-v1.8.0/dsarca-1.8.0-macos-arm64.pkg">macOS · instalador (Apple Silicon)</a> <sub>20 MB</sub></td>
</tr>
<tr>
<td align="center" width="96"><img src="icones/dsaw.png" width="72" alt="DS.AW"></td>
<td><b>DS.AW</b><br><sub>DS Áudio Workstation</sub><br><br>Takes dos gravadores Zoom Essential num mixer multipista.</td>
<td align="center"><img src="https://img.shields.io/badge/v0.7.0-C6F432?style=for-the-badge&labelColor=0B0C0D" alt="versão 0.7.0"><br><sub>15/12/2026</sub></td>
<td><a href="https://github.com/VDuard/ds-creative-releases/releases/download/dsaw-v0.7.0/dsaw-0.7.0-macos-arm64.zip">macOS · app (Apple Silicon)</a> <sub>46 MB</sub></td>
</tr>
<tr>
<td align="center" width="96"><img src="icones/dsdiskcleaner.png" width="72" alt="DS Disk Cleaner"></td>
<td><b>DS Disk Cleaner</b><br><sub>Discos</sub><br><br>Espaço, arquivos, backup conferido e limpeza dos discos externos.</td>
<td align="center"><img src="https://img.shields.io/badge/v1.2.0-C6F432?style=for-the-badge&labelColor=0B0C0D" alt="versão 1.2.0"><br><sub>15/12/2026</sub></td>
<td><a href="https://github.com/VDuard/ds-creative-releases/releases/download/dsdiskcleaner-v1.2.0/dsdiskcleaner-1.2.0-macos-arm64.pkg">macOS · instalador (Apple Silicon)</a> <sub>40 MB</sub></td>
</tr>
</table>

<sub>Versões estáveis. As betas aparecem no DS Hub para quem escolher o canal Beta. Todas as versões ficam em <a href="../../releases">Releases</a>.</sub>

## Segurança

| | |
|---|---|
| **Catálogo assinado** | `catalogo.json` é assinado com Ed25519 (`catalogo.json.sig`). O DS Hub recusa qualquer catálogo alterado ou mais antigo que o último que viu. |
| **Instalador conferido** | Cada arquivo tem o SHA-256 no catálogo. O DS Hub só instala se o arquivo baixado bater. |
| **Troca segura** | No Mac, o app é conferido (identificador, versão e assinatura) antes de substituir o anterior; se algo falhar, o anterior volta. |
| **Privacidade** | Nada é enviado sem escolha. Instalações, erros e uso são ligados em separado no DS Hub › Privacidade. |

## Neste repositório

`catalogo.json` e `catalogo.json.sig` (lidos pelo DS Hub), `icones/` e os instaladores em **Releases** (`dsaw-v0.7.1`, `dsarca-v1.8.0`…). O código dos apps fica em repositórios privados.

<sub>Este README é gerado a cada publicação pelo <code>publicar.py</code> do DS Hub. Não edite à mão.</sub>

## Identidade

**60 %** fundo quase preto, **30 %** cinzas, **10 %** verde-limão só no que importa. Azonix na marca, fonte do sistema no texto, JetBrains Mono nos números. A mesma regra em todos os apps DS.

<p align="center"><img src="docs/rodape.png" alt="DS Creative · 60 · 30 · 10" width="820"></p>
