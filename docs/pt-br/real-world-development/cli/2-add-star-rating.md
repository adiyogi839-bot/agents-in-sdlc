---
title: "Lição 2 - Adicionar avaliações por estrelas: uma conquista rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cartões dos jogos, revise-a em um navegador encaminhado e integre-a como seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e experimentou uma conversa, é hora de fazer sua primeira alteração no projeto. Ela será pequena: os jogos já têm uma avaliação por estrelas nos dados, mas os cartões da página inicial ainda não a exibem. Peça ao agente que a apresente, revise a alteração e integre-a como seu primeiro pull request.

Nesta lição, você vai:

- iniciar uma conversa focada no Copilot em uma branch de recurso;
- solicitar que o agente faça uma pequena alteração no projeto;
- revisar a alteração com `/diff`;
- executar o aplicativo para confirmar a alteração em um navegador encaminhado;
- abrir e integrar seu primeiro pull request.

## Cenário

Cada jogo no Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes do jogo. Porém, os cartões da página inicial mostram apenas o título, a categoria, o editor e a descrição. Como aquecimento, peça ao agente que mostre a avaliação existente em cada cartão — uma alteração pequena e independente, perfeita para sua primeira sessão.

## Anatomia de uma conversa

Uma **conversa** é o espaço em que você trabalha no Copilot CLI em uma tarefa. Ao contrário do aplicativo Copilot, uma conversa comum no CLI usa o repositório e a branch Git atualmente ativos no terminal, sem criar um worktree dedicado. As conversas salvas permitem retornar à mesma discussão posteriormente, enquanto os arquivos e a branch continuam sendo estado Git comum no disco.

## Iniciar uma conversa e solicitar a alteração

1. Retorne ao Codespace.
2. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicie o Copilot:

   ```bash
   copilot --yolo
   ```

4. Inicie uma nova sessão com `/new` e pressione <kbd>Enter</kbd>.
5. Use este prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## Revisar o diff

1. Digite `/diff` e inspecione todos os arquivos alterados.
2. Confirme que o cartão mostra a avaliação numérica quando ela existir e `No rating yet` quando `starRating` for `null`.
3. Confirme que os testes cobrem os dois estados.
4. Revise os resultados das verificações executadas pelo Copilot.
5. Pressione <kbd>Esc</kbd> para sair da tela de diff.

> [!NOTE]
> Como o Copilot, assim como todas as ferramentas de IA generativa, é probabilístico e não determinístico, seu código pode variar. Revise o comportamento em vez de esperar uma implementação exata.

## Verificar as alterações

1. Solicite ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Confirme que os cartões mostram as avaliações em uma escala de cinco.
4. Solicite ao Copilot que interrompa o servidor:

   ```plaintext
   Stop the development server you started.
   ```

## Abrir e integrar o primeiro pull request

1. Solicite ao agente padrão que confirme a alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Digite `/pr create`. O Copilot CLI envia a confirmação existente ao criar o PR e mostra a URL.
3. Abra o PR mantendo <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando a URL.
4. Revise os arquivos alterados e as verificações.
5. Quando estiver pronto, selecione **Merge pull request** e confirme a integração.
6. Retorne ao Codespace e saia do Copilot CLI com `/exit`.
7. Atualize sua branch `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Parabéns! Você concluiu sua primeira alteração com o GitHub Copilot CLI. Depois, use os modos Plan e Autopilot para criar uma funcionalidade maior a partir da issue de filtragem.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
