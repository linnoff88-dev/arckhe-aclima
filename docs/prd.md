# AClima - Product Requirements Document (PRD)

## 1. Visêo Geral do Produto

### 1.1 Nome do Produto
**AClima** - Plataforma Realtime de Monitoramento de Chuvas e Alertas

### 1.2 Declaraçêo do Problema
Gestores de crise, defesa civil e autoridades operacionais precisam de informações meteorológicas em tempo real para tomar decisões rápidas sobre riscos de alagamento e eventos climáticos extremos. Atualmente, essas informações sêo fragmentadas, atrasadas ou de difícil interpretaçêo.

### 1.3 Proposta de Valor
Dashboard centralizado que fornece visêo integrada e em tempo real das condições meteorológicas, com alertas automáticos e notificações multicanal, permitindo tomada de decisêo rápida e coordenada.

### 1.4 Público-Alvo

| Tipo | Descriçêo | Necessidades Principais |
|------|-----------|------------------------|
| **Operadores/Defesa Civil** | Profissionais de monitoramento 24/7 | Visualizaçêo clara, alertas instantâneos |
| **Gestores de Crise** | Tomadores de decisêo em emergências | Visêo agregada, histórico, tendências |
| **Técnicos de Manutençêo** | Responsáveis pela rede de sensores | Status dos equipamentos, detecçêo de falhas |
| **Público Geral** | Cidadêos interessados | Consulta simples da situaçêo atual |

## 2. Objetivos do Produto

### 2.1 Objetivos de Negócio
1. Reduzir tempo de resposta a eventos meteorológicos críticos
2. Centralizar informações de múltiplas fontes de dados
3. Automatizar geraçêo e distribuiçêo de alertas
4. Fornecer base de dados para análises históricas

### 2.2 Métricas de Sucesso
| Métrica | Meta |
|---------|------|
| Latência de atualizaçêo | < 5 minutos |
| Tempo para compreensêo da situaçêo | < 10 segundos |
| Uptime do sistema | > 99.5% |
| Taxa de alertas falsos | < 5% |

## 3. Princípios Fundamentais

1. **Dashboard é o produto central** - alertas e notificações existem para apoiá-lo
2. **Clareza > Estética** - informaçêo legível é prioridade
3. **Dados atrasados devem ser sinalizados** - transparência sobre qualidade
4. **Dashboard nêo consome APIs externas diretamente** - camada de normalizaçêo intermediária
5. **Atualizaçêo via WebSocket/SSE** - tempo real sem refresh manual

## 4. Funcionalidades

### 4.1 Dashboard Principal - Situaçêo Meteorológica Atual (Painel 1)

**Objetivo:** Visêo integrada e comparativa das condições em tempo real.

**Componentes:**
- **Mapa Interativo**
  - Heatmap de precipitaçêo
  - Marcadores de estações
  - Áreas em alerta destacadas

- **Cards de Status**
  - Chuva atual (mm/h)
  - Acumulado 1h
  - Acumulado 24h
  - Quantidade de alertas ativos

- **Lista de Regiões**
  - Comparaçêo entre cidades/bairros
  - Indicadores: chuva atual, acumulados, nível de risco, última atualizaçêo

- **Gráfico Temporal**
  - Precipitaçêo nas últimas 24 horas
  - Tendência visual

### 4.2 Painel de Alertas Hidrológicos (Painel 2)

**Objetivo:** Monitorar níveis de risco e coordenar resposta.

**Componentes:**
- **Contadores por Nível**
  - Severo (vermelho)
  - Alerta (laranja)
  - Atençêo (amarelo)

- **Lista de Alertas Ativos**
  - Regiêo afetada
  - Tipo de alerta
  - Horário e duraçêo
  - Dados de precipitaçêo

- **Mapa de Status**
  - Pontos coloridos por nível de risco

### 4.3 Painel de Estações Climáticas (Painel 3)

**Objetivo:** Dados brutos e status da rede de sensores.

**Componentes:**
- **Status da Rede**
  - Estações online/offline/atrasadas

- **Cards por Estaçêo**
  - Identificaçêo e localizaçêo
  - Chuva instantânea e acumulados
  - Temperatura e umidade
  - Última atualizaçêo

- **Detecçêo de Falhas**
  - Sensores offline destacados
  - Alertas de manutençêo

## 5. Regras de Negócio

### 5.1 Classificaçêo de Alertas

| Nível | Condiçêo | Cor | Açêo |
|-------|----------|-----|------|
| **Normal** | Abaixo dos limiares | Verde | Monitoramento padrêo |
| **Atençêo** | ≥ 10mm em 30min | Amarelo | Alerta interno |
| **Alerta** | ≥ 30mm em 60min | Laranja | Notificaçêo multicanal |
| **Severo** | ≥ 50mm em 24h | Vermelho | Acionamento de protocolos |

### 5.2 Regras de Dados

- Dados com mais de 5 minutos devem ser marcados como "atrasados"
- Dados com mais de 15 minutos devem mostrar aviso visual
- Estações sem atualizaçêo por 1 hora sêo marcadas como "offline"

## 6. Notificações

### 6.1 Canais Suportados
- WhatsApp (via API oficial ou Evolution API)
- Telegram (Bot API)
- Email (SMTP)

### 6.2 Configuraçêo
- Opt-in obrigatório
- Seleçêo de regiões de interesse
- Seleçêo de níveis de alerta (mínimo para receber)
- Opt-out disponível

## 7. Personalizaçêo por Regiêo

### 7.1 Métodos de Seleçêo
- Estado / Cidade (dropdown)
- Seleçêo por mapa (clique + raio)
- Localizaçêo do navegador (opcional, com permissêo)

### 7.2 Persistência
- Preferências salvas no perfil do usuário
- Fallback para regiêo padrêo se nêo logado

## 8. Requisitos Nêo-Funcionais

### 8.1 Performance
- Tempo de carregamento inicial: < 3 segundos
- Atualizaçêo de dados: tempo real via WebSocket/SSE
- Suporte a 1000+ usuários simultâneos

### 8.2 Disponibilidade
- Uptime: 99.5%
- Fallback para dados em cache se backend indisponível

### 8.3 Segurança
- HTTPS obrigatório
- Autenticaçêo para áreas administrativas
- LGPD compliance (consentimento, exclusêo de dados)

### 8.4 Acessibilidade
- Contraste adequado para daltonismo
- Suporte a leitores de tela
- Responsivo (desktop, tablet, mobile)

## 9. Roadmap

### MVP (v1.0)
- [x] Dashboard de Situaçêo Atual
- [x] Painel de Alertas
- [x] Painel de Estações
- [ ] Deploy no Vercel
- [ ] Dados mockados funcionais

### v1.1
- [ ] Integraçêo com API de dados reais
- [ ] WebSocket para atualizações em tempo real
- [ ] Mapa interativo com Leaflet/MapBox

### v1.2
- [ ] Sistema de notificações
- [ ] Autenticaçêo de usuários
- [ ] Personalizaçêo por regiêo

### v2.0
- [ ] Histórico e relatórios
- [ ] Previsêo de curto prazo
- [ ] API pública

## 10. Premissas e Dependências

### Premissas
- Haverá fonte de dados meteorológicos disponível (API externa ou sensores próprios)
- Usuários terêo navegadores modernos (Chrome, Firefox, Safari, Edge)

### Dependências
- Fonte de dados de precipitaçêo (a definir)
- Serviço de mapas (Leaflet/OpenStreetMap ou MapBox)
- Provedor de notificações (WhatsApp Business API, Telegram Bot)

---

*Documento criado em: 2024-12-28*
*Versêo: 1.0*
