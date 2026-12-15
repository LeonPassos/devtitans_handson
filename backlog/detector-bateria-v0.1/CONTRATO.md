# CONTRATO.md — Integração do detector na build AOSP

Acordo entre o **time de ML** (treina o modelo no PC) e o **time AOSP** (embarca o detector
no G100). Tudo que está aqui só muda com acordo dos dois times e aumento da versão do contrato.

- **Versão do contrato:** 1.1 (06/12/2026) — 1.0 de 01/12/2026
- **Requisitos de origem:** `spec.md`
- **Linguagem:** Java, sem bibliotecas externas
- Itens **[provisório]** dependem dos testes no G100 e podem mudar só de valor, não de formato.

---

## 1. O que cada time entrega

| Time | Entrega | Formato |
|---|---|---|
| ML | Modelo treinado | `model_config.json` (seção 6) |
| ML | Vetores de teste | `test_vectors.csv` e `test_vectors_vectorize.csv` (seção 9) |
| AOSP | Serviço do sistema na build | `BatteryAnomalyService` no `system_server` (seção 2) |
| AOSP | Log bruto do G100 | `raw_log.csv` puxado por ADB (seção 8) |
| AOSP | Resultado dos vetores de teste | Saída do teste de paridade (seção 9) |

**Regra principal:** o modelo entra no serviço **só pelo `model_config.json`**. Trocar de modelo
é trocar esse arquivo; o código Java não muda (`spec.md`, RNF5).

## 2. Arquitetura no AOSP: serviço do sistema (revisão 1.1)

*Mudança da 1.0 para a 1.1 (06/12/2026): o time AOSP implementou o detector como um serviço do
sistema iniciado no boot, dentro do `system_server`, no lugar do app de sistema. O contrato
passa a descrever essa arquitetura.*

O `BatteryAnomalyService` é um `SystemService` registrado no `SystemServer`, iniciado em todo
boot. O **serviço sempre existe**, mas o **monitoramento** fica desligado até o usuário ativar
(RF1, RF2). Desligado, o serviço não agenda leituras nem grava nada (RNF2).

**Regra de robustez (obrigatória):** um erro não tratado no `system_server` reinicia o aparelho
inteiro. Por isso:
- todo o trabalho roda numa thread própria (`HandlerThread`), nunca na thread principal do
  `system_server`;
- cada leitura, janela e escrita de arquivo fica dentro de `try/catch`; uma falha registra no
  logcat (`Slog.e`) e pula a janela, nunca propaga a exceção;
- se o `model_config.json` não existir ou for inválido, o serviço registra o erro e fica no estado
  **desligado**, sem parar o boot.

**Arquivos no aparelho**

| Arquivo | Caminho | Quem escreve |
|---|---|---|
| Modelo | `/system/etc/battery_anomaly/model_config.json` | Build (time de ML entrega) |
| Log bruto | `/data/system/battery_anomaly/raw_log.csv` | Serviço |
| Calibração | `/data/system/battery_anomaly/calibration.json` | Serviço |

O modelo entra na build com um `prebuilt_etc`:

```
prebuilt_etc {
    name: "battery_anomaly_model_config",
    src: "model_config.json",
    filename: "model_config.json",
    sub_dir: "battery_anomaly",
}
```

e no `.mk` do produto: `PRODUCT_PACKAGES += battery_anomaly_model_config`.

Para testar um modelo novo sem refazer a build (build `userdebug` ou `eng`):

```bash
adb root && adb remount
adb push model_config.json /system/etc/battery_anomaly/model_config.json
adb reboot
```

**Ligar e desligar (RF2)**

O estado fica numa configuração global, que sobrevive a reinicializações:

| Chave | Valores |
|---|---|
| `Settings.Global` `battery_anomaly_enabled` | `0` desligado (padrão), `1` ligado |

O serviço observa essa chave com um `ContentObserver` e liga ou desliga o monitoramento na hora.
Para testes:

```bash
adb shell settings put global battery_anomaly_enabled 1
adb shell settings put global battery_anomaly_enabled 0
```

Para o usuário, um bloco nas Configurações rápidas grava essa chave. Ele pode ser um bloco do
SystemUI ou um app pequeno com um `TileService`; o serviço não depende de qual for usado.
**[provisório: para a demonstração, o comando ADB basta; o bloco é desejável, não obrigatório.]**

