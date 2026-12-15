# Contexto do projeto — Battery Anomaly Detection Framework (AOSP)

## 1. Objetivo do projeto

Estou desenvolvendo uma funcionalidade nativa do Android para detectar anomalias no consumo de bateria utilizando inteligência artificial.

O objetivo é integrar essa funcionalidade diretamente ao AOSP, inicialmente sem desenvolver um aplicativo independente. A solução deverá funcionar como um recurso nativo do sistema operacional, semelhante à integração de funcionalidades proprietárias da Samsung, como a Pasta Segura, considerando a experiência do usuário e não necessariamente sua arquitetura interna.

O sistema deverá:

- Coletar informações do dispositivo continuamente.
- Monitorar o consumo energético.
- Executar localmente um modelo de IA fornecido por outra equipe.
- Estimar o consumo esperado considerando o contexto do dispositivo.
- Comparar o consumo esperado com o consumo real.
- Realizar uma calibração específica para cada dispositivo.
- Detectar anomalias persistentes.
- Notificar o usuário utilizando notificações nativas do Android.
- Permitir habilitar e desabilitar o monitoramento.
- Futuramente, disponibilizar um botão nas configurações rápidas do SystemUI e uma seção nas configurações do Android.

Não pretendo modificar o kernel inicialmente. O desenvolvimento está concentrado no Android Framework, especialmente no SystemServer.

## 2. Ambiente de desenvolvimento

- Sistema de desenvolvimento: Ubuntu 22.04.5 LTS.
- Código-fonte: AOSP Android 14.
- API Level: 34.
- Build ID: UQ1A.240205.004.B1.
- Arquitetura: x86_64.
- Build variant: userdebug.
- Target: sdk_phone_x86_64-userdebug.
- Linguagem: Java.
- Sistema de compilação: Soong/Ninja.
- Dispositivo atual de testes: Android Emulator.
- Dispositivo físico previsto para validação: Motorola Moto G100.
- Capacidade nominal de referência da bateria: 5000 mAh.
- ADB funcionando.
- Acesso root disponível.
- Não utilizaremos bibliotecas externas de inteligência artificial.

Diretório raiz do AOSP:

`/home/devtitans-2/aosp`

Diretório de saída da compilação:

`/home/devtitans-2/aosp/out/target/product/emulator_x86_64`

Configuração do ambiente:

```bash
cd ~/aosp
source build/envsetup.sh
lunch sdk_phone_x86_64-userdebug
```

Compilação completa:

```bash
m
```

Compilação dos serviços:

```bash
m services
```

Inicialização do emulador:

```bash
emulator -sysdir "$ANDROID_PRODUCT_OUT" -no-snapshot
```

## 3. Problemas anteriores já resolvidos

Inicialmente, compilei utilizando o target:

```bash
lunch aosp_x86_64-userdebug
```

Esse target gerou imagens em:

`out/target/product/generic_x86_64/`

Entretanto, não gerou todas as imagens necessárias para executar o emulador, causando um erro relacionado à ausência de userdata-qemu.img.

O problema foi resolvido utilizando:

```bash
lunch sdk_phone_x86_64-userdebug
m
```

A compilação completa foi concluída com sucesso. As imagens system.img, system-qemu.img e demais imagens foram atualizadas.

O emulador iniciou corretamente e o novo serviço foi executado.

Não utilizar novamente o target aosp_x86_64-userdebug para este ambiente de testes.

## 4. Arquitetura escolhida

A arquitetura planejada possui três componentes principais:

### Android Framework

Responsável por:

- Coleta de dados.
- Agendamento das leituras.
- Processamento dos dados.
- Execução do modelo de IA.
- Calibração.
- Detecção de anomalias.
- Persistência dos resultados.
- Emissão de notificações.

### SystemUI

O tile Coleta de bateria controla o agendamento no Framework e mostra o estado ligado ou desligado. A apresentação dos estados do detector e a comunicação via Binder ficam para etapas posteriores.

### Settings

Implementação futura responsável por:

- Configuração do detector.
- Visualização do estado.
- Histórico de anomalias.
- Informações sobre consumo esperado e real.

