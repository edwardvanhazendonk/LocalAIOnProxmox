# Workshop lokale AI op Proxmox

Benodigd:
- PC hardware, 32GB met snelle CPU en PCIe slot</br>
- Grafische kaart die LLM's ondersteund, technisch minimum 4GB, praktisch vanaf 8 GB</br>
- miminaal 128GB storage voor Proxmox en wat kleine VMs met AI</br>

Wat gaan we doen:
- Proxmox installatie</br>
- Proxmox voorbereiden voor NVidia drivers</br>
- LXC container met Ollama maken</br>
- LXC container met Ollama tunen</br>
- LXC container met OpenWebUI maken (kan ook met Ollama)</br>
- Ollama LXC container omzetten naar llama.cpp (Ollama heeft een oude versie, voor nieuwe features heb je de laatste versies nodig)</br>
- Diverse tuning</br>


![Schets van wat we bouwen](proxmox-gpu-stack.png)

# Referenties

Let op de referenties zijn soms nieuwer in gekozen software, met Blackwell is dat prima, soms met oudere hardware dien je voorgaande versies te gebruiken.</br>
- Cuda Toolkit 12-8 werkte voor mij goed</br>
- drivers zijn zeer afhankelijk van je kaart, je kunt meerdere versies proberen</br>

[Digital Spaceport series 1](https://digitalspaceport.com/how-to-setup-an-ai-server-homelab-beginners-guides-ollama-and-openwebui-on-proxmox-lxc/)</br>
[Digital Spaceport series 2](https://digitalspaceport.com/llama-cpp-on-proxmox-9-lxc-how-to-setup-an-ai-server-homelab-beginners-guides/)</br>
[Digital Spaceport series 3](https://digitalspaceport.com/how-to-setup-vllm-local-ai-homelab-ai-server-beginners-guides/)</br>

[LXC unprivileged met Proxmox](https://rovingclimber.com/2026/09/13/nvidia-gpu-passthrough-into-an-unprivileged-proxmox-lxc/)</br>

# Caveats

cuda-toolkit-13-2 werkte bij mij niet lekker teruggegaan naar 12-8 waar ik eerder ervaring mee had</br>

llama.cpp versie v1.2.0 compilede niet lekker</br>

Kernel 7.0 is niet altijd de beste keuze, oudere Proxmox versies leken er issues mee te hebben</br>

# Installatie proxmox

Download [Proxmox VE 9.3 ISO van ](https://proxmox.com/en/downloads) controleer de SHA256SUM.</br>
Download [Ventoy](https://www.ventoy.net/en/download.html) voor je OS, handig indien je vaak verschillende ISO's serveert</br>

Ventoy is niet noodzakelijk maar een handige tool om meerdere ISO's aan te kunnen bieden voor je </br>hardware, deze tool emuleert een CDROM voor de hardware waarmee een geselecteerde ISO voor de installatie er als lokaal geladen ISO op een memory stick uitziet. Werkt met Linux maar ook </br>Windows!

Zet de Proxmox iso op je USB stick via Ventoy of je favoriete ISO naar USB tool (zoals Rufus).</br>

## Controle op PCI Devices

Na installatie is je Proxmox server bereikbaar op </br>
- https://IP:8006/</br>
- ssh://IP</br>

![](2026-12-2811_19_48-proxmoxai.png)

Waarschijnlijk heb je geen licentie, zet dan de beide enterprise repo's uit in Proxmox.</br>
Met de in het vervolg genoemde community-tools kun je de nagschermen uitzetten en Proxmox verder verbeteren, bijv. voor het laden van microcode.</br>

Log aan met een ssh console op de Proxmox server</br>
```bash
# Linux pve 7.0.14-30-pve #1 SMP PREEMPT_DYNAMIC PMX 7.0.14-30 (2026-11-16T21:55Z) x86_64
# The programs included with the Debian GNU/Linux system are free software;
# the exact distribution terms for each program are described in the
# individual files in /usr/share/doc/*/copyright.
#
# Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
# permitted by applicable law.
root@pve:~# lspci
00:02.0 VGA compatible controller: Intel Corporation CoffeeLake-S GT2 [UHD Graphics 630]
01:00.0 VGA compatible controller: NVIDIA Corporation TU104GL [Quadro RTX 4000] (rev a1)
01:00.1 Audio device: NVIDIA Corporation TU104 HD Audio Controller (rev a1)
01:00.2 USB controller: NVIDIA Corporation TU104 USB 3.1 Host Controller (rev a1)
01:00.3 Serial bus controller: NVIDIA Corporation TU104 USB Type-C UCSI Controller (rev a1)
root@pve:~#
```

## Installatie NVidia drivers op Proxmox

Installatie van de prereqs, update je apt repos en upgrade eerst alle packages zodat de machine helemaal bij is.</br>

```bash
root@pve:~# apt update
root@pve:~# apt upgrade
# installeer alle pacakges die Nvidia nodig heeft om juist geinstalleerd  te worden.
root@pve:~# apt install g++ freeglut3-dev build-essential libx11-dev libxmu-dev libxi-dev libglu1-mesa-dev libfreeimage-dev libglfw3-dev wget htop btop nvtop glances git pciutils build-essential cmake curl libcurl4-openssl-dev libssl-dev -y
```

Installeer cuda toolkit Proxmox, is gebaseerd op Debian 13

```bash
root@pve:~# wget https://developer.download.nvidia.com/compute/cuda/repos/debian13/x86_64/cuda-keyring_1.1-1_all.deb
root@pve:~# dpkg -i cuda-keyring_1.1-1_all.deb
root@pve:~# apt update && apt -y install cuda-toolkit-12-8

# Voeg volgende regel toe aan je .bashrc
# export PATH=/usr/local/cuda-13.2/bin${PATH:+:${PATH}}
root@pve:~# vi /root/.bashrc

# We gaan nu de drivers installeren, deze zijn afhankelijk van de kernel headers en proxmox no-subscription:
root@pve:~# cat > proxmox.sources << EOF
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

root@pve:~# apt update
root@pve:~# apt install pve-headers-$(uname -r)
```

Controleer of de Cuda Toolkit gevonden kan worden
```bash
root@pve:~# source .bashrc
root@pve:~# nvcc --version
# nvcc: NVIDIA (R) Cuda compiler driver
# Copyright (c) 2005-2026 NVIDIA Corporation
# Built on Fri_May_08_10:53:34_AM_PDT_2026
# Cuda compilation tools, release 13.2, V13.2.86
# Build cuda_13.2.r13.2/compiler.37953736_0
```

NVCC is een Nvidia compiler, nodig voor de driver compilaties</br>

Vanuit [NVidia Drivers](https://www.nvidia.com/en-us/drivers/unix/)</br> Dit zijn de proprietary drivers, de opensource drivers zijn hier [NVidia OS drivers](https://www.nvidia.com/en-us/drivers/) te downloaden, geen ervaring mee.</br>

Door te klikken op latest production branch version krijg je een overzicht van welke kaarten ondersteund zijn.</br>

Voor de uitgebreide readme kijk hier:</br> [README van NVidia](https://us.download.nvidia.com/XFree86/Linux-x86_64/620.85.02/README/index.html)</br>

We gaan nu de Drivers downloaden op je proxmox machine (nodig omdat je LXC containers tegen deze drivers connecten)</br>

```bash
root@pve:~# wget https://us.download.nvidia.com/XFree86/Linux-x86_64/620.85.02/NVIDIA-Linux-x86_64-620.85.02.run
# De driver is een executable, maak hem executable voor de installatie en herstart je machine
root@pve:~# chmod +x NV*
root@pve:~# reboot
```

Voor oudere versies zou je deze kunnen proberen
```bash
root@pve:~# wget https://download.nvidia.com/XFree86/Linux-x86_64/560.35.03/NVIDIA-Linux-x86_64-560.35.03.run
root@pve:~# wget https://download.nvidia.com/XFree86/Linux-x86_64/570.211.01/NVIDIA-Linux-x86_64-570.211.01.run.sha256sum
root@pve:~# wget https://download.nvidia.com/XFree86/Linux-x86_64/570.211.01/NVIDIA-Linux-x86_64-570.211.01.run
root@pve:~# wget https://download.nvidia.com/XFree86/Linux-x86_64/560.35.03/NVIDIA-Linux-x86_64-560.35.03.run.sha256sum
```

Na de reboot controleren we of de cuda toolkit nog steeds gevonden kan worden
```bash
root@pve:~# nvcc --version
```

Voor NVidia drivers is het belangrijk dat de Nouveau drivers niet zijn geladen.</br>
![](2026-12-2811_47_23-proxmoxai.png)
```bash
root@pve:~# lsmod | grep nouveau
nouveau              2977792  0
gpu_sched              69632  1 nouveau
drm_gpuvm              53248  1 nouveau
mxm_wmi                12288  1 nouveau
drm_ttm_helper         20480  1 nouveau
ttm                   126976  3 drm_ttm_helper,i915,nouveau
drm_exec               12288  2 drm_gpuvm,nouveau
drm_display_helper    286720  2 i915,nouveau
i2c_algo_bit           16384  2 i915,nouveau
video                  77824  2 i915,nouveau
wmi                    32768  6 hp_wmi,video,hp_bioscfg,wmi_bmof,mxm_wmi,nouveau
# Disable nouveau kernel modules

root@pve:~# cat > /etc/modprobe.d/blacklist-nouveau.conf << EOF
blacklist nouveau
options nouveau modeset=0
EOF
root@pve:~# update-initramfs -u -k all

root@pve:~# reboot

root@pve:~# lsmod | grep nouveau
root@pve:~# lspci -k
```

![](2026-12-2813_29_19-proxmoxai.png)
```bash
De NVidia drivers worden als Dynamic loadable Kernel Modules geladen, deze stap moet je herhalen na een kernel update, vergeet ook de initrd niet te rebuilden.
root@pve:~# ./NVIDIA-Linux-x86_64-620.85.02.run --dkms
# Kies NVIDIA proprietary
# Indien je de melding krijgt dat de nouvea kernel module currently is use is by your system, breek dan af (doorgaan kan ook, de installer breekt af)

#Controleer na het compileren van je driver of je kaart herkend wordt
root@pve:~# nvtop
root@pve:~# nvidia-smi
Mon Dec 28 12:05:36 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 620.85.02              KMD Version: 620.85.02     CUDA UMD Version: 13.5     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  Quadro RTX 4000                Off |   00000000:01:00.0 Off |                  N/A |
| 30%   36C    P8              5W /  125W |       1MiB /   8192MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+


# update de initrd, altijd bij iedere kernelupdate
root@pve:~# update-initramfs -u -k all
root@pve:~# reboot
```

Je bent nu klaar met het installeren van de driver op Proxmox, voor gebruik heb je een VM (buiten deze context) of een LXC nodig.</br>

# Aanmaken van een LXC via community scripts

Voor de scripts zie: https://community-scripts.org/ en voor de code  https://github.com/community-scripts/ProxmoxVE</br>

## Ollama

https://community-scripts.org/scripts/ollama</br>

Op je proxmox start je (je hebt natuurlijk gecontroleerd wat deze code doet door hem vooraf te controleren):</br>

![](2026-12-2813_23_30-proxmoxai.png)
```bash
root@pve:~# bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/ollama.sh)"

   ____  ____
  / __ \/ / /___ _____ ___  ____ _
 / / / / / / __ `/ __ `__ \/ __ `/
/ /_/ / / / /_/ / / / / / / /_/ /
\____/_/_/\__,_/_/ /_/ /_/\__,_/

  ⚙️  Using Default Settings on node pve
  💡  PVE Version 9.3.1 (Kernel: 7.0.14-30-pve)
  🆔  Container ID: 100
  🖥️  Operating System: ubuntu (24.04)
  📦  Container Type: Unprivileged
  💾  Disk Size: 40 GB
  🧠  CPU Cores: 4
  🛠️  RAM Size: 4096 MiB
  🎮  GPU Passthrough: Enabled
  🚀  Creating a Ollama LXC using the above default settings

  ✔️  Storage 'local-lvm' (lvmthin) validated - Free: 140.9GB  Used: 0.0B
  ✔️  Template storage 'local' validated - Free: 53.1GB  Used: 16.1GB
  ✔️  Template search completed
  ✔️  Template ubuntu-24.04-standard_24.04-2_amd64.tar.zst [online]
  ✔️  Template download successful.
  ✔️  Container 100 created
  🎮  Detected Intel GPU
  🎮  Detected NVIDIA GPU
  🎮  Found 6 NVIDIA device(s) for passthrough

  💡   Multiple GPU types detected:
  1) INTEL
  2) NVIDIA
  A) Pass through ALL of them
Select GPU type(s) (1-2, comma-separated, A=all) [timeout 60s, default=all]: 2
  ✔️  NVIDIA GPU passthrough configured (1/1 GPU(s), 6 devices) - install drivers in container if needed
  ✔️  Container started
  ✔️  Network reachable (10.200.8.156)
  ✔️  GPU passthrough configured (video:44, render:993)
  ✔️  Container customized
  ✔️  Set up Container OS
  ✔️  Network Connected: 10.200.8.156
  ✔️  IPv4 Internet Connected
  ℹ️  No IPv6 Internet (IPv4 is enough)
  ✔️  Git DNS: github.com:(✔️ ) raw.githubusercontent.com:(✔️ ) api.github.com:(✔️ )
  ✔️  Updated Container OS
  ✔️  Installed Dependencies
  ✔️  Set up Intel® Repositories
  ✔️  Installed Intel® Level Zero
  ✔️  Deployed: ollama-com (0.40.26)
  ✔️  Installed Ollama
  ✔️  Created ollama User and adjusted Groups
⠋ Setup Hardware Acceleration
  ⚠  Multiple GPUs detected:

  1) [Intel Gen9+] Intel Corporation CoffeeLake-S GT2 [UHD Graphics 630]
  2) [NVIDIA] NVIDIA Corporation TU104GL [Quadro RTX 4000] (rev a1)
  A) Configure ALL GPUs

⠇ Setup Hardware Acceleration
  ℹ️  Timeout - configuring all GPUs automatically

  🎮  NVIDIA GPU passthrough detected
  ✔️  Intel Gen 9+ GPU configured
  ℹ️  Host NVIDIA driver version: 620.85.02
  ✔️  Added NVIDIA CUDA repository (ubuntu2404)
  💡   NVIDIA libraries 620.73.04-0ubuntu0.24.04.1 do not match the host driver 620.85.02
  💡   CUDA workloads usually fail on a mismatch. Install the matching driver on the host, or pick a container OS whose repos carry it.
  ✔️  NVIDIA GPU configured (host driver 620.85.02, 4 device nodes)
  ✔️  Configured NVIDIA device permissions
  💡   nvidia-smi test failed - check driver version match
  ✔️  Setup Hardware Acceleration
  ✔️  Created Service
  ✔️  Customized Container
  ✔️  Cleaned
  ✔️  Completed successfully!

  🚀  Ollama setup has been successfully initialized!
  💡  Access it using the following URL:
  🌐  http://10.200.8.156:11434

```

Hierin zie je de melding dat de driver van de container de hostdriver niet bevat/onjuist is</br>

Je kunt deze hostdriver pushen vanaf Proxmox</br>

```bash
root@pve:~# pct push 100 NVIDIA-Linux-x86_64-620.85.02.run /root/NVIDIA-Linux-x86_64-620.85.02.run
# Daarna die je deze te installeren
root@pve:~# pct enter 100
root@ollama:~# ls
# NVIDIA-Linux-x86_64-620.85.02.run
root@ollama:~# ls -l
# total 536964
# -rw-r--r-- 1 root root 549850362 Dec 28 13:27 NVIDIA-Linux-x86_64-620.85.02.run
root@ollama:~# chmod +x NVIDIA-Linux-x86_64-620.85.02.run
# Aangezien je een LXC draait is de kernel van Proxmox leidend, dus hoef je geen kernel-modules te installeren alleen de libraries
root@ollama:~# ./NVIDIA-Linux-x86_64-620.85.02.run --no-kernel-modules

#Controleer de werking
root@ollama:~# nvidia-smi
Mon Dec 28 13:30:47 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 620.85.02              KMD Version: 620.85.02     CUDA UMD Version: 13.5     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  Quadro RTX 4000                Off |   00000000:01:00.0 Off |                  N/A |
| 30%   25C    P8              5W /  125W |       1MiB /   8192MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+

# Ollama zit nog niet in het pad
root@ollama:~# cat >> /root/.bashrc < EOF
export PATH=/usr/local/bin:$PATH
EOF
source .bashrc
root@ollama:~# ollama --version
# ollama version is 0.40.26
```

Het draaien van het eerste model (Ongeveer 6GB aan data), we hebben een RTX 4000 Nvidia Grafische kaart met 8192 MiB geheugen</br>

```bash
root@ollama:~# ollama run ornith-1.5:9b
# dit download het model en zal een verifcatie van de download doe en een CLI tonen
# pulling manifest
# pulling 852922174ee4: 100% # ▕████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████ ▏ 5.6 GB/5.6 GB  114 MB/s      0s
# pulling 2635637dd72b: 100% ▕████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████ ▏ 920 MB/921 MB  119 MB/s      0s
# pulling 3d561cca0c79: 100% ▕█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████▏  153 B
# verifying sha256 digest
# writing manifest
# success
# Error: Post "http://127.0.0.1:11434/api/generate": EOF
Een tweede keer werkte het wel

root@ollama:~# ollama run ornith-1.5:9b
>>> Send a message (/? for help)
>>> what is the distance between the north and south pole measured from their center

The distance between the North and South Poles depends on how you measure it, since the phrasing can be interpreted two ways:

## Surface Distance (along the Earth's surface)

If you measure the shortest path *over* the surface (following a line of longitude/meridian), the distance is roughly:
- **~20,004 km** (about 12,430 miles)

This is essentially half the Earth's meridional circumference, since the poles are separated by 180° of latitude (90°N to 90°S).

## Straight-Line Distance (through the Earth)

If you measure the straight-line distance passing *through* the center of the Earth, this equals the Earth's diameter:
- **~12,742 km** (about 7,918 miles)

## Quick reference for Earth's dimensions
| Measurement | Value |
|---|---|
| Mean radius | ~6,371 km |
| Diameter | ~12,742 km |
| Meridional circumference | ~40,008 km |

**Which one you need depends on your application.** If you're asking about the straight-line distance "from their centers" (implying through the interior), the answer is the diameter of ~12,742 km. If you mean the
travel distance across the surface, it's ~20,000 km.

Let me know the context if you'd like a more precise calculation!
```

```bash
>>> /set verbose
Set 'verbose' mode.
>>> what is the distance between paris and berlin
Thinking...
The user is asking about the distance between Paris and Berlin. This is a straightforward geography question. Let me provide accurate information.

Paris to Berlin distance:
- Straight-line (great circle) distance: approximately 878 km (about 546 miles)
- Driving distance: approximately 1,050-1,070 km (about 650-665 miles)

Let me give accurate figures.

The great circle distance between Paris (approximately 48.85°N, 2.35°E) and Berlin (approximately 52.52°N, 13.40°E) is about 878 km or roughly 546 miles.

Driving distance is around 1,050 km via the Autobahn/European highways (typically via Strasbourg, Frankfurt, etc.).

Let me provide this information.
...done thinking.

The distance between Paris and Berlin:

## Straight-Line (Great Circle) Distance
- **~878 km** (about **546 miles**)

This is the shortest distance measured "as the crow flies" through the air.

## Driving Distance
- **~1,050–1,070 km** (about **650–665 miles**)

The actual road distance is longer because it follows highways and doesn't take a straight path. The typical route goes through cities like Strasbourg, Frankfurt, and Nuremberg.

## Quick Reference
| Mode | Distance |
|---|---|
| Straight-line | ~878 km (~546 miles) |
| Driving | ~1,050 km (~650 miles) |

**Travel time:**
- By car (highway): roughly **10–12 hours**
- By high-speed train (TGV/ICE): about **6.5–7.5 hours**
- By plane: roughly **1.5 hours** (plus airport time)

Let me know if you'd like more specific details!

total duration:       7.839270807s
load duration:        593.128µs
prompt eval count:    380 token(s)
prompt eval cached:   363 token(s)
prompt eval duration: 196.377ms
prompt eval rate:     86.57 tokens/s
eval count:           439 token(s)
eval duration:        7.638436s
eval rate:            57.47 tokens/s
```

```bash
# Achterhalen of het GPU of CPU geheugen gebruikt wordt
root@pve:~# pct enter 100
root@ollama:~# ollama ps
#  NAME             ID              SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL
# ornith-1.5:9b    e5df7dcdd8a2    5.6 GB    100% GPU     4096       llamacpp    3 minutes from now
root@pve:~# nvidia-smi
Mon Dec 28 13:47:47 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 620.85.02              KMD Version: 620.85.02     CUDA UMD Version: 13.5     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  Quadro RTX 4000                Off |   00000000:01:00.0 Off |                  N/A |
| 30%   31C    P8              5W /  125W |    6386MiB /   8192MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A           44336      C   ...llama/lib/ollama/llama-server       6382MiB |
+-----------------------------------------------------------------------------------------+
root@ollama:~#

# Ollama is nu bereikbaar op http://IP:11434
root@ollama:~# cat /etc/systemd/system/ollama.service
[Unit]
Description=Ollama Service
After=network-online.target

[Service]
Type=exec
ExecStart=/usr/local/bin/ollama serve
Environment=HOME=/root
Environment=OLLAMA_INTEL_GPU=true
Environment=OLLAMA_HOST=0.0.0.0
Environment=OLLAMA_NUM_GPU=999
Environment=SYCL_CACHE_PERSISTENT=1
Environment=ZES_ENABLE_SYSMAN=1
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target

# Door een default is de Intal GPU ook aanwezig en is de context klein.
```

Wat grotere context geven</br>
```bash
# Paramater Environment="OLLAMA_CONTEXT_LENGTH=64000"
root@ollama:~# cat /etc/systemd/system/ollama.service
Environment="OLLAMA_CONTEXT_LENGTH=64000"
Environment=OLLAMA_INTEL_GPU=false
root@ollama:~# systemctl daemon-reload
root@ollama:~# systemctl restart ollama
root@ollama:~# ollama ls
NAME             ID              SIZE      MODIFIED
ornith-1.5:9b    e5df7dcdd8a2    6.6 GB    42 minutes ago
root@ollama:~#  ollama run ornith-1.5:9b "how to add two inputs in python3 with check on valid numerical input"

root@pve:~# nvidia-smi
Mon Dec 28 14:21:09 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 620.85.02              KMD Version: 620.85.02     CUDA UMD Version: 13.5     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  Quadro RTX 4000                Off |   00000000:01:00.0 Off |                  N/A |
| 30%   34C    P0             30W /  125W |    6852MiB /   8192MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A           78722      C   ...llama/lib/ollama/llama-server       6848MiB |
+-----------------------------------------------------------------------------------------+

# Context is to big

root@pve:~# top
top - 14:22:21 up  2:15,  4 users,  load average: 5.38, 2.13, 0.90
Tasks: 309 total,   2 running, 307 sleeping,   0 stopped,   0 zombie
%Cpu(s): 68.8 us,  3.1 sy,  0.0 ni, 28.1 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :  31431.4 total,  15188.7 free,   4236.7 used,  12641.6 buff/cache
MiB Swap:   8192.0 total,   7941.3 free,    250.7 used.  27194.7 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  78722 100000    20   0   48.1g   2.0g   1.3g R 381.8   6.6   7:49.88 llama-server


root@ollama:~# journalctl -u ollama
Dec 28 14:20:26 ollama ollama[20768]: srv          init: init: chat template, thinking = 1
Dec 28 14:20:26 ollama ollama[20768]: srv          init: preserve_reasoning kwarg: true
Dec 28 14:20:26 ollama ollama[20768]: srv          init: chat template supports preserving reasoning, it is enabled by default (may use more tokens, disable via --no-reasoning-preserve)
Dec 28 14:20:26 ollama ollama[20768]: srv  server_run_i: model loaded
Dec 28 14:20:26 ollama ollama[20768]: srv  server_on_li: listening on http://localhost:37239
Dec 28 14:20:26 ollama ollama[20768]: srv  update_slots: all slots are idle
Dec 28 14:20:26 ollama ollama[20768]: time=2026-12-28T14:20:26.880+01:00 level=INFO source=llama_server.go:1557 msg="llama-server started in 18.03 seconds"
Dec 28 14:20:26 ollama ollama[20768]: time=2026-12-28T14:20:26.894+01:00 level=INFO source=images.go:431 msg="template selection" model=registry.ollama.ai/library/ornith-1.5:9b selected=gguf_chat_template renderer="">
Dec 28 14:20:26 ollama ollama[20768]: time=2026-12-28T14:20:26.900+01:00 level=INFO source=sched.go:803 msg="loaded runners" count=1
Dec 28 14:20:26 ollama ollama[20768]: time=2026-12-28T14:20:26.904+01:00 level=INFO source=llama_server.go:1490 msg="waiting for llama-server to start responding"
Dec 28 14:20:26 ollama ollama[20768]: time=2026-12-28T14:20:26.908+01:00 level=INFO source=llama_server.go:1557 msg="llama-server started in 18.06 seconds"
Dec 28 14:20:26 ollama ollama[20768]: srv  server_strea: conv_id= (empty=1)
Dec 28 14:20:27 ollama ollama[20768]: slot       select: id  0 | task -1 |  - skipping, slot is empty
Dec 28 14:20:27 ollama ollama[20768]: slot       select: id  0 | task -1 | selected slot by LRU, n_tokens = 0, t_last = -1
Dec 28 14:20:27 ollama ollama[20768]: srv  update_promp: updating prompt cache
Dec 28 14:20:27 ollama ollama[20768]: srv   find_better:  - looking for better prompt, base f_keep = -1.000, f_sim = 0.000
Dec 28 14:20:27 ollama ollama[20768]: srv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 64000 tokens, 8589934592 est)
Dec 28 14:20:27 ollama ollama[20768]: srv  update_promp: prompt cache update took 0.01 ms
Dec 28 14:20:27 ollama ollama[20768]: slot launch_slot_: id  0 | task -1 | sampler chain: logits -> ?penalties -> ?dry -> ?top-n-sigma -> top-k -> ?typical -> top-p -> ?min-p -> ?xtc -> temp-ext -> dist
Dec 28 14:20:27 ollama ollama[20768]: slot launch_slot_: id  0 | task -1 | sampler params:
Dec 28 14:20:27 ollama ollama[20768]:         repeat_last_n = 64, repeat_penalty = 1.000, frequency_penalty = 0.000, presence_penalty = 0.000
Dec 28 14:20:27 ollama ollama[20768]:         dry_multiplier = 0.000, dry_base = 1.750, dry_allowed_length = 2, dry_penalty_last_n = 64
Dec 28 14:20:27 ollama ollama[20768]:         top_k = 40, top_p = 0.900, min_p = 0.000, xtc_probability = 0.000, xtc_threshold = 0.100, typical_p = 1.000, top_n_sigma = -1.000, temp = 0.800
Dec 28 14:20:27 ollama ollama[20768]:         mirostat = 0, mirostat_lr = 0.100, mirostat_ent = 5.000, adaptive_target = -1.000, adaptive_decay = 0.900
Dec 28 14:20:27 ollama ollama[20768]: slot launch_slot_: id  0 | task 0 | processing task, is_child = 0
Dec 28 14:20:27 ollama ollama[20768]: slot   operator(): id  0 | task 0 | new prompt, n_ctx_slot = 64000, n_keep = 4, task.n_tokens = 24
Dec 28 14:20:27 ollama ollama[20768]: slot   operator(): id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
Dec 28 14:20:29 ollama ollama[20768]: slot   operator(): id  0 | task 0 | cached n_tokens = 20, memory_seq_rm [20, end)
Dec 28 14:20:29 ollama ollama[20768]: slot init_sampler: id  0 | task 0 | init sampler, took 0.01 ms, tokens: text = 24, total = 24
Dec 28 14:20:29 ollama ollama[20768]: slot create_check: id  0 | task 0 | created context checkpoint 1 of 32 (pos_min = 19, pos_max = 19, n_tokens = 20, size = 50.251 MiB)
Dec 28 14:22:33 ollama ollama[20768]: slot print_timing: id  0 | task 0 | n_gen =    100, tg =   0.80 t/s, tg_3s =   0.81 t/s
Dec 28 14:22:37 ollama ollama[20768]: slot print_timing: id  0 | task 0 | n_gen =    103, tg =   0.80 t/s, tg_3s =   0.76 t/s
Dec 28 14:22:41 ollama ollama[20768]: slot print_timing: id  0 | task 0 | n_gen =    106, tg =   0.80 t/s, tg_3s =   0.85 t/s
Dec 28 14:22:44 ollama ollama[20768]: slot print_timing: id  0 | task 0 | n_gen =    109, tg =   0.80 t/s, tg_3s =   0.85 t/s
Dec 28 14:22:46 ollama ollama[20768]: [GIN] 2026/12/28 - 14:22:46 | 200 |    2m30s |       127.0.0.1 | POST     "/api/generate"
Dec 28 14:22:47 ollama ollama[20768]: srv          stop: cancel task, id_task = 0
Dec 28 14:22:47 ollama ollama[20768]: slot      release: id  0 | task 0 | stop processing: n_tokens = 134, truncated = 0
Dec 28 14:22:47 ollama ollama[20768]: srv  update_slots: all slots are idle
Dec 28 14:23:22 ollama systemd[1]: Stopping ollama.service - Ollama Service...
Dec 28 14:23:22 ollama ollama[20768]: srv    operator(): operator(): cleaning up before exit...
Dec 28 14:23:22 ollama systemd[1]: ollama.service: Deactivated successfully.
Dec 28 14:23:22 ollama systemd[1]: Stopped ollama.service - Ollama Service.
Dec 28 14:23:22 ollama systemd[1]: ollama.service: Consumed 9min 38.865s CPU time, 3.8G memory peak, 504.5M memory swap peak.
Dec 28 14:23:22 ollama systemd[1]: Starting ollama.service - Ollama Service...
Dec 28 14:23:22 ollama systemd[1]: Started ollama.service - Ollama Service.

# Na aanpassing ietsje beter

Dec 28 14:25:44 ollama ollama[21019]: srv          init: init: chat template, thinking = 1
Dec 28 14:25:44 ollama ollama[21019]: srv          init: preserve_reasoning kwarg: true
Dec 28 14:25:44 ollama ollama[21019]: srv          init: chat template supports preserving reasoning, it is enabled by default (may use more tokens, disable via --no-reasoning-preserve)
Dec 28 14:25:44 ollama ollama[21019]: srv  server_run_i: model loaded
Dec 28 14:25:44 ollama ollama[21019]: srv  server_on_li: listening on http://localhost:34791
Dec 28 14:25:44 ollama ollama[21019]: srv  update_slots: all slots are idle
Dec 28 14:25:44 ollama ollama[21019]: time=2026-12-28T14:25:44.959+01:00 level=INFO source=llama_server.go:1557 msg="llama-server started in 19.00 seconds"
Dec 28 14:25:44 ollama ollama[21019]: time=2026-12-28T14:25:44.974+01:00 level=INFO source=images.go:431 msg="template selection" model=registry.ollama.ai/library/ornith-1.5:9b selected=gguf_chat_template renderer="">
Dec 28 14:25:44 ollama ollama[21019]: time=2026-12-28T14:25:44.978+01:00 level=INFO source=sched.go:803 msg="loaded runners" count=1
Dec 28 14:25:44 ollama ollama[21019]: time=2026-12-28T14:25:44.980+01:00 level=INFO source=llama_server.go:1490 msg="waiting for llama-server to start responding"
Dec 28 14:25:44 ollama ollama[21019]: time=2026-12-28T14:25:44.983+01:00 level=INFO source=llama_server.go:1557 msg="llama-server started in 19.03 seconds"
Dec 28 14:25:45 ollama ollama[21019]: srv  server_strea: conv_id= (empty=1)
Dec 28 14:25:45 ollama ollama[21019]: slot       select: id  0 | task -1 |  - skipping, slot is empty
Dec 28 14:25:45 ollama ollama[21019]: slot       select: id  0 | task -1 | selected slot by LRU, n_tokens = 0, t_last = -1
Dec 28 14:25:45 ollama ollama[21019]: srv  update_promp: updating prompt cache
Dec 28 14:25:45 ollama ollama[21019]: srv   find_better:  - looking for better prompt, base f_keep = -1.000, f_sim = 0.000
Dec 28 14:25:45 ollama ollama[21019]: srv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 64000 tokens, 8589934592 est)
Dec 28 14:25:45 ollama ollama[21019]: srv  update_promp: prompt cache update took 0.01 ms
Dec 28 14:25:45 ollama ollama[21019]: slot launch_slot_: id  0 | task -1 | sampler chain: logits -> ?penalties -> ?dry -> ?top-n-sigma -> top-k -> ?typical -> top-p -> ?min-p -> ?xtc -> temp-ext -> dist
Dec 28 14:25:45 ollama ollama[21019]: slot launch_slot_: id  0 | task -1 | sampler params:
Dec 28 14:25:45 ollama ollama[21019]:         repeat_last_n = 64, repeat_penalty = 1.000, frequency_penalty = 0.000, presence_penalty = 0.000
Dec 28 14:25:45 ollama ollama[21019]:         dry_multiplier = 0.000, dry_base = 1.750, dry_allowed_length = 2, dry_penalty_last_n = 64
Dec 28 14:25:45 ollama ollama[21019]:         top_k = 40, top_p = 0.900, min_p = 0.000, xtc_probability = 0.000, xtc_threshold = 0.100, typical_p = 1.000, top_n_sigma = -1.000, temp = 0.800
Dec 28 14:25:45 ollama ollama[21019]:         mirostat = 0, mirostat_lr = 0.100, mirostat_ent = 5.000, adaptive_target = -1.000, adaptive_decay = 0.900
Dec 28 14:25:45 ollama ollama[21019]: slot launch_slot_: id  0 | task 0 | processing task, is_child = 0
Dec 28 14:25:45 ollama ollama[21019]: slot   operator(): id  0 | task 0 | new prompt, n_ctx_slot = 64000, n_keep = 4, task.n_tokens = 24
Dec 28 14:25:45 ollama ollama[21019]: slot   operator(): id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
Dec 28 14:25:45 ollama ollama[21019]: sched_graph_realloc: graph reallocation: nodes = 2378 (changed = 0), splits = 4, n_same = 1, n_diff = 0
Dec 28 14:25:45 ollama ollama[21019]: slot   operator(): id  0 | task 0 | cached n_tokens = 20, memory_seq_rm [20, end)
Dec 28 14:25:45 ollama ollama[21019]: slot init_sampler: id  0 | task 0 | init sampler, took 0.01 ms, tokens: text = 24, total = 24
Dec 28 14:25:45 ollama ollama[21019]: slot create_check: id  0 | task 0 | created context checkpoint 1 of 32 (pos_min = 19, pos_max = 19, n_tokens = 20, size = 50.251 MiB)
Dec 28 14:25:45 ollama ollama[21019]: sched_graph_realloc: graph reallocation: nodes = 2378 (changed = 0), splits = 4, n_same = 2, n_diff = 0
Dec 28 14:26:11 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    100, tg =   3.84 t/s, tg_3s =   3.88 t/s
Dec 28 14:26:14 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    111, tg =   3.82 t/s, tg_3s =   3.63 t/s
Dec 28 14:26:17 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    121, tg =   3.77 t/s, tg_3s =   3.33 t/s
Dec 28 14:26:20 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    133, tg =   3.78 t/s, tg_3s =   3.87 t/s
Dec 28 14:26:23 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    144, tg =   3.77 t/s, tg_3s =   3.59 t/s
Dec 28 14:26:26 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    161, tg =   3.90 t/s, tg_3s =   5.49 t/s
Dec 28 14:26:30 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    178, tg =   4.01 t/s, tg_3s =   5.48 t/s
Dec 28 14:26:33 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    191, tg =   4.02 t/s, tg_3s =   4.15 t/s
Dec 28 14:26:36 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    204, tg =   4.03 t/s, tg_3s =   4.15 t/s
Dec 28 14:26:39 ollama ollama[21019]: slot print_timing: id  0 | task 0 | n_gen =    216, tg =   4.01 t/s, tg_3s =   3.69 t/s
Dec 28 14:26:42 ollama ollama[21019]: [GIN] 2026/12/28 - 14:26:42 | 200 |    1m10s |       127.0.0.1 | POST     "/api/generate"
Dec 28 14:26:42 ollama ollama[21019]: srv          stop: cancel task, id_task = 0
Dec 28 14:26:42 ollama ollama[21019]: slot      release: id  0 | task 0 | stop processing: n_tokens = 251, truncated = 0
Dec 28 14:26:42 ollama ollama[21019]: srv  update_slots: all slots are idle
```

```bash
# context halveren
root@ollama:~# cat /etc/systemd/system/ollama.service
[Unit]
Description=Ollama Service
After=network-online.target

