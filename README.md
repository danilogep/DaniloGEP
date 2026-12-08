# Danilo Evangelista

### Sistemas web, automação de dados e APIs

Desenvolvo aplicações com **Python/FastAPI, React/TypeScript e bancos de dados**.
Meu portfólio reúne sistemas de gestão, importação e validação de planilhas, análise
de dados e visão computacional. Cada projeto informa como executar, o que os testes
verificam e os limites da demonstração.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-conversar-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/danilogep)
[![Email](https://img.shields.io/badge/Email-danilo.gep@gmail.com-c14438?style=flat-square&logo=gmail&logoColor=white)](mailto:danilo.gep@gmail.com)

---

## Em destaque

O **EFV Brasil é meu principal projeto**: uma aplicação em produção, com domínio próprio,
que reúne desenvolvimento do modelo, API, interface e operação do sistema.

### EFV Brasil — triagem de adulteração em numeração de motor

[![No ar](https://img.shields.io/badge/no%20ar-efvbrasil.com.br-f0a500?style=flat-square)](https://efvbrasil.com.br)
[![Código fechado](https://img.shields.io/badge/código-fechado-5a5a5a?style=flat-square&logo=github&logoColor=white)](#)
[![PWA](https://img.shields.io/badge/formato-PWA%20instalável-5e35b1?style=flat-square)](https://efvbrasil.com.br)

<a href="https://efvbrasil.com.br">
  <img src="img/efv-brasil.png" alt="Página inicial do EFV Brasil, com um exemplo de resultado de análise" width="100%">
</a>

O maior sistema que construí, **em produção e com domínio próprio**. Um agente de
fiscalização fotografa pelo celular a numeração gravada no bloco do motor de uma
motocicleta e recebe, em segundos, uma triagem sobre a possibilidade de aquela gravação ter
sido adulterada — para decidir **se o caso merece perícia**, nunca para substituí-la.

**[efvbrasil.com.br](https://efvbrasil.com.br)** &nbsp;·&nbsp; API na versão 10.3,
modelo na 18.2 &nbsp;·&nbsp; ~20 mil linhas &nbsp;·&nbsp; Python, PyTorch e scikit-learn em
CPU

**O produto é público; o código, não.** O valor da ferramenta está em reconhecer o que o
falsificador não sabe que está errando, e publicar os critérios de decisão entregaria o
manual de como contorná-los. É a única razão de o repositório ser privado — e é por isso
que, aqui, eu falo de engenharia e não de método.

- **Visão computacional e aprendizado de máquina em um só veredito.** OCR localiza cada
  caractere, uma CNN julga a forma contra uma base de **182 templates tipográficos** do
  fabricante, e um conjunto de classificadores pesa isso junto com medidas de textura e
  geometria — 173 atributos em uma inferência que roda em CPU, para caber em deploy barato.
- **Contrato de paridade entre o treino e a produção.** Os extratores de atributo do
  back-end espelham o notebook de treino. Mudar um sem replicar no outro não quebra nada
  visivelmente — só degrada o modelo em silêncio, que é o pior tipo de defeito. Um
  *harness* de imagens-douradas compara as duas saídas e trava a divergência antes do deploy.
- **A foto ruim é recusada antes de gastar inferência.** Foco, brilho, contraste e
  resolução passam por um detector de qualidade: gravação fotografada contra o sol não vira
  um palpite com cara de resultado.
- **Segurança como requisito, não como remendo.** Senhas em bcrypt, sessão por token,
  upload validado por *magic bytes* com teto de megapixels contra bomba de descompressão,
  EXIF removido antes de persistir, limite de requisição por IP real atrás do proxy.
- **A última iteração cortou o falso alarme à metade sem perder uma única detecção.** Em
  triagem, falso positivo é tempo de agente e de cidadão parados na estrada — é o número
  que passa a importar depois que a detecção já funciona.

A interface entrega o resultado em linguagem direta e diz o que chamou atenção, em vez de
um número sozinho. Acompanha um módulo de ensino dentro do próprio app, para treinar a
análise visual de quem usa a ferramenta.

`Python` `FastAPI` `PyTorch` `scikit-learn` `EasyOCR` `OpenCV` `PWA` `Docker`

> Posso apresentar a arquitetura, o código e as decisões em uma conversa. É só pedir.

---

### Conversa — chatbot e central de atendimento

![Caixa de atendimento do Conversa, com histórico, etapas e dados do contato](img/conversa-atendimento.jpg)

Demonstração independente de automação de atendimento para uma empresa fictícia.
Permite testar FAQ por regras, coleta de orçamento com consentimento, transferência
para uma pessoa e retomada explícita do bot. A central reúne busca, filtros, resposta
manual, base editável e exportação de históricos e leads.

- **Fluxo completo:** mensagem → identificação → resposta ou coleta → transferência.
- **Controle humano:** assumir a conversa pausa efetivamente as respostas automáticas.
- **Backend local:** FastAPI e SQLite, assinatura de webhooks, normalização de eventos
  e proteção contra processamento duplicado, com payloads fictícios.
- **Validação:** 13 testes JavaScript e 16 Python, com CI no GitHub e capturas reais.

WhatsApp e Instagram são simulados na interface. O frontend estático não está ligado
ao backend local; não há integração homologada com a Meta nem IA generativa conectada.
A hospedagem demonstrativa permanece privada.

`JavaScript` `Python` `FastAPI` `SQLite` `Webhooks` `GitHub Actions`

**[Ver código, instalação e imagens](https://github.com/danilogep/conversa)** ·
[Roteiro de demonstração](https://github.com/danilogep/conversa/blob/main/docs/roteiro-demo.md) ·
[Testes automatizados](https://github.com/danilogep/conversa/actions)

---

### OpsPilot — de planilhas à gestão de clientes

![Revisão de importação com linhas válidas, erros, duplicatas e download de pendências](img/opspilot-importacao.png)

Sistema demonstrativo para organizar clientes, leads e renovações. Importa CSV/XLSX/XLS,
permite revisar as colunas antes de gravar e exporta todas as linhas rejeitadas com o
motivo para correção. Alterar o mapeamento invalida a validação anterior.

- **Fluxo verificável:** upload → revisão → validação → download de pendências → confirmação.
- **Dados e permissões:** clientes, indicadores, auditoria e papéis de acesso.
- **Assistente com fontes:** o modo padrão usa um mock local determinístico; integrações
  com provedores externos dependem de configuração. Dados de demonstração são sintéticos.

`FastAPI` `SQLAlchemy` `React` `TypeScript` `PostgreSQL` `SQLite` `Docker`

**[Experimentar a demonstração online](https://opspilot-demo-danilogep.saltyvole1024.chatgpt.site)** · [Código do sistema completo](https://github.com/danilogep/OpsPilot)

A demonstração online foi adaptada para Workers/D1: CSV, indicadores, clientes, leads,
renovações, documentos e chatbot com fontes. Cada visitante usa dados fictícios próprios.
O sistema completo Python mantém os demais formatos e integrações.

### Brisa — site comercial com atendimento digital

Site de uma empresa fictícia de climatização, com experiência responsiva, catálogo de
serviços, formulário persistente com protocolo, painel por sessão e chatbot de atendimento.
O chat orienta a solicitação e pede consentimento antes de registrar os dados. O conector
opcional de WhatsApp está implementado, mas não foi homologado com credenciais reais.

`React` `TypeScript` `Cloudflare Workers` `D1` `UI/UX`

**[Experimentar o Brisa](https://brisa-climatizacao-danilogep.saltyvole1024.chatgpt.site)**

---

### XiloScan — identificação de madeira por foto

<a href="https://github.com/danilogep/XiloScan">
  <img src="https://raw.githubusercontent.com/danilogep/XiloScan/main/docs/img/01_landing.png" width="210" align="right" alt="Tela inicial do XiloScan no celular">
</a>

Fotografe o corte de uma peça de madeira e o sistema diz de que espécie ela é.
Reconhecimento visual por *embedding* **ArcFace** sobre EfficientNet-B4, busca vetorial
**FAISS** no catálogo de **271 espécies** do Laboratório de Produtos Florestais, e um filtro
por caracteres anatômicos que reordena o ranking com o que o perito vê na lupa.

- Dataset construído do zero: scraper próprio, **893 imagens**, proveniência por campo
- API FastAPI + PyTorch · PWA em React/TS com captura guiada · Docker · **144 testes**
- Devolve `top1_ambiguo` quando a diferença para o segundo colocado é pequena — a interface
  então **exige** comparação visual antes de concluir

`PyTorch` `FAISS` `FastAPI` `React` `TypeScript` `Docker`

**[→ Ver o projeto](https://github.com/danilogep/XiloScan)**

<br clear="right">

---

### MySQL — pedidos idempotentes e preço histórico

<a href="https://github.com/danilogep/Ecommerce-SQL-Database-Specialist">
  <img src="https://raw.githubusercontent.com/danilogep/Ecommerce-SQL-Database-Specialist/main/docs/estudo-tecnico.png" width="49%" align="right" alt="Estudo técnico dos pedidos idempotentes, com cenário de concorrência e limites">
</a>

Uma requisição pode ser reenviada depois que o cliente perde a resposta. A rotina
transacional associa uma chave ao conteúdo para devolver o mesmo pedido e impedir
duplicação. Reutilizar a chave com outro conteúdo gera conflito.

- **Concorrência:** oito chamadas simultâneas com a mesma chave criam um único pedido.
- **Histórico:** o item guarda o preço da compra; reajustar o produto não muda um pedido
  existente. Itens antigos mantêm preço desconhecido em NULL.
- **Validação:** nove testes de integração com MySQL 8.4 real, cobrindo reenvio,
  conflito, rollback e dados inválidos; execução automatizada no GitHub.

A rotina recebe um produto por chamada, sem reserva de estoque ou pagamento. O projeto
também preserva o benchmark com massa de 100 mil pedidos, planos `EXPLAIN` e resultados
de índices que trouxeram ganho ou não.

`MySQL 8.4` `InnoDB` `Transações` `Docker` `Python` `pytest`

**[Ver o projeto](https://github.com/danilogep/Ecommerce-SQL-Database-Specialist)** ·
[Contrato e testes](https://github.com/danilogep/Ecommerce-SQL-Database-Specialist/blob/main/docs/pedidos-idempotentes.md) ·
[Benchmark de índices](https://github.com/danilogep/Ecommerce-SQL-Database-Specialist/blob/main/docs/benchmark.md)

<br clear="right">

---

### ViaturaAPI — gestão de frota, do banco à tela

<a href="https://github.com/danilogep/Viatura-API">
  <img src="https://raw.githubusercontent.com/danilogep/Viatura-API/main/frontend/img/02_frota.png" width="49%" align="right" alt="Tabela da frota no painel">
</a>

Sistema completo de frota: **PostgreSQL + FastAPI + React 19**, os três subindo com
`docker compose up`. **35 testes, 95% de cobertura**, rodando em SQLite na memória — quem
clona não precisa subir banco para testar.

A regra central tem arquivo de teste próprio: **veículo baixado não volta a ser alocado**.
Se voltasse, reapareceria no efetivo de uma unidade e pesaria de novo na previsão
orçamentária — que é justamente o número que a baixa deveria reduzir.

- A previsão de custo é agregada em SQL, não somada no cliente: a versão anterior somava a
  primeira página da listagem e subnotificava a partir de 100 veículos
- [Interface em React/TypeScript](https://github.com/danilogep/Viatura-API/tree/main/frontend), servida
  por nginx, com busca instantânea sobre a frota

`FastAPI` `SQLAlchemy 2.0 async` `PostgreSQL` `React 19` `Docker`

**[→ Ver o sistema e a interface](https://github.com/danilogep/Viatura-API)**

<br clear="right">

---

## APIs e análise de dados

| Projeto | Problema tratado | Implementação e validação |
| :--- | :--- | :--- |
| **[Store API — estoque concorrente](https://github.com/danilogep/TDD-Project-API-Store)** | Retiradas simultâneas não podem deixar o estoque negativo | Ajuste atômico no MongoDB, paginação limitada e validação de domínio. **46 testes** com banco real: 12 tentativas sobre saldo 5 resultam em cinco baixas aceitas e sete conflitos. [Evidências e limites](https://github.com/danilogep/TDD-Project-API-Store/blob/main/docs/evolucao-catalogo.md) |
| **[Atlas Viário — Power BI e análise web](https://danilogep.github.io/dashboard-sinistros-transito-powerbi/)** | Comparar ocorrências e gravidade sem perder a origem dos números | Filtros, períodos comparáveis, ranking com mínimo de ocorrências e exportação CSV. Pipeline com hash da fonte: 132.615 linhas recebidas, 132.614 aceitas e uma em quarentena. **12 testes**. [Código e PBIX preservado](https://github.com/danilogep/dashboard-sinistros-transito-powerbi) |
| **[Excel — qualidade e reconciliação](https://github.com/danilogep/Dashboard-Excel)** | Conferir a carga antes de interpretar o dashboard | Planilha complementar com filtros, SUMIFS, gráfico nativo, reconciliação e fonte identificada por SHA-256. **Nove testes** do pipeline; fórmulas e filtros conferidos no XLSX exportado. Dashboard original preservado |

Os dois projetos de dados usam snapshots históricos da PRF, com períodos documentados;
não são monitoramento em tempo real. A razão entre mortes e sinistros não mede risco
por exposição ao tráfego. Os READMEs descrevem a atualização manual da planilha e os
limites da camada web em relação ao PBIX. A API de estoque é uma demonstração local,
sem autenticação ou idempotência nos ajustes.

## Mais projetos

| Projeto | O que resolve | A prova |
| :--- | :--- | :--- |
| **[ETL com IA generativa](https://github.com/danilogep/etl-sinistros-ia-generativa)** | Pipeline assíncrono que cruza dados abertos de sinistros e gera alertas por LLM | Frequência calculada por ponto de rodovia, com contagem, período e empate explícitos; processamento assíncrono e modo offline |
| **[Oficina mecânica (SQL)](https://github.com/danilogep/Oficina-SQL-Database-Specialist)** | Modelagem que congela o preço praticado no momento da venda | Reajustar a tabela de preços não reescreve o histórico financeiro de nenhuma OS já fechada |

---

## Como eu trabalho

Começo pelo fluxo que o cliente precisa executar e pelas regras que podem causar
prejuízo quando falham. No OpsPilot, por exemplo, mudar o mapeamento de uma planilha
exige validar novamente antes de gravar os clientes.

Documento a instalação, os dados de demonstração e os testes necessários para
reproduzir a entrega. Diferencio aplicação demonstrativa de integração homologada e
uso em produção.

Apresento medições com o método e os limites. O benchmark de e-commerce inclui
índices que não trouxeram ganho; o XiloScan identifica as métricas que ainda precisam
ser medidas.

---

## Stack

**Back-end** Python · FastAPI · SQLAlchemy 2.0 assíncrono · Pydantic v2 · Alembic
**Dados** PostgreSQL · MySQL · MongoDB · Power BI · pandas
**ML / Visão** PyTorch · scikit-learn · timm · FAISS · OpenCV · EasyOCR
**Front-end** TypeScript · React 19 · Vite · Chakra UI
**Infra** Docker · Docker Compose · GitHub Actions · nginx · Railway
**Qualidade** pytest · pytest-asyncio · testcontainers · ruff · pre-commit

---

## Formação e contexto

**Ciência da Computação** — Gran Faculdade (em curso) · **Engenharia Mecânica** — UFPB

Venho da engenharia e de anos de operação de campo em serviço público, onde processo mal
desenhado custa tempo de gente e, às vezes, mais que isso. É de lá que vem a obsessão por
sistema que aguenta condição real: foto tirada com luz ruim, planilha com campo vazio,
banco que cresceu dez vezes desde o dia do teste.

Certificações: SQL Database Specialist · Python Back-end Developer · Ciência de Dados com
Python *(DIO)*

---

<div align="center">

### Trabalho por projeto

Escopo fechado, prazo combinado, remoto. O que eu pego:

**API e back-end** em Python/FastAPI &nbsp;·&nbsp; **Modelagem e otimização de banco** em
MySQL e PostgreSQL &nbsp;·&nbsp; **Automação e pipelines de dados** &nbsp;·&nbsp;
**Dashboards** em Power BI

Me descreva o problema em duas linhas. Respondo com escopo, prazo e orçamento —
e, se não for trabalho para mim, eu digo.

[![LinkedIn](https://img.shields.io/badge/Conversar_no_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/danilogep)
[![Email](https://img.shields.io/badge/danilo.gep@gmail.com-c14438?style=for-the-badge&logo=gmail&logoColor=white)](mailto:danilo.gep@gmail.com)

</div>