A comunicação entre componentes poderá ser realizada por Binder IPC e AIDL.

Inicialmente, não haverá APK independente, Activity ou aplicativo no launcher.

A prioridade atual é entregar dados coletados pelo AOSP para treinar o modelo. O serviço no Framework registra janelas em CSV de acordo com o contrato 1.1 do pacote `backlog/detector-bateria-v0.1/`. O APK privilegiado previsto no contrato fica para uma implementação futura.

## 5. Implementação do serviço

Foi criado um SystemService chamado BatteryAnomalyService.

Diretório:

`frameworks/base/services/core/java/com/android/server/batteryanomaly/`

Arquivo:

`BatteryAnomalyService.java`

O serviço inicia ao concluir o boot e mantém a coleta em uma HandlerThread com prioridade de segundo plano. O ContextCollector lê as 12 features do contexto do usuário ativo. O BatteryCollector lê corrente, contador de carga, nível, estado de carregamento, temperatura e tensão. O WindowAggregator reúne as leituras em janelas e o RawLog grava as janelas em CSV.

A primeira leitura de cada boot com a coleta ativa aparece também no Logcat. O serviço usa AlarmManager com ELAPSED_REALTIME para agendar as leituras e reavalia o intervalo ao receber eventos de tela ligada ou desligada.

## 6. Registro no SystemServer

Arquivo modificado:

`frameworks/base/services/java/com/android/server/SystemServer.java`

Import adicionado:

```java
import com.android.server.batteryanomaly.BatteryAnomalyService;
```

Registro do serviço dentro de startOtherServices():

```java
t.traceBegin("StartBatteryAnomalyService");

mSystemServiceManager.startService(
        BatteryAnomalyService.class
);

t.traceEnd();
```

O serviço foi compilado e executado corretamente.

## 7. Resultado real da validação

Comando:

```bash
adb logcat -b all -v time -s BatteryAnomalyService
```

Saída obtida:

```text
I/BatteryAnomalyService(521): Constructor called
I/BatteryAnomalyService(521): Battery Anomaly Service started
I/BatteryAnomalyService(521): Android boot completed
I/BatteryAnomalyService(521): Current (uA): 900000
I/BatteryAnomalyService(521): Charge counter (uAh): 10000
I/BatteryAnomalyService(521): Battery level (%): 100
I/BatteryAnomalyService(521): Screen on: true
I/BatteryAnomalyService(521): Power saver: false
```

Portanto, já está comprovado que:

- O AOSP personalizado compila.
- O SystemServer inicializa nosso serviço.
- O serviço recebe as fases de inicialização.
- O serviço consegue acessar BatteryManager.
- O serviço consegue acessar PowerManager.
- Os dados são disponibilizados pelo Logcat.
- Nenhum APK independente é necessário para a coleta inicial.

Os valores de bateria do emulador são simulados e não devem ser utilizados para validar o consumo físico real.

## 8. Documentação fornecida pelo time de IA

O time de IA forneceu documentos e arquivos de referência, incluindo:

- CONTRATO.md.
- model_config.json.
- Arquivos CSV de vetores de teste.
- Roteiro de testes no Motorola G100.

O código deve seguir as especificações desses arquivos.

Antes de implementar definitivamente o modelo, consultar os arquivos originais disponíveis no repositório e utilizar seus valores como fonte de verdade.

As especificações abaixo foram recuperadas das discussões anteriores e precisam ser conferidas com os arquivos originais caso exista alguma divergência.

## 9. Features exigidas pelo modelo de IA

O modelo utiliza 12 features, na seguinte ordem:

