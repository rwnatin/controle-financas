# Controle de Finanças

Aplicativo web simples de controle financeiro pessoal, executado no navegador.

## Funcionalidades

- Registrar uma transação com descrição, valor e tipo (Entrada ou Saída).
- Listar as transações registradas, com valores de entrada e saída destacados por cor.
- Excluir uma transação da lista.
- Ver os totais de Entradas, Saídas e o Total (entradas menos saídas), formatados em reais (R$).
- Manter os dados salvos no navegador com `localStorage`, para continuarem disponíveis ao recarregar a página no mesmo navegador.
- Exibir um alerta quando descrição ou valor são enviados vazios.

## Tecnologias

- HTML
- CSS
- JavaScript

## Como executar

Abra o arquivo `index.html` em um navegador. Não é necessário instalar dependências nem iniciar um servidor.

## Casos de teste manuais

Cenários básicos para verificação manual (não automatizados):

1. **Adicionar entrada:** informar uma descrição e um valor, selecionar "Entrada" e clicar em "Incluir". Resultado esperado: a transação aparece na lista e o total de Entradas e o Total aumentam pelo valor informado.
2. **Adicionar saída:** informar uma descrição e um valor, selecionar "Saída" e clicar em "Incluir". Resultado esperado: a transação aparece na lista e o total de Saídas aumenta e o Total diminui pelo valor informado.
3. **Conferir o total:** adicionar uma entrada e uma saída com valores conhecidos. Resultado esperado: o Total corresponde a entradas menos saídas.
4. **Excluir transação:** clicar no botão de excluir de um item da lista. Resultado esperado: o item some da lista e os totais são recalculados.
5. **Campos vazios:** clicar em "Incluir" sem descrição ou sem valor. Resultado esperado: um alerta pede para preencher todos os campos e nenhuma transação é adicionada.
6. **Valor inválido:** informar texto não numérico no campo de valor e incluir. Resultado esperado a verificar: o comportamento atual deve ser observado e registrado, pois o campo aceita texto livre.
7. **Persistência:** adicionar uma transação e recarregar a página. Resultado esperado: a transação continua na lista.
