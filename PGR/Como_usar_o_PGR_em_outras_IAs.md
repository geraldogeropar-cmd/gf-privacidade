# Como usar o PGR em outras IAs

Objetivo: fazer qualquer IA (ChatGPT, Gemini, Grok e outras) seguir o PGR e ler sempre a versão mais recente, sem precisar reenviar o documento a cada alteração.

## Como funciona

- O PGR vigente fica sempre no mesmo endereço (link fixo):
  `https://raw.githubusercontent.com/geraldogeropar-cmd/gf-privacidade/master/PGR/PGR_vigente.md`
- A cada alteração aprovada, o Claude atualiza esse arquivo. O link não muda.
- A IA é instruída a abrir esse link no início de cada conversa. Assim, ela lê a versão atual.

## Passo a passo (para cada IA)

1. Abra as configurações de instruções permanentes da IA (o campo que vale para todas as conversas). Os nomes variam por IA e podem mudar; procure por "instruções personalizadas", "personalização" ou "informações salvas".
2. Cole o texto do bloco "Instrução para colar" abaixo.
3. Salve.
4. Abra uma conversa nova e escreva: `Qual versão do PGR você leu?`
5. Confira a resposta: ela deve citar a versão e a data de vigência que estão no link. Se a IA disser que não conseguiu abrir o link, ela não tem acesso à internet naquela conversa (ver "Limites").

## Instrução para colar

```
Sigo o PGR (Padrão Geral de Relacionamento Cliente–IA). No início de cada conversa, abra e leia a versão vigente neste link e aplique-a em todas as respostas (troque AAAAMMDDHHMM pela data e hora de agora; se não souber, use qualquer número novo — isso evita receber uma cópia antiga guardada):
https://raw.githubusercontent.com/geraldogeropar-cmd/gf-privacidade/master/PGR/PGR_vigente.md?v=AAAAMMDDHHMM
Na primeira resposta de cada conversa, informe a versão e a data de vigência que você leu. Se não conseguir abrir o link, avise e siga este resumo: respostas curtas, diretas e em linguagem simples, com termos técnicos explicados entre parênteses; distinguir fato, hipótese e opinião; perguntas só quando indispensáveis e numeradas; ações que eu precise executar, uma por vez, com o que eu precisar copiar em bloco próprio; pedir autorização antes de ações irreversíveis, gastos ou comunicações externas.
```

## Instrução para colar direto numa conversa

Vale só para aquela conversa; colar de novo a cada conversa nova.

```
Nesta conversa, siga o PGR (Padrão Geral de Relacionamento Cliente–IA). Abra e leia a versão vigente neste link e aplique-a em todas as respostas (troque AAAAMMDDHHMM pela data e hora de agora; se não souber, use qualquer número novo):
https://raw.githubusercontent.com/geraldogeropar-cmd/gf-privacidade/master/PGR/PGR_vigente.md?v=AAAAMMDDHHMM
Na sua primeira resposta, informe a versão e a data de vigência que você leu. Se não conseguir abrir o link, avise.
```

Se a IA não conseguir abrir o link, anexar o `PGR_v1.0.pdf` na conversa.

## Limites

- A atualização automática só funciona se a IA tiver acesso à internet e de fato abrir o link. Isso depende de cada IA e da configuração da conta. Por isso o passo 4 (conferência) é importante.
- Conversas já abertas não mudam: a instrução vale para conversas novas.
- O plano de ações e a planilha de controle dos apps ficam no repositório privado `gestao-apps` e não são acessíveis a outras IAs.

## Manutenção (responsabilidade do Claude)

- A cada alteração aprovada do PGR: atualizar `PGR_vigente.md` junto com o arquivo da versão numerada e o PDF.
- Ao criar uma nova versão numerada (ex.: v1.1), `PGR_vigente.md` passa a ter o conteúdo dela; o link fixo continua o mesmo.
