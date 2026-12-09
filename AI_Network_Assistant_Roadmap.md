# Roadmap de Desenvolvimento --- AI Network Assistant

## 1. Visão do projeto

O **AI Network Assistant** será uma plataforma de assistência
inteligente à engenharia de redes SDN, integrada com o OpenDaylight
(ODL) e Apache Karaf.

O objetivo é permitir que o engenheiro: - Dê instruções em linguagem
natural. - Consulte e compreenda a infraestrutura de rede. - Crie
propostas de arquiteturas físicas e lógicas. - Analise o impacto de
alterações. - Simule o comportamento esperado da rede. - Aprove ou
rejeite propostas. - Execute alterações autorizadas através do ODL. -
Verifique o estado da rede após a execução.

A IA funciona como assistente do engenheiro. Não substitui a decisão
humana nem possui autoridade para aprovar ou executar as próprias
propostas.

## 2. Princípios arquiteturais

1.  **Serviço externo:** o agente será desenvolvido em Python e
    comunicará com o ODL através de RESTCONF.
2.  **IA local:** o modelo será executado localmente através do Ollama,
    reduzindo a dependência de serviços externos.
3.  **Separação de responsabilidades:** o LLM interpreta e planeia;
    módulos determinísticos validam políticas, topologia e operações.
4.  **Simulação obrigatória:** nenhuma alteração operacional poderá
    avançar sem passar pela simulação definida para o tipo de alteração.
5.  **Aprovação humana:** a execução exige autorização explícita do
    engenheiro.
6.  **Auditabilidade:** propostas, aprovações, rejeições, execuções e
    resultados devem ficar registados.
7.  **Proteção de configurações:** configurações manuais protegidas não
    podem ser alteradas sem autorização específica.

## 3. Arquitetura de referência

``` text
                 WEB MANAGEMENT INTERFACE
          React / TypeScript / Cytoscape.js
                           |
                           v
                    FASTAPI BACKEND
          API Gateway / Authentication / Sessions
                           |
                           v
                  AI AGENT ORCHESTRATOR
          LLM / Planner / Context / Tool Registry
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
    TOPOLOGY ENGINE   POLICY ENGINE   SIMULATION ENGINE
    NetworkX / YANG   VLAN / ACL /     Mininet / OVS /
    Physical + Logic Routing / QoS    Automated Tests
          |                |                |
          +----------------+----------------+
                           |
                           v
                   ODL INTEGRATION
             RESTCONF / YANG / Adapters
                           |
                           v
                OPENDAYLIGHT / KARAF
             MD-SAL / OpenFlow / NETCONF
                           |
                           v
              PHYSICAL AND VIRTUAL NETWORK
          Switches / Routers / OVS / Hosts
```

### 3.1 Componentes e responsabilidades

  -----------------------------------------------------------------------
  Componente                          Responsabilidade
  ----------------------------------- -----------------------------------
  Web Management                      Interface de gestão, chat,
                                      topologia e resultados

  FastAPI Backend                     API, autenticação, sessões e
                                      comunicação entre módulos

  AI Agent Orchestrator               Coordenação do modelo, ferramentas
                                      e planeamento

  LLM Engine                          Interpretação de instruções em
                                      linguagem natural

  Tool Registry                       Catálogo de operações autorizadas
                                      que o agente pode solicitar

  Topology Engine                     Representação física e lógica da
                                      rede

  Policy Engine                       Validação determinística de
                                      políticas e restrições

  Simulation Engine                   Testes do comportamento previsto

  ODL Adapter                         Comunicação com o controlador
                                      através de interfaces suportadas

  Execution Manager                   Execução controlada de alterações
                                      autorizadas

  Monitoring                          Comparação entre estado pretendido
                                      e estado operacional

  Audit                               Registo de decisões, aprovações,
                                      alterações e resultados
  -----------------------------------------------------------------------

## 4. Roadmap de desenvolvimento

### Fase 1 --- Estudo e preparação do ambiente