[Service]
Type=exec
ExecStart=/usr/local/bin/ollama serve
Environment=HOME=/root
Environment="OLLAMA_CONTEXT_LENGTH=32000"
Environment=OLLAMA_INTEL_GPU=false
Environment=OLLAMA_HOST=0.0.0.0
Environment=OLLAMA_NUM_GPU=999
Environment=SYCL_CACHE_PERSISTENT=1
Environment=ZES_ENABLE_SYSMAN=1
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q4_0"

Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target

Dec 28 14:28:39 ollama ollama[21255]: srv          init: init: chat template, thinking = 1
Dec 28 14:28:39 ollama ollama[21255]: srv          init: preserve_reasoning kwarg: true
Dec 28 14:28:39 ollama ollama[21255]: srv          init: chat template supports preserving reasoning, it is enabled by default (may use more tokens, disable via --no-reasoning-preserve)
Dec 28 14:28:39 ollama ollama[21255]: srv  server_run_i: model loaded
Dec 28 14:28:39 ollama ollama[21255]: srv  server_on_li: listening on http://localhost:45519
Dec 28 14:28:39 ollama ollama[21255]: srv  update_slots: all slots are idle
Dec 28 14:28:40 ollama ollama[21255]: time=2026-12-28T14:28:40.042+01:00 level=INFO source=llama_server.go:1557 msg="llama-server started in 17.00 seconds"
Dec 28 14:28:40 ollama ollama[21255]: time=2026-12-28T14:28:40.061+01:00 level=INFO source=images.go:431 msg="template selection" model=registry.ollama.ai/library/ornith-1.5:9b selected=gguf_chat_template renderer="">
Dec 28 14:28:40 ollama ollama[21255]: time=2026-12-28T14:28:40.067+01:00 level=INFO source=sched.go:803 msg="loaded runners" count=1
Dec 28 14:28:40 ollama ollama[21255]: time=2026-12-28T14:28:40.070+01:00 level=INFO source=llama_server.go:1490 msg="waiting for llama-server to start responding"
Dec 28 14:28:40 ollama ollama[21255]: time=2026-12-28T14:28:40.073+01:00 level=INFO source=llama_server.go:1557 msg="llama-server started in 17.04 seconds"
Dec 28 14:28:40 ollama ollama[21255]: srv  server_strea: conv_id= (empty=1)
Dec 28 14:28:40 ollama ollama[21255]: slot       select: id  0 | task -1 |  - skipping, slot is empty
Dec 28 14:28:40 ollama ollama[21255]: slot       select: id  0 | task -1 | selected slot by LRU, n_tokens = 0, t_last = -1
Dec 28 14:28:40 ollama ollama[21255]: srv  update_promp: updating prompt cache
Dec 28 14:28:40 ollama ollama[21255]: srv   find_better:  - looking for better prompt, base f_keep = -1.000, f_sim = 0.000
Dec 28 14:28:40 ollama ollama[21255]: srv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 32000 tokens, 8589934592 est)
Dec 28 14:28:40 ollama ollama[21255]: srv  update_promp: prompt cache update took 0.02 ms
Dec 28 14:28:40 ollama ollama[21255]: slot launch_slot_: id  0 | task -1 | sampler chain: logits -> ?penalties -> ?dry -> ?top-n-sigma -> top-k -> ?typical -> top-p -> ?min-p -> ?xtc -> temp-ext -> dist
Dec 28 14:28:40 ollama ollama[21255]: slot launch_slot_: id  0 | task -1 | sampler params:
Dec 28 14:28:40 ollama ollama[21255]:         repeat_last_n = 64, repeat_penalty = 1.000, frequency_penalty = 0.000, presence_penalty = 0.000
Dec 28 14:28:40 ollama ollama[21255]:         dry_multiplier = 0.000, dry_base = 1.750, dry_allowed_length = 2, dry_penalty_last_n = 64
Dec 28 14:28:40 ollama ollama[21255]:         top_k = 40, top_p = 0.900, min_p = 0.000, xtc_probability = 0.000, xtc_threshold = 0.100, typical_p = 1.000, top_n_sigma = -1.000, temp = 0.800
Dec 28 14:28:40 ollama ollama[21255]:         mirostat = 0, mirostat_lr = 0.100, mirostat_ent = 5.000, adaptive_target = -1.000, adaptive_decay = 0.900
Dec 28 14:28:40 ollama ollama[21255]: slot launch_slot_: id  0 | task 0 | processing task, is_child = 0
Dec 28 14:28:40 ollama ollama[21255]: slot   operator(): id  0 | task 0 | new prompt, n_ctx_slot = 32000, n_keep = 4, task.n_tokens = 24
Dec 28 14:28:40 ollama ollama[21255]: slot   operator(): id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
Dec 28 14:28:40 ollama ollama[21255]: slot   operator(): id  0 | task 0 | cached n_tokens = 20, memory_seq_rm [20, end)
Dec 28 14:28:40 ollama ollama[21255]: slot init_sampler: id  0 | task 0 | init sampler, took 0.01 ms, tokens: text = 24, total = 24
Dec 28 14:28:40 ollama ollama[21255]: slot create_check: id  0 | task 0 | created context checkpoint 1 of 32 (pos_min = 19, pos_max = 19, n_tokens = 20, size = 50.251 MiB)
Dec 28 14:28:43 ollama ollama[21255]: slot print_timing: id  0 | task 0 | n_gen =    168, tg =  55.66 t/s, tg_3s =  55.99 t/s
Dec 28 14:28:51 ollama ollama[21255]: slot print_timing: id  0 | task 0 | n_gen =    234, tg =  21.32 t/s, tg_3s =   8.32 t/s
Dec 28 14:28:54 ollama ollama[21255]: slot print_timing: id  0 | task 0 | n_gen =    401, tg =  28.70 t/s, tg_3s =  55.58 t/s
Dec 28 14:28:57 ollama ollama[21255]: slot print_timing: id  0 | task 0 | n_gen =    571, tg =  33.63 t/s, tg_3s =  56.42 t/s
Dec 28 14:29:00 ollama ollama[21255]: slot print_timing: id  0 | task 0 | n_gen =    741, tg =  37.07 t/s, tg_3s =  56.39 t/s
Dec 28 14:29:02 ollama ollama[21255]: slot print_timing: id  0 | task 0 | prompt eval time =     329.98 ms /    24 tokens (   13.75 ms per token,    72.73 tokens per second)
Dec 28 14:29:02 ollama ollama[21255]: slot print_timing: id  0 | task 0 |        eval time =   21977.10 ms /   854 tokens (   25.76 ms per token,    38.81 tokens per second)
Dec 28 14:29:02 ollama ollama[21255]: slot print_timing: id  0 | task 0 |       total time =   22307.08 ms /   878 tokens
Dec 28 14:29:02 ollama ollama[21255]: slot print_timing: id  0 | task 0 |    graphs reused =        850
Dec 28 14:29:02 ollama ollama[21255]: slot print_timing: id  0 | task 0 |   graph reallocs =          0    /     0        (same size) / (changed size)
Dec 28 14:29:02 ollama ollama[21255]: slot      release: id  0 | task 0 | stop processing: n_tokens = 877, truncated = 0
Dec 28 14:29:02 ollama ollama[21255]: srv  update_slots: all slots are idle
Dec 28 14:29:02 ollama ollama[21255]: [GIN] 2026/12/28 - 14:29:02 | 200 |   40.91s |       127.0.0.1 | POST     "/api/generate"


