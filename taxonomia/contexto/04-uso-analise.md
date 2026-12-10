# Uso na fase de análise do OpenUPExp

[← Início](../README.md)

A taxonomia é usada na fase de análise, entre a elicitação e a especificação, na atividade 3.2.2 do BPMN da Análise (Associar explicabilidade a aspectos de qualidade). Nessa atividade, a taxonomia é usada junto com a Base de Leis e Normas, e o resultado é o Mapa de Contribuições Meio-Fim, que segue para a atividade 3.2.3. A elicitação coleta as necessidades; a análise as relaciona, refina e prioriza. Ligar cada requisito de explicabilidade a um aspecto de qualidade contribui para:

- **rastreabilidade:** cada requisito de explicabilidade tem um aspecto de qualidade que justifica sua existência;
- **completude:** ficam visíveis os aspectos de qualidade desejados que ainda não têm nenhum requisito que os sustente;
- **orientação para a especificação:** o aspecto de qualidade orienta o conteúdo da explicação. Por exemplo, calibrar a confiança exige apresentar incertezas e limitações.

As contribuições principais e secundárias têm papéis complementares. A contribuição principal justifica cada requisito, ao ligá-lo ao aspecto para o qual foi formulado. As contribuições secundárias mostram que um mesmo requisito pode apoiar outros aspectos e que um aspecto pode ser apoiado por mais de um requisito. Com isso, o engenheiro de requisitos pode considerar, por exemplo, quais requisitos contribuem para mais aspectos ao priorizá-los, e quais requisitos se complementam.

A taxonomia apoia duas atividades de análise, em direções opostas:

- **A1, da explicabilidade para os aspectos de qualidade:** "por que este requisito existe?";
- **A2, do aspecto de qualidade para a explicabilidade:** "como alcançar este aspecto de qualidade?".

As duas direções são necessárias porque os stakeholders expressam suas necessidades de duas formas: pedindo explicações específicas, cujo objetivo precisa ser identificado (A1), ou expressando objetivos de qualidade, para os quais é preciso identificar as explicações adequadas (A2).

**Cenário de exemplo:** um sistema de IA recomenda aprovar ou recusar pedidos de crédito. Os usuários são analistas de crédito.

## A1 — Da explicabilidade para a qualidade

1. **Requisito elicitado:** "O sistema deve mostrar ao analista de crédito os principais fatores que levaram à recomendação de aceitação ou de recusa do crédito."
2. **O stakeholder está pedindo um meio:** a explicação. A pergunta é: para que ela serve?
3. **Correspondência no catálogo:** a informação apresentada (fatores considerados) corresponde ao requisito ER12 (Equidade).
4. **Contribuição principal:** Equidade (Help). Os fatores permitem examinar se características irrelevantes influenciaram a decisão.
5. **Contribuição secundária:** ER02 — Transparência (Some+). O ER12 compartilha os "fatores considerados" com o ER02.

### Análise de A1

| O que a associação revela | Como o requisito pode ser analisado |
|---------------------------|-------------------------------------|
| A contribuição principal é para Equidade | O requisito existe para permitir examinar vieses. A explicação precisa mostrar os fatores de modo que se possa ver se características individuais ou de grupo influenciaram a decisão. Além disso, quem examina vieses costuma ser um auditor, não só o analista de crédito. Talvez a explicação precise chegar a esse outro stakeholder. |
| O rótulo é Help | A explicação ajuda, mas sozinha não garante a Equidade. O engenheiro registra que Equidade depende também de outras medidas, como testes de viés no modelo. |
| A contribuição secundária para Transparência vem do elemento compartilhado com o ER02 | Mostrar os fatores fornece parte da transparência. Se a transparência for um objetivo do projeto, o engenheiro pode considerar também o ER02 (funcionamento, dados e limitações). |

## A2 — Da qualidade para a explicabilidade

1. **Necessidade elicitada:** "Os analistas de crédito precisam confiar nas recomendações, mas sem aceitá-las cegamente."
2. **O stakeholder está expressando um fim:** a qualidade desejada. A pergunta é: que explicação atende a esse objetivo?
3. **Correspondência no catálogo:** confiança calibrada corresponde ao aspecto Confiança dos stakeholders.
4. **Contribuição principal:** ER10 — Confiança dos stakeholders (Help), adaptado ao contexto: "O sistema deve apresentar, junto a cada recomendação, o grau de confiança da previsão e avisar quando ela for menos confiável, por exemplo, quando o perfil do cliente for pouco representado nos dados de treinamento."
5. **Contribuições secundárias (Some+):** por compartilhar evidências ou limitações com ER01, ER02, ER07 e ER11, o ER10 também contribui para Confiabilidade, Transparência, Consciência do usuário e Conformidade. Reciprocamente, esses quatro requisitos também apoiam Confiança dos stakeholders.

