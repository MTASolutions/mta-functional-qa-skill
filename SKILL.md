---
name: functional-qa
description: Executa QA funcional, exploratório e de regressão em uma funcionalidade, branch ou PR. Use para testar fluxos na prática, reproduzir falhas e emitir um veredito com evidências.
---

# QA funcional

Valide a funcionalidade pela perspectiva de quem a utiliza ou integra. Use o diff para localizar mudanças e consumidores afetados. Concentre a entrega no comportamento observado. Revisão de código, correções no produto e publicação de resultados são atividades separadas, conforme o pedido.

## Preparar a rodada

- Identifique a funcionalidade, a versão sob teste e o ambiente. Em mudanças que atravessam repositórios, registre as versões de cada componente. Se o ambiente implantado tiver versão desconhecida, explicite essa limitação ao atribuir resultados a um PR.
- Consulte as instruções locais, critérios de aceite, contratos, documentação de execução e testes existentes. Descubra as ferramentas do projeto pelos manifestos e scripts. Respeite as regras de concorrência da máquina e das sessões.
- Para cada regra afetada, anote a condição inicial, a ação e o resultado observável esperado. Derive o esperado de uma fonte independente da implementação. Se uma regra estiver ambígua, prossiga com os demais cenários e identifique a decisão pendente.
- Cubra o fluxo principal e as variações que alteram o resultado. Escolha casos de limite, estado anterior, perfil de acesso, repetição, concorrência ou indisponibilidade conforme o risco concreto. Inclua regressões nos consumidores diretamente afetados.

## Executar e observar

- Use o ponto de entrada habitual da funcionalidade, como tela, endpoint, comando ou evento. Reaproveite testes focados e complemente as lacunas com execução exploratória ou scripts temporários. Mantenha novos testes no repositório quando solicitado ou previsto pelas instruções do projeto.
- Observe o resultado até a última etapa relevante para o usuário. Para uma gravação, confira o valor após nova leitura. Para processamento assíncrono, acompanhe o identificador da operação até o efeito final, com espera limitada. Em uma rejeição, confira também se o estado que deveria ser preservado continua íntegro.
- Use dados de teste identificáveis e um ambiente adequado às ações previstas. Isole efeitos externos que poderiam atingir pessoas, contas ou transações reais. Registre as fronteiras simuladas e o trecho que ficou por verificar.
- Em caso de falha, capture condição inicial, passos, esperado, observado e evidência mínima. Diferencie defeito reproduzível, falha intermitente e impedimento ambiental. Antes de repetir uma operação com efeito externo, confira o estado da tentativa anterior.
- Ao terminar, encerre os processos iniciados para a rodada e remova somente os dados e arquivos descartáveis que ela criou. Preserve evidências úteis e oculte credenciais e dados pessoais.

## Relatar

Informe o escopo, a versão, o ambiente e o veredito. Use **Reprovado** quando houver divergência funcional confirmada, **Bloqueado** quando faltar evidência para concluir um cenário essencial e **Aprovado** quando os critérios essenciais tiverem sido exercitados com o resultado esperado. Se houver falha e bloqueio na mesma rodada, relate ambos.

Para cada cenário, apresente o esperado, o observado e a evidência que permite conferi-lo, como comando e saída relevante, resposta de API, captura de tela ou consulta antes e depois. Marque explicitamente o que ficou sem execução. Para cada bug, forneça passos reproduzíveis, impacto e versão afetada. Limite o veredito ao escopo efetivamente validado.

Use o [modelo de relatório e handoff](references/relatorio.md) para organizar o resultado. Preserve os IDs dos achados ao retestar uma correção e registre o novo resultado na versão efetivamente exercitada.

## Trocar relatórios entre sessões

### Conectar as sessões do lote

Cada lote usa uma conversa por papel (Review, QA, Fix e Orquestração) para até quatro PRs distintos. O usuário pode trocar após três. Conte cada `org/repo#PR` uma vez, incluindo PRs complementares. Retestes e novas rodadas usam a mesma entrada. Ao trocar de PR, releia o escopo, a fonte da regra, o head e os artefatos da pasta correspondente.

Na primeira mensagem que identifique o papel, inclusive só `Review`, `QA`, `Fix` ou `Orquestração`, registre o ID real da própria conversa no cadastro compartilhado `.ai-handoff/sessoes.md`. Use o ID fornecido pelo Codex. Siga a organização em lotes do workspace. Na ausência de cadastro, crie o primeiro lote com uma vaga para cada um dos quatro papéis e uma lista de PRs. Ao editar, use `flock` em `sessoes.md.lock`, releia o arquivo sob o lock e substitua-o atomicamente. O cadastro contém apenas destinos e referências às pastas dos PRs.