**Objetivo:** conhecer a instalação ODL/Karaf e preparar o ambiente de
desenvolvimento.

**Atividades:** - Identificar a versão do OpenDaylight. - Identificar a
versão do Apache Karaf e do Java. - Verificar as features e bundles
instalados. - Identificar os serviços RESTCONF disponíveis. - Verificar
a presença do OpenFlow Plugin, NETCONF e OVSDB, quando aplicável. -
Preparar Python e o ambiente virtual. - Instalar e testar Ollama. -
Testar um modelo local adequado aos recursos do computador.

**Entregáveis:** - Inventário das versões e dependências. - Ambiente
Python funcional. - Modelo local testado. - Documento de configuração do
ambiente.

**Critério de conclusão:** ambiente identificado e preparado, com acesso
administrativo controlado ao ODL.

### Fase 2 --- Integração com OpenDaylight

**Objetivo:** permitir que o backend consulte informações reais do
controlador.

**Módulos a desenvolver:** - RESTCONF Client. - ODL Discovery Service. -
Device Inventory. - Topology Discovery. - Connection Status Monitor.

**Atividades:** - Confirmar o endpoint RESTCONF e o mecanismo de
autenticação. - Consultar o datastore operacional. - Consultar a
topologia de rede. - Identificar switches, nós, portas e ligações. -
Consultar informações operacionais disponíveis. - Interpretar os dados
YANG relevantes. - Normalizar as respostas para um modelo interno.

**Entregáveis:** - Cliente RESTCONF. - Serviço de descoberta da
topologia. - Inventário normalizado. - API interna para consulta da
infraestrutura.

**Critério de conclusão:** o backend apresenta dados que correspondem à
informação disponibilizada pelo ODL.

### Fase 3 --- Modelo de representação física e lógica

**Objetivo:** criar uma representação interna e independente da
infraestrutura.

**Modelo físico:** - Switches e routers. - Servidores e hosts. -
Interfaces e portas. - Ligações físicas. - Endereços de gestão. -
Capacidades conhecidas dos dispositivos.

**Modelo lógico:** - VLANs. - Sub-redes IPv4 e IPv6. - Gateways. -
Routing. - ACLs. - Políticas de segurança. - Serviços e dependências.

**Tecnologias propostas:** - NetworkX. - Pydantic. - YANG. - JSON. -
SQLite, inicialmente.

**Atividades:** - Definir os modelos de dados. - Construir o grafo
físico. - Construir o grafo lógico. - Relacionar interfaces físicas com
elementos lógicos. - Associar os modelos à informação descoberta no
ODL. - Identificar dados desconhecidos ou incompletos.

**Entregáveis:** - Network Knowledge Model. - Modelo físico. - Modelo
lógico. - Serviço de consulta e atualização do inventário.

**Critério de conclusão:** a infraestrutura pode ser consultada e
representada de forma consistente através do modelo interno.

### Fase 4 --- Desenvolvimento do AI Agent

**Objetivo:** transformar instruções do engenheiro em intenções e planos
estruturados.

**Módulos a desenvolver:** - LLM Engine. - Prompt Manager. - Intent
Recognition. - Tool Calling. - Planning Engine. - Context Manager.

**Atividades:** - Integrar Ollama com o backend. - Definir formatos
estruturados de entrada e saída. - Identificar intenções de rede. -
Detetar instruções ambíguas. - Solicitar os dados em falta. - Consultar
o inventário e a topologia através de ferramentas controladas. -
Produzir planos sem executar alterações.

**Exemplos de ferramentas do agente:** - `get_network_topology` -
`get_device_information` - `get_switch_ports` - `get_flow_tables` -
`create_network_plan` - `validate_network_policy` - `simulate_network`

**Entregáveis:** - Agente integrado com o modelo local. - Catálogo de
ferramentas. - Sistema de interpretação de intenções. - Gerador de
planos estruturados.

