GitHub Foundations Parte 1 de 2 https://learn.microsoft.com/pt-br/training/modules/introduction-to-github/

Componentes do fluxo do GitHub
https://learn.microsoft.com/pt-br/training/modules/introduction-to-github/3-components-of-github-flow


*********************************************************************
Como funciona o processo de fluxo do Git.


Os desenvolvedores criam feature branches a partir de develop para construir novas funcionalidades.
Quando é hora de um lançamento, uma ramificação de lançamento é criada a partir de develop. Isso isola o trabalho de preparação do lançamento para que o desenvolvimento possa continuar sem interrupções.

As correções de bugs podem ser adicionadas à ramificação de lançamento, mas os principais recursos deverão aguardar uma versão futura.

Quando estiver pronta, a ramificação de lançamento é mesclada em master e marcada com um número de versão. O GitHub pode usar essas tags para ajudá-lo a gerar notas de versão.

A mesma ramificação de lançamento deve ser mesclada novamente ao develop para manter a sincronia.

Se surgir um erro crítico de produção, um hotfix branch será criado a partir de master. Uma vez corrigido, ele é mesclado em ambos master e develop.

*********************************************************************

Como funciona o processo de fluxo do GitHub.

Comece criando um branch para que suas alterações, recursos ou correções não afetem o branch principal.

Em seguida, faça suas atualizações na ramificação. Se o fluxo de trabalho o suportar, você poderá implantar alterações dessa ramificação para testá-las antes de mesclar.

Agora, abra um pull request para solicitar feedback e começar uma revisão.

Em seguida, examine os comentários e faça as atualizações necessárias com base nos comentários da sua equipe.

Por fim, quando terminar suas mudanças, receba aprovação e mescle o a solicitação de pull na ramificação principal.

Depois disso, exclua a ramificação para manter seu repositório limpo e evitar o uso de ramificações desatualizadas.



*********************************************************************

🔀 Pull Requests (PR)

Um pull request é o mecanismo usado para sinalizar que os commits de um branch estão prontos para ser mesclados em outro branch.

O membro da equipe que submete o PR pede a um ou mais revisores que verifiquem o código e aprovem o merge. Esses revisores têm a oportunidade de comentar as alterações, adicionar as suas próprias, ou usar o pull request para discussão adicional. 

Pontos importantes sobre PRs:

Quando você cria um pull request, inclua um resumo das alterações e qual problema elas resolvem.

Alguns repositórios exigem uma revisão aprovada antes que pull requests possam ser mesclados. Se quiser feedback antecipado antes de concluir suas alterações, você pode marcar seu pull request como rascunho (Draft).

Após o merge, o GitHub retém o histórico de comentários e commits no pull request para ajudar futuros colaboradores a entenderem as alterações. 