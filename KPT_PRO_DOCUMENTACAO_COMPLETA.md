# Yuimer KPT Pro — documentação técnica do firmware e do hardware

> **Nota interna (não publicar este bloco).** Documento único do projeto, de 18/12/2026. Ele junta e substitui, como referência,
> `KPT_PRO_mapa_de_pinos.md`, os adendos 1 a 4, `KPT_PRO_catalogo_de_efeitos.md`, `KPT_PRO_formato_do_preset.md` e as partes
> ainda válidas de `KPT_PRO_lumen_os_analise.md` (os arquivos antigos ficam guardados como histórico).
> É a base da futura página no GitHub, no estilo do OpenMK300. Regras da publicação: só achados, documentação e ferramentas
> próprias; nunca os binários da Yuimer nem o código deles decifrado; publicar só com ok explícito de Walter no momento.
> Dois trechos ficaram fora por terem sido interrompidos por filtro de segurança e não devem ser retomados: o protocolo de
> comandos do modo recovery por USB e os 22 bytes finais do preset.

---

## 1. Resumo

- O **Yuimer KPT Pro** é um multiefeitos de guitarra com SoC **JieLi AC792N** (família WL83). É parente muito próximo do
  **M-VAVE MK-300** (cabeçalho de firmware 99,7% igual) e usa o mesmo chip do **M-VAVE Tank Pro**.
- Toda a análise saiu do **arquivo de atualização público V17** (10/12/2026), baixado do site da Yuimer. **O pedal não foi
  aberto nem gravado.**
- O firmware foi **decifrado** (cifra da ferramenta de gravação da JieLi, chave de chip `0x980F`) e **desmontado no Ghidra**
  com o módulo pi32v2.
- Com isso ficaram mapeados:
  - todos os controles físicos e seus pinos;
  - a tela (ST7789), os LEDs e o caminho de áudio (codec externo por I2S);
  - a energia e o modo de recuperação, que fica no bootloader;
  - a identidade USB e Bluetooth, o MIDI;
  - o catálogo de 40 modelos de efeito e o formato dos presets.
- Convenção: **CONFIRMADO** = lido direto no código. **INFERÊNCIA** = conclusão forte, mas sem prova direta.

## 2. Firmware

### 2.1 Arquivo oficial

- Origem: `https://yms-file-store.oss-cn-hongkong.aliyuncs.com/software/firmware/KPTPRO.fwsc` (página de downloads da Yuimer).
- Versão **V17**, de 10/12/2026: 1.089.140 bytes, sha256 `5d266011edbc114822ec46fc5eebc68bb07fac4699f85e82996d91bbf7a78896`.
- O `.fwsc` é a imagem de flash com um invólucro de cerca de 1 KB na frente.
- Pasta de compilação da fábrica: `K:/release/Ver017-20261210-144542-241877/sources/KPTPRO/...`. Bibliotecas da Sinco em
  `E:/Sinco/work/SFSE/publish-20260918/...`. Base JieLi "wifi_video_touch" (wl83) com RTOS µC/OS.

### 2.2 Cifra (CONFIRMADO)

- O app **não é comprimido** (`LZ4_ENABLE=0`) e **não há dicionário**.
  - Uma análise anterior concluiu que faltava um "dicionário LZ4" para abrir o app. Estava errada.
  - O próprio script oficial `download.c` apaga o `rom.image` antes de comprimir. E o compressor oficial avisa `no dict`.
- Quem embaralha o app é a ferramenta `isd_download` ao montar a imagem. A cifra é XOR por blocos de 32 bytes, com fluxo
  gerado por um LFSR CRC-16 (polinômio 0x1021).
- A semente de cada bloco é `CHIP_KEY ^ ((offset − base) >> 2)`, com **`CHIP_KEY = 0x980F`**.
- O algoritmo já tinha sido documentado publicamente pelo projeto mvave-re para a Tank Pro. Ele foi reimplementado em
  script próprio.
- Diferença do KPT: a área do app começa em **0x6000** na flash (na Tank Pro, 0x5000).
- O app decifrado carrega em **0x18000120** e tem cerca de 1 MB. Ao todo são 2.894 textos legíveis.