root@pve:~# nvidia-smi
Mon Dec 28 14:29:24 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 620.85.02              KMD Version: 620.85.02     CUDA UMD Version: 13.5     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  Quadro RTX 4000                Off |   00000000:01:00.0 Off |                  N/A |
| 30%   46C    P8              5W /  125W |    6644MiB /   8192MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A           81599      C   ...llama/lib/ollama/llama-server       6640MiB |
+-----------------------------------------------------------------------------------------+
```

```bash
root@pve:~# nvtop
```
![](2026-12-2821_17_42-proxmoxai.png)


# Tuning van AI

[voorbeeld van GPT-OSS tuning](https://unsloth.ai/blog/gpt-oss)</br>
[Het installeren van Claude](https://unsloth.ai/docs/basics/claude-code)</br>
[Multi Token Prediction Guide](https://unsloth.ai/docs/models/mtp#llama.cpp-mtp-guide)</br>
[LLAMA3 en ollama finetunen](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/tutorial-how-to-finetune-llama-3-and-use-in-ollama)</br>
[Generieke optimization](https://carteakey.dev/blog/local-inference/local-llm-optimization/)</br>

[Wat kun je verwachten van je grafische kaart](https://github.com/ggml-org/llama.cpp/discussions/15013)</br>

[Wat houdt Quantifization in](https://localllm.in/blog/quantization-explained)</br>

[Welke modellen passen op welke hardware](https://canirun.ai/devices)</br>


## Installatie OpenWebUI

Op Proxmox</br>

```bash
root@pve:~# bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/openwebui.sh)"

   ____                      _       __     __    __  ______
  / __ \____  ___  ____     | |     / /__  / /_  / / / /  _/
 / / / / __ \/ _ \/ __ \    | | /| / / _ \/ __ \/ / / // /
