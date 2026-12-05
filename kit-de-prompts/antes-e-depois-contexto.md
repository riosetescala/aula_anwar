# Antes e depois de um prompt sobre LLM

Exemplo didático para a aula “O trade-off do contexto: Context Rot, Lost in the Middle, custo e latência”.

Os prompts abaixo foram criados pelo ChatGPT como exemplo durante a conversa e publicados a pedido do aluno. As respostas lado a lado são ilustrativas, redigidas nesta conversa para demonstrar o formato da atividade; não são resultados de duas execuções no workbook. Este exemplo não documenta um prompt de uso anterior do aluno.

## Objetivo

Criar um roteiro de 30 segundos para Instagram que explique o que é um LLM a iniciantes, com linguagem simples, gancho inicial e fechamento.

## Prompt original

```text
Eu trabalho com vídeos para Instagram e tenho pensado bastante
em como explicar inteligência artificial. Meu público costuma
ser iniciante e não entende termos técnicos. Quero algo fácil
de gravar, porque não tenho muito tempo. Acho importante ter
um começo interessante para prender a atenção. Você poderia
criar um roteiro sobre o que é um LLM? Precisa durar 30 segundos.
```

## Prompt enxuto

```text
Crie um roteiro de 30 segundos para Instagram explicando o que é um LLM.

Público: iniciantes.
Linguagem: simples, sem termos técnicos.
Formato: gancho inicial, explicação com exemplo e fechamento.

Entregue apenas o roteiro de 30 segundos sobre o que é um LLM.
```

## Respostas ilustrativas lado a lado

| Resposta ilustrativa ao prompt original | Resposta ilustrativa ao prompt enxuto |
| --- | --- |
| Você já conversou com uma inteligência artificial e ficou pensando como ela responde? Por trás de muitas dessas ferramentas existe um LLM: um modelo treinado com grandes quantidades de texto. Ele aprende padrões e usa o que você escreve para gerar uma resposta. Pode ajudar a criar ideias, explicar assuntos e escrever textos. Mas atenção: também pode errar. Por isso, confira informações importantes! | Como uma inteligência artificial consegue responder às suas perguntas? Um LLM aprende padrões em grandes quantidades de texto e usa esses padrões para gerar respostas. Por exemplo: você pede uma explicação sobre futebol, e ele monta uma resposta com base no que aprendeu. Ele ajuda a escrever e estudar, mas também pode inventar informações. Use como apoio e confira o que importa. |

## Comparação da estrutura dos prompts

- O original mistura contexto pessoal e requisitos na mesma sequência.
- A versão enxuta começa com a tarefa e a duração desejada.
- Público, linguagem e formato ficam explícitos.
- O pedido principal aparece no começo e novamente no fim.
- A versão enxuta acrescenta a instrução de entregar apenas o roteiro e explicita o uso de um exemplo. Portanto, a mudança envolve redução de contexto e maior especificidade.

## Limites da comparação

As respostas ilustram o formato da entrega. Elas não demonstram que um prompt teve desempenho melhor que o outro. Não foram medidos tokens, custo, latência ou tempo de leitura do roteiro.

Para concluir a atividade com evidência de execução, é necessário substituir as respostas ilustrativas pelas saídas reais dos dois prompts, usando o mesmo modelo, parâmetros equivalentes e contextos separados. A duração de 30 segundos também deve ser conferida por leitura em voz alta.

## Workbook da aula

[Workbook no Google Colab](https://colab.research.google.com/drive/1yiQfiFgQkbIzuzdVNxTtYGyaBCkCdkDS?usp=sharing)
