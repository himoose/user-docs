---
source_hash: 1c3ea01cdb1839a62f54440d1a1a57cc7a9c3b8dee74b90677174841371680a4
---
!!! note "Tradução automática"
    Esta página foi traduzida por IA. A versão em inglês é a versão oficial.

    [Ler em inglês](https://himoose.com/docs/integrations/hi-moose-mcp/)

# Hi, Moose MCP

## Para que serve

Visão geral, lista de ferramentas e perguntas e respostas: [himoose.com/hi-moose-mcp](https://himoose.com/pt/hi-moose-mcp/). Esta página é o guia de configuração. A [referência das ferramentas](hi-moose-mcp/tools.md) descreve cada ferramenta com o que ela recebe e o que devolve, e a [resolução de problemas](hi-moose-mcp/troubleshooting.md) cobre o dispositivo host, os trabalhos em espera e os problemas de conexão. [Segurança e tratamento de dados](hi-moose-mcp/security.md) responde às perguntas que uma análise de segurança faz antes de uma equipe conectar.

O Hi, Moose MCP permite que os apps de IA em que você já trabalha usem o Hi, Moose. Adicione-o como conector MCP no Claude, no ChatGPT ou em qualquer outro app compatível com MCP com login, entre com a sua conta Hi, Moose e peça trabalho ao Hi, Moose de dentro desse app. MCP (Model Context Protocol) é o padrão que esses apps usam para se conectar a ferramentas externas.

O trabalho roda em um dos seus próprios dispositivos, o **dispositivo host**, onde o Hi, Moose fica aberto e com a sessão iniciada. Os resultados voltam para o app e são salvos na sua [Library](../library/overview.md).

## O que um app conectado pode fazer

Com as ferramentas atuais, um app conectado pode:

- Listar seus projetos Hi, Moose
- Listar os briefs e rascunhos salvos na sua Library
- Verificar se o seu site já cobre um tema, com as páginas que o cobrem e a data do rastreamento verificado
- Criar um brief de conteúdo
- Escrever um rascunho a partir de um brief
- Atualizar conteúdo que você já tem: comparar uma página publicada, um rascunho salvo ou um texto colado com os resultados de pesquisa atuais e receber um brief de atualização com as lacunas e um rascunho revisado
- Criar uma imagem destacada, com texto alternativo para a página
- Escrever perguntas frequentes com esquema FAQPage para um rascunho salvo ou uma página do seu site
- Escrever os pontos-chave de um rascunho salvo ou de uma página do seu site
- Revisar um rascunho escrito em qualquer lugar antes de ele ser publicado: até cinco achados verificados, cada um com o trecho exato e a correção, em um formato fixo que uma pessoa pode ler ou um agente pode aplicar
- Verificar o lado técnico de uma página, publicada ou em um site de prévia antes do lançamento: se os rastreadores de busca e de IA conseguem buscá-la, se ela pode ser indexada e o que está errado no HTML dela, com uma comparação com a página que ela substitui a pedido
- Executar uma auditoria AEO de uma página publicada, um rascunho salvo ou um texto colado, com pontuações, problemas e correções propostas
- Planejar links internos para uma página, um rascunho salvo ou um texto colado: para quais páginas rastreadas ela deve apontar, com o texto âncora, e quais páginas devem apontar para ela
- Responder a "aparecemos na pesquisa com IA para este tema?" a partir dos resultados de visibilidade guardados: por motor, se a sua marca foi mencionada ou citada na última execução e antes, com um breve trecho da última resposta
- Ler o texto completo de uma resposta guardada da pesquisa com IA
- Listar as oportunidades em que vale a pena trabalhar, as mesmas linhas por prioridade do separador Oportunidades: a lacuna exata, o próximo passo, a prioridade e as provas, com o detalhe completo de qualquer linha a pedido
- Ler os dados de desempenho na Pesquisa Google da propriedade do Search Console conectada ao projeto: cliques, impressões, taxa de cliques e posição média, por consulta, página, data, país ou dispositivo, com uma comparação com um período anterior a pedido
- Transformar uma página publicada, um rascunho salvo ou um texto colado em um episódio de áudio "ouça este artigo", com o trecho do player incorporável para a página; vozes, duração, idioma e aparência do player são escolhidos na [página de configurações de áudio](https://himoose.com/pt/hi-moose-mcp/audio/) e colados no chat como uma única linha de configurações
- Restilizar o player de um episódio de áudio existente sem renderizar o áudio de novo
- Buscar o trabalho pronto

Ele não pode alterar configurações nem membros da equipe, e não pode excluir nada. Mais ferramentas estão a caminho.

## Antes de começar

1. Abra o Hi, Moose no dispositivo que deve executar o trabalho e entre na sua conta.
2. Vá em **Configurações → Hi, Moose MCP** e escolha esse dispositivo como dispositivo host do projeto. Só o proprietário da conta pode escolher o dispositivo host.
3. Copie o endereço do servidor mostrado ali:

```text
https://mcp.himoose.com/mcp
```

### Modelo para tarefas de escrita

Em **Configurações → Hi, Moose MCP** o proprietário da conta também escolhe o **modelo para tarefas de escrita**: o modelo que escreve os briefs, rascunhos, perguntas frequentes, pontos-chave, atualizações de conteúdo e auditorias AEO que um app MCP pede. As imagens destacadas usam o modelo de imagens. O padrão é o Claude Sonnet 5.5. A lista é a mesma do seletor de modelos do chat, com os modelos fora do seu plano esmaecidos; se um modelo salvo sair do seu plano mais tarde, as tarefas de escrita voltam ao padrão até você escolher outro. Os membros da equipe veem qual modelo está em uso, mas não podem alterá-lo. Uma verificação técnica de página usa esse modelo em uma parte só: a comparação com o que a página antiga obtém na Pesquisa Google e nas respostas de IA.

## Conectar no Claude

Esta seção é para o Claude.ai no navegador e o app de desktop do Claude. O Claude Code, a ferramenta de terminal, tem a própria seção mais abaixo.

1. Abra **Configurações → Conectores** (também em claude.ai/customize/connectors).
2. Escolha **Adicionar conector personalizado**. Digite um nome que vai aparecer na sua lista de conectores, por exemplo `Hi, Moose`, cole o endereço do servidor e clique em **Continuar**.

    ```text
    https://mcp.himoose.com/mcp
    ```

    ![Janela "Adicionar conector personalizado" do Claude com o nome Hi, Moose e o endereço do servidor preenchidos](../assets/images/connect-hi-moose-mcp-to-claude.webp)

3. Na tela seguinte, mantenha as configurações que o Claude detecta: **Entrar agora** em Autenticação e **Usar a identidade publicada do Claude** em Cliente OAuth. Não adicione cabeçalhos de requisição. Em Avançado, deixe o transporte em automático; o servidor usa Streamable HTTP. Clique em **Adicionar**.

4. Clique em **Conectar** ao lado de Hi, Moose MCP. Uma página do Hi, Moose abre, mostra o que o app poderá fazer e pede que você entre com a sua conta Hi, Moose.
5. Comece um chat novo e peça, por exemplo, "Liste meus projetos Hi, Moose".

Nos planos Team e Enterprise, um proprietário adiciona primeiro o conector para a organização e depois cada membro se conecta.

## Conectar no Claude Code

O Claude Code é a ferramenta de linha de comando da Anthropic para desenvolvedores. Se você usa o Claude.ai ou o app de desktop do Claude, use a seção acima. Rode isto em um terminal:

```text
claude mcp add --transport http himoose https://mcp.himoose.com/mcp
```

Depois rode `/mcp` dentro do Claude Code e siga o login.

## Conectar no ChatGPT

O ChatGPT aceita servidores MCP personalizados nos planos pagos. Os nomes dos menus mudam de vez em quando; este é o caminho atual.

1. Abra **Configurações → Apps** (chamado **Conectores** em algumas versões). Em workspaces Business e Enterprise, um proprietário pode precisar permitir conectores personalizados primeiro.
2. Escolha **Adicionar** e depois **Criar servidor MCP personalizado**. Versões antigas mostram **Criar app MCP** e podem exigir antes o **Modo desenvolvedor** nas configurações avançadas.
3. Cole o endereço do servidor, escolha **OAuth** como autenticação e salve.

    ```text
    https://mcp.himoose.com/mcp
    ```

4. Entre com a sua conta Hi, Moose na página que abre.
5. Em um chat, ative o conector para aquela conversa e peça trabalho ao Hi, Moose.

## Outros apps

Qualquer app que consiga adicionar um servidor MCP remoto com login OAuth funciona do mesmo jeito: adicione o endereço do servidor, entre com a sua conta Hi, Moose e use a partir dali.

```text
https://mcp.himoose.com/mcp
```

## Skills para Claude e ChatGPT

O Hi, Moose publica no GitHub skills gratuitas e de código aberto para otimização para mecanismos de resposta (AEO), também chamada de GEO ou AI SEO: [himoose/aeo-skills](https://github.com/himoose/aeo-skills) (licença MIT). Uma skill é uma pasta de instruções que o seu app de IA segue para um tipo específico de tarefa; estas usam o formato aberto [Agent Skills](https://agentskills.io).

São três skills, e todas funcionam pelo Hi, Moose MCP:

- `ai-visibility` lê os resultados de busca com IA que o Hi, Moose já salvou. Ela nunca executa novas verificações, não muda configurações e não publica nada. Peça, por exemplo:
    - "Crie meu painel de visibilidade na busca com IA." Este é o resultado padrão: um painel interativo em uma única página HTML. Escolha 7, 30 ou 90 dias ou as suas próprias datas, filtre por mecanismo de IA, passe o mouse sobre um gráfico para ver os números, compare a sua marca monitorada com os concorrentes, veja as respostas que deixaram a sua marca de fora e avance por uma lista de tarefas com botões **Open in Hi, Moose**. Os gráficos são salvos como PNG, os números como CSV e a página como PDF.
    - "Escreva meu relatório de visibilidade na busca com IA como texto para um e-mail." Você recebe um relatório escrito curto.
    - "No que devo trabalhar esta semana para aparecer mais na busca com IA?" Você recebe as suas correções em aberto como uma lista de tarefas ordenada por prioridade.
- `weekly-content-plan` lê a sua lista de Oportunidades, fica com o trabalho de escrita, agrupa por tema, confere o seu site e os seus briefs salvos para que nada seja escrito duas vezes e escolhe as três peças principais da semana com as evidências de cada uma. Se você pedir, prepara um brief com pesquisa para cada uma. Peça "O que devo escrever esta semana?".
- `publish-ready-draft` leva uma oportunidade ou um tema até um artigo pronto: o brief, o rascunho na voz da sua marca, a auditoria AEO com as correções de texto aplicadas, os links internos do rastreamento do seu site, os pontos-chave e as perguntas frequentes com marcação schema, e a imagem destacada. Peça "Escreva o artigo da oportunidade 3 e deixe-o pronto para publicar". Para uma página que já existe, ela atualiza a página em vez de escrever uma nova.

As skills funcionam em todos os planos. As pontuações de sentimento, narrativa e precisão de recursos fazem parte dos planos pagos; menções, citações, posição e concorrentes funcionam em todos os planos. Os briefs usam pesquisa com busca ao vivo, que os planos gratuitos recebem uma vez por dia. Como em qualquer ferramenta do Hi, Moose MCP, mantenha o Hi, Moose aberto no dispositivo host enquanto pergunta.

### Adicionar a skill no Claude.ai ou no app de desktop do Claude

1. Na [página do GitHub](https://github.com/himoose/aeo-skills), clique em **Code → Download ZIP** e descompacte o arquivo.
2. Abra a pasta `skills` e compacte em ZIP apenas a pasta da skill que você quer, por exemplo `ai-visibility`, para ter `ai-visibility.zip` com a pasta `ai-visibility` dentro. Repita para cada skill que quiser.
3. No Claude, vá em **Customize → Skills**, clique em **+**, depois em **Create skill → Upload a skill**, e escolha o ZIP.
4. Verifique se **code execution** está ativado nas configurações do Claude; as skills precisam disso.
5. Comece um chat novo, verifique se o conector do Hi, Moose está ativado nele e faça o seu pedido.

### Adicionar a skill no Claude Code

O repositório também é um plugin do Claude Code. Uma única instalação adiciona as três skills e o conector do Hi, Moose:

```text
/plugin marketplace add himoose/aeo-skills
/plugin install himoose@himoose
```

Depois execute `/mcp`, escolha `plugin:himoose:himoose` e **Authenticate** para entrar. Se você já adicionou o Hi, Moose com `claude mcp add` como mostrado acima, as mesmas ferramentas aparecem duas vezes; remova uma delas em `/mcp`. Peça com as suas palavras ou execute `/himoose:ai-visibility`, `/himoose:weekly-content-plan` ou `/himoose:publish-ready-draft`.

### Adicionar a skill no ChatGPT

As skills estão disponíveis apenas em alguns planos do ChatGPT; a OpenAI lista os workspaces Business, Enterprise, Healthcare e Edu ([Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)).

1. Conecte o Hi, Moose MCP no ChatGPT como descrito acima.
2. Adicione como skill cada pasta de skill que você quiser do repositório do GitHub, por exemplo `skills/ai-visibility`, seguindo as instruções da OpenAI para o seu workspace.
3. Em um chat, digite `@` para escolher a skill, ou simplesmente pergunte.

## Como um pedido é executado

1. O app envia o seu pedido ao Hi, Moose MCP.
2. O Hi, Moose MCP o repassa ao dispositivo host, que executa o trabalho com o rastreamento, o Brand Truth e a pesquisa do projeto.
3. O resultado volta para o app e é salvo na sua Library.

Um brief, rascunho, imagem, conjunto de perguntas frequentes ou lista de pontos-chave leva de um a três minutos; uma revisão de rascunho, de um a dois; uma verificação técnica de página, de um a três; uma auditoria AEO, de dois a quatro; uma atualização de conteúdo, de três a seis. Uma pergunta de visibilidade é respondida em poucos segundos e a lista de oportunidades em menos de um minuto. Se o app disser que o trabalho ainda está em andamento, peça para ele verificar de novo; ele busca o resultado quando estiver pronto.

Nos planos gerenciados, briefs, rascunhos, perguntas frequentes, pontos-chave, imagens destacadas, auditorias AEO e revisões de rascunho rodam na nuvem do Hi, Moose quando o projeto não tem dispositivo host ou o host não está online. Uma execução na nuvem usa o Brand Truth e a voz da marca salvos para o projeto. Ela não consegue ler o rastreamento do site nem as diretrizes de marca, que ficam no dispositivo host. Para todas as outras ferramentas, e nos planos BYOK, o app recebe uma mensagem informando que o dispositivo host está desligado ou desconectado. Uma verificação técnica de página é a única exceção: ela roda na nuvem em todos os planos, inclusive nos planos BYOK, com um limite de execuções na nuvem por conta.

Os trabalhos que rodam no dispositivo host rodam com a conta que está com a sessão iniciada nele, então a Library que eles leem e gravam é a dessa conta. A tabela **Trabalhos recentes de agentes** em Configurações mostra o que foi pedido, por qual app e se terminou.

## Desconectar um app

Vá em **Configurações → Hi, Moose MCP**. A tabela **Apps conectados** lista cada app com sessão iniciada na sua conta. **Revogar** encerra a sessão desse app. Pode levar até um minuto para valer, e o app pode se conectar de novo mais tarde. O acesso também expira sozinho depois de 30 dias sem uso.