### 2.3 Área de boot (CONFIRMADO)

- Cabeçalho da flash: VID "0.01", PID "AC792N_STORY", tamanho declarado 0x7FF000.
- Diretório: `uboot.boot` (0xA0, 0x5C00 bytes), `isd_config.ini` (0x5CA0), `app_dir_head` (0x6000) e `key_mac` (0x7FF000).
- O banco do uboot (carga em 0x103000) é um carregador intermediário:
  - copia 0x502C bytes para 0x117000;
  - de lá, **descomprime em LZ4** 0x4EE7 bytes, gerando 0x7FE7 bytes em 0x103000, que é o bootloader real;
  - se a descompressão falhar, grava o estado de boot 2 e reinicia.

### 2.4 Configuração da placa (`isd_config`, em claro) (CONFIRMADO)

| Item | Valor |
|---|---|
| Cristal | 24 MHz |
| CPU | **360 MHz**, dois núcleos, FPU |
| Barramentos | LSB 60 MHz, HSB ÷2 |
| Leitura da flash | 96 MHz, 2 vias (`SPI 2_5_0_0`) |
| SDRAM | **DDR1, 8 MB, 250 MHz** (refresh 32 ms / 4096; CL 3, TRFC 68, TRP 16, TRCD 16, TRRD 8, TWTR 2, TRTW 4, TWR 15, TRC 52) |
| UART de depuração | **nenhuma** (o bootloader de produção não emite log serial) |

### 2.5 Partições da flash (8 MiB)

| Partição | Início | Tamanho | Conteúdo |
|---|---|---|---|
| PRCT | 0x0 | 1032 KiB | área protegida (boot e app) |
| app | 0x6120 | ~1007 KiB | programa |
| VM | 0x186000 | 500 KiB | configurações. INFERÊNCIA: presets (não confirmado) |
| BTIF | 0x203000 | 4 KiB | dados de Bluetooth |
| USR | 0x204000 | 2796 KiB | modelos do usuário (capturas NAM e IRs de gabinete) |

- A ocupação vai até cerca de 0x4BF000 (~4,8 MiB). O conteúdo da USR **não vem** no arquivo de atualização.

## 3. Controles e pinos

### 3.1 Codificação

- Pino = **porta × 16 + número** (PA = 0x0_, PB = 0x1_, PC = 0x2_, PD = 0x3_, PE = 0x4_). 0x80 e 0x81 = **PR0 e PR1**, da porta R,
  que fica no domínio de energia e é lida pelo registrador P33 0x99.
- Bases das portas (tabela em 0x180CFEE0): PA 0xFC7100, PB 0xFC7200, PC 0xFC7300, PD 0xFC7400, PE 0xFC7500, PF 0xFE0224 (pinos da
  flash); 0xFC7C00/0xFC7D00 = USB A/B.
- Registradores por porta: +0x00 IN, +0x04 OUT, +0x08 DIR, +0x0C DIE, +0x10 DIEH, +0x14/+0x18 PU, +0x1C/+0x20 PD, +0x24/+0x28 HD.

### 3.2 Painel (foto oficial da Yuimer)

- Knobs: **MASTER** (volume) e **PARA** (encoder com clique).
- Botões: **HOME · FX · AMP · MOD · DLY** em cima; **REV · CAB · EXT · LOOP · DRUM** embaixo.
- Footswitches: **A (▼)**, **B (▲)** e **C (Ctrl)**. "PRESET" impresso entre A e B; "TUNER" entre B e C.
- Conexões: entrada P10 de instrumento, entrada P10 do pedal de expressão, saídas P10 e XLR, chave liga/desliga.

### 3.3 Mapa dos controles

