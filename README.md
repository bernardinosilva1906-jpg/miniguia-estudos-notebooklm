# O Algoritmo da Saúde Mental: Engenharia de Dados Ocupacionais contra a Epidemia de Burnout na Nova NR-1

[![DIO Bootcamp](https://img.shields.io/badge/DIO-Bootcamp-orange.svg)](https://www.dio.me/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub repo size](https://img.shields.io/github/repo-size/User/miniguia-estudos-notebooklm.svg?color=blue)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)]()

Este repositório foi desenvolvido como projeto final para o desafio de criação de um **Caderno Temático no NotebookLM** da plataforma [DIO (Digital Innovation One)](https://www.dio.me/). O projeto aborda a convergência entre a regulamentação de Saúde e Segurança do Trabalho (SST), especificamente a nova **Norma Regulamentadora nº 01 (NR-1)**, a saúde mental ocupacional e a engenharia de dados aplicada à prevenção ativa de riscos psicossociais.

---

## 📌 Contexto e Objetivos

O estudo aqui documentado nasceu da necessidade de investigar a "inconformidade oculta" na gestão da saúde mental corporativa no Brasil. Historicamente, as empresas tratam transtornos como Burnout e depressão de forma subjetiva e individualizada. O objetivo principal deste caderno temático é analisar como a engenharia de dados e a arquitetura técnica da plataforma **Hub Prevencionista 4.0** atuam na estruturação de dados probatórios preventivos para atender às exigências regulatórias impostas pelo Ministério do Trabalho e Emprego (MTE) com a nova NR-1 (GRO/PGR).

**Objetivos de Estudo:**
* Compreender os dados macroeconômicos do INSS e do SmartLab sobre o adoecimento mental ocupacional.
* Investigar a jurisprudência trabalhista (ênfase no TRT-21) sobre o nexo causal no Burnout.
* Avaliar os critérios da Portaria MTE nº 1.419/2024 (GRO/PGR na NR-1) para riscos psicossociais coletivos.
* Analisar a viabilidade de ferramentas de coleta psicométrica (como o FRP-Br baseadas no modelo Karasek) de forma digital e automatizada.
* Definir uma governança de TI segura (LGPD por design) e uma política semântica de IA Responsável.

---

## 🗃️ Curadoria de Fontes

Para alimentar a base de conhecimento do NotebookLM, foram selecionadas **7 fontes abertas** com alto valor técnico, estatístico e jurídico:

1. **Dados de Concessão de Benefícios Ocupacionais do INSS (2024)**: Levantamento estatístico de auxílios-doença comuns e acidentários concedidos por transtornos mentais.
2. **Observatório de Segurança e Saúde no Trabalho (SmartLab)**: Mapeamento de dias de trabalho perdidos no Brasil decorrentes de licenças psiquiátricas acumuladas desde 2012.
3. **Decisões Jurisprudenciais do TRT-21 (2024-2025)**: Amostra técnica de sentenças de 1º e 2º graus analisando a caracterização de nexo causal em ações trabalhistas de Burnout.
4. **Portaria MTE nº 1.419/2024 (Ministério do Trabalho e Emprego)**: Diretrizes regulatórias que alteram o item 1.5 da NR-1, tornando obrigatória a inclusão dos riscos psicossociais organizacionais no GRO/PGR.
5. **Textos Técnicos e Pareceres do Ministério Público do Trabalho (MPT)**: Artigos da Procuradora Cirlene Luiza sobre a ineficácia das ações cosméticas e críticas à Lei nº 14.831/2024 (Certificado de Saúde Mental).
6. **White Paper Técnico da Plataforma Hub Prevencionista 4.0**: Especificações e arquitetura da stack do produto (React, TypeScript, Vite, Supabase PostgreSQL, Edge Functions).
7. **Diretrizes de IA Responsável e LGPD aplicadas à Saúde Ocupacional**: Documento de topologia de domínios (segregação de DNS) e políticas de Row-Level Security (RLS) para proteção de dados sensíveis.

---

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

A engenharia de prompts foi vital para obter respostas profundas e consistentes das fontes de dados, superando as restrições inerentes do contexto. Abaixo estão documentados os testes de prompts aplicados e as dificuldades encontradas.

### 1. Testes de Prompts e Variações

| Prompt Testado | Objetivo | Resultado |
| :--- | :--- | :--- |
| **Simples**: *"Escreva sobre a crise de saúde mental do trabalhador no Brasil."* | Obter visão panorâmica. | Resposta genérica e curta, sem citação a dados estruturados de fontes. |
| **Persona & Escopo**: *"Atue como um Engenheiro de Software Sênior e Especialista em Passivos Trabalhistas de SST. Com base estritamente nas fontes fornecidas, estruture o sumário do e-book..."* | Forçar o uso de dados macro (INSS/SmartLab) e da arquitetura do Hub Prevencionista. | **Excelente**. Gerou a estrutura macro com os 5 capítulos contendo os dados exatos (461 mil auxílios, 644M dias perdidos). |
| **Instrução Cirúrgica por Capítulo**: *"Com base no White Paper... redija o Capítulo 4... Detalhe a matemática... as dimensões de Karasek, o processamento FRP-Br e a Spec 05..."* | Desenvolver conteúdo denso de engenharia de dados do produto. | **Sucesso com Ressalvas**. A IA executou a lógica, mas indicou inconsistências de fontes (ver abaixo). |

### 2. "Cicatrizes" do Processo (Troubleshooting)

* **Desafio Encontrado (Alucinação vs. Limite de Contexto)**: Ao solicitar o desenvolvimento detalhado do Capítulo 4 (sobre o motor matemático do Hub Prevencionista 4.0), a IA identificou que os termos específicos de negócio solicitados (*Modelo de Karasek*, *instrumento FRP-Br*, *Iso-Strain* e *Spec 05*) **não constavam originalmente nas fontes primárias carregadas**.
* **Como a Cicatriz foi Tratada**: Em vez de simplesmente alucinar valores fictícios, a IA gerou um **Aviso de Consistência**, sugerindo a validação externa teórica dessas fórmulas pela equipe de dados antes da redação final. 
* **Solução**: Ajustou-se o prompt para autorizar a IA a cruzar as bases fornecidas com seus conhecimentos externos sobre o modelo psicométrico de Karasek, garantindo a integridade científica da inversão matemática na escala reversa (Spec 05).

---

## 📖 Miniguia de Estudos (Entrega Final)

Consolidação do e-book **"O Algoritmo da Saúde Mental: Engenharia de Dados Ocupacionais contra a Epidemia de Burnout na Nova NR-1"**:

### Capítulo 1: A Crise Macro Ocupacional (INSS e SmartLab)
O cenário da Saúde e Segurança do Trabalho (SST) no Brasil e no mundo enfrenta uma inflexão histórica e desafiadora. A nível global, a OIT e a OMS estimam que, anualmente, **12 bilhões de dias de trabalho** são perdidos em decorrência da depressão e da ansiedade, custando quase um trilhão de dólares à economia global.
No Brasil, os dados do INSS consolidados no SmartLab registraram, apenas em 2024, mais de **461 mil auxílios previdenciários** e cerca de **9,8 mil auxílios acidentários** diretamente vinculados a transtornos mentais, totalizando mais de **644 milhões de dias de trabalho perdidos** acumulados no país desde 2012.

Os dados mostram que as práticas tradicionais de SST falharam miseravelmente ao tratar a saúde mental como uma vulnerabilidade individual subjetiva. Programas de bem-estar pontuais, palestras motivacionais e sessões de terapia individual atuam apenas como paliativos corporativos. O verdadeiro adoecimento decorre de falhas estruturais nos processos de trabalho: jornadas excessivas, metas abusivas, falta de autonomia e sobretrabalho.

### Capítulo 2: A Anatomia Jurídica do Nexo Causal (MPT e Jurisprudências)
A negligência em gerenciar riscos psicossociais constitui um dos mais onerosos passivos trabalhistas da atualidade. Com a inclusão do Burnout no CID-11 (código QD85), a proteção da saúde mental tornou-se uma obrigação técnica.
A análise de jurisprudência do TRT-21 revela a cautela do judiciário: de 19 sentenças avaliadas entre 2024 e 2025, apenas **26,3%** (5 casos) reconheceram o Burnout como doença ocupacional. O motivo principal para a improcedência é a natureza multifatorial do adoecimento mental, exigindo perícia técnica robusta.

Entretanto, as empresas enfrentam a **inversão do ônus da prova**. Se a organização não dispuser de dados estatísticos preventivos e dinâmicos coletados antes do adoecimento, a negligência patronal é presumida. Nestes casos, o dano moral passa a ser presumido (*in re ipsa*), gerando condenações expressivas que incluem indenizações financeiras, danos existenciais e estabilidade provisória acidentária de 12 meses.

### Capítulo 3: O Novo Manual de GRO da NR-1
A publicação da **Portaria MTE nº 1.419/2024** introduziu uma virada de chave regulatória: a obrigatoriedade de incluir os riscos psicossociais no GRO (Gerenciamento de Riscos Ocupacionais) e no inventário do PGR, com vigência em **maio de 2025**. A nova diretriz exige a avaliação de riscos coletivos ligados à gestão organizacional em conjunto com a NR-17 (Ergonomia), proibindo ações meramente cartoriais.

O Ministério Público do Trabalho (MPT) rejeita o uso de "selos de fachada", como o Certificado Empresa Promotora da Saúde Mental (Lei nº 14.831/2024). Para o MPT, esses certificados são usados frequentemente como peças publicitárias que mascaram infrações trabalhistas crônicas. A conformidade regulatória agora demanda a eliminação dos fatores de risco diretamente nas condições da organização do trabalho.

### Capítulo 4: O Diferencial Técnico do Hub Prevencionista 4.0
O Hub Prevencionista 4.0 é um ecossistema de engenharia de dados (React, TypeScript, Vite e Supabase) desenhado para eliminar a subjetividade de SST. Ele realiza a transposição digital das **21 questões do instrumento FRP-Br**, calculando o risco dinâmico dos trabalhadores sob as dimensões do Modelo de Karasek:
1. **Demanda Psicológica** (pressão e ritmo de trabalho).
2. **Controle do Trabalho** (autonomia e uso de habilidades).
3. **Suporte Social** (apoio de gestores e colegas).

O backend executa a regra de negócio **Spec 05**, que inverte automaticamente as respostas de escala reversa para evitar distorções estatísticas. O sistema monitora constantemente a métrica de **Iso-Strain** (justaposição de alta demanda, baixo controle e baixo suporte). Quando o Score Global Ponderado atinge **$\ge 3.5$**, um estado de risco crítico é gerado e plotado diretamente na matriz do PGR da NR-1 de maneira automatizada.

### Capítulo 5: Infraestrutura, LGPD e Governança de Código
Lidar com dados psicossociais sensíveis exige a segurança do conceito de *Privacy by Design*:
* **Segregação de DNS**: O site institucional (`www.hubprevencionista40.com.br`) é hospedado fisicamente separado da aplicação de produção (`app.hubprevencionista40.com.br`).
* **Isolamento de Dados (RLS)**: Utiliza Row-Level Security (RLS) no Supabase PostgreSQL, assegurando isolamento lógico por tenant (empresa cliente), blindando as chaves de acesso.
* **Segurança de API**: Rotas e Edge Functions são autenticadas estritamente com tokens JWT no cabeçalho.
* **IA Responsável**: Travas semânticas no modelo de IA impedem a emissão de laudos de diagnóstico definitivos, classificando toda saída como "minuta preliminar" ou "estimativa de apoio", condicionando o valor do documento à validação e assinatura obrigatória de um profissional habilitado do SESMT.

---

## 🗂️ Glossário Conceitual

1. **RAG (Retrieval-Augmented Generation)**: Técnica de IA que busca informações em fontes e documentos externos carregados (como no NotebookLM) para fundamentar as respostas da IA Generativa, reduzindo alucinações.
2. **GRO (Gerenciamento de Riscos Ocupacionais)**: Processo contínuo de identificação, avaliação e controle de riscos previstos na NR-1.
3. **PGR (Programa de Gerenciamento de Riscos)**: O documento materializador do GRO, que contém o inventário de riscos ocupacionais e o plano de ação correspondente.
4. **Nexo Causal**: A relação de causa e efeito estabelecida entre a atividade laboral executada e o adoecimento físico ou psíquico do trabalhador.
5. **Inversão do Ônus da Prova**: Princípio processual em que o dever de provar a inocência ou a existência de um ambiente seguro é transferido para o empregador (empresa).
6. **In Re Ipsa**: Expressão jurídica para dano presumido, que independe de prova do sofrimento do indivíduo por decorrer da gravidade do próprio fato ilícito.
7. **FRP-Br**: Instrumento psicométrico validado cientificamente no Brasil para medir os Fatores de Riscos Psicossociais relacionados ao trabalho.
8. **Iso-Strain**: Condição epidemiológica crítica em que o trabalhador é submetido a altas demandas com baixo controle sobre o trabalho e pouco suporte de colegas/supervisores.
9. **Row-Level Security (RLS)**: Mecanismo de segurança de banco de dados que limita as linhas retornadas em uma query com base no usuário autenticado.
10. **Edge Functions**: Códigos e microsserviços executados próximos ao usuário final (na borda da rede), oferecendo baixa latência e melhor segurança.

---

## 🛠️ Prompts Reutilizáveis de Estudo (DIO)

Para apoiar futuras revisões ou expandir o caderno temático, utilize os seguintes prompts estruturados:

```markdown
# Prompt 1: Revisão do Impacto Regulamentar
"Atue como um Auditor Fiscal do Trabalho. Analise as alterações trazidas pela Portaria MTE 1.419/2024 na NR-1 e descreva quais as três principais não-conformidades organizacionais que as empresas cometerão ao omitir riscos psicossociais na transição para maio de 2025."

# Prompt 2: Análise de Causalidade Jurídica
"Com base na jurisprudência trabalhista atualizada de doenças ocupacionais, estruture um modelo de relatório probatório preventivo que o departamento jurídico possa utilizar para comprovar a gestão de suporte social ativa na empresa."

# Prompt 3: Cálculo e Simulação de Iso-Strain
"Simule um cenário hipotético em que uma equipe de engenharia de software atinge um score de Karasek de 4.2 em demanda, 1.8 em controle e 1.5 em suporte. Calcule o índice de Iso-Strain e sugira 3 ações corretivas de reengenharia de processos organizacionais."
```

---

## 👥 Contribuintes e Agradecimentos

* **Autor**: [Seu Nome / Portfólio](https://github.com/seu-usuario)
* **Agradecimentos**: À Digital Innovation One (DIO) e aos instrutores do Bootcamp pelo direcionamento prático do desafio.
