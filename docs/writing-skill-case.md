---
title: 写作 Skill 实例｜为什么要多备几个元件？
description: 从一篇 PCBA 帮助文档的改写，看我怎样设计读者入口、核对算例，并把编辑判断写进 Skill。
hide:
  - toc
---

# 写作 Skill 实例｜为什么要多备几个元件？

假设您正在下单。物料清单（BOM）上写着要用 **24 个**元件，页面却建议准备 **27 个**。点开明细，里面还有个 **12**。这 12 个也要加上吗？

这是我用写作 Skill 重写一篇电路板组装（PCBA）帮助文档时，想让读者一眼就能弄明白的问题。

<p class="rewrite-note">以下对照根据原稿和重写稿改编，保留编辑思路。文字已重写，数量和界面均为虚构示例，仅用于展示写法。</p>

<style>
.md-typeset .rewrite-note {color:var(--kami-muted);font-size:.74rem;border-left:3px solid var(--kami-border-strong);padding-left:.75rem}
.md-typeset .rewrite-pair {display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,14rem),1fr));gap:.75rem;margin:1em 0}
.md-typeset .rewrite-pair>div {border:1px solid var(--kami-border);background:var(--kami-paper-soft);padding:.9rem 1rem;border-radius:.5rem;min-width:0}
.md-typeset .rewrite-pair>div+div {background:var(--kami-blue-soft);border-color:var(--kami-badge-blue-border)}
.md-typeset .rewrite-pair b {display:block;letter-spacing:.1em;color:var(--kami-olive);font-size:.71rem;margin-bottom:.55rem}
.md-typeset .rewrite-pair>div+div b {color:var(--kami-blue)}
.md-typeset .rewrite-pair p {margin:.4em 0 0;line-height:1.7}
.md-typeset .rewrite-pair strong {color:var(--kami-blue)}
.md-typeset .rewrite-demo {margin:1rem 0;padding:1rem;border:1px solid var(--kami-border);border-radius:.55rem;background:var(--kami-paper-soft)}
.md-typeset .rewrite-demo small {color:var(--kami-muted);font-size:.7rem}
.md-typeset .rewrite-demo details {margin:.65rem 0 0;box-shadow:none;border:1px solid var(--kami-border);font-size:.8rem;background:var(--kami-paper);color:var(--kami-ink)}
.md-typeset .rewrite-demo summary {background:var(--kami-blue-soft);color:var(--kami-blue);font-weight:600;cursor:pointer}
.md-typeset .rewrite-demo dl {display:grid;grid-template-columns:1fr auto;gap:.25rem .8rem;margin:.85rem 0;padding:0 .3rem}
.md-typeset .rewrite-demo :is(dt,dd) {margin:0;padding:0}
.md-typeset .rewrite-demo dd {font-variant-numeric:tabular-nums;text-align:right;font-weight:600}
.md-typeset .rewrite-demo summary:focus-visible {outline:2px solid var(--kami-blue);outline-offset:2px}
</style>

## 先回答客户点进来时的问题

<div class="rewrite-pair">
  <div><b>改前</b><strong>元件损耗与最低备料量</strong><p>组装时，系统会根据各元件的损耗预留量和最低备料量计算所需数量。下文介绍两项参数的含义和计算方法。</p></div>
  <div><b>改后</b><strong>为什么下单时要准备的元件比 BOM 上的多？</strong><p>BOM 上写的是板子上要装多少个元件。装配时可能会损耗几个，所以建议您多备一些。如果用量很少，也可能是这款元件有最低备料要求。</p></div>
</div>

读到「多扣了几个」，我会先担心库存是不是已经少了。可读者眼前看到的只是建议数量。所以我在开头只解释为什么要多备，把库存问题单独列了出来。

## 让读者按自己的情况往下看

<div class="rewrite-pair">
  <div><b>改前 · 按知识点找</b><p>损耗和最低备料量</p><p>数量计算方法</p><p>查询工具介绍</p><p>常见问题</p></div>
  <div><b>改后 · 按手上的事找</b><p><a href="#check">正在下单，在哪儿看多出的数量？</a></p><p><a href="#estimate">还没下单，怎么估算用量？</a></p><p><a href="#sides">两面都装，为什么估算结果对不上？</a></p><p><a href="#stock">已经买过了，还要再买吗？</a></p></div>
