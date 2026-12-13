# Laboratório futuro — BIND: replicação de zonas em sentidos opostos

**Status:** planejado, não executado. Adiado para priorizar o laboratório de conditional forward para RSFN simulada.

## Topologia

| Zona | DNS01 (192.168.46.144) | DNS02 (192.168.46.151) |
|---|---|---|
| banco.test | Primary | Secondary |
| infra.test | Secondary | Primary |

A zona banco.test já foi validada com AXFR, NOTIFY, fallback para AXFR e IXFR (serial 2026121303, API 192.168.46.230). A zona infra.test será independente, não uma replicação multi-primary da mesma zona.

## Roteiro futuro

- [ ] Criar /var/named/infra.test.zone no DNS02, com SOA dns02.infra.test., serial inicial 2026121301, refresh 300, retry 60, expire 86400, TTL 300; NS dns01 e dns02 e respectivos A.
- [ ] Adicionar registros fictícios zabbix (.201), awx (.202), gitlab (.203), ntp (.204), monitoramento CNAME zabbix.infra.test.
- [ ] Definir root:named, modo 640, restorecon e validar named-checkzone.
- [ ] Declarar infra.test como primary no DNS02, allow-transfer para DNS01, notify yes, also-notify para DNS01, ixfr-from-differences yes e journal "dynamic/infra.test.jnl".
- [ ] Declarar infra.test como secondary no DNS01, primaries { 192.168.46.151; }; file "slaves/infra.test.zone"; allow-transfer { none; };
- [ ] Validar named-checkconf -z antes de rndc reconfig em cada servidor.
- [ ] Comprovar AXFR inicial, atualizar serial e um registro no DNS02, observar NOTIFY e IXFR nos logs e named-journalprint.
- [ ] Consultar SOA e A com dig +norecurse em ambos os servidores, verificando AA e igualdade de serial.
- [ ] Testar indisponibilidade de cada primário sem confundir disponibilidade de consulta com disponibilidade de atualização; observar refresh e expire.
- [ ] Comparar com [dual-primary com Git e Ansible](../bind-dual-primary-ansible-git/README.md).

Não alterar banco.test para executar este cenário. IPs e nomes são fictícios de laboratório. Nenhum teste de infra.test foi realizado ainda.
