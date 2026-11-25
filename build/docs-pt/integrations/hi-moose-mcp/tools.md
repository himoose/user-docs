---
source_hash: 723aeeb938523997c4657fa066cdd2d3750ab24500628df41a5032c35ce2340d
---
!!! note "Tradução automática"
    Esta página foi traduzida por IA. A versão em inglês é a versão oficial.

    [Ler em inglês](https://himoose.com/docs/integrations/hi-moose-mcp/tools/)


# Referência de ferramentas

Todas as ferramentas que o Hi, Moose MCP oferece a um app conectado, com o que cada uma recebe e o que devolve. Você não chama as ferramentas diretamente: o app escolhe a ferramenta a partir do que você pede. Esta página diz o que pedir e o que esperar.

Todas as ferramentas, exceto `list_projects` e `get_result`, recebem um **projeto**, pelo nome mostrado no Hi, Moose. Diga o nome do projeto no pedido quando tiver mais de um, por exemplo "para o projeto Acme".

## Quanto tempo leva

| Ferramenta | Tempo típico |
|---|---|
| Listar projetos, briefs, rascunhos | Alguns segundos |
| Verificar cobertura do site | Menos de um minuto |
| Encontrar páginas do site | Cerca de um minuto; alguns minutos em um site grande |
| Verificação de visibilidade, ler uma resposta | Alguns segundos |
| Lista de oportunidades | De alguns segundos a um minuto |
| Análise de lacunas com um concorrente | De um a dois minutos |
| Lista de acompanhamento, resumo de visibilidade, lista de resultados | Alguns segundos |
| Verificação da conexão com o Search Console, consulta ao Search Console | Alguns segundos |
| Brief de conteúdo, rascunho, perguntas frequentes, pontos-chave, imagem destacada | De um a três minutos |
| Revisão de rascunho | De um a dois minutos |
| Verificação técnica de página | De um a três minutos |
| Auditoria AEO | De dois a quatro minutos |
| Atualização de conteúdo | De três a seis minutos |
| Links internos | Cerca de um minuto |
| Episódio de áudio | 5 minutos para curto, 9 para padrão, 15 para profundo |

Quando uma ferramenta demora mais do que o app está disposto a esperar, ela responde "ainda em andamento" com um id de trabalho. O app então usa `get_result` para buscar o trabalho pronto; peça para ele verificar de novo se não fizer isso.

## Projetos e Library

### list_projects

Lista os projetos Hi, Moose em que você pode trabalhar. Todas as outras ferramentas precisam de um projeto, então o app normalmente chama esta primeiro.

Peça: "Liste meus projetos Hi, Moose."

### list_briefs

Lista os briefs de conteúdo salvos na Library de um projeto, do mais recente para o mais antigo, até 50. Use quando você se referir a um brief feito antes.

Peça: "Mostre os briefs salvos para a Acme."

### list_drafts

Lista os rascunhos salvos na Library de um projeto, do mais recente para o mais antigo, até 50.

Peça: "Quais rascunhos eu tenho na Acme?"

### get_result

Busca o trabalho iniciado por outra ferramenta, pelo id do trabalho. Espera até um minuto para ele terminar. O app chama esta ferramenta sozinho; você só precisa dela quando o app disser que o trabalho ainda está em andamento e você quiser que ele verifique de novo.

## Cobertura do site

### check_site_coverage

Verifica no rastreamento mais recente do seu site se há páginas que já cobrem um ou mais temas.

| Entrada | Obrigatório | Significado |
|---|---|---|
| topics | sim | De uma a quinze frases curtas, como "geração de SBOM para Python" |
| parentTopic | não | O assunto mais amplo a que os temas pertencem, usado para julgar cobertura parcial |

Para cada tema ela responde **covered**, **partial**, **uncovered** ou **unknown**, com os URLs das páginas mais próximas como evidência e a data do rastreamento verificado. Unknown significa que a verificação não pôde rodar para aquele tema, não que o site não o cobre.

Peça: "Nosso site já cobre SCA vs SAST?"

### find_site_pages

Lista todas as páginas do rastreamento mais recente do seu site relacionadas com um tema, para um inventário de conteúdo ou uma revisão do que já existe. O Hi, Moose pontua cada página indexada em relação ao tema; depois um modelo verifica cada candidata e descarta as páginas que só têm uma palavra em comum com ele.

| Entrada | Obrigatório | Significado |
|---|---|---|
| topic | sim | Uma frase curta, como "geração de SBOM", com até 200 caracteres |
| limit | não | Uma lista mais curta, quando você quer só as páginas mais próximas. Sem ele você recebe todas as páginas relacionadas, até 500. |
| urlContains | não | Só as páginas cujo URL contém este texto, por exemplo "/learn/" |
| includePassages | não | Retorna também o trecho de cada página que melhor correspondeu ao tema. Deixa o resultado bem mais longo. Padrão false. |

Retorna as páginas relacionadas, da mais próxima à menos próxima, cada uma com URL, título, pontuação de similaridade, tipo de página e datas, além de quantas páginas foram verificadas, se a lista foi cortada e a data do rastreamento. Use `check_site_coverage` quando a pergunta for se um tema está coberto.

Peça: "Liste todas as páginas que temos sobre geração de SBOM."

## Conteúdo

### create_content_brief

Cria um brief de conteúdo informado pela pesquisa: objetivo, público, justificativa, grupos de palavras-chave, estrutura recomendada e restrições, com base em resultados de pesquisa ao vivo, no rastreamento do seu site, nas diretrizes de marca e no Brand Truth.

| Entrada | Obrigatório | Significado |
|---|---|---|
| topic | sim | O tema, a pergunta ou o título provisório, até 400 caracteres |
| targetUrl | não | A página do seu site para a qual o brief é feito |
| templateType | não | O tipo de conteúdo: "Blog post", "Landing page", "Comparison page", "Guide" |
| guidance | não | Requisitos decididos em outro lugar: ângulo, pontos obrigatórios, tom. Até 4.000 caracteres. |
| opportunityId | não | O id de uma linha de `visibility_list_opportunities`. O Hi, Moose no dispositivo host procura a linha, acrescenta ao brief as evidências da lacuna e lê as páginas que os motores de resposta citaram para ela. |
| referenceUrls | não | Até 6 URLs de páginas que os motores de resposta citaram para este tema, normalmente as fontes dessa linha de oportunidade. O Hi, Moose lê cada página por completo e a entrega ao brief como fonte de referência. Funciona no dispositivo host e na nuvem. |

Devolve o brief como texto mais um id de brief que a ferramenta de rascunho usa. Salvo na Library. Quando o brief parte de uma oportunidade, a lista "Dados usados" do brief mostra quantas dessas páginas citadas foram lidas, com a contagem de palavras.

Peça: "Escreva um brief de conteúdo para um guia de geração de SBOM para equipes Python."

### create_draft

Escreve um primeiro rascunho publicável a partir de um brief, na voz da sua marca, com base no brief, no Brand Truth e nas diretrizes de marca, com links internos escolhidos a partir do rastreamento do seu site e uma passagem de polimento.

| Entrada | Obrigatório | Significado |
|---|---|---|
| briefId | um dos dois | Um brief feito no Hi, Moose |
| brief | um dos dois | Um brief escrito em outro lugar, como texto, até 60.000 caracteres |
| briefTitle | não | O título provisório, ao passar um brief como texto |
| templateType | não | O tipo de conteúdo, ao passar um brief como texto |
| guidance | não | Requisitos extras, até 4.000 caracteres |

Devolve o rascunho como texto mais um id de rascunho. Salvo na Library.

Peça: "Escreva o artigo a partir daquele brief." ou "Aqui está um brief que eu escrevi, faça o rascunho para a Acme: ..."

### refresh_content

Atualiza conteúdo que você já tem. O Hi, Moose lê o conteúdo atual, identifica a consulta de pesquisa que ele mira (ou usa a que você informar), executa a mesma pesquisa ao vivo de um brief de conteúdo para essa consulta e compara os dois: o que ainda funciona, o que parece desatualizado, fatos a atualizar, o que as páginas ranqueadas e citadas cobrem e o seu conteúdo não cobre, e as perguntas que as pessoas fazem e ele não responde.

| Entrada | Obrigatória | Significado |
|---|---|---|
| url | uma das três | A página publicada. A melhor opção, porque a comparação usa exatamente o que está no ar. |
| draftId | uma das três | Um rascunho salvo |
| content | uma das três | O conteúdo atual como texto, até 60.000 caracteres |
| title | não | O título, quando você passa o conteúdo como texto |
| targetQuery | não | A pergunta ou consulta de pesquisa que o conteúdo atualizado deve vencer, até 200 caracteres. Sem ela, o Hi, Moose detecta a consulta principal a partir do conteúdo e a indica no resultado. |
| templateType | não | O tipo de conteúdo, como "Post de blog" ou "Página de destino" |
| guidance | não | Requisitos para a atualização: seções a manter, pontos a acrescentar, tom. Até 4.000 caracteres. |

Retorna duas coisas, ambas salvas na Library: um brief de atualização (a comparação, uma lista de mudanças e um brief de conteúdo completo para a versão atualizada) e um rascunho revisado que mantém a estrutura, a voz e os links atuais e aplica as mudanças. Baixe o brief na Library em PDF, Word ou Markdown quando precisar justificar a atualização internamente.

Peça: "Atualize https://acme.example/guides/sbom." ou "Este artigo tem dois anos, atualize-o para 'ferramentas de geração de SBOM': ..."

### create_featured_image

Cria uma imagem destacada para um artigo, 1200 por 630, no seu estilo de imagem salvo quando houver um definido.

| Entrada | Obrigatório | Significado |
|---|---|---|
| draftId | um dos dois | Um rascunho feito no Hi, Moose |
| title e summary | um dos dois | O título do artigo e um resumo curto, até 6.000 caracteres, quando não há rascunho |
| styleIntent | não | Um desejo para esta imagem em particular: clima, cena, cores. O estilo salvo continua valendo. |

Devolve a imagem, um link para o PNG e um texto alternativo escrito a partir da imagem pronta: ele descreve a imagem primeiro e cita uma vez o tema do artigo, cerca de 125 caracteres, no idioma do artigo. O arquivo também é salvo no dispositivo host.

Peça: "Faça uma imagem destacada para aquele rascunho, luz de fim de tarde, sem pessoas."

### create_faqs

Escreve perguntas frequentes com respostas para um conteúdo, na voz da sua marca, mais o esquema FAQPage pronto para colar na página. Nas contas pagas, as perguntas são pesquisadas primeiro a partir do comportamento real de busca.

| Entrada | Obrigatório | Significado |
|---|---|---|
| draftId | um dos dois | Um rascunho salvo |
| url | um dos dois | Uma página publicada do seu site |
| guidance | não | Público, perguntas que devem aparecer, tom. Até 4.000 caracteres. |

Peça: "Escreva perguntas frequentes para https://acme.example/guides/sbom."

### create_key_points

Escreve os pontos-chave de um conteúdo: afirmações curtas e citáveis, na voz da sua marca, que os motores de resposta podem aproveitar.

| Entrada | Obrigatório | Significado |
|---|---|---|
| draftId | um dos dois | Um rascunho salvo |
| url | um dos dois | Uma página publicada do seu site |
| guidance | não | Público, pontos que devem aparecer, tom. Até 4.000 caracteres. |

Peça: "Me dê os pontos-chave do rascunho do guia de SBOM."

## Auditorias e links

### review_draft

Revisa um rascunho antes de você publicar e devolve até cinco achados, o mais importante primeiro. É uma leitura editorial rápida voltada para AEO, SEO e texto que soa escrito por IA. O rascunho pode vir de qualquer lugar: Google Docs, Word, seu CMS ou o chat. Serve para uma pessoa que pede em um chat e para um agente que corrige o rascunho sozinho.

| Entrada | Obrigatório | Significado |
|---|---|---|
| content | sim | O rascunho inteiro como texto ou Markdown, com o título, os títulos de seção e os links como foram escritos. Até 300 KB, cerca de 300.000 caracteres ou 45.000 palavras. |
| targetQuery | não | A pergunta ou a busca que a página deve vencer, até 200 caracteres. Sem ela, o Hi, Moose infere uma a partir do rascunho e a indica como inferida. |
| contentType | não | O tipo de página, quando você sabe qual é: `blog-post`, `glossary-post`, `comparison-page`, `product-page`, `landing-page`, `solutions-page`, `documentation`, `case-study` ou `other`. Sem ele, o Hi, Moose detecta o tipo a partir do rascunho. |
| metaDescription | não | A meta descrição escrita para a página, até 1.000 caracteres. Ela é conferida com o rascunho. |
| title | não | O título, quando ele não é o primeiro título de seção do rascunho |
| outline | não | Só para um rascunho enviado em partes: a lista completa dos títulos de seção dele |

O Hi, Moose primeiro identifica que tipo de página o rascunho é e o que o leitor dela quer, e depois o revisa como esse tipo de página. Uma página de produto, de destino ou de soluções é revisada como uma página de vendas: ela nunca recebe o pedido de acrescentar perguntas frequentes, uma caixa de resumo ou mais contexto. O resultado indica o tipo de conteúdo, se ele foi informado ou detectado, e o grau de certeza da detecção. Quando a detecção não é segura, passe `contentType` e peça de novo.

Passe `contentType` sempre que o seu fluxo de trabalho já souber qual é. Estes são os valores:

| contentType | Use para |
|---|---|
| `blog-post` | Um artigo, guia ou texto explicativo. Um artigo que compara duas abordagens ou tecnologias continua sendo um post de blog. |
| `glossary-post` | Uma página cuja função é definir um termo |
| `comparison-page` | Uma página de vendas que compara o seu produto com concorrentes citados pelo nome |
| `product-page` | Uma página sobre um produto ou um recurso de um produto |
| `landing-page` | Uma página de campanha, cadastro, download ou evento construída em torno de uma única chamada para ação |
| `solutions-page` | Uma página de caso de uso ou de setor |
| `documentation` | Documentação de produto, um tutorial ou um guia de configuração |
| `case-study` | Uma história de cliente |
| `other` | Qualquer outra coisa, como um comunicado de imprensa |

Ela verifica cinco coisas:

- se o rascunho dá ao leitor da consulta-alvo o que ele veio buscar
- se as respostas são fáceis de encontrar e continuam corretas quando citadas sozinhas
- se as afirmações importantes têm sustentação
- o título, os títulos de seção, o texto dos links e a meta descrição quando uma é passada
- trechos que não dizem nada específico ou repetem um ponto anterior

Ela usa o Brand Truth, a voz da marca e as diretrizes de marca do projeto quando estão salvos.

Só são devolvidos os achados em que um editor cuidadoso insistiria. Um rascunho que não precisa de nada não devolve achados, e esse é um resultado normal. Antes de devolver um achado, o Hi, Moose verifica que o trecho citado está no rascunho palavra por palavra, que o texto proposto não acrescenta nenhum número ou link que o rascunho não contém e, em uma segunda leitura do rascunho inteiro, que o problema é real e que a correção não muda o que o rascunho diz. Um achado que falha em qualquer uma dessas verificações é descartado.

Todo achado tem os mesmos campos, então um agente pode aplicá-lo sem perguntar a ninguém:

| Campo | Significado |
|---|---|
| id | `F1`, `F2` e assim por diante, o mais importante primeiro |
| severity | `must_fix` ou `should_fix` |
| area | A qual das cinco verificações ele pertence: `intent`, `answer`, `evidence`, `basics` ou `writing` |
| section | O título de seção sob o qual o trecho está, ou `Title`, `Opening` ou `Meta description` |
| currentText | O trecho exato, como está no rascunho. Vazio quando o achado é sobre algo que falta. |
| occurrences | Quantas vezes esse trecho aparece no rascunho. Acima de 1, use `section` para encontrar o certo. |
| issue | O que está errado e o que isso custa ao leitor |
| action | `replace`, `delete`, `insert` ou `add_information` |
| newText | O texto a colocar, para `replace` e `insert` |
| informationNeeded | Para `add_information`: exatamente o que falta e onde entra, como a fonte de um número |

O Hi, Moose nunca inventa uma fonte, um número ou um exemplo para fechar um achado. Ele também nunca piora um rascunho: uma afirmação sem fonte é sinalizada, nunca removida nem suavizada. Quando a informação que falta não pode ser encontrada, o trecho fica exatamente como o autor o escreveu.

É uma revisão, não uma reescrita: você recebe achados, nunca um rascunho corrigido. Não há pontuação, pesquisa ao vivo nem pesquisa de concorrentes. Use `run_aeo_audit` para isso. A revisão não é salva na Library.

#### Para fluxos de trabalho com agentes

O resultado volta duas vezes: como texto legível e como JSON estruturado com um esquema de saída publicado, para que um agente ou um script possam confiar nos nomes dos campos. O esquema faz parte da lista de ferramentas em `https://mcp.himoose.com/tools.json`.

Além de `findings`, o resultado estruturado traz:

| Campo | Significado |
|---|---|
| schemaVersion | A versão do formato do resultado. Dentro de uma mesma versão, campos só são acrescentados, nunca removidos nem renomeados. |
| contentType | O tipo de página como o qual o rascunho foi revisado |
| contentTypeSource | `given` quando você o passou, `detected` quando o Hi, Moose o identificou |
| contentTypeConfidence | `high`, `medium` ou `low`, para um tipo detectado. Em `low`, passe `contentType` e peça de novo. |
| searchIntent | O que o leitor quer: `informational`, `how-to`, `comparison`, `commercial`, `transactional` ou `navigational` |
| targetQuery, targetQueryInferred | A consulta em relação à qual o rascunho foi revisado, e se o Hi, Moose a inferiu |
| summary | Duas frases: o que o rascunho faz bem e o que mais precisa de correção |
| findingCount, mustFixCount | Quantos achados voltaram e quantos deles são `must_fix` |
| received | O que chegou: palavras, títulos de seção, primeiro e último título de seção |
| brandContextUsed | Quais entre Brand Truth, voz da marca e diretrizes de marca a revisão usou |
| checks | Quantos achados candidatos havia e quantos foram descartados antes do resultado |

Um achado tem esta aparência:

```json
{
  "id": "F1",
  "severity": "must_fix",
  "area": "evidence",
  "section": "How fast is the fix?",
  "currentText": "Acme Scan finds the issue and, according to studies, teams fix it 80% faster.",
  "occurrences": 1,
  "issue": "The 80% figure has no source, baseline or method, so a reader cannot check it.",
  "action": "add_information",
  "newText": null,
  "informationNeeded": "The source of the 80% figure, what it was compared with and how it was measured. Add it right after this sentence."
}
```

Para aplicar os achados a um rascunho:

1. Compare as contagens de `received` com o rascunho que você enviou. Se não baterem, parte do rascunho não chegou: envie de novo antes de mudar qualquer coisa.
2. Siga os achados em ordem. Encontre `currentText` no rascunho. Ele é o texto do próprio rascunho como um leitor o vê, então uma barra invertida que o Google Docs coloca antes de caracteres como `_` ou `#` não está nele.
3. Faça o que `action` diz:
    - `replace`: coloque `newText` no lugar de `currentText`.
    - `delete`: remova `currentText`.
    - `insert`: acrescente `newText` logo depois de `currentText`, ou na seção indicada em `section` quando `currentText` estiver vazio.
    - `add_information`: procure nas fontes que você tem o que `informationNeeded` indica e acrescente onde ele diz. Quando não for possível encontrar, deixe o trecho exatamente como está e informe o achado como aberto, para que uma pessoa possa decidir. Nunca remova nem suavize a afirmação.
4. Não mude nada que os achados não indiquem, e nunca invente uma fonte, um número ou um exemplo.

Uma lista `findings` vazia significa que o rascunho não precisa de nada nessas verificações. Deixe-o como está.

Uma revisão de rascunho roda no dispositivo host. Nos planos gerenciados, ela roda na nuvem do Hi, Moose quando nenhum dispositivo host está online. Uma revisão na nuvem usa o Brand Truth e a voz da marca salvos para o projeto, e não as diretrizes de marca, que ficam no dispositivo host. O resultado diz quais dos três ele usou.

O resultado começa com uma linha "Received": a contagem de palavras e o primeiro e o último título de seção do que chegou. Compare com o seu rascunho para confirmar que o app enviou tudo. Um rascunho acima do limite de tamanho é recusado, nunca cortado. O app então o envia em partes.

Marcas deixadas pelo Google Docs ou pelo Word, como uma barra invertida antes de alguns caracteres ou uma primeira linha vazia em uma tabela, são ignoradas.

Peça: "Revise este rascunho antes de eu publicar: ..." ou "Revise meu Google Doc 'Guia de SBOM' para a consulta 'ferramentas de geração de SBOM'." ou "Revise este rascunho de página de produto e aplique as correções: ..."

### technical_page_check

Verifica o lado técnico de uma página: se os rastreadores de busca e de IA conseguem buscá-la, se ela pode ser indexada e o que está errado no HTML dela. Funciona em uma página publicada e em uma página de prévia ou de homologação antes do lançamento. A página não precisa pertencer ao site do projeto.

| Entrada | Obrigatório | Significado |
|---|---|---|
| url | sim | O endereço completo da única página a verificar, começando com `https://`. Até 2.000 caracteres. |
| oldUrl | não | A página existente que esta página substitui, por exemplo a página publicada que uma página de prévia redesenhada vai substituir. O resultado então também compara as duas páginas. |

As verificações da página são regras fixas, sem nenhum modelo envolvido, então a mesma página dá o mesmo resultado. Uma página sem nada de errado não devolve achados, e esse é um resultado normal.

O resultado começa com duas respostas:

- **Os rastreadores conseguem buscar a página?** Uma linha para cada um: Googlebot, Bingbot, OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot e Perplexity-User. Cada linha vem das regras do `robots.txt` para esse rastreador e de uma requisição que leva o nome dele.
- **A página pode ser indexada?** Sim ou não, com o motivo exato: o código de status, uma tag ou um cabeçalho `noindex`, o `robots.txt` ou um URL canônico que aponta para outra página.

Uma página de prévia que está bloqueada para a busca é informada como não indexável, porque é isso que um rastreador vê. Desconsidere esse achado quando o bloqueio for proposital.

Depois ela verifica:

- os redirecionamentos e o tempo de resposta
- o URL canônico e o sitemap
- o que só existe depois que o JavaScript roda (texto, títulos de seção, links, título, URL canônico, dados estruturados), comparando o HTML que o servidor envia com a página carregada em um navegador
- o título, a meta descrição, as tags de compartilhamento, a tag de idioma e a tag viewport
- a quantidade de H1, a ordem dos títulos de seção, dados estruturados que não podem ser interpretados e texto de preenchimento
- imagens: um atributo alt ausente, o tamanho do arquivo, um arquivo muito maior do que o tamanho em que é exibido, largura e altura ausentes, uma imagem do topo da página configurada para carregar depois e imagens que não carregam
- links: quebrados, que redirecionam, escritos com um endereço de prévia, sem texto ou que só funcionam com JavaScript
- o peso da página para os rastreadores de IA: tokens no HTML bruto, tokens depois da conversão para texto e tokens antes de o conteúdo principal começar

Todo achado tem os mesmos campos:

| Campo | Significado |
|---|---|
| id | A regra que o informou, por exemplo `h1_multiple` |
| severity | `problem` ou `minor` |
| area | `crawlable`, `indexable`, `javascript`, `head_tags`, `structure`, `images`, `links`, `page_weight` ou `old_page` |
| issue | O que está errado |
| where | O elemento, o URL ou o valor exato |
| why | O que o problema custa |
| next | O passo a dar |
| examples | Outros lugares onde o mesmo problema aparece |

O resultado também lista o que foi verificado, o que não pôde ser verificado e por quê, e as informações da página: título, meta descrição, URL canônico, H1, contagem de palavras, tempo de resposta, redirecionamentos, se o site tem um arquivo `llms.txt` e os tipos de dados estruturados encontrados. Ele volta como texto legível e como JSON estruturado com um esquema de saída publicado, que faz parte da lista de ferramentas em `https://mcp.himoose.com/tools.json`.

#### Comparação com a página que ela substitui

Com `oldUrl`, o resultado também lista o que a página antiga tem e a página nova perdeu: título, meta descrição, H1, títulos de seção, tamanho do texto, links internos, dados estruturados e URL canônico, e se o caminho mudou e precisa de um redirecionamento.

Quando a verificação roda em um dispositivo host, ela também diz o que a página antiga obtém hoje, nos últimos 90 dias:

- os cliques, as impressões e a posição média dela no Google, e as pesquisas que vale a pena proteger, quando o Search Console está conectado para o projeto
- quantas respostas de IA guardadas a citam, e para quais prompts, quando o projeto tem resultados de visibilidade guardados

Vale a pena proteger uma pesquisa com 10 cliques ou mais, ou com posição média entre as 10 primeiras e 100 impressões ou mais. Vale a pena proteger um prompt quando a página antiga foi citada em 3 ou mais das respostas guardadas dele e em pelo menos 10% delas.

Um modelo então compara as duas páginas e avisa só onde a página nova não responde mais, com quaisquer palavras, a uma dessas pesquisas ou prompts. Uma segunda passagem de modelo verifica cada aviso em relação às duas páginas. Os números de um aviso vêm dos dados, nunca do modelo. Esses avisos têm a área `old_page` e um id que termina em `_at_risk`. Nenhum aviso é um resultado normal.

Esta parte usa o [modelo para tarefas de escrita](../hi-moose-mcp.md#modelo-para-tarefas-de-escrita) e conta no uso de modelos do seu plano. Em um plano gerenciado gratuito, ela só roda quando há um modelo local carregado no dispositivo host. Uma verificação que roda na nuvem pula esta parte e informa isso no resultado.

#### Onde ela roda e quais são os limites

Uma verificação técnica de página roda no dispositivo host. Quando o projeto não tem dispositivo host ou o host não está online, ela roda na nuvem do Hi, Moose. Isso vale para todos os planos: gratuito, pagos e BYOK. Uma execução na nuvem pula duas verificações de imagem que precisam do app de desktop (um arquivo muito maior do que o tamanho em que é exibido e uma imagem do topo da página configurada para carregar depois) e a comparação com o que a página antiga obtém. O resultado indica cada verificação que foi pulada.

As execuções na nuvem têm um limite por conta: 5 por minuto, e 20 por dia no plano gratuito ou 200 por dia nos planos pagos. As execuções em um dispositivo host não são contadas. Uma execução envia no máximo 1.000 requisições para imagens e links, e no máximo 300 para um mesmo site.

As requisições levam o nome de cada rastreador, mas partem do Hi, Moose: do dispositivo host, ou da nuvem quando nenhum dispositivo host está online. Por isso, uma regra do site que permite ou bloqueia um rastreador pelo endereço de rede dele não é visível para a verificação. Um endereço que contém um nome de usuário ou uma senha é recusado. Uma página protegida por senha é informada como tal, e as outras verificações descrevem então o formulário de senha.

A ferramenta verifica uma página por chamada. Ela não avalia o texto, não dá pontuação à página nem faz pesquisa ao vivo. Use `review_draft` para o texto e `run_aeo_audit` para a auditoria de conteúdo com pontuação. O resultado não é salvo na Library.

Peça: "Faça uma verificação técnica de página em https://preview.acme.example/pricing." ou "Verifique https://preview.acme.example/pricing em comparação com a página que ela substitui, https://acme.example/pricing."

### run_aeo_audit

Executa uma auditoria de otimização para motores de resposta em um conteúdo: uma pontuação de 0 a 100, pontuações por categoria (estrutura, extraibilidade, potencial de citação, sinais de confiança, atualidade, prontidão para resposta e mais), os problemas encontrados e mudanças concretas com texto proposto.

| Entrada | Obrigatório | Significado |
|---|---|---|
| url | um dos três | Uma página publicada. A melhor opção, porque verificações técnicas como acesso de rastreadores de IA e datas da página só rodam em uma página publicada. |
| draftId | um dos três | Um rascunho salvo |
| content | um dos três | O conteúdo como texto, para uma página ainda não publicada. Até 50.000 caracteres. |
| targetQuery | não | A pergunta ou prompt de busca que o conteúdo deve vencer, até 200 caracteres. Sem ele, o Hi, Moose infere um. |

Nas contas pagas, evidências de pesquisa ao vivo são incluídas.

Peça: "Audite https://acme.example/guides/sbom para a consulta 'ferramentas de geração de SBOM'."

### find_internal_links

Planeja links internos para um conteúdo usando o rastreamento do seu próprio site. Devolve duas listas: páginas para as quais este conteúdo deve apontar, cada uma com o texto âncora a usar, e páginas existentes que devem adicionar um link para este conteúdo, cada uma com o texto âncora a usar nessa página. Páginas já ligadas em qualquer direção ficam de fora.

| Entrada | Obrigatório | Significado |
|---|---|---|
| url | um dos três | Uma página publicada do seu site |
| draftId | um dos três | Um rascunho salvo |
| content | um dos três | O conteúdo como texto, até 50.000 caracteres |
| title | não | O título, ao passar o conteúdo como texto |

Os resultados cobrem as páginas rastreadas até agora e indicam a data do rastreamento. Páginas publicadas depois do último rastreamento não são incluídas.

Peça: "Planeje links internos para o rascunho do guia de SBOM."

## Visibilidade na pesquisa com IA

### visibility_check_topic

Responde a "aparecemos na pesquisa com IA para X" a partir dos resultados de visibilidade que o Hi, Moose guardou. Faça a pergunta com suas próprias palavras; o Hi, Moose a associa aos prompts acompanhados, em qualquer idioma.

| Entrada | Obrigatório | Significado |
|---|---|---|
| question | sim | O tema ou a pergunta, até 400 caracteres |
| lookbackDays | não | Quantos dias de resultados guardados ler. Padrão 90. |
| engine | não | Só este motor, pelo nome, como "ChatGPT" |

Devolve, por motor, se a marca foi mencionada ou citada na última execução e em uma execução anterior, as taxas de menção e citação no período, um breve trecho da última resposta em que a marca apareceu, os prompts associados e outras marcas vistas. Cada trecho traz um id de resposta para a próxima ferramenta. Os resultados cobrem apenas os prompts acompanhados nos motores acompanhados, nunca toda a pesquisa com IA. Ela lê resultados guardados e nunca executa novas verificações.

Peça: "Aparecemos na pesquisa com IA para geração de SBOM?"

### visibility_get_answer

Busca uma resposta guardada pelo seu id: o prompt, o motor, a data, se a marca foi mencionada ou citada, as fontes que o motor listou, as notas do avaliador e o texto completo da resposta. O texto é o que o motor escreveu na época.

Peça: "Me mostre a resposta completa do ChatGPT daquele resultado."

### visibility_list_opportunities

Devolve a fila de trabalho por prioridade que o Hi, Moose monta a partir dos resultados de visibilidade guardados, as mesmas linhas do separador Oportunidades. Cada linha indica a lacuna exata, o próximo passo em uma frase, a prioridade com seus motivos, com que consistência a lacuna se manteve ao longo das execuções, o esforço, o status definido pela equipe e um id de oportunidade.

| Entrada | Obrigatório | Significado |
|---|---|---|
| lookbackDays | não | Dias de resultados guardados a ler. Padrão 7, o mesmo do separador Oportunidades. No máximo 90. |
| limit | não | Linhas a devolver, as melhores primeiro. Padrão 10, no máximo 25. |
| action | não | Só um tipo de linha: `create-coverage`, `improve-page`, `earn-inclusion`, `correct-description` ou `investigate-change` |
| priority | não | `high`, `medium` ou `low` |
| includeClosed | não | Devolver também as linhas marcadas como concluídas, dispensadas ou adiadas. Padrão false. |
| opportunityId | não | Um id de um resultado anterior. Devolve as provas completas dessa linha em vez da lista. |

Os cinco tipos de linha: **create-coverage** (nenhuma página sua responde a um prompt que os concorrentes vencem), **improve-page** (uma página sua é citada ou é a correspondência mais próxima, mas a marca fica de fora ou atrás), **earn-inclusion** (uma página de terceiros que os motores citam menciona concorrentes mas não você), **correct-description** (as respostas repetem uma afirmação sobre a marca que precisa ser verificada) e **investigate-change** (a marca era mencionada ou citada antes e deixou de ser).

Peça: "No que devemos trabalhar para a pesquisa com IA esta semana?" e depois "Me mostre as provas da primeira."

### get_gap_analysis

Compara a visibilidade da sua marca na pesquisa com IA com a de um concorrente acompanhado em um período, a partir das respostas que o Hi, Moose guardou. É o mesmo relatório do botão Análise de lacunas na linha de um concorrente em Visibilidade, Concorrência. Ela lê resultados guardados e nunca executa novas verificações.

| Entrada | Obrigatório | Significado |
|---|---|---|
| competitor | sim | O nome ou o domínio do concorrente. Precisa ser um dos concorrentes acompanhados do projeto. |
| period | não | Uma data de início e uma de fim, `from` e `to`, como YYYY-MM-DD. Padrão: os últimos 7 dias, o período com que a tela Visibilidade abre. |
| project | não | Opcional quando a sua conta tem um só projeto. |

Devolve o share of voice das duas marcas, com que frequência cada uma é mencionada nas respostas, a participação nas menções e a participação nas citações, o share of voice por motor, os temas em que o concorrente é mais mencionado, as fontes citadas nas respostas que mencionam o concorrente e não você, e uma lista de ações por prioridade. Cada ação tem uma prioridade, a ação, o motivo com suas provas, um tipo (criar uma página, melhorar uma página, conseguir menções ou proteger), o tema, os motores e as fontes. São as mesmas colunas da exportação em Excel e CSV do app. Quando o Hi, Moose tem uma ferramenta para esse trabalho, a ação também a indica: um brief de conteúdo para uma página nova, uma atualização de conteúdo para uma página a refazer, ou perguntas frequentes ou pontos-chave para acrescentar a uma página. O resultado termina com um link que abre o relatório no Hi, Moose.

Se o concorrente não for acompanhado, nenhum relatório é criado. A ferramenta devolve os concorrentes acompanhados para que o app possa perguntar qual você quis dizer. O relatório faz parte dos planos pagos, incluindo os planos pagos em que você traz sua própria chave do OpenRouter. Em um plano gratuito nenhum relatório é criado e a ferramenta informa isso, com um link para os planos.

Peça: "Como estamos em comparação com a Globex na pesquisa com IA?"

## Dados de visibilidade para relatórios e painéis

Três ferramentas devolvem os dados de visibilidade armazenados como JSON estruturado com um esquema de saída publicado, para que um Skill, um script ou um painel possam confiar nos nomes dos campos. Elas aceitam os mesmos filtros da tela Visibilidade do Hi, Moose. Cada número cobre os prompts acompanhados nos mecanismos acompanhados nos dias em que houve execuções, nunca toda a pesquisa com IA.

### visibility_list_tracked

Lista o que o projeto acompanha e os valores exatos que as outras duas ferramentas aceitam como filtros: cada prompt acompanhado com seu id, tópicos, mecanismos e se é de marca ou não; os tópicos e mecanismos com a contagem de prompts; os concorrentes acompanhados; o nome da marca, os apelidos e os domínios próprios; a programação das execuções; e o período das respostas armazenadas (primeiro e último dia, respostas armazenadas, mecanismos e tópicos vistos). O app chama esta ferramenta primeiro quando você nomeia um tópico, mecanismo, prompt, página ou concorrente.

Pergunte: "O que acompanhamos na pesquisa com IA para a Acme?"

### visibility_get_summary

Devolve os números por trás do painel de Visibilidade para um período.

| Entrada | Obrigatória | Significado |
|---|---|---|
| from, to | não | O período como AAAA-MM-DD. Padrão: os últimos 30 dias. No máximo 400 dias. |
| lookbackDays | não | Tamanho do período quando from não é informado. Padrão 30. |
| topics, engines, prompts | não | Somente estes tópicos, mecanismos ou prompts, com os valores exatos de `visibility_list_tracked`. Um nome de mecanismo simples como "ChatGPT" também inclui sua variante local-fetch. |
| promptType | não | `branded` (o prompt nomeia a marca, um apelido ou um domínio próprio) ou `non-branded` |
| pages | não | Somente os prompts cujas respostas citaram uma destas páginas, depois todos os mecanismos desses prompts. Aceita URLs de página ou domínios sem caminho como `example.com`, do seu site ou de qualquer outro |
| sentiment | não | `positive`, `mixed`, `neutral` ou `negative`. Vale para as respostas em que a marca foi mencionada. |
| narrative | não | `aligned`, `partial` ou `drifted`, o veredito narrativo em relação ao Brand Truth Profile |
| featureParity | não | `accurate`, `needs-review`, `inaccurate` ou `not-applicable` |
| mentioned, cited | não | true ou false, para manter só as respostas que mencionam ou citam a marca, ou só as que não o fazem |
| competitor | não | Somente as respostas que mencionam este concorrente, pelo nome |
| citationsList | não | Para o bloco `citations`: `both` (padrão), `domains` ou `pages`. Peça uma lista sozinha para caber mais linhas em um resultado |
| citationsLimit | não | Para o bloco `citations`: quantas linhas de cada lista retornar por chamada, as mais citadas primeiro. Padrão 50, até 150 |
| citationsOffset | não | Para o bloco `citations`: pula esta quantidade de domínios e páginas, para percorrer as listas completas. Use o `nextOffset` da chamada anterior |
| minCitations | não | Para o bloco `citations`: somente domínios e páginas citados pelo menos esta quantidade de vezes no período |
| citedDomains | não | Para o bloco `citations`: contagens exatas somente destes domínios e das páginas deles, mesmo que raramente citados |
| mergeEngineVariants | não | Para o bloco `citations`: conta a variante de busca local de um mecanismo sob o nome simples do mecanismo nas contagens por mecanismo. Padrão true |
| sections | não | Quais blocos devolver: `totals` (sempre), `engines`, `topics`, `prompts`, `trend` (por dia), `competitors` (share of voice, por mecanismo e tópico, páginas de onde os concorrentes são citados, prompts que os concorrentes vencem), `citations` (páginas e domínios que os mecanismos citam, com as páginas próprias sinalizadas), `mentions` (cada marca nomeada, com posição e sentimento). Padrão totals, engines e topics. |
| compare | não | true devolve também os totais do período de mesmo tamanho imediatamente anterior |
| compareFrom, compareTo | não | Um período de comparação personalizado |

Cada bloco traz o número de respostas, quantas ficaram indisponíveis, as contagens de menções e citações, as taxas de menção e de citação, a posição média da marca e as contagens de sentimento, narrativa e paridade de recursos. As taxas são frações das respostas; as respostas indisponíveis ficam de fora delas.

Pergunte: "Me dê o resumo de visibilidade de setembro comparado com agosto, por mecanismo e tópico." ou "Share of voice contra os concorrentes para o tópico SBOM, últimos 90 dias."

### visibility_list_results

Lista as respostas armazenadas, uma linha por prompt, mecanismo e execução, da mais recente para a mais antiga, com os mesmos filtros do resumo.

| Entrada | Obrigatória | Significado |
|---|---|---|
| from, to, lookbackDays, topics, engines, prompts, promptType, pages, sentiment, narrative, featureParity, mentioned, cited, competitor | não | Os mesmos filtros de `visibility_get_summary` |
| fields | não | `compact` (padrão) ou `full`. Full acrescenta as razões do avaliador, as fontes que o mecanismo listou, cada marca nomeada com sua posição e sentimento, e um trecho curto da resposta. |
| sort | não | `newest` (padrão) ou `oldest` |
| pageSize | não | Linhas por página. Padrão 50, no máximo 200. |
| cursor | não | O `nextCursor` da página anterior, com os mesmos filtros |

Cada linha traz o id da resposta, a data, o id da execução, o mecanismo, o tópico, o prompt, de marca ou não, se a marca foi mencionada e citada, sua posição, a página citada, os vereditos de sentimento, narrativa e paridade de recursos, e os concorrentes mencionados e citados. O id da resposta funciona com `visibility_get_answer` para o texto completo.

Pergunte: "Liste todas as respostas das últimas duas semanas em que um concorrente foi nomeado e nós não, em uma tabela." ou "Exporte os resultados do Perplexity de outubro para uma planilha."

O esquema de saída de cada ferramenta faz parte da lista de ferramentas que o servidor publica em `https://mcp.himoose.com/tools.json`, então você pode entregá-lo ao assistente que escreve o seu Skill ou script.

## Google Search Console

Duas ferramentas leem os dados de desempenho na Pesquisa Google da propriedade do Search Console conectada ao projeto no Hi, Moose. O Search Console precisa estar conectado no dispositivo host do projeto, no Hi, Moose em **Conexões**. Veja [Google Search Console](../google-search-console.md) para saber como conectá-lo. O dispositivo host pede os dados ao Google a cada pedido, então os números estão atualizados. O resultado passa pelo registro de trabalho como o resultado de qualquer outra ferramenta, como descrito na [página de segurança](security.md). Nada é alterado no Search Console. Qualquer pessoa da equipe que possa usar o Hi, Moose MCP para o projeto pode ler esses dados.

São números da Pesquisa Google, não da pesquisa com IA, então mantenha-os separados dos números de visibilidade. As duas ferramentas devolvem JSON estruturado com um esquema de saída publicado.

### search_console_get_status

Diz se o Search Console está conectado para o projeto no dispositivo host dele. Recebe o projeto e mais nada.

Quando o Search Console está conectado, devolve a propriedade, a data de hoje, o primeiro dia com dados (cerca de 16 meses atrás), o último dia cujos números são definitivos, e as dimensões, os tipos de pesquisa, os operadores de filtro e os campos de ordenação permitidos. Quando não está conectado, diz o que fazer no Hi, Moose para conectá-lo. Não pede nada ao Google.

Pergunte: "O Search Console está conectado para a Acme?"

### search_console_query

Executa uma consulta de desempenho de pesquisa. Recebe os mesmos campos da API Search Analytics do Google, mais três acréscimos que rodam no dispositivo host: comparação, ordenação e junção de URLs que só diferem por uma parte `#`.

| Entrada | Obrigatória | Significado |
|---|---|---|
| startDate, endDate | sim | O período como YYYY-MM-DD |
| dimensions | não | Como agrupar as linhas: `query`, `page`, `date`, `country`, `device`, `searchAppearance`. Deixe de fora para ter só os totais. `date` dá uma tendência diária. |
| searchType | não | `web` (padrão), `image`, `video`, `news`, `discover` ou `googleNews` |
| dimensionFilterGroups | não | Filtros no formato do Google: cada filtro tem uma dimensão, um operador (`equals`, `notEquals`, `contains`, `notContains`, `includingRegex`, `excludingRegex`) e uma expressão de até 4.096 caracteres. Todos os filtros precisam ser atendidos. As expressões regulares usam a sintaxe RE2. |
| aggregationType | não | `auto` (padrão), `byPage` ou `byProperty` |
| dataState | não | `final` (padrão) ou `all`, que inclui os dias recentes cujos números ainda mudam |
| rowLimit | não | Linhas a devolver. Padrão 100, até 25.000. Um resultado comporta cerca de 850 KB; quando as linhas não cabem, elas são cortadas e `nextStartRow` diz onde continuar. |
| startRow | não | Linhas a pular, para paginação |
| compare | não | true compara com o período de mesmo tamanho imediatamente anterior |
| compareStartDate, compareEndDate | não | Um período de comparação personalizado |
| sortBy | não | `clicks` (padrão), `impressions`, `ctr`, `position` e, com uma comparação, `clicksChange`, `impressionsChange`, `ctrChange`, `positionChange` |
| sortDirection | não | `desc` (maiores primeiro, padrão) ou `asc`. Padrão `asc` para position. |
| mergePageFragments | não | true soma linhas como /page#section a /page. Precisa da dimensão page. |

Devolve as linhas, cada uma com suas chaves (um valor por dimensão), cliques, impressões, CTR como fração (0.042 é 4,2%) e posição média (quanto menor, melhor). Com uma comparação, cada linha traz também os números anteriores, a variação e se ela apareceu nos dois períodos ou só em um, então uma consulta que desapareceu continua na lista. O resultado traz também os totais do Google para todo o período e os filtros, os totais da comparação e a variação deles, quantas linhas foram lidas, um `nextStartRow` para paginação e notas sobre qualquer limite que se aplique ao resultado.

Bom saber:

- O Google deixa as consultas raras de fora das linhas para proteger as pessoas que pesquisam, então a soma das linhas é menor que os totais. Use os totais para os números gerais.
- Os números de um dia se tornam definitivos cerca de três dias depois.
- O Search Console guarda cerca de 16 meses de dados.
- A ordenação, a comparação e a junção leem as primeiras 25.000 linhas que o Google devolve para cada período, que o Google ordena pelas mais clicadas primeiro. O resultado diz quando o Google tinha mais linhas e o máximo de cliques que uma linha não lida pode ter.
- Uma comparação não pode ser combinada com a dimensão `date`.
- Quando as linhas são agrupadas ou filtradas por página, o Google conta separadamente cada página mostrada em uma pesquisa, então os totais são maiores que os de toda a propriedade.
- Os valores de país são códigos de três letras como `usa`. Os valores de dispositivo são `DESKTOP`, `MOBILE` e `TABLET`.

Pergunte: "Quais foram as nossas 20 principais consultas no Google no mês passado para a Acme?" ou "Quais consultas perderam mais cliques nos últimos 28 dias em comparação com os 28 dias anteriores?"

O esquema de saída das duas ferramentas faz parte da lista de ferramentas que o servidor publica em `https://mcp.himoose.com/tools.json`.

## Áudio

### create_audio

Cria um episódio "ouça este artigo": uma conversa falada com duas vozes sobre o conteúdo, renderizada como MP3 e hospedada pelo Hi, Moose, mais o trecho HTML do player incorporável.

| Entrada | Obrigatório | Significado |
|---|---|---|
| url | um dos três | Uma página publicada |
| draftId | um dos três | Um rascunho salvo |
| content e title | um dos três | O artigo como texto, de 1.200 a 200.000 caracteres, com o título |
| length | não | `short` (cerca de 4 minutos), `standard` ou `deep`. Padrão short. |
| hostVoice, guestVoice | não | Duas vozes diferentes. Padrão Sulafat e Fenrir. |
| language | não | Idioma da narração. Padrão: o idioma do conteúdo. |
| focus | não | No que a conversa deve se concentrar, até 500 caracteres |
| theme, layout, color, showTitle, customTitle, showTranscript, hideAttribution | não | A aparência do player, veja abaixo |

A [página de configurações de áudio](https://himoose.com/hi-moose-mcp/audio/) permite ouvir cada voz, escolher a duração, o idioma e a aparência do player, e copiar uma linha de configurações para colar no chat. Enquanto o episódio é renderizado, o dispositivo host não trabalha em mais nada. Se o resultado disser que o episódio ainda está sendo renderizado, a próxima ferramenta o busca alguns minutos depois.

Peça: "Transforme https://acme.example/guides/sbom em áudio, curto, com Zephyr e Charon."

### get_audio_embed

Devolve o trecho do player de um episódio existente, com uma nova aparência quando campos do player são passados. O áudio não é renderizado de novo. É também o jeito de buscar um episódio que ainda estava sendo renderizado.

| Entrada | Obrigatório | Significado |
|---|---|---|
| audioId | sim | O id do episódio |
| theme | não | `dark`, `light` ou `auto`. Padrão dark. |
| layout | não | `full` ou `compact`. Padrão full. |
| color | não | Cor de destaque em hex, por exemplo `#5688b0` |
| showTitle, customTitle | não | Mostrar uma linha de título, ou definir o seu próprio |
| showTranscript | não | Mostrar o botão de transcrição. Padrão true. |
| hideAttribution | não | Ocultar a linha "Audio by Hi, Moose". Só nos planos pagos. |

Peça: "Me dê o player compacto claro daquele episódio."

## O que as ferramentas não podem fazer

Elas não podem alterar configurações nem membros da equipe, mudar o que o Hi, Moose acompanha, iniciar execuções de visibilidade, alterar nada no Google Search Console nem excluir nada. Para painéis e automação, use a [Hi, Moose API](../developer-api.md).