**Permissões:** o `system_server` já tem as permissões de sistema (estatísticas de bateria,
estado da rede, notificações). Não é preciso arquivo de `privapp-permissions`.

**Notificação (RF7):** enviada pelo `NotificationManager` com um canal próprio
(`battery_anomaly_alerts`), como as notificações do próprio sistema.

## 3. Componentes Java

Classes dentro do serviço (o pacote fica a critério do time AOSP, por exemplo
`com.android.server.batteryanomaly`):

```
Settings.Global ──liga/desliga──► BatteryAnomalyService (HandlerThread)
                                         │  a cada leitura
                                         ▼
                ContextCollector ──► WindowAggregator ◄── DischargeMeter
                                         │  a cada janela fechada
                                         ▼
                     RawLog ◄──── FeatureVector + descarga real
                                         │
                       BatteryModel ──► descarga esperada
                                         │
                       Calibrator ──► AnomalyDetector ──► AlertNotifier
```

| Classe | Responsabilidade |
|---|---|
| `BatteryAnomalyService` | `SystemService` iniciado no boot; observa `battery_anomaly_enabled`; agenda as leituras só quando ligado |
| `ContextCollector` | Lê o contexto de uso (seção 4) |
| `DischargeMeter` | Mede a descarga real (seção 5) |
| `WindowAggregator` | Junta as leituras em janelas e calcula frações e médias |
| `BatteryModel` | Lê o `model_config.json` e calcula a descarga esperada (seção 6) |
| `RawLog` | Grava cada janela no log bruto (seção 8) |
| `Calibrator` | Média e variação do resíduo por situação; recalcula a partir do log (seção 7) |
| `AnomalyDetector` | Aplica a regra de alerta (seção 7) |
| `AlertNotifier` | Notificação do alerta (RF7) |

A tela de estado e histórico (RF9) fica **fora do escopo da demonstração**. O estado pode ser
consultado por `adb shell dumpsys battery_anomaly` se o serviço implementar o `dump()`
**[desejável]**: estado (desligado / calibrando / monitorando), modelo, μ e σ por situação e os
últimos alertas.

**`BatteryModel` e o teste de paridade:** o `BatteryModel` não depende de nada do Android além de
um parser de JSON (`org.json`), para poder rodar num teste de unidade no PC (seção 9).

Assinaturas que o time de ML usa nos testes de paridade (não mudar sem nova versão do contrato):

```java
public final class BatteryModel {
    public static BatteryModel fromJson(String json);
    public String version();
    public String[] featureNames();
    /** features na ordem de featureNames(); retorna a descarga esperada em %/h. */
    public double predict(double[] features);
    /** monta o vetor na ordem do modelo a partir das features coletadas, aplicando os padrões. */
    public double[] vectorize(java.util.Map<String, Double> collected);
}
```

## 4. Features coletadas

O serviço coleta **sempre todas** as features abaixo, com estes nomes exatos. O modelo usa as que
estiverem listadas no `model_config.json`, na ordem de lá. Isso permite trocar o conjunto de
features usado sem mudar o código.

Cada leitura gera os valores; a janela guarda a **média** das leituras (para 0/1, vira a fração
do tempo).

| Nome | Fonte no Android | Valor | Sem leitura |
|---|---|---|---|
| `screen_on` | `PowerManager.isInteractive()` | 0 ou 1 | 0 |
| `brightness_auto` | `Settings.System.SCREEN_BRIGHTNESS_MODE == 1` | 0 ou 1 | 0 |
| `brightness_norm` | `Settings.System.SCREEN_BRIGHTNESS / 255`, limitado a 0–1 | 0 a 1 | padrão do config |
| `net_wifi` | rede ativa com `TRANSPORT_WIFI` | 0 ou 1 | 0 |
| `net_mobile` | rede ativa com `TRANSPORT_CELLULAR` | 0 ou 1 | 0 |
| `wifi_rssi_dbm` | `WifiManager.getConnectionInfo().getRssi()`, limitado a −100 a −30; sem Wi-Fi = −100 | dBm | −100 |
| `mobile_data_active` | `TelephonyManager.getDataActivity() != DATA_ACTIVITY_NONE` | 0 ou 1 | 0 |
| `bluetooth_on` | `Settings.Global.getInt("bluetooth_on")` | 0 ou 1 | 0 |
| `location_on` | `LocationManager.isLocationEnabled()` | 0 ou 1 | 0 |
| `power_saver_on` | `PowerManager.isPowerSaveMode()` | 0 ou 1 | 0 |
| `hour_sin` | `sin(2π · hora_local / 24)`, hora com fração (14h30 = 14,5) | −1 a 1 | — |
| `hour_cos` | `cos(2π · hora_local / 24)` | −1 a 1 | — |