/ /_/ / /_/ /  __/ / / /    | |/ |/ /  __/ /_/ / /_/ // /
\____/ .___/\___/_/ /_/     |__/|__/\___/_.___/\____/___/
    /_/
  ⚙️  Using Default Settings on node pve
  💡  PVE Version 9.3.1 (Kernel: 7.0.14-30-pve)
  🆔  Container ID: 101
  🖥️  Operating System: debian (13)
  📦  Container Type: Unprivileged
  💾  Disk Size: 50 GB
  🧠  CPU Cores: 4
  🛠️  RAM Size: 8192 MiB
  🎮  GPU Passthrough: Enabled
  🚀  Creating a Open WebUI LXC using the above default settings

  ✔️  Storage 'local-lvm' (lvmthin) validated - Free: 125.5GB  Used: 15.4GB
  ✔️  Template storage 'local' validated - Free: 53.0GB  Used: 16.3GB
  ✔️  Template search completed
  ✔️  Template debian-13-standard_13.6-1_amd64.tar.zst [online]
  ✔️  Template download successful.
  ✔️  Container 101 created
  🎮  Detected Intel GPU
  🎮  Detected NVIDIA GPU
  🎮  Found 6 NVIDIA device(s) for passthrough

  💡   Multiple GPU types detected:
  1) INTEL
  2) NVIDIA
  A) Pass through ALL of them
