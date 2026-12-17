# Julia-ACI
![image alt](https://github.com/user-attachments/assets/51fc8697-25d0-4398-81e0-46c32edfa7f1)
Agente de IA que ajuda psicólogos e terapeutas a organizar prontuários, enxergar padrões e preparar a próxima sessão. Roda no seu computador, sem enviar dados para a nuvem.

## I. Introdução
Julia-ACI (Ambient Clinical Intelligence) é um MVP em fase de testes. Nas primeiras versões, o projeto se chamava ACI. Ela não substitui o psicólogo. É um "segundo motor": complementa o seu trabalho enquanto as decisões clínicas continuam com você.

O **ACI** é um Agente de IA que desenvolvi especificamente para auxiliar *psicólogos* e *terapêutas* durante os processos de finalização dos relatórios e prontuários, ele atua como um "economizador de tempo". Ele foi desenvolvido precisamente para a automatização de tarefas específicas (ex: organizar e analisar os dados da última consulta do paciente). 

### Por que a Júlia ACI existe? 
A Júlia É um agente que pode te ajudar através de algumas formas: 
1. Analisando os Padrões **(Cognitivos e Comportamentais)** do paciente.
2. Ajudá-lo a organizar **(e analisar)** as informações e históricos do seu paciente **(otimizando na formulação do caso)**.
3. Preparar temas, materiais ou diferentes abordagens para a próxima sessão.
4. Elaborando Rascunhos.

Depois de cada sessão, o trabalho continua: evoluções, prontuários, relatórios, revisão do histórico, preparação do próximo atendimento. São tarefas necessárias, mas repetitivas, e elas consomem tempo e energia que poderiam ir para o cuidado com o paciente.

A Júlia ACI foi criada para assumir a parte mais mecânica desse trabalho, deixando para você o que exige julgamento clínico.

**O que a Júlia ACI Faz:**
- **Organiza as informações:** Reúne anotações, evoluções e documentos do paciente em um prontuário estruturado.
- **Analisa padrões:** Aponta padrões cognitivos e comportamentais que se repetem ao longo das sessões.
- **Apoia a formulação de caso**:	Sugere um rascunho de formulação a partir do histórico, indicando o que ainda falta confirmar.
- **Prepara a próxima sessão**:	Sugere pautas, temas e abordagens com base no que já foi trabalhado.
- **Gera rascunhos:**	Monta rascunhos de prontuários, evoluções e relatórios para você revisar e ajustar.

Em termos simples: ela analisa os dados, gera os relatórios e automatiza as tarefas repetitivas, para que você tenha mais tempo para o cuidado profundo com seus pacientes.

**O que a Júlia ACI não faz:**
- Não diagnostica e não substitui o julgamento clínico.
- Não atende nem conversa com o paciente. A ferramenta é para o profissional.
- Não envia informações para a nuvem nem para empresas terceiras.
- Não toma decisões. Tudo o que ela produz é rascunho, sujeito à sua revisão.


# Demonstração
Um vídeo abaixo demonstra a Júlia ACI em uso com uma paciente fictícia ("Ana"):


https://github.com/user-attachments/assets/8007c54b-7872-4680-a53a-8ce6c9f3343f


**Como funciona:**

```Seus documentos (.txt, .md, .pdf)
        │
        ▼
Busca dos trechos relevantes (RAG)  ──►  Modelo de linguagem local  ──►  Rascunho + fontes consultadas
                                          (+ seu system prompt)
```
                                          
1. Você adiciona anotações, evoluções e documentos do paciente.
2. A cada pedido, a Júlia ACI localiza os trechos mais relevantes usando RAG (Recuperação Aumentada por Geração).
3. Um modelo de linguagem leve, executado localmente, gera o rascunho seguindo as instruções do seu system prompt.
4. A resposta mostra quais fontes foram usadas, para você conferir a origem de cada informação.

**Análise da minha Demo:**
- Eu pedi ao Agente IA para organizar as anotações da Paciente "Ana" em forma de prontuário
- A IA imediatamente começou a cumprir as minhas ordens já aplicando todo o protocolo do prompt de sistema
- O Agente concluiu com **SUCESSO!!!**
  1. Organizou as informações da Paciente "Ana" (integrando todos os documentos/notas da paciente).
  2. Me forneceu um prontuário personalizado.
  3. Seguiu rigorosamente as instruções inseridas no System Prompt.

## II. Por que minha Proposta seria ideal pra um Psicólogo ou Terapêuta?
A minha proposta **(Julia-ACI)** tem como intenção principal de entregar a você **(psicólogo)** uma grande assistente, projetado para aliviar sua demanda diária com eficiência de forma pragmática. Imagino que você, como um profissional que trabalha na área da psicologia, costuma dedicar horas em tarefas monótonas e cansativas que aos poucos vai gerando sobrecarga. Esta sobrecarga não impacta apenas na sua produtividade, como também pode afetar a qualidade do atendimento (gerando estresse e desgaste cognitivo diário).


## III. Julia-ACI: Uma Agente de IA Personalizada para O Seu Fluxo de Trabalho
A Júlia **ACI** não é apenas uma Agente de IA; é também uma assistente, desenvolvida para otimizar a gestão de sua prática clínica, ajudando-o no mapeamento de padrões e no aumento da produtividade. Ele funciona como um parceiro inteligente que:
1. Analisa todos os dados
2. Gera relatórios
3. Automatiza tarefas **(liberando tempo pra você se concentrar no que realmente importa: no cuidado profundo com seus pacientes)**.

**Como funciona:**

```
Seus documentos (.txt, .md, .pdf)
        │
        ▼
Busca dos trechos relevantes (RAG)  ──►  Modelo de linguagem local  ──►  Rascunho + fontes consultadas
                                          (+ seu system prompt)
```
                                          
1. Você adiciona anotações, evoluções e documentos do paciente.
2. A cada pedido, a Júlia ACI localiza os trechos mais relevantes usando RAG (Recuperação Aumentada por Geração).
3. Um modelo de linguagem leve, executado localmente, gera o rascunho seguindo as instruções do seu system prompt.
4. A resposta mostra quais fontes foram usadas, para você conferir a origem de cada informação.

### Sobre:
**'Julia-ACI'** é basicamente um algoritmo de chatbot que roda localmente **(com um modelo de linguagem leve e otimizado)** combinado com um prompt de sistema **(que será personalizado para atender suas necessidades e estruturado para definir instruções e protocolos)**. A Júlia irá operar através das informações do paciente, as quais serão integradas e utilizadas pela agente em cada tarefa **(seguindo conforme seus comandos e instruções)** que for realizar.

### Personalização do System Prompt
O system prompt define como a Júlia ACI trabalha: nível de detalhe, formato dos documentos, protocolos e abordagem clínica. Você pode ajustá-lo às suas rotinas e ao modelo de prontuário que já utiliza. Você controla o agente e cada etapa do processo.

### Privacidade
- Tudo roda no seu computador. Nenhum dado de paciente é enviado para a nuvem.
- O uso com dados reais exige consentimento do paciente e conformidade com a LGPD e o Código de Ética. Nesta fase de testes, recomendamos usar somente casos fictícios.

### Benefícios esperados:
- ***Menos tempo com documentação***: O objetivo é reduzir de forma relevante o tempo gasto em tarefas administrativas. A medição real faz parte desta fase de testes.
- ***Informação à mão:*** O histórico fica consolidado e rastreável até a fonte.
- ***Consistência:*** Prontuários e relatórios seguem o mesmo padrão, definido por você.
- ***Tomada de Decisão Informada***: Tenha acesso rápido às informações relevantes para tomar decisões clínicas mais precisas e embasadas, melhorando a qualidade do seu atendimento.
- ***Mais energia para o atendimento***: Menos carga burocrática, mais foco no paciente.

### Tecnologias:
- **llama.cpp via llama-cpp-python** *(Para rodar o LLM)*
- **Streamlit** *(Para rodar a Interface)*
- **bge-m3** *(modelo de embeddings para a busca)*
- **Gemma 3 4B** *(formato GGUF, quantização Q4_K_M)*

### Funcionalidades:
- Análise de Dados: O **ACI** utiliza um sistema avançado de Recuperação Aumentada por Geração (RAG) para examinar documentos clínicos, identificando padrões, insights relevantes e informações cruciais que podem passar despercebidas em uma análise manual.
- Gerador de Relatórios: O **ACI** gera automaticamente relatórios detalhados e prontuários clínicos, economizando tempo e garantindo a consistência da documentação. Imagine ter um resumo conciso e preciso das informações do paciente em questão de minutos, pronto para ser revisado e utilizado na sua próxima sessão.
- Personalização do System Prompt: No coração do ACI reside o seu **"System Prompt"**. É responsável por definir a maneira como o agente irá operar, quais protocolos e instruções deverá cumprir *(podendo ajustar o nível de detalhe e personalizar as informações e insights que serão gerados pela IA para atender suas necessidades específicas e adotar todos os seus protocolos)*. Resumo: **Você tem o Controle TOTAL sobre o Agente (e sobre cada processo).**

### Instalação

Requisitos recomendados: Windows 10/11, Python 3.11 e 8 GB de RAM ou mais.


```
git clone https://github.com/[SEU-USUARIO]/[SEU-REPOSITORIO].git
cd [SEU-REPOSITORIO]
python -m venv .venv
.venv\Scripts\activate
pip install streamlit numpy pypdf llama-cpp-python
```
1. Baixe os modelos gemma-3-4b-it-Q4_K_M.gguf e bge-m3-Q8_0.gguf e coloque-os na pasta do projeto.
2. Coloque os documentos de teste na pasta documentos/ (ou envie pela barra lateral da interface).
3. Execute:
```
streamlit run main.py
```

## IV. Resumo
Julia-ACI não é apenas uma agente sofisticada; é também uma ferramenta útil, capaz de transformar a sua prática clínica, otimizar seu tempo e aumentar a qualidade de seu trabalho. É o investimento que você (como psicólogo) precisa ter para se manter competitivo, oferecer um atendimento de alta qualidade e alcançar suas metas profissionais.
