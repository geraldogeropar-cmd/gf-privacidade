# PGR — Controle de implementação

Atualizado em 21/12/2026.

## Regra de manutenção

Verificação obrigatória do Claude sempre que o PGR mudar ou um app novo for criado (incluída em 22/12/2026, após falha: o PGR v1.0 entrou em vigor sem que o Claude Code dos apps fosse orientado a segui-lo):

1. `PGR_vigente.md` e PDF atualizados.
2. Resumo nas preferências do claude.ai (Configurações > Seu Claude > Instruções) coerente com o PGR.
3. `CLAUDE.md` de cada app (repositório) com a regra principal apontando para o link fixo do PGR.
4. `CLAUDE.md` geral do notebook (`.claude\CLAUDE.md`, na pasta do usuário do Windows) com a mesma regra.
5. Item 13.1 do PGR e planilha `Controle_dos_Apps.xlsx` com todos os apps.
6. Cada ponto verificado com evidência, não presumido (item 5).


- `PGR_vigente.md` (link fixo usado por outras IAs) é atualizado a cada alteração aprovada, junto com a versão numerada e o PDF. Instruções em `Como_usar_o_PGR_em_outras_IAs.md`.

## Situação

| Versão | Situação |
|---|---|
| 0.2 | Não vigente desde 21/12/2026. Preservada como histórico (item 8.4). |
| 1.0 | **Vigente desde 21/12/2026.** Estrutura aprovada em 03/12/2026. Em 20/12/2026, incluídos os itens 4.4 (repetir na orientação; formato adequado à cópia), 7.1.1 (plano de ações), 13.1 (aplicativos sujeitos ao PGR, com planilha anexa Controle_dos_Apps.xlsx no repositório gestao-apps) e 17.1 (sigla dos aplicativos). Conteúdo integral e anexos aprovados pelo cliente em 21/12/2026. Em 21/12/2026, incluído o item 17.2 (padrão de ícone dos aplicativos). Documento evolutivo (item 12). |

## Concluído em 21/12/2026

- `CLAUDE.md` deste repositório aponta para a v1.0.
- v0.2 identificada como não vigente.
- Resumo das preferências do claude.ai atualizado neste repositório (`PGR_resumo_preferencias.txt`) e colado pelo cliente em Configurações > Seu Claude > Instruções.

## Verificação de 22/12/2026 (alteração do item 7.2 — liquidar pendências no momento)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados; link fixo conferido com a regra nova. ✓
2. Resumo das preferências atualizado e colado pelo cliente em Configurações > Seu Claude > Instruções (confirmado: "Salvo"). ✓
3. CLAUDE.md dos apps (CGF, RMI, GAO, ACM) e do notebook: apontam para o link fixo, que já traz a regra; nada a alterar. ✓
4. Item 13.1 e planilha: sem mudança de apps. ✓

## Verificação de 22/12/2026 (alteração do item 17 — pastas dos apps no notebook)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados; link fixo conferido. ✓
2. Resumo das preferências: item não consta do resumo; nada a alterar. ✓
3. CLAUDE.md dos apps e do notebook: leem o PGR pelo link fixo; nada a alterar. ✓
4. Planilha Controle_dos_Apps.xlsx: coluna Pasta já com D:\AndroidStudioProjects\<sigla>. ✓

## Verificação de 22/12/2026 (alteração do item 7.5 — checklist de encerramento)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados; link fixo conferido. ✓
2. Resumo das preferências atualizado (item 8) e colado pelo cliente em 22/12/2026 ("Feito"). A partir desta versão, as instruções mandam ler o PGR vigente pelo link fixo no início de cada conversa; o resumo fica como reserva e só precisa ser recolado se mudar um item do próprio resumo. ✓
3. CLAUDE.md dos apps e do notebook: leem o PGR pelo link fixo; nada a alterar. ✓
4. Checklist publicado em gestao-apps/CHECKLIST_ENCERRAMENTO.md; plano com coluna "Onde se faz". ✓

## Verificação de 22/12/2026 (item 29 — retirada do nome "Método PIM")

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências: não cita o item; nada a alterar. ✓
3. CLAUDE.md e PGD do CGF: nome padronizado para "Valores monetários" (PR no gestao-financeira-gf, 22/12/2026). ✓