| Tecla | Pino | Controle | Confiança |
|---|---|---|---|
| 0 | **PA7** | HOME | alta (combo HOME+PARA = tela SET) |
| 1 | PA8 | FX | média-alta (INFERÊNCIA pela ordem do painel) |
| 2 | PA10 | AMP | média-alta |
| 3 | PA11 | MOD | média-alta |
| 4 | PA12 | DLY | média-alta |
| 5 | PA6 | REV | média-alta |
| 6 | PA9 | CAB | média-alta |
| 7 | PA14 | EXT | média-alta |
| 8 | PA15 | LOOP | média-alta |
| 9 | PA13 | DRUM | média-alta |
| 10 | **PB1** | Footswitch **A (▼)** | alta |
| 11 | **PE3** | Footswitch **B (▲)** | alta |
| 12 | **PB0** | Footswitch **C (Ctrl)** | alta |
| 13 | **PB3** | PARA, clique | alta |
| — | **PR0 + PR1** | PARA, giro (quadratura) | alta |
| — | **PE5** | MASTER (volume) | alta |
| — | **PE4** | pedal de expressão | alta |

Como o mapa foi fechado:
- **Varredura.** Uma interrupção de timer (`FUN_1806E28E`, IRQ 0x13, timer 0xFC083C, período 3999) monta a palavra de teclas
  `(PE_IN>>1 & 4) | ~(PA_IN>>2) | (PB_IN & 0xB)`.
  - O processamento fica em `FUN_1806E392`: debounce, toque curto, toque longo, repetição e combos.
  - Tabelas: pinos em 0x180C2C7E, tecla→bit em 0x180C2C70 (`05 06 08 09 0A 04 07 0C 0D 0B 01 02 00 03`) e pares de combo em 0x180C25C7.
- **Combos.** 0 = teclas 10+11 (A+B, "PRESET"); 1 = teclas 11+12 (B+C, "TUNER"); 2 = teclas 0+13 (HOME+PARA, tela SET).
  - A tecla 11 é comum aos dois combos de footswitch, então é o B, o do meio.
  - O combo 0 tem tratamento de "segurar".
- **Footswitches confirmados por três caminhos independentes:**
  - a tabela de combos do app;
  - a checagem de recovery do bootloader (seção 7);
  - o painel.
- **Botões de efeito.** A ordem lógica 1–9 é a da tabela de módulos (FX, AMP, MOD, DLY, REV, CAB, EXT) seguida de LOOP e DRUM. É a
  ordem de leitura do painel, e são 9 LEDs para 9 botões. Falta só confirmar apertando cada botão.
- **Encoder.** Histórico de 2 bits dos pinos PR0/PR1; a sequência 0x87 é um sentido e 0x4B é o outro.
- **Polaridade.** O firmware inverte só a PORTA e normaliza tudo para "bit = 1, apertado". Os footswitches são ativos em nível baixo.
- **Footswitch B.** A interrupção mede o tempo entre acionamentos do B. INFERÊNCIA: TAP tempo ou toque longo.

### 3.4 Eventos internos (`FUN_18040F44`)

- Tecla: `tipo | tecla<<16` (1/2 = aperto, 3 = longo após 49 ciclos, 4 ou mais = repetição).
- Combo: `0x03ii00vv`. Encoder: `0x02000000 | delta`. Analógico: `0x01000000 | valor`.
- Na interface, a mensagem 0xCFC ("key:%x") carrega a tecla; os códigos 0xF0–0xF3 são as combinações.

### 3.5 Funções atribuíveis ao footswitch C (INFERÊNCIA)

Tabela em 0x180C5698, índices 0 a 12: BANK, CHAIN, TUNER, SAVE, DRUM, LOOP, EXT, FX, AMP, MOD, DLY, REV, CAB.

## 4. Entradas analógicas e energia

O conversor GPADC (0xFC4000), lido pela interrupção `FUN_1806E20E`, gira entre 3 canais. Cada leitura passa pelo filtro
`novo = antigo + leitura − antigo/16`. Canais → pinos pela tabela oficial `adc_io_ch_t` do SDK.

| Canal | Pino | Uso (pelo tratamento no código) |
|---|---|---|
| 8 | **PE5** | **Volume (MASTER)**: zona morta 3; vira evento de tela e vai para o áudio |
| 4 | **PD8** | **Bateria**: valor bruto 0x20F8–0x26C9 → 0–100% |
| 7 | **PE4** | **Pedal de expressão**: vai para o áudio; ignorado quando lê 0 (pedal ausente) |

