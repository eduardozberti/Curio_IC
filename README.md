# Curio IC — Similaridade entre visualizações de dados

## Curio

O Curio é uma ferramenta de análise visual colaborativa de dados urbanos. Na interface, cada nó representa uma etapa da análise, como carregar dados de ruas, fazer um cálculo ou gerar um mapa. Ao conectar os nós, você monta um fluxo que mostra como os dados chegam à visualização final e que pode ser compartilhado com outras pessoas.

## Objetivo do Projeto

Este projeto de iniciação científica investiga a similaridade e correlação entre diferentes visualizações de dados urbanos no software [Curio](https://github.com/urban-toolkit/curio).

> **Dada uma visualização, como identificar quais outras visualizações da coleção são mais parecidas com ela?**

**Etapa atual — construção do conjunto de dados.** Este repositório, atualmente, reúne as visualizações que serão comparadas e documenta como cada uma foi produzida. Os critérios de similaridade e o método de comparação ainda estão em aberto.


## Coleção de Dados

A pasta [`src/graficos/`](src/graficos/) reúne os notebooks da coleção. Cada notebook documenta uma visualização e o fluxo que a produz no [Curio](https://github.com/urban-toolkit/curio).

No Curio, cada nó executa uma etapa e as conexões indicam como os dados passam de um nó para outro. Os notebooks seguem essa estrutura.