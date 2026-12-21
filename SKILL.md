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

Em workspace com orquestração configurada, use a pasta da entrega definida pelo AGENTS.md. Leia `retest.md` se corresponder à entrega e à versão disponível. Nesse caso, execute os casos listados e um smoke test dos consumidores diretamente afetados. Se o ambiente ainda estiver em outra versão, registre o reteste como bloqueado. Sem pedido de reteste vigente, derive os cenários do escopo original. Preserve o uso avulso da skill em outros projetos.

Grave o relatório no formato acima em `qa.md`, inclusive quando bloqueado. Identifique task, PRs, rodada inicial ou ID do reteste, versão por componente, ambiente e data. No reteste, dê um resultado individual para cada ID pedido, indicando o esperado, o observado e a evidência. Preserve o resumo do escopo inicial e as pendências anteriores ainda não exercitadas. No chat, informe veredito, contagem de bugs, cenários essenciais bloqueados e caminho do arquivo.