Select GPU type(s) (1-2, comma-separated, A=all) [timeout 60s, default=all]: 2
  ✔️  NVIDIA GPU passthrough configured (1/1 GPU(s), 6 devices) - install drivers in container if needed
  ✔️  Container started
  ✔️  Network reachable (10.200.8.185)
  ✔️  GPU passthrough configured (video:44, render:992)
  ✔️  Container customized
  ✔️  Set up Container OS
  ✔️  Network Connected: 10.200.8.185
  ✔️  IPv4 Internet Connected
  ℹ️  No IPv6 Internet (IPv4 is enough)
  ✔️  Git DNS: github.com:(✔️ ) raw.githubusercontent.com:(✔️ ) api.github.com:(✔️ )
  ✔️  Updated Container OS
  ✔️  Installed Dependencies
⠇ Setup Hardware Acceleration
  ⚠  Multiple GPUs detected:

  1) [Intel Gen9+] Intel Corporation CoffeeLake-S GT2 [UHD Graphics 630]
  2) [NVIDIA] NVIDIA Corporation TU104GL [Quadro RTX 4000] (rev a1)
  A) Configure ALL GPUs

⠏ Setup Hardware Acceleration
  ℹ️  Timeout - configuring all GPUs automatically

  🎮  NVIDIA GPU passthrough detected
  ℹ️  Fetching Intel compute-runtime from GitHub
  ✔️  Deployed: libigdgmm12 (26.44.40734.8)
  ✔️  Deployed: intel-igc-core (2.43.9)
  ✔️  Deployed: intel-igc-opencl (2.43.9)
  ✔️  Deployed: intel-opencl-icd (26.44.40734.8)
  ✔️  Intel Gen 9+ GPU configured
  ℹ️  Host NVIDIA driver version: 620.85.02
  ✔️  Added NVIDIA CUDA repository keyring
  💡   NVIDIA userspace 620.70.10-1 differs from the host driver 620.85.02
  💡   Same driver series, different release. CUDA workloads may still fail on this.
  ✔️  NVIDIA GPU configured (host driver 620.85.02, 4 device nodes)
  💡   nvidia-smi is not available: the CUDA repository ships it as an empty transitional package
  💡   CUDA workloads are unaffected. For the tool itself, use the matching .run installer with --no-kernel-module.
  ✔️  Configured NVIDIA device permissions
  ✔️  Setup Hardware Acceleration
  ✔️  Python 3.12 installed
  ✔️  Setup uv 0.14.0
      Would you like to install OpenTelemetry instrumentation packages (requires manual .env configuration)? <y/N> n
  ✔️  Installed Open WebUI
      Would you like to add Ollama? <y/N> n
  ✔️  Created Service
  ✔️  Customized Container
  ✔️  Cleaned
  ✔️  Completed successfully!

  🚀  Open WebUI setup has been successfully initialized!
  💡  Access it using the following URL:
  🌐  http://10.200.8.185:8080
