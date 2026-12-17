# Huawei ETP4860-B1A2 (SMU11B) — Zabbix 8.0 & Grafana

Monitoramento SNMPv2c de fonte retificadora **Huawei ETP4860-B1A2** com controladora **SMU11B** e módulos retificadores **R4830**, estruturado para **Zabbix 8.0** (template YAML) e **Grafana** (dashboard JSON).

## Estrutura do Repositório

```text
.
├── zabbix/
│   └── zabbix_template_etp4860_smu11b.yaml
├── grafana/
│   └── dashboard_etp4860_smu11b.json
├── docs/
│   └── manual.md
├── .gitignore
├── .env.example
└── README.md
Escopo Monitorado
Barramento DC e Potência: Tensão DC, corrente DC, potência atual (kW), corrente máxima do grupo retificador (59.5 A / 595 em décimos) e cálculo de potência máxima (kW).

Entrada AC: Tensão e corrente de entrada AC (ex.: Fase A).

Retificadores (R4830): Status operacional, tensão de saída, corrente atual e corrente máxima individual (34.5 A / 345 em décimos) por módulo.

Banco de Baterias: Estado de carga/operação (ex.: Float Charge, Boost Charge, Discharging), corrente total da bateria e triggers de acompanhamento (incluindo transição de carga concluída).

Documentação e Uso
Consulte o guia completo em docs/manual.md para importação no Zabbix 8.0, configuração do datasource no Grafana, fatores de escala e boas práticas de sanitização antes do versionamento.
