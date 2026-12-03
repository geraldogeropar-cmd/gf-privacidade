# Projeto: configuração do teclado no Keyboard Designer

Última atualização: 03/12/2026 (sessão interrompida pelo cliente às 00:56, a retomar no dia seguinte).

## Contexto

- Aparelho: Android.
- App: Keyboard Designer (Beta), versão 5.88.14.
- Design em edição: **QWERTY**, modo **Letras minúsculas**.
- Objetivo: incluir, excluir e mover teclas.

## Funcionamento do app

| Recurso | Como fazer | Situação |
|---|---|---|
| Editar teclas | Aba **Teclas**, na barra inferior | Confirmado |
| Selecionar tecla | Tocar na tecla da prévia (fica com contorno vermelho) | Confirmado |
| Desbloquear posições | **⋮ → Desbloquear as posições das teclas** (aparece um cadeado aberto "Pos" no topo) | Confirmado |
| Mover tecla | Com as posições desbloqueadas, arrastar a tecla sobre outra: as duas trocam de lugar | Confirmado |
| Incluir tecla | Selecionar uma tecla e tocar em **+ Tec**: a tecla nova entra à direita da selecionada | Confirmado |
| Definir o que a tecla escreve | Campo de **Ação pressionar** → **Tipo de função** ▼ → **Escrever** → tocar no campo **Escrever** → abre o seletor de caracteres (o teclado do celular não abre) → aba **Grupo**, lista **Caracteres principais** (nomes em inglês) → tocar no caractere → conferir o campo do topo → OK | Confirmado (tecla `\` feita) |
| Símbolo desenhado na tecla | Não é preenchido sozinho pela função Escrever; fica no campo **Símbolo**, na mesma janela | Pendente |
| Desfazer / refazer | Seta curva para a esquerda / para a direita, no topo | Confirmado |
| Excluir tecla | Selecionar a tecla e usar **⋮ → Apagar** | Não testado |
| Travar posições de novo | Tocar no cadeado "Pos" | Não testado |

## Limitações e lições

- Ao minimizar o app, ele volta à tela inicial e a tecla perde a seleção. Sair e voltar é trabalhoso para o cliente.
- O site oficial (keyboarddesigner.com) está bloqueado na rede da sessão; o cliente recusou liberar em 03/12/2026.
- Exportar/importar designs exige o pacote pago EDP (fonte: site oficial, via busca).
- Lição: verificar os prints já recebidos antes de pedir um novo.

## Pedido do cliente

Incluir na linha do microfone (linha de cima), nesta ordem:

`\` `/` `-` `+` `=` `*` `"` `!` `?` `;`

## Andamento

1. Tecla nova criada à direita do microfone (coluna 3, linha 6), ainda sem função.
2. A janela da **Ação pressionar** dessa tecla ficou aberta, com:
   - Tipo de função: **Escrever** (o campo **Escrever** ainda está vazio);
   - a caixa **Tamanho da fonte e posição do design** desmarcada por engano (deve ficar marcada).
   - Nada foi confirmado com OK.

## Pendências e próxima ação

1. Abrir o app e verificar se a tecla nova ao lado do microfone ainda existe e se a janela ficou aberta.
2. Marcar de novo a caixa **Tamanho da fonte e posição do design**.
3. Digitar `\` no campo **Escrever**, verificar se o **Símbolo** é preenchido sozinho e tocar em OK.
4. Repetir para as outras 9 teclas.
5. Decidir o que fazer com a tecla vazia que já existia à esquerda do microfone.
6. Coletar as teclas a excluir e a mover (o cliente ainda não informou).
7. Ao final, travar as posições e testar o teclado.
8. Observação a verificar: a tecla da engrenagem deixou de mostrar "5.88" (provavelmente só exibição).