```

# Installeren van llama.cpp op de ollama container

llama.cpp wordt gebruikt binnen Ollama, maar die fork is vaak verouderd en soms vindt je niet de juiste AI modellen of tweaks voor je setup, dan komt llama.cpp beter uit.</br>

We hergebruiken voor dit voorbeeld de ollama LXC container.</br>

[BUILD DOCS](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#cuda) Voor de specifieke CUDA NVidia zaken.</br>

```bash
root@pve:~# pct enter 100
root@ollama:~# apt install g++ freeglut3-dev build-essential libx11-dev libxmu-dev libxi-dev libglu1-mesa-dev libfreeimage-dev libglfw3-dev wget htop btop nvtop glances git pciutils build-essential cmake curl libcurl4-openssl-dev libssl-dev -y

root@ollama:~# wget https://developer.download.nvidia.com/compute/cuda/repos/debian13/x86_64/cuda-keyring_1.1-1_all.deb
root@ollama:~# dpkg -i cuda-keyring_1.1-1_all.deb
root@ollama:~# apt update && apt -y install cuda-toolkit-12-8
root@ollama:~# cat >> .bashrc < EOF
export PATH=/usr/local/cuda-13.2/bin${PATH:+:${PATH}}
EOF

# Check of de nvidia compiler geinstalleerd staat
root@ollama:~# source .bashrc
root@ollama:~# nvcc --version

De drivers zijn geinstalleerd in een vorige stap
```

[GPU Backends](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#notes-about-gpu-accelerated-backends)</br>

[losse download llama](https://github.com/ggml-org/llama.cpp/releases/download/b13753/llama-b13753-bin-ubuntu-cuda-13.5-x64.tar.gz)</br>
[losse download llama cudart](https://github.com/ggml-org/llama.cpp/releases/download/b13753/cudart-llama-b13753-bin-ubuntu-cuda-13.5-x64.tar.gz)</br>

Tuning CLI/Environment/models.ini [parameters: ](https://github.com/ggml-org/llama.cpp/blob/master/tools/cli/README.md)

```bash

git clone https://github.com/ggml-org/llama.cpp -b v1.0.0

root@ollama:~# cmake llama.cpp -B llama.cpp/build -DGGML_CUDA=ON -DLLAMA_CURL=ON -DLLAMA_OPENSSL=ON
-- llama.cpp version: 1.0.0-dev
CMAKE_BUILD_TYPE=Release
CMake Warning at CMakeLists.txt:183 (message):
  LLAMA_CURL is deprecated and will be ignored
Call Stack (most recent call first):
  CMakeLists.txt:197 (llama_option_depr)


-- Warning: ccache not found - consider installing it for faster compilation or disable this warning with GGML_CCACHE=OFF
-- CMAKE_SYSTEM_PROCESSOR: x86_64
-- GGML_SYSTEM_ARCH: x86
-- Including CPU backend
-- x86 detected
-- Adding CPU backend variant ggml-cpu: -march=native
-- CUDA Toolkit found
-- Using CMAKE_CUDA_ARCHITECTURES=75-real CMAKE_CUDA_ARCHITECTURES_NATIVE=75-real
-- FlashAttention K-V type combinations: f16-f16;q4_0-q4_0;q8_0-q8_0;bf16-bf16;f8_e4m3-f8_e4m3
-- Could NOT find NCCL (missing: NCCL_LIBRARY NCCL_INCLUDE_DIR)
-- Warning: NCCL not found, performance for multiple CUDA GPUs will be suboptimal
-- CUDA host compiler is GNU 13.3.0
-- Including CUDA backend
-- ggml version: 1.0.0
-- ggml commit:  b1b770d90
-- Found OpenSSL: /usr/lib/x86_64-linux-gnu/libcrypto.so (found version "3.0.13")
-- Performing Test OPENSSL_VERSION_SUPPORTED
-- Performing Test OPENSSL_VERSION_SUPPORTED - Success
-- OpenSSL found: 3.0.13
-- Generating embedded license file for target: llama-app
-- Configuring done (0.5s)
-- Generating done (0.2s)
-- Build files have been written to: /root/llama.cpp/build
root@ollama:~# cmake --build llama.cpp/build --config Release -j 2
[  2%] Built target llama-llava-cli
[  3%] Built target ggml-base
[  3%] Provisioning UI assets
[  4%] Built target vendor-hash
[  4%] Built target llama-qwen2vl-cli
[  4%] Built target llama-common-base
-- UI: HF stamp matches 'ggml-org/llama-ui|b12359', skipping HF fetch
[  4%] Built target llama-gemma3-cli
[  5%] Built target llama-minicpmv-cli


[100%] Built target llama-app
```

## Draaien van eerst model op llama.cpp

Download en run een klein model Ornit 1.5 9B past in 6GB geheugen.</br>
Een ander model zou QWEN llama cli -hf Qwen/Qwen3-4B-GGUF:Q4_K_M kunnen zijn 2.5GB past zelfs in een 4GB GPU</br>
```bash
root@ollama:~# llama cli -hf ornith-ai/Ornith-1.5-9B-GGUF:Q4_K_M
Downloading mmproj-Ornith-1.5-9B-BF16.gguf ───────────────────────── 100%
Downloading Ornith-1.5-9B-Q4_K_M.gguf ────────────────────────────── 100%


Loading model...

▄▄ ▄▄
██ ██
██ ██  ▀▀█▄ ███▄███▄  ▀▀█▄    ▄████ ████▄ ████▄
██ ██ ▄█▀██ ██ ██ ██ ▄█▀██    ██    ██ ██ ██ ██
██ ██ ▀█▄██ ██ ██ ██ ▀█▄██ ██ ▀████ ████▀ ████▀
                                    ██    ██
                                    ▀▀    ▀▀

build      : b12359-b1b770d90
model      : ornith-ai/Ornith-1.5-9B-GGUF:Q4_K_M
ftype      : Q4_K - Medium
modalities : text, vision, video

available commands:
  /exit or Ctrl+C     stop or exit
  /regen              regenerate the last response
  /clear              clear the chat history
  /read <file>        add a text file
  /glob <pattern>     add text files using globbing pattern
  /image <file>       add an image file
  /video <file>       add a video file



> what is the distance between berlin and paris

[Start thinking]

The user is asking for the distance between Berlin and Paris. This is a factual question that I can answer.

Let me think about the distance between Berlin and Paris.

Berlin is the capital of Germany, located in northeastern Germany.
Paris is the capital of France, located in the north-central part of France.

The distance between these two cities:
- The straight-line (great circle) distance is approximately 878 kilometers (about 546 miles)
- The driving distance is longer, around 1,040-1,100 kilometers depending on the route

Let me be more precise:
- Straight-line distance: approximately 878 km (546 miles)
- Driving distance: approximately 1,040 km (646 miles) via the A2 and other major highways

This is a straightforward factual question. I should provide a clear answer.
[End thinking]

The distance between Berlin and Paris is approximately **878 kilometers (546 miles)** as the crow flies (straight-line distance).

By road, the driving distance is longer, around **1,040 kilometers (646 miles)**, typically taking about 10–11 hours of driving via routes like the A2 and A4 highways.

If you're planning travel, you have several options:
- **Flight**: About 1.5 hours of flying time
- **High-speed train (ICE)**: Roughly 6.5–7 hours direct
- **Car**: 10–11 hours depending on traffic and route

[ Prompt: 104.7 t/s | Generation: 54.5 t/s ]
? /exit
```

Wat doet dit model in CPU/GPU geheugen
```bash
root@pve:~# nvidia-smi
Mon Dec 28 15:42:24 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 620.85.02              KMD Version: 620.85.02     CUDA UMD Version: 13.5     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  Quadro RTX 4000                Off |   00000000:01:00.0 Off |                  N/A |
| 30%   32C    P8              5W /  125W |    6798MiB /   8192MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A          132133      C   llama                                  6794MiB |
+-----------------------------------------------------------------------------------------+