| Pino | Papel | Confiança |
|---|---|---|
| **PA4** | trava de alimentação (ligada em nível alto logo no início do bootloader) | INFERÊNCIA forte |
| **PA5** | nível alto na inicialização dos controles; provável habilitação da parte analógica | INFERÊNCIA |
| **PD15** | nível alto durante a leitura dos analógicos (referência dos potenciômetros) | alta |
| **PF3** | status do carregador (nível baixo = carregando); ativa a animação de carga | CONFIRMADO |

O pedal tem calibração própria ("Press PARA to start pedal calibration", "Lift/Low Pedal Completely").

## 5. Tela e LEDs

### 5.1 Tela (CONFIRMADO)

- Controlador **ST7789**, identificado pelos comandos próprios (B2, B7, BB, C0, C2–C6, D0, E0, E1).
- **Área ativa 240×240** (colunas 0–239, linhas 40–279 de uma RAM de 320). Cor de 16 bits RGB565. Painel IPS (INVON).
  Taxa de 60 Hz, brilho máximo.
- Barramento **SPI0** (0xFC2600): **PB4 = clock**, **PB5 = dados**, **PB6/PB7 = CS/DC**, **PD11 = reset**.
- Sequência de inicialização idêntica no bootloader (0x10ADFC) e no app (0x180C90DC). Ela é o que um firmware próprio
  precisa para ligar a tela:
  - DISPOFF · 10 ms · SLPOUT · 120 ms · CASET 0–239 · RASET 40–279;
  - PORCTRL 0C 0C 0C 00 33 · INVOFF · GCTRL 56 · VCOMS 18 · LCMCTRL 2C · VDVVRHEN 01 · VRHS 1F · VDVS 20;
  - FRCTRL2 0F · PWCTRL1 A6 A1 · gama E0/E1 `D0 0D 14 0B 0B 07 3A 44 50 08 13 13 2D 32`;
  - MADCTL 00 · COLMOD 55 · SPI2EN 00 · WRDISBV FF · INVON.
- Interface gráfica: LVGL com a aceleração gráfica da JieLi (JLVG e DMA2D).
  - Fontes: Source Han Sans e Montserrat (licença SIL OFL) e a fonte própria "KPT Preset Black".
  - 5 temas de cor.
- A tela de RECOVERY do bootloader é desenhada letra por letra com uma fonte 5×7 própria. Por isso o texto "RECOVERY" não aparece
  no firmware.

### 5.2 LEDs (CONFIRMADO)

- **9 LEDs RGB endereçáveis** (tipo WS2812) numa só linha, no **PB2** (controlador LEDC0, 0xFC3900).
- Contador de 216 bits = 9 LEDs × 3 cores. Buffer duplo de 54 bytes. Temporização em 0xFC3910 = 0x27120B2F.
- INFERÊNCIA: um LED por botão de efeito.

## 6. Áudio (CONFIRMADO, salvo onde indicado)

- O app **não usa** o DAC nem o ADC internos do AC792N (0 referências), nem I2C (0 referências). Usa o **I2S** (bloco ALNK, 0xF20400,
  3 referências).
- Conclusão: o som entra e sai por **I2S para um codec externo**. Esse codec funciona **sem porta de controle** (ajustado por
  pinos fixos na placa).

| Pino | Sinal |
|---|---|
| **PC9** | MCLK (clock mestre) |
| **PC8** | SCLK (clock de bit) |
| **PC7** | LRCLK (esquerdo/direito) |
| **PC6** | dados para o DAC (saída) |
| **PC5** | dados do ADC (entrada) |

- O AC792N é o **mestre** do I2S. Há um par estéreo em cada sentido.
- Dois buffers de 1 KB (0x105F00 e 0x106300), cada um em **ping-pong de metades de 512 bytes**.
- Interrupção **IRQ 0x5B** (`FUN_1807CA02`), uma por meia-página. Ela faz rampas de nível (anti-clique).
- INFERÊNCIAS:
  - MCLK de 12,288 MHz (256 × 48 kHz);
  - blocos de cerca de 1,33 ms (64 quadros);
  - a ficha oficial diz 24 bits / 48 kHz.
