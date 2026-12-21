---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar os exercícios do VS Code, prepare todo o ambiente. Você criará sua própria cópia do repositório Tailspin Toys, iniciará um [codespace][codespaces] e confirmará que o GitHub Copilot Chat está ativo no editor.

## Configurar o repositório do laboratório

Para criar uma cópia do repositório, crie uma instância a partir do [modelo][template-repository]. A nova instância conterá todos os arquivos necessários para o laboratório.

1. Em uma nova janela do navegador, acesse o [modelo Tailspin Toys][tailspin-template].
2. Selecione **Use this template** e depois **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um evento conduzido pelo GitHub ou pela Microsoft, siga as instruções dos mentores. Caso contrário, use uma organização com acesso ao GitHub Copilot.
4. Anote o caminho criado (**organization-or-user-name/repository-name**).

> [!NOTE]
> **Seu backlog está pronto**
>
> Quando você cria o repositório a partir do modelo, um backlog de issues do GitHub é criado automaticamente. Você trabalhará a partir dessas issues durante todo o workshop.

## Criar um codespace

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código no navegador.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.
3. Selecione a guia **Codespaces** e o botão **+** para criar um codespace.

    ![Botão Code](../../../_images/ex0-code-button.png)

> [!CAUTION]
> Você retornará ao codespace em um exercício futuro. Por enquanto, deixe-o aberto em uma guia do navegador.

> [!NOTE]
> Este workshop pode ser executado em um codespace ou em um [contêiner de desenvolvimento][dev-containers] local. Ambos fornecem todos os pré-requisitos necessários.

## Usar o GitHub Copilot Chat e o modo agente

Para usar o modo agente do GitHub Copilot Chat, instale a extensão no IDE. Ela já estará disponível se você estiver usando um GitHub Codespace.

> [!TIP]
> Se não tiver a extensão, [instale-a no Visual Studio Code Marketplace][copilot-chat-extension]. Em seguida, abra a visualização **Extensions**, procure **GitHub Copilot Chat** e selecione **Install**.

1. Retorne ao codespace.
2. Se o Copilot Chat não estiver visível à direita do editor, selecione o ícone **Copilot Chat** no topo.
3. Digite uma mensagem como "Hello world" na janela do Copilot Chat e selecione <kbd>Enter</kbd>.
4. Autentique-se no GitHub se solicitado.
5. Após a autenticação, a janela do Copilot Chat deverá aparecer.

## Resumo

Você criou uma cópia do repositório do laboratório e confirmou o ambiente necessário para começar a escrever código.

## Próximo passo

Comece a usar o Copilot. Continue para o [Exercício 1 - Instruções personalizadas][next-lesson].

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
