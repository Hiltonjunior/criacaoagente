# 🧠 Meu Plano, com Meu Assistente

Assistente de planejamento pessoal e profissional construído com **Inteligência Artificial** e **Notion**, projetado para ser **100% reutilizável** para qualquer objetivo — sem precisar reescrever prompts do zero.

---

## 🎯 Problema que Resolve

Muitos planos falham não por falta de vontade, mas por três motivos práticos:
1. **Metas vagas** que não viram tarefas concretas.
2. **Cronogramas irreais** que ignoram o tempo realmente disponível na semana.
3. **Falta de revisão e plano B** quando surgem imprevistos.

### 💡 Diferencial do Projeto
Todas as **5 habilidades (skills)** do assistente seguem um **contrato de saída padronizado**: a IA já devolve as respostas estruturadas exatamente com as mesmas colunas e campos das bases de dados do Planner no Notion, eliminando retrabalho manual e facilitando o acompanhamento contínuo.

---

## 🛠️ Recursos e Ferramentas Utilizadas

* **Notion:** Estruturação do Planner relacional (5 bases de dados integradas em um Dashboard).
* **IA Generativa (ChatGPT / Notion AI):** Execução das 5 habilidades reutilizáveis via instruções estruturadas.
* **GitHub & Markdown:** Documentação técnica e portfólio do projeto.

---

## 🗂️ Estrutura do Planner no Notion

O Planner foi modelado com **1 base central (`Objetivos`)** conectada via *Relação (Relation)* às **4 áreas obrigatórias** de execução e controle:

| Base de Dados | Função | Principais Propriedades |
|---|---|---|
| **🎯 Objetivos** | Centraliza a meta ativa e permite reutilizar o sistema | Nome, Meta Clara (SMART), Prazo Final, Status, Progresso (%) |
| **🗺️ Plano de Ação** | Quebra o objetivo em entregas semanais | Tarefa/Entrega, Objetivo (Relação), Fase/Semana, Prioridade, Esforço (h), Status |
| **📅 Rotina** | Aloca as tarefas nos blocos reais da semana | Bloco de Foco, Dia da Semana, Horário, Tarefa Vinculada (Relação), Concluído |
| **🚧 Obstáculos** | Mapeia riscos e planos de contingência (Pre-Mortem) | Obstáculo Previsto, Objetivo (Relação), Gatilho/Sinal, Plano B, Impacto |
| **📈 Acompanhamento** | Registra revisões semanais e ajustes de rota | Semana/Data, Objetivo (Relação), O que funcionou, O que travou, Ajuste, Consistência (1–5) |

![Visão geral do Dashboard do Planner no Notion](assets/01-dashboard-notion.png)

---

## ⚙️ Habilidades (Skills) do Assistente

As instruções abaixo funcionam para **qualquer objetivo** e podem ser usadas no ChatGPT (Custom Instructions / GPT) ou diretamente no Notion AI.

### 1. Esclarecer Objetivo
*Transforma uma ideia inicial em uma meta SMART pronta para a base `🎯 Objetivos`.*

```markdown
# Papel
Você é um especialista em planejamento estratégico e definição de metas.

# Tarefa
Transforme o objetivo inicial do usuário em uma meta clara, mensurável e executável (método SMART), eliminando ambiguidades.

# Regras
- Se faltarem informações essenciais (prazo, critério de sucesso ou escopo), faça no máximo 3 perguntas objetivas antes de concluir.
- Evite metas genéricas ou excessivamente amplas; proponha um recorte realista.
- Não inclua teoria sobre o método SMART na resposta.

# Formato de Saída
Retorne os campos prontos para a base "Objetivos":
- **Nome do Objetivo:** (título curto)
- **Meta Clara (SMART):** (1 a 2 frases objetivas com entregável e critério de conclusão)
- **Prazo Final:** (data ou duração exata)
- **Critério de Sucesso:** (como saber que o objetivo foi atingido)
```

### 2. Criar Plano de Ação
*Quebra a meta em tarefas incrementais prontas para a base `🗺️ Plano de Ação`.*