- As saídas P10, XLR e fone saem da **mesma linha estéreo do DAC**, separadas na placa. Nada no firmware alterna entre elas.
- **Modelo do codec: em aberto.** Só uma foto da placa revela. Candidatos típicos para esse arranjo: AK4556, ou um ADC
  tipo PCM1808 com um DAC tipo PCM5102A/CS4344.
- Aceleradores do chip disponíveis ao DSP: FFT, EQ (0xFE0C00) e SRC (0xFE0D00). Os dois núcleos dividem o processamento.
  O motor de efeitos em si não foi analisado.

## 7. Modo de recuperação (CONFIRMADO no código, não testado no pedal)

- **O RECOVERY mora no bootloader, separado do app.** Um app com defeito não apaga o modo de recuperação, **desde que o
  bootloader seja mantido idêntico**. O atualizador só regrava o bootloader quando ele é diferente.
- O modo foi **criado na V17**: o pedal precisa estar nessa versão (confira na tela ABOUT).
- Como entrar: segurar **A e B com C solto** e ligar; em cerca de 0,5 s aparece "RECOVERY".
- No código, o bootloader lê `((PB1) | (PE3)<<1 | (PB0)<<2) XOR 7` e exige o valor 3 por 49 leituras seguidas. A restauração
  oficial é pela ferramenta de PC da Yuimer.
- O app também pode **pedir o recovery por software**, gravando uma assinatura ("KPT1" + "boot", com os complementos) numa posição
  da RAM (0x11FD30) e reiniciando.
- No PC, o pedal em recovery aparece como dispositivo USB **"KPTPRO BOOT Recovery"** (WinUSB, fabricante SINCO). É diferente
  do disco "WL83 UBOOT Recovery" da Tank Pro.

## 8. USB, Bluetooth e MIDI

### 8.1 USB no modo normal (CONFIRMADO)

- USB 1.1, dispositivo composto (classe 0xEF), **VID 0x3654, PID 0x7756**, versão 0x0101.
- Fabricante "Jieli Technology"; interfaces **"USB-Midi"** e **"USB-Audio"**: MIDI e placa de som no mesmo cabo.
- Há a opção USB Loopback nos ajustes.

### 8.2 Bluetooth

- Pilha completa da Sinco/JieLi: Bluetooth clássico (A2DP com SBC) e BLE.
- **BLE MIDI padrão** (CONFIRMADO): serviço `03B80E5A-EDE8-4B33-A751-6CE34EC4C700` e característica
  `7772E5DB-3868-4112-A1A9-F2669D106BF3`.
- INFERÊNCIA: o nome Bluetooth é "KPT PRO".

### 8.3 MIDI recebido (CONFIRMADO, `FUN_1802DF22`)

| Mensagem | Ação |
|---|---|
| CC 0–6, valor 0 | alterna um de 7 itens. INFERÊNCIA: liga/desliga dos módulos FX, AMP, MOD, DLY, REV, CAB, EXT |
| CC 20–27 | liga (valor 0) ou desliga um de 8 bits de estado; significado não identificado |
| Program Change 0–119 | seleciona o preset (120 presets) |
| 0xF8 (Clock) | sincroniza o andamento |
| 0xFA / 0xFB | Start / Continue |
| 0xFC | Stop |

- O laço de entrada (`FUN_1803067E`) também trata notas e repassa mensagens. INFERÊNCIA: MIDI Thru.
- Não há tabela de CC com nomes nem tela de ajuda MIDI (a Tank Pro tem).

## 9. Efeitos

### 9.1 Cadeia

- Sete módulos em série, com ordem configurável por preset: **FX, AMP, MOD, DLY, REV, CAB, EXT**.
- Níveis globais **VOL** e **MUSIC**. Ajustes globais:
  - EQ de 5 bandas (100 Hz, 250 Hz, 800 Hz, 2 kHz, 10 kHz; −6 a +6 dB);
  - INPUT GAIN (−15 a +15 dB).
- Cauda de delay e reverb: Off / Auto / Force.
- Extras: looper (usa a SDRAM), bateria eletrônica (DRUM) e afinador.

### 9.2 Catálogo: 40 modelos definidos no código (parâmetros e valores padrão)

