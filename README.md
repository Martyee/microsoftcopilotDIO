# Resumo do Aprendizado: Microsoft Copilot Studio

Neste conteúdo prático, explorei as funcionalidades essenciais do **Microsoft Copilot Studio**, uma plataforma low-code que permite a criação de copilotos (chatbots) inteligentes e personalizados. O aprendizado foi estruturado em quatro etapas principais, desde a configuração inicial até a criação de copilotos com diferentes abordagens.

### 1. Conectar e Criar uma Conta no Microsoft 365

O primeiro passo foi compreender que o Microsoft Copilot Studio é parte integrante do ecossistema da Microsoft Power Platform. Para utilizá-lo, é necessário ter uma conta de desenvolvedor do Microsoft 365 ou uma conta corporativa/de estudante. Este pré-requisito é fundamental, pois garante o acesso não apenas ao Copilot Studio, mas também a outras ferramentas integradas, como o Power Automate e o Dataverse, permitindo a criação de soluções mais robustas no futuro. A configuração inicial é simples e guiada, abrindo as portas para o ambiente de desenvolvimento.

### 2. Criar um Copilot Baseado em Modelo

A abordagem baseada em modelo é ideal para iniciar rapidamente um projeto. Aprendi que o Copilot Studio oferece templates pré-construídos que já vêm com um conjunto de **Tópicos** e **Frases de gatilho** para cenários comuns (ex: perguntas frequentes, rastreamento de pedidos).

**Principal aprendizado:** Esta é a forma mais rápida de ter um copiloto funcional. A partir do modelo, é possível personalizar os fluxos de conversa, adaptar as respostas e adicionar novas funcionalidades, o que acelera significativamente o desenvolvimento inicial. É uma excelente opção para quem está começando ou para projetos com requisitos padronizados.

### 3. Criar um Copilot Baseado em Descrição com IA (Capacidades Generativas)

Esta foi a demonstração mais impactante do poder da Inteligência Artificial. Ao criar um copiloto com esta abordagem, basta fornecer um link para uma fonte de conhecimento (como um site público ou um documento interno) e o Copilot Studio utiliza IA generativa para:

* **Analisar o conteúdo:** Ele "lê" e compreende as informações da fonte de dados.
* **Gerar Tópicos automaticamente:** Cria fluxos de conversa com base nas informações encontradas.
* **Responder perguntas de forma dinâmica:** Se uma pergunta não corresponde a um tópico específico, a IA pode gerar uma resposta em tempo real a partir da fonte de conhecimento.

**Principal aprendizado:** A IA generativa reduz drasticamente o trabalho manual de criação de conteúdo. Em vez de definir dezenas de perguntas e respostas, podemos simplesmente apontar para a documentação existente e deixar a IA fazer o trabalho pesado, garantindo que o copiloto esteja sempre atualizado com a fonte.

### 4. Criar um Copilot em Branco

Por fim, explorei a criação de um copiloto do zero ("em branco"). Esta abordagem oferece controle total sobre cada aspecto do chatbot. Começando com uma tela vazia, fui responsável por:

* Definir cada **Tópico** (assunto da conversa).
* Escrever as **Frases de gatilho** para ativar cada tópico.
* Construir o fluxo da conversa no **Canvas de criação**, utilizando nós para enviar mensagens, fazer perguntas, executar ações e usar variáveis para armazenar informações.

**Principal aprendizado:** Embora mais trabalhosa, esta abordagem é a mais poderosa para criar copilotos altamente personalizados e complexos. Ela permite desenvolver lógicas de conversação específicas para as necessidades do negócio, integrando condições, variáveis e chamadas para sistemas externos, oferecendo máxima flexibilidade.


# Resumo de aprendizado II

## 1. Criar um Copilot em Branco

O ponto de partida é sempre um projeto limpo para garantir o controle total sobre o ambiente:

