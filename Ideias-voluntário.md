Abordagem | Foco Principal | Diferencial
-- | -- | --
Versão 1 | Ferramenta de gestão  de atividades com diagnóstico de desenvolvimento e metodologia e acompanhamento de PDI | Acompanhamento da evolução profissional dos participantes
Versão 2 | Ferramenta com diagnóstico de desenvolvimento,  metodologia e gestão de PDI | Melhorar ae eficiêcnia produtividade dentro do estágio

# Versão 1: Ferramenta de gestão  de atividades com diagnóstico de desenvolvimento e metodologia e acompanhamento de PDI

## **1. Contexto**

O programa de estágio voluntário para profissionais de Produto e Tecnologia visa fornecer experiência prática para auxiliar na recolocação profissional. Como parte desse programa, os participantes foram incentivados a desenvolver uma **ferramenta de gestão de atividades**, inspirada em plataformas como **Jira e Trello**, mas simplificada e adaptada às necessidades do programa.

## **2. Problema**

As ferramentas tradicionais de gestão de tarefas focam apenas na **organização do trabalho**, sem oferecer visibilidade sobre o **desenvolvimento das habilidades** dos participantes. Isso gera os seguintes desafios:

- Participantes realizam tarefas, mas não sabem quais habilidades estão desenvolvendo.
- Mentores têm dificuldade em avaliar o nível inicial dos participantes e acompanhar seu progresso de forma clara.
- Falta de uma visão estruturada da evolução ao longo do estágio.
- Falta de sensação de progresso o que gera baixo engajamento dos participantes

## **3. Solução Proposta**

Criar uma **ferramenta de gestão de atividades** que vá além da simples organização de tarefas e inclua um **sistema de diagnóstico e acompanhamento de desenvolvimento profissional**. Essa ferramenta permitirá:

✅ **Criar e acompanhar tarefas**, como em um Trello ou Jira simplificado.

✅ **Relacionar cada tarefa a uma competência**, tornando claro quais habilidades estão sendo desenvolvidas.

✅ **Gerar um diagnóstico inicial de autoavaliação**, complementado pela avaliação do mentor.

✅ **Exibir gráficos de evolução**, permitindo aos participantes e mentores acompanharem o progresso ao longo do estágio.

✅ Gamificação de metas atingidas

A solução inicial será um protótipo em **planilha (Excel)** e, posteriormente, transformada em um **MVP no Glide**.

## **4. Benefícios Esperados**

- **Gestão de atividades personalizada**, adaptada ao contexto do estágio.
- **Clareza sobre o desenvolvimento profissional**, permitindo que os participantes enxerguem sua evolução.
- **Mentoria mais eficaz**, com dados concretos para embasar feedbacks e orientações.
- **Facilidade na recolocação**, pois os participantes terão evidências concretas do seu desenvolvimento.

## **5. Próximos Passos**

1. **Entrevistar 12 participantes** para entender seus desafios na gestão de tarefas e no acompanhamento do desenvolvimento profissional.
2. **Criar um protótipo funcional na planilha**, validando a relação entre tarefas e competências.
3. **Testar com um grupo piloto**, coletando feedbacks sobre a usabilidade e o impacto no desenvolvimento dos participantes.
4. **Transformar a planilha em um MVP no Glide**, consolidando a ferramenta.

### **6. Requisitos Técnicos**

- **Tecnologia para o protótipo**: Planilha (Excel) para o protótipo inicial.
- **Plataforma para o MVP**: Glide (para criar a versão MVP).
- **Banco de Dados**: Simples armazenamento de dados (pode ser utilizando planilhas no Google Sheets, integrado ao Glide).
- **Interatividade e Feedback**: Implementação de gráficos e painéis para visualização de dados (Glide oferece componentes como gráficos e tabelas para isso).
- **Segurança e Acessibilidade**: Garantir que os dados dos participantes e mentores sejam acessíveis apenas por usuários autorizados (usar autenticação no Glide).
- **Integrações**: Possibilidade de integração com outras ferramentas de comunicação (como Slack ou email) para feedbacks rápidos.

### **7. Funcionalidades Principais**

1. **Gestão de Tarefas**
    - Permitir que o participante **crie, edite e marque tarefas** como concluídas, de forma simples e visual.
    - Exibir uma **lista de tarefas por categoria** (ex: tarefas de desenvolvimento de produto, tarefas administrativas) com possibilidade de filtro e priorização.
2. **Relação de Tarefas com Competências**
    - Para cada tarefa, o participante poderá **associar competências** específicas que estão sendo trabalhadas (ex: "Análise de dados", "Desenvolvimento de produto").
    - **Visualização das competências** em gráficos para que o participante entenda quais áreas está evoluindo.
3. **Diagnóstico de Autoavaliação**
    - Os participantes poderão realizar uma **autoavaliação inicial**, onde eles se classificam de acordo com seu conhecimento e habilidades.
    - O mentor terá a possibilidade de fazer uma **avaliação complementar** sobre o participante.
4. **Exibição de Gráficos de Evolução**
    - Gráficos interativos mostrarão a **evolução do participante** ao longo do estágio, com base nas competências e tarefas concluídas.
    - Indicadores de **progresso** (ex: percentual de competências desenvolvidas, número de tarefas concluídas).
5. **Feedback e Orientações do Mentor**
    - Mentores terão um espaço para fornecer **feedbacks semanais** sobre o progresso do participante, indicando pontos fortes e áreas a melhorar.
    - **Notificação por email** ou através do Glide quando um feedback é fornecido.
6. **Painel de Visão Geral**
    - Painel do participante exibindo uma visão geral de suas **tarefas pendentes, concluídas** e os **feedbacks recebidos**.
    - Painel do mentor com a **evolução dos participantes** sob sua mentoria.