**FX (12):**

| Modelo | Parâmetros (padrão) |
|---|---|
| AI Ms Gate | Gate 50 · Bias 50 · Detect 0 |
| Compress | Gate 50 · Sustain 50 · Attack 50 · Level 50 · Blend 100 |
| F Compress | Ratio 50 · Thd 50 · Attack 50 · Tone 60 · Level 50 · Blend 100 |
| A Boost | Gate 0 · Gain 50 · Bass 50 · Mid 50 · Treble 50 · Level 50 |
| B Boost | Gate 0 · Gain 50 · Bass 50 · Mid 50 · Treble 50 · Level 50 |
| Boost OD | Gate 0 · Gain 50 · Grit 50 · Level 50 |
| MW-808 | Gate 50 · Gain 0 · Tone 50 · Level 100 |
| MW-GOLD | Gate 50 · Gain 50 · Tone 50 · Level 70 |
| MW-OCD | Gate 50 · Gain 50 · Tone 50 · Type 0 · Mode 0 · Level 80 |
| MW-RAT | Gate 50 · Gain 50 · Filter 40 · Level 80 |
| MW-MUFF | Gate 50 · Sustain 80 · Tone 50 · Level 100 |
| MW-FACE | Gate 50 · Fuzz 90 · Level 100 |

**AMP e CAB (blocos genéricos):** AMP = Gain 50 · Lvl 50 · Bass 50 · Mid 50 · Tre 50. CAB = Lvl 80 · Lcut 40 · Hcut 100.

- O amplificador e o gabinete em si vêm de **arquivos de modelo**: capturas NAM (A2-Lite, com modos BEND e DEF, e A2 Full) e IRs.
- Esses arquivos ficam na partição USR, com espaços para envio pelo computador (PC AMP, PC NAM, PC CAB) e fotografias
  do estado atual (SNAP).
- INFERÊNCIA: até **60 capturas de amplificador e 60 IRs** (limite no código). Somados aos 40 efeitos, dá cerca de 160, o que bate
  com os "150+ modelos" do site.

**MOD (9):**

| Modelo | Parâmetros (padrão) |
|---|---|
| Chorus | Speed 3 · Depth 50 · Mix 50 |
| Phaser | Speed 2 · ParamA 50 · ParamB 50 · Fb 50 |
| Tremolo | Speed 39 · Depth 50 · Level 50 |
| Flanger | Speed 2 · Depth 50 · Fb 50 · Mix 50 |
| Vibrato | Speed 8 · Depth 5 |
| Univibe | Speed 9 · Depth 50 · Mix 50 |
| Autofilter | Speed 3 · Min 30 · Max 30 · Mix 90 · Fb 60 |
| Wah-Wah (auto) | Speed 25 · Q 50 · Mix 80 · Width 25 · Level 50 |
| Sense-Wah (envelope) | Sense 50 · Attack 75 · Q 50 · fPeak 50 · Mix 100 · Width 50 |

**DLY (5):**

| Modelo | Parâmetros (padrão) |
|---|---|
| Analog | Time 43 · Fb 20 · Mix 12 · Phaser 0 · Pitch 0 |
| Duck | Time 66 · Fb 40 · Mix 50 · Unpack 50 · Speed 50 · Depth 50 |
| dTape | Time 51 · Fb 14 · Mix 15 · Grit 5 · Speed 50 · Depth 50 |
| Dual | Time 64 · Fb 30 · Mix 50 · T-Mode 7 · Speed 50 · Depth 50 |
| Lofi | Time 58 · Fb 25 · Mix 15 · Grit 5 · Speed 50 · Depth 50 |

**REV (6):**

| Modelo | Parâmetros (padrão) |
|---|---|
| Room | Decay 40 · Mix 13 · HPass 80 · LPass 80 · Depth 40 |
| Hall | Decay 40 · Mix 13 · HPass 80 · LPass 80 · Depth 40 |
| Swell | Decay 40 · Mix 30 · HPass 60 · LPass 60 · RiseT 50 |
| Spring | Decay 40 · Mix 13 · HPass 80 · LPass 80 · Combs 40 |
| Shimmer | Decay 75 · Mix 25 · Tone 75 · Pitch 100 · Amt 80 |
| Cloud | Decay 40 · Mix 30 · HPass 60 · LPass 60 · Diff 50 |

