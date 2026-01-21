# Projeto Cyber AI

Infraestrutura Docker baseada em Debian 13 com:
- Aplicação Python
- MariaDB
- Zabbix Agent 2
- SSH para transferência de arquivos

Projeto voltado para laboratório e portfólio.

## Subir ambiente
cp .env.example .env
docker compose up -d --build

## Acessos
- App: http://localhost:8000
- SSH: ssh appuser@localhost -p 2222

## Observações
Ambiente ainda em construção, não está pronto para uso