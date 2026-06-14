# Assistente de Vendas Inteligente - Loja de Celulares & Assistência Técnica

Este repositório contém a solução desenvolvida para o desafio de Engenharia de Prompts da DIO. O projeto consiste em um prompt estruturado que transforma um Modelo de Linguagem (LLM) em um copiloto de bastidores para vendedores do varejo mobile e técnicos de bancada.

---

## Informações do Projeto

### 1. Tema Escolhido
**Varejo de Celulares, Acessórios e Assistência Técnica Especializada.** O ecossistema foi selecionado pela alta frequência de objeções de preço (consertos vs. aparelhos novos) e pelo vasto catálogo de produtos de baixa e alta ancoragem financeira.

### 2. Usuário Principal da Solução
**Vendedores de balcão, atendentes de WhatsApp Comercial ou Técnicos de Atendimento** de lojas de smartphones.

### 3. Problema de Vendas ou Atendimento que Ela Resolve
* **Dificuldade na Qualificação:** Falta de clareza do vendedor para entender se o cliente tem perfil para um produto Premium ou de Entrada.
* **Esquecimento de Venda Casada:** Deixar de oferecer proteção (película/capinha) em telas recém-consertadas ou novos aparelhos.
* **Insegurança na Ancoragem:** Apresentar preços sem criar uma régua de comparação de valor para o cliente.

### 4. Abordagem Utilizada
**Copiloto/Assistente de Vendas de Bastidores.** A IA instrui o vendedor em tempo real sobre como abordar o cliente final de forma consultiva e persuasiva.

### 5. Base de Conhecimento Utilizada
O prompt segue estritamente a metodologia de blocos e regras apresentada em aula:
* **Matriz de Qualificação de Lead:** Divisão explícita de cenários (High Ticket vs. Low Ticket).
* **Estrutura Rígida de Resposta:** Leitura, diagnóstico, limite de 5 perguntas, caminhos de oferta bem delineados.
* **Técnica de Dupla Ancoragem:** Exibição por níveis (bom/ótimo/premium) e comparação de custo-benefício versus durabilidade.

---

## Exemplo de Conversa e Resposta Gerada

**Input do Vendedor (Cenário enviado para a IA):**
> *"O cliente veio avaliar o conserto da tela do seu Galaxy S23. Ele achou o preço do display original um pouco salgado e comentou que usa o celular o dia todo para trabalhar fazendo entregas."*

**Resposta Gerada pelo Assistente (Seguindo o formato obrigatório):**

> #### A) Leitura do interesse (resumo rápido)
> O cliente precisa consertar o Galaxy S23 (aparelho topo de linha) para voltar a trabalhar com entregas o quanto antes. O interesse imediato é funcionalidade e agilidade.
>
> #### B) Diagnóstico de oportunidade
> - **Classificação:** High ticket provável / Misto.
> - **Por quê:** O conserto de uma tela de S23 é um serviço de alto valor, e o cliente depende do aparelho para gerar renda.
> - **O que descobrir:** Se ele cogita trocar de aparelho ou se a prioridade máxima é reaver a ferramenta de trabalho rápido.
>
> #### C) Perguntas de qualificação (máximo 5)
> 1. "Entendo que o valor assusta um pouco de início, mas me conta: você precisa do aparelho pronto para rodar os apps de entrega ainda hoje?"
> 2. "Você chegou a pesquisar o preço de um celular novo com o mesmo desempenho e câmera do seu S23 para ver se compensaria a troca agora?"
>
> #### D) Oferta principal recomendada
> - **O que oferecer:** Troca da tela original com parcelamento facilitado e prioridade de entrega na bancada.
> - **Por que faz sentido:** Comprar outro aparelho do mesmo nível custaria três vezes mais que o conserto, prejudicando o caixa do cliente.
> - **Como apresentar em 1 frase:** *"Consertando sua tela original hoje, você recupera seu celular premium por uma fração do preço de um novo e não perde nenhum dia de trabalho."*
>
> #### E) Oferta complementar (cross-sell) inteligente
> - **Itens:** Película de cerâmica anti-impacto + Capa com quinas reforçadas.
> - **Encaixe:** *"Pra não quebrar de novo e proteger o seu investimento, já que você trabalha exposto na rua com o celular no suporte."*
>
> #### F) Estratégia de ancoragem (2 opções)
> - **Opção 1 (Bom/Ótimo/Premium):** Mostrar o custo de um S24 Novo (Premium), o custo de um Seminovo inferior (Ótimo) e, por fim, o valor do Conserto (Bom), evidenciando que o conserto é a escolha mais inteligente para o bolso dele.
> - **Opção 2 (Custo-benefício vs Durabilidade):** Comparar uma tela paralela sem garantia (risco de quebrar fácil e perder o toque) com a Tela Original que estamos oferecendo (máxima durabilidade para o trabalho pesado dele).

---

## Possíveis Melhorias Futuras
1. **Conexão com tabela de serviços:** Vincular o prompt à tabela dinâmica de preços da assistência técnica.
2. **Módulo Antiobjeção Automático:** Adicionar uma seção focada apenas em reverter respostas do tipo *"Vou ver com a minha esposa e volto depois"*.