Quem entra ocupa a vaga do próprio papel no lote em formação e avisa a Orquestração via `send_message_to_thread`. Se ela entrar por último, lê o cadastro diretamente. A Orquestração comunica o mapa atualizado aos participantes registrados e encaminha as pendências vigentes aos destinatários que acabaram de entrar. Registre quais IDs receberam cada versão do mapa. Uma conversa já cadastrada retoma o próprio lote. Na troca solicitada, o primeiro novo papel abre o próximo lote se preciso e os demais se juntam a ele. Preserve os destinos dos PRs em andamento até uma transferência explícita. No quarto PR, conclua ou encaminhe as pendências antes de sugerir `/new` para o próximo lote.

Ao entregar uma etapa autorizada, envie uma mensagem ao ID do próximo responsável, com repositório/PR, rodada, SHA, caminho absoluto do arquivo e ação esperada. Review, QA e Fix devolvem os resultados à Orquestração. Ela despacha o plano ao Fix e o reteste ao QA. Registre o envio aceito no artefato do remetente e confira destino, plano e versão antes de reenviar. Se faltar o destino ou a ferramenta, registre o handoff pendente para retomada. A conclusão depende do relatório do destinatário.

### Identificar a pasta do PR

Na raiz compartilhada do workspace (inclusive em worktrees), use `.ai-handoff/pr-<numero>-<autor>/`, por exemplo `.ai-handoff/pr-142-joao/`. Sem PR, use `.ai-handoff/<branch>-<autor>/`. Para o PR, consulte o repositório de destino, número, título, branch de origem e login do autor nos metadados do provedor. Para branch avulsa, use o autor identificado no pedido ou na abertura do handoff. Use o autor do último commit (`git log -1 --format='%an'`) como pista, confirmando a identidade antes de reservar a pasta. Para o caminho, normalize cada valor em minúsculas sem acentos, substitua sequências fora de `[a-z0-9]` por um hífen e remova hífens das pontas. Preserve os valores originais no cabeçalho.

Na configuração do workspace, inclua `/.ai-handoff/` no `.gitignore` da raiz compartilhada. Confira a exclusão antes de criar arquivos. Reserve a subpasta com criação exclusiva. Quem a criar publica primeiro `escopo.md` com repositório, PR/título ou branch e autor. Em pasta existente, confira essa identidade antes de acessar os relatórios. Se estiver em inicialização, aguarde a identificação. Se outra identidade ocupar o mesmo nome, acrescente `--<org>-<repo>`; para branches do mesmo repo que normalizem para o mesmo nome, acrescente os 12 primeiros caracteres do SHA-256 do nome original da branch em UTF-8. Reutilize o caminho confirmado entre rodadas. Se a branch ganhar PR, transfira o histórico para o caminho do PR entre rodadas, com as sessões informadas e sem sobrescrever outra entrega.

Mantenha os seis arquivos de handoff, quando aplicáveis, exclusivamente na pasta do PR em questão. Escreva repositório, PR/título, branch, autor, rodada e SHA (ou versão exercitada) em **cada artefato**. Registre em pastas distintas os links, SHAs e dependências dos PRs complementares. Inclua no encaminhamento o caminho absoluto do arquivo. Confira no cadastro o destino do papel para esse PR e lote. Para um ciclo anterior já em andamento, conclua no caminho documentado e preserve suas referências históricas.

Leia `retest.md` se corresponder à entrega e à versão disponível. Nesse caso, execute os casos listados e um smoke test dos consumidores diretamente afetados. Se o ambiente ainda estiver em outra versão, registre o reteste como bloqueado. Sem pedido de reteste vigente, derive os cenários do escopo original. Preserve o uso avulso da skill em outros projetos.

Grave o relatório no formato acima em `qa.md`, inclusive quando bloqueado. Identifique task, PRs, rodada inicial ou ID do reteste, versão por componente, ambiente e data. No reteste, dê um resultado individual para cada ID pedido, indicando o esperado, o observado e a evidência. Preserve o resumo do escopo inicial e as pendências anteriores ainda não exercitadas. No chat, informe veredito, contagem de bugs, cenários essenciais bloqueados e caminho do arquivo.

### Antes de usar `/new`

1. Atualize e releia o resumo desta conversa e sua entrada no índice de conversas do workspace. No Locavibe ficam em `api/.codex/docs/`. Registre lote e papel na linha única do índice. No resumo, confira cada PR do lote em uma entrada própria com autor, SHA, decisões, evidências, pendências e próximo responsável.
2. Abra `qa.md` com veredito, IDs e resultado por cenário e confira seu cabeçalho, resultado, links de evidência e próxima ação. Registre o caminho absoluto no resumo. Crie apenas os artefatos da etapa alcançada; um bloqueio deve constar com o motivo e o que falta.
3. Entregue o caminho à próxima sessão ou ao usuário conforme o encaminhamento autorizado. Confirme onde a conversa pode ser retomada. Se um registro ou arquivo necessário faltar, complete-o antes de indicar `/new`. Informe quais PRs continuam no lote anterior e onde retomar cada pendência.
