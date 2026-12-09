# hydro-sense-iot

[![PT-BR](https://img.shields.io/badge/Idioma-Portugu%C3%AAs-green.svg)](#português)

---

## Português

Monitoramento da umidade do solo com IoT para apoiar decisões de irrigação e reduzir o desperdício de água. Projeto acadêmico (Universidade Presbiteriana Mackenzie) que estende uma pesquisa de Iniciação Científica em agricultura de precisão de baixo custo com um robô terrestre autônomo.

### 📋 Sobre o projeto

Um único sensor de umidade do solo, transportado por um robô móvel (Clearpath Jackal, ROS2), percorre a área e amostra vários pontos, em vez de exigir um sensor fixo por ponto. As leituras são enviadas por MQTT para um fluxo de regras que cruza a umidade com a previsão de chuva, dispara alertas e alimenta dashboards. Nesta versão o sistema **apoia a decisão** de irrigar; não há atuador.

### 🌱 ODS e Sustentabilidade

O projeto contribui para a ODS 6 – Água Potável e Saneamento, ao promover o uso mais eficiente da água na agricultura. Por meio do monitoramento da umidade do solo e da análise da previsão de chuva, o protótipo auxilia na tomada de decisões sobre irrigação, evitando o uso desnecessário de água. Nesta versão, o sistema oferece apoio à decisão, sem realizar o acionamento automático da irrigação.

### 🔄 Arquitetura

```
Sensor YL-38 → WeMos D1 (ESP8266) → Wi-Fi → Broker MQTT (EMQX Cloud)
                                                  │
                                              Node-RED ──→ OpenWeather (previsão de chuva)
                                                  │    ──→ Telegram (alerta de solo seco)
                                                  └────→ InfluxDB Cloud → Grafana
```

Neste repositório, o WeMos D1 publica o JSON diretamente no broker via Wi-Fi. A saída serial continua disponível, então o caminho alternativo (microcontrolador → nó ROS2 → MQTT) também é possível.

### ✅ Status

| Componente | Status |
|---|---|
| Leitura do sensor com calibração em dois pontos (0–100%) | ✅ Implementado |
| Média móvel (5 amostras / 2 s) e buffer circular com mín/máx das últimas 3 médias | ✅ Implementado |
| Conexão Wi-Fi, sincronização NTP e publicação MQTT (JSON, TLS opcional) | ✅ Implementado (firmware) |
| Seleção do ponto de coleta (`ponto_id`) via MQTT | ✅ Implementado |
| Região escolhida pelo usuário (substitui o GPS) | ✅ Implementado (firmware) |
| Regras no Node-RED (validação, OpenWeather, alerta Telegram) | ✅ Implementado |
| Armazenamento no InfluxDB Cloud | ✅ Implementado |
| Dashboards no Grafana | ✅ Implementado |

### 📡 Formato dos dados

Tópico de telemetria: `robo/jackal/solo/umidade`

```json
{
  "ponto_id": "P03",
  "regiao": "talhao-1",
  "umidade_pct": 27.4,
  "valor_bruto": 712,
  "ts": "2026-11-23T20:15:10Z"
}
```

`regiao` é escolhida pelo usuário (não há GPS); use só letras, números, `-` e `_`. As coordenadas de cada região ficam no Node-RED e servem para consultar a previsão de chuva. `ts` é `null` até o NTP sincronizar.

| Tópico | Direção | Uso |
|---|---|---|
| `robo/jackal/solo/umidade` | publica | Telemetria (JSON) |
| `robo/jackal/solo/status` | publica (retido) | `online` / `offline` (Last Will) |
| `robo/jackal/solo/ponto` | assina | Define o `ponto_id` atual (ex.: `P05`) |
| `robo/jackal/solo/regiao` | assina (retido) | Região escolhida pelo usuário (ex.: `talhao-2`) |

### 🛠️ Tecnologias

* **Microcontrolador:** WeMos D1 (ESP8266), escolhido por ter Wi-Fi integrado
* **Sensor:** módulo de umidade do solo YL-38 (sonda resistiva, saída analógica)
* **Comunicação:** Wi-Fi, MQTT (PubSubClient), payload JSON
* **Linguagem:** C/C++ (Arduino Framework)

### 🚀 Como usar

#### 1. Clonar o repositório e preparar o `secrets.h` no terminal

```bash
git clone https://github.com/Nagasaki425/hydro-sense-iot.git
cd hydro-sense-iot/hydro_sense
cp secrets.h.example secrets.h
```

Edite o arquivo `secrets.h` (já ignorado pelo `.gitignore`) com os valores do seu ambiente:

```cpp
#define WIFI_SSID "SEU_WIFI_SSID"
#define WIFI_PASSWORD "SUA_SENHA_WIFI"

#define MQTT_SERVER "SEU_BROKER_MQTT.exemplo.com"
#define MQTT_PORT 8883
#define MQTT_USER "SEU_USUARIO_MQTT"
#define MQTT_PASSWORD "SUA_SENHA_MQTT"
```

#### 2. Configurar a Arduino IDE e gravar no WeMos D1

1. Abra a Arduino IDE, acesse **Arquivo > Preferências** e adicione a URL de placas ESP8266 em *URLs adicionais para Gerenciadores de Placas*:
   ```text
   https://arduino.esp8266.com/stable/package_esp8266com_index.json
   ```
2. Vá em **Ferramentas > Placa > Gerenciador de Placas**, instale **esp8266**, e em **Ferramentas > Gerenciar Bibliotecas** instale **PubSubClient**.
3. Abra `hydro_sense/hydro_sense.ino`.
4. Em **Ferramentas > Placa**, selecione **LOLIN(WEMOS) D1 R2 & mini** e a porta serial correspondente.
5. Compile (**Verificar**) e envie (**Carregar**) o código para a placa.
6. Abra o **Monitor Serial** configurando a taxa para **115200 baud** e confirme a conexão Wi-Fi, o IP local e a publicação via MQTT.

---

### 🎯 Calibração

Ajuste os limites de leitura analógica em `hydro_sense.ino`:

* `DRY_SOIL_VALUE`: valor bruto com a sonda seca ao ar livre (`0%` de umidade).
* `WET_SOIL_VALUE`: valor bruto com a sonda em solo saturado de água (`100%` de umidade).

1. Observe o valor `Raw(med)` no **Monitor Serial** em cada condição e anote as médias estáveis.
2. Atualize as constantes no código, recompile e faça novo upload.
3. Confirme que as leituras percentuais no Monitor Serial correspondem a `0%` no ar e `100%` no solo saturado.

---

### 🔒 Segurança

* Credenciais, chaves e tokens ficam isolados em `secrets.h` ou variáveis de ambiente, fora do controle de versão.
* Em conexões TLS, o firmware utiliza `setInsecure()` para dispensar a validação de cadeia de certificados no protótipo; para produção, configure certificados e âncoras de confiança adequados.

---

### 🔀 Node-RED

1. Exporte as variáveis de ambiente necessárias antes de iniciar o Node-RED:

   ```bash
   export OPENWEATHER_API_KEY="SUA_CHAVE_OPENWEATHER"
   export TELEGRAM_BOT_TOKEN="SEU_TOKEN_TELEGRAM"
   export TELEGRAM_CHAT_ID="SEU_CHAT_ID_TELEGRAM"
   export INFLUXDB_TOKEN="SEU_TOKEN_INFLUXDB"
   export MQTT_URL="mqtts://SEU_BROKER_MQTT.exemplo.com:8883"
   ```

2. Inicie o Node-RED no terminal:

   ```bash
   node-red
   ```

3. Acesse `http://localhost:1880` no navegador, abra o menu superior direito (**Importar**) e carregue o arquivo `flows.json` do repositório.
4. Revise os nós de MQTT, InfluxDB, OpenWeather e Telegram, ajuste credenciais e variáveis se necessário e clique em **Deploy**.

---

### 📊 Grafana

1. Suba o container do Grafana via Docker mapeando a porta `3000`:

   ```bash
   docker run -d \
     --name grafana \
     -p 3000:3000 \
     -e GF_SECURITY_ADMIN_USER="admin" \
     -e GF_SECURITY_ADMIN_PASSWORD="SUA_SENHA_GRAFANA" \
     grafana/grafana:latest
   ```

2. Verifique se o container está ativo com `docker ps` e acesse `http://localhost:3000`.
3. Faça login, adicione o **InfluxDB** como *Data Source* apontando para `https://SUA_REGIAO.influxdata.com` (ou instância local), informe organização, bucket e token e configure os painéis de umidade atual e série temporal.

---

### 📊 Dashboards

![Dashboard1](images/dashb1.jpeg)

![Dashboard2](images/dashb2.jpeg)