**EXT (6), o módulo do pedal de expressão:**

| Modelo | Parâmetros (padrão) |
|---|---|
| VOL | VOL 100 |
| X-Wah | POS |
| Funk-Wah | POS |
| Slide-Wah | POS |
| Cry-Wah | POS |
| Whammy | Bend 50 · Mode 0 (MBody / Oct1 / Oct2) |

`POS` é a posição do pedal de expressão (PE4). As faixas mínimas e máximas de cada parâmetro não foram extraídas; os padrões
sugerem escala de 0 a 100, e `T-Mode`, `Type` e `Mode` são seletores.

### 9.3 Onde ficam as tabelas (para quem for mexer)

- Cada efeito é uma estrutura com ponteiros para si mesma. Com `R` = ponteiro do nome:
  - `R+0x04 → R+0x28` aponta para o bloco de parâmetros: `+0x28` número de parâmetros, `+0x30` lista de nomes, `+0x34` padrões em u16;
  - `R+0x18 → R+0x40` aponta para as funções do efeito.
  - Registros de 0x60–0x64 bytes entre 0x180B4C4C e 0x180B5B34.
- A série MW usa registros de 0x28 bytes em 0x180C8C54.
- Ordem de exibição: listas em 0x180B4F28 (MOD, DLY, REV, EXT) e 0x180C5380 (FX). Tabela dos módulos em 0x180B4BBC.

## 10. Presets

- **120 presets**, chamados de **01A a 40C** (40 bancos × A, B, C): banco = n/3 + 1, letra = "ABC"[n % 3]. São os mesmos do
  Program Change 0–119. A cor do rótulo vem de uma paleta de 20 cores (n % 20).
- **142 bytes (0x8E) por preset.**
  - Na memória, os 120 ficam em sequência em 0x180F8B40 (17.040 bytes), seguidos da marca `PATCHEND`.
  - O preset em edição fica em 0x1830AD74.
- Funções:
  - trocar dois presets de lugar ("Swap to"): `FUN_1805AA18`;
  - carregar: `FUN_18044268`, com validação em `FUN_18043DB0` e `FUN_18043DCA`;
  - preset padrão (usado quando o salvo é inválido): `FUN_18044088`;
  - migração das versões NGD1–NGD5 para NGD6: `FUN_1804414A`.

| Offset | Tamanho | Campo | Regra conferida pelo firmware |
|---|---|---|---|
| 0x00 | 2 | valor de 16 bits, significado não identificado | ≥ 100 |
| 0x02–0x08 | 7 × 1 | ordem da cadeia | 0–6, sem repetir |
| 0x09–0x0F | 7 × 1 | liga/desliga de cada módulo | 0 ou 1 |
| 0x10–0x16 | 7 × 1 | modelo de cada módulo | menor que o nº de modelos; AMP/CAB abaixo de 60, 0xFF = vazio |
| 0x17 | 1 | alinhamento | — |
| 0x18–0x6B | 7 × 12 | parâmetros: até 6 valores de 16 bits por módulo | 0–100 (alguns 0–1) |
| 0x6C | 1 | opção liga/desliga, não identificada | 0 ou 1 |
| 0x6E | 1 | parâmetro do EXT comandado pelo pedal | menor que o nº de parâmetros; no Whammy, só 0 |
| 0x70 | 2 | INFERÊNCIA: mínimo do pedal (padrão 0) | 0–100 |
| 0x72 | 2 | INFERÊNCIA: máximo do pedal (padrão 100) | 0–100 |
| 0x74–0x77 | 4 | versão do formato, `NGD6` | NGD1–NGD6 |
| 0x78–0x8D | 22 | não documentado | — |

- Índice dos módulos: 0 FX, 1 AMP, 2 MOD, 3 DLY, 4 REV, 5 CAB, 6 EXT.
- O parâmetro *k* do módulo *m* fica em 0x18 + 12·*m* + 2·*k*, na ordem do catálogo.
- Preset padrão: cadeia na ordem 0–6, padrões do catálogo, 0x70 = 0, 0x72 = 100, versão `NGD6`.

