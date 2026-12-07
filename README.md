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

## Rede de coautoria

**Página:** https://fernandaselingardimatias.github.io/INCTNeuroCompObservatorio/coautoria.html

Grafo de quem publica com quem entre os pesquisadores do INCT. A espessura de cada ligação é o número de artigos
em periódico em comum.

- **Entre os 49 pesquisadores no Brasil:** artigos completos publicados em periódicos, lidos no Lattes de cada
  um em dezembro de 2026 e casados por título e ano.
- **Com os 13 colaboradores no exterior:** artigos do [OpenAlex](https://openalex.org/), identificados pelo
  perfil com ORCID. Uma ligação com alguém no Brasil só entra se o artigo também estiver no Lattes dessa pessoa.
- **Fotos:** carregadas do Lattes de cada pesquisador, pelo servidor do CNPq.

Os dados ficam em `coautoria-dados.js`, com o título, a revista e a fonte de cada artigo.

## Técnica

É uma página estática: `index.html` usa o [Leaflet](https://leafletjs.com/) para o mapa, e `dados.js` traz os
dados. `coautoria.html` usa o [D3](https://d3js.org/) para o grafo. Não há compilação: o GitHub Pages serve os arquivos como estão.

Equipe ADC · INCT NeuroComp
