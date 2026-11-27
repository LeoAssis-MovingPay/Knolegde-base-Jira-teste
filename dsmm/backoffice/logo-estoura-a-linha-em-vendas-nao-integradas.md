---
title: "Logo estoura a linha em Vendas Não Integradas"
tags: ["dsmm","bug","backoffice","logo","ui","front-end","tabela","bandeira","css"]
created: 2026-11-27
updated: 2026-11-27
tickets: ["DSMM-506"]
sistema: "BackOffice"
tipo: bug
pr: "https://github.com/movingpay/PRD_APP_BACKOFFICE/pull/402"
---

# 🐛 Logo estoura a linha em Vendas Não Integradas

> [!summary] Resumo
> Na tela de Vendas Não Integradas do Console, logos de algumas bandeiras (como VR, Goodcard e Pluxee) apareciam em tamanho excessivo, estourando a linha da tabela e cobrindo outras colunas. Isso ocorria porque o componente que desenhava o logo não aplicava restrição de tamanho, exibindo a imagem com as dimensões originais do arquivo. A solução foi ajustar o componente para limitar o tamanho do logo a 60x26 pixels, mantendo a proporção, em todas as listas que o utilizam.

## Contexto
A tela "Não Integradas", parte do [[Console]] do MovingPay (um módulo do BackOffice), permite aos usuários consultar vendas que não foram integradas corretamente ao sistema principal. Nesta tela, detalhes das transações, incluindo informações do adquirente e a bandeira do cartão, são exibidos em formato de lista ou tabela.

## Sintoma
O problema manifestava-se da seguinte forma:
1.  O usuário acessava o Console da RP3BANK (cliente 180).
2.  Navegava para a seção Relatórios > Vendas e Transações > Não Integradas.
3.  Ao visualizar a lista de vendas, especialmente aquelas com bandeiras de cartão de logos mais recentes e de alta resolução (ex: VR, Goodcard, Pluxee), ou observar vendas com bandeira VISA provenientes da captura Software Express, o logo da bandeira era exibido em tamanho original, que era muito maior que a altura da linha da tabela.
4.  O logo "estourava" a linha, cobrindo as colunas adjacentes (como NSU, terminal, valor e outras informações da transação), prejudicando a leitura e visualização dos dados.

## Causa raiz
A causa raiz identificada foi a ausência de uma restrição de tamanho no componente responsável por renderizar as imagens das bandeiras de cartão no [[Console]]. Enquanto bandeiras mais antigas, como a Visa, tinham logos com dimensões menores (60x26 pixels) que se ajustavam naturalmente à linha da tabela, bandeiras mais recentes como VR (1200x1200 pixels), Goodcard (300x171 pixels) e Pluxee (152x152 pixels) possuíam arquivos de imagem com resoluções significativamente maiores. O componente as exibia em seu tamanho intrínseco, sem aplicar qualquer estilização CSS ou limite programático para conter suas dimensões dentro da altura da linha da tabela. As telas do Console que já possuíam estilização própria para os logos não eram afetadas por esse comportamento.

## Solução
A correção foi implementada no repositório `PRD_APP_BACKOFFICE`.

- **PR**: https://github.com/movingpay/PRD_APP_BACKOFFICE/pull/402
- **O que mudou**: O componente de bandeira foi atualizado para limitar o desenho do logo a um tamanho máximo de 60x26 pixels, preservando a proporção da imagem. Esta alteração foi aplicada de forma global a todas as listas que utilizam o componente de bandeira, garantindo que os logos se ajustem à altura da linha da tabela. As telas do Console que já tinham um tamanho específico para os logos (visão geral, pagamentos, agenda, lançamentos, conciliação e recebíveis, e o detalhe da transação) não foram alteradas e mantiveram suas dimensões pré-existentes.
- **O que não mudou**: As imagens originais das bandeiras e a lógica de consulta das vendas não integradas e o cadastro de bandeiras não foram modificados.

### Comportamento Antes e Depois da Correção

| Bandeira | Dimensão Original | Comportamento Antes       | Comportamento Depois      |
|----------|-------------------|---------------------------|---------------------------|
| VR       | 1200x1200         | Estoura a linha e cobre dados | Contido (max 60x26 pixels)|
| Goodcard | 300x171           | Estoura a linha e cobre dados | Contido (max 60x26 pixels)|
| Pluxee   | 152x152           | Estoura a linha e cobre dados | Contido (max 60x26 pixels)|
| Visa     | 60x26             | Contido (já cabia na linha) | Contido (inalterado)      |

## Como validar
Para confirmar a correção, siga os passos:
1.  Acessar o Console do cliente 180 (RP3BANK).
2.  Navegar para a tela "Relatórios → Vendas e Transações → Não Integradas".
3.  Verificar que as linhas com logos de bandeiras que antes estouravam (ex: VR, Goodcard, Pluxee) agora exibem o logo contido na altura da linha.
4.  Confirmar que as colunas como NSU, terminal, valor e as demais informações da transação estão visíveis e não estão cobertas pelos logos.
5.  Verificar que o logo da bandeira Visa na mesma lista continua no tamanho original compacto (60x26 pixels), sem alterações.
6.  Opcionalmente, acessar outras listas do Console que exibem logos de bandeira (ex: Visão geral de transações) e verificar que logos de Goodcard e Pluxee (ou outras bandeiras com logos grandes) também cabem na linha, e que o logo na Visão geral de transações continua compacto, conforme esperado.

## Se acontecer de novo
> [!tip] Como reconhecer e diagnosticar
> - **Sinais**: Logos de bandeiras "estourando" o layout em listas e tabelas do Console, cobrindo textos ou outras colunas. Isso pode ser mais perceptível após a inclusão de novas bandeiras, atualização de imagens existentes ou modificações no componente de exibição de imagens.
> - **O que verificar primeiro**: Utilizar as ferramentas de desenvolvedor do navegador (F12) para inspecionar o elemento HTML do logo da bandeira. Verificar os valores de `width` e `height` aplicados, e analisar se há alguma estilização CSS (inline ou via classes) que esteja falhando em limitar as dimensões da imagem, permitindo que ela seja exibida em seu tamanho original. Também, verificar se o componente de bandeira dentro do `PRD_APP_BACKOFFICE` foi modificado ou se há alguma lógica em um contexto diferente que sobrepôs a contenção de tamanho.
> - **Prevenção**: É crucial garantir que novos componentes ou seções do sistema que exibem imagens em tabelas e listas apliquem estilos de contenção de tamanho robustos por padrão (ex: `max-width: 100%`, `max-height: 26px`, `object-fit: contain`). Além disso, padronizar o tamanho das imagens de bandeiras no cadastro pode ajudar a evitar variações extremas que causem problemas de layout.

## Referências
- PR: https://github.com/movingpay/PRD_APP_BACKOFFICE/pull/402
- [[BackOffice Subacquirer__README]]

## Ocorrências

### DSMM-506 · 2026-11-27 · Gabriel Bueno da Silva
Primeira ocorrência: deu origem a esta nota. [Ticket](https://movingpay.atlassian.net/browse/DSMM-506) · [PR](https://github.com/movingpay/PRD_APP_BACKOFFICE/pull/402)
