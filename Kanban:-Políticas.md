## Itens de Backlog

Abaixo os critérios para que os itens de backlog possam ser movidos entre os diferentes estágios.

### Selecionado
- Item priorizado pela PO como necessário dentro dos nosso objetivos prioritários

### Especificação: em andamento
- Dupla designada para identificar critérios de aceitação junto as POs

### Especificação: pronto
- Critérios foram elaborados de forma colaborativa com equipe (pelo menos duas pessoas) + POs
- Todos os critérios de aceitação forem aceitos pelas POs
- Item é pequeno o suficiente para ser entregue em uma semana

### Desenvolvimento: em andamento
- Item selecionado por uma dupla para ser desenvolvido

### Desenvolvimento: pronto
- Item desenvolvido em par
- Entrega cobrindo todos os critérios de aceitação identificados

Para itens que envolvem código
- Todo o código commitado em branch específico
- Código atualizado contra a última versão do master
- Testes locais realizados pelos desenvolvedores
- Código seguindo as convenções acordadas pela equipe
- Build CI do branch rodando com sucesso 

### Code review: em andamento

Somente para itens que modificam código
- Todo o código que vai para produção passa por code review
- Quando modificação é significativa, item selecionado ou designado para code review para algum mentor técnico através de um pull request
- Quando modificação é pequena, code review pode ser feita por alguma outra pessoa de equipe (ou dupla)

### Code review: pronto
- Ajustes relevantes que foram identificados na code review adicionados no branch pela dupla que fez o desenvolvimento

### QA: em andamento
- Item testado por dupla ou por pessoa diferente da que fez o desenvolvimento

### QA: pronto
- Interface consistente com os padrões estabelecidos para a aplicação
- Interface responsiva
- Critérios de aceitação validados em ambiente e por pessoas diferentes daquelas que fizeram o desenvolvimento
- Teste exploratório realizado para validação comportamento geral de funcionalidades relacionadas
- Branch mergeado e modificações disponíveis em homologação

### Aceitação: em andamento
- Item selecionado para apresentação no próximo showcase

### Aceitação pronto
- Item aceito no showcase ou modificações sugeridas no showcase implementadas e disponíveis em produção