| Feature | Descrição | Interface Android |
|---|---|---|
| screen_on | Estado interativo da tela | PowerManager.isInteractive() |
| brightness_auto | Brilho automático habilitado | Settings.System.SCREEN_BRIGHTNESS_MODE |
| brightness_norm | Brilho normalizado | Settings.System.SCREEN_BRIGHTNESS |
| net_wifi | Rede Wi-Fi ativa | ConnectivityManager / TRANSPORT_WIFI |
| net_mobile | Rede móvel ativa | ConnectivityManager / TRANSPORT_CELLULAR |
| wifi_rssi_dbm | Intensidade do sinal Wi-Fi | WifiManager / WifiInfo.getRssi() |
| mobile_data_active | Atividade de dados móveis | TelephonyManager.getDataActivity() |
| bluetooth_on | Bluetooth habilitado | Settings.Global / bluetooth_on |
| location_on | Localização habilitada | LocationManager.isLocationEnabled() |
| power_saver_on | Economia de energia habilitada | PowerManager.isPowerSaveMode() |
| hour_sin | Representação cíclica do horário | Math.sin() |
| hour_cos | Representação cíclica do horário | Math.cos() |

Regras:

- Variáveis booleanas devem ser representadas por 0.0 ou 1.0.
- brightness_norm deve ser normalizado dividindo o valor por 255.0 e limitado ao intervalo [0, 1].
- Quando o brilho automático estiver habilitado, a coleta deve preservar o valor bruto, mas a vetorização deverá aplicar o valor padrão previsto no modelo.
- RSSI deve ser limitado ao intervalo entre -100 e -30 dBm.
- Quando o Wi-Fi não estiver disponível, utilizar o valor padrão previsto no contrato.
- net_wifi e net_mobile representam o transporte da rede ativa, não simplesmente o estado de habilitação das interfaces.
- mobile_data_active segue a definição estabelecida no contrato, considerando o retorno de TelephonyManager.getDataActivity().
- A ordem das features deve ser determinada explicitamente pelo JSON do modelo.

Cálculo das features de horário:

```java
double hour = hourOfDay
        + minute / 60.0
        + second / 3600.0;

double angle = 2.0 * Math.PI * hour / 24.0;

double hourSin = Math.sin(angle);
double hourCos = Math.cos(angle);
```

O ContextCollector foi implementado e as 12 features apareceram no Logcat do emulador. O CSV usa os mesmos nomes e a mesma ordem do model_config.json. Brilho indisponível fica como célula vazia no CSV.

## 10. Dados físicos e diagnósticos da bateria

Além das features utilizadas diretamente pelo modelo, precisamos coletar:

| Dado | Unidade |
|---|---|
| current_now | µA |
| charge_counter | µAh |
| battery_level | % |
| charging | Booleano |
| temperature_c | °C |
| voltage_mv | mV |
| cpu_awake_frac | Fração de tempo acordado |

Os três primeiros já foram validados no emulador. O BatteryCollector trata Long.MIN_VALUE como ausência e usa o último ACTION_BATTERY_CHANGED para ler estado de carregamento, temperatura e tensão. A temperatura é convertida de décimos de grau para °C. A fração acordada em cada janela usa a diferença de uptime dividida pela diferença de elapsedRealtime entre a primeira e a última amostra.

Interfaces disponíveis:

```java
BatteryManager.BATTERY_PROPERTY_CURRENT_NOW
BatteryManager.BATTERY_PROPERTY_CHARGE_COUNTER
BatteryManager.BATTERY_PROPERTY_CAPACITY
BatteryManager.isCharging()
Intent.ACTION_BATTERY_CHANGED
BatteryManager.EXTRA_TEMPERATURE
BatteryManager.EXTRA_VOLTAGE
```

Também utilizar SystemClock.elapsedRealtime() e SystemClock.uptimeMillis() para avaliar intervalos e tempo acordado, conforme a definição de diagnóstico do contrato.

Propriedades indisponíveis retornadas por getLongProperty() devem ser tratadas corretamente, incluindo Long.MIN_VALUE.

Não converter silenciosamente valores indisponíveis em zero.

## 11. Modelo de inteligência artificial

O modelo fornecido pelo time de IA é uma regressão linear robusta, treinada utilizando HuberRegressor.

Versão discutida:

`v0-2026-12-02`

O modelo estima a descarga esperada da bateria em percentual por hora (%/h).

A inferência consiste em:

```text
expected = intercept + sum(feature[i] * coefficient[i])
```

O resultado deve ser limitado ao intervalo definido no model_config.json.

