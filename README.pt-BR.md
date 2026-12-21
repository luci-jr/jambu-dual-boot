<a id="readme-top"></a>

<div align="center">

<img src="theme/jambu.png?v=2" alt="Jambu Logo" width="180" />

# Jambu Dual Boot

### *Seletor de Boot UEFI Universal, Seguro e Estilizado em Estética Oriental Nanquim (Sumi-e) para Linux & Windows*

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/LANG-ENGLISH-24292F?style=for-the-badge&logo=googletranslate&logoColor=white" alt="English" /></a>
  &nbsp;
  <a href="README.pt-BR.md"><img src="https://img.shields.io/badge/LANG-PORTUGU%C3%8AS%20(BR)-009C3B?style=for-the-badge&logo=googletranslate&logoColor=white" alt="Português (BR)" /></a>
</p>

[![CI](https://github.com/luci-jr/jambu-dual-boot/actions/workflows/ci.yml/badge.svg)](https://github.com/luci-jr/jambu-dual-boot/actions/workflows/ci.yml)
[![Linux Multi-Distro](https://img.shields.io/badge/OS-Linux%20Multi--Distro-E95420?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/luci-jr)
[![Windows 10/11](https://img.shields.io/badge/OS-Windows%2010%20%7C%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://microsoft.com)
[![Resolution](https://img.shields.io/badge/Resolution-Full%20HD%20%7C%20Ultrawide-8A2BE2?style=for-the-badge&logo=target&logoColor=white)](#)
[![Boot Guard](https://img.shields.io/badge/Boot--Guard-Protected-success?style=for-the-badge&logo=shield&logoColor=white)](#)
[![Engine](https://img.shields.io/badge/Engine-rEFInd%200.14.2-orange?style=for-the-badge)](https://www.rodsbooks.com/refind/)
[![License MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

</div>

---

> 💻 **Compatibilidade Universal:** Funciona nativamente com **Windows 10/11** e qualquer distribuição Linux moderna (**Ubuntu**, **Fedora**, **CachyOS**, **Arch Linux**, **Linux Mint**, **Pop!_OS**, **Debian**).

---

## 🧭 Índice Rápido de Navegação

| Seção | Conteúdo & Foco |
| :--- | :--- |
| [💡 A Ideia, a Origem & a Dor Real](#-a-ideia-a-origem--a-dor-real) | O fim do GRUB feioso e o nascimento da estética Sumi-e |
| [🎯 Pilares de Engenharia & Blindagem](#-pilares-de-engenharia-e-blindagem) | Handoff seguro, Boot Guard, timeout zero e isolamento |
| [📂 Estrutura do Projeto](#-estrutura-do-projeto) | Mapa completo dos scripts, assets Nanquim e configs |
| [🚀 Como Usar](#-como-usar) | Trilha em 3 passos: VM QEMU, Auto-Discovery e Deploy |
| [🔄 Como Desinstalar com Segurança](#-como-desinstalar-com-segurança) | Limpeza atômica da NVRAM e restauração do estado original |
| [👨‍💻 Desenvolvedor & Arquiteto](#autor) | Perfil do autor, manifesto profissional e canais de contato |

<div align="right"><a href="#readme-top"><img src="https://img.shields.io/badge/▲-Topo-24292e?style=flat-square" alt="Topo" /></a></div>

---

## 💡 A Ideia, a Origem & a Dor Real

Se tu usas dual-boot no dia a dia, conheces bem essa frustração: investes em hardware moderno, tela de alta fidelidade (Full HD, 2K ou Ultrawide), e ao ligar a máquina aparece aquela tela crua do GRUB padrão.

| O GRUB Tradicional ❌ | Jambu Dual Boot (Nanquim Zen) ✅ |
| :--- | :--- |
| 🪟 Texto serrilhado e resolução esticada (800x600) | 💎 **Resolução nativa 1080p e Ultrawide 2560x1080 cristalina** |
| 🏃‍♂️ Contagem regressiva afobada que inicia o SO errado | 🧘‍♂️ **`timeout 0`: espera tua seleção sem pressa alguma** |
| 📋 Menus cheios de opções desnecessárias de rescue/memtest | 🎯 **Apenas teus sistemas operacionais e botões essenciais** |
| ⬛ Visual de terminal cru e sem identidade visual | 🖌️ **Estética oriental Nanquim (Sumi-e) com ícones dedicados** |
| ⚠️ Risco de quebra a cada update de kernel ou Windows | 🛡️ **Handoff limpo e serviço de proteção de boot (Boot Guard)** |

<div align="right"><a href="#readme-top"><img src="https://img.shields.io/badge/▲-Topo-24292e?style=flat-square" alt="Topo" /></a></div>

---

## 🎯 Pilares de Engenharia e Blindagem

1. 🛡️ **Blindado Contra Atualizações de Kernel (Handoff UEFI Seguro):** Delega diretamente para o inicializador oficial da distribuição (`shimx64.efi`, `grubx64.efi`, `systemd-bootx64.efi` ou `bootmgfw.efi`).
2. 🔒 **Blindado Contra o Windows Update (Jambu Boot Guard):** Serviço `jambu-boot-guard.service` monitora e restaura a ordem de boot na NVRAM + cópia de contingência em `/EFI/BOOT/BOOTX64.EFI`.
3. ⏳ **Sem Boot Afobado (`timeout 0`):** Aguarda tua seleção manual indefinidamente.
4. 🔍 **Multi-Distro Plug-and-Play (`auto-setup.sh`):** Escaneia a partição EFI e gera o `refind.conf` sob medida.
5. 📦 **Isolamento Total na Partição ESP:** Instalado em `/boot/efi/EFI/jambu-dual-boot/`. Nenhum arquivo do Windows ou Linux é sobrescrito.

<div align="right"><a href="#readme-top"><img src="https://img.shields.io/badge/▲-Topo-24292e?style=flat-square" alt="Topo" /></a></div>

---

## 📂 Estrutura do Projeto

```text
jambu-dual-boot/
├── auto-setup.sh        # Motor de auto-discovery de SOs e gerador de configuração
├── install.sh           # Instalador universal seguro (multi-distro)
├── install-windows.bat  # Instalador Windows 10/11
├── uninstall.sh         # Desinstalador seguro Linux
├── uninstall-windows.bat# Desinstalador seguro Windows
├── test-vm.sh / .bat    # Simulador visual em VM QEMU isolada
├── create-live-usb.sh / .bat # Teste real via pendrive FAT32
├── preview-theme.html   # Preview instantâneo no navegador
├── refind.conf          # Configuração cirúrgica de boot e tema
├── refind_x64.efi       # Binário oficial x86_64 do rEFInd
├── .github/workflows/ci.yml # CI automatizado
├── docs/assets/         # Assets visuais e card de perfil
└── theme/nanquim/       # Wallpaper, UI de seleção e ícones Sumi-e
```

<div align="right"><a href="#readme-top"><img src="https://img.shields.io/badge/▲-Topo-24292e?style=flat-square" alt="Topo" /></a></div>

---

## 🚀 Como Usar

### 🧪 1. Testar no Simulador (100% Seguro, sem tocar no disco)
- **Windows:** `test-vm.bat` (VM QEMU), `preview-theme.html` (navegador) ou `create-live-usb.bat` (pendrive FAT32).
- **Linux:** `bash test-vm.sh`, `preview-theme.html` ou `bash create-live-usb.sh`.

### 💻 2. Instalação Definitiva no Disco
- **Windows 10/11:** Clique direito em `install-windows.bat` → **"Executar como Administrador"**.
- **Linux:**
  ```bash
  bash auto-setup.sh
  sudo bash install.sh
  ```

### 🔄 3. Como Desinstalar com Segurança
- **Windows:** `uninstall-windows.bat` como Administrador.
- **Linux:** `sudo bash uninstall.sh`

<div align="right"><a href="#readme-top"><img src="https://img.shields.io/badge/▲-Topo-24292e?style=flat-square" alt="Topo" /></a></div>

---

<a id="autor"></a>

## 👨‍💻 Desenvolvedor & Arquiteto

<div align="center">

<a href="https://github.com/luci-jr">
  <img src="docs/assets/profile-card.png" width="850" alt="Lucivaldo Junior - Terminal Profile Card" />
</a>

### Lucivaldo Junior

**Engenheiro de Software Back-end & Arquiteto de Sistemas**  
*Belém do Pará — Amazônia, Brasil*

> *“Da disciplina operacional de mais de 15 anos nas cozinhas profissionais para a engenharia de software de alta performance: calma sob pressão, resiliência técnica e foco intransigente em entregar arquiteturas limpas, concorrentes e escaláveis.”*

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/lucivaldojr)
&nbsp;&nbsp;
[![GitHub](https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/luci-jr)
&nbsp;&nbsp;
[![Portfólio](https://img.shields.io/badge/PORTFÓLIO-D97706?style=for-the-badge&logo=safari&logoColor=white)](https://portifolio.lucivaldo.cloud)

</div>