## 11. Ferramentas e método

- **Decifrador próprio** do app (`kpt_decrypt.py`, área do app 0x6000) e da área de boot (`boot_decrypt.py`). Todos os CRCs da área de boot batem.
- **Ghidra 11.4.3 + JDK 21** com o módulo pi32v2 (ghidra-jieli, com o patch do mvave-re).
  - O Ghidra 12.2 com JDK 25 falhou no Windows (erro OSGi/Felix) e foi descartado.
- **Scripts próprios do Ghidra**:
  - `DisRange.java` força a desmontagem de faixas que a análise automática não pega (interrupções, tabelas) e imprime o pseudo-C;
  - `SeedAt.java` e `PreKptUboot.java` servem para o bootloader.
- **Cabeçalhos oficiais do SDK AC792N** (`WL83.h`, `gpio.h`, `adc_api.h`, no Gitee da JieLi). Deles saem os endereços dos periféricos,
  os códigos da crossbar (`gpio_function_t`) e os canais do ADC.
- **Peculiaridade do módulo pi32v2.** Na forma de 4 bytes da leitura com deslocamento (por exemplo `lb.z r6,[r6 + 0x100]`), o
  deslocamento aparece 16 vezes maior que o real. Nos presets, `+0x100`, `+0x101` e `+0x105` são, na verdade, 0x10, 0x11 e 0x15.
  Confira antes de confiar em deslocamentos dessa forma.

## 12. O que está em aberto

- **Exige o pedal ou foto da placa:**
  - modelo do codec;
  - confirmação física dos botões 1–9;
  - backup completo da flash;
  - versão V17 na tela ABOUT;
  - lista de amplificadores e IRs de fábrica (partição USR).
- **Só pelo firmware, ainda não feito:**
  - faixas mínima e máxima dos parâmetros;
  - significado dos CC 20–27 e de alguns campos do preset;
  - em que lugar da flash os presets são gravados;
  - motor de efeitos (DSP).
- **Fora do escopo** (interrompidos por filtro de segurança): protocolo de comandos do modo recovery por USB; 22 bytes finais do preset.

## 13. Correções em relação a análises anteriores

- "Falta um dicionário LZ4 para abrir o app": **errado**. Não há dicionário, e o app nem é comprimido; o que havia era cifra.
- "Os .fwsc são dumps do pedal": **errado**. São os arquivos de atualização públicos.
- "Botões e footswitches estão na PORTC": **errado**. A lista da PORTC era a dos pinos de despertar do chip; os controles estão em PA, PB e PE.
- "PB2 é a luz de fundo da tela": **errado**. É a linha de dados dos LEDs.
- "Tela por I2C, 3,5 polegadas, 480×320" (herdado do MK-300): **não vale para o KPT**. A tela é SPI, ST7789, com área de 240×240.
- "0xFC3A00 é I2C" (rótulo do OpenMK300): **errado** pelo SDK; o I2C fica em 0xFC2000–0xFC2200.
- "Áudio pelos conversores internos": **errado** para o KPT. O áudio usa um codec externo por I2S.
- Na tabela de hashes do handoff antigo, os valores da V15 e da V17 estavam trocados entre as linhas.

## 14. Projetos relacionados

- **mvave-re** (unlikelytheorist): engenharia reversa do Tank-G e do Tank Pro; documentou a cifra e o patch do pi32v2.
  https://github.com/unlikelytheorist/mvave-re
- **OpenMK300** (webadrianok12): firmware, DSP e editor web abertos para o MK-300, primo quase idêntico do KPT.
  https://github.com/webadrianok12/OpenMK300
- **Lumen OS para Tank Pro** (28spawn): firmware alternativo para o mesmo chip; licença PolyForm Strict, sem código-fonte.
  https://github.com/28spawn/lumen-tank-pro
- **UltraRig** (manuaguirre9): firmware alternativo para a linha Tank com o chip anterior (AC791N); o AC792N está só nos planos.
  https://github.com/manuaguirre9/ultrarig
