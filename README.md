## MotorModbus — Interface gráfica para controle de motor via LinkerWX

Projeto para ESP32‑S3 com display RGB 800×480 (ESP32‑8048S070) e touch GT911, que atua como IHM para um inversor de frequência.  
O firmware se conecta ao servidor LinkerWX via TCP, recebe telemetria do inversor e envia comandos de START/STOP/REVERSE/EMERGENCY e setpoint de frequência.

### Visão geral do funcionamento

- **Hardware alvo**
  - **MCU**: ESP32‑S3 (placa com display RGB integrado ESP32‑8048S070).
  - **Display**: painel RGB 800×480, dirigido por `Arduino_ESP32RGBPanel` + `Arduino_RGB_Display`.
  - **Touch**: controlador capacitivo GT911 (I2C).
- **Comunicação**
  - **WiFi**: conexão na rede local usando `ssid` e `password` definidos em `main.cpp`.
  - **Servidor LinkerWX**: comunicação TCP com IP/porta configurados em `main.cpp` (`serverIP`, `serverPort`).
  - **Identificação**: o display é o dispositivo **grupo 1, ID 2** (`DEVICE_ID`, `GRUPO`, `TOKEN`); comandos são enviados ao inversor **grupo 1, ID 1**.
- **Funções principais**
  - Exibição de **telemetria do motor** (frequência, RPM, tensão DC, tensão de saída, corrente, etc.).
  - Controle **manual** do setpoint via slider.
  - Duas **rotinas programadas** (Prog 1 e Prog 2) com tempos e limites ajustáveis.

### Arquitetura do código

O código principal está em `src/main.cpp` e é estruturado em blocos:

- **Configuração de hardware**: parâmetros de display, touch, pinos e orientação.
- **Configuração de rede e protocolo**: WiFi, `WiFiClient`, instância de `LinkerWX`, IDs, token e chave de criptografia.
- **Estrutura de telemetria (`MotorData`)**: contém todos os campos que chegam do inversor (fa, fs, rpm, vdc, vs, i, etc.) e um flag `fresh` indicando dados novos.
- **Widgets gráficos (`DisplayFK`)**:
  - `GaugeSuper` para RPM.
  - `HSlider` para controle manual e setpoints das rotinas.
  - `Label` para textos/valores numéricos.
  - `LineChart` para histórico de RPM.
  - `NumberBox` para parametrizar tempos e limites (startDelay, runTime, stopTime, freqMax, rpmMax).
  - `TextButton` para comandos de controle e navegação.
  - `VAnalog` para barras verticais de tensão/corrente.
  - `Image` para botões de retorno entre telas.
- **Máquina de estados das rotinas programadas**:
  - Estados: `PROG_IDLE`, `PROG_WAITING`, `PROG_RUNNING`, `PROG_STOPPED`.
  - Controlada pelas funções `progStart`, `progStop` e `progRoutine`.
- **Fila de comandos para o motor**:
  - `QueueHandle_t xCmdQueue` armazena comandos como texto.
  - `sendCommandToMotor()` apenas enfileira o comando.
  - `flushCommandQueue()` monta o payload LinkerWX e envia pela conexão TCP.

### Fluxo de execução (`setup` e `loop`)

- **`setup()`**
  - Inicializa a serial.
  - Cria a fila de comandos (`xCmdQueue`).
  - Configura o barramento RGB e inicializa o display.
  - Liga o backlight (`DISP_LED`).
  - Executa `linker.setup(DEVICE_ID, GRUPO, TOKEN)`, define chave de criptografia e registra todos os callbacks (`onSRV`, `onRECV`, `onERR`, `onDEST`, `onError`, `onRECVOk`).
  - Configura o `DisplayFK`, calibra o touch GT911 e habilita o log de toques.
  - Chama `loadWidgets()` para configurar e registrar todos os widgets.
  - Carrega a tela principal (`screen0`) e cria a task de desenho/touch (`myDisplay.createTask(false, 3)`).
  - Ajusta os níveis de log para os módulos de LinkerWX e telemetria.

- **`loop()`**
  - Garante que o WiFi esteja conectado (`conectarWiFi()`).
  - A cada 1 s:
    - Se **nenhuma rotina programada** está ativa (`!progActive`) e o valor do slider manual mudou, o novo setpoint é enviado ao motor (`sendCommandToMotor` com valor numérico).
  - Executa a lógica das rotinas programadas (`progRoutine()`).
  - Mantém a conectividade com o servidor:
    - `checkReconnectServer()` reconecta e reenvia o registro se necessário.
    - `sendKeepAliveCommand()` envia pacotes keep‑alive LinkerWX.
    - `readReceivedData()` lê bytes do socket e entrega ao parser `linker.receiveData()`.
  - `flushCommandQueue()` envia um comando pendente da fila (se houver).
  - Atualiza os widgets se houver telemetria nova (`motorData.fresh == true`):
    - Atualiza gauge de RPM, labels de frequência, gráficos de linha e barras analógicas.
    - Limpa o flag `fresh`.
  - Aguarda 50 ms ao final do loop.

### Telas e interface de usuário

- **Tela 0 — Painel principal (`screen0`)**
  - Gauge de **RPM**.
  - Barras verticais de **tensão DC**, **tensão de saída** e **corrente**.
  - Labels de **frequência atual** (`valuefact`) e **frequência setada** (`valuefset`).
  - Slider horizontal `slidergeral` para controle manual de velocidade.
  - Gráfico de linha com histórico de RPM.
  - Botões:
    - `START`, `STOP`, `REVERSE`, `EMERGENCY` (comandos diretos ao motor).
    - `PROG 1` e `PROG 2` para navegar às telas de programação.