### Análise de A2

| O que a associação revela | Como o requisito pode ser analisado |
|---------------------------|-------------------------------------|
| O ER10 é o meio principal | O aspecto orienta o conteúdo: a explicação precisa mostrar o grau de confiança e avisar quando a recomendação for menos confiável. Isso vai direto para a especificação. Atender ao requisito depende de o modelo permitir estimar a incerteza, o que é verificado na análise de viabilidade. |
| As contribuições secundárias indicam outros requisitos que também apoiam a confiança | Se algum deles já foi elicitado no projeto, o engenheiro sabe que ele já contribui em parte para Confiança dos stakeholders e pode complementá-lo, em vez de criar um requisito novo. |
| O ER10 também contribui para Confiabilidade | Um mesmo requisito apoia dois aspectos ligados à confiança. Isso pode ser considerado na priorização. |

No OpenUPExp, essas atividades são apoiadas por uma ferramenta, que sugere as contribuições para o engenheiro de requisitos aceitar ou ajustar. Na ferramenta, a taxonomia é uma base de conhecimento estruturada: aspectos, requisitos com seus elementos de informação, e contribuições. Os pares e as contribuições secundárias podem ser calculados a partir dos elementos.

## Mapeamento do cenário de crédito

Contribuições principais e secundárias dos dois requisitos do cenário.

**A1 — ER12** ("mostrar os principais fatores que levaram à aceitação ou à recusa")
Para quais aspectos de qualidade este requisito de explicabilidade contribui?

| Requisito | Par com | Aspecto | Tipo | Contribuição | Elementos |
|-----------|---------|---------|------|--------------|-----------|
| ER12 | — | Equidade | Principal | Help (+) | fatores considerados |
| ER12 | ER02 | Transparência | Secundária | Some+ | fatores considerados |

**A2 — ER10** ("grau de confiança e aviso quando a recomendação for menos confiável")
Além de Confiança dos stakeholders, para quais outros aspectos de qualidade o requisito sugerido também contribui?

| Requisito | Par com | Aspecto | Tipo | Contribuição | Elementos |
|-----------|---------|---------|------|--------------|-----------|
| ER10 | — | Confiança dos stakeholders | Principal | Help (+) | evidências, incertezas, limitações |
| ER10 | ER01 | Confiabilidade | Secundária | Some+ | evidências, limitações |
| ER10 | ER02 | Transparência | Secundária | Some+ | limitações |
| ER10 | ER07 | Consciência do usuário | Secundária | Some+ | limitações |
| ER10 | ER11 | Conformidade | Secundária | Some+ | evidências |

## A1 e A2 juntos: a visão do projeto

Analisados juntos, os dois requisitos mostram quais aspectos de qualidade o projeto cobre e com que intensidade. Eles contribuem para Equidade, Transparência, Confiança dos stakeholders, Confiabilidade, Consciência do usuário e Conformidade. Dos 12 aspectos, dois recebem contribuição principal (Equidade e Confiança dos stakeholders), quatro recebem apenas contribuição secundária e seis não recebem contribuição. Isso, por si só, não é um problema, pois nem todo projeto precisa de todos os aspectos: uma lacuna é um aspecto de que o projeto precisa e que nenhum requisito sustenta. A análise revela dois pontos de atenção:

- **Lacuna:** nenhum dos dois contribui para Compreensibilidade. Nada garante que as explicações sejam compreensíveis para os analistas de crédito, o que pode indicar a necessidade de um requisito como o ER03.
- **Cobertura fraca:** Conformidade aparece apenas como contribuição secundária (Some+). Num sistema de crédito, que pode estar sujeito a obrigações sobre decisões automatizadas, pode ser necessário um requisito específico, como o ER11. Isso deve ser confirmado com os stakeholders.

## A importância das associações

Sem as associações, cada pedido de explicação pode ser tratado isoladamente: "mostrar os fatores", "mostrar o grau de confiança". Com elas, o engenheiro de requisitos pode:

1. justificar cada requisito pelo aspecto de qualidade que ele atende;
2. orientar a especificação, porque o aspecto define o que a explicação precisa mostrar e para quem;
3. reconhecer limites, porque um rótulo Help indica que a explicação não basta sozinha;
4. encontrar complementaridades: requisitos que se reforçam ou que podem ser combinados;
5. identificar lacunas e coberturas fracas: aspectos de qualidade que nenhum requisito sustenta, ou que são sustentados apenas por contribuições secundárias.

Os itens 1 a 3 vêm das contribuições principais e dos rótulos. Os itens 4 e 5 vêm das contribuições secundárias e da visão do conjunto.

---

[← Anterior: Critérios de inclusão e exclusão](03-criterios-inclusao-exclusao.md) · [Artefatos →](../artefatos/artefato-1-aspectos-qualidade.md)