**Regras que precisam bater com o treino:**
- Com `brightness_auto = 1`, o serviço **ainda** grava o `brightness_norm` lido, mas o modelo usa o
  valor padrão do config (o GreenHub não informa o brilho real no modo automático).
  `BatteryModel.vectorize` aplica essa regra.
- Hora **local** do aparelho, nunca UTC.
- `net_wifi = 0` e `net_mobile = 0` ao mesmo tempo significa sem rede.

**Também gravadas no log, mas fora do modelo** (para explicar alertas e analisar no PC):
`charging`, `battery_level`, `temperature_c`, `voltage_mv`, `cpu_awake_frac`.

## 5. Descarga real

Unidade única: **%/h**, positiva quando a bateria descarrega. A conversão usa a capacidade de
projeto do G100, **5000 mAh** (`capacity_mah` no config).

O `DischargeMeter` usa a melhor fonte disponível, nesta ordem, e grava qual usou (`source` no log):

| Ordem | Fonte | Cálculo |
|---|---|---|
| 1 | `CHARGE_COUNTER` (µAh) | `(contador_início − contador_fim) / (capacity_mah · 1000) · 100 / Δh` |
| 2 | `CURRENT_NOW` (µA) | média das leituras na janela: `corrente_mA / capacity_mah · 100` |
| 3 | `battery_level` (%) | `(nível_início − nível_fim) / Δh` |

O contador de carga é a fonte preferida porque mede a **média real do período** entre duas
leituras, mesmo que elas sejam espaçadas. Assim o serviço pode ler pouco (economiza bateria) sem
perder precisão.

O sinal da corrente varia entre aparelhos [provisório: o Teste B confirma o do G100]. O
`DischargeMeter` deve normalizar para "positivo = descarregando".

**Janelas descartadas** (não vão para o modelo nem para a calibração, mas vão para o log com
`valid = 0`): aparelho carregando em qualquer leitura da janela; janela com menos leituras que o
mínimo do config; Δh fora do esperado (aparelho reiniciou no meio).

## 6. Formato do `model_config.json`

```json
{
  "contract_version": "1.0",
  "model_version": "v0-2026-12-02",
  "model_type": "linear",
  "trained_on": "GreenHub, 70 partes, validação por aparelho",
  "feature_names": ["screen_on", "brightness_norm", "brightness_auto", "net_wifi", "net_mobile",
                    "wifi_rssi_dbm", "bluetooth_on", "location_on", "power_saver_on",
                    "hour_sin", "hour_cos"],
  "feature_defaults": {"brightness_norm": 0.27, "wifi_rssi_dbm": -100.0},
  "coefficients": [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
  "intercept": 0.0,
  "output_clip": [0.0, 50.0],
  "device": {"capacity_mah": 5000},
  "collection": {
    "window_minutes": 5,
    "reading_interval_screen_on_s": 60,
    "reading_interval_screen_off_s": 300,
    "min_readings_per_window": 3
  },
  "calibration": {
    "contexts": ["screen_off", "screen_on"],
    "min_windows_per_context": 30,
    "min_std_pct_h": 0.5
  },
  "detection": {
    "k_sigma": 3.0,
    "consecutive_windows": 2,
    "cooldown_minutes": 60
  }
}
```

Os números acima são **ilustrativos**; os reais vêm no arquivo entregue pelo time de ML.
`collection`, `calibration` e `detection` são [provisório] até os testes no G100.

O formato do JSON **não mudou** na revisão 1.1. O serviço aceita `contract_version` igual a
`"1.0"` ou `"1.1"`; o `model_config.json` v0 já entregue continua válido.

**Cálculo (`model_type = "linear"`):**

```
esperado = intercept + Σ coefficients[i] · x[i]
esperado = limitar(esperado, output_clip[0], output_clip[1])
```

Se uma versão futura usar outro tipo de modelo, `model_type` muda e o contrato sobe de versão.

## 7. Calibração e regra de alerta

**Situação da janela:** `screen_on` (fração da janela) ≥ 0,5 → `screen_on`; senão → `screen_off`.

**Resíduo:** `r = descarga_real − descarga_esperada`