## Verificação de 22/12/2026 (itens 7.2 e 17 — aviso de andamento, local único, chaves)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências: não muda nenhum dos 9 itens; chega às conversas pelo link com `?v=`. Nada a recolar. ✓
3. CLAUDE.md dos apps: leem o PGR pelo link fixo; nada a alterar. ✓
4. Pasta das chaves no OneDrive: renomear `GF_Chave_Assinatura_NAO_APAGAR` para `Chaves_Assinatura_NAO_APAGAR`, trazer a chave do RMI do Google Drive e retirar a cópia de lá — pedido ao Claude Code do notebook em 22/12/2026; plano e planilha atualizados depois da conferência. Pendente.

## Verificação de 22/12/2026 (item 4.1 — falar só o necessário)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências: o item 2 já pede comunicação curta, sem informações não pedidas; nada a recolar. ✓
3. CLAUDE.md dos apps: leem o PGR pelo link fixo; nada a alterar. ✓

## Verificação de 22/12/2026 (item 8.5 — releitura do PGR)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências e CLAUDE.md dos apps: leem o PGR pelo link; nada a alterar. ✓

## Verificação de 22/12/2026 (item 16 — restaurar backup pelo Compartilhar)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. CGF já segue a regra (versão 4064). RMI, GAO e ACM: aplicar quando tiverem backup. Resumo das preferências: nada a recolar. ✓

## Regra de manutenção do resumo (22/12/2026)

Alteração do PGR chega às conversas do claude.ai pelo link fixo, sem nova colagem. Recolar o resumo só quando a alteração mudar um dos 9 itens do resumo.

Limitação conferida em 22/12/2026: a ferramenta de leitura de páginas do claude.ai devolveu uma cópia guardada do link de 21/12/2026 23h41 (UTC), sem a alteração do item 7.5 publicada horas depois. Logo, alterações do PGR podem levar horas para chegar às conversas pelo link. Por isso, toda alteração que mudar comportamento esperado nas conversas deve ir também para o resumo (e ser recolada).

Solução adotada em 22/12/2026 (11h27): a cópia guardada é por endereço; acrescentar ao link um complemento novo (`?v=AAAAMMDDHHMM`) faz a ferramenta buscar a versão atual — testado: o link com `?v=20261222` trouxe o item 7.5 já atualizado, enquanto o link puro seguia com a cópia de 21/12 23h41 UTC (mais de 15 h de atraso, medido às 10h03 e 11h06). As instruções do claude.ai foram recoladas pelo cliente com essa forma. Outras IAs devem usar a mesma forma (ver Como_usar_o_PGR_em_outras_IAs.md).

## Verificação de 23/12/2026 (item 8.5 — releitura automática, com anexos)

No Claude Code do notebook, um gancho (hook) relê a cada mensagem do cliente o PGR vigente e todos os anexos listados em `gestao-apps/ANEXOS_PGR.txt` (hoje: `Controle_dos_Apps.xlsx`, lida sem abrir o Excel). Tempo medido: cerca de 2 s por mensagem. A primeira linha traz uma marca (md5) do PGR e dos anexos; se mudar, a IA lê o texto completo de novo. Motivo: em 23/12/2026 a IA deixou de reler o PGR durante a sessão e perguntou ao cliente o que o PGR já decidia (padronização entre apps, PGI-02).

## Verificação de 23/12/2026 (item 8.5 — checklist por momento de uso)

A releitura passou a ter duas camadas: a cada mensagem do cliente, o bloco “A cada resposta” de `gestao-apps/CHECKLIST_PGR.md` (checklist extraído do PGR, 51 linhas em três blocos); antes de programar (gerar app, commit, PR) ou de alterar documentos, o bloco “Programar” ou “Documentar”, por gancho automático; o PGR e os anexos inteiros no início da conversa, depois de cada resumo automático, quando houver mudança e quando o cliente pedir (mensagem com “leia/releia o PGR”). Motivo: injetar o PGR inteiro (50 KB) a cada mensagem enchia a conversa, provocava resumos e as regras se perdiam neles. Testado em 23/12/2026: os três blocos e a releitura depois de resumo dispararam sozinhos. Eficácia a verificar pelo uso (item 9.4).

