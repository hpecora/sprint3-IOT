🚀 Projeto IoT – Telemetria de Motos (Sprint 3)

Este projeto implementa um sistema de telemetria para frotas de motos utilizando Wokwi, MQTT, Node-RED e SQLite.
Ele faz parte da Sprint 3 do curso e demonstra como simular sensores, processar dados em tempo real e manter registros persistentes.

📌 Visão Geral

O sistema é composto por três camadas:

Simulação no Wokwi

Cada moto é simulada com sensores de velocidade, bateria e localização.

Os dados são enviados via MQTT para o Node-RED.

Processamento no Node-RED

Recebe os dados MQTT.

Atualiza a UI em tempo real (tabela, gauge e gráfico).

Gera comandos para armazenamento persistente.

Persistência em Banco de Dados

Todos os dados de telemetria são gravados no SQLite.

Histórico permanece mesmo após encerrar a simulação.

🛠 Protótipos no Wokwi

Foram desenvolvidos 3 protótipos representando diferentes camadas do sistema Mottu:

Protótipo 1 – Monitoramento Ambiental + Segurança

HC-SR04 (ultrassônico): proximidade/anomalias.

DHT22: temperatura e umidade.

LED + Buzzer: simulação de alarmes e travamento remoto.

Protótipo 2 – Telemetria + Bloqueio Remoto

MPU6050: aceleração, inclinação e quedas.

Botão: comandos locais (ex.: botão de pânico).

Servo: simula trava de motor/guidão.

Protótipo 3 – Feedback Visual / Status da Moto

Potenciômetro + LDR: simulação de condições externas.

LED PWM: indicadores de status (verde = livre, amarelo = em uso, vermelho = bloqueada).

📊 Node-RED Dashboard

O painel exibe:

Tabela: últimas leituras das motos.

Gauge: nível de bateria da moto ativa.

Gráfico: velocidade em tempo real.

💾 Banco de Dados (SQLite)

Os dados recebidos também são armazenados no banco local:

CREATE TABLE telemetria (
  id TEXT,
  velocidade REAL,
  bateria REAL,
  lat REAL,
  lng REAL,
  timestamp INTEGER
);


Isso garante persistência e histórico de telemetria.

▶️ Como Executar

Rodar os protótipos no Wokwi (links de simulação podem ser adicionados aqui).

Configurar o broker MQTT (ex.: mqtt://broker.hivemq.com).

Importar os fluxos no Node-RED.

Acessar o dashboard:

http://127.0.0.1:1880/ui


Consultar os dados persistidos no banco SQLite.


👉 Link para o vídeo no YouTube

https://www.youtube.com/watch?v=jLokGqNKoJU

👨‍💻 Equipe

Lívia de Oliveira Lopes | RM: 556281

Henrique Pecora | RM: 556612

Santhiago de Gobbi | RM: 98420
