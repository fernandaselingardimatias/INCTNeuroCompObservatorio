# Observatório do INCT NeuroComp

Mapa interativo dos pesquisadores principais do INCT NeuroComp (INCT de Computação Neural), por estado e
instituição. Para cada pesquisador mostra o grupo de pesquisa, os canais de divulgação e os projetos de extensão.

**Página:** https://fernandaselingardimatias.github.io/INCTNeuroCompObservatorio/

## De onde vêm os dados

- **Nomes, instituições e Lattes:** a página [Pesquisadores](https://inctneurocomp.com/researchers/) do site do
  INCT.
- **Grupos, sites, Instagram e logos:** um levantamento feito em 30/11/2026 nos sites dos grupos e das
  universidades, ainda não conferido pelos pesquisadores.
- **Projetos de extensão:** ainda em levantamento.
- **Malha dos estados:** a API de malhas do IBGE, carregada pela própria página.

Correções e acréscimos são bem-vindos: abra uma issue neste repositório ou escreva à equipe ADC do INCT
NeuroComp.

## Técnica

É uma página estática: `index.html` usa o [Leaflet](https://leafletjs.com/) para o mapa, e `dados.js` traz os
dados. Não há compilação: o GitHub Pages serve os arquivos como estão.

Equipe ADC · INCT NeuroComp