Parâmetros conhecidos da versão discutida:

```text
intercept = 1.009985590347318

clip_min = 0
clip_max = 60

coefficients = [
    7.919670073360079,
   -0.30136246284383966,
   -0.09056914313700286,
    1.7886927181166625,
    2.7371482352341623,
   -0.003952253842818949,
    0.7542371577508266,
    0.09588399980149899,
   -0.06728271881077083,
   -0.04216321483129404,
   -0.6217912360740571,
    0.07661205466848262
]
```

Valores padrão conhecidos:

```text
brightness_norm = 0.3215686274509804
wifi_rssi_dbm = -100
```

Não hardcodar os coeficientes na implementação definitiva. Carregar os parâmetros diretamente do model_config.json.

A inferência deverá ser executada em Java, sem Python, TensorFlow ou bibliotecas externas.

O treinamento do modelo não será realizado pelo serviço Android. O time de IA é responsável pelo treinamento e fornecimento dos parâmetros.

Implementar testes de paridade utilizando os vetores fornecidos pelo time de IA, com a tolerância estabelecida no contrato, discutida como 1e-6.

## 12. Medição da descarga real

A descarga real também deverá ser representada em percentual por hora.

A prioridade das fontes é:

1. Diferença do charge_counter.
2. Corrente média medida por current_now.
3. Diferença do nível percentual da bateria.

### Charge counter

```text
delta_charge_uah = charge_start_uah - charge_end_uah

elapsed_hours = elapsed_ms / 3600000.0

discharge_pct_h =
    (delta_charge_uah / (capacity_mah * 1000.0))
    * 100.0
    / elapsed_hours
```

### Corrente média

```text
discharge_pct_h =
    (average_discharge_current_ua / 1000.0)
    / capacity_mah
    * 100.0
```

Validar o sinal da corrente no dispositivo físico antes de definir a normalização.

### Nível percentual

```text
discharge_pct_h =
    (battery_level_start - battery_level_end)
    / elapsed_hours
```

As janelas inválidas, incluindo períodos de carregamento, dados insuficientes ou intervalos temporais inadequados, deverão ser descartadas conforme o contrato.

A capacidade de referência discutida para o G100 é 5000 mAh.

## 13. Coleta periódica e agregação

Parâmetros discutidos com base no model_config.json:

```text
window_duration = 300 segundos
screen_on_sampling = 60 segundos
screen_off_sampling = 300 segundos
minimum_readings_per_window = 3
```

Existe uma inconsistência nesses parâmetros: uma janela de 300 segundos, com leituras a cada 300 segundos, não consegue obter três amostras distintas durante o período de tela desligada.

Não modificar silenciosamente esses parâmetros. A estratégia precisa ser alinhada com o time de IA.

A coleta usa uma HandlerThread e alarmes ELAPSED_REALTIME que aguardam o dispositivo acordar. Os intervalos e o tamanho da janela são carregados do JSON na imagem. Mudanças no estado da tela reavaliam o próximo horário, e uma leitura no limite da janela serve de referência para a janela seguinte.

O CSV registra janelas com amostras insuficientes como inválidas. Janelas com carregamento, estado de carregamento desconhecido ou duração acima de 110% do configurado também são inválidas. O Teste B deve confirmar o uso provisório da magnitude da corrente em janelas sem carregamento. A meta de impacto inferior a 1% de bateria por dia ainda precisa ser medida no G100.

## 14. Calibração e detecção de anomalias

O modelo não retorna diretamente uma classificação de anomalia. Ele retorna a descarga esperada.

O detector deverá comparar:

```text
residual = measured_discharge - expected_discharge
```

A calibração deverá ser separada em dois contextos:

- Tela predominantemente ligada.
- Tela predominantemente desligada.

Parâmetros discutidos:

```text
minimum_calibration_windows_per_context = 30
minimum_standard_deviation = 0.5
anomaly_threshold_k = 3
consecutive_anomalous_windows = 2
notification_cooldown_minutes = 60
```

Cálculo:

```text
z_score =
    (residual - calibration_mean)
    / max(calibration_std, minimum_standard_deviation)
```

