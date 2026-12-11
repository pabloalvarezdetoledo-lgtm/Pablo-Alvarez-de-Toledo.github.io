---
title: "Long-only portfolio selection through the Karush–Kuhn–Tucker conditions"
subtitle: "A worked answer to the eight questions of a Markowitz study case on ten IBEX 35 stocks"
description: "A mean–variance case without short selling, solved and proved through the KKT multipliers."
author: "Pablo Álvarez de Toledo"
date: 2026-12-11
locale: en
translationKey: "long-only-kkt"
abstract: "This paper solves a standard mean–variance study case (ten IBEX 35 stocks, a 2% risk-free rate, a 7% expected return for the IBEX and 723 daily log returns from 3 January 2024 to 30 October 2026) keeping the no-short-selling constraint throughout. The problem has no closed form but is convex, so the Karush–Kuhn–Tucker conditions are necessary and sufficient. Their multipliers provide a single language for all eight questions of the case. The contribution is applied and one of rigour: no new theory is claimed."
researchQuestion: "What do the KKT multipliers say about the long-only efficient frontier, the entry and exit of stocks, and how the optimal portfolio compares with the IBEX 35?"
methodology: "Quadratic and second-order-cone programming, with proofs of the optimality conditions, numerical checks using two independent solvers and KKT residuals, and a moving-block bootstrap (1,000 replicates) to measure estimation uncertainty."
findings: "The optimal portfolio has an expected return of 6.85% and a volatility of 14.93%, a Sharpe ratio of 0.325 against 0.321 for the IBEX, a gap the bootstrap cannot distinguish from zero. The multiplier on the non-negativity constraint equals the negative alpha of the stock against the optimal portfolio, which yields a closed-form hurdle return for entry. Adding developed-world equity raises the Sharpe ratio to 0.420, a result conditional on the risk premium assumed for that asset."
category: "quantitative-finance"
tags: ["portfolio selection", "Markowitz", "convex optimisation", "KKT", "IBEX 35"]
documentLanguage: en
status: "working-paper"
featured: true
pdf: "/files/research/long-only-portfolio-kkt.pdf"
citation: "Álvarez de Toledo Rodríguez, P. (2026). Long-only portfolio selection through the Karush–Kuhn–Tucker conditions [Working paper]. Master in International Finance, IEB, Madrid."
relatedResearch: []
relatedPortfolio: []
relatedEssays: []
cover: ./cover-markowitz-kkt.svg
coverAlt: "Efficient frontier with the capital market line touching it at the optimal portfolio."
---

## About this entry

A working paper written during the Master in International Finance (MIF) at IEB, built on a study case. The data, descriptive statistics, regressions and asset screen come from the group's work; the KKT derivations, solver verification, geometry and bootstrap are the author's.

The full paper is available as a PDF.
