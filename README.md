# ChatBot de Atendimento WhatsApp - Clever Systems

**Projeto academico desenvolvido por estudantes da Universidade Catolica de Brasilia (UCB)**  
**Empresa parceira: Clever Systems | Equipe: Squad 05**

---

## Indice

1. [Sobre o Projeto](#1-sobre-o-projeto)
2. [Contexto Academico](#2-contexto-academico)
3. [Problema e Motivacao](#3-problema-e-motivacao)
4. [Objetivos](#4-objetivos)
5. [Valor da Inteligencia Artificial](#5-valor-da-inteligencia-artificial)
6. [Validacao do Problema](#6-validacao-do-problema)
7. [Arquitetura e Estrutura de Arquivos](#7-arquitetura-e-estrutura-de-arquivos)
8. [Fluxo de Atendimento](#8-fluxo-de-atendimento)
   - 8.1 [Tela Inicial](#81-tela-inicial)
   - 8.2 [Problema no Sistema](#82-problema-no-sistema)
   - 8.3 [Internet Lenta](#83-internet-lenta)
   - 8.4 [Financeiro](#84-financeiro)
   - 8.5 [Falar com Atendente](#85-falar-com-atendente)
9. [Tecnologias Utilizadas](#9-tecnologias-utilizadas)
10. [Design e Identidade Visual](#10-design-e-identidade-visual)
    - 10.1 [Paleta de Cores](#101-paleta-de-cores)
    - 10.2 [Tipografia](#102-tipografia)
    - 10.3 [Layout e Componentes](#103-layout-e-componentes)
11. [Detalhamento dos Arquivos de Codigo](#11-detalhamento-dos-arquivos-de-codigo)
    - 11.1 [HTML](#111-html)
    - 11.2 [CSS](#112-css)
12. [Processo de Automacao](#12-processo-de-automacao)
13. [Prototipo no Figma](#13-prototipo-no-figma)
14. [Como Executar o Projeto](#14-como-executar-o-projeto)
15. [Possiveis Melhorias Futuras](#15-possiveis-melhorias-futuras)
16. [Equipe](#16-equipe)

---

## 1. Sobre o Projeto

Este repositorio contem o prototipo funcional de front-end de um **ChatBot de Atendimento via WhatsApp**, desenvolvido para a empresa **Clever Systems**. O projeto simula a interface visual de um atendimento automatizado pelo WhatsApp, com telas e fluxos de navegacao que representam as principais categorias de suporte ao cliente.

O sistema foi concebido como uma modelagem de chatbot com perguntas e respostas padrao voltadas ao suporte tecnico e financeiro, visando reduzir o tempo de atendimento manual e melhorar a experiencia do usuario.

O titulo interno do projeto na apresentacao e **Automacao de Atendimento**, sendo desenvolvido pelo **Squad 05** da UCB em parceria com a Clever Systems.

---

## 2. Contexto Academico

| Campo | Informacao |
|---|---|
| Instituicao | Universidade Catolica de Brasilia (UCB) |
| Empresa parceira | Clever Systems |
| Equipe | Squad 05 |
| Autor do slide de apresentacao | Brenno Silva |
| Ferramenta de apresentacao | Canva |
| Data de criacao da apresentacao | 18 de maio de 2026 |

O projeto integra uma iniciativa academica de modelagem e prototipagem de solucoes de automacao de atendimento, com foco em tecnologias de front-end e inteligencia artificial aplicada a customer service.

---

## 3. Problema e Motivacao

O atendimento ao cliente da Clever Systems era realizado de forma **manual, demorada e repetitiva**. Esse modelo gerava impactos negativos mensurados em tres frentes principais:

- **Demora no suporte:** o usuario precisava aguardar a disponibilidade de um atendente humano para resolver problemas que poderiam ser resolvidos de forma automatizada.
- **Retrabalho operacional:** atendentes repetiam o mesmo conjunto de perguntas e respostas para situacoes recorrentes, sem nenhum tipo de automacao ou triagem previa.
- **Insatisfacao do usuario:** a combinacao de tempo de espera elevado com falta de rastreabilidade das solicitacoes resultava em experiencia negativa para o cliente.

Esses pontos de dor foram validados por meio de entrevistas com agentes inteligentes baseados em personas de usuarios reais (descrito em detalhes na secao de Validacao do Problema).

---

## 4. Objetivos

**Objetivo principal:** Automatizar o atendimento inicial ao cliente via WhatsApp, resolvendo as demandas mais comuns de forma autonoma e, quando necessario, encaminhando o usuario para um atendente humano ou abrindo automaticamente uma Ordem de Servico (OS) no ClickUp.

**Objetivos especificos:**

- Criar um fluxo de conversacao guiado com as principais categorias de atendimento.
- Reduzir o tempo medio de resposta e de resolucao de problemas.
- Eliminar tarefas manuais e repetitivas da equipe de suporte.
- Gerar rastreabilidade das solicitacoes por meio da abertura automatica de OS no ClickUp.
- Prover uma interface visual fiel ao WhatsApp para facilitar a adocao pelo usuario final.

**Resultado esperado:** Resolver problemas mais rapido e, nos casos nao resolvidos automaticamente, abrir uma OS no ClickUp com os dados coletados durante o atendimento.

---

## 5. Valor da Inteligencia Artificial

A apresentacao do projeto mapeia quatro dimensoes de valor que a IA agrega ao sistema:

### 1. Automacao
Execucao do atendimento inicial e abertura automatica de Ordens de Servico no ClickUp, sem intervencao humana para os casos mais comuns.

### 2. Geracao de Conteudo
Capacidade de gerar respostas personalizadas e dinamicas conforme o contexto do usuario, indo alem de respostas estaticas pre-definidas.

### 3. Predicao
Identificacao da intencao do usuario a partir de suas mensagens e sugestao proativa de solucoes, antecipando necessidades antes mesmo de o usuario detalhar o problema.

### 4. Tempo de Resolucao
Reducao direta do tempo de resposta e, consequentemente, do tempo total de solucao do problema, impactando positivamente os indicadores de satisfacao do cliente (CSAT/NPS).

---

## 6. Validacao do Problema

A equipe conduziu um processo estruturado de validacao em tres etapas:

### Personas
Foram criadas personas baseadas em usuarios reais da Clever Systems. Essas personas foram utilizadas para guiar agentes inteligentes e simular cenarios reais de atendimento, garantindo que o fluxo do chatbot refletisse situacoes autenticas.

### Entrevistas
Com base nas personas, foram conduzidas entrevistas com agentes inteligentes que identificaram os principais pontos de dor dos usuarios:

- Demora no atendimento.
- Falta de rastreabilidade das solicitacoes.
- Excesso de processos manuais.
- Necessidade de respostas rapidas.

### Conclusao
A validacao confirmou a existencia de uma forte necessidade de automacao e de integracao com o ClickUp para uma resolucao mais rapida e dinamica dos problemas reportados pelos clientes.

---

## 7. Arquitetura e Estrutura de Arquivos

O projeto e organizado como um conjunto de paginas HTML estaticas interligadas por navegacao via links e botoes, replicando a experiencia visual de um chat no WhatsApp.

```
SQUAD5_WhatsApp/
|
|-- index.html                          # Tela inicial do chatbot (menu principal)
|-- style.css                           # Estilos globais da tela inicial
|
|-- problema_no_sistema/
|   |-- problemaNoSistema.html          # Tela de diagnostico: problema no sistema
|   |-- problemaContinua.html           # Tela quando o problema persiste
|   |-- problemaSolucionado.html        # Tela de encerramento: problema resolvido
|   |-- styleOP1.css                    # Estilos do modulo de problema no sistema
|
|-- internet_lenta/
|   |-- internetLenta.html             # Tela de diagnostico: internet lenta
|   |-- internetContinua.html          # Tela quando o problema persiste
|   |-- internetSolucionada.html       # Tela de encerramento: problema resolvido
|   |-- styleInternet.css              # Estilos do modulo de internet lenta
|
|-- financeiro/
|   |-- financeiro.html                # Menu financeiro (sub-opcoes)
|   |-- fatura.html                    # Tela de segunda via de fatura
|   |-- pagamento.html                 # Tela de problema com pagamento
|   |-- styleFinanceiro.css            # Estilos do modulo financeiro
|
|-- falar_com_atendente/
    |-- falarComAtendente.html          # Tela de transferencia para atendente humano
    |-- styleAtendente.css             # Estilos do modulo de atendente

Slides/
|-- apresentacao01-ChatBot.pdf         # Apresentacao do projeto (9 slides, Canva)
```

**Total de arquivos HTML:** 11  
**Total de arquivos CSS:** 5  
**Total de arquivos de apresentacao:** 1 (PDF, 9 paginas)

---

## 8. Fluxo de Atendimento

O chatbot opera por meio de um fluxo de navegacao em arvore de decisao. Cada tela representa um estado da conversa, e os botoes de opcao levam o usuario para o proximo estado correspondente.

### 8.1 Tela Inicial

**Arquivo:** `index.html`

O ponto de entrada do chatbot. O bot exibe uma saudacao de boas-vindas e apresenta quatro opcoes de atendimento ao usuario:

| Opcao | Destino |
|---|---|
| Problema no sistema | `problema_no_sistema/problemaNoSistema.html` |
| Internet lenta | `internet_lenta/internetLenta.html` |
| Financeiro | `financeiro/financeiro.html` |
| Falar com atendente | `falar_com_atendente/falarComAtendente.html` |

**Mensagens do bot:**
- "Ola! Bem-vindo ao suporte tecnico."
- "Como podemos ajudar voce hoje?"

---

### 8.2 Problema no Sistema

**Arquivos:** `problemaNoSistema.html`, `problemaContinua.html`, `problemaSolucionado.html`

**Fluxo:**

```
[Menu Principal]
      |
      v
[problemaNoSistema.html]
  Bot: "Aqui esta uma mensagem detalhada do que recomendamos fazer!"
      |
      |-- [Continuo com o problema] --> [problemaContinua.html]
      |         Bot: "Gostaria de falar com um de nossos atendentes?"
      |              |-- [Sim, contatar atendente] --> falarComAtendente.html
      |              |-- [Nao, voltar ao inicio] --> index.html
      |
      |-- [Problema solucionado] --> [problemaSolucionado.html]
                Bot: "Estamos felizes em ajudar!"
                     |-- [Voltar] --> index.html
```

**Observacao:** Neste modulo, a resposta de diagnostico do bot esta configurada como um texto generico de placeholder ("Aqui esta uma mensagem detalhada do que recomendamos fazer!"), indicando que o conteudo de solucao deve ser personalizado conforme as necessidades reais da Clever Systems.

---

### 8.3 Internet Lenta

**Arquivos:** `internetLenta.html`, `internetContinua.html`, `internetSolucionada.html`

**Fluxo:**

```
[Menu Principal]
      |
      v
[internetLenta.html]
  Bot: Instrucoes de solucao:
       1. Reinicie o roteador.
       2. Verifique se outros dispositivos tambem estao lentos.
       3. Aproxime-se do roteador para melhorar o sinal.
      |
      |-- [Continuo com o problema] --> [internetContinua.html]
      |         Bot: "Gostaria de falar com um de nossos atendentes?"
      |              |-- [Sim, contatar atendente] --> falarComAtendente.html
      |              |-- [Nao, voltar ao inicio] --> index.html
      |
      |-- [Problema solucionado] --> [internetSolucionada.html]
                Bot: "Que otimo! Estamos felizes em ajudar!"
                     |-- [Voltar ao inicio] --> index.html
```

**Observacao:** Este modulo e o unico que possui respostas de diagnostico concretas e detalhadas com passos de solucao numerados, servindo como referencia de como os demais modulos devem ser preenchidos.

---

### 8.4 Financeiro

**Arquivos:** `financeiro.html`, `fatura.html`, `pagamento.html`

**Fluxo:**

```
[Menu Principal]
      |
      v
[financeiro.html]
  Bot: "Qual assunto financeiro voce deseja tratar?"
      |
      |-- [Segunda via de fatura] --> [fatura.html]
      |         Bot: "Para solicitar a segunda via da sua fatura, acesse
      |               www.seusite.com.br/fatura ou informe o seu CPF..."
      |              |-- [Ainda preciso de ajuda] --> falarComAtendente.html
      |              |-- [Sim, obrigado!] --> index.html
      |
      |-- [Problema com pagamento] --> [pagamento.html]
      |         Bot: "Lamentamos pelo inconveniente. Para resolver seu
      |               problema de pagamento, precisamos verificar alguns dados."
      |              |-- [Sim, contatar atendente] --> falarComAtendente.html
      |              |-- [Nao, voltar ao inicio] --> index.html
      |
      |-- [Falar com atendente] --> falarComAtendente.html
```

**Observacao:** O link de segunda via de fatura (`www.seusite.com.br/fatura`) e um placeholder e deve ser substituido pela URL real do portal de clientes da Clever Systems.

---

### 8.5 Falar com Atendente

**Arquivo:** `falarComAtendente.html`

Tela de transicao para o atendimento humano. O bot informa o horario de atendimento e solicita o nome do usuario enquanto aguarda a conexao.

**Mensagem do bot:**
- "Tudo bem! Vou te conectar com um de nossos atendentes."
- Horario de atendimento:
  - Segunda a Sexta: 08h as 18h
  - Sabado: 08h as 12h
- "Enquanto aguarda, qual e o seu nome?"

Esta tela funciona como destino compartilhado de varios fluxos que nao conseguiram resolver o problema automaticamente. A coleta de nome esta configurada apenas como mensagem de bot (sem campo de input real), indicando que a implementacao interativa e uma etapa futura do projeto.

---

## 9. Tecnologias Utilizadas

| Tecnologia | Versao / Especificacao | Uso no Projeto |
|---|---|---|
| HTML5 | - | Estrutura de todas as telas do chatbot |
| CSS3 | - | Estilizacao e layout responsivo das telas |
| Flexbox (CSS) | - | Organizacao de layout das mensagens e botoes |
| Fontes do sistema | Arial, Helvetica, sans-serif | Tipografia do chat |
| CDN Flaticon | `cdn-icons-png.flaticon.com` | Icone do WhatsApp no cabecalho |
| Figma | - | Prototipo de alta fidelidade (linkado via QR Code na apresentacao) |
| Canva | - | Criacao da apresentacao PDF do projeto |

O projeto **nao utiliza JavaScript**, frameworks ou bibliotecas externas. Toda a logica de navegacao e realizada por links HTML entre arquivos, tornando-o completamente estatico e executavel em qualquer navegador moderno sem necessidade de servidor.

---

## 10. Design e Identidade Visual

A interface foi projetada para replicar fielmente a identidade visual do WhatsApp, proporcionando familiaridade imediata ao usuario final.

### 10.1 Paleta de Cores

| Elemento | Cor (HEX) | Descricao |
|---|---|---|
| Background da pagina | `#d9dbd5` | Cinza esverdeado claro (fundo do WhatsApp Web) |
| Background do container | `#efeae2` | Bege claro (fundo do chat) |
| Cabecalho (header) | `#075e54` | Verde escuro (cor oficial do WhatsApp) |
| Mensagem do bot | `#ffffff` | Branco |
| Mensagem do usuario | `#DCF9C1` | Verde claro (bolha de mensagem propria) |
| Botoes de opcao | `#25d366` | Verde WhatsApp |
| Botoes de opcao (hover) | `#1ebe5d` | Verde WhatsApp escurecido |
| Texto dos botoes | `#ffffff` | Branco |

### 10.2 Tipografia

- **Familia:** Arial, Helvetica, sans-serif
- **Tamanho das mensagens:** 14px
- **Altura de linha:** 1.4
- **Tamanho do titulo do cabecalho:** 18px
- **Tamanho do subtitulo do cabecalho (status):** 13px, opacidade 0.8

### 10.3 Layout e Componentes

**Container do chat:**
- Largura fixa: 380px (proporcao de smartphone)
- Altura fixa: 700px
- Border-radius: 20px
- Box-shadow: `0 5px 20px rgba(0,0,0,0.2)`
- Centralizado na tela via Flexbox

**Cabecalho:**
- Padding: 15px
- Icone do WhatsApp: 50x50px
- Display flex com gap de 15px entre icone e texto

**Baloes de mensagem:**
- Largura maxima: 80% do container
- Padding: 12px
- Border-radius: 12px
- Mensagens do bot alinhadas a esquerda (`align-self: flex-start`)
- Mensagens do usuario alinhadas a direita (`align-self: flex-end`)

**Botoes de acao:**
- Largura total (100%)
- Padding: 12px
- Border-radius: 10px
- Transicao suave: 0.3s
- Organizacao em coluna com gap de 10px

---

## 11. Detalhamento dos Arquivos de Codigo

### 11.1 HTML

Todos os arquivos HTML seguem a mesma estrutura base:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Atendimento WhatsApp</title>
  <link rel="stylesheet" href="[arquivo-css-do-modulo].css">
</head>
<body>
  <div class="container">
    <div class="topo">           <!-- Cabecalho verde com icone e status -->
    <div class="chat">           <!-- Area de mensagens -->
      <div class="mensagem bot">    <!-- Balao de mensagem do bot -->
      <div class="mensagem pessoa"> <!-- Balao de mensagem do usuario -->
      <div class="opcoes">          <!-- Botoes de acao/navegacao -->
```

**Classes CSS fundamentais:**
- `.container` - caixa principal do chat
- `.topo` - barra de cabecalho
- `.chat` - area de rolagem das mensagens
- `.mensagem.bot` - balao do bot (branco, esquerda)
- `.mensagem.pessoa` - balao do usuario (verde claro, direita)
- `.opcoes` - container dos botoes de acao
- `.opcoes button` - botoes verdes de navegacao

### 11.2 CSS

Cada modulo possui seu proprio arquivo CSS. Os arquivos `styleOP1.css`, `styleInternet.css`, `styleAtendente.css` e `styleFinanceiro.css` sao essencialmente identicos ao `style.css` raiz, com uma unica diferenca relevante: o `styleFinanceiro.css` adiciona `overflow-y: auto` e `height: calc(100% - 80px)` na classe `.chat`, permitindo rolagem vertical para acomodar mais conteudo em tela.

Esta abordagem de CSS por modulo permite customizacoes independentes no futuro sem afetar os demais fluxos.

---

## 12. Processo de Automacao

O processo de automacao completo, conforme documentado na apresentacao do projeto, segue quatro etapas sequenciais:

**Etapa 01 - Contato inicial**
O usuario entra em contato via WhatsApp e e recebido pelo sistema automatizado.

**Etapa 02 - Identificacao e triagem**
A IA identifica a necessidade do usuario e conduz perguntas guiadas para diagnosticar o problema.

**Etapa 03 - Resolucao automatica**
Caso o problema seja resolvido com as instrucoes automatizadas, o atendimento e encerrado automaticamente e um relatorio e gerado.

**Etapa 04 - Escalonamento**
Caso o problema nao seja resolvido, a IA coleta os dados da interacao e cria automaticamente uma **Ordem de Servico (OS) no ClickUp** para resolucao pela equipe tecnica humana.

O prototipo de front-end implementado neste repositorio cobre as etapas 01, 02 e o inicio das etapas 03 e 04 (identificacao do desfecho). A integracao real com o ClickUp e a geracao de relatorios sao funcionalidades previstas para implementacao futura.

---

## 13. Prototipo no Figma

Alem do prototipo funcional em HTML/CSS deste repositorio, o projeto conta com um **prototipo de alta fidelidade desenvolvido no Figma**, apresentado durante a defesa do projeto. O prototipo no Figma foi apresentado por meio de um QR Code exibido na apresentacao (slide 8), permitindo acesso rapido a versao navegavel do design.

O Figma serviu como ferramenta de validacao visual e UX antes da implementacao em codigo, garantindo que o layout e os fluxos estivessem aprovados antes do desenvolvimento.

---

## 14. Como Executar o Projeto

O projeto e completamente estatico e nao requer instalacao de dependencias, servidores ou configuracoes especiais.

**Requisitos:**
- Qualquer navegador web moderno (Google Chrome, Firefox, Edge, Safari)

**Passos para execucao local:**

1. Facar o download ou clone do repositorio.
2. Navegar ate a pasta `SQUAD5_WhatsApp/`.
3. Abrir o arquivo `index.html` diretamente no navegador (duplo clique ou arrastar para a janela do navegador).
4. Interagir com os botoes para navegar pelos fluxos de atendimento.

**Observacao importante:** Como a navegacao entre telas utiliza caminhos relativos (`href="pasta/arquivo.html"`), todos os arquivos devem estar na mesma estrutura de diretorios descrita na secao de Arquitetura. Nao mover arquivos individuais sem ajustar os links correspondentes.

**Para acesso via servidor local (opcional):**

```bash
# Usando Python (caso tenha instalado)
cd SQUAD5_WhatsApp
python -m http.server 8000
# Acessar: http://localhost:8000
```

---

## 15. Possiveis Melhorias Futuras

Com base na analise do codigo e na apresentacao do projeto, as seguintes evolucoes foram identificadas como etapas naturais do desenvolvimento:

**Front-end e UX:**
- Adicionar campo de input real para coleta do nome do usuario na tela de atendente.
- Implementar animacoes de "digitando..." para tornar a experiencia mais realista.
- Adicionar timestamps nas mensagens (horario de envio).
- Tornar o layout responsivo para diferentes tamanhos de tela (atualmente fixo em 380x700px).
- Preencher o conteudo de diagnostico do modulo "Problema no Sistema" com instrucoes reais.
- Substituir o link placeholder `www.seusite.com.br/fatura` pela URL real do portal da Clever Systems.

**Back-end e Integracao:**
- Integrar com a API do WhatsApp Business para operacao real no aplicativo.
- Implementar a abertura automatica de OS no ClickUp ao final dos fluxos nao resolvidos.
- Desenvolver sistema de geracao automatica de relatorios de atendimento.
- Adicionar inteligencia artificial para interpretacao de mensagens em texto livre (em vez de apenas botoes).
- Implementar banco de dados para historico de atendimentos.
- Criar painel administrativo para monitoramento dos atendimentos em tempo real.

**Arquitetura:**
- Migrar de paginas HTML estaticas para um framework de front-end (React, Vue) com gerenciamento de estado.
- Criar uma API de chatbot para centralizar a logica de fluxo e facilitar manutencao.
- Implementar autenticacao do usuario antes do atendimento.

---

## 16. Equipe

| Papel | Nome |
|---|---|
| Equipe de desenvolvimento | Squad 05 - UCB |
| Empresa parceira | Clever Systems |
| Instituicao | Universidade Catolica de Brasilia (UCB) |