**Critério de conclusão:** o agente interpreta instruções, consulta
ferramentas autorizadas e produz planos verificáveis. Instruções
ambíguas devem gerar pedidos de esclarecimento.

### Fase 5 --- Network Policy Engine

**Objetivo:** validar tecnicamente as políticas propostas pelo agente.

**Áreas funcionais:** - VLAN e segmentação. - ACL e controlo de
acesso. - Routing. - QoS. - Policy-Based Routing. - Políticas de
segurança.

**Atividades:** - Definir um modelo formal de políticas. - Validar
parâmetros e dependências. - Detetar conflitos entre regras. - Verificar
compatibilidade com a topologia. - Verificar capacidades dos
equipamentos. - Identificar políticas que não podem ser implementadas
com os protocolos disponíveis.

**Entregáveis:** - Motor de políticas. - Regras de validação. -
Relatórios de conflitos e limitações.

**Critério de conclusão:** propostas inválidas, contraditórias ou
incompatíveis são identificadas antes da simulação.

### Fase 6 --- Network Digital Twin e simulação

**Objetivo:** testar as alterações propostas num ambiente de laboratório
antes de qualquer execução operacional.

**Tecnologias propostas:** - Mininet. - Open vSwitch. - OpenFlow. -
NetworkX. - Ferramentas de testes de conectividade e tráfego.

**Cenários a suportar progressivamente:** - Criação e segmentação de
VLANs. - Comunicação entre segmentos. - ACLs. - Caminhos de
encaminhamento. - Falhas de ligações. - Alterações de topologia. -
Isolamento de departamentos. - Impacto sobre serviços existentes.

**Atividades:** - Preparar o ambiente de emulação. - Reproduzir os
elementos suportados da topologia. - Traduzir planos em cenários de
teste. - Executar testes automatizados. - Registar resultados e
limitações. - Comparar o comportamento observado com o comportamento
esperado.

**Entregáveis:** - Ambiente de simulação. - Adaptadores para
Mininet/OVS. - Biblioteca de cenários de teste. - Relatórios de
simulação.

**Critério de conclusão:** cada tipo de alteração suportado possui
testes definidos e resultados verificáveis. A simulação deve declarar
explicitamente o que não consegue representar.

### Fase 7 --- Web Management Interface

**Objetivo:** disponibilizar as funcionalidades do agente numa interface
Web integrada.

**Tecnologias propostas:** - React. - TypeScript. - Cytoscape.js. - REST
API. - WebSocket, quando necessário.

**Páginas e funcionalidades:**

  Página             Funcionalidades
  ------------------ -------------------------------------
  Dashboard          Estado geral da infraestrutura
  Network Topology   Visualização física e lógica
  AI Assistant       Conversação com o agente
  Network Design     Criação de arquiteturas e propostas
  Simulation         Cenários, testes e resultados
  Configuration      Planos e diferenças de configuração
  Operations         Aprovações, execuções e histórico
  Monitoring         Estado operacional e alertas

**Entregáveis:** - Interface Web. - Chat integrado. - Visualização da
topologia. - Visualização de propostas. - Apresentação dos resultados da
simulação.

**Critério de conclusão:** o engenheiro consegue consultar a rede,
interagir com o agente e analisar propostas através da interface.

### Fase 8 --- Aprovação e execução controlada

**Objetivo:** permitir a aplicação de alterações autorizadas através do
ODL.

**Fluxo obrigatório:**

``` text
Instrução do engenheiro
          |
          v
Interpretação da intenção
          |
          v
Plano técnico estruturado
          |
          v
Validação das políticas
          |
          v
Simulação obrigatória
          |
          v
Apresentação da proposta
          |
          v
Decisão do engenheiro
       /       \
   Rejeitar   Aprovar
      |          |
      v          v
Manter       Pré-verificações
estado            |
existente         v
              Execução
                  |
                  v
             Pós-verificação
                  |
                  v
              Auditoria
```