</div>

我把原来放在工具介绍里的下单页操作提到了前面。已经看到数量差异的人，点第一个问题就能核对。还在准备材料的人，可以直接看第二个。

## 用一行明细讲清三个数字 { #check }

<div class="rewrite-pair">
  <div><b>改前</b><p>将设计用量与预留数量相加，再与最低备料量比较，取较大值作为建议备料量。</p></div>
  <div><b>改后</b><p><strong>明细里的 12 个还要另外加吗？</strong></p><p>不用。板上装 24 个，预留 3 个，一共 27 个。12 个是最低要求，准备 27 个就够了。</p></div>
</div>

**试着核对一次。** 第一行已经展开。再点开元件 B 的明细，看看同样的最低要求，什么时候会影响结果。

<div class="rewrite-demo" role="group" aria-label="备料数量明细示意图">
  <small>备料清单　/　交互示意</small>
  <details open>
    <summary>元件 A　建议备料 27 个　·　查看明细</summary>
    <dl><dt>板上用量</dt><dd>8 块 × 3 个 = 24 个</dd><dt>损耗预留</dt><dd>3 个</dd><dt>最低备料量</dt><dd>12 个</dd></dl>
    <p>24 + 3 = <strong>27 个</strong>。已经超过 12 个，无需再加。</p>
  </details>
  <details>
    <summary>元件 B　建议备料 12 个　·　查看明细</summary>
    <dl><dt>板上用量</dt><dd>8 块 × 1 个 = 8 个</dd><dt>损耗预留</dt><dd>3 个</dd><dt>最低备料量</dt><dd>12 个</dd></dl>
    <p>8 + 3 = 11 个。离最低要求还差 1 个，补到 <strong>12 个</strong> 就够了。</p>
  </details>
</div>

我在公开案例里多放了一行元件 B。只看第一行，读者可能记住「最低备料量不用管」。两行放在一起，才看得出这个数字什么时候起作用。

<details>
  <summary>英文改写对照 · Do I need to add another 12 parts?</summary>
  <p><strong>Before</strong></p>
  <p>To determine the recommended quantity, compare the required quantity plus the assembly allowance with the minimum assembly quantity. Use the higher value.</p>
  <p><strong>After</strong></p>
  <p><strong>Do I need to add another 12 parts?</strong> No. You need 24 parts for your boards and 3 spares. That brings the total to 27, which already meets the 12-part minimum.</p>
</details>

## 另外三个入口怎么写

### 还没下单，怎么估算用量？ { #estimate }

先看一块板上装几个，再乘以板数。比如每块装 3 个，做 8 块，板上就要用 24 个。接下来查看这款元件的备料明细，确认还要预留多少。

### 两面都装，为什么估算结果对不上？ { #sides }

先看估算时填的是每块板的总用量，还是正反面各自的用量。如果订单按面计算，请分别核对每一面的用量和最低要求。只看合计，可能看不出哪一面需要补足。

### 已经买过了，还要再买吗？ { #stock }

先看有多少库存能用于这笔订单。假设建议准备 27 个，已有 25 个可用，您还差 2 个。再看购买页面能否只买 2 个，避免把建议备料量当成要重新购买的数量。

## 我怎样用写作 Skill 改稿

我把这次用到的写作要求归纳成了三条，换个选题也能用。

- **先找读者卡住的那一步。** 如果有人正在下单，有人还在估算，开头就给他们各自的入口。只有一条操作路径时，直接写步骤。
- **让图里的数字和正文对得上。** 选一行明细，从输入算到结果。再换一组条件，检查刚才的解释还成不成立。
- **分清页面显示的结果和推测。** 只看到推荐数量，就先解释推荐数量。涉及实际扣减或收费，另找能证明这件事的记录。

这次我让 AI 整理中英文初稿、安排配图、列出需要复核的数字。我负责决定哪些说法有依据，哪些还要找业务人员确认。比如，试算页和下单页的数字对不上时，我会先看两次输入的条件是否一致，再决定能不能把原因写进正文。

[返回 Draftroom](draftroom.md)　·　[查看其他写作样稿](writing-samples/index.md)
