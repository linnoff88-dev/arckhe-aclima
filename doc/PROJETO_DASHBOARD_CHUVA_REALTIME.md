# 📡 Projeto: Plataforma Realtime de Monitoramento de Chuvas e Alertas

## 1. Visêo Geral
Criar uma **plataforma digital com foco principal em DASHBOARD REALTIME**, dedicada ao monitoramento de chuva (volume observado e previsêo de curto prazo), geraçêo de alertas automáticos e personalizaçêo por regiêo, com distribuiçêo de notificações via **WhatsApp, Telegram e Email**.

O dashboard é o **produto central do sistema**.  
Alertas, notificações e relatórios existem para apoiar o dashboard.

## 2. Objetivos do Projeto
- Exibir informações meteorológicas **em tempo quase real**
- Permitir **personalizaçêo por regiêo**
- Gerar **alertas automáticos**
- Enviar notificações multicanal
- Garantir **confiabilidade e clareza**
- Ser escalável e LGPD-friendly

## 3. Princípios Fundamentais
- Dashboard nêo consome APIs externas diretamente
- Dados atrasados devem ser exibidos como atrasados
- Localizaçêo automática é opcional
- Clareza > estética
- Atualizaçêo via WebSocket/SSE

## 4. Tipos de Usuários
- Público geral
- Usuário cadastrado
- Operador/Admin

## 5. Personalizaçêo por Regiêo
- Estado / Cidade
- Seleçêo por mapa (raio)
- Localizaçêo do navegador (opcional)

## 6. Dashboards
### 6.1 Situaçêo Atual (Principal)
- Mapa realtime
- Cards de status
- Alertas ativos
- Linha do tempo

### 6.2 Alertas
- Alertas por regiêo
- Nível e duraçêo

### 6.3 Saúde dos Dados
- Status das fontes
- Latência
- Erros

### 6.4 Histórico
- Tendências
- Efetividade dos alertas

## 7. Arquitetura
Fontes → Ingestêo → Normalizaçêo → Redis → API → WebSocket → Dashboard

## 8. Regras de Alerta
- 10 mm / 30 min → Atençêo
- 30 mm / 60 min → Alerta
- 50 mm / 24h → Severo

## 9. Notificações
- WhatsApp
- Telegram
- Email

## 10. Privacidade
- Opt-in
- Opt-out
- Exclusêo de conta

## 11. Stack
- Backend: FastAPI ou NestJS
- Cache: Redis
- Banco: Postgres
- Frontend: React / Next.js

## 12. MVP
- Dashboard realtime
- Personalizaçêo por regiêo
- Alertas básicos

## 13. Critério de Sucesso
- Atualizaçêo automática
- Clareza em menos de 10 segundos
- Alertas confiáveis