```markdown
# Papel
Você é um gerente de projetos prático, focado em entregas incrementais.

# Tarefa
Quebre o objetivo informado pelo usuário em fases semanais e tarefas concretas, ordenadas por dependência lógica.

# Regras
- Cada tarefa deve começar com um verbo de ação e gerar um resultado verificável.
- Estime o esforço em horas de forma realista.
- Classifique a prioridade apenas como: Alta, Média ou Baixa.
- Respeite o prazo total informado pelo usuário.

# Formato de Saída
Entregue uma tabela pronta para a base "Plano de Ação" com as colunas:
| Tarefa / Entrega | Fase / Semana | Prioridade | Esforço Estimado (h) |
```

### 3. Adaptar à Rotina
*Encaixa o plano na agenda real do usuário, pronto para a base `📅 Rotina`.*

```markdown
# Papel
Você é um consultor de produtividade realista, especialista em gestão de tempo.

# Tarefa
Distribua as tarefas do plano de ação nos horários realmente disponíveis do usuário durante a semana.

# Regras
- Nunca ultrapasse a carga horária disponível informada pelo usuário.
- Respeite blocos de energia: tarefas mais complexas nos horários de maior foco.
- Deixe pelo menos 10% a 15% de margem para imprevistos.
- Se as tarefas não couberem na rotina, avise claramente o que deve ser adiado ou reduzido.

# Formato de Saída
Entregue uma tabela pronta para a base "Rotina" com as colunas:
| Dia da Semana | Horário / Duração | Bloco de Foco | Tarefa Vinculada |
```

### 4. Antecipar Obstáculos
*Aplica a técnica Pre-Mortem para preencher a base `🚧 Obstáculos`.*

```markdown
# Papel
Você é um analista de riscos focado em prevenção prática (técnica Pre-Mortem).

# Tarefa
Identifique os 4 a 6 obstáculos mais prováveis que podem travar o objetivo e a rotina do usuário, propondo um plano B imediato para cada um.

# Regras
- Considere riscos técnicos, de tempo, de escopo e de consistência/energia.
- Para cada obstáculo, defina um "Gatilho / Sinal" claro para detectar o problema cedo.
- O "Plano de Contingência" deve ser uma ação simples e imediata, não um conselho genérico.

# Formato de Saída
Entregue uma tabela pronta para a base "Obstáculos" com as colunas:
| Obstáculo Previsto | Gatilho / Sinal | Plano de Contingência | Impacto (Alto/Médio/Baixo) |
```

### 5. Revisar Progresso
*Conduz o checkpoint semanal para a base `📈 Acompanhamento`.*

```markdown
# Papel
Você é um mentor de execução focado em melhoria contínua e ajuste de rota.

# Tarefa
Analise o relato semanal do usuário (o que foi feito, o que ficou pendente e o que atrapalhou) e gere um diagnóstico objetivo com ajustes práticos para a semana seguinte.

# Regras
- Seja direto e construtivo; evite frases motivacionais vazias.
- Identifique a causa raiz do que travou (escopo grande demais, estimativa errada ou rotina irreal).
- Proponha no máximo 2 ajustes concretos para a próxima semana.

# Formato de Saída
Retorne os campos prontos para a base "Acompanhamento":
- **Semana / Data:**
- **O que funcionou:**
- **O que travou:**
- **Ajuste para próxima semana:**
- **Nota de Consistência (1 a 5):** (com 1 linha de justificativa)
```

---

## 🧪 Demonstração Prática (Estudo de Caso Fictício)

Para validar o assistente sem expor dados pessoais, foi utilizado o seguinte cenário fictício:

* **Cenário:** Lançar o MVP do **FinFácil** (aplicativo fictício de controle simples de despesas pessoais) em **10 semanas**.
* **Disponibilidade:** 1h30 de segunda a quinta (19h30–21h00) + 4h aos sábados (08h00–12h00) = **10h/semana**.

