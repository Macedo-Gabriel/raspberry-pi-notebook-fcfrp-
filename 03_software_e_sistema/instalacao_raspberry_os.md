# Guia de Instalação e Configuração do Raspberry Pi OS

Este guia descreve o passo a passo para instalar o sistema operacional **Raspberry Pi OS** no cartão Micro SD, configurar a **tela TFT de 3,5"** e preparar o mini notebook para uso com ferramentas em nuvem e computação científica.

---

## 1. Pré-requisitos

### Hardware
* Computador auxiliar (Windows, macOS ou Linux) com leitor de cartão Micro SD
* Cartão Micro SD (mínimo 16 GB ou 32 GB, Classe 10)
* Raspberry Pi (3B+ ou 4B) com a tela TFT 3,5" e o receptor do mini teclado wireless conectados
* *(Recomendado na primeira configuração)* Monitor externo via HDMI e fonte de alimentação 5 V estável

### Software
* **Raspberry Pi Imager** (ferramenta oficial de gravação): [raspberrypi.com/software](https://www.raspberrypi.com/software/)

---

## 2. Gravação do Sistema no Cartão Micro SD

1. Insira o cartão Micro SD no computador auxiliar e abra o **Raspberry Pi Imager**.
2. Em **Dispositivo (Device)**, selecione o modelo da sua placa (`Raspberry Pi 3` ou `Raspberry Pi 4`).
3. Em **Sistema Operacional (OS)**, selecione **Raspberry Pi OS (32-bit)** ou **Raspberry Pi OS (64-bit)** com interface gráfica *(Desktop)*.
   * *Versão utilizada neste projeto:* `[ex.: Raspberry Pi OS Bookworm / Bullseye — verificar com cat /etc/os-release]`
4. Em **Armazenamento (Storage)**, selecione o cartão Micro SD.
5. Clique em **Próximo** e escolha **Editar configurações** para já deixar pré-configurados:
   * **Nome de usuário e senha** (ex.: `pi` ou usuário do laboratório)
   * **Rede Wi-Fi** (SSID, senha e país: `BR`)
   * **Fuso horário e layout de teclado** (`America/Sao_Paulo` e `br` ou `us`, conforme o mini teclado)
   * *(Opcional)* Ativar **SSH** na aba *Serviços*, útil para acesso remoto caso a tela TFT ainda não esteja exibindo imagem.
6. Confirme a gravação e aguarde a verificação automática finalizar.

> **Atenção:** Todos os dados existentes no cartão Micro SD serão apagados durante a gravação.

---

## 3. Primeira Inicialização e Atualização

1. Insira o cartão Micro SD na Raspberry Pi e ligue o sistema.
2. Aguarde o carregamento da área de trabalho e confirme que o **Wi-Fi** e o **mini teclado wireless** estão funcionando.
3. Abra o **Terminal** e atualize a lista de pacotes e o sistema:

```bash
sudo apt update && sudo apt full-upgrade -y
```

4. *(Opcional)* Confira a versão exata instalada para registro na documentação:

```bash
cat /etc/os-release
```

---

## 4. Configuração da Tela TFT 3,5" (480×320 via GPIO/SPI)

Antes de usar o protótipo de forma autônoma, é necessário ativar a interface SPI e instalar o driver compatível com o display TFT de 3,5".

### Passo 4.1: Ativar a interface SPI
1. No terminal, execute:
   ```bash
   sudo raspi-config
   ```
2. Navegue até **Interface Options > SPI** e selecione **Yes** (Ativar).
3. Saia do menu selecionando **Finish**.

### Passo 4.2: Instalar o driver do display
*(Mantenha apenas a opção que você utilizou no seu protótipo e apague a outra)*

**Opção A — Driver padrão do fabricante (ex.: LCD-show / Waveshare / GoodTFT):**
```bash
git clone [https://github.com/goodtft/LCD-show.git](https://github.com/goodtft/LCD-show.git)
chmod -R 755 LCD-show
cd LCD-show/
sudo ./LCD35-show
```
*O sistema reiniciará automaticamente e a imagem passará a ser exibida na tela TFT 3,5".*

**Opção B — Driver de baixa latência `fbcp-ili9341` (compilação via CMake):**
```bash
sudo apt install -y cmake git
git clone [https://github.com/juj/fbcp-ili9341.git](https://github.com/juj/fbcp-ili9341.git)
cd fbcp-ili9341
mkdir build && cd build
cmake -DILI9341=ON -DGPIO_TFT_DATA_CONTROL=24 -DGPIO_TFT_RESET_PIN=25 -DSPI_BUS_CLOCK_DIVISOR=6 ..
make -j
sudo ./fbcp-ili9341 &
```

### Passo 4.3: Ajuste de resolução no arquivo de boot (se necessário)
Caso a imagem fique cortada ou fora de escala, edite o arquivo de configuração (`/boot/firmware/config.txt` nas versões recentes ou `/boot/config.txt` nas anteriores):

```bash
sudo nano /boot/firmware/config.txt
```

Adicione ou ajuste os parâmetros de framebuffer para a resolução nativa da tela:
```ini
hdmi_force_hotplug=1
hdmi_cvt=480 320 60 1 0 0 0
hdmi_group=2
hdmi_mode=87
```

Salve com `Ctrl + O`, pressione `Enter`, saia com `Ctrl + X` e reinicie:
```bash
sudo reboot
```

![Sistema Raspberry Pi OS em execução na tela TFT 3,5"](imagens/04_raspberry_os_tela.jpg)

---

## 5. Preparação para Computação Científica e Uso em Nuvem

O Raspberry Pi OS já inclui o navegador **Chromium** (compatível com **Google Workspace**, **Google Colab** e aplicações HTML5) e o **Python 3**. Caso queira rodar notebooks e análises localmente:

```bash
sudo apt install -y python3-pip python3-numpy python3-scipy python3-matplotlib
```

---

## 6. Checklist Final e Solução de Problemas

- [ ] Sistema inicializa diretamente na interface gráfica pela tela TFT 3,5".
- [ ] Conexão Wi-Fi ativa e estável.
- [ ] Mini teclado e touchpad respondem corretamente.
- [ ] Navegador Chromium abre e carrega páginas (ex.: Google Docs / Colab).

| Problema Comum | Causa Provável | Solução Rápida |
| :--- | :--- | :--- |
| **Tela acende branca** | Driver SPI não carregado ou cabo/pino GPIO solto | Verifique o encaixe na GPIO e reinstale o driver da Seção 4 |
| **Ícone de raio amarelo / reinício súbito** | Queda de tensão na alimentação | Carregue totalmente o power bank ou teste com fonte 5 V / 2,5 A+ |
| **Teclado sem acentuação correta** | Layout de teclado divergente | Ajuste em `sudo raspi-config` > *Localisation Options* > *Keyboard* |