**Calibração (RF5):** para cada situação, o `Calibrator` guarda a média `μ` e o desvio `σ` dos
resíduos das janelas válidas e não marcadas como excluídas (RF13).
- Estado **calibrando** enquanto alguma situação tiver menos de `min_windows_per_context` janelas.
- `σ` nunca menor que `min_std_pct_h` (evita alarmes por variação pequena demais).
- Guardada em `calibration.json` junto com o `model_version` usado.
- Se o `model_version` do config for diferente do da calibração, o `Calibrator` **recalcula a
  partir do log bruto** (RF12) antes de voltar a monitorar.

**Alerta (RF6):**

```
z = (r − μ_situação) / σ_situação
janela anômala  ⇔  z > k_sigma
alerta          ⇔  consecutive_windows janelas anômalas seguidas
                   e nenhum alerta nos últimos cooldown_minutes
```

**Notificação (RF7):** título "Consumo de bateria acima do normal"; texto com a descarga real e
a esperada em %/h; se disponível, os 3 apps com maior consumo no período.

## 8. Log bruto (RF11)

- Arquivo: `/data/system/battery_anomaly/raw_log.csv`; uma linha por janela.
- Rotação: mantém os últimos 30 dias.
- Gravado com o detector calibrando ou monitorando, sempre que ligado.

| Coluna | Descrição |
|---|---|
| `t_start`, `t_end` | Início e fim da janela, epoch em ms |
| `tz` | Fuso do aparelho (ex.: `America/Manaus`) |
| `valid` | 1 se a janela vale para modelo e calibração |
| `excluded` | 1 se caiu em período marcado como não normal (RF13) |
| `n_readings` | Leituras na janela |
| `source` | `charge_counter`, `current_now` ou `level` |
| `discharge_pct_h` | Descarga real |
| *todas as features da seção 4* | Valores da janela |
| `charging`, `battery_level`, `temperature_c`, `voltage_mv`, `cpu_awake_frac` | Diagnóstico |
| `model_version`, `expected_pct_h`, `residual`, `z`, `alert` | Saída do detector (vazios se calibrando) |

**Marcar períodos não normais (RF13)** por ADB, durante testes de estresse ou depuração. O
serviço observa a chave `battery_anomaly_exclude` como observa a de ligar e desligar:

```bash
adb shell settings put global battery_anomaly_exclude 1
# ... teste de estresse ...
adb shell settings put global battery_anomaly_exclude 0
```

Enquanto a chave estiver em `1`, as janelas são gravadas com `excluded = 1` e ficam fora da
calibração.

**Puxar o log para o PC** (build `userdebug` ou `eng`):

```bash
adb root
adb pull /data/system/battery_anomaly/raw_log.csv
```

## 9. Vetores de teste (RNF6)

O time de ML entrega `test_vectors.csv`, com uma coluna por feature do `model_config.json` e a
coluna `expected_pct_h` calculada no Python.

O time AOSP roda `BatteryModelParityTest`: para cada linha, `BatteryModel.predict` deve dar o
mesmo valor com diferença máxima de **1e-6**. Todo `model_config.json` novo vem com seus vetores,
e o teste roda a cada troca de modelo.

## 10. Custo de energia (RNF1)

- Desligado: nenhum serviço, alarme ou leitura.
- Ligado: nenhum *wakelock* além do mínimo para ler os valores; leituras espaçadas com a tela
  apagada (`reading_interval_screen_off_s`).
- Meta: menos de 1 % da bateria por dia, medida com o Teste E do roteiro.

## 11. Pendências do contrato

| Item | Depende de |
|---|---|
| Sinal e unidade de `CURRENT_NOW` e `CHARGE_COUNTER` no G100 | Teste B |
| Intervalos de leitura e tamanho da janela | Testes C e E |
| Acesso ao consumo por app | Teste D |
| Valores de `k_sigma`, `consecutive_windows`, `min_windows_per_context` | Avaliação com anomalias injetadas e log do G100 |
| Leitura real da bateria (contador e corrente) | Só no G100: no simulador os valores são fixos (ex.: 900.000 µA e 10.000 µAh) |

**Teste no simulador:** a coleta das features e o `BatteryModel` podem ser validados no
simulador. A bateria é simulada, então a descarga real não. Para testar o filtro de carregamento
no emulador: `adb emu power ac off`, `adb emu power status discharging` e
`adb emu power capacity 50`.
