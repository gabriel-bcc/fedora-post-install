# Guia Pós-Instalação do Fedora Super Poderoso Caseiro

![Fedora](https://img.shields.io/badge/Fedora-44-51A2DA?style=for-the-badge&logo=fedora&logoColor=white)
![Licença](https://img.shields.io/badge/Licen%C3%A7a-CC%20BY%204.0-lightgrey?style=for-the-badge)
![PT-BR](https://img.shields.io/badge/Idioma-pt--BR-009C3B?style=for-the-badge)

Esse é meu post-install do Fedora 44, feito para ser parecido com a facilidade e usabilidade de distros já prontas como bazzite ou ultramarine.
O guia é levemente opinativo pro que eu uso e acho ideal.
É um guia copia e cola, em menos de 15 minutos você configura tudo.

**Testado em:** Fedora 44 Workstation (dnf5) · **Última atualização:** agosto de 2026

> [!WARNING]
> A parte de cima é segura pra qualquer um. A parte de baixo (*Oque eu adiciono por fora*) mexe em kernel, memória e disco, então leia antes de colar. Se quebrar seu sistema a culpa não é minha, mas tem uma seção de [como desfazer](#como-desfazer) no fim.

## Índice

- [Atualizar o sistema antes de tudo](#atualizar-o-sistema-antes-de-tudo)
- [Plugins do dnf5](#plugins-do-dnf5)
- [Configuração dos repositórios necessários](#configuração-dos-repositórios-necessários)
- [Configuração de codecs](#configuração-de-codecs)
- [Firmwares](#firmwares)
- [Configuração de drivers da GPU](#configuração-de-drivers-da-gpu)
- [Flatpak](#flatpak)
- [Snapshots](#snapshots)
- [Outros pacotes essenciais](#outros-pacotes-essenciais)
- [Limpeza final](#limpeza-final)
- [Jogos](#jogos)
- [Oque eu adiciono por fora](#oque-eu-adiciono-por-fora)
- [Como desfazer](#como-desfazer)

---

## Atualizar o sistema antes de tudo

```bash
sudo dnf upgrade --refresh -y
sudo reboot
```

## Plugins do dnf5

Se sua instalação é enxuta, o `config-manager` e o `copr` não vêm por padrão e metade dos comandos daqui pra frente quebra.

```bash
sudo dnf install -y dnf5-plugins
```

## Configuração dos repositórios necessários

Iremos adicionar todos os repositórios do RPMFusion com um único comando.

```bash
# Etapa 1: Habilitar Free e Nonfree (instala direto via URL)
sudo dnf install -y https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm

# Etapa 2: Habilitar Tainted (agora que os repos estão disponíveis)
# free-tainted = libdvdcss e cia | nonfree-tainted = firmwares
sudo dnf install -y rpmfusion-free-release-tainted rpmfusion-nonfree-release-tainted

# Metadados pra GNOME Software/Discover mostrarem apps do RPM Fusion
sudo dnf install -y rpmfusion-free-appstream-data rpmfusion-nonfree-appstream-data
```

Só copiar e colar.

### Acelerar o dnf

O nome da opção é `max_parallel_downloads`, com o `max_`. Sem isso o dnf reclama de opção desconhecida (é o erro mais comum de guia copiado errado por aí).

```bash
sudo dnf config-manager setopt max_parallel_downloads=10 fastestmirror=True
```

Pra ver se pegou:

```bash
dnf --dump-main-config | grep -E '^(fastestmirror|max_parallel_downloads) ='
```

Se o download piorar, desliga só o fastestmirror com `sudo dnf config-manager setopt fastestmirror=False`.

## Configuração de codecs

O `groupupdate` era atalho do dnf4 e morreu no dnf5. Hoje é `dnf update @grupo`.

```bash
# Trocar ffmpeg-free pelo ffmpeg completo
sudo dnf swap -y ffmpeg-free ffmpeg --allowerasing

# Grupo de codecs do RPM Fusion
sudo dnf update -y @multimedia --setopt="install_weak_deps=False" --exclude=PackageKit-gstreamer-plugin

# Garantir o repo do OpenH264 da Cisco ligado
sudo dnf config-manager setopt fedora-cisco-openh264.enabled=1

# Codecs essenciais
sudo dnf install -y x264 x265 fdk-aac pipewire-codec-aptx libldac svt-av1
sudo dnf install -y gstreamer1-plugins-bad-freeworld gstreamer1-libav
sudo dnf install -y mozilla-openh264 gstreamer1-plugin-openh264
```

Se reclamar que o grupo não existe, instala na mão:

```bash
sudo dnf install -y --setopt="install_weak_deps=False" --exclude=PackageKit-gstreamer-plugin \
  gstreamer1-plugins-good gstreamer1-plugins-bad-free gstreamer1-plugins-bad-freeworld \
  gstreamer1-plugins-ugly gstreamer1-plugins-ugly-free gstreamer1-plugin-openh264
```

Testar:

```bash
ffmpeg -hide_banner -codecs | grep -E ' (h264|hevc|aac) '
```

Codec pra rodar DVD e Blu-ray, quase ninguem deve usar mas tem:

```bash
sudo dnf install -y libdvdcss libaacs libbdplus
```

## Firmwares

```bash
sudo fwupdmgr refresh
sudo fwupdmgr update
```

O jeito preguiçoso, que resolve a maioria dos casos de wifi e bluetooth que não funcionam (vem do nonfree-tainted e instala bastante coisa):

```bash
sudo dnf --repo=rpmfusion-nonfree-tainted install "*-firmware"
```

Ou escolhendo a dedo:

```bash
# Wifi Broadcom
sudo dnf install -y b43-firmware

# Bluetooth Broadcom
sudo dnf install -y broadcom-bt-firmware
```

Irei adicionar mais firmwares específicos no futuro, provavelmente em uma página separada.

## Configuração de drivers da GPU

### NVIDIA

Driver NVIDIA é a parte mais chata do guia. Se der qualquer problema, o [guia do RPMFusion](https://rpmfusion.org/Howto/NVIDIA) é a fonte oficial.

Se você tiver um GTX 1650+ ou RTX 2000+:

```bash
sudo dnf install -y akmod-nvidia
sudo dnf install -y xorg-x11-drv-nvidia-cuda
```

> [!IMPORTANT]
> **COM SECURE BOOT ATIVADO (provavelmente está) o módulo compila mas não carrega**, porque não vai assinado. Ao invés de desligar o Secure Boot, assina:
> ```bash
> sudo dnf install -y akmods
> sudo kmodgenca -a
> sudo mokutil --import /etc/pki/akmods/certs/public_key.der
> ```
> O `mokutil` pede uma senha temporária. Reinicia e, na tela azul do MOK Manager, vai em Enroll MOK > Continue > digita a senha.

Espere uns 15 minutos pra ter garantia que o driver compilou, e antes de reiniciar confira:

```bash
modinfo -F version nvidia    # tem que cuspir a versão do driver
mokutil --sb-state           # estado do Secure Boot
```

Se o `modinfo` não devolver nada, não reinicia ainda. Roda `sudo akmods --force` e olha os logs em `/var/cache/akmods/`.

### AMD

O driver do Fedora vem sem H264/H265 por causa de patente. Aqui é `swap` e não `install`, senão dá conflito de pacote:

```bash
sudo dnf swap -y mesa-va-drivers mesa-va-drivers-freeworld
sudo dnf swap -y mesa-vdpau-drivers mesa-vdpau-drivers-freeworld
```

```bash
# Só se você usa Steam/Wine (32 bits)
sudo dnf swap -y mesa-va-drivers.i686 mesa-va-drivers-freeworld.i686
```

### Intel

```bash
# Broadwell (5ª gen, 2014) ou mais novo, incluindo Arc
sudo dnf install -y intel-media-driver
```

```bash
# Anterior a Broadwell
sudo dnf install -y libva-intel-driver
```

Pra testar aceleração de vídeo em qualquer GPU:

```bash
sudo dnf install -y libva-utils
vainfo | grep -iE 'h264|hevc'
```

## Flatpak

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak remote-modify --enable flathub
```

Antes de apagar o remote do Fedora, veja se você já instalou algo de lá, porque esses apps ficam órfãos e param de atualizar:

```bash
flatpak list --columns=application,origin | grep -i fedora
```

Se não vier nada:

```bash
flatpak remote-delete fedora --force
```

## Snapshots

Extremamente útil se você fizer porcaria no sistema e ele quebrar.
O fedora normalmente vem com Btrfs como filesystem, então utilizaremos o snapshot nativo dele.
O btrfs-assistant é só a carinha bonita, quem trabalha é o snapper, e ele não faz nada até você criar uma config.

```bash
sudo dnf install -y btrfs-assistant snapper

# Criar a config do sistema (uma vez só)
sudo snapper -c root create-config /

# Snapshot na mão antes de mexer em algo arriscado
sudo snapper -c root create -d "antes de mexer em X"

# Listar
sudo snapper -c root list
```

> [!CAUTION]
> Snapshot **não é backup**, ele mora no mesmo disco. No layout padrão do Fedora o `/home` é subvolume separado, então snapshot de `/` não volta (nem apaga) seus arquivos. E pra dar boot dentro de um snapshot você precisa de algo tipo grub-btrfs (COPR), senão salvar um sistema que não liga vai exigir live USB.

## Outros pacotes essenciais

```bash
sudo dnf install -y webkit2gtk4.1 gtk3 librsvg2 libappindicator-gtk3 exfatprogs ntfs-3g fuse fuse-libs fastfetch libva-utils p7zip p7zip-plugins unzip
flatpak install -y flathub it.mijorus.gearlever
flatpak install -y flathub io.github.flattool.Warehouse
flatpak install -y flathub com.github.tchx84.Flatseal
flatpak install -y flathub io.missioncenter.MissionCenter
```

## Limpeza final

```bash
sudo dnf autoremove -y
sudo dnf clean all
```

---

## Jogos

Eu não jogo muito no PC, então aqui é o básico que funciona sem gambiarra, e não um guia de tuning pra arrancar 3 fps. Se você quer o pacote completo já pronto, honestamente instala Bazzite e seja feliz.

### Steam

```bash
sudo dnf install -y steam
```

Vem do RPM Fusion nonfree, que você já habilitou lá em cima. Junto vem o `steam-devices` (regras udev pros controles) e o `ntsync-autoload`, então controle e ntsync funcionam sem você fazer nada.

Se o dnf disser que não achou:

```bash
sudo dnf config-manager setopt rpmfusion-nonfree-steam.enabled=1
```

Depois de abrir, ativa o Proton em **Steam > Configurações > Compatibilidade > Ativar Steam Play para todos os outros títulos**.

> [!NOTE]
> Eu recomendo o Steam nativo (RPM) e não o Flatpak. O nativo usa a pilha gráfica do sistema e o mangohud/gamemode do sistema funcionam nele. No Flatpak você depende do sandbox, precisa liberar HD externo no Flatseal e instalar as camadas Vulkan separadas.

### Proton-GE

```bash
flatpak install -y flathub net.davidotek.pupgui2
```

ProtonUp-Qt, serve pra instalar o GE-Proton com dois cliques. Usa quando um jogo não roda com o Proton oficial. Antes de brigar com um jogo, dá uma olhada no [ProtonDB](https://www.protondb.com/), 90% das vezes alguém já resolveu.

### Overlay, GameMode e gamescope

```bash
# FPS, temperatura e afins na tela (o .i686 é pra jogo 32 bits)
sudo dnf install -y mangohud mangohud.i686

# GameMode (o 32 bits importa pelo mesmo motivo)
sudo dnf install -y gamemode gamemode.i686

# Microcompositor da Valve, o mesmo do Steam Deck
sudo dnf install -y gamescope
```

Nas opções de inicialização do jogo (botão direito > Propriedades > Opções de inicialização):

```
mangohud gamemoderun %command%
```

Ou jogando tudo dentro do gamescope, útil pra jogo que se perde com dois monitores:

```
gamescope -W 1920 -H 1080 -r 144 -f -- mangohud gamemoderun %command%
```

Testar sem abrir jogo:

```bash
gamemoded -t        # roda os testes do GameMode
mangohud vkcube     # overlay tem que aparecer
```

O overlay padrão é feio e cheio de informação. Isso aqui é o suficiente:

```bash
mkdir -p ~/.config/MangoHud && tee ~/.config/MangoHud/MangoHud.conf > /dev/null << 'EOF'
fps
frametime
cpu_temp
gpu_temp
ram
vram
position=top-left
font_size=20
background_alpha=0.4
EOF
```

Se você insistiu no Steam Flatpak, o mangohud do sistema não vale, precisa das camadas:

```bash
flatpak install -y flathub org.freedesktop.Platform.VulkanLayer.MangoHud
flatpak install -y flathub org.freedesktop.Platform.VulkanLayer.gamescope
```

### Jogo que não é da Steam

```bash
# Lutris já está no repo oficial do Fedora
sudo dnf install -y lutris

# Epic, GOG e Amazon
flatpak install -y flathub com.heroicgameslauncher.hgl

# Jogo/programa Windows solto, sem loja
flatpak install -y flathub com.usebottles.bottles
```

Depois de instalar o Lutris, vai em **Preferências > Runners > Wine** e instala o Wine-GE, é o equivalente do GE-Proton pra fora da Steam.

### Oque você NÃO precisa fazer

Guia velho de gaming manda fazer um monte de coisa que hoje é inútil no Fedora:

- **`vm.max_map_count`**: o Fedora já sobe esse valor há várias versões, não precisa mexer em sysctl nenhum por causa de Hogwarts Legacy ou CS2.
- **esync/fsync**: o Proton já usa sozinho com kernel novo, não precisa de variável de ambiente.
- **Habilitar serviço do GameMode**: não existe, ele sobe por D-Bus quando o jogo pede.
- **Instalar driver Vulkan 32 bits na mão**: o pacote do steam já arrasta as libs i686 que ele precisa.

E se você habilitou o `scx_lavd` lá embaixo, tem gente que jura que melhora o frame pacing e 1% low. Eu não tenho número nenhum pra provar, testa e vê se você sente diferença.

---

## Oque eu adiciono por fora

**Essa parte aqui já é bem mais opinada e não é essencial.** Faz um snapshot antes.

### Scheduler eBPF

```bash
# O Fedora já empacota os schedulers, confere primeiro:
dnf info scx-scheds
```

Se não achar, ou se você quiser as versões mais novas, usa o COPR do CachyOS:

```bash
# Adicionar o repositório e os pacotes:
sudo dnf copr enable bieszczaders/kernel-cachyos-addons
sudo dnf install -y scx-scheds scx-tools
```

O `scx-tools` é obrigatório: da versão 1.0.18 pra frente o `scx_loader` e o `scxctl` saíram do pacote principal.

```bash
# Configurar pra iniciar junto:
sudo mkdir -p /etc/scx_loader && sudo tee /etc/scx_loader/config.toml > /dev/null << 'EOF'
default_sched = "scx_lavd"
default_mode = "Auto"
EOF
sudo systemctl enable --now scx_loader.service
```

Pra verificar se o scheduler assumiu de verdade:

```bash
systemctl is-active scx_loader
cat /sys/kernel/sched_ext/root/ops
# Deve mostrar: lavd
```

### Ativar PREEMPT=lazy

Essa parte sacrifica um pouco de throughput por latência, aqui eu uso a opção lazy por equilíbrio (kernel 6.13+).

```bash
sudo grubby --update-kernel=ALL --args="preempt=lazy" && reboot
```

Para verificar se funcionou:

```bash
cat /proc/cmdline | grep -o 'preempt=lazy'
sudo dmesg | grep -i "dynamic preempt"
# Deve mostrar: Dynamic Preempt: lazy
```

### Zram

O fedora já vem com zram configurado, mas eu gosto de mexer nele.
Pra 8GB use `zram-size = ram`, para 16GB+ use `zram-size = ram / 2`.
Em algumas CPUs zstd tem desempenho próximo de lz4 e oferece melhor compressão, no entanto, lz4 é mais fácil de recomendar.

```bash
sudo mkdir -p /etc/systemd/zram-generator.conf.d && sudo tee /etc/systemd/zram-generator.conf.d/custom.conf > /dev/null << 'EOF'
[zram0]
zram-size = ram
compression-algorithm = lz4
EOF
```

Agora aplica, senão o arquivo fica lá enfeitando até o próximo boot:

```bash
sudo systemctl daemon-reload
sudo systemctl restart systemd-zram-setup@zram0.service
```

Conferir:

```bash
zramctl
swapon --show
```

### Modificar gerenciamento de RAM

Essa configuração é útil caso você tenha 8GB, para 16GB+ só as duas primeiras linhas fazem diferença de verdade.

```bash
sudo tee /etc/sysctl.d/99-zram-tuning.conf >/dev/null <<'EOF'
# zram é RAM, trocar página é barato, então vale trocar mais
vm.swappiness = 100

# zram não ganha nada lendo página em lote
vm.page-cluster = 0

# Começa a liberar memória antes de encostar na parede (padrão = 10)
vm.watermark_scale_factor = 125

# Reserva de emergência, mais ou menos 1% da RAM
# 8GB = 90000 | 16GB = 180000 | 32GB = 350000
vm.min_free_kbytes = 90000
EOF

sudo sysctl --system
```

Conferir:

```bash
sysctl vm.swappiness vm.page-cluster vm.watermark_scale_factor vm.min_free_kbytes
```

### Trocar DNS padrão

O Fedora por padrão usa o dns da rede, que normalmente é o do ISP, para mais privacidade eu troco pelo adguard.

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d && sudo tee /etc/systemd/resolved.conf.d/adguard.conf > /dev/null <<'EOF'
[Resolve]
DNS=94.140.14.14#dns.adguard-dns.com 94.140.15.15#dns.adguard-dns.com
DNS=2a10:50c0::ad1:ff#dns.adguard-dns.com 2a10:50c0::ad2:ff#dns.adguard-dns.com
DNSOverTLS=yes
DNSSEC=allow-downgrade
EOF

sudo systemctl restart systemd-resolved
```

Esse é o passo que faltava aqui e o motivo do DNS "não funcionar" pra muita gente: o DNS que vem do DHCP é por interface e ganha do DNS global. Tem que mandar o NetworkManager ignorar:

```bash
# Descobrir o nome da conexão ativa
nmcli -t -f NAME connection show --active

# Aplicar (troca NOME_DA_CONEXAO)
sudo nmcli connection modify "NOME_DA_CONEXAO" ipv4.ignore-auto-dns yes ipv6.ignore-auto-dns yes
sudo nmcli connection up "NOME_DA_CONEXAO"
```

Conferir:

```bash
resolvectl status | grep -A3 'Current DNS'
resolvectl query example.com
```

> [!WARNING]
> Com `DNSOverTLS=yes`, portal cativo de wifi público (hotel, aeroporto) para de funcionar, e rede corporativa com domínio interno também quebra. Nesses casos usa `DNSOverTLS=opportunistic`.

### Diminuir o tempo de boot

Esse serviço espera o sistema ter acesso a internet para iniciar, normalmente dá pra tirar sem efeito nenhum.

```bash
sudo systemctl disable NetworkManager-wait-online.service
```

> [!WARNING]
> Só faz isso se você não tem montagem de rede no fstab (NFS/SMB) nem serviço dependendo de `network-online.target`, senão o boot começa a dar erro de montagem.

### Trocar scheduler I/O

Aqui você configura oque o kernel deve priorizar no disco.

```bash
# Ver os schedulers disponíveis e o ativo [entre colchetes] de todos os discos
for d in /sys/block/*/queue/scheduler; do echo "$d -> $(cat $d)"; done
```

Para tornar a mudança permanente, crie uma regra udev. Uma só cobre os três casos, e o `SUBSYSTEM=="block"` evita casar com os device nodes de caractere do NVMe, que não tem scheduler nenhum:

```bash
sudo tee /etc/udev/rules.d/60-io-scheduler.rules > /dev/null << 'EOF'
# NVMe: sem scheduler, o controle é feito pelo próprio drive
ACTION=="add|change", SUBSYSTEM=="block", KERNEL=="nvme[0-9]*n[0-9]*", ATTR{queue/scheduler}="none"

# SSD SATA: mq-deadline é simples e eficiente
ACTION=="add|change", SUBSYSTEM=="block", KERNEL=="sd[a-z]*", ATTR{queue/rotational}=="0", ATTR{queue/scheduler}="mq-deadline"

# HDD: bfq prioriza latência e é bom para discos mecânicos
ACTION=="add|change", SUBSYSTEM=="block", KERNEL=="sd[a-z]*", ATTR{queue/rotational}=="1", ATTR{queue/scheduler}="bfq"
EOF
```

Agora reiniciar as regras e conferir:

```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
for d in /sys/block/*/queue/scheduler; do echo "$d -> $(cat $d)"; done
```

### Trocar o shell padrão pelo fish

Não recomendo trocar o shell padrão pelo fish, porque muitos comandos e script vao quebrar nele, mas eu uso porque ele é foda.
Tem um meio caminho sem risco: instalar e configurar só o emulador de terminal pra abrir o fish (nas preferências do terminal, "executar comando personalizado"). Aí nenhum script quebra.

```bash
sudo dnf install -y fish
```

Se quiser trocar o shell de login mesmo assim:

```bash
sudo dnf install -y util-linux-user
grep -qxF "$(command -v fish)" /etc/shells || command -v fish | sudo tee -a /etc/shells
chsh -s "$(command -v fish)"
```

O grep na frente evita duplicar a linha no `/etc/shells` se você rodar duas vezes. E nunca troca o shell do root.

### Limitar cstate = 1

Isso é um fix pro meu hardware AMD, se eu não limitar ele da pau, provavelmente você não vai precisar, só se você usa um laptop com AMD (provavelmente nas proximas versões do kernel isso esteja corrigido).

```bash
sudo grubby --update-kernel=ALL --args="processor.max_cstate=1"
```

> [!CAUTION]
> Em laptop isso impede a CPU de entrar nos estados de baixo consumo, então bateria e temperatura pioram bastante. Antes de apelar pra isso, tenta kernel mais novo, atualizar a BIOS ou `amd_pstate=guided`.

### Melhorar as fontes

Instalar o freetype do RPMFusion:

```bash
sudo dnf install -y freetype-freeworld
```

Reinicia a sessão depois. Hoje o ganho é bem menor do que era anos atrás, porque o freetype do próprio Fedora já habilita boa parte do rendering, então se você não notar diferença pode remover sem medo.

---

## Como desfazer

Se alguma coisa da parte de baixo te incomodar:

```bash
# Argumentos de kernel
sudo grubby --update-kernel=ALL --remove-args="preempt=lazy"
sudo grubby --update-kernel=ALL --remove-args="processor.max_cstate=1"

# sysctl, zram, udev, DNS
sudo rm /etc/sysctl.d/99-zram-tuning.conf && sudo sysctl --system
sudo rm /etc/systemd/zram-generator.conf.d/custom.conf && sudo systemctl restart systemd-zram-setup@zram0.service
sudo rm /etc/udev/rules.d/60-io-scheduler.rules && sudo udevadm control --reload-rules && sudo udevadm trigger
sudo rm /etc/systemd/resolved.conf.d/adguard.conf && sudo systemctl restart systemd-resolved

# Scheduler eBPF
sudo systemctl disable --now scx_loader.service

# Serviço de boot
sudo systemctl enable NetworkManager-wait-online.service

# Shell de login
chsh -s /bin/bash
```

---

Achou erro, comando que quebrou ou tem coisa melhor pra sugerir? Abre uma issue.

Texto sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br), faz o que quiser desde que dê os créditos.
