# Artefato 2 — Catálogo de requisitos de explicabilidade (os meios)

[← Início](../README.md)

**O que o artefato 2 responde?** Quais requisitos de explicabilidade podem ser especificados? São 12 requisitos: 8 de conteúdo (o que a explicação mostra) e 4 de forma (como ela é apresentada).

| ID | Aspecto principal | Requisito | Tipo | Elementos de informação ou características |
|----|-------------------|-----------|------|--------------------------------------------|
| ER01 | Confiabilidade | O sistema deve apresentar informações sobre os fundamentos dos resultados produzidos pela IA, incluindo as evidências consideradas e as limitações relevantes para sua avaliação. | Conteúdo | fundamentos dos resultados, evidências, limitações |
| ER02 | Transparência | O sistema deve disponibilizar informações sobre seu funcionamento, os dados e fatores considerados na produção dos resultados e suas limitações, de acordo com as necessidades dos stakeholders pertinentes. | Conteúdo | funcionamento, dados, fatores considerados, limitações |
| ER03 | Compreensibilidade | O sistema deve apresentar explicações compreensíveis e adequadas ao perfil, aos conhecimentos e ao contexto de utilização dos stakeholders. | Forma | compreensível; adequada ao perfil, aos conhecimentos e ao contexto |
| ER04 | Usabilidade | O sistema deve apresentar explicações de maneira acessível e integrada às tarefas dos usuários, de modo a apoiar a realização dessas tarefas com o sistema de IA. | Forma | acessível; integrada às tarefas |
| ER05 | Experiência do usuário | O sistema deve apresentar explicações contextualizadas, compreensíveis e adequadas às necessidades dos stakeholders durante sua interação com o sistema. | Forma | contextualizada; compreensível; adequada às necessidades; durante a interação |
| ER06 | Satisfação do usuário | O sistema deve fornecer explicações que atendam às necessidades de informação dos usuários, considerando suas expectativas e o contexto de utilização. | Forma | atende às necessidades de informação e às expectativas dos usuários |
| ER07 | Consciência do usuário | O sistema deve apresentar informações que permitam aos usuários identificar aspectos relevantes do contexto de utilização, do comportamento e das limitações do sistema de IA. | Conteúdo | contexto de uso, comportamento, limitações |
| ER08 | Aceitação da IA | O sistema deve apresentar explicações e informações que permitam aos usuários avaliar a utilidade, o funcionamento e a adequação dos resultados às suas necessidades e atividades. | Conteúdo | utilidade, funcionamento, adequação dos resultados |
| ER09 | Ética | O sistema deve disponibilizar informações sobre os fundamentos e as consequências relevantes de suas decisões, permitindo examinar sua compatibilidade com valores e princípios éticos aplicáveis. | Conteúdo | fundamentos, consequências das decisões |
| ER10 | Confiança dos stakeholders | O sistema deve apresentar informações sobre as evidências, as incertezas e as limitações relevantes de seus resultados e recomendações, permitindo que os stakeholders avaliem quando é apropriado confiar neles. | Conteúdo | evidências, incertezas, limitações |
| ER11 | Conformidade | O sistema deve disponibilizar informações e evidências que permitam verificar a conformidade de seu desenvolvimento, sua operação e seus resultados com as obrigações aplicáveis. | Conteúdo | evidências sobre desenvolvimento, operação e resultados |
| ER12 | Equidade | O sistema deve disponibilizar informações sobre os fatores considerados na produção dos resultados, permitindo examinar possíveis vieses e identificar influências de características individuais ou de grupos que sejam irrelevantes para o contexto da tomada de decisão. | Conteúdo | fatores considerados na produção dos resultados |

## Contexto

Cada requisito do catálogo foi formulado para um aspecto de qualidade, que é a sua contribuição principal (por exemplo, ER01 → Confiabilidade). Os requisitos seguem uma redação comum: indicam o que a explicação deve apresentar e, quando necessário, para quem, em que condição e com que finalidade. Os requisitos de conteúdo descrevem o que a explicação mostra; os de forma, como ela é apresentada.

A última coluna do catálogo registra os elementos de cada requisito: as informações (nos requisitos de conteúdo) ou as características da explicação (nos requisitos de forma). Esses elementos são a base para comparar os requisitos entre si e identificar as contribuições secundárias no [Artefato 3](artefato-3-matriz-contribuicoes.md): quando dois requisitos disponibilizam o mesmo elemento, cada um também contribui para o aspecto principal do outro. Para que essa comparação seja consistente e possa ser repetida por outra pessoa, a extração dos elementos segue quatro regras.

## Regras de extração

**Regra 1: o que é um elemento.**

- Nos **requisitos de conteúdo**, um elemento é a informação que a explicação disponibiliza, ou seja, o que vem depois de "apresentar/disponibilizar informações sobre…".
  *Ex.: ER02 → funcionamento, dados, fatores considerados, limitações.*
- Nos **requisitos de forma**, um elemento é uma característica da explicação.
  *Ex.: ER03 → compreensível; adequada ao perfil, aos conhecimentos e ao contexto.*

**Regra 2: o que não é elemento.**

- **A finalidade** ("permitindo examinar possíveis vieses", "permitindo avaliar quando é apropriado confiar"), porque ela expressa o aspecto de qualidade, não a informação.
- **Condições e destinatários** ("de acordo com as necessidades dos stakeholders pertinentes").

**Regra 3: equivalência entre elementos.** Dois elementos são equivalentes quando designam o mesmo objeto: a mesma informação sobre o sistema, nos requisitos de conteúdo, ou a mesma característica da explicação, nos requisitos de forma.

- **(a) Termos específicos** (por exemplo, "fundamentos", "evidências", "limitações", "fatores considerados") são equivalentes quando têm o mesmo núcleo, mesmo com complementos diferentes, desde que os complementos apenas detalhem o mesmo objeto (por exemplo, "fundamentos dos resultados" e "fundamentos de suas decisões").
- **(b) Termos genéricos** (por exemplo, "necessidades", "informações", "contexto") só são equivalentes quando também o complemento coincide, porque é o complemento que define o objeto. Por isso, "adequada às necessidades dos stakeholders" (ER05) e "atende às necessidades de informação dos usuários" (ER06) não formam par.

**Regra 4: comparação só dentro do mesmo tipo.** Conteúdo se compara com conteúdo, e forma com forma, porque um elemento de conteúdo (uma informação) e um de forma (uma característica) não são a mesma coisa.

---

[← Anterior: Artefato 1](artefato-1-aspectos-qualidade.md) · [Próximo: Artefato 3 — Matriz de contribuições →](artefato-3-matriz-contribuicoes.md)
