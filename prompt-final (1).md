# Prompt final — Geração de casos de teste com IA

Gere 24 casos de teste para a funcionalidade descrita abaixo. Atue como analista de Quality Assurance (QA), com foco em testes funcionais, negativos e análise de valores-limite.

## Descrição da funcionalidade

- **Funcionalidade:** registro de saída de produtos.
- **Produto:** sistema de gestão de estoque que controla movimentações e saldos.
- **Quem executa:** operadores de estoque e supervisores autenticados.
- **Campos:** código do produto, quantidade e número do pedido.

## Caminho principal

1. O usuário autenticado acessa a funcionalidade de saída.
2. Informa o código do produto, a quantidade e o número do pedido.
3. Confirma a saída. O sistema valida os dados, a permissão e o saldo disponível.
4. O sistema registra a movimentação, subtrai a quantidade do saldo e apresenta a mensagem “Saída registrada com sucesso.”

## Regras de negócio

- RN01: código obrigatório e existente no cadastro. Mensagens: “Informe o código do produto.” ou “Produto não encontrado.”
- RN02: quantidade obrigatória, inteira, entre 1 e 1000 inclusive. Mensagem: “Informe uma quantidade inteira entre 1 e 1000.”
- RN03: quantidade não pode superar o saldo disponível. Mensagem: “Estoque insuficiente.”
- RN04: pedido obrigatório, com exatamente oito dígitos numéricos. Mensagens: “Informe o número do pedido.” ou “Número do pedido inválido.”
- RN05: somente operadores e supervisores autenticados podem registrar saídas. Mensagem: “Acesso não autorizado.”
- RN06: após confirmação válida, o saldo final deve ser igual ao saldo inicial menos a quantidade retirada, com uma movimentação registrada.
- RN07: operações rejeitadas não podem alterar o saldo nem registrar movimentação de saída.

## Tipos de caso obrigatórios

- Caminho feliz: saída válida por operador autenticado.
- Caminho alternativo: saída por supervisor e retirada de todo o saldo disponível.
- Erro e validação: código vazio ou inexistente; quantidade vazia, negativa, decimal ou não numérica; saldo insuficiente ou zerado; pedido vazio ou alfanumérico; usuário sem permissão ou não autenticado.
- Borda: quantidades 0, 1, 2, 999, 1000 e 1001; pedidos de 7, 8 e 9 dígitos; saldo de 50 unidades com retirada de 50 e 51 unidades. Use saldo suficiente nos testes do limite de quantidade.

## Formato da saída

Apresente exatamente 24 casos em tabela Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

Use IDs sequenciais CT001 a CT024. Informe dados concretos, passos numerados e mensagens completas. Nos casos positivos, informe saldo inicial e final e verifique o registro da movimentação. Nos negativos, verifique a mensagem, a preservação do saldo e a ausência de movimentação. Relacione RN06 e RN07 a essas verificações; não invente entradas inválidas específicas para regras que descrevem efeitos do sistema.

## Restrições

- Não invente campos, botões, telas, mensagens ou regras.
- Não duplique cenários; um caso pode cobrir mais de uma regra.
- Isole cada validação mantendo os demais dados válidos.
- Não use resultados vagos ou valores genéricos.
- Não afirme que os testes foram executados em um sistema real.
- Após a tabela, apresente uma matriz de rastreabilidade entre regras e IDs dos testes.

Antes da tabela, liste em tópicos qualquer ponto ambíguo da descrição e as perguntas que precisam ser respondidas pelo time de produto. Não preencha lacunas por conta própria.
