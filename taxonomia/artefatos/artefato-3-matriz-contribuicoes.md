# Artefato 3 — Matriz de contribuições (meio → fim)

[← Início](../README.md)

**O que o artefato 3 responde?** Como cada requisito contribui para cada aspecto?

Cada requisito de explicabilidade tem uma contribuição principal, para o aspecto de qualidade para o qual foi formulado. Das 12 contribuições principais, 1 é Make, 9 são Help e 2 são Some+.

## Critério dos rótulos (contribuição)

- **Make (++):** contribuição suficiente. Disponibilizar a informação é o próprio aspecto de qualidade (por exemplo, Transparência).
- **Help (+):** contribuição parcial. A explicação contribui, mas o aspecto depende também da pessoa (compreensão, consciência, confiança) ou de outros elementos do sistema (dados, modelo, processos).
- **Some+:** contribuição positiva de grau incerto. Nas contribuições principais, porque a explicabilidade também pode prejudicar o aspecto, por exemplo pelo excesso de informação (Chazette et al., 2022); nas secundárias, porque o requisito não foi formulado para aquele aspecto e seu grau não foi avaliado.

## Relações muitos-para-muitos

Um requisito de explicabilidade pode contribuir para mais de um aspecto de qualidade, e um aspecto pode receber contribuições de mais de um requisito. Por isso, a taxonomia distingue dois tipos de contribuição:

- **Principal:** a contribuição do requisito de explicabilidade para o aspecto de qualidade para o qual ele foi formulado (por exemplo, ER01 → Confiabilidade).
- **Secundária:** a contribuição do mesmo requisito de explicabilidade para outros aspectos de qualidade, que ele também ajuda a alcançar porque disponibiliza informações que esses aspectos também utilizam. Por exemplo, o ER01, formulado para Confiabilidade, também contribui para Confiança dos stakeholders, que é o aspecto principal do ER10, porque os dois requisitos disponibilizam elementos como evidências e limitações.

## Como as contribuições secundárias foram identificadas

