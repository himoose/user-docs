---
source_hash: 2d1bf6877ec0fc5cb052d23d897a752a11e54f2f83a7f8d1fb0cd5fd4ec2c3ac
---
!!! note "Tradução automática"
    Esta página foi traduzida por IA. A versão em inglês é a versão oficial.

    [Ler em inglês](https://himoose.com/docs/integrations/hi-moose-mcp/troubleshooting/)


# Solução de problemas

O que fazer quando o Hi, Moose MCP não responde como você espera. A maioria dos problemas se resume ao dispositivo host: o computador onde o Hi, Moose fica aberto e faz o trabalho.

## "O dispositivo host deste projeto não deu sinal"

O computador escolhido como dispositivo host está desligado, em suspensão, sem conexão, ou o Hi, Moose está fechado ou sem sessão iniciada nele.

1. Abra o Hi, Moose nesse computador e entre na sua conta.
2. Espere um minuto e peça de novo. O host dá sinal a cada poucos minutos enquanto o Hi, Moose está aberto.
3. Se o computador não vai voltar, escolha outro em **Configurações → Hi, Moose MCP**. Só o proprietário da conta pode trocar o dispositivo host.

Os trabalhos esperam até 15 minutos pelo dispositivo host. Depois disso eles expiram e o app recebe uma mensagem informando isso; peça de novo quando o host voltar.

## "Este projeto não tem dispositivo host"

Ninguém escolheu ainda um dispositivo host para o projeto. Abra o Hi, Moose no computador que deve fazer o trabalho, vá em **Configurações → Hi, Moose MCP** e escolha-o. Cada projeto tem o seu próprio dispositivo host, então um projeto novo também precisa de um.

## O app diz que o trabalho ainda está em andamento

Briefs, rascunhos, auditorias e áudio levam minutos, e alguns apps param de esperar antes de o trabalho terminar. Peça para o app verificar de novo; ele busca o resultado com o id de trabalho que recebeu. O trabalho também fica salvo na sua [Library](../../library/overview.md) no Hi, Moose, então nada se perde se o chat seguir em frente.

O áudio é o que leva mais tempo: cerca de 5 minutos para um episódio curto, 9 para padrão e 15 para profundo. O dispositivo host executa vários trabalhos ao mesmo tempo: listas, verificações de cobertura e perguntas de visibilidade respondem enquanto um rascunho ou um episódio de áudio ainda está sendo feito, e os trabalhos de escrita rodam poucos de cada vez. Uma execução de visibilidade iniciada no dispositivo é o único trabalho que roda sozinho.

## "Esta versão do Hi, Moose ainda não consegue executar ..."

O dispositivo host roda uma versão do Hi, Moose mais antiga do que a ferramenta precisa. Atualize o Hi, Moose no dispositivo host e peça de novo. Uma revisão de rascunho (`review_draft`) precisa da versão 0.9.240 ou mais recente.

## O app escolheu o projeto errado

As ferramentas recebem o projeto pelo nome. Diga-o no pedido, por exemplo "para o projeto Acme", ou peça para o app listar os projetos primeiro e depois escolher. Se dois projetos têm nomes parecidos, use exatamente o nome mostrado no Hi, Moose.

## O trabalho rodou, mas não está em Trabalhos recentes de agentes

A tabela **Trabalhos recentes de agentes** lista os trabalhos do projeto que está aberto no Hi, Moose, para a conta com sessão iniciada nele. Duas coisas para conferir:

- **Com qual conta o app está conectado.** Um app conectado trabalha nos projetos da conta que iniciou sessão nele. Duas contas ou equipes podem ter, cada uma, um projeto com o mesmo nome, e o app só alcança aquele que a própria conta dele consegue ver. Peça ao app para listar os projetos: a lista mostra cada projeto com o id e se ele tem dispositivo host.
- **Onde o trabalho rodou.** Nos planos gerenciados, quando o projeto não tem dispositivo host ou o host não está online, algumas ferramentas rodam na nuvem do Hi, Moose. O trabalho continua aparecendo na tabela Trabalhos recentes de agentes desse projeto, mas não rodou em um dispositivo host.

## O conector não conecta

- **A página de login nunca abre.** Confira se o endereço do servidor é `https://mcp.himoose.com/mcp`, sem caracteres a mais no final, e se o app está usando OAuth, não uma chave de API.
- **O código de login expirou.** O código vale por dois minutos. Comece a conexão de novo a partir do app.
- **Claude Team ou Enterprise.** Um proprietário precisa adicionar o conector para a organização antes que os membros possam se conectar.
- **ChatGPT.** Servidores MCP personalizados exigem um plano pago, e em workspaces Business e Enterprise um proprietário pode precisar permitir conectores personalizados ou ativar o Modo desenvolvedor primeiro. Os nomes dos menus mudam; veja [Conectar no ChatGPT](../hi-moose-mcp.md#connect-in-chatgpt).

## O app estava conectado e agora não está

O acesso expira sozinho depois de 30 dias sem uso, e o proprietário da conta pode revogar um app em **Configurações → Hi, Moose MCP**. Conecte de novo a partir do app.

## Os resultados parecem desatualizados

- **Cobertura do site e links internos** leem o rastreamento mais recente do seu site e indicam a data dele. Páginas publicadas depois disso não são incluídas. Rode um rastreamento no Hi, Moose e peça de novo.
- **Visibilidade e oportunidades** leem apenas resultados guardados e nunca executam novas verificações. Elas cobrem os prompts acompanhados nos motores acompanhados no período indicado na resposta. Para ver um tema novo, adicione um prompt para ele na tela Visibilidade e deixe uma execução acontecer.

## Algo rodou sem você esperar

A tabela **Trabalhos recentes de agentes** em **Configurações → Hi, Moose MCP** lista os trabalhos mais recentes: o que foi pedido, por qual app, quando e se terminou. Os trabalhos rodam com a conta que está com a sessão iniciada no dispositivo host, então um app conectado só pode ler e gravar na Library dessa conta.

## Ainda com problemas

Escreva para o suporte com o nome do projeto, qual app você estava usando, mais ou menos quando aconteceu e o que o app disse. A tabela de trabalhos de agentes também ajuda.
