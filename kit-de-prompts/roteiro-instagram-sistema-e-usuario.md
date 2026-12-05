# Prompt para criar roteiros de Instagram

**Versões:** v1 e v2.  
**Mudança da v1 para a v2:** as regras gerais de escrita passaram para a mensagem de sistema, enquanto tema, público e duração ficaram na mensagem de usuário. A separação permite reutilizar as regras em novos pedidos e distinguir instruções gerais dos dados de cada roteiro.

Exemplo didático criado com apoio do ChatGPT para a atividade da aula “Tipos de mensagem e a Instruction Hierarchy”. Usa o mesmo processo do exemplo anterior: criar um roteiro de Instagram sobre o que é um LLM. Não é um registro de processo previamente usado pelo aluno.

## Processo

Transformar um tema em um roteiro curto, com gancho, explicação e fechamento. A cada execução, informar o tema, o público e a duração.

## v1

Na primeira versão, quase todas as orientações estão concentradas na mensagem de usuário.

### Mensagem de sistema

```text
Você é um assistente que ajuda a escrever roteiros para Instagram.
```

### Mensagem de usuário

```text
Crie um roteiro de 30 segundos para Instagram explicando o que é um LLM.

Público: iniciantes.
Use linguagem simples, sem jargão e com frases fáceis de falar.
Comece com um gancho, explique usando um exemplo cotidiano e termine com um fechamento.
Não invente dados ou prometa que a inteligência artificial sempre acerta.
Entregue apenas o texto falado, sem explicações sobre como você escreveu.
```

## v2

Na segunda versão, as regras reutilizáveis ficam na mensagem de sistema. A mensagem de usuário contém o pedido específico.

### Mensagem de sistema

```text
Você escreve roteiros curtos para Instagram.

Regras de escrita:
- Use linguagem simples, sem jargão e com frases fáceis de falar.
- Organize o roteiro em gancho inicial, explicação com exemplo cotidiano e fechamento.
- Não invente dados nem apresente como certeza uma informação incerta.
- Não prometa que a inteligência artificial sempre acerta.
- Entregue apenas o texto falado, sem títulos, marcações de cena ou explicações adicionais.

Ajuste o conteúdo ao tema, ao público e à duração informados pelo usuário.
```

### Mensagem de usuário

```text
Crie um roteiro para Instagram com estas características:

Tema: o que é um LLM.
Público: iniciantes em inteligência artificial.
Duração aproximada: 30 segundos de fala.
Objetivo: explicar o conceito e lembrar que as respostas podem conter erros.
```

## Como enviar as mensagens

Na API usada no workbook, as mensagens devem ser enviadas como itens separados da lista, com os respectivos papéis:

```python
mensagem_sistema = """Você escreve roteiros curtos para Instagram.

Regras de escrita:
- Use linguagem simples, sem jargão e com frases fáceis de falar.
- Organize o roteiro em gancho inicial, explicação com exemplo cotidiano e fechamento.
- Não invente dados nem apresente como certeza uma informação incerta.
- Não prometa que a inteligência artificial sempre acerta.
- Entregue apenas o texto falado, sem títulos, marcações de cena ou explicações adicionais.

Ajuste o conteúdo ao tema, ao público e à duração informados pelo usuário."""

mensagem_usuario = """Crie um roteiro para Instagram com estas características:

Tema: o que é um LLM.
Público: iniciantes em inteligência artificial.
Duração aproximada: 30 segundos de fala.
Objetivo: explicar o conceito e lembrar que as respostas podem conter erros."""

messages = [
    {"role": "system", "content": mensagem_sistema},
    {"role": "user", "content": mensagem_usuario},
]

# Usa a função chat definida no workbook.
print(chat(messages, model=GROQ_SMALL))
```

Escrever “sistema” e “usuário” como títulos dentro de uma única mensagem não cria papéis diferentes na API. A separação é feita pelo campo `role`.

## O que a revisão busca melhorar

A v2 permite trocar tema, público e duração sem reescrever as regras gerais. Em um conflito entre as duas mensagens, a mensagem de sistema tem prioridade sobre a mensagem de usuário.

A v2 também explicita o objetivo e restringe o formato de saída. Portanto, não é uma comparação que isola apenas o efeito da separação de papéis. Não foi executado um teste comparativo para medir qualidade, custo ou latência.