1. **Elementos de cada requisito.** Para cada requisito, foram registrados os elementos de informação que ele disponibiliza (por exemplo, evidências, limitações, fatores considerados) ou, nos requisitos de forma, as características da explicação (por exemplo, compreensível). Esses elementos estão na última coluna do [Artefato 2](artefato-2-requisitos-explicabilidade.md) e foram extraídos segundo as [regras de extração](artefato-2-requisitos-explicabilidade.md#regras-de-extração).
2. **Comparação entre requisitos.** Os requisitos foram comparados dois a dois. Quando dois requisitos disponibilizam o mesmo elemento explícito no texto de ambos, eles formam um par.
3. **Geração das contribuições.** Em cada par, cada requisito passa a contribuir também para o aspecto principal do outro.
4. **Rótulo.** Toda contribuição secundária recebe Some+: ela é positiva, porque a informação compartilhada é útil ao outro aspecto, mas seu grau não foi avaliado, porque o requisito não foi formulado para aquele aspecto e cobre só parte do que ele exige.

### Exemplo

|  | ER01 | ER10 |
|--|------|------|
| Requisito de explicabilidade | O sistema deve apresentar informações sobre os fundamentos dos resultados, incluindo as **evidências** consideradas e as **limitações** relevantes. | O sistema deve apresentar informações sobre as **evidências**, as incertezas e as **limitações** de seus resultados. |
| Aspecto principal | Confiabilidade | Confiança dos stakeholders |

As explicações exigidas por ER01 e ER10 apresentam as mesmas informações: evidências e limitações. Por isso:

- o requisito de explicabilidade ER01 também contribui para **Confiança dos stakeholders** (Some+), pois as evidências e limitações que ele apresenta também ajudam os stakeholders a calibrar sua confiança;
- o requisito de explicabilidade ER10 também contribui para **Confiabilidade** (Some+), pois as evidências e limitações que ele apresenta também permitem verificar se os resultados são fundamentados.

### Resultado

Foram identificados 12 pares, que geram 24 contribuições secundárias. Somadas às 12 contribuições principais, a matriz tem 36 contribuições. ER01 e ER02 são os requisitos que alcançam mais aspectos: 6 cada.

**Fundamentação das associações:**

- **Literatura:** Chazette et al. (2022) mostram que a explicabilidade influencia vários aspectos de qualidade ao mesmo tempo.
- **Analítica:** quando dois requisitos disponibilizam a mesma informação, ou a mesma característica de explicação explícita no texto, cada um também contribui para o aspecto principal do outro.
- **Rótulo:** todas as contribuições secundárias recebem o rótulo Some+, que no NFR Framework indica uma contribuição positiva de grau incerto (Chung et al., 2000). Adotamos esse rótulo porque o aspecto não é o objetivo principal do requisito, e o grau da contribuição não foi avaliado.

| Par | Informação compartilhada |
|-----|--------------------------|
| ER01 e ER10 | evidências, limitações |
| ER01 e ER02 | limitações |
| ER01 e ER07 | limitações |
| ER01 e ER09 | fundamentos |
| ER01 e ER11 | evidências |
| ER02 e ER07 | limitações |
| ER02 e ER08 | funcionamento |
| ER02 e ER10 | limitações |
| ER02 e ER12 | fatores considerados |
| ER03 e ER05 | compreensível; adequada ao contexto / contextualizada |
| ER07 e ER10 | limitações |
| ER10 e ER11 | evidências |

**Resultado por aspecto:**

| Aspecto | Contribuição principal | Contribuições secundárias (Some+) |
|---------|------------------------|-----------------------------------|
| Confiabilidade | ER01 (Help) | ER02, ER07, ER09, ER10, ER11 |
| Transparência | ER02 (Make) | ER01, ER07, ER08, ER10, ER12 |
| Confiança dos stakeholders | ER10 (Help) | ER01, ER02, ER07, ER11 |
| Consciência do usuário | ER07 (Help) | ER01, ER02, ER10 |
| Conformidade | ER11 (Help) | ER01, ER10 |
| Ética | ER09 (Help) | ER01 |
| Equidade | ER12 (Help) | ER02 |
| Aceitação da IA | ER08 (Help) | ER02 |
| Compreensibilidade | ER03 (Help) | ER05 |
| Experiência do usuário | ER05 (Some+) | ER03 |
| Usabilidade | ER04 (Help) | — |
| Satisfação do usuário | ER06 (Some+) | — |

## Estrutura do campo Justificativa

A justificativa depende do tipo de contribuição:

- **Contribuição principal:** [o que a explicação disponibiliza] + permite/favorece + [quem] + [efeito no aspecto].
- **Contribuição secundária:** Compartilha + [elemento] + com + [requisito cujo aspecto principal é o da linha]. A justificativa indica apenas o elemento compartilhado, porque o requisito não foi formulado para esse aspecto e o efeito não foi avaliado (Some+).

## Matriz completa (12 contribuições principais e 24 secundárias)

| Requisito | Aspecto | Tipo | Contribuição | Justificativa |
|-----------|---------|------|--------------|---------------|
| ER01 | Confiabilidade | Principal | Help (+) | Informações sobre os fundamentos, as evidências e as limitações dos resultados permitem que os stakeholders verifiquem se os resultados são fundamentados e compatíveis com os requisitos e as expectativas estabelecidos. |
| ER01 | Confiança dos stakeholders | Secundária | Some+ | Compartilha evidências e limitações com ER10. |
| ER01 | Transparência | Secundária | Some+ | Compartilha limitações com ER02. |
| ER01 | Consciência do usuário | Secundária | Some+ | Compartilha limitações com ER07. |
| ER01 | Ética | Secundária | Some+ | Compartilha fundamentos com ER09. |
| ER01 | Conformidade | Secundária | Some+ | Compartilha evidências com ER11. |
| ER02 | Transparência | Principal | Make (++) | Informações sobre o funcionamento, os dados, os fatores considerados e as limitações permitem que os stakeholders pertinentes tenham acesso aos aspectos relevantes dos processos de decisão. |
| ER02 | Confiabilidade | Secundária | Some+ | Compartilha limitações com ER01. |
| ER02 | Consciência do usuário | Secundária | Some+ | Compartilha limitações com ER07. |
| ER02 | Aceitação da IA | Secundária | Some+ | Compartilha funcionamento com ER08. |
| ER02 | Confiança dos stakeholders | Secundária | Some+ | Compartilha limitações com ER10. |
| ER02 | Equidade | Secundária | Some+ | Compartilha fatores considerados com ER12. |
| ER03 | Compreensibilidade | Principal | Help (+) | Explicações adequadas ao perfil, aos conhecimentos e ao contexto dos stakeholders favorecem a compreensão dos resultados e de suas justificativas. |
| ER03 | Experiência do usuário | Secundária | Some+ | Compartilha as características compreensíveis e adequadas ao contexto com ER05. |
| ER04 | Usabilidade | Principal | Help (+) | Explicações acessíveis e integradas às tarefas permitem que os usuários alcancem seus objetivos com o sistema de IA com eficácia e eficiência. |
| ER05 | Experiência do usuário | Principal | Some+ | Explicações contextualizadas e adequadas às necessidades dos usuários podem influenciar positivamente suas percepções e reações ao interagir com o sistema. |
| ER05 | Compreensibilidade | Secundária | Some+ | Compartilha as características compreensíveis e contextualizadas com ER03. |
| ER06 | Satisfação do usuário | Principal | Some+ | Explicações que atendem às necessidades de informação dos usuários podem favorecer respostas cognitivas e emocionais positivas resultantes do uso do sistema. |
| ER07 | Consciência do usuário | Principal | Help (+) | Informações sobre o contexto de uso, o comportamento e as limitações do sistema ampliam a consciência dos usuários sobre a situação de uso e as capacidades da IA. |
| ER07 | Confiabilidade | Secundária | Some+ | Compartilha limitações com ER01. |
| ER07 | Transparência | Secundária | Some+ | Compartilha limitações com ER02. |
| ER07 | Confiança dos stakeholders | Secundária | Some+ | Compartilha limitações com ER10. |
| ER08 | Aceitação da IA | Principal | Help (+) | Informações sobre a utilidade, o funcionamento e a adequação dos resultados permitem que os usuários avaliem o sistema em relação às suas atividades, favorecendo uma aceitação informada. |
| ER08 | Transparência | Secundária | Some+ | Compartilha funcionamento com ER02. |
| ER09 | Ética | Principal | Help (+) | Informações sobre os fundamentos e as consequências das decisões permitem que os stakeholders examinem sua compatibilidade com valores e princípios éticos aplicáveis. |
| ER09 | Confiabilidade | Secundária | Some+ | Compartilha fundamentos com ER01. |
| ER10 | Confiança dos stakeholders | Principal | Help (+) | Informações sobre evidências, incertezas e limitações permitem que os stakeholders calibrem sua confiança, identificando quando é apropriado confiar nos resultados. |
| ER10 | Confiabilidade | Secundária | Some+ | Compartilha evidências e limitações com ER01. |
| ER10 | Transparência | Secundária | Some+ | Compartilha limitações com ER02. |
| ER10 | Consciência do usuário | Secundária | Some+ | Compartilha limitações com ER07. |
| ER10 | Conformidade | Secundária | Some+ | Compartilha evidências com ER11. |
| ER11 | Conformidade | Principal | Help (+) | Informações e evidências sobre o desenvolvimento, a operação e os resultados permitem que os stakeholders verifiquem a conformidade com as obrigações legais, regulatórias e organizacionais aplicáveis. |
| ER11 | Confiabilidade | Secundária | Some+ | Compartilha evidências com ER01. |
| ER11 | Confiança dos stakeholders | Secundária | Some+ | Compartilha evidências com ER10. |
| ER12 | Equidade | Principal | Help (+) | Informações sobre os fatores considerados permitem que os stakeholders examinem se características individuais ou de grupo, irrelevantes para a decisão, influenciaram os resultados. |
| ER12 | Transparência | Secundária | Some+ | Compartilha fatores considerados com ER02. |

O fim é sempre um aspecto de qualidade do sistema de IA, nunca a própria explicação. As características desejáveis da explicação, como ser compreensível ou contextualizada, ficam no texto do requisito de explicabilidade.

---

[← Anterior: Artefato 2](artefato-2-requisitos-explicabilidade.md) · [Uso na fase de análise →](../contexto/04-uso-analise.md)