### **Funcionalidades Secundárias**

- **Exportação de Dados**: Permitir que os participantes ou mentores exportem relatórios de evolução em **formato Excel ou PDF**.
- **Integração com Calendário**: Adicionar tarefas no **Google Calendar** ou outra plataforma de calendário para facilitar o gerenciamento de prazos.

# Versão 2: Ferramenta para Melhorar a Experiência dos Participantes

## **1. Contexto**

O programa de estágio voluntário para profissionais de Produto e Tecnologia oferece experiência prática para ajudar na recolocação no mercado. Permitindo que participantes coloquem prática suas habilidades de criar Produtos Digitais .

## **2. Problema**

Atualmente, os participantes não possuem um sistema centralizado para **gerenciar seu avanço de conhecimento e criaçãod e um PDI com uma metodologia assertiva atividades**, o que gera desafios como:

- Falta de clareza sobre as tarefas a serem realizadas e suas prioridades.
- Dificuldade em acompanhar o próprio progresso ao longo do estágio.
- Mentores não conseguem visualizar rapidamente o que cada participante está fazendo.

## **3. Solução Proposta**

Desenvolver uma **ferramenta simples de de diagnostico, gestão e criação de PDI**, focada em melhorar a organização do trabalho dos participantes. A solução inicial será um **protótipo em planilha (Excel)** e, posteriormente, um **MVP no Glide**. O sistema permitirá:

✅ Diagnostico inicial de onde o participante está em uma jornada de analista Júnior, pleno e Sênior

✅ **Criar e acompanhar tarefas**, organizando melhor o fluxo de trabalho.

✅ **Relacionar tarefas a um status de progresso**, garantindo visibilidade sobre o que está em andamento.

✅ **Relacionar tarefas a um competency model e skill para entender quais atividades trabalham quais competências que o voluntário está trabalhando.** 

✅ **Incluir um espaço para feedbacks dos mentores**, facilitando a comunicação e o aprendizado.

Diferente de ferramentas tradicionais, essa solução será **adaptada às necessidades do estágio voluntário**, garantindo uma interface mais simples e acessível.

## **4. Benefícios Esperados**

- **Melhor organização do trabalho**, reduzindo confusão sobre tarefas e prioridades.
- **Maior transparência entre participantes e mentores**, facilitando feedbacks e alinhamentos.
- **Experiência mais estruturada**, aumentando a produtividade dentro do estágio.

## **5. Próximos Passos**

1. **Entrevistar 12 participantes** para entender os principais desafios na organização de atividades.
2. **Criar um protótipo funcional na planilha**, validando a estrutura da ferramenta.
3. **Testar com um grupo piloto**, ajustando funcionalidades conforme feedbacks.
4. **Transformar a planilha em um MVP no Glide**, consolidando a solução.

### **6. Requisitos Técnicos**

- **Tecnologia para o protótipo**: Planilha (Excel) para o protótipo inicial.
- **Plataforma para o MVP**: Glide (para criação do MVP, com foco em interação simples e intuitiva).
- **Banco de Dados**: Uso de planilhas do Google Sheets para armazenamento de dados, fácil integração com Glide.
- **Modelos de Competências e Diagnóstico**: Implementação de campos para status de progresso (usando Glide para campos de texto e status).
- **Espaço para Feedback**: Campos para inserção de feedbacks dos mentores (Glide oferece formulários e campos para comentários).
- **Segurança e Acessibilidade**: Implementação de autenticação via contas de email, garantindo a privacidade dos dados dos participantes.
- **Integrações**: Integração com Slack ou Email para notificações rápidas sobre mudanças de status ou tarefas.

### **7. Funcionalidades Principais**

1. **Diagnóstico Inicial e Progresso do Participante**
    - Cada participante preencherá um **questionário inicial** para avaliar seu nível (Júnior, Pleno, Sênior).
    - O sistema será capaz de gerar um **diagnóstico de progresso** ao longo do estágio, indicando áreas de melhoria e competências que precisam ser trabalhadas.
2. **Relação de Tarefas com Competências e Modelos de Progresso**
    - As tarefas serão **associadas a competências e habilidades** específicas que o participante está desenvolvendo (ex: “Gestão de produto”, “Programação”).
    - **Visualização do progresso** das competências trabalhadas, com barras de progresso que indicam o nível de domínio de cada competência.
3. **Feedback dos Mentores**
    - Mentores poderão fornecer **feedbacks diretos** nas tarefas, recomendando melhorias ou reconhecendo conquistas.
    - **Espaço dedicado a feedbacks** com a possibilidade de adicionar notas de texto e/ou anexar documentos.
4. **Visão Geral e Dashboard**
    - **Dashboard de produtividade** para o participante, com um resumo das tarefas atuais, próximas tarefas, progresso nas competências e feedbacks recebidos.
    - **Visão de tarefas por status** (ex: Tarefa Iniciada, Em Progresso, Concluída), para fácil visualização do andamento do trabalho.
5. **Acompanhamento e Definição de PDI**
    - O participante terá a capacidade de **criar um PDI (Plano de Desenvolvimento Individual)** com metas claras e objetivos a serem alcançados.
    - O PDI será vinculado às tarefas e competências, permitindo um **acompanhamento constante do progresso**.

### **Funcionalidades Secundárias**

- **Notificações e Alertas**: Notificações automáticas via **email ou Glide** sempre que uma tarefa for alterada ou quando o mentor fornecer um feedback.
- **Relatórios e Exportação**: Permitir que o participante exporte relatórios do PDI ou gráficos de progresso em **formato Excel ou PDF**.
- **Calendário de Tarefas**: Integrar as tarefas com uma ferramenta de **calendário** (Google Calendar ou Outlook) para organização eficiente do tempo.
