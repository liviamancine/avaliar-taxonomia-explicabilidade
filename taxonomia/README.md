# Taxonomia de Relações entre Requisitos de Explicabilidade e Aspectos de Qualidade em Sistemas de Inteligência Artificial

**Ma. Lívia Mancine**: doutoranda do Instituto de Informática da Universidade Federal de Goiás (INF/UFG)
**Dr. Renato F. Bulcão-Neto**: orientador (INF/UFG)
**Dra. Renata Dutra Braga**: coorientadora (INF/UFG)

---

## Apresentação

Este material apresenta uma etapa da minha pesquisa de doutorado, que propõe o OpenUPExp: uma extensão do processo OpenUP para tratar requisitos de explicabilidade em sistemas de Inteligência Artificial (IA). A taxonomia aqui apresentada é um dos componentes desse framework.

O OpenUPExp segue o princípio de *Explainability by Design*: a explicabilidade é considerada desde a primeira etapa do processo, e não acrescentada ao final do desenvolvimento. O framework tem quatro etapas:

1. **Visão:** por que a explicabilidade é necessária e até onde ela vai.
2. **Elicitação:** o que precisa ser explicado, para quem e em que contexto.
3. **Análise:** como os requisitos se relacionam, são refinados e priorizados. A taxonomia é usada aqui, na atividade 3.2.2 do BPMN da Análise.
4. **Especificação:** como as explicações serão fornecidas.

O framework é operacionalizado por uma ferramenta baseada em agentes de IA.

Esta pesquisa segue a abordagem Design Science Research, que constrói e avalia artefatos para resolver um problema prático. A taxonomia é um desses artefatos.

**Objeto da avaliação:** a taxonomia, componente da fase de Análise do OpenUPExp (atividade 3.2.2). O OpenUPExp como um todo não está em avaliação.

## Problema, proposta e contribuição

A explicabilidade é um requisito não funcional que atua como meio para alcançar outros aspectos de qualidade, que são os fins. A literatura já relaciona a explicabilidade a diversos aspectos de qualidade, por exemplo no catálogo de Chazette et al. (2022). Para usar essas relações na análise de requisitos de um projeto, porém, é preciso saber qual requisito de explicabilidade contribui para qual aspecto, com que intensidade e por quê. Quando essa relação não é explicitada, podem surgir requisitos sem objetivo claro, ou objetivos de qualidade sem requisito que os sustente.

Para tratar esse problema, propomos uma taxonomia que relaciona requisitos de explicabilidade a aspectos de qualidade em sistemas de IA. O objetivo da taxonomia é apoiar o engenheiro de requisitos na fase de análise do OpenUPExp, ajudando-o a identificar quais requisitos de explicabilidade podem ser especificados, a quais aspectos de qualidade cada um está associado, com que intensidade contribui e quais requisitos compartilham informações e, por isso, contribuem para mais de um aspecto.

A contribuição da taxonomia é complementar os trabalhos existentes, organizando essas relações em um nível que permite usá-las na análise de requisitos: em vez de relacionar a explicabilidade de forma geral aos aspectos de qualidade, ela relaciona requisitos de explicabilidade específicos a cada aspecto, registrando a intensidade e a justificativa de cada contribuição. Com isso, cada requisito passa a ter um aspecto de qualidade que justifica sua existência, e o engenheiro de requisitos pode responder a duas perguntas: "para que serve este requisito de explicabilidade?" e "como alcançar este aspecto de qualidade?".

## A taxonomia em resumo

A taxonomia é composta por três artefatos: dois catálogos e uma matriz que os relaciona. Os requisitos de explicabilidade são os meios; os aspectos de qualidade que eles ajudam a alcançar são os fins.

| Artefato | O que contém | Pergunta que responde |
|----------|--------------|-----------------------|
| [1. Catálogo de aspectos de qualidade](artefatos/artefato-1-aspectos-qualidade.md) | 12 aspectos de qualidade, com definição, fonte e interpretação no contexto de IA | Quais aspectos de qualidade a explicabilidade ajuda a alcançar? |
| [2. Catálogo de requisitos de explicabilidade](artefatos/artefato-2-requisitos-explicabilidade.md) | 12 requisitos de explicabilidade: 8 definem o que a explicação mostra (conteúdo) e 4 definem como ela é apresentada (forma) | Quais requisitos de explicabilidade podem ser especificados? |
| [3. Matriz de contribuições](artefatos/artefato-3-matriz-contribuicoes.md) | 36 contribuições: para cada requisito, os aspectos de qualidade para os quais ele contribui, com que intensidade (Make, Help ou Some+) e por quê | Para quais aspectos de qualidade cada requisito de explicabilidade contribui? |

**Aspectos de qualidade presentes na taxonomia:** Confiabilidade, Transparência, Compreensibilidade, Usabilidade, Experiência do usuário, Satisfação do usuário, Consciência do usuário, Aceitação da IA, Ética, Confiança dos stakeholders, Conformidade e Equidade.

A intensidade de cada contribuição é expressa pelos rótulos Make (++), Help (+) e Some+, adotados do NFR Framework (Chung et al., 2000) e detalhados no [Artefato 3](artefatos/artefato-3-matriz-contribuicoes.md).

## Como navegar

**Contexto**
1. [Processo de construção](contexto/01-processo-construcao.md): as cinco etapas e o escopo da taxonomia.
2. [Fundamentação](contexto/02-fundamentacao.md): as cinco bases que sustentam a taxonomia.
3. [Critérios de inclusão e exclusão](contexto/03-criterios-inclusao-exclusao.md): como os 12 aspectos foram selecionados.
4. [Uso na fase de análise](contexto/04-uso-analise.md): como a taxonomia é usada no OpenUPExp, com um cenário de exemplo.

**Artefatos**
1. [Artefato 1 — Catálogo de aspectos de qualidade (os fins)](artefatos/artefato-1-aspectos-qualidade.md)
2. [Artefato 2 — Catálogo de requisitos de explicabilidade (os meios)](artefatos/artefato-2-requisitos-explicabilidade.md)
3. [Artefato 3 — Matriz de contribuições (meio → fim)](artefatos/artefato-3-matriz-contribuicoes.md)

[Referências](referencias.md)