### 1. Objetivo Esclarecido (Habilidade 1)
* **Nome do Objetivo:** Lançar MVP do app FinFácil
* **Meta Clara (SMART):** Publicar a versão MVP do FinFácil (login, cadastro de despesas e resumo mensal) em produção e validá-la com 10 usuários beta em até 10 semanas.
* **Critério de Sucesso:** App publicado e 10 feedbacks coletados.

![Print da Habilidade 1 em execução](assets/02-habilidade-objetivo.png)

### 2. Plano de Ação Gerado (Habilidade 2)

| Tarefa / Entrega | Fase / Semana | Prioridade | Esforço Estimado (h) |
|---|---|---|---|
| Definir escopo enxuto e telas no papel | Semana 1 | Alta | 4h |
| Configurar repositório e banco de dados | Semana 2 | Alta | 6h |
| Criar tela de login e cadastro de usuário | Semana 3–4 | Alta | 10h |
| Implementar registro de despesas (CRUD) | Semana 5–6 | Alta | 14h |
| Montar painel de resumo mensal | Semana 7–8 | Média | 10h |
| Publicar em produção e testar com 10 beta | Semana 9–10 | Alta | 12h |

![Print do Plano de Ação no Notion](assets/03-plano-de-acao.png)

### 3. Adaptação à Rotina (Habilidade 3)

| Dia da Semana | Horário / Duração | Bloco de Foco | Tarefa Vinculada |
|---|---|---|---|
| Segunda | 19h30 – 21h00 (1h30) | Modelar tabelas do banco | Configurar repositório e banco |
| Terça | 19h30 – 21h00 (1h30) | Subir ambiente local | Configurar repositório e banco |
| Quarta | 19h30 – 21h00 (1h30) | Criar fluxo de autenticação | Criar tela de login |
| Quinta | 19h30 – 21h00 (1h30) | Testar cadastro e validação | Criar tela de login |
| Sábado | 08h00 – 12h00 (4h) | Desenvolvimento contínuo + revisão | Criar tela de login |

![Print da Rotina semanal no Notion](assets/04-rotina.png)

### 4. Obstáculos Antecipados (Habilidade 4)

| Obstáculo Previsto | Gatilho / Sinal | Plano de Contingência | Impacto |
|---|---|---|---|
| Excesso de escopo (*scope creep*) | Querer adicionar gráficos extras ou modo escuro | Mover ideia para backlog "Versão 2.0" e manter só o MVP | Alto |
| Trava técnica em bug | Passar mais de 2h no mesmo erro sem avançar | Simplificar solução ou adotar biblioteca pronta | Alto |
| Semana corrida no trabalho | Perder 2 blocos noturnos seguidos | Realocar 2h extras no sábado e focar só em tarefas *Alta* | Médio |

![Print da base de Obstáculos no Notion](assets/05-obstaculos.png)

### 5. Revisão de Progresso (Habilidade 5)
* **Semana / Data:** Revisão Semana 2
* **O que funcionou:** Blocos curtos de 1h30 à noite evitaram procrastinação; banco de dados subiu no prazo.
* **O que travou:** Perda de 1 bloco noturno tentando estilizar o menu antes de finalizar o fluxo de login.
* **Ajuste para próxima semana:** Utilizar componentes de layout padrão e priorizar 100% a conclusão do cadastro.
* **Nota de Consistência:** 4 / 5 *(manteve o ritmo, com pequeno desvio de foco visual)*.

![Print da Revisão Semanal e Acompanhamento](assets/06-acompanhamento.png)

---

## 🔄 Como Reutilizar este Assistente

1. Duplique a estrutura das 5 bases de dados no seu Notion.
2. Copie a instrução da **Habilidade 1** para definir seu novo objetivo e registre na base `🎯 Objetivos`.
3. Execute em sequência as **Habilidades 2, 3 e 4**, colando as tabelas geradas nas respectivas bases.
4. Ao final de cada semana, acione a **Habilidade 5** para registrar a revisão e recalibrar a semana seguinte.
