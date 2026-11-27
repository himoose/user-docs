---
source_hash: 5146a7acfa173f932282544ade822d8742dbd003ed8c61f12d1f095a5cfd5e2c
---
!!! note "Tradução automática"
    Esta página foi traduzida por IA. A versão em inglês é a versão oficial.

    [Ler em inglês](https://himoose.com/docs/visibility/settings/)

# Configurações de Visibilidade

## Para que serve

As configurações de Visibilidade controlam com que frequência o Hi, Moose verifica a visibilidade, qual modelo avalia os resultados e quais termos de marca e domínios contam nas suas métricas. Os prompts e os temas ficam no [Gerenciador de Prompts](prompt-manager.md); esta tela trata da mecânica das execuções.

## Agendamento das execuções

- **Frequência**: diária, dias úteis, semanal ou somente manual.
- **Horário preferido de execução** e, na frequência semanal, um **dia da semana**. As execuções acontecem no seu fuso horário local.
- **Amostras por prompt**: as execuções agendadas podem repetir cada prompt várias vezes e tirar a média dos resultados para uma taxa de visibilidade mais estável. O botão manual **Executar agora** usa sempre uma única amostra. Aumentar esse valor multiplica o consumo de tokens na mesma proporção, e o Hi, Moose avisa antes de você salvar um valor mais alto.

!!! note "Execuções agendadas exigem este dispositivo ligado"
    No **Preview Mode** e nos planos **BYOK**, o agendamento roda localmente na sua máquina: uma execução agendada não começa com o computador desligado, em suspensão ou com o Hi, Moose totalmente fechado. Mantenha o aplicativo aberto (ou minimizado na bandeja do sistema) para que as execuções agendadas aconteçam. Os **planos gerenciados** liberam um agendador na nuvem sempre ativo, que não depende do seu dispositivo estar ligado. Os mecanismos de consulta local continuam exigindo o aplicativo aberto em qualquer plano, porque essas verificações partem da sua máquina.

!!! note "Execuções na nuvem cobrem todos os prompts em todos os mecanismos"
    Uma execução agendada na nuvem verifica cada um dos seus prompts monitorados contra cada mecanismo que você selecionou para ele, numa única passagem. Não há amostragem da sua lista de prompts por execução, então os números que uma execução agendada reporta cobrem o conjunto inteiro, e não uma fatia dele.

## Notificações por e-mail

Ative **Relatórios por e-mail das execuções de visibilidade agendadas** para receber o relatório de visibilidade por e-mail quando as execuções agendadas terminarem. É uma preferência pessoal de notificação, separada das [configurações de notificação da Caixa de entrada](../inbox/notifications.md).

## Termos e domínios secundários da marca

- **Termos secundários da marca**: formulações alternativas ou variações de grafia da sua marca que também devem contar como menção.
- **Domínios secundários**: outros domínios que devem contar como citações válidas da marca neste projeto, além do domínio principal.

## Monitoramento de concorrentes

Adicione as marcas com que este projeto é comparado. Cada concorrente pede um nome e, opcionalmente, um site.

Quando uma resposta de IA menciona ou cita um deles, o dado alimenta o [Share of Voice, as citações de concorrentes e as lacunas](competitors.md).

Essa lista é compartilhada com o seu [Perfil de Verdade da Marca](../getting-started/context/brand-truth-profile.md), então concorrentes adicionados em qualquer um dos dois lugares aparecem em ambos. Há um limite de quantos são monitorados nas execuções de visibilidade: a tela informa o número e avisa se sua lista o ultrapassa, para você saber que só os primeiros estão sendo monitorados.

## Consultas de segundo turno

Uma consulta de segundo turno é a próxima pergunta que um mecanismo de IA convida a fazer no fim da resposta. Ative **Capturar consultas de segundo turno** e o Hi, Moose as captura durante as execuções de visibilidade e as lista na aba [Consultas de segundo turno](second-turn-queries.md).

A opção vem desativada por padrão e é ativada separadamente em cada projeto. Ela adiciona uma pequena chamada ao modelo para cada resposta de uma execução. Você pode ativá-la com os planos gerenciados pagos, o BYOK Premium e o BYOK Agency. No Preview Mode e no BYOK Free, o botão de ativação aparece esmaecido e mostra a nota **Disponível nos planos pagos**.

## Modelo de avaliação

Escolha o modelo que o Hi, Moose usa para avaliar sentimento, desvio narrativo e paridade de recursos depois que uma resposta é capturada:

- O **padrão automático** se adapta ao seu plano:
    - O **Preview Mode** usa um modelo local Gemma 4 ativo. A avaliação é pulada enquanto não houver um instalado e ativo (Configurações → Local Model).
    - Os **planos BYOK** avaliam com a sua chave do OpenRouter.
    - Os **planos gerenciados** avaliam pelo roteamento de modelos gerenciados do Hi, Moose (a avaliação por modelo local continua valendo onde há suporte).
- Você também pode selecionar um modelo específico em vez do automático.

Os modelos gratuitos do OpenRouter não são mais oferecidos como opção de avaliação. Eles se mostraram pouco confiáveis na avaliação estruturada, a ponto de os resultados não valerem o relato.

## Modelos padrão para novos prompts

Escolha quais mecanismos ficam pré-selecionados sempre que você adiciona um prompt no [Gerenciador de Prompts](prompt-manager.md); depois você pode alterar a seleção prompt a prompt. Os modelos marcados como **Pago** exigem um plano pago ou BYOK; o Preview Mode fica limitado aos modelos de consulta local. Cada modelo marcado aqui entra no consumo de tokens quando as verificações de visibilidade rodam.

### Os mecanismos que você pode monitorar

| Mecanismo | Como roda | Plano |
|---|---|---|
| ChatGPT | API | Qualquer |
| ChatGPT (local fetch) | Da sua máquina | Qualquer |
| Claude | API | Qualquer |
| Gemini | API | Qualquer |
| Gemini (local fetch) | Da sua máquina | Qualquer |
| Grok | API | Qualquer |
| Grok (local fetch) | Da sua máquina | Qualquer |
| Perplexity | API | Qualquer |
| Perplexity (local fetch) | Da sua máquina | Qualquer |
| Google AI Mode (local fetch) | Da sua máquina | Qualquer |
| Google Search AI Overview (local fetch) | Da sua máquina | Qualquer |
| Google AI Mode | API | Pago |
| Google AI Overviews | API | Pago |
| Bing Copilot | API | Pago |
| Bing Copilot (local fetch) | Da sua máquina | Qualquer |
| DeepSeek | API | Pago |
| Meta AI | API | Pago |

**DeepSeek** e **Meta AI** vêm desligados por padrão. Vale ligá-los se a sua categoria tem tração real nos mercados em que esses dois são fortes; se não tem, deixá-los desligados mantém o custo de cada execução baixo.

Os mecanismos **local fetch** leem a superfície pública de busca com IA a partir da sua própria máquina, em vez de chamar uma API. Eles não custam tokens, mas exigem o aplicativo de desktop aberto quando a execução acontece, em qualquer plano. Entre uma vez em cada mecanismo em **Configurações → [Logins de contas](../getting-started/settings.md#logins-de-contas)** para que as execuções usem a sua sessão conectada e parem de pedir que você confirme que é humano.

## Refazer a configuração inicial

Rode de novo o assistente de configuração de visibilidade a qualquer momento para atualizar do zero seu domínio monitorado, seus prompts e suas preferências de monitoramento.