```

llama.cpp service maken, de installer komt zonder, pas het juiste pad toe, hierbij hergebruik ik de Ollama poort, normaliter iets van 8080 oid

```bash
root@ollama:~# cat > /etc/systemd/system/llamacpp.service < EOF
[Unit]
Description=llamacpp Service
After=network-online.target

[Service]
ExecStart=/root/llama.cpp/build/bin/llama-server --host 0.0.0.0 --port 11434 --models-preset /root/models.ini
User=root
Group=root
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal
Environment="PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/root/atomic-llama-cpp-turboquant//build/bin/"

[Install]
WantedBy=default.target
EOF

root@ollama:~# systemctl daemon-reload
root@ollama:~# systemctl start llamacpp
root@ollama:~# journalctl -u llamacpp
```

# Tunen van llama.cpp d.m.v. models.ini

Voor het tunen en tweaken van llama.cpp kun je de specifieke parameters opstarten bij iedere oproep</br> of je kunt gebruik maken van de dynamische API laadmogelijkheden van de OpetAI compatibiliteit.</br>
Hierbij een voorbeeld met een default kleine setup en specifiek een getunede ornith9b</br> en qwen voor mijn NVidia Quadro RTX 4000.</br>
Vanwege de kleine kaart zal er maximaal 1 model geladen zijn in server modus,</br> deze wordt na 10 seconden voor onbekende modellen verwijderd.</br>
Voor getunede modellen na 180 seconden uit het geheugen gehaald.</br>
```ini
model = geeft de locatie van de GGUF van het model aan
flash-attn = on
ctx-size = 2048 De context, hoeveel woorden kunnen er in 1 run worden geleverd, voor groter kijk naar Rope Scaling met Yarn
jinja = true
batch-size = 512 Het aantal woorden waar het model rekening mee houdt in zijn antwoorden
ubatch-size = 512
cache-type-k = q4_0 Key Cache woord lengte
cache-type-v = q4_0 Value Cache woord lengte
#n-gpu-layers = 99 Aantal lagen in het model
# Het vaste cache geheugen van het model wordt berekend door het aantal lagen * de Key cache woordlengte * de Value cache woordlengte
threads = 4
Voor volgende paramaters bekijk het AI model blad op bijvoorbeeld huggingface.co voorbeeld: https://huggingface.co/Qwen/Qwen3-4B-GGUF
# temp = 0.6 
# top-k = 20
# top-p = 0.95
# repeat-penalty = 1.0
# verbose = false
# chat-template-kwargs = {"enable_thinking":true}
```

```bash
root@ollama:~# cat > /root/models.ini < EOF
# llama.cpp Configuration File
# /root/llama.cpp/build/bin/llama-server --host 10.200.8.83 --port 11434 --models-preset /root/models.ini
# curl http://10.200.8.83:11434/models |jq |less
# /root/llama.cpp/build/bin/llama-cli -cl
# watch nvidia-smi --query-gpu=memory.used,memory.free --format=csv

version = 1

[*]
models-max = 1
# models-autoload = 1
sleep-idle-seconds = 10
flash-attn = on
#n-gpu-layers = 99
ctx-size = 2048
jinja = true
#t = -1
batch-size = 512
ubatch-size = 512
#cache-type-k = q8_0
#cache-type-v = q8_0
cache-type-k = q4_0
cache-type-v = q4_0
threads = 4
# temp = 0.6
# top-k = 20
# top-p = 0.95
# repeat-penalty = 1.0
# verbose = false
# chat-template-kwargs = {"enable_thinking":true}

[ornith9b]
model = /root/.cache/huggingface/hub/models--ornith-ai--Ornith-1.5-9B-GGUF/snapshots/abdd624b12ebf020b767fff532ff44fe552b28c3/Ornith-1.5-9B-Q4_K_M.gguf
# models-autoload = 1
sleep-idle-seconds = 180
flash-attn = on
#n-gpu-layers = 99
#ctx-size = 262144
# ctx-size = 32000
ctx-size = 64000
jinja = true
#t = -1
batch-size = 2048
ubatch-size = 2048
cache-type-k = q4_0
cache-type-v = q4_0
threads = 4
temp = 0.6
top-k = 20
top-p = 0.95
repeat-penalty = 1.0
verbose = false

[qwen]
model = /root/.cache/huggingface/hub/models--Qwen--Qwen3-4B-GGUF/snapshots/bc640142c66e1fdd12af0bd68f40445458f3869b/Qwen3-4B-Q8_0.gguf
# models-autoload = 1
sleep-idle-seconds = 180
flash-attn = on
#n-gpu-layers = 99
#ctx-size = 262144
ctx-size = 32000
#ctx-size = 64000
jinja = true
#t = -1
batch-size = 1024
ubatch-size = 1024
cache-type-k = q4_0
cache-type-v = q4_0
threads = 4
temp = 0.6
top-k = 20
top-p = 0.95
min-p = 0
repeat-penalty = 1.0
presence-penalty = 1.5
verbose = false

EOF

