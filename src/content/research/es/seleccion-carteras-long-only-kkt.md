---
title: "Selección de carteras long-only con las condiciones de Karush–Kuhn–Tucker"
subtitle: "Ocho preguntas de un caso de Markowitz sobre diez valores del IBEX 35"
description: "Un caso de media-varianza sin ventas en corto, resuelto y demostrado a través de los multiplicadores KKT."
author: "Pablo Álvarez de Toledo"
date: 2026-12-11
locale: es
translationKey: "long-only-kkt"
abstract: "Se resuelve un caso estándar de media-varianza (diez acciones del IBEX 35, tipo libre de riesgo del 2%, rentabilidad esperada del IBEX del 7% y 723 rendimientos logarítmicos diarios entre el 3 de enero de 2024 y el 30 de octubre de 2026) manteniendo siempre la restricción de no vender en corto. El problema no tiene solución cerrada, pero es convexo, por lo que las condiciones de Karush–Kuhn–Tucker son necesarias y suficientes. Sus multiplicadores sirven de lenguaje común para las ocho preguntas del caso. La contribución es aplicada y de rigor: no se reclama teoría nueva."
researchQuestion: "¿Qué dicen los multiplicadores KKT sobre la frontera eficiente long-only, la entrada y salida de valores y la comparación de la cartera óptima con el IBEX 35?"
methodology: "Programación cuadrática y cónica de segundo orden, con demostración de las condiciones de optimalidad, verificación numérica con dos solvers independientes y residuos KKT, y un bootstrap por bloques móviles (1.000 réplicas) para medir la incertidumbre de estimación."
findings: "La cartera óptima tiene una rentabilidad esperada del 6,85% y una volatilidad del 14,93%, con un ratio de Sharpe de 0,325 frente a 0,321 del IBEX, una diferencia que el bootstrap no distingue de cero. El multiplicador de la restricción de no negatividad equivale al alfa negativo del valor frente a la cartera óptima, y de ahí sale una rentabilidad mínima de entrada en forma cerrada. Añadir renta variable de mercados desarrollados eleva el Sharpe a 0,420, un resultado condicionado a la prima de riesgo supuesta para ese activo."
category: "quantitative-finance"
tags: ["carteras", "Markowitz", "optimización convexa", "KKT", "IBEX 35"]
documentLanguage: en
status: "working-paper"
featured: true
pdf: "/files/research/long-only-portfolio-kkt.pdf"
citation: "Álvarez de Toledo Rodríguez, P. (2026). Long-only portfolio selection through the Karush–Kuhn–Tucker conditions [Working paper]. Master in International Finance, IEB, Madrid."
relatedResearch: []
relatedPortfolio: []
relatedEssays: []
cover: ./cover-markowitz-kkt-es.svg
coverAlt: "Frontera eficiente con la línea del mercado de capitales tangente a la cartera óptima."
---

## Sobre esta entrada

Documento de trabajo elaborado en el Master in International Finance (MIF) del IEB a partir de un caso de estudio. Los datos, la estadística descriptiva, las regresiones y la preselección de activos proceden del trabajo del grupo; las derivaciones KKT, la verificación de los solvers, la geometría y el bootstrap son del autor.

El texto completo está en inglés y puede descargarse en PDF.
