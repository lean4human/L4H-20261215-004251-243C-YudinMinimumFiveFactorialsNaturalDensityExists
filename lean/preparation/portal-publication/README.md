# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Yudin’s question on the existence of a natural density for endpoints requiring exactly five factorials

## Original statement

    Does there exist a real number $L$ such that $\lim_{X\to+\infty} D_{5}(X)/X=L$?

## Source or original work

    Fedir Yudin, Square products of factorials and a conjecture of Erdős and Graham, arXiv:2610.01899v1, 2026. Question 8.1, first sentence, the case of five factors. A follow-up to Erdős Problem 374.

## Definitions and assumptions

    For an integer $m\ge 2$, a representation of length $j\ge 2$ consists of integers $1\le a_1<\cdots<a_j=m$ such that $\prod_{i=1}^{j} a_i! = y^2$ for some nonnegative integer $y$. Let $F(m)$ be the least length of any such representation, with $F(m)=\infty$ if none exists. Write $\mathcal{D}_k=\{m\in\mathbb{Z}:m\ge 2,\ F(m)=k\}$. For real $X\ge 1$, put $D_k(X)=\#(\mathcal{D}_k\cap[1,X])$. This counts the positive integer endpoints up to and including $\lfloor X\rfloor$.

## Source attribution

Authors: Fedir Yudin

Location: Question 8.1, first sentence, the case of five factors.

Yudin’s Theorem 1.2 proves positive lower bounds for squarefree endpoints requiring exactly five factorials, separately for even and odd endpoints.

Previous manuscript commit: `fa9f8625caa24f2abada8cac4f8f7eca6d5fb4e1`

## 中文题名

尤金关于恰需五个阶乘的端点是否有自然密度的问题

## 中文题面

是否存在实数 $L$，使得 $\lim_{X\to+\infty} D_{5}(X)/X=L$？

## 中文假设

给定整数 $m\ge 2$，若有整数 $1\le a_1<\cdots<a_j=m$ 满足 $j\ge 2$，且存在非负整数 $y$ 使 $\prod_{i=1}^{j} a_i! = y^2$，则这些阶乘给出一个 $j$ 项表示。令 $F(m)$ 为所有这类表示中的最少项数。若没有表示，则令 $F(m)=\infty$。记 $\mathcal{D}_k=\{m\in\mathbb{Z}:m\ge 2,\ F(m)=k\}$。对实数 $X\ge 1$，令 $D_k(X)=\#(\mathcal{D}_k\cap[1,X])$，即计数不超过 $\lfloor X\rfloor$ 的正整数端点。

## 中文来源说明

费迪尔·尤金，《阶乘乘积为平方与埃尔德什和格雷厄姆的一项猜想》，arXiv:2610.01899v1，2026 年。问题 8.1 第一句，五项情形。继埃尔德什问题第 374 题后的提问。

## Mathematical value

An existence theorem would establish a limiting proportion for all endpoints requiring exactly five factorials. The two known positive lower bounds for even and odd endpoints give information about how often they occur.

## 中文价值说明

极限存在意味着恰需五个阶乘的全部端点所占比例收敛。已知定理分别从奇端点和偶端点给出了正的下界。