```

# Debug van Tuning llama.cpp

```bash
root@ollama:~# journalctl -u llamacpp -f
Dec 28 15:58:33 ollama llama-server[14111]: [45989] 0.03.194.331 W load_hparams: more info: https://github.com/ggml-org/llama.cpp/issues/16842
Dec 28 15:58:33 ollama llama-server[14111]: [45989]
Dec 28 15:58:33 ollama llama-server[14111]: [45989] 0.03.671.371 I srv    load_model: loaded multimodal model, '/root/.cache/huggingface/hub/models--ornith-ai--Ornith-1.5-9B-GGUF/snapshots/abdd624b12ebf020b767fff532ff44fe552b28c3/mmproj-Ornith-1.5-9B-BF16.gguf'
Dec 28 15:58:33 ollama llama-server[14111]: [45989] 0.03.691.838 I srv    load_model: initializing, n_slots = 4, n_ctx_slot = 2048, kv_unified = 'true'
Dec 28 15:58:33 ollama llama-server[14111]: [45989] 0.03.696.192 W srv          init: chat template supports preserving reasoning, it is enabled by default (may use more tokens, disable via --no-reasoning-preserve)
Dec 28 15:58:33 ollama llama-server[14111]: [45989] 0.03.696.228 I srv  server_run_i: model loaded
Dec 28 15:58:33 ollama llama-server[14111]: [45989] 0.03.696.232 I srv  server_on_li: listening on http://127.0.0.1:45989
Dec 28 15:58:33 ollama llama-server[14111]: [45989] 0.03.696.437 I srv    operator(): child server monitoring thread started, waiting for EOF on stdin...
Dec 28 15:58:33 ollama llama-server[14111]: [45989] 0.03.724.435 I slot get_availabl: id  0 | task -1 | selected slot by LRU, n_tokens = 0, t_last = -1
Dec 28 15:58:33 ollama llama-server[14111]: [45989] 0.03.724.686 I slot launch_slot_: id  0 | task 0 | processing task, is_child = 0
Dec 28 15:58:37 ollama llama-server[14111]: [45989] 0.07.196.572 I slot print_timing: id  0 | task 0 | n_gen =    164, tg =  54.07 t/s, tg_3s =  54.40 t/s
Dec 28 15:58:40 ollama llama-server[14111]: [45989] 0.10.213.397 I slot print_timing: id  0 | task 0 | n_gen =    327, tg =  54.05 t/s, tg_3s =  54.03 t/s
Dec 28 15:58:43 ollama llama-server[14111]: [45989] 0.13.226.828 I slot print_timing: id  0 | task 0 | n_gen =    489, tg =  53.95 t/s, tg_3s =  53.76 t/s
Dec 28 15:58:43 ollama llama-server[14111]: [45989] 0.13.841.119 I slot print_timing: id  0 | task 0 | prompt eval time =     457.10 ms /   468 tokens (    0.98 ms per token,  1023.85 tokens per second)
Dec 28 15:58:43 ollama llama-server[14111]: [45989] 0.13.841.122 I slot print_timing: id  0 | task 0 |        eval time =    9659.29 ms /   522 tokens (   18.54 ms per token,    53.94 tokens per second)
Dec 28 15:58:43 ollama llama-server[14111]: [45989] 0.13.841.123 I slot print_timing: id  0 | task 0 |       total time =   10116.39 ms /   990 tokens
Dec 28 15:58:43 ollama llama-server[14111]: [45989] 0.13.841.126 I slot print_timing: id  0 | task 0 |    graphs reused =        519
Dec 28 15:58:43 ollama llama-server[14111]: [45989] 0.13.841.126 I slot print_timing: id  0 | task 0 |   graph reallocs =          0    /     0        (same size) / (changed size)
Dec 28 15:58:43 ollama llama-server[14111]: [45989] 0.13.841.184 I slot      release: id  0 | task 0 | stop processing: n_tokens = 989, truncated = 0
Dec 28 15:58:53 ollama llama-server[14111]: [45989] 0.23.844.731 I que    start_loop: entering sleeping state
Dec 28 15:58:53 ollama llama-server[14111]: [45989] 0.23.844.913 I srv  handle_sleep: server is entering sleeping state
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.351.049 I que    start_loop: exiting sleeping state
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.351.052 I srv  handle_sleep: server is exiting sleeping state
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.351.456 I srv    load_model: loading model 'ornith-ai/Ornith-1.5-9B-GGUF:Q4_K_M'
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.356 W model has unused tensor blk.32.attn_norm.weight (size = 16384 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.363 W model has unused tensor blk.32.post_attention_norm.weight (size = 16384 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.371 W model has unused tensor blk.32.attn_q.weight (size = 18874368 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.375 W model has unused tensor blk.32.attn_k.weight (size = 2359296 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.378 W model has unused tensor blk.32.attn_v.weight (size = 3440640 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.389 W model has unused tensor blk.32.attn_output.weight (size = 9437184 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.392 W model has unused tensor blk.32.attn_q_norm.weight (size = 1024 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.395 W model has unused tensor blk.32.attn_k_norm.weight (size = 1024 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.398 W model has unused tensor blk.32.ffn_gate.weight (size = 28311552 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.402 W model has unused tensor blk.32.ffn_down.weight (size = 41287680 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.405 W model has unused tensor blk.32.ffn_up.weight (size = 28311552 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.423 W model has unused tensor blk.32.nextn.eh_proj.weight (size = 18874368 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.427 W model has unused tensor blk.32.nextn.enorm.weight (size = 16384 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.430 W model has unused tensor blk.32.nextn.hnorm.weight (size = 16384 bytes) -- ignoring
Dec 28 15:58:54 ollama llama-server[14111]: [45989] 0.24.898.441 W model has unused tensor blk.32.nextn.shared_head_norm.weight (size = 16384 bytes) -- ignoring
Dec 28 15:58:56 ollama llama-server[14111]: [45989] 0.26.965.506 I cmn          init: llama threadpool init, n_threads = 4
Dec 28 15:58:56 ollama llama-server[14111]: [45989] 0.26.988.108 W load_hparams: Qwen-VL models require at minimum 1024 image tokens to function correctly on grounding tasks
Dec 28 15:58:56 ollama llama-server[14111]: [45989] 0.26.988.110 W load_hparams: if you encounter problems with accuracy, try adding --image-min-tokens 1024
Dec 28 15:58:56 ollama llama-server[14111]: [45989] 0.26.988.110 W load_hparams: more info: https://github.com/ggml-org/llama.cpp/issues/16842
Dec 28 15:58:56 ollama llama-server[14111]: [45989]
Dec 28 15:58:57 ollama llama-server[14111]: [45989] 0.27.463.678 I srv    load_model: loaded multimodal model, '/root/.cache/huggingface/hub/models--ornith-ai--Ornith-1.5-9B-GGUF/snapshots/abdd624b12ebf020b767fff532ff44fe552b28c3/mmproj-Ornith-1.5-9B-BF16.gguf'
Dec 28 15:58:57 ollama llama-server[14111]: [45989] 0.27.488.651 I srv    load_model: initializing, n_slots = 4, n_ctx_slot = 2048, kv_unified = 'true'
Dec 28 15:58:57 ollama llama-server[14111]: [45989] 0.27.493.412 I slot get_availabl: id  0 | task -1 | selected slot by LRU, n_tokens = 0, t_last = -1
Dec 28 15:58:57 ollama llama-server[14111]: [45989] 0.27.493.635 I slot launch_slot_: id  0 | task 525 | processing task, is_child = 0
Dec 28 15:59:01 ollama llama-server[14111]: [45989] 0.31.359.743 I slot print_timing: id  0 | task 525 | n_gen =    162, tg =  53.37 t/s, tg_3s =  53.70 t/s
Dec 28 15:59:01 ollama llama-server[14111]: [45989] 0.31.528.598 I slot print_timing: id  0 | task 525 | prompt eval time =     849.17 ms /  1026 tokens (    0.83 ms per token,  1208.24 tokens per second)
Dec 28 15:59:01 ollama llama-server[14111]: [45989] 0.31.528.600 I slot print_timing: id  0 | task 525 |        eval time =    3185.76 ms /   171 tokens (   18.74 ms per token,    53.36 tokens per second)
Dec 28 15:59:01 ollama llama-server[14111]: [45989] 0.31.528.601 I slot print_timing: id  0 | task 525 |       total time =    4034.93 ms /  1197 tokens
Dec 28 15:59:01 ollama llama-server[14111]: [45989] 0.31.528.602 I slot print_timing: id  0 | task 525 |    graphs reused =        170
Dec 28 15:59:01 ollama llama-server[14111]: [45989] 0.31.528.602 I slot print_timing: id  0 | task 525 |   graph reallocs =          0    /     0        (same size) / (changed size)
Dec 28 15:59:01 ollama llama-server[14111]: [45989] 0.31.528.680 I slot      release: id  0 | task 525 | stop processing: n_tokens = 1196, truncated = 0

root@pve:~# nvidia-smi
Mon Dec 28 16:00:07 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 620.85.02              KMD Version: 620.85.02     CUDA UMD Version: 13.5     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  Quadro RTX 4000                Off |   00000000:01:00.0 Off |                  N/A |
| 30%   41C    P0            124W /  125W |    6408MiB /   8192MiB |     96%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A          138277      C   ...ma.cpp/build/bin/llama-server       6404MiB |
+-----------------------------------------------------------------------------------------+

```

Script om snel wat modellen te downloaden en een idee van hun geheugen parameters te verkrijgen

```bash
root@ollama:~# cat testscript.sh
#!/usr/bin/env bash
mkdir -p /root/ollamatests/
testfile="/root/ollamatests/llamacpp-download`date +%s`"


for i in ornith-ai/Ornith-1.5-9B-GGUF:Q4_K_M Qwen/Qwen3-4B-GGUF:Q8_0
do
  echo "downloading $i" | tee -a ${testfile}-summary.txt
  j=`echo ${i}|sed "s/\:/-/" |sed "s/\//-/"`
  echo "=== model $i ===" | tee -a ${testfile}-${j}.txt
  echo "/exit" | ./llama.cpp/build/bin/llama-cli -hf ${i} --flash-attn on --show-timings --temp 1.0 -ctk q4_0 -ctv q4_0 -p "quick hi" --reasoning off  2>&1 | tee -a ${testfile}-${j}.txt
  cat ${testfile}-${j}-out.txt ${testfile}-${j}-curl.txt >> ${testfile}-${j}.txt
  echo "=== model $i end ===" | tee -a ${testfile}-${j}.txt
  grep "=== model" ${testfile}-${j}.txt | tee -a ${testfile}-${j}-summary.txt
  free | tee -a ${testfile}-${j}-summary.txt
  nvidia-smi | tee -a ${testfile}-${j}-summary.txt
  grep "time =" ${testfile}-${j}-out.txt | tee -a ${testfile}-${j}-summary.txt
  cat ${testfile}-${j}-summary.txt >> ${testfile}-summary.txt
  killall llama-server
done
```

### Handmatig aanpassen van een LXC container voor NVidia drivers


![](2026-12-2813_20_49-proxmoxai.png)
```text
cat 200.conf
#http%3A//10.200.8.81%3A8080/
#<div align='center'>
#  <a href='https%3A//Helper-Scripts.com' target='_blank' rel='noopener noreferrer'>
#    <img src='https%3A//raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width%3A81px;height%3A112px;'/>
#  </a>
#
#  <h2 style='font-size%3A 24px; margin%3A 20px 0;'>Open WebUI LXC</h2>
#
#  <p style='margin%3A 16px 0;'>
#    <a href='https%3A//ko-fi.com/community_scripts' target='_blank' rel='noopener noreferrer'>
#      <img src='https%3A//img.shields.io/badge/&#x2615;-Buy us a coffee-blue' alt='spend Coffee' />
#    </a>
#  </p>
#
#  <span style='margin%3A 0 10px;'>
#    <i class="fa fa-github fa-fw" style="color%3A #f5f5f5;"></i>
#    <a href='https%3A//github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration%3A none; color%3A #00617f;'>GitHub</a>
#  </span>
#  <span style='margin%3A 0 10px;'>
#    <i class="fa fa-comments fa-fw" style="color%3A #f5f5f5;"></i>
#    <a href='https%3A//github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration%3A none; color%3A #00617f;'>Discussions</a>
#  </span>
#  <span style='margin%3A 0 10px;'>
#    <i class="fa fa-exclamation-circle fa-fw" style="color%3A #f5f5f5;"></i>
#    <a href='https%3A//github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration%3A none; color%3A #00617f;'>Issues</a>
#  </span>
#</div>
arch: amd64
cores: 4
dev0: /dev/dri/renderD128,gid=992
dev1: /dev/dri/card0,gid=44
dev2: /dev/nvidia0
dev3: /dev/nvidiactl
dev4: /dev/nvidia-uvm
dev5: /dev/nvidia-uvm-tools
dev6: /dev/nvidia-caps/nvidia-cap1
dev7: /dev/nvidia-caps/nvidia-cap2
features: nesting=1,keyctl=1
hostname: openwebui
memory: 36000
meta: rtime=1798424014162,uid=wy2t3qeyuxpdhpmdoe5u
net0: name=eth0,bridge=vmbr0,gw=10.200.8.1,hwaddr=BC:24:11:42:47:A3,ip=10.200.8.81/24,type=veth
onboot: 1
ostype: debian
protection: 1
rootfs: nvme:200/vm-200-disk-0.raw,size=165G
swap: 5000
tags: ai;community-script;interface
timezone: Europe/Amsterdam
unprivileged: 1
```

# Caveats2  In voorgaande Proxmox versies kon het verstandig zijn een oudere kernel te pinnen voor het booten

``` bash
pveversion -v | grep -i kernel
proxmox-boot-tool kernel unpin
proxmox-boot-tool kernel pin 6.17.13-6
proxmox-boot-tool kernel pin 6.17.13-6-pve
reboot
apt install pve-headers-$(uname -r)
proxmox-kernel-6.17.13-6-pve-signed
apt install proxmox-kernel-6.17.13-6-pve-signed
apt autoremove
proxmox-kernel-6.17.13-2-pve-signed
pveversion -v | grep -i kernel
apt remove proxmox-kernel-7.0.0-3-pve-signed
pveversion -v | grep -i kernel
apt remove proxmox-kernel-7.0
pveversion -v | grep -i kernel
proxmox-boot-tool kernel pin 6.17.13-6-pve
```

Voor het zetten van een power maximum op een NVidia kaart, hier 125W
```bash
root@pve:~# crontab -l
@reboot nvidia-smi -pm 1 && nvidia-smi -pl 125
```