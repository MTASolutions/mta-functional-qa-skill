# MTA Functional QA

Skill pessoal para Codex que testa uma funcionalidade pelo ponto de entrada usado pelo usuário ou sistema consumidor. Pode ser usada em diferentes projetos. A cada rodada, consulta os critérios de aceite, a stack e as instruções do repositório em que foi acionada.

## Instalação

Para uma nova instalação, execute no terminal.

```bash
git clone https://github.com/MTASolutions/mta-functional-qa-skill.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/functional-qa"
```

## Uso

Abra o Codex no projeto e invoque a skill na sessão que deve executar os testes.

```text
$functional-qa Valide o PR 42 pelos critérios de aceite da tarefa.
Teste se o usuário consegue salvar a alteração e vê-la ao reabrir a tela.
```

O relatório identifica a versão e o ambiente, registra o esperado e o observado por cenário e apresenta as evidências. Uma divergência confirmada recebe o veredito **Reprovado**. Se um impedimento inviabilizar um cenário essencial, ele aparece como **Bloqueado**. **Aprovado** se aplica aos critérios essenciais exercitados com sucesso.

[Instruções da skill](SKILL.md) · [Licença MIT](LICENSE)
