# GH900

GitHub Foundations Parte 1 de 2
https://learn.microsoft.com/pt-br/training/modules/introduction-to-github/

Introdução ao GitHub

unidade 1 - Introdução
unidade 2 - O que é o GitHub?
 
O pilar de Segurança da Plataforma GitHub Enterprise é responsável por integrar a segurança diretamente ao processo de desenvolvimento. Ele inclui ferramentas nativas como CodeQL (análise de código), verificação de segredos, Dependabot e visão geral de segurança, garantindo que o código permaneça protegido sem precisar sair da plataforma.

Os Gists são mini-repositórios do GitHub ideais para compartilhar snippets de código, arquivos de configuração e pequenas informações de forma leve, sem precisar criar um repositório completo. Um Gist público é visível para todos e pode ser encontrado por busca — perfeito para o cenário descrito. Repositórios privados exigem mais configuração e Wikis são para documentação de projetos existentes.

Sobre Gists secretos: (A) é correto — eles não aparecem em resultados de busca do GitHub nem são listados publicamente. (C) é correto — apesar de não serem públicos, qualquer pessoa com a URL pode acessá-los, portanto não são verdadeiramente privados. (B) é incorreta: eles não são exclusivos do criador. (D) é perigosamente incorreta: o GitHub alerta explicitamente para nunca armazenar dados sensíveis em gists, mesmo secretos.

A Wiki do repositório é a seção dedicada para hospedar documentação longa e detalhada sobre o projeto — como guias de uso, design e princípios. O README.md é para descrições rápidas e resumidas (página principal do repo). O GitHub Pages hospeda sites estáticos públicos. Os Gists são para snippets pequenos. Para documentação estruturada e extensa vinculada ao repositório, a Wiki é a escolha correta.

Repositórios privados são acessíveis somente pelo criador, por pessoas com acesso explicitamente concedido e, no caso de repositórios de organizações, por membros com permissão adequada. Repositórios públicos são visíveis para qualquer pessoa na internet. Não existem configurações chamadas 'Secreto' ou 'Restrito' nas opções padrão de visibilidade de repositório do GitHub — essa é uma pegadinha comum em provas.

O Git é o motor de controle de versão, mas por si só não oferece colaboração em equipe. O GitHub adiciona sobre o Git uma plataforma completa: pull requests para revisão de código, issues para rastreamento de tarefas, GitHub Actions para automação, Copilot para IA, CodeQL para segurança e muito mais. O Git continua sendo a base — o GitHub amplifica suas capacidades para equipes.

O pilar de Escala representa justamente a capacidade do GitHub de operar em dimensões globais: mais de 100 milhões de desenvolvedores e mais de 420 milhões de repositórios. Isso demonstra que a plataforma foi construída para crescer com qualquer organização — de uma startup de 8 pessoas até as maiores empresas do mundo.

Este é um ponto crítico que a prova GH-900 costuma cobrar: Gists secretos não são privados — eles apenas não aparecem em resultados de busca pública. Qualquer pessoa que possua a URL consegue acessar o conteúdo, mesmo sem ter uma conta no GitHub. Por isso, o GitHub alerta explicitamente para nunca armazenar informações sensíveis (senhas, tokens, chaves) em Gists, mesmo secretos.

A Wiki de um repositório privado segue a mesma regra de acesso do repositório: apenas pessoas com acesso de leitura (ou superior) ao repositório conseguem visualizá-la. Isso garante que a documentação interna fique protegida assim como o código. Já em repositórios públicos, a Wiki é acessível por qualquer pessoa.