* **Acessar o Copilot Studio:** Entre na plataforma com suas credenciais.
* **Iniciar Novo Copilot:** Clique na opção para "Criar um novo Copilot/Agente" (`Create a new Copilot/Agent`).
* **Configuração Inicial:**
    * **Nome:** Escolha um nome descritivo (ex: `"Assistente de Suporte"`).
    * **Idioma Principal:** Selecione o idioma (ex: `Português`).
    * **Criação:** Escolha a opção Copilot em branco (`blank`) para começar sem tópicos ou fontes de conhecimento predefinidos.

## 2. Customizar um Tópico

Tópicos definem o fluxo de conversas. A customização envolve lógica de NLU e coleta de dados:

* **Acessar a Seção de Tópicos:** No painel de navegação, selecione "Tópicos" (`Topics`).
* **Escolher/Criar Tópico:** Crie um novo tópico (ex: `"Consultar Status do Pedido"`).
* **Definir Frases de Gatilho (Trigger Phrases):** Adicione as variações de frases que ativam este tópico (ex: `"Onde está meu pedido?"`, `"Quero rastrear a entrega"`, `"Status do meu pedido"`).
* **Customizar o Fluxo (Lógica):**
    * Adicione um nó "Fazer uma Pergunta" (`Ask a question`) para obter a informação necessária.
    * **Captura de Dados:** Use uma Entidade Personalizada (ex: `@numero_pedido`) para extrair a informação e armazená-la em uma variável.
    * **Ação Externa:** Adicione um nó "Chamar uma Ação" (`Call an action`) para simular uma consulta de status em um sistema externo.
    * **Resposta Final:** Adicione um nó de Mensagem (`Message`) para comunicar o resultado ao usuário.

## 3. Personalizar uma Mensagem de Erro de Tópico

É fundamental orientar o usuário em caso de dados incorretos, melhorando a taxa de sucesso da captura de informações:

* **Acessar as Propriedades da Pergunta:** Clique no nó "Fazer uma Pergunta" no Canvas de Criação.
* **Ajustar Comportamento da Pergunta:** Navegue até a seção "Comportamento da Pergunta" (`Question Behavior`).
* **Configurar Repetição (Reprompts):** Encontre e selecione "Personalizar as Mensagens de Repetição" (`Customize Reprompts`).
* **Definir a Mensagem de Erro:**
    * **Mensagem:** Insira uma mensagem de erro clara e instrutiva. Ex: `"Parece que o formato do número do pedido está incorreto. Por favor, insira o número do seu pedido no formato XXX-12345."`
    * **Contagem de Repetição:** Defina o número de tentativas permitidas antes que o chatbot recorra ao fluxo de fallback.

## 4. Aumentar e Diminuir a Qualidade da Resposta com GenAI (Respostas Generativas)

Este passo explora como as Fontes de Conhecimento (`Knowledge Sources`) ditam a qualidade e a precisão das respostas generativas da IA.

### A. Aumentar a Qualidade (Melhorar a Precisão)

A chave é fornecer à IA um conjunto de dados confiável e restrito:

* **Restringir Fontes de Conhecimento:** No painel "IA Generativa" (`Generative AI`), adicione o URL exato da sua página de FAQ ou carregue um arquivo PDF (manual do produto) como Fonte de Conhecimento.
* **Benefício:** Limitar a busca a fontes relevantes e verificadas aumenta a precisão e a qualidade das respostas generativas.
* **Instruções de Sistema (System Prompts):** Configure a IA para responder de forma formal, objetiva e exclusivamente com base nas fontes fornecidas, refinando o tom e o conteúdo.

### B. Diminuir a Qualidade (Ampliar Demais o Escopo)

Para demonstrar o impacto de fontes inadequadas, amplie a base de dados do chatbot para incluir informações não direcionadas:

* **Adicionar Fontes Amplas/Genéricas:** No painel "IA Generativa", adicione um URL que não é específico para a sua empresa (ex: um blog genérico do setor).
* **Resultado:** A busca em fontes amplas aumenta o risco de a IA:
    * **Alucinar:** Gerar fatos inventados.
    * **Misturar Contextos:** Fornecer informações irrelevantes para o seu produto.
* **Demonstração:** Este exercício ilustra a importância de restringir as `Knowledge Sources` para manter a precisão e a confiabilidade das respostas.