**Atividades:** - Implementar o sistema de aprovação explícita. - Criar
adaptadores de configuração para as interfaces suportadas. - Definir
operações permitidas. - Implementar pré-verificações. - Implementar
controlo de alterações concorrentes. - Registar a configuração
anterior. - Implementar mecanismos de rollback. - Verificar o resultado
após a execução.

**Entregáveis:** - Execution Manager. - Sistema de aprovação e
rejeição. - Registo de auditoria. - Mecanismos de recuperação.

**Critério de conclusão:** nenhuma alteração operacional é executada sem
autorização expressa do engenheiro e sem passar pelas verificações
obrigatórias.

### Fase 9 --- Monitorização e verificação contínua

**Objetivo:** comparar o estado pretendido com o estado efetivo da
infraestrutura.

**Atividades:** - Consultar periodicamente os dados operacionais
disponíveis. - Comparar o estado pretendido e o estado configurado. -
Identificar discrepâncias. - Detetar falhas de conectividade. -
Identificar alterações externas ao agente. - Gerar propostas de
correção. - Apresentar alertas na interface Web.

**Entregáveis:** - Serviço de monitorização. - Mecanismo de deteção de
discrepâncias. - Relatórios e alertas.

**Critério de conclusão:** o agente identifica diferenças relevantes
entre o estado pretendido e o estado observado, sem corrigir
automaticamente a infraestrutura.

### Fase 10 --- Testes, segurança e documentação

**Objetivo:** validar a plataforma como uma ferramenta de engenharia de
redes.

**Testes:** - Testes unitários. - Testes de integração RESTCONF. -
Testes de interpretação de instruções. - Testes do Policy Engine. -
Testes de simulação. - Testes de aprovação e rejeição. - Testes de
execução autorizada. - Testes de rollback. - Testes de falhas de
comunicação. - Testes de autenticação e autorização. - Testes de
segurança da interface Web.

**Documentação:** - Arquitetura técnica. - Modelos de dados. - APIs. -
Instalação e configuração. - Procedimentos operacionais. - Limitações
conhecidas. - Casos de teste. - Manual do engenheiro.

**Entregável:** versão funcional, testada e documentada do AI Network
Assistant.

## 5. Marcos de desenvolvimento

  Marco                            Resultado esperado
  -------------------------------- ------------------------------------
  M1 --- ODL Discovery             Backend consulta o ODL
  M2 --- Topology Discovery        Agente obtém a topologia
  M3 --- Network Knowledge Model   Rede física e lógica representadas
  M4 --- AI Agent                  Instruções convertidas em planos
  M5 --- Policy Engine             Políticas tecnicamente validadas
  M6 --- Digital Twin              Cenários testados em laboratório
  M7 --- Web Management            Interface integrada
  M8 --- Human Approval            Aprovação e rejeição controladas
  M9 --- Controlled Execution      Alterações autorizadas aplicadas
  M10 --- Monitoring and Audit     Verificação e histórico completos

**Objetivo recomendado para o primeiro MVP:** concluir os marcos M1 a
M7. Isso permite demonstrar a descoberta da rede, interpretação de
instruções, planeamento, simulação e interface gráfica antes de
habilitar alterações na infraestrutura.

## 6. Tecnologias previstas

  Camada                      Tecnologia
  --------------------------- ----------------------------------------
  Modelo de IA                Qwen3 ou outro modelo local compatível
  Execução do modelo          Ollama
  Backend                     Python
  API                         FastAPI
  Integração SDN              RESTCONF
  Modelação de dados          YANG / Pydantic
  Grafo de rede               NetworkX
  Simulação                   Mininet / Open vSwitch
  Interface Web               React / TypeScript
  Visualização                Cytoscape.js
  Comunicação em tempo real   WebSocket
  Persistência inicial        SQLite
  Testes                      Pytest
  Controlo de versões         Git

As tecnologias são propostas iniciais. A seleção definitiva dos
adaptadores e das versões deve respeitar a versão instalada do
OpenDaylight e as capacidades reais dos equipamentos.

