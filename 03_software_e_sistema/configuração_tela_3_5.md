# Configuração da Tela TFT 3,5" (480×320 px — SPI/GPIO)

Este guia detalha a conexão física, a instalação do driver de vídeo, os ajustes de resolução/rotação e a calibração do toque para o **display LCD TFT de 3,5 polegadas** utilizado no protótipo do mini notebook com Raspberry Pi.

---

## 1. Especificações Técnicas do Display

| Parâmetro | Especificação |
| :--- | :--- |
| **Tamanho** | 3,5 polegadas (LCD TFT) |
| **Resolução nativa** | 480 × 320 pixels |
| **Controlador gráfico** | ILI9341 (ou compatível padrão Waveshare/GoodTFT) |
| **Interface de comunicação** | SPI via barramento GPIO (pinos físicos 1 a 26) |
| **Touchscreen** | Resistivo (acompanha caneta *stylus*) |
| **Alimentação** | 5 V / 3,3 V fornecidos pela própria GPIO |

---

## 2. Conexão Física na Raspberry Pi

A tela pode ser conectada de duas formas, conforme a montagem da carcaça:

1. **Encaixe direto (sem solda):** Alinhe o conector fêmea de 26 pinos da tela aos **pinos 1 a 26** do barramento GPIO da Raspberry Pi (extremidade próxima ao cartão Micro SD), com a placa completamente desligada.
2. **Ligação com cabos extensores (para carcaça articulada):** Utilize fios multifilares flexíveis (**24–26 AWG**, comprimento máximo recomendado de **15 cm**). Fios excessivamente finos ou longos podem causar queda de corrente e impedir a inicialização do display.

### Mapeamento Principal dos Pinos (SPI)

| Pino Físico (GPIO) | Nome BCM | Função no Display TFT |
| :---: | :--- | :--- |
| **1 / 17** | 3V3 | Alimentação lógica 3,3 V |
| **2 / 4** | 5V | Alimentação principal 5 V / Backlight |
| **6 / 9 / 20 / 25** | GND | Terra (referência) |
| **19** | GPIO 10 (MOSI) | Dados SPI (Raspberry Pi → Tela) |
| **21** | GPIO 9 (MISO) | Dados SPI (Touch → Raspberry Pi) |
| **23** | GPIO 11 (SCLK) | Clock da interface SPI |
| **24** | GPIO 8 (CE0) | Seleção de chip do LCD (CS) |
| **26** | GPIO 7 (CE1) | Seleção de chip do Touch (TP_CS) |
| **18 / 22** | GPIO 24 / 25 | Controle de Dados/Comando (DC) e Reset (RST) |

> **Atenção:** Nunca conecte ou desconecte a tela nos pinos GPIO com a Raspberry Pi ligada. Desligue o sistema (`sudo shutdown -h now`) e desconecte a alimentação antes de manusear os pinos.

---

## 3. Ativação da Interface SPI

Antes de instalar qualquer driver, habilite a comunicação SPI no sistema:

1. Conecte a Raspberry Pi a um monitor HDMI (ou acesse via SSH) e abra o terminal.
2. Execute:
   ```bash
   sudo raspi-config
   ```
3. Acesse **Interface Options** → **SPI** → selecione **Yes**.
4. Finalize em **Finish** e reinicie se solicitado.

---

## 4. Instalação do Driver de Vídeo

*(Mantenha apenas o método utilizado no seu protótipo e remova o outro)*

### Opção A: Driver padrão (`LCD-show`) — mais simples para iniciantes
Indicado para configuração rápida com suporte imediato ao *touchscreen*:

```bash
sudo apt update && sudo apt install -y git
git clone [https://github.com/goodtft/LCD-show.git](https://github.com/goodtft/LCD-show.git)
chmod -R 755 LCD-show
cd LCD-show/
sudo ./LCD35-show
```
*A placa será reiniciada automaticamente e o sinal de vídeo passará para a tela TFT 3,5".*