## Verificação de 24/12/2026 (item 4.2 — campo de mensagem do cliente)

Regra incluída no PGR, no resumo das preferências e em `gestao-apps/CHECKLIST_PGR.md`. O texto que o próprio aplicativo do Claude sugerir no campo de mensagem é função do aplicativo, não da IA: a regra escrita não o desliga. Falta o cliente recolar o resumo no claude.ai.

## Verificação de 26/12/2026 (item 13.1 — app novo ACC)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências: não muda nenhum dos 9 itens; nada a recolar. ✓
3. CLAUDE.md do ACC: criado no repositório `acc`, com a regra do link fixo do PGR (ação 36 do plano). ✓
4. CLAUDE.md geral do notebook: aponta para o link fixo, segundo as verificações anteriores; não conferido em 26/12/2026 (notebook sem acesso nesta conversa).
5. Planilha Controle_dos_Apps.xlsx e plano único com o ACC. ✓

## Verificação de 26/12/2026 (item 17.2 — ícone do ACC)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências e CLAUDE.md dos apps: nada a alterar. ✓
3. Arquivos-mestre em `gestao-apps/icones` e planilha atualizada. ✓

## Verificação de 27/12/2026 (item 6.2 — caminho fora do padrão)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências: item 7 alterado em PGR_resumo_preferencias.txt; recolado pelo cliente em Configurações > Seu Claude > Instruções em 27/12/2026 (informado por ele). ✓
3. CLAUDE.md dos apps: apontam para o link fixo do PGR; nada a alterar. ✓
4. CLAUDE.md geral do notebook: aponta para o link fixo, segundo as verificações anteriores; não conferido em 27/12/2026.
5. Item 13.1 e planilha: sem mudança. ✓

## Verificação de 02/01/2027 (item 7.5.1 — encerramento do uso do notebook)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências: o item 8 já trata da liberação do notebook; nada a recolar. ✓
3. CLAUDE.md dos apps: apontam para o link fixo do PGR; nada a alterar. ✓
4. CLAUDE.md geral do notebook: aponta para o link fixo; conferido em 02/01/2027. ✓
5. Item 13.1 e planilha: sem mudança. ✓
6. `gestao-apps/CHECKLIST_PGR.md` e `CHECKLIST_ENCERRAMENTO.md`: remissão ao item 7.5.1 incluída (PR 2 do gestao-apps). ✓

## Verificação de 02/01/2027 (item 8.6 — chat único)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências: não trata de chats por projeto; nada a recolar. ✓
3. Prazo de guarda das conversas: `cleanupPeriodDays` em 3650 dias na configuração do Claude Code do notebook; conferido em 02/01/2027. ✓
4. Índice `gestao-apps/INDICE_DE_ASSUNTOS.md` e linha 8.6 do `CHECKLIST_PGR.md`: criados e ajustados em 02/01/2027. ✓

## Verificação de 02/01/2027 (itens 4.4, 7.4 e 7.5 — refazer caminho, teste de uso e encerramento de assunto)

1. PGR_v1.0.md, PGR_vigente.md e PDF atualizados. ✓
2. Resumo das preferências: sem alteração nesta revisão.
3. CLAUDE.md dos apps: apontam para o link fixo do PGR; nada a alterar. ✓
4. Linhas 4.4, 7.4 e 7.5 do `gestao-apps/CHECKLIST_PGR.md`: incluir depois do aceite desta alteração. Pendente (Claude).

## Pendências

1. Com gravação liberada no repositório `gestao-financeira-gf`:
   - marcar PGD e PGI v1.7 como não vigentes (histórico);
   - ~~incluir referência ao PGR no `CLAUDE.md` do CGF~~ — concluído em 22/12/2026;
   - rever a configuração de aprovações automáticas do CGF (PGR item 6.3).
2. ~~Incluir referência ao PGR v1.0 no `CLAUDE.md` dos demais apps (RMI, GAO, ACM)~~ — concluído em 22/12/2026 (ação 18 do plano).
3. O `PGR_v0.2.pdf` original permanece sem marcação interna; a identificação de não vigente está neste controle e no `PGR_v0.2.md`.
