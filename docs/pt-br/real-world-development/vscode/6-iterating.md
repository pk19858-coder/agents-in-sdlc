---
title: "Exercício 6 - Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lição anterior: monitorar e gerenciar agentes][previous-lesson] |
| :-- |

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência do usuário. Usou o modo de agente para adicionar filtragem no cliente e no servidor, o servidor Playwright MCP para testar manualmente o recurso em um navegador e, em seguida, um agente personalizado para implementar recursos de acessibilidade — controles de alto contraste e modo claro — e orientar a sessão em andamento para ampliar o trabalho. Agora, é hora de publicar o trabalho local e revisá-lo da mesma forma que sua equipe faria.

### Cenário

Os fundamentos do design de software e do DevOps não mudam com a inclusão de IA generativa. Você ainda precisa de um ciclo de revisão real para tudo o que o Copilot produz. Com isso em mente, vamos enviar as alterações de acessibilidade do Codespace para o repositório remoto, abrir um pull request e examinar o diff antes de envolver o restante da equipe.

## Publicar os recursos de acessibilidade

Os controles de alto contraste e modo claro implementados com o agente personalizado de acessibilidade no [Exercício 4][exercise-4] e no [Exercício 5][exercise-5] estão no Codespace como alterações registradas em commits. Vamos enviá-las para uma branch e abrir um pull request para que o restante da equipe possa revisar.

1. Volte ao Codespace.
2. Abra a exibição **Source Control** no VS Code.
3. Confirme que as alterações de acessibilidade estão registradas em commits. Se ainda houver alterações do Exercício 5 sem commit, prepare-as e faça commit agora com uma mensagem descritiva, como `Add high-contrast and light-mode toggles`.
4. Publique a branch selecionando **Publish Branch** ou usando o menu **...** e selecionando **Push**.
5. O VS Code oferecerá a opção de abrir a nova branch no github.com. Aceite a solicitação ou acesse o repositório manualmente e selecione **Compare & pull request** no banner da branch.
6. Defina um título claro, como `Add high-contrast and light-mode toggles`, e uma descrição curta que resuma o que foi feito e por quê.
7. Selecione **Create pull request**.
8. Quando o PR estiver aberto, selecione a guia **Files changed** para revisar todo o trabalho. Preste atenção especial a:
   - Os componentes de interface para alternar entre os modos.
   - O uso do armazenamento local para manter as preferências do usuário.
   - As alterações de CSS ou de estilo para os modos de alto contraste e claro.
   - Os atributos de acessibilidade, como rótulos ARIA e navegação por teclado.
   - O código JavaScript/TypeScript que controla a alternância entre os modos.

9. Volte à guia **Conversation**.
10. Se algum fluxo de trabalho estiver aguardando aprovação, selecione **Approve and run workflows**.

    ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

11. Aguarde a conclusão dos fluxos de trabalho. Se tudo correr bem, eles serão aprovados.

> [!TIP]
> Quer uma segunda opinião sobre o trabalho de acessibilidade? Marque `@copilot` em um comentário no PR com uma solicitação, como "revise este PR para encontrar outros problemas relacionados às WCAG" ou "sugira melhorias para a navegação por teclado". O Copilot iniciará uma nova sessão para atender ao comentário.

## Exercício opcional — continuar explorando localmente

Trabalhar de forma iterativa com um agente no IDE é uma habilidade que só se desenvolve com a prática. Algumas ideias para outras sessões no VS Code:

- Adicionar um formulário para que apoiadores demonstrem interesse na página de detalhes do jogo.
- Implementar paginação na lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados em `src/lib/`.
- Ampliar o escopo do agente de acessibilidade — por exemplo, auditar a ordem de foco do teclado no site inteiro.

## Resumo

Parabéns — você concluiu o percurso do VS Code! Neste laboratório, você:

- **Usou o Playwright MCP para testar manualmente o recurso.** Adicionou o servidor Playwright MCP e deixou o Copilot controlar um navegador para verificar a filtragem antes de abrir um pull request.
- **Orientou o modo de agente durante alterações coordenadas em toda a pilha.** Adicionou um recurso de filtragem que envolveu o cliente, o servidor e os testes em uma única sessão.
- **Usou um agente personalizado.** Selecionou o agente de acessibilidade no seletor de agentes e acompanhou a implementação do modo de alto contraste no repositório.
- **Gerenciou e orientou uma sessão de agente.** Revisou as alterações propostas diretamente no editor, aceitou as desejadas e ampliou a sessão com uma solicitação adicional para o modo claro.
- **Concluiu o ciclo com um pull request.** Publicou o trabalho local e o revisou de ponta a ponta como sua equipe faria.

## Revisão e próximos passos

Este exercício encerra o percurso obrigatório do VS Code. Você pode parar aqui com o workshop concluído.

Se quiser ampliar sua compreensão dos recursos de agente do Copilot, os outros percursos abordam cenários relacionados em ambientes diferentes:

- 💻 **[Percurso da CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills, um agente personalizado de QA, Playwright MCP, Agent Merge e transferências com reconhecimento de contexto.
- ☁️ **[Percurso do agente de nuvem](../../cloud/)** — concentre-se em atribuir issues ao agente de nuvem, acompanhar sessões pela página de agentes e iterar de forma assíncrona nos pull requests.

Você também pode continuar desenvolvendo o trabalho iniciado. O [awesome-copilot][awesome-copilot] é uma ótima fonte de arquivos de instruções, agentes personalizados e skills que podem ser adaptados aos seus projetos.

Como extensão opcional, [Opcional: incorporar o Foundry][exercise-7] usa o VS Code e o Microsoft Foundry Toolkit para preparar um modelo, implantar um Backer Concierge e conectá-lo ao site.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: gerenciar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
