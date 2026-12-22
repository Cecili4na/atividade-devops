# Diagnóstico

<!-- Preencha cada seção abaixo. Não renomeie nem remova os títulos: a correção é automática
     e procura exatamente estes títulos. Comentários como este são ignorados. -->

## Agente e modelo
Usei o Claude Code rodando no terminal, com o modelo Claude Opus 5.5 (claude-opus-5-5).

## Trecho do log entregue ao agente
```
tests/test_descontos.py ....                                             [ 57%]
tests/test_relatorio.py .F.                                              [100%]

=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
E
E         Left contains 1 more item:
E         {'2026-03-02': 4990}
E         Right contains 1 more item:
E         {'2026-03-01': 4990}

tests/test_relatorio.py:22: AssertionError
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
========================= 1 failed, 6 passed in 0.04s ==========================
##[error]Process completed with exit code 1.
```

## Causa apontada pelo agente
O agente apontou que a função `data_do_pedido` em `loja/relatorio.py` chamava `datetime.fromtimestamp(criado_em)` sem informar fuso nenhum, então o Python convertia o instante usando o fuso da máquina que estava rodando o código. Na minha máquina o fuso é UTC-3, igual ao da loja, e por isso o pedido de 01h30 UTC do dia 2 caía no dia 1 e o teste passava. O runner do GitHub Actions roda em UTC, então o mesmo instante virava dia 2 e o teste quebrava. O problema não era do ambiente de CI e sim do código, que dependia de uma configuração da máquina para calcular a data do caixa.

## A causa estava certa?
Sim. Para confirmar rodei a suíte localmente forçando o fuso com `TZ=UTC pytest` antes de mexer em qualquer coisa, e o mesmo teste falhou com o mesmo erro do log do Actions, mostrando que o fuso era a única diferença. Depois da correção rodei de novo com `TZ=UTC`, `TZ=Asia/Tokyo`, `TZ=America/Los_Angeles`, `TZ=Pacific/Kiritimati` e `TZ=America/Fortaleza`, e os sete testes passaram em todos. O run seguinte no GitHub Actions também ficou verde nos três jobs sem nenhuma variável de fuso no workflow.

## Correção aplicada
Em `loja/relatorio.py` criei a constante `FUSO_LOJA = ZoneInfo("America/Fortaleza")` e passei ela no `datetime.fromtimestamp(criado_em, tz=FUSO_LOJA)`, de modo que a data do pedido passa a ser sempre a do calendário da loja, qualquer que seja o fuso da máquina. Escolhi America/Fortaleza porque é a zona IANA que a Paraíba segue, UTC-3 o ano inteiro e sem horário de verão. Também adicionei `tzdata` no `requirements.txt` para a base de fusos estar disponível em máquinas que não trazem ela no sistema, como Windows e algumas imagens Docker enxutas. Não mexi em nada dentro de `tests/`.

Uma correção mais rápida que apareceu na conversa com o agente foi definir `TZ=America/Recife` no workflow do Actions ou no Dockerfile. Recusei porque isso só faria o teste passar naquele ambiente e o código continuaria errado em qualquer outra máquina ou servidor configurado em outro fuso, o que o próprio enunciado diz que não conta como correção.