Considerar anomalia quando o z-score ultrapassar o limiar estabelecido, respeitando a quantidade de janelas consecutivas e o cooldown.

A calibração deve ser persistida para evitar perder os parâmetros após uma reinicialização do Android.

## 15. Organização planejada do código

```text
frameworks/base/services/core/java/com/android/server/
└── batteryanomaly/
    ├── BatteryAnomalyService.java
    ├── BatteryAnomalyShellCommand.java
    ├── ContextCollector.java
    ├── BatteryCollector.java
    ├── DischargeMeter.java
    ├── WindowAggregator.java
    ├── BatteryModel.java
    ├── Calibrator.java
    ├── AnomalyDetector.java
    ├── RawLog.java
    └── AlertNotifier.java
```

Responsabilidades:

- BatteryAnomalyService: gerenciamento do serviço e coordenação dos módulos.
- ContextCollector: aquisição das 12 features.
- BatteryCollector: aquisição dos dados físicos e diagnósticos.
- DischargeMeter: cálculo da descarga real.
- WindowAggregator: agregação temporal das leituras.
- BatteryModel: carregamento do JSON, vetorização e inferência.
- Calibrator: cálculo dos parâmetros estatísticos.
- AnomalyDetector: classificação de anomalias.
- RawLog: persistência dos dados.
- AlertNotifier: emissão de notificações.
- BatteryAnomalyShellCommand: interface de depuração e controle pelo ADB.

Evitar concentrar toda a implementação dentro do BatteryAnomalyService.

## 16. Persistência dos arquivos

O `prebuilt_etc` no pacote v0.1 instala `/system/etc/battery_anomaly/model_config.json`. O módulo `services` declara essa dependência de instalação. O serviço usa o JSON para carregar o modelo e os parâmetros da coleta. Se o arquivo faltar ou estiver inválido, o serviço registra `Battery monitoring unavailable` e mantém a coleta desligada.

O CSV por janela fica em `/data/system/battery_anomaly/raw_log.csv`, com os campos da seção 8 do contrato 1.1. A retenção de 30 dias é aplicada na primeira gravação de cada dia. A versão do modelo é registrada no CSV. Janelas válidas recebem a previsão e o resíduo, e as colunas de z-score e alerta ficam vazias até a implementação da calibração e detecção.

Para extrair o CSV em uma build userdebug:

```bash
adb root
adb wait-for-device
adb pull /data/system/battery_anomaly/raw_log.csv .
```

O CSV de amostras individuais da versão anterior permanece em `/data/system/batteryanomaly/`.

## 17. Interface Binder e comandos ADB

O BatteryAnomalyService atual ainda não publica uma interface Binder.

Futuramente, implementar:

```java
publishBinderService("battery_anomaly", ...);
```

Comandos desejados:

```bash
adb shell dumpsys battery_anomaly

adb shell cmd battery_anomaly status

adb shell cmd battery_anomaly enable

adb shell cmd battery_anomaly disable

adb shell cmd battery_anomaly collect

adb shell cmd battery_anomaly test-notification
```

Esses comandos ainda não existem.

Será necessário implementar:

- Binder.
- ShellCommand.
- dump().
- Verificação das permissões dos chamadores.
- Políticas SELinux.
- Interface AIDL quando necessário para comunicação com outros processos.

Não desabilitar o SELinux como solução definitiva.

## 18. Notificações nativas

Quando uma anomalia persistente for detectada, o serviço deverá emitir uma notificação utilizando a infraestrutura existente do Android.

Avaliar o uso de:

```java
NotificationManager
NotificationChannel
Notification.Builder
```

Exemplo de título:

"Consumo de bateria acima do normal"

Exemplo de descrição:

"Foi identificado um consumo de energia superior ao esperado para seu padrão de uso."

Não deve ser necessário criar um aplicativo independente apenas para apresentar essa notificação.

Validar a identidade do emissor, o usuário de destino, as permissões, o canal e o comportamento da notificação no Android 14.

Futuramente, a notificação poderá abrir uma página integrada às configurações do sistema.

