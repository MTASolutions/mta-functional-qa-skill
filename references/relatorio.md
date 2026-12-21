# Relatório de QA para reteste e correção

**Veredito geral** — Aprovado, Reprovado ou Bloqueado.  
**PR e autor** — Repositório, número e título do PR, branch de origem, autor e rodada.

**Versão e ambiente** — Branch/SHA ou versão implantada por componente, ambiente e perfil de acesso relevante.  
**Cenários exercitados** — Fluxo, esperado, observado e evidência breve.  
**Falhas confirmadas** — Quantidade.  
**Cenários bloqueados** — Cenário, impedimento e o que falta para testá-lo.

## Falhas para correção

Omita esta seção quando não houver defeito confirmado. Repita o bloco por falha e mantenha o mesmo ID nas rodadas seguintes.

### [BUG-01] Título observável

- **Categoria e severidade** — Build/contrato, runtime, estado/concorrência, integração/rede ou interface/layout. Informe severidade e justifique pelo impacto.
- **Onde e em quais condições** — Rota, endpoint ou comando, perfil, dados iniciais e, em UI, navegador e viewport.
- **Como reproduzir** — Passos numerados com a ação ou o payload mínimo. Para falha intermitente, registre a frequência observada.
- **Esperado e fonte** — Resultado verificável e critério de aceite, contrato ou regra que o estabelece.
- **Observado** — Comportamento real e efeito sobre o fluxo ou estado persistido.
- **Evidência** — Trecho sanitizado de saída, resposta, log ou captura que mostre a divergência. Indique a localização de anexos quando houver.