## 7. Organização prevista do código

``` text
AI-Network-Assistant/
|
|-- backend/
|   |-- api/
|   |-- agent/
|   |   |-- llm_engine.py
|   |   |-- planner.py
|   |   |-- tool_registry.py
|   |   |-- context_manager.py
|   |
|   |-- odl/
|   |   |-- restconf_client.py
|   |   |-- topology_discovery.py
|   |   |-- device_inventory.py
|   |
|   |-- network/
|   |   |-- physical_model.py
|   |   |-- logical_model.py
|   |   |-- topology_engine.py
|   |
|   |-- policies/
|   |-- simulation/
|   |-- execution/
|   |-- monitoring/
|   |-- security/
|   |-- audit/
|
|-- frontend/
|   |-- src/
|       |-- dashboard/
|       |-- topology/
|       |-- assistant/
|       |-- network-design/
|       |-- simulation/
|       |-- operations/
|       |-- monitoring/
|
|-- tests/
|   |-- unit/
|   |-- integration/
|   |-- simulation/
|   |-- security/
|
|-- docs/
|   |-- architecture/
|   |-- api/
|   |-- deployment/
|   |-- user-guide/
|
|-- docker/
|-- requirements.txt
|-- README.md
```

## 8. Regras de governação e segurança

As seguintes regras são obrigatórias em todas as fases:

1.  A IA pode analisar, recomendar, planear e simular.
2.  A IA não pode aprovar as próprias propostas.
3.  A simulação é obrigatória antes de qualquer alteração operacional.
4.  A aprovação deve ser explícita, atribuível a um engenheiro
    autenticado e associada a uma versão específica do plano.
5.  Uma alteração ao plano depois da aprovação invalida essa aprovação.
6.  A rejeição mantém inalterada a configuração existente.
7.  Configurações manuais protegidas não podem ser modificadas sem
    autorização específica.
8.  O agente não pode executar comandos arbitrários no terminal Karaf ou
    nos equipamentos.
9.  Todas as operações devem passar por adaptadores e funções
    previamente autorizados.
10. Todas as alterações devem possuir registos de auditoria e mecanismos
    de recuperação.
11. Falhas de simulação, validação ou comunicação impedem a execução.
12. A autorização humana nunca pode ser inferida a partir de uma
    resposta do modelo de IA.

## 9. Critérios de sucesso do projeto

O projeto será considerado funcional quando:

-   O backend conseguir comunicar com o ODL.
-   A topologia real puder ser descoberta e representada.
-   O agente compreender instruções de engenharia de redes.
-   As intenções forem convertidas em planos estruturados.
-   As políticas forem verificadas por mecanismos determinísticos.
-   As propostas puderem ser testadas num ambiente de simulação.
-   A interface Web apresentar topologia, planos e resultados.
-   O engenheiro puder aprovar ou rejeitar propostas.
-   As alterações autorizadas forem executadas através de interfaces
    suportadas.
-   O estado posterior à execução for verificado.
-   Todas as operações relevantes forem auditáveis.

## 10. Primeiro conjunto de tarefas

O desenvolvimento deve começar pela identificação do ambiente ODL/Karaf.

Executar no terminal do Karaf:

``` text
version
feature:list -i
bundle:list
```

Registar também: - Sistema operativo onde o ODL está instalado. - Versão
do Java. - Endereço e porta de gestão. - Endpoint RESTCONF. - Features
RESTCONF e OpenFlow disponíveis.

Com essas informações será possível implementar o adaptador correto, sem
assumir endpoints ou funcionalidades que possam não existir na
distribuição instalada.

------------------------------------------------------------------------

**Resultado pretendido:** uma plataforma de assistência à engenharia SDN
na qual o engenheiro descreve a arquitetura ou a alteração pretendida, o
agente consulta a infraestrutura, constrói um plano, valida as
políticas, simula o comportamento, apresenta os resultados e aguarda
autorização humana antes de qualquer execução.