## 19. Controle nas Configurações Rápidas

O BatteryCollectionTile foi registrado no SystemUI como `battery_collection`. Ele aparece como **Coleta de bateria** no Android em português do Brasil. Em uma instalação que já personalizou os atalhos, o usuário pode adicioná-lo pelo botão de edição do painel.

O tile e o serviço compartilham `Settings.Global.battery_anomaly_enabled`. O padrão é desligado, e a preferência persiste entre boots. Ao ativar, o serviço inicia uma janela. Ao desativar, cancela o alarme, descarta a janela aberta e preserva o CSV. Para marcar períodos de estresse, use `adb shell settings put global battery_anomaly_exclude 1` e volte a `0` depois.

O tile mostra ligado e desligado. A interface de calibração, alertas e detalhes nas Configurações continua prevista para etapas posteriores.

## 20. Otimização do processo de compilação

A compilação completa do AOSP levou aproximadamente 1 hora e 24 minutos.

Queremos evitar esse tempo a cada modificação Java.

Fluxo incremental validado no emulador com a implementação do ContextCollector. A compilação registrada levou cerca de 22 minutos. O coletor e o novo tile estão prontos para uma única execução do Soong incluindo os dois módulos:

```bash
cd ~/aosp
source build/envsetup.sh
lunch sdk_phone_x86_64-userdebug

m services SystemUI battery_anomaly_model_config
```

Inicializar o emulador permitindo modificações no sistema:

```bash
emulator -sysdir "$ANDROID_PRODUCT_OUT" -writable-system -no-snapshot
```

Preparar a sincronização:

```bash
adb root
adb wait-for-device
adb remount
```

Se o remount solicitar uma reinicialização para aplicar o overlayfs, reinicie, aguarde o emulador, execute `adb root`, aguarde novamente e repita o remount. Depois que o remount confirmar a montagem em leitura e escrita, sincronize e reinicie:

```bash
adb sync system && adb sync system_ext && adb reboot
```

O services.jar fica em `/system` e o SystemUI.apk em `/system_ext` neste target.

Antes de sincronizar um `services.jar` novo, inclua os três alvos dexpreopt no comando de build incremental. Durante o diagnóstico do crash do ART, o `oatdump` confirmou que `services.odex` ainda trazia o checksum de um JAR antigo. O comando abaixo regenera o conjunto correspondente sem uma build completa:

```bash
services_oat="out/target/product/emulator_x86_64/system/framework/oat/x86_64"
m services SystemUI battery_anomaly_model_config \
    "$services_oat/services.art" "$services_oat/services.odex" "$services_oat/services.vdex"

out/host/linux-x86/bin/oatdump --header-only \
    --oat-file="$services_oat/services.odex" \
    --dex-file="$ANDROID_PRODUCT_OUT/system/framework/services.jar" >/dev/null
```

Depois do remount, sincronize o JAR e os três arquivos dexpreopt juntos pelo `adb sync system` antes de reiniciar.

Com os artefatos compatíveis instalados, o emulador completou uma janela de cinco minutos com `valid=1` e seis leituras. O crash voltou depois desse teste. Os quatro arquivos do serviço continuavam com os hashes corretos, mas o log ainda mostrava divergências de checksum em componentes dependentes do `system_server`.

Para retestar com todos os dependentes atualizados, feche o emulador, rode `m systemimage systemextimage` e inicie novamente com o mesmo disco de dados. Essa build também regenera o dexpreopt dos serviços APEX e a imagem `system-qemu.img`. Preserve o CSV antigo por amostra em `/data/system/batteryanomaly/` e consulte o CSV atual por janela em `/data/system/battery_anomaly/`.

Mesmo com a imagem completa e os checksums corretos, o crash foi reproduzido forçando GC após a primeira amostra. Na build de diagnóstico, receptor de tela, alarme e coletores de bateria e contexto passaram isoladamente. Adicionar a primeira amostra à janela reproduziu o SIGSEGV nativo. A substituição dos `record` de amostra, janela e descarga por classes com campos finais passou na repetição da fase de janela e da fase de janela com alarme.

