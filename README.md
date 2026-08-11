# Documentação de Infraestrutura - VPS Linux

Repositório de documentação técnica do provisionamento e configuração de servidor Ubuntu em ambiente de laboratório.

## Descrição

Projeto desenvolvido para consolidar estudos de infraestrutura, simulando um ambiente real de deploy e configurações de segurança. Registra o processo completo de configuração de um servidor Linux, incluindo incidentes enfrentados e respectivas soluções.

## Escopo

- **Plataforma:** DigitalOcean Droplet
- **Sistema Operacional:** Ubuntu Server 22.04 LTS
- **Período:** Janeiro/2025
- **Status:** Operacional

## Tecnologias Utilizadas

- Ubuntu Server 22.04 LTS
- Docker & Docker Compose
- Nginx
- UFW (Uncomplicated Firewall)
- MySQL
- SSH com autenticação por chave

## Conteúdo Documentado

1. **Provisionamento e Hardening Inicial**
   - Configuração de usuários e permissões
   - Segurança do serviço SSH
   - Atualização e patches

2. **Firewall e Segurança de Rede**
   - Configuração UFW
   - Políticas de acesso
   - Liberação de portas

3. **Containerização**
   - Instalação e configuração Docker
   - Docker Compose para orquestração
   - Gerenciamento de variáveis de ambiente

4. **Deploy de Aplicações**
   - Validação de ambiente
   - Configuração de stack web
   - Boas práticas de segurança

5. **Monitoramento e Backup**
   - Ferramentas de análise
   - Rotina de backup automatizada
   - Gestão de volumes persistentes

## Incidentes Registrados

| Incidente | Descrição | Resolução |
|-----------|-----------|-----------|
| 01 | Perda de acesso SSH após criação de usuário | Configuração manual via console web |
| 02 | Bloqueio de acesso por firewall | Liberação de porta e reaplicação de configuração |
| 03 | Permissões Docker não aplicadas | Utilização do comando newgrp |
| 04 | Credenciais hardcoded | Migração para arquivo .env |

## Como Visualizar

Acesse a documentação completa abrindo o arquivo `index.html` em qualquer navegador web.

Versão online: https://rfndr.github.io/lab-vps-ubuntu/

## Autor

**Rafael Andrade**  
Análise e Desenvolvimento de Sistemas  
Foco em Infraestrutura e Suporte Técnico

---

*Documentação de caráter técnico-educacional. Desenvolvida para registro de práticas e consulta futura.*
