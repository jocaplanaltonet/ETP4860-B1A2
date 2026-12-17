# Manual Operacional — Zabbix 8.0 e Grafana (Huawei ETP4860-B1A2 / SMU11B)

Este manual descreve a implantacao, validacao e manutencao do template SNMPv2c no Zabbix 8.0 e do dashboard no Grafana para a fonte retificadora Huawei ETP4860-B1A2 com controladora SMU11B e modulos retificadores R4830.

## 1. Pre-requisitos e MIBs

- Zabbix 8.0 (Server/Proxy com acesso UDP/161 ao IP de gerenciamento da SMU11B).
- Grafana conectado ao datasource do Zabbix.
- MIBs locais (opcional para testes em CLI): HUAWEI-MIB.mib e EMAP-MIB.mib (emap_snmp.mib), alem de snmpwalk e snmpget.

Teste rapido via SNMPv2c:
snmpwalk -v2c -c <SNMP_COMMUNITY> -On <SMU11B_IP> 1.3.6.1.4.1.2011.6.164.1.3
snmpwalk -v2c -c <SNMP_COMMUNITY> -On <SMU11B_IP> 1.3.6.1.4.1.2011.6.164.1.4
snmpwalk -v2c -c <SNMP_COMMUNITY> -On <SMU11B_IP> 1.3.6.1.4.1.2011.6.164.1.6

## 2. Importacao e Configuracao no Zabbix 8.0

1. Acesse Data collection -> Templates e clique em Import.
2. Selecione zabbix/zabbix_template_etp4860_smu11b.yaml e confirme a importacao.
3. Abra Data collection -> Hosts, crie ou edite o host da retificadora:
   - Interfaces: adicione uma interface SNMP apontando para o IP da SMU11B na porta 161.
   - Templates: vincule o template importado.
   - Macros: configure a macro de comunidade SNMP (ex.: {$SNMP_COMMUNITY}) e limiares do POP.
4. Va em Monitoring -> Latest data e valide se os itens coletam sem erro.

Fatores de escala e observacoes:
- Tensoes e correntes na MIB Huawei costumam vir em decimos (/ 10 para V e A).
- Potencia maxima calculada: (last(//huawei.smu.rect.max_current) * last(//huawei.smu.dc.voltage)) / 1000 (ajustando os fatores de escala conforme o item bruto).
- Valor sentinela 2147483647: ignore ou trate sensores desconectados que retornam esse valor para evitar falsos alarmes.
- Trigger de carga concluida: acompanhe a transicao para flutacao (floatCharge = 1) apos carga rapida (boostCharge = 2) ou estabilizacao da corrente de carga.

## 3. Importacao e Ajuste no Grafana

1. Acesse Dashboards -> New -> Import no Grafana.
2. Envie ou cole o conteudo de grafana/dashboard_etp4860_smu11b.json.
3. Associe o Datasource do Zabbix.
4. Na configuracao da variavel de host do Grafana (Query Type: Host, Group: /.*/), o campo Host deve corresponder ao Visible name (Visible hostname) cadastrado no host do Zabbix (ex.: RETIFICADORA1_FRNV), e nao apenas ao nome interno do host se forem diferentes.
5. Salve o dashboard e confirme que os paineis carregam os dados do host selecionado.

## 4. Manutencao e Boas Praticas

- Nao versione IPs reais, comunidades SNMP, tokens ou senhas; use .env ignorado pelo .gitignore e mantenha .env.example como modelo.
- Mantenha as keys de itens alinhadas entre o YAML do Zabbix 8.0 e o JSON do Grafana.