Após a mudança, o Android iniciou com monitoramento ativo, manteve o mesmo PID do `system_server` durante 13 GCs forçados e registrou outra janela com `valid=1` e seis leituras. O controle `battery_anomaly_debug_phase` está disponível somente em builds depuráveis e a chave estava ausente durante o teste do fluxo normal.

Após o boot, confirme o modelo em `/system/etc/battery_anomaly/model_config.json` e acompanhe `adb logcat -d -b all -s BatteryAnomalyService`. Para validar a coleta emulada, simule um aparelho fora do cabo e ative o serviço:

```bash
adb emu power ac off
adb emu power status discharging
adb emu power capacity 50
adb shell settings put global battery_anomaly_enabled 1
```

Mantenha a tela ligada por pouco mais de cinco minutos e extraia o CSV. Para pausar, use `adb shell settings put global battery_anomaly_enabled 0`. A descarga física e o impacto energético precisam ser medidos no G100.

Caso existam problemas relacionados ao Verified Boot, avaliar o procedimento de desenvolvimento apropriado para o emulador userdebug.

Não substituir apenas services.jar sem verificar os artefatos de código otimizado associados.

Caso a sincronização incremental não funcione, utilizar a geração incremental das imagens.

Não executar m clean ou m clobber desnecessariamente.

## 21. Estado atual do desenvolvimento

### Validado no emulador

- Build do AOSP 14, registro do serviço no SystemServer, boot e coleta pelo Logcat.
- As 12 features de contexto e as leituras de corrente, contador de carga e nível.
- Compilação incremental com `m services`, remount, sincronização e reboot.

### Implementado para o contrato 1.1

- Carregamento do JSON via prebuilt_etc, inferência Java e vetorização conforme a ordem do modelo.
- Monitoramento desligado por padrão, chave global do contrato e suporte à marcação de exclusão.
- Agregação em janelas, medição da descarga, predição e CSV com retenção de 30 dias.
- Os 253 vetores passaram no Java. Para repetir, rode `bash frameworks/base/services/tests/batteryanomaly/run-parity.sh`. A compilação Java local e a verificação de janelas, fontes de descarga, exclusão, esquema do CSV e retenção passaram.

### Próxima validação

A sandbox bloqueou o socket exigido pelo Soong. Execute `m services SystemUI battery_anomaly_model_config` no terminal local, sincronize as imagens e valide o CSV no emulador. Valide o sinal e a unidade das propriedades de bateria no Teste B do G100 antes de usar a descarga estimada. A calibração persistente, a detecção e as notificações seguem pendentes. A configuração atual descarta janelas de cinco minutos inteiramente com a tela apagada por falta de amostras.

## 22. Instruções para o Codex

Atue como um engenheiro de software especializado em AOSP, Android Framework, Java e serviços do sistema.

Tenho experiência com desenvolvimento de firmware e sistemas embarcados, mas estou aprendendo a arquitetura interna do Android.

Quero desenvolver o projeto progressivamente e entender as implementações.

Antes de realizar alterações:

- Inspecione o código existente no repositório.
- Verifique o BatteryAnomalyService e seu registro no SystemServer.
- Procure os documentos originais fornecidos pelo time de IA.
- Verifique se o ContextCollector já existe.
- Utilize a implementação do Android 14 presente no repositório como referência.
- Preserve as modificações existentes.
- Não altere componentes não relacionados ao projeto.
- Não modifique o kernel sem necessidade.
- Não crie um APK independente nesta etapa.
- Não modifique as features ou os parâmetros da IA sem justificar.
- Não introduza bibliotecas externas.
- Priorize segurança, estabilidade e baixo consumo energético.
- Trate falhas de coleta sem comprometer o SystemServer.
- Utilize uma thread de trabalho para operações potencialmente bloqueantes.
- Preserve o estilo de código do AOSP.
- Mantenha os módulos com responsabilidades bem definidas.
- Explique os arquivos modificados e os motivos das alterações.
- Forneça comandos para compilação e validação.
- Não execute uma compilação completa desnecessariamente.