### Opção B: Driver de baixa latência (`fbcp-ili9341`) — maior fluidez gráfica
Compilado via CMake, copia o *framebuffer* da GPU diretamente para o display SPI, reduzindo a latência em navegação e gráficos:

```bash
sudo apt update && sudo apt install -y cmake git
git clone [https://github.com/juj/fbcp-ili9341.git](https://github.com/juj/fbcp-ili9341.git)
cd fbcp-ili9341
mkdir build && cd build
cmake -DILI9341=ON -DGPIO_TFT_DATA_CONTROL=24 -DGPIO_TFT_RESET_PIN=25 -DSPI_BUS_CLOCK_DIVISOR=6 ..
make -j
```

Para iniciar automaticamente junto com o sistema, adicione o executável ao `/etc/rc.local` (antes da linha `exit 0`):
```bash
sudo /home/[seu-usuario]/fbcp-ili9341/build/fbcp-ili9341 &
```

---

## 5. Ajuste de Resolução e Rotação da Tela

### 5.1 Configuração do *framebuffer* (480×320)
Edite o arquivo de configuração de boot (`/boot/firmware/config.txt` nas versões recentes do Raspberry Pi OS ou `/boot/config.txt` nas anteriores):

```bash
sudo nano /boot/firmware/config.txt
```

Verifique ou adicione os parâmetros abaixo ao final do arquivo:
```ini
hdmi_force_hotplug=1
hdmi_cvt=480 320 60 1 0 0 0
hdmi_group=2
hdmi_mode=87
```

### 5.2 Rotação da imagem (se a tela abrir de cabeça para baixo)
* **Usando `LCD-show`:** Execute dentro da pasta `LCD-show/` o comando com o ângulo desejado (`0`, `90`, `180` ou `270`):
  ```bash
  cd ~/LCD-show/
  sudo ./rotate.sh 90
  ```
* **Usando `fbcp-ili9341`:** Recompile passando a flag `-DDISPLAY_ROTATE_180_DEGREES=ON` no comando `cmake`.

---

## 6. Calibração do Touchscreen (Opcional)

Caso o toque esteja deslocado em relação ao cursor:

```bash
sudo apt install -y xinput-calibrator
DISPLAY=:0.0 xinput_calibrator
```
Toque nos quatro alvos exibidos na tela com a caneta *stylus* e salve o bloco de calibração gerado no arquivo `/etc/X11/xorg.conf.d/99-calibration.conf`.

---

## 7. Como Voltar a Imagem para um Monitor HDMI Externo

Para sessões longas de leitura, programação ou edição de planilhas, você pode alternar a saída de vídeo de volta para a porta HDMI:

* **Se instalou via `LCD-show`:**
  ```bash
  cd ~/LCD-show/
  sudo ./LCD-hdmi
  ```
* **Se instalou via `fbcp-ili9341`:** Basta comentar a linha de inicialização em `/etc/rc.local` e reiniciar a placa.

---

## 8. Verificação e Solução de Problemas

- [ ] A imagem preenche os 480×320 pixels sem cortes nas bordas.
- [ ] A orientação da tela corresponde à posição física na carcaça.
- [ ] A interface gráfica responde sem travamentos ao usar o navegador Chromium.

| Sintoma | Causa Mais Provável | Ação Corretiva |
| :--- | :--- | :--- |
| **Tela acende totalmente branca** | Driver não carregado, SPI desativado ou mau contato nos pinos | Confirme se o SPI está ativo no `raspi-config`, verifique o encaixe nos pinos 1–26 e reinstale o driver |
| **Tela pisca ou placa reinicia** | Queda de tensão por cabo muito fino ou bateria fraca | Carregue o power bank, teste com fonte 5 V / 2,5 A e verifique a bitola dos fios (24–26 AWG) |
| **Imagem invertida (180°)** | Orientação padrão diferente da montagem mecânica | Aplique o comando de rotação da Seção 5.2 |
| **Texto muito pequeno no navegador** | Resolução compacta (480×320) | Aumente a escala da fonte nas preferências de aparência do Raspberry Pi OS ou use o zoom (`Ctrl` + `+`) |
