---
hide:
  - navigation
  - toc
---

# 作品总览

<style>
.portfolio-overview-page .project-card--draftroom { grid-column: 1 / -1; }
.portfolio-overview-page .project-card--draftroom .project-card__image { grid-template-rows: minmax(0, 1fr); }
.md-typeset .portfolio-overview-page .project-card--draftroom .project-card__image img { object-fit: cover; object-position: top center; }
@media (min-width: 760px) {
  .portfolio-overview-page .project-card--draftroom { flex-direction: row; min-height: 0; }
  .portfolio-overview-page .project-card--draftroom .project-card__image { width: 46%; height: 230px; border-bottom: 0; border-right: 1px solid var(--kami-border); }
  .portfolio-overview-page .project-card--draftroom .project-card__body { justify-content: center; padding: 18px 22px; }
  .portfolio-overview-page .project-card--draftroom .project-card__title { min-height: 0; }
  .portfolio-overview-page .project-card--draftroom .project-card__description { -webkit-line-clamp: 3; }
}
</style>

<div class="portfolio-overview-page">

<div class="portfolio-overview-intro">
  <p>这里放了五个项目，涵盖内容团队协作、硬件开发者文档、产品文档、Docs-as-Code 和英文开发者文档。</p>
  <p><strong>想看完整项目，可以从下面的卡片进入。想查看全部文档样稿，请看<a href="../writing-samples/">写作样稿索引</a>。</strong></p>
</div>

<h2>五个核心项目</h2>

<div class="project-grid">

<article class="project-card project-card--draftroom">
  <div class="project-card__image">
    <img src="../assets/draftroom-overview.jpg" alt="Draftroom 工作台首页的写作、审核和发布入口">
  </div>
  <div class="project-card__body">
    <p class="project-card__meta">01 · 内容协作</p>
    <h3 class="project-card__title">Draftroom 内容团队工作台</h3>
    <p class="project-card__description">把写作规范、示例和提示词放到对应的操作旁。通过一篇旧文，体验从提出建议到复核改稿的过程。</p>
    <div class="project-card__tags" aria-label="项目能力标签">
      <span class="doc-badge">Content Operations</span>
      <span class="doc-badge">AI Skills</span>
      <span class="doc-badge">Editorial Workflow</span>
    </div>
    <div style="display:flex;flex-wrap:wrap;gap:.25rem 1rem">
      <a href="../draftroom/" class="project-card__cta">查看项目 →</a>
      <a href="../writing-skill-case/" class="project-card__cta">写作 Skill 改前改后对比 →</a>
    </div>
  </div>
</article>

<article class="project-card">
  <div class="project-card__image">
    <img src="../assets/thumb-hardware-doc.svg" alt="OPT4001YMNEVM 开发者文档集缩略图">
  </div>
  <div class="project-card__body">
    <p class="project-card__meta">02 · 硬件开发者文档</p>
    <h3 class="project-card__title">OPT4001YMNEVM 开发者文档重构</h3>
    <p class="project-card__description">基于 TI 官方 Datasheet 与 EVM Guide，将器件资料重组为面向开发者任务的文档。</p>
    <div class="project-card__tags" aria-label="项目能力标签">
      <span class="doc-badge">Quick Start</span>
      <span class="doc-badge">I²C</span>
      <span class="doc-badge">Troubleshooting</span>
    </div>
    <a href="../02-hardware/" class="project-card__cta">查看项目 →</a>
  </div>
</article>

<article class="project-card">
  <div class="project-card__image">
    <img src="../assets/thumb-mini-programs.png" alt="小程序产品文档集组合缩略图">
  </div>
  <div class="project-card__body">
    <p class="project-card__meta">03 · 产品文档</p>
    <h3 class="project-card__title">小程序产品文档集</h3>
    <p class="project-card__description">从真实小程序原型出发，为用户、产品、开发和维护场景建立完整文档体系。</p>
    <div class="project-card__tags" aria-label="项目能力标签">
      <span class="doc-badge">User Docs</span>
      <span class="doc-badge">PRD</span>
      <span class="doc-badge">Technical Docs</span>
    </div>
    <a href="../mini-programs/action/" class="project-card__cta">查看项目 →</a>
  </div>
</article>

<article class="project-card">
  <div class="project-card__image">
    <img src="../assets/thumb-docs-as-code.svg" alt="Docs-as-Code 工作流缩略图">
  </div>
  <div class="project-card__body">
    <p class="project-card__meta">04 · Docs-as-Code</p>
    <h3 class="project-card__title">文档质量检查自动化流水线</h3>
    <p class="project-card__description">将 Vale、MkDocs 与 GitHub Actions 接入文档工作流，在部署前自动完成质量检查。</p>
    <div class="project-card__tags" aria-label="项目能力标签">
      <span class="doc-badge">Vale</span>
      <span class="doc-badge">MkDocs</span>
      <span class="doc-badge">GitHub Actions</span>
    </div>
    <a href="../01-automation/" class="project-card__cta">查看项目 →</a>
  </div>
</article>

<article class="project-card">
  <div class="project-card__image">
    <img src="../assets/thumb-english-documentation.svg" alt="GitHub REST API 英文开发者文档缩略图">
  </div>
  <div class="project-card__body">
    <p class="project-card__meta">05 · English Documentation</p>
    <h3 class="project-card__title">GitHub REST API Developer Documentation</h3>
    <p class="project-card__description">基于真实 GitHub REST API，完成经过验证的英文 Quick Start 与 Troubleshooting。</p>
    <div class="project-card__tags" aria-label="Project capability tags">
      <span class="doc-badge">REST API</span>
      <span class="doc-badge">Quick Start</span>
      <span class="doc-badge">Troubleshooting</span>
    </div>
    <a href="../core-projects/english-documentation/" class="project-card__cta">View project →</a>
  </div>
</article>

</div>

<h2>快速看写作能力</h2>

<p class="featured-writing-intro">如果时间有限，建议先看这三篇：</p>

<ol class="featured-writing-list">
  <li>
    <a href="../02-hardware/">
      <span class="featured-writing-list__number">01</span>
      <span class="featured-writing-list__content">
        <strong>采集第一组环境光数据</strong>
        <span>硬件 Quick Start / 任务设计</span>
      </span>
    </a>
  </li>
  <li>
    <a href="../core-projects/english-documentation/github-rest-api/quickstart/">
      <span class="featured-writing-list__number">02</span>
      <span class="featured-writing-list__content">
        <strong>Get repository details with the GitHub REST API</strong>
        <span>English Quick Start / API documentation</span>
      </span>
    </a>
  </li>
  <li>
    <a href="../core-projects/english-documentation/github-rest-api/troubleshooting/">
      <span class="featured-writing-list__number">03</span>
      <span class="featured-writing-list__content">
        <strong>Troubleshoot repository metadata requests</strong>
        <span>English Troubleshooting / failure recovery</span>
      </span>
    </a>
  </li>
</ol>

<p class="featured-writing-all"><a href="../writing-samples/">查看全部写作样稿 →</a></p>

</div>

<div class="bottom-pager">
  <a href="../" class="pager-link">返回首页</a>
  <a href="../case-studies/" class="pager-link pager-link-primary">下一步：复盘与方法</a>
</div>