- **Tela 1 — Prog 1 (`screen1`)**
  - `NumberBox` para:
    - `pg1starttime` (tempo para iniciar),
    - `pg1runtime` (tempo ligado),
    - `pg1endtime` (tempo parado),
    - `pg1freqmax` (frequência máxima),
    - `pg1rpmmax` (RPM máximo).
  - Slider `sliderprg1` define a porcentagem do RPM máximo.
  - Labels para exibir o **RPM alvo** e a **porcentagem de slider**.
  - Gráfico de RPM e botões:
    - `PROG 1` para iniciar a rotina programada 1.
    - `STOP` para interromper a rotina.
  - Botão de imagem `ipg1back` para voltar à tela principal.

- **Tela 2 — Prog 2 (`screen2`)**
  - Estrutura similar à Prog 1, com seu próprio conjunto de `NumberBox` e slider.
  - Permite uma segunda rotina programada independente (outros tempos e limites).
  - Botão `ipg2back` para voltar à tela principal.

### Rotinas programadas (Prog 1 / Prog 2)

- **Configuração**
  - Cada rotina utiliza seus próprios `NumberBox` para definir:
    - **startDelay**: tempo até ligar o motor.
    - **runTime**: tempo com o motor ligado.
    - **stopTime**: tempo com o motor parado antes de religar.
    - **freqMax / rpmMax**: limites máximos para o cálculo do setpoint.
  - Os valores são armazenados em `ProgConfig progCfg` e o programa ativo é indicado por `currentProg`.

- **Execução**
  - `progStart(progNum)`:
    - Carrega os parâmetros (conforme Prog 1 ou 2).
    - Coloca o estado em `PROG_WAITING` e marca `progActive = true`.
  - `progRoutine()`:
    - **WAITING**: após `startDelay`, envia o setpoint calculado pelo slider da rotina ativa e depois o comando `START`.
    - **RUNNING**: após `runTime`, envia `STOP` e muda para `PROG_STOPPED`.
    - **STOPPED**: após `stopTime`, envia novamente o setpoint e `START`, voltando para `PROG_RUNNING` (ciclo).
  - `progStop()`:
    - Interrompe a rotina, envia `STOP` e volta para `PROG_IDLE`.

### Telemetria do motor

- As mensagens recebidas do LinkerWX chegam ao callback `onRECV`, que repassa o payload para `parseTelemetry(String dados)`.
- O formato esperado é:
  - `"chave=valor;chave=valor;..."`.
- Chaves tratadas em `MotorData`:
  - `fa`, `fs`, `v`, `rpm`, `tq`, `p`, `vdc`, `vs`, `i`, `tm`, `a1`, `a2`, `a3`, `edo`, `er`, `tl`, `tr`, `cf`, `if`.
- Após o parse:
  - Os campos de `motorData` são atualizados.
  - `motorData.fresh` recebe `true`.
  - Logs detalhados são enviados via `ESP_LOGI` para depuração.

### Envio de comandos ao motor

- **Interface de alto nível**
  - Botões e rotinas chamam `sendCommandToMotor(const char* cmd)` passando:
    - Comandos de texto (`"START"`, `"STOP"`, `"REVERSE"`, `"EMERGENCY"`).
    - Valores numéricos (porcentagem do slider) convertidos para string.
- **Fila de comandos**
  - `sendCommandToMotor` apenas copia o texto para `CmdQueueItem` e insere na fila `xCmdQueue`.
  - `flushCommandQueue()` consome um item por vez:
    - Verifica se a conexão está ativa e se o dispositivo está registrado.
    - Para valores numéricos, descarta valores `<= 0`.
    - Monta o payload como `"cmd=<texto>"` e envia usando `linker.getCommandSendToBytes(...)` e `client.write(...)`.

### Configuração necessária para uso

- **Ajustar credenciais de rede e servidor**
  - Em `main.cpp`:
    - `ssid` e `password`: rede WiFi onde o ESP32‑S3 irá se conectar.
    - `serverIP` e `serverPort`: IP/porta do servidor LinkerWX.
    - `DEVICE_ID`, `GRUPO`, `TOKEN`: identificação fornecida pelo sistema LinkerWX.
    - `TARGET_MOTOR_GROUP` e `TARGET_MOTOR_ID`: destino dos comandos (inversor).

- **Compilação e gravação**
  - Projeto baseado em **PlatformIO** (arquivo `platformio.ini` na raiz).
  - Fluxo típico:
    - Compilar e fazer upload do firmware para a placa alvo usando as tasks padrão do PlatformIO (IDE ou CLI).
  - Não há passo‑a‑passo detalhado de criação do projeto aqui; o foco é apenas na **documentação do funcionamento**.

### Logs e depuração

- O projeto utiliza tanto `Serial.println` quanto `ESP_LOGx` para:
  - Eventos de conexão e registro no LinkerWX.
  - Recebimento de telemetria.
  - Envio de comandos ao motor.
  - Transições da máquina de estados das rotinas.
- Para acompanhar:
  - Abra o monitor serial na mesma porta da placa ESP32‑S3 e ajuste o baudrate para **115200**.