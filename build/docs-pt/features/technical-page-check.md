---
source_hash: 96117e0395627eabc92e44f26d438f8509ad45b627c30f026ca54fb986808a34
---
!!! note "Tradução automática"
    Esta página foi traduzida por IA. A versão em inglês é a versão oficial.

    [Ler em inglês](https://himoose.com/docs/features/technical-page-check/)

# Verificação técnica de página

## Para que serve

Uma verificação técnica de página examina o lado técnico de uma página: se os rastreadores de busca e de IA conseguem buscá-la, se ela pode ser indexada e o que está errado no HTML dela. Funciona em uma página publicada e em uma página de prévia ou de homologação antes do lançamento, então você pode encontrar os problemas de uma página redesenhada antes que ela substitua a página publicada.

As verificações da página são regras fixas, sem nenhum modelo envolvido, então a mesma página dá o mesmo resultado. Uma página sem nada de errado resulta em uma lista vazia, e esse é um resultado normal. A verificação está disponível em todos os planos, inclusive no gratuito.

Ela não avalia o texto nem dá pontuação à página. Use uma [auditoria de AEO](aeo-audits.md) para a auditoria de conteúdo com pontuação.

## Rodar uma verificação

1. Abra o menu **Ferramentas** e escolha **Verificação técnica de página**, ou peça no chat, por exemplo «Verifique se esta página tem problemas técnicos».
2. Informe o **Endereço da página**. Uma verificação cobre uma página. Um endereço de prévia ou de homologação funciona quando não pede senha.
3. Se esta página substitui uma existente, informe também o **Endereço da página antiga**. Este campo é opcional.
4. Clique em **Verificar esta página**. Uma verificação leva de um a três minutos.

Escolha um projeto antes de começar. A página não precisa pertencer ao site do projeto.

## O que o resultado mostra

O resultado começa com duas respostas:

- **Os rastreadores conseguem buscar esta página?** Sim, em parte ou não. A seção **Rastreadores** lista Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot e Perplexity-User. Cada linha vem das regras do `robots.txt` para esse rastreador e de uma requisição que leva o nome dele.
- **Esta página pode ser indexada?** Sim ou não, com o motivo exato: o código de status, uma tag ou um cabeçalho `noindex`, o `robots.txt` ou uma URL canônica que aponta para outra página.

Em seguida vêm os achados, divididos em **Problemas** e **Menores**. Cada achado diz o que está errado e tem três linhas: **Onde** (o elemento, a URL ou o valor exato), **Por que importa** e **Próximo passo** (o passo a dar).

A verificação cobre:

- os redirecionamentos e o tempo de resposta
- a URL canônica e o sitemap
- o que só existe depois que o JavaScript roda (texto, títulos de seção, links, título, URL canônica, dados estruturados), comparando o HTML que o servidor envia com a página carregada em um navegador
- o título, a meta descrição, as tags de compartilhamento, a tag de idioma e a tag viewport
- a quantidade de H1, a ordem dos títulos de seção, dados estruturados que não podem ser interpretados e texto de preenchimento
- imagens: um atributo alt ausente, o tamanho do arquivo, um arquivo muito maior do que o tamanho em que é exibido, largura e altura ausentes, uma imagem do topo da página configurada para carregar depois e imagens que não carregam
- links: quebrados, que redirecionam, escritos com um endereço de prévia, sem texto ou que só funcionam com JavaScript

Depois dos achados, o resultado mostra:

- **Peso da página**: o tamanho do HTML, os tokens dele como HTML bruto, os tokens do texto da página após a conversão e os tokens antes de o conteúdo principal começar. As contagens de tokens são estimativas.
- **O que foi verificado**: quantas imagens e quantos links foram verificados, se o HTML foi comparado com a página após a execução do JavaScript, se o site tem um arquivo `llms.txt` e os tipos de dados estruturados da página.
- **Não verificado**: qualquer verificação que não pôde rodar, com o motivo.

Uma página de prévia que está bloqueada para a busca é informada como não indexável, porque é isso que um rastreador vê. Desconsidere esse achado quando o bloqueio for proposital.

O resultado fica no chat. Ele não é salvo na sua [Biblioteca de artefatos](../library/overview.md).

## Comparação com a página que ela substitui

Com um endereço de página antiga, o resultado acrescenta **Comparação com a página antiga**: o que a página antiga tem e a página nova perdeu. Ela cobre o título, a meta descrição, o H1, os títulos de seção, o tamanho do texto, os links internos, os dados estruturados e a URL canônica, e se o caminho mudou e precisa de um redirecionamento.

No aplicativo para desktop, o resultado também acrescenta **O que a página antiga obtém hoje**, para os últimos 90 dias:

- os cliques, as impressões e a posição média dela no Google, e as pesquisas que vale a pena proteger, quando o [Google Search Console](../integrations/google-search-console.md) está conectado para o projeto
- quantas respostas de IA guardadas a citam, e para quais prompts, quando o projeto tem resultados de [visibilidade](../visibility/overview.md) guardados

Vale a pena proteger uma pesquisa com 10 cliques ou mais, ou com posição média entre as 10 primeiras e 100 impressões ou mais. Vale a pena proteger um prompt quando a página antiga foi citada em 3 ou mais das respostas guardadas dele e em pelo menos 10% delas.

Um modelo então compara as duas páginas. Na seção **Em risco na página nova**, ele avisa só onde a página nova não responde mais, com quaisquer palavras, a uma dessas pesquisas ou prompts. Uma segunda passagem de modelo verifica cada aviso em relação às duas páginas, e os números de um aviso vêm dos dados, nunca do modelo. Nenhum aviso é um resultado normal.

Esta parte usa o [modelo para tarefas de escrita](../integrations/hi-moose-mcp.md#modelo-para-tarefas-de-escrita) e conta no uso de modelos do seu plano. Em um plano gerenciado gratuito, ela só roda quando há um [modelo local](../getting-started/settings.md#local-model) carregado.

## Onde ela roda

- **No aplicativo para desktop**, a verificação roda no seu computador. Não há limite para o número de execuções.
- **No aplicativo web**, a verificação roda na nuvem do Hi, Moose. Uma execução na nuvem pula duas verificações de imagem (um arquivo muito maior do que o tamanho em que é exibido e uma imagem do topo da página configurada para carregar depois) e a parte sobre o que a página antiga obtém. O resultado as lista em **Não verificado**. As execuções na nuvem têm um limite por conta: 5 por minuto, e 20 por dia no plano gratuito ou 200 por dia nos planos pagos.

As requisições levam o nome de cada rastreador, mas partem do Hi, Moose. Por isso, uma regra do site que permite ou bloqueia um rastreador pelo endereço de rede dele não é visível para a verificação. Uma página protegida por senha é informada como tal, e as outras verificações descrevem então o formulário de senha.

## No Claude, no ChatGPT e em outros apps MCP

A mesma verificação está disponível para um app conectado como a ferramenta `technical_page_check`. A [referência das ferramentas](../integrations/hi-moose-mcp/tools.md#technical_page_check) lista as entradas dela e os campos do resultado.
