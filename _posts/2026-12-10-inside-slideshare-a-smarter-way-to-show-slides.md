---
layout: post
title: "Inside Slideshare: A Smarter Way to Show Slides"
tags:
- web
- performance
- css
- react
team: Web Development
author: siddharth-kaushik
---

<style>
    @import url('https://fonts.googleapis.com/css?family=Source+Code+Pro:400,700&display=swap');
    @font-face { font-family: Neuecampton; src: url('https://cdn.prod.website-files.com/6966ac99f846f9e44e0594ea/69825cb141ad0e838461465e_NeueCampton-Light.woff2') format('woff2'); font-weight: 300; font-style: normal; font-display: swap; }
    @font-face { font-family: Neuecampton; src: url('https://cdn.prod.website-files.com/6966ac99f846f9e44e0594ea/69825cb1108d877d8a3669fc_NeueCampton-Regular.woff2') format('woff2'); font-weight: 400; font-style: normal; font-display: swap; }
    @font-face { font-family: Neuecampton; src: url('https://cdn.prod.website-files.com/6966ac99f846f9e44e0594ea/69825cb112a0be6989d8c648_NeueCampton-Medium.woff2') format('woff2'); font-weight: 500; font-style: normal; font-display: swap; }
    @font-face { font-family: Neuecampton; src: url('https://cdn.prod.website-files.com/6966ac99f846f9e44e0594ea/69825cb16f493f5f4d814795_NeueCampton-SemiBold.woff2') format('woff2'); font-weight: 600; font-style: normal; font-display: swap; }
    @font-face { font-family: Neuecampton; src: url('https://cdn.prod.website-files.com/6966ac99f846f9e44e0594ea/69825cb1cff1c6110b2d785d_NeueCampton-Bold.woff2') format('woff2'); font-weight: 700; font-style: normal; font-display: swap; }
    .slideshare-blog { color-scheme: light dark; --ink: #172923; --soft: #5a6a65; --line: #dce5df; --paper: #fff; --panel: #f1f6f4; --green: #19644d; --blue: #326b82; --orange: #a8472e; --focus: #a44f13; }
    .slideshare-blog * { box-sizing: border-box; }
    .slideshare-blog { scroll-behavior: smooth; }
    .slideshare-blog { margin: 0; color: var(--article-text); background: var(--article-bg); font: 300 17.2px/1.7 Neuecampton, Arial, sans-serif; }
    .slideshare-blog a { color: var(--link); text-decoration-color: var(--link-line); text-underline-offset: 4px; }
    .slideshare-blog button, .slideshare-blog input { font: inherit; }
    .slideshare-blog button { cursor: pointer; }
    .slideshare-blog :focus-visible { outline: 3px solid var(--focus); outline-offset: 3px; }
    .slideshare-blog .masthead { border-bottom: 1px solid var(--line); }
    .slideshare-blog .masthead-inner { max-width: 1200px; min-height: 64px; padding: 12px 24px; margin: auto; display: flex; justify-content: space-between; gap: 16px; align-items: center; }
    .slideshare-blog .brand { font-size: 13px; font-weight: 750; letter-spacing: 0; color: var(--ink); text-decoration: none; }
    .slideshare-blog .brand::before { content: ""; display: inline-block; width: 10px; height: 10px; background: #db795e; margin-right: 10px; transform: rotate(45deg); }
    .slideshare-blog .draft-note { color: var(--soft); font-size: 12px; }
    .slideshare-blog .article { max-width: 1120px; margin: 0 auto; padding: 0 24px 80px; }
    .slideshare-blog .hero { max-width: 760px; margin: auto; padding: 68px 0 38px; border-bottom: 1px solid var(--line); }
    .slideshare-blog .kicker { margin: 0 0 18px; color: var(--green); text-transform: uppercase; font-size: 12px; font-weight: 750; }
    .slideshare-blog h1, .slideshare-blog h2, .slideshare-blog h3, .slideshare-blog p { margin-top: 0; }
    .slideshare-blog h1 { margin-bottom: 24px; color: var(--heading); font-family: Neuecampton, Arial, sans-serif; font-weight: 700; font-size: 51.2px; line-height: 1.1; letter-spacing: 0; max-width: 20ch; }
    .slideshare-blog h2 { margin: 0 0 20px; color: var(--heading); font-family: Neuecampton, Arial, sans-serif; font-size: 26.4px; line-height: 1.2; letter-spacing: 0; }
    .slideshare-blog h3 { margin: 0 0 12px; color: var(--heading); font-size: 19px; line-height: 1.3; }
    .post-content .slideshare-blog .slide-art strong { color: var(--demo-art-text); }
    .slideshare-blog .lede { color: var(--article-text); font-size: 20px; line-height: 1.55; max-width: 38rem; }
    .slideshare-blog .byline { color: var(--soft); font-size: 14px; margin: 0; }
    .slideshare-blog .spark { position: relative; z-index: 0; white-space: normal; }
    .slideshare-blog .spark::after { content: ""; position: absolute; z-index: -1; inset: auto 0 .04em; height: .22em; background: #f2c9ac; transform-origin: left; animation: ink-in .7s ease-out both; }
    @keyframes ink-in { from { transform: scaleX(0); } to { transform: scaleX(1); } }
    .slideshare-blog .body-copy { max-width: 760px; margin: auto; }
    .slideshare-blog .body-copy section { padding-top: 64px; scroll-margin-top: 24px; }
    .slideshare-blog .body-copy p { margin-bottom: 18px; }
    .slideshare-blog .body-copy li { margin: 6px 0; }
    .slideshare-blog .subtle { color: var(--soft); font-size: 14px; }
    .slideshare-blog .toc { padding: 24px 0 30px; color: var(--soft); font-size: 13px; display: flex; gap: 8px 18px; flex-wrap: wrap; }
    .slideshare-blog .toc a { text-decoration: none; border-bottom: 1px solid #a9c4b8; }
    .slideshare-blog .figure { margin: 36px 0; padding: 28px; color: #172923; font-weight: 400; background: #f2f6f4; border: 1px solid #dde9e2; border-radius: 8px; }
    .slideshare-blog .layer-figure { background: #f8f4ef; border-color: #eadfd3; }
    .slideshare-blog .hydration-figure { background: #f2f5f9; border-color: #dfe6ee; }
    .slideshare-blog .figure-head { display: flex; justify-content: space-between; gap: 12px; align-items: flex-end; flex-wrap: wrap; margin-bottom: 22px; }
    .slideshare-blog .figure-head h3, .slideshare-blog .figure-head p { margin: 0; }
    .slideshare-blog .figure-head > p { color: var(--soft); font-size: 12px; }
    .slideshare-blog .figure-head .figure-eyebrow { color: #6b8275; font-size: 10px; font-weight: 750; margin: 0 0 5px; }
    .slideshare-blog .caption { color: var(--soft); font-size: 13px; margin: 18px 0 0 !important; line-height: 1.55; }
    .slideshare-blog .controls { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
    .slideshare-blog .control { min-height: 44px; padding: 8px 15px; background: #fff; color: var(--ink); border: 1px solid #b5c8bc; border-radius: 5px; font-weight: 650; font-size: 13px; }
    .slideshare-blog .control:hover { background: #e8f2ec; border-color: #6e9980; }
    .slideshare-blog .control:disabled { opacity: .45; cursor: default; }
    .slideshare-blog .control[aria-pressed="true"] { background: #164e3e; color: white; border-color: #164e3e; }
    .slideshare-blog .mode-row { display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; margin-bottom: 20px; }
    .slideshare-blog .mode-switch { display: inline-flex; max-width: 100%; padding: 3px; border: 1px solid #d6e2da; border-radius: 6px; background: #e5eee8; }
    .slideshare-blog .mode-button { min-height: 44px; padding: 6px 12px; border: 0; border-radius: 4px; background: transparent; color: #40564a; font-size: 12px; font-weight: 650; }
    .slideshare-blog .mode-button[aria-pressed="true"] { background: white; color: #174e3e; box-shadow: 0 1px 4px #18392b19; }
    .slideshare-blog .mode-button:disabled { opacity: .48; cursor: default; }
    .slideshare-blog .mode-status { color: var(--soft); font-size: 12px; }
    .slideshare-blog .demo-strip { position: relative; padding: 0 50px; }
    .slideshare-blog .carousel-track { display: flex; gap: 14px; overflow-x: auto; overscroll-behavior-inline: contain; scroll-snap-type: inline mandatory; scroll-behavior: smooth; scrollbar-width: thin; scrollbar-color: #b8ccc0 transparent; padding: 4px 0 14px; }
    .slideshare-blog .carousel-card { flex: 0 0 calc((100% - 14px) / 2); min-width: 0; scroll-snap-align: start; scroll-snap-stop: always; color: var(--figure-text); background: var(--card-bg); border: 1px solid #dce6df; border-radius: 5px; overflow: hidden; }
    .slideshare-blog .card-cover { aspect-ratio: 16 / 10; position: relative; overflow: hidden; padding: 14%; }
    .slideshare-blog .card-cover span { display: block; position: absolute; }
    .slideshare-blog .cover-design { background: #194e47; }.slideshare-blog .cover-design span:nth-child(1) { inset: 15% 49% 24% 14%; background: #f5c76c; }.slideshare-blog .cover-design span:nth-child(2) { inset: 35% 15% 14% 54%; background: #ee8e77; }.slideshare-blog .cover-design span:nth-child(3) { width: 24%; aspect-ratio: 1; right: 14%; top: 15%; border: 4px solid #e7f3e8; border-radius: 50%; }
    .slideshare-blog .cover-web { background: #cee2dc; }.slideshare-blog .cover-web span:nth-child(1) { inset: 17% 15%; background: #fff; border-radius: 4px; box-shadow: 0 8px 0 #a2c4b2; }.slideshare-blog .cover-web span:nth-child(2) { top: 29%; left: 26%; width: 40%; height: 9%; background: #2b6d61; }.slideshare-blog .cover-web span:nth-child(3) { top: 46%; left: 26%; width: 52%; height: 7%; background: #d9e5dc; }.slideshare-blog .cover-web span:nth-child(4) { top: 61%; left: 26%; width: 33%; height: 7%; background: #eaaa91; }
    .slideshare-blog .cover-research { background: #e6bd92; }.slideshare-blog .cover-research span:nth-child(1) { width: 43%; aspect-ratio: 1; left: 28%; top: 19%; border: 5px solid #653f43; border-radius: 50%; }.slideshare-blog .cover-research span:nth-child(2) { width: 50%; height: 4px; left: 25%; top: 51%; background: #653f43; transform: rotate(-30deg); }
    .slideshare-blog .cover-product { background: #667ca3; }.slideshare-blog .cover-product span:nth-child(1) { inset: 18% 53% 18% 15%; background: #d9eddf; }.slideshare-blog .cover-product span:nth-child(2) { inset: 18% 15% 49% 52%; background: #f1c77e; }.slideshare-blog .cover-product span:nth-child(3) { inset: 57% 15% 18% 52%; background: #e9a091; }
    .slideshare-blog .cover-accessibility { background: #e9d5bd; }.slideshare-blog .cover-accessibility span:nth-child(1) { inset: 20% 30%; border: 5px solid #49675d; border-radius: 50%; }.slideshare-blog .cover-accessibility span:nth-child(2) { left: 25%; right: 25%; height: 5px; top: 50%; background: #49675d; }
    .slideshare-blog .card-info { display: grid; gap: 4px; min-height: 100px; padding: 13px 15px; }.slideshare-blog .card-info span { color: #6b8275; font-size: 10px; font-weight: 750; }.slideshare-blog .card-info strong { font-size: 14px; line-height: 1.3; }.slideshare-blog .card-info small { color: var(--soft); font-size: 11px; }
    @supports selector(::scroll-button(right)) {
      .slideshare-blog .carousel-track.native::scroll-button(left), .slideshare-blog .carousel-track.native::scroll-button(right) { position: absolute; top: 50%; transform: translateY(-50%); width: 44px; height: 44px; border: 1px solid #c0d0c5; border-radius: 50%; background: white; color: #1b4d3c; font: 20px/1 system-ui, sans-serif; cursor: pointer; }
      .slideshare-blog .carousel-track.native::scroll-button(left) { content: '\2190' / 'Previous items'; left: 0; }
      .slideshare-blog .carousel-track.native::scroll-button(right) { content: '\2192' / 'Next items'; right: 0; }
      .slideshare-blog .carousel-track.native::scroll-button(left):disabled, .slideshare-blog .carousel-track.native::scroll-button(right):disabled { opacity: .4; }
      .slideshare-blog .carousel-track.native::scroll-button(left):focus-visible, .slideshare-blog .carousel-track.native::scroll-button(right):focus-visible { outline: 3px solid var(--focus); outline-offset: 2px; }
    }
    .slideshare-blog .demo-nav { position: absolute; inset: 0; display: flex; align-items: center; justify-content: space-between; pointer-events: none; }
    .slideshare-blog .arrow-button { width: 44px; height: 44px; flex: 0 0 44px; display: inline-grid; place-items: center; padding: 0; border: 1px solid #c0d0c5; border-radius: 50%; background: #fff; color: #1b4d3c; font: 20px/1 system-ui, sans-serif; pointer-events: auto; }
    .slideshare-blog .arrow-button:hover:not(:disabled) { background: #e8f2ec; border-color: #6e9980; }.slideshare-blog .arrow-button:disabled { opacity: .35; cursor: default; }
    .slideshare-blog .demo-nav[hidden] { display: none; }
    .slideshare-blog .js-off { display: none; }
    .slideshare-blog noscript .js-off { display: block; }
    .slideshare-blog .layer-demo { display: grid; grid-template-columns: minmax(0, 1.2fr) minmax(180px, .8fr); gap: 24px; align-items: center; }
    .slideshare-blog .mini-slide { min-width: 0; width: 100%; aspect-ratio: 16 / 10; background: #c8dfd1; position: relative; overflow: hidden; box-shadow: 0 10px 24px #2545341c; }
    .slideshare-blog .mini-slide .base, .slideshare-blog .mini-slide .detail-layer { position: absolute; inset: 0; }
    .slideshare-blog .mini-slide .base { filter: blur(2px); transform: scale(1.02); }
    .slideshare-blog .mini-slide .detail-layer { opacity: 0; transition: opacity .35s; }
    .slideshare-blog .mini-slide.is-ready .detail-layer { opacity: 1; }
    .slideshare-blog .slide-art { width: 100%; height: 100%; padding: 9%; display: flex; flex-direction: column; align-items: flex-start; background: #205b4d; color: #fff; }
    .slideshare-blog .slide-art-kicker { font-size: 8px; font-weight: 700; color: #cde5d7; }.slideshare-blog .slide-art strong { margin: auto 0 8%; font: 700 24px/1.12 Georgia, serif; }.slideshare-blog .slide-art-line { display: block; height: 4px; width: 45%; margin-top: 5px; background: #9dc3ae; }.slideshare-blog .slide-art-line.short { width: 29%; }.slideshare-blog .slide-art-number { margin-top: auto; align-self: flex-end; font-size: 9px; color: #d0e6d8; }
    .slideshare-blog .layer-step { display: block; color: #7c907f; font-size: 10px; font-weight: 750; margin-bottom: 10px; }.slideshare-blog .layer-label { font-size: 14px; font-weight: 600; line-height: 1.5; }
    .slideshare-blog .legend { display: flex; gap: 8px 16px; flex-wrap: wrap; font-size: 12px; color: #52675b; margin: 16px 0; }
    .slideshare-blog .legend span::before { content: ""; display: inline-block; width: 10px; height: 10px; margin-right: 6px; background: #cbd7cf; border-radius: 2px; }
    .slideshare-blog .legend .assigned::before { background: #3b8b71; }.slideshare-blog .legend .current::before { background: #d8795f; }
    .slideshare-blog .deck-toolbar { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; }.slideshare-blog .deck-title { margin: 0 !important; font-size: 13px; font-weight: 700; }.slideshare-blog .deck-title span { color: var(--soft); font-weight: 400; margin-left: 6px; }.slideshare-blog .deck-controls { gap: 6px; }.slideshare-blog .deck-controls .arrow-button { font-size: 18px; }.slideshare-blog .reset-button { font-size: 21px !important; }
    .slideshare-blog .rail-board { display: grid; grid-template-columns: repeat(10, minmax(0, 1fr)); gap: 7px; margin: 20px 0 14px; }
    .slideshare-blog .rail-cell { aspect-ratio: 4 / 5; min-width: 0; padding: 6px; display: flex; flex-direction: column; justify-content: space-between; background: #dfe8e1; color: #5a6e61; font-size: 10px; font-weight: 700; border-radius: 3px; }
    .slideshare-blog .rail-cell::after { content: ""; display: block; width: 70%; height: 3px; background: currentColor; opacity: .35; box-shadow: 0 -6px 0 currentColor; }.slideshare-blog .rail-cell.assigned { background: #badccc; color: #225844; }.slideshare-blog .rail-cell.current { background: #d77c65; color: #381f19; outline: 2px solid #a9503a; outline-offset: 2px; }
    .slideshare-blog .progress-label { font-size: 13px; margin: 0 !important; min-height: 3em; color: #40574b; }
    .slideshare-blog .sample-label { display: flex; justify-content: space-between; gap: 12px; flex-wrap: wrap; font-size: 14px; font-weight: 650; }
    .slideshare-blog .sample-range { width: 100%; accent-color: var(--green); margin: 14px 0; }
    .slideshare-blog .sample-row { display: grid; grid-template-columns: 112px minmax(0, 1fr) 76px; gap: 10px; align-items: center; margin: 12px 0; font-size: 13px; }
    .slideshare-blog .sample-track { height: 12px; background: var(--track-bg); }
    .slideshare-blog .sample-bar { display: block; height: 100%; background: #216f5a; transition: width .3s ease; }
    .slideshare-blog .sample-bar.full { background: var(--full-bar); }
    .slideshare-blog .sample-value { text-align: right; font-variant-numeric: tabular-nums; }
    .slideshare-blog .sample-table { width: 100%; border-collapse: collapse; font-size: 14px; }
    .slideshare-blog .sample-table th, .slideshare-blog .sample-table td { text-align: right; padding: 6px 10px; border-bottom: 1px solid #d0ded3; }
    .slideshare-blog .sample-table th:first-child, .slideshare-blog .sample-table td:first-child { text-align: left; }
    .slideshare-blog .hydration-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px; margin: 12px 0 18px; }
    .slideshare-blog .hydration-cell { min-width: 0; min-height: 126px; display: flex; flex-direction: column; align-items: flex-start; justify-content: space-between; text-align: left; padding: 13px; color: #345549; border: 1px solid #cbded3; border-radius: 5px; background: #e7f0ea; font-size: 12px; line-height: 1.3; }
    .slideshare-blog .hydration-cell span { color: #729080; font-size: 10px; font-weight: 700; }.slideshare-blog .hydration-cell strong { font-size: 13px; }.slideshare-blog .hydration-cell small { font-size: 11px; }.slideshare-blog .hydration-cell:hover { border-color: #629b80; }.slideshare-blog .hydration-cell.active { background: #225f6f; border-color: #225f6f; color: white; }.slideshare-blog .hydration-cell.active span { color: #d0e5e5; }
    .slideshare-blog .lane { border-left: 3px solid #8cb2a0; padding-left: 13px; margin: 12px 0; color: #34483b; font-size: 14px; }
    .slideshare-blog pre { margin: 22px 0; padding: 18px 20px; background: var(--code-bg); color: #f6f2ec; overflow-x: auto; font: 13px/1.65 'Source Code Pro', monospace; }
    .slideshare-blog code { font-family: 'Source Code Pro', monospace; font-size: .9em; }
    .slideshare-blog .measure { border-left: 4px solid #ba6b3f; padding-left: 18px; margin: 25px 0; }
    .slideshare-blog .measure strong { display: block; font-size: 22px; line-height: 1.3; }
    .slideshare-blog .footer { border-top: 1px solid var(--line); padding-top: 22px; margin-top: 66px; color: var(--soft); font-size: 13px; }
    @media (max-width: 680px) { .slideshare-blog .article { padding-inline: 18px; }.slideshare-blog .masthead-inner { padding-inline: 18px; }.slideshare-blog .hero { padding-top: 44px; }.slideshare-blog h1 { font-size: 40px; }.slideshare-blog h2 { font-size: 27px; }.slideshare-blog .figure { padding: 18px; }.slideshare-blog .layer-demo { grid-template-columns: 1fr; }.slideshare-blog .rail-board { grid-template-columns: repeat(5, minmax(0, 1fr)); }.slideshare-blog .hydration-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }.slideshare-blog .hydration-cell { min-height: 100px; }.slideshare-blog .carousel-card { flex-basis: 86%; }.slideshare-blog .demo-strip { padding-inline: 46px; }.slideshare-blog .sample-row { grid-template-columns: 95px minmax(0, 1fr) 65px; gap: 6px; } }
    @media (prefers-reduced-motion: reduce) { .slideshare-blog, .slideshare-blog .carousel-track { scroll-behavior: auto; }.slideshare-blog .mini-slide .detail-layer, .slideshare-blog .sample-bar { transition: none; }.slideshare-blog .spark::after { animation: none; } }
    .slideshare-blog { --demo-panel: #fffcf8; --demo-border: #d8d1c8; --demo-blue: #4967b1; --demo-art-blue: #4967b1; --demo-pale-blue: #e8edf9; --demo-line: #c3cdd7; --demo-cover: #e8edf9; --demo-apricot: #f7d9cb; --demo-highlight: #fffdfa; --demo-art: #f7d9cb; --demo-art-text: #0d0a07; --demo-shape: #e8edf9; --demo-secondary: #625d56; }
    .slideshare-blog .figure, .slideshare-blog .layer-figure, .slideshare-blog .hydration-figure { color: var(--figure-text); background: var(--demo-panel); border-color: var(--demo-border); }
    .slideshare-blog .figure-head .figure-eyebrow, .slideshare-blog .layer-step, .slideshare-blog .card-info span { color: var(--demo-secondary); }
    .slideshare-blog .figure-head > p, .slideshare-blog .caption, .slideshare-blog .mode-status, .slideshare-blog .progress-label, .slideshare-blog .legend, .slideshare-blog .layer-label { color: var(--demo-secondary); }
    .slideshare-blog .mode-switch { background: var(--mode-bg); border-color: var(--demo-border); }
    .slideshare-blog .mode-button { color: var(--mode-text); }
    .slideshare-blog .mode-button[aria-pressed="true"] { color: var(--selected-text); background: var(--selected-bg); box-shadow: inset 0 -3px 0 var(--demo-blue); }
    .slideshare-blog .control, .slideshare-blog .arrow-button { color: var(--control-text); background: var(--control-bg); border-color: var(--control-border); }
    .slideshare-blog .control:hover, .slideshare-blog .arrow-button:hover:not(:disabled) { color: var(--selected-text); background: var(--control-hover); border-color: var(--demo-blue); }
    .slideshare-blog .control[aria-pressed="true"] { color: var(--selected-text); background: var(--selected-bg); border-color: var(--demo-blue); }
    .slideshare-blog .figure :focus-visible { outline-color: var(--demo-focus); }
    .slideshare-blog .carousel-track { scrollbar-color: var(--demo-line) transparent; }
    .slideshare-blog .carousel-card { border-color: var(--demo-border); }
    .slideshare-blog .cover-design { background: var(--demo-cover); }
    .slideshare-blog .cover-design span:nth-child(1) { background: var(--demo-apricot); }
    .slideshare-blog .cover-design span:nth-child(2) { background: var(--demo-highlight); }
    .slideshare-blog .cover-design span:nth-child(3) { border-color: var(--demo-art-blue); }
    .slideshare-blog .cover-web { background: var(--demo-pale-blue); }
    .slideshare-blog .cover-web span:nth-child(1) { box-shadow: 0 8px 0 var(--demo-line); }
    .slideshare-blog .cover-web span:nth-child(2) { background: var(--demo-art-blue); }
    .slideshare-blog .cover-web span:nth-child(3) { background: var(--demo-line); }
    .slideshare-blog .cover-web span:nth-child(4) { background: #fd571c; }
    .slideshare-blog .cover-research { background: var(--demo-apricot); }
    .slideshare-blog .cover-research span:nth-child(1) { border-color: var(--demo-art-blue); }
    .slideshare-blog .cover-research span:nth-child(2) { background: var(--demo-art-blue); }
    .slideshare-blog .cover-product { background: var(--demo-pale-blue); }
    .slideshare-blog .cover-product span:nth-child(1) { background: var(--demo-art-blue); }
    .slideshare-blog .cover-product span:nth-child(2) { background: var(--demo-highlight); }
    .slideshare-blog .cover-product span:nth-child(3) { background: var(--demo-apricot); }
    .slideshare-blog .cover-accessibility { background: var(--demo-highlight); }
    .slideshare-blog .cover-accessibility span:nth-child(1) { border-color: var(--demo-art-blue); }
    .slideshare-blog .cover-accessibility span:nth-child(2) { background: var(--demo-art-blue); }
    @supports selector(::scroll-button(right)) {
      .slideshare-blog .carousel-track.native::scroll-button(left), .slideshare-blog .carousel-track.native::scroll-button(right) { color: var(--control-text); background: var(--control-bg); border-color: var(--control-border); }
      .slideshare-blog .carousel-track.native::scroll-button(left):focus-visible, .slideshare-blog .carousel-track.native::scroll-button(right):focus-visible { outline-color: var(--demo-focus); }
    }
    .slideshare-blog .mini-slide { background: var(--demo-pale-blue); box-shadow: 0 10px 24px #1e263018; }
    .slideshare-blog .slide-art { position: relative; overflow: hidden; background: var(--demo-art); color: var(--demo-art-text); }
    .slideshare-blog .slide-art-kicker, .slideshare-blog .slide-art-number { position: relative; z-index: 1; color: var(--demo-art-text); }
    .slideshare-blog .slide-art strong, .slideshare-blog .slide-art-line { position: relative; z-index: 1; }
    .slideshare-blog .slide-art-line { background: var(--demo-art-blue); }
    .slideshare-blog .slide-art::after { content: ""; position: absolute; right: 12%; top: 24%; width: 22%; height: 40%; background: var(--demo-highlight); box-shadow: -22px 20px 0 var(--demo-shape); }
    .slideshare-blog .rail-cell { color: #4a4540; background: #e5ddd1; }
    .slideshare-blog .rail-cell.assigned { color: var(--demo-art-blue); background: var(--demo-pale-blue); }
    .slideshare-blog .rail-cell.current { color: #0d0a07; background: #fffdfa; border-top: 3px solid #fd571c; outline-color: var(--current-outline); }
    .slideshare-blog .legend span::before { background: #e5ddd1; }
    .slideshare-blog .legend .assigned::before { background: var(--demo-pale-blue); border: 1px solid var(--demo-art-blue); }
    .slideshare-blog .legend .current::before { background: #fd571c; border: 1px solid #0d0a07; }
    .slideshare-blog .sample-range { accent-color: var(--demo-blue); }
    .slideshare-blog .sample-bar { background: var(--demo-blue); }
    .slideshare-blog .sample-table th, .slideshare-blog .sample-table td { border-color: var(--demo-border); }
    .slideshare-blog .hydration-cell { color: var(--cell-text); background: var(--cell-bg); border: 1px dashed var(--control-border); }
    .slideshare-blog .hydration-cell span { color: var(--cell-label); }
    .slideshare-blog .hydration-cell:hover { border-color: var(--demo-blue); }
    .slideshare-blog .hydration-cell.active { color: var(--selected-text); background: var(--control-hover); border: 2px solid var(--demo-blue); border-left: 5px solid #fd571c; }
    .slideshare-blog .hydration-cell.active span { color: var(--selected-text); }
    .slideshare-blog .lane { color: var(--figure-text); border-color: var(--demo-blue); }

    .slideshare-blog {
      --article-bg: #f6f2ec;
      --article-text: #4a4540;
      --heading: #0d0a07;
      --demo-focus: #0d0a07;
      --current-outline: #0d0a07;
      --link: #235f75;
      --link-line: #9dbfb5;
      --figure-text: #0d0a07;
      --mode-bg: #e8edf9;
      --mode-text: #3d4149;
      --selected-bg: #fff;
      --selected-text: #0d0a07;
      --control-bg: #fff;
      --control-text: #0d0a07;
      --control-border: #80776e;
      --control-hover: #e8edf9;
      --card-bg: #fff;
      --cell-bg: #fffdfa;
      --cell-text: #0d0a07;
      --cell-label: #4a4540;
      --track-bg: #e5ddd1;
      --full-bar: #827c75;
      --code-bg: #0d0a07;
    }
    @supports (color: light-dark(white, black)) {
      .slideshare-blog {
        --article-bg: light-dark(#f6f2ec, #0d0a07);
        --article-text: light-dark(#4a4540, #e8e1d9);
        --heading: light-dark(#0d0a07, #f6f2ec);
        --demo-focus: light-dark(#0d0a07, #ff9c70);
        --current-outline: light-dark(#0d0a07, #f6f2ec);
        --link: light-dark(#235f75, #ffad86);
        --link-line: light-dark(#9dbfb5, #c16a47);
        --ink: light-dark(#172923, #f6f2ec);
        --soft: light-dark(#5a6a65, #c9c0b5);
        --line: light-dark(#dce5df, #3a342d);
        --focus: light-dark(#a44f13, #ff9c70);
        --figure-text: light-dark(#0d0a07, #f6f2ec);
        --demo-panel: light-dark(#fffcf8, #242a30);
        --demo-border: light-dark(#d8d1c8, #505862);
        --demo-secondary: light-dark(#625d56, #d4d8dc);
        --demo-blue: light-dark(#4967b1, #a9bdf2);
        --mode-bg: light-dark(#e8edf9, #1a2028);
        --mode-text: light-dark(#3d4149, #e4e7ed);
        --selected-bg: light-dark(#fff, #364b76);
        --selected-text: light-dark(#0d0a07, #fff);
        --control-bg: light-dark(#fff, #303840);
        --control-text: light-dark(#0d0a07, #f6f2ec);
        --control-border: light-dark(#80776e, #8a929b);
        --control-hover: light-dark(#e8edf9, #364b76);
        --card-bg: light-dark(#fff, #303840);
        --cell-bg: light-dark(#fffdfa, #303840);
        --cell-text: light-dark(#0d0a07, #f6f2ec);
        --cell-label: light-dark(#4a4540, #d4d8dc);
        --track-bg: light-dark(#e5ddd1, #53575b);
        --full-bar: light-dark(#827c75, #b0aaa3);
        --code-bg: light-dark(#0d0a07, #1a1612);
      }
    }
    @supports not (color: light-dark(white, black)) {
      @media (prefers-color-scheme: dark) {
        .slideshare-blog {
          --article-bg: #0d0a07;
          --article-text: #e8e1d9;
          --heading: #f6f2ec;
          --demo-focus: #ff9c70;
          --current-outline: #f6f2ec;
          --link: #ffad86;
          --link-line: #c16a47;
          --ink: #f6f2ec;
          --soft: #c9c0b5;
          --line: #3a342d;
          --focus: #ff9c70;
          --figure-text: #f6f2ec;
          --demo-panel: #242a30;
          --demo-border: #505862;
          --demo-secondary: #d4d8dc;
          --demo-blue: #a9bdf2;
          --mode-bg: #1a2028;
          --mode-text: #e4e7ed;
          --selected-bg: #364b76;
          --selected-text: #fff;
          --control-bg: #303840;
          --control-text: #f6f2ec;
          --control-border: #8a929b;
          --control-hover: #364b76;
          --card-bg: #303840;
          --cell-bg: #303840;
          --cell-text: #f6f2ec;
          --cell-label: #d4d8dc;
          --track-bg: #53575b;
          --full-bar: #b0aaa3;
          --code-bg: #1a1612;
        }
      }
    }
@media (max-width: 480px) { .article-hero .article-meta { flex-wrap: wrap; } }</style>
<noscript><style>.slideshare-blog #layer-toggle, .slideshare-blog #slide-prev, .slideshare-blog #slide-next, .slideshare-blog #slide-reset, .slideshare-blog .hydration-choice, .slideshare-blog #carousel-mode, .slideshare-blog #carousel-fallback, .slideshare-blog #sample-range { display: none; } .slideshare-blog .js-off { display: block; }</style></noscript>
<div class="slideshare-blog"><div class="article">

    <div class="body-copy"><p class="lede">How we use native CSS controls, load slide images as they're needed, and make long decks interactive.</p>
      <nav class="toc" aria-label="In this article"><a href="#controls">Carousel controls</a><a href="#images">Slide image loading</a><a href="#bandwidth">Image sizes and bandwidth</a><a href="#hydration">Selective hydration</a></nav>
      <p>A Slideshare deck can have hundreds of slides, but a reader might only look at the first few. We render every slide on the server, so readers can see the content before the controls hydrate. The tradeoff is that the HTML and DOM grow with the deck.</p><p>A client-only virtual list could keep fewer elements in the DOM, but it would need a separate fallback to make the rest of the deck available without JavaScript. We keep the slide markup and defer work around it.</p><p>The page also has horizontal carousels for related presentations. Their job is smaller: move a row of cards. The browser can handle the scrolling and, where supported, the arrows. The vertical deck has a different job: deciding when to load images and make controls interactive.</p>
      <section id="controls"><h2>Can a carousel work without JavaScript?</h2><p>Start with a row of items that can scroll. Add <code>scroll-snap-type</code>, and the browser can settle the row at a snap point. No JavaScript is needed for that movement.</p><p>In browsers that support <code>::scroll-button()</code>, CSS can also create the previous and next controls. Try switching between native controls and the fallback below.</p>
        <div class="figure carousel-figure"><div class="figure-head"><div><p class="figure-eyebrow">01 / INTERACTIVE EXAMPLE</p><h3>Two ways to move the same row</h3></div><p>Standalone demonstration</p></div><div class="mode-row"><div class="mode-switch" id="carousel-mode" role="group" aria-label="Carousel control mode"><button class="mode-button" id="mode-native" type="button" aria-pressed="false">Native CSS</button><button class="mode-button" id="mode-fallback" type="button" aria-pressed="true">JavaScript fallback</button></div><span id="carousel-mode-status" role="status" class="mode-status">HTML buttons + JavaScript</span></div><div class="demo-strip"><div class="carousel-track" id="carousel-track" tabindex="0" aria-label="Example carousel, scroll horizontally"><div class="carousel-card"><div class="card-cover cover-design" aria-hidden="true"><span></span><span></span><span></span><span></span></div><div class="card-info"><span>VISUAL DESIGN</span><strong>Design systems</strong><small>42 slides</small></div></div><div class="carousel-card"><div class="card-cover cover-web" aria-hidden="true"><span></span><span></span><span></span><span></span></div><div class="card-info"><span>ENGINEERING</span><strong>Building for the web</strong><small>28 slides</small></div></div><div class="carousel-card"><div class="card-cover cover-research" aria-hidden="true"><span></span><span></span><span></span><span></span></div><div class="card-info"><span>RESEARCH</span><strong>Information architecture</strong><small>35 slides</small></div></div><div class="carousel-card"><div class="card-cover cover-product" aria-hidden="true"><span></span><span></span><span></span><span></span></div><div class="card-info"><span>PRODUCT</span><strong>Making things useful</strong><small>24 slides</small></div></div><div class="carousel-card"><div class="card-cover cover-accessibility" aria-hidden="true"><span></span><span></span><span></span><span></span></div><div class="card-info"><span>ACCESSIBILITY</span><strong>Designing for everyone</strong><small>30 slides</small></div></div></div><div class="demo-nav" id="carousel-fallback"><button class="arrow-button" id="carousel-prev" type="button" aria-label="Previous items" title="Previous items">←</button><button class="arrow-button" id="carousel-next" type="button" aria-label="Next items" title="Next items">→</button></div></div><p class="caption">If your browser supports both modes, switch between Native CSS and JavaScript fallback and use the arrows on the same row. The controls change; the row is scrollable in either mode, even without JavaScript. The demo uses simpler scroll handling than the production fallback.</p></div>
        <p>Here's the basic idea. The labels are part of this simplified example; our production component uses styled controls and a separate fallback.</p>
        <pre><code>.track {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: inline mandatory;
}

.track &gt; * { scroll-snap-align: start; }
.track::scroll-button(left) { content: "Previous"; }
.track::scroll-button(right) { content: "Next"; }

@supports selector(::scroll-button(right)) {
  .fallback-buttons { display: none; }
}</code></pre>
        <p>We still ship the fallback. In production, an <a href="https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserver"><code>IntersectionObserver</code></a> tracks the first and last cards, and a <a href="https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver"><code>ResizeObserver</code></a> caches the scrollport width so an arrow click doesn't have to measure it. Neither observer starts when native scroll buttons are supported.</p><p>There's another important boundary: this horizontal carousel appears in related content. The slideshow itself is a separate vertical reader. The embed preview shares the scroll-snap layout but supplies its own controls.</p>
        <h3>What about accessibility?</h3><p>We leave room inside the scrollport for focus outlines and style focus on the CSS-generated arrows directly. The fallback uses labeled HTML buttons. Smooth scrolling is enabled only when the reader hasn't requested reduced motion.</p>
      </section>
      <section id="images"><h2>Loading slide images</h2><p>The vertical reader has a different problem from the carousel. A long deck can contain far more images than someone will actually scroll through, and loading all of them at full resolution would use bandwidth for slides they may never see.</p><p>Each slide can have two image layers: a smaller base and a larger image above it. We render the slide markup on the server. When the first slide has both layers, we mark both eager. We give the larger image high fetch priority and the base image low priority to favor the image we expect to be LCP. The browser decides when requests are actually scheduled.</p><p>Later base images are marked <code>loading="lazy"</code>. For non-bot visits, a larger image's URL starts in <code>data-src</code> instead of <code>src</code>. When a slide crosses the center of the viewport, we assign the larger URL for that slide and the next one so the next image can start loading ahead of the reader. Both are marked lazy; assigning a URL doesn't guarantee an immediate fetch. For these deferred images, the load event reveals the larger layer. The base images are already in the HTML and don't need the promotion code.</p>
        <div class="figure layer-figure"><div class="figure-head"><div><p class="figure-eyebrow">02 / IMAGE LOADING</p><h3>Two image layers</h3></div><p>Illustration, not a network recording</p></div><div class="layer-demo"><div class="mini-slide" id="layer-slide" aria-label="Illustrative slide with a base and a high-resolution layer"><div class="base" aria-hidden="true"><div class="slide-art"><span class="slide-art-kicker">A BETTER WAY TO READ</span><strong>One slide<br>at a time.</strong><span class="slide-art-line"></span><span class="slide-art-line short"></span><span class="slide-art-number">01 / 68</span></div></div><div class="detail-layer" aria-hidden="true"><div class="slide-art"><span class="slide-art-kicker">A BETTER WAY TO READ</span><strong>One slide<br>at a time.</strong><span class="slide-art-line"></span><span class="slide-art-line short"></span><span class="slide-art-number">01 / 68</span></div></div></div><div class="layer-explainer"><span class="layer-step">THE IMAGE STACK</span><p class="layer-label" id="layer-status" aria-live="polite">Base layer visible; high-resolution layer not yet revealed.</p><button class="control" id="layer-toggle" type="button" aria-pressed="false">Show high-resolution layer</button></div></div><p class="caption">Reveal the high-resolution layer to compare the two views. The demo swaps layers without making a network request.</p><noscript><p class="caption js-off">The interactive layer view requires JavaScript; the article describes both layers above.</p></noscript></div>
        <pre><code>function promote(image) {
  if (!image.src &amp;&amp; image.dataset.src) {
    image.addEventListener("load", () =&gt; {
      image.setAttribute("data-loaded", "")
    }, { once: true })
    image.src = image.dataset.src
  }
}</code></pre><p class="subtle">A shortened example of the promotion step. The deck calls it for the current and next slide.</p>
        <div class="figure deck-figure"><div class="figure-head"><div><p class="figure-eyebrow">03 / READER POSITION</p><h3>Move through a deck</h3></div><p>Ten slides shown as a simplified model</p></div><div class="deck-toolbar"><p class="deck-title">A longer presentation <span>10 slides</span></p><div class="controls deck-controls"><button class="arrow-button" id="slide-prev" type="button" aria-label="Previous slide" title="Previous slide">←</button><button class="arrow-button" id="slide-next" type="button" aria-label="Next slide" title="Next slide">→</button><button class="arrow-button reset-button" id="slide-reset" type="button" aria-label="Reset deck" title="Reset deck">↻</button></div></div><div class="rail-board" id="rail-board" aria-label="Illustrative slide positions"><div class="rail-cell assigned current" aria-label="Slide 1, current, high-resolution URL assigned">01</div><div class="rail-cell assigned" aria-label="Slide 2, high-resolution URL assigned">02</div><div class="rail-cell" aria-label="Slide 3">03</div><div class="rail-cell" aria-label="Slide 4">04</div><div class="rail-cell" aria-label="Slide 5">05</div><div class="rail-cell" aria-label="Slide 6">06</div><div class="rail-cell" aria-label="Slide 7">07</div><div class="rail-cell" aria-label="Slide 8">08</div><div class="rail-cell" aria-label="Slide 9">09</div><div class="rail-cell" aria-label="Slide 10">10</div></div><div class="legend"><span>Other slides</span><span class="assigned">High-resolution URL assigned</span><span class="current">Current slide</span></div><p class="progress-label" id="rail-status" role="status">Slide 1 is current. The first slide is eager; the next can be promoted when the current slide is observed.</p><p class="caption">Move forward through the deck, then back. The current slide changes, but URLs assigned earlier stay in place. The demo tracks assignments, not downloads or cache hits.</p><noscript><p class="caption js-off">When a reader reaches a slide, the current and next high-resolution URLs can be assigned; earlier assignments remain.</p></noscript></div>
        <p>Our resolver asks for a base width of 320 pixels and a larger width of 2048 pixels. It chooses from the variants actually available for a slide, so those targets aren't guarantees about every returned image. Off-screen slides use <a href="https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/content-visibility"><code>content-visibility: auto</code></a> so the browser can skip rendering work without us removing slide elements or sending less HTML.</p>
      </section>
      <section id="bandwidth"><h2>How much image data are we talking about?</h2><p>Let's make that concrete. We requested both variants for the first five slides of <a href="https://www.slideshare.net/slideshow/design-systems-in-organisations-243483739/243483739">one public 68-slide deck</a>. The server returned WebP for each request.</p><div class="figure"><div class="figure-head"><h3>Five slides, two sizes</h3><p>Actual image responses, December 7, 2026</p></div><table class="sample-table"><thead><tr><th scope="col">Slide</th><th scope="col">320px</th><th scope="col">2048px</th></tr></thead><tbody><tr><td>1</td><td>4.8 KB</td><td>36.2 KB</td></tr><tr><td>2</td><td>6.1 KB</td><td>71.0 KB</td></tr><tr><td>3</td><td>3.1 KB</td><td>33.2 KB</td></tr><tr><td>4</td><td>2.4 KB</td><td>17.2 KB</td></tr><tr><td>5</td><td>9.7 KB</td><td>55.4 KB</td></tr><tr><th scope="row">Total</th><td>26.1 KB</td><td>213.0 KB</td></tr></tbody></table><p class="caption">These are full response-body sizes for one deck, not a traffic sample. The variants use different quality settings; content and negotiated format affect the result.</p></div><p>In this small sample, the larger files total about <strong>eight times</strong> the bytes of the smaller ones. That's why postponing large images matters when a reader doesn't reach the end of a deck.</p><p>Use the slider to pick where a reader stops. The bars compare the file sizes for that visit, including one slide ahead, with all five larger images. Moving back models a shorter visit; it doesn't undo a request.</p><div class="figure"><div class="figure-head"><h3>Follow a reader through five slides</h3><p>Illustrative comparison using the measured files</p></div><div class="sample-label"><label for="sample-range">Last slide reached</label><output id="sample-position" for="sample-range">1 of 5</output></div><input class="sample-range" id="sample-range" type="range" min="1" max="5" value="1" step="1"><div class="sample-row"><span>Current + next</span><div class="sample-track"><span class="sample-bar" id="sample-current-bar" style="width:50.36%"></span></div><strong class="sample-value" id="sample-current">107.3 KB</strong></div><div class="sample-row"><span>All five</span><div class="sample-track"><span class="sample-bar full" style="width:100%"></span></div><strong class="sample-value">213.0 KB</strong></div><p class="progress-label" id="sample-status" role="status">Slides 1 and 2: 107.3 KB of large-image file sizes.</p><p class="caption">This adds full file sizes for sequentially visited slides plus one ahead. It is not a network recording: lazy-loading thresholds, cache hits, headers, interrupted loads, and base-image bytes are excluded. Assigning a URL does not guarantee a download.</p><noscript><p class="caption js-off">If a reader reaches only slide 1, the model assigns the larger images for slides 1 and 2, totaling 107.3 KB in this sample.</p></noscript></div><p>This comparison shows the opportunity, not measured Fastly savings. To put a production number on it, we'd need traffic and cache data that separates comparable reader journeys.</p>
      </section>
      <section id="hydration"><h2>What if the reader taps before the page is ready?</h2><p>Server-rendered markup lets the browser display slide content before its interactive code is ready. On a long deck, waiting for unrelated controls to hydrate can delay an early interaction.</p><p>We wrap each slide in a visible React <a href="https://react.dev/reference/react/Activity#speeding-up-interactions-during-page-load"><code>Activity</code></a> boundary. The slide stays in the server-rendered page, while React can use the boundaries as smaller units for selective hydration. A control the reader uses can be prioritized without requiring the rest of the deck to become interactive first. Some shared deck behavior remains outside those boundaries.</p>
        <pre><code>{slides.map((slide) =&gt; (
  &lt;Activity key={slide.id}&gt;
    &lt;SlideImage slide={slide}&gt;
      &lt;SlideActions slide={slide} /&gt;
    &lt;/SlideImage&gt;
  &lt;/Activity&gt;
))}</code></pre><p class="subtle">Simplified structure; the real slide also receives image data and other controls.</p>
        <div class="figure hydration-figure"><div class="figure-head"><div><p class="figure-eyebrow">04 / SELECTIVE HYDRATION</p><h3>Visible is not the same as interactive</h3></div><p>Conceptual simulation, not a React trace</p></div><div class="hydration-grid" id="hydration-grid" role="group" aria-label="Choose a slide to interact with"><button class="hydration-cell hydration-choice" type="button" data-slide="1" aria-pressed="false"><span>01</span><strong>Slide 1</strong><small>HTML visible</small></button><button class="hydration-cell hydration-choice" type="button" data-slide="2" aria-pressed="false"><span>02</span><strong>Slide 2</strong><small>HTML visible</small></button><button class="hydration-cell hydration-choice" type="button" data-slide="3" aria-pressed="false"><span>03</span><strong>Slide 3</strong><small>HTML visible</small></button><button class="hydration-cell hydration-choice" type="button" data-slide="4" aria-pressed="false"><span>04</span><strong>Slide 4</strong><small>HTML visible</small></button></div><p class="progress-label" id="hydration-status" role="status">Each slide has its own boundary. The shared deck is a separate dependency.</p><p class="caption">Select a slide to simulate a tap before hydration finishes. The highlight shows which boundary React can prioritize, not when it finishes or what else is running.</p></div>
        <p>The <code>Activity</code> boundaries give React smaller units to hydrate. We also changed how the controls are wired up: share and guest save render as server markup and use shared handlers on the deck. Download and signed-in save still have their own client behavior. We took out repeated client logic, but we still send markup for each slide's controls.</p>
        <p>After the handler change, median gzipped desktop HTML went from 83.3 KB to 88.6 KB across five local production-build runs on one 116-slide deck.</p>
        <div class="measure"><p>We tested these optimizations on a deck with over 100 slides, nearly eight times the average deck size of 15 slides. Starting with a larger deck helped us focus on costs that grow with each slide.</p></div>
      </section>
      <section id="tradeoffs"><h2>Putting it together</h2><p>The browser can display the server-rendered slides while a high-resolution image is loading and React is still hydrating controls. These pieces don't all have to finish at the same time.</p><div class="figure"><div class="figure-head"><h3>Three lanes of work</h3><p>They can overlap</p></div><div class="lane"><strong>Content:</strong> server-rendered slide markup becomes visible.</div><div class="lane"><strong>Images:</strong> the first high-resolution image is prioritized; later URLs are promoted near the reader.</div><div class="lane"><strong>Interaction:</strong> React hydrates boundaries, and shared deck behavior supports controls.</div></div><p>We keep the full deck in the HTML. What can wait are the larger images below the fold. And when a reader taps early, React has a smaller piece of the page it can prioritize.</p></section>

    </div>
  </div></div>
<script>
    (() => {
      const article = document.getElementById('article') || document.querySelector('.slideshare-blog .article');
      const find = (id) => article.querySelector(`#${id}`);
      const layer = find('layer-slide');
      const layerToggle = find('layer-toggle');
      const layerStatus = find('layer-status');
      layerToggle.addEventListener('click', () => {
        const ready = layer.classList.toggle('is-ready');
        layerToggle.setAttribute('aria-pressed', String(ready));
        layerToggle.textContent = ready ? 'Show base layer' : 'Show high-resolution layer';
        layerStatus.textContent = ready ? 'High-resolution layer revealed.' : 'Base layer visible; high-resolution layer not yet revealed.';
      });
      const board = find('rail-board');
      const status = find('rail-status');
      const previous = find('slide-prev');
      const next = find('slide-next');
      const reset = find('slide-reset');
      let current = 0;
      let assigned = new Set([0, 1]);
      function updateDeck() {
        assigned.add(current);
        if (current < 9) assigned.add(current + 1);
        Array.from(board.children).forEach((cell, index) => {
          cell.classList.toggle('assigned', assigned.has(index));
          cell.classList.toggle('current', index === current);
          cell.setAttribute('aria-label', `Slide ${index + 1}${index === current ? ', current' : ''}${assigned.has(index) ? ', high-resolution URL assigned' : ''}`);
        });
        previous.disabled = current === 0;
        next.disabled = current === 9;
        const following = current < 9 ? ` Slides ${current + 1} and ${current + 2} are current and next.` : ' This is the last slide.';
        status.textContent = `Slide ${current + 1} is current.${following} ${assigned.size} of 10 high-resolution URLs have been assigned in this model.`;
      }
      previous.addEventListener('click', () => { current = Math.max(0, current - 1); updateDeck(); });
      next.addEventListener('click', () => { current = Math.min(9, current + 1); updateDeck(); });
      reset.addEventListener('click', () => { current = 0; assigned = new Set([0, 1]); updateDeck(); });
      updateDeck();
      const sampleSizes = [36234, 71038, 33174, 17180, 55388];
      const sampleTotal = sampleSizes.reduce((sum, size) => sum + size, 0);
      const sampleRange = find('sample-range');
      function updateSample() {
        const visited = Number(sampleRange.value);
        const assignedCount = Math.min(sampleSizes.length, visited + 1);
        const bytes = sampleSizes.slice(0, assignedCount).reduce((sum, size) => sum + size, 0);
        const formatted = `${(bytes / 1000).toFixed(1)} KB`;
        find('sample-position').textContent = `${visited} of 5`;
        find('sample-current').textContent = formatted;
        find('sample-current-bar').style.width = `${bytes / sampleTotal * 100}%`;
        find('sample-status').textContent = `Slides 1 through ${assignedCount}: ${formatted} of large-image file sizes.`;
      }
      sampleRange.addEventListener('input', updateSample);
      updateSample();
      const hydrationCells = article.querySelectorAll('.hydration-cell');
      const hydrationStatus = find('hydration-status');
      hydrationCells.forEach((button) => {
        button.addEventListener('click', () => {
          const chosen = Number(button.dataset.slide);
          hydrationCells.forEach((cell, index) => {
            const selected = index + 1 === chosen;
            cell.classList.toggle('active', selected);
            cell.setAttribute('aria-pressed', String(selected));
            cell.querySelector('small').textContent = selected ? 'Priority target' : 'HTML visible';
          });
          hydrationStatus.textContent = `Slide ${chosen} is the illustrative priority target. Other work and shared deck dependencies can still run.`;
        });
      });
      const track = find('carousel-track');
      const nativeMode = find('mode-native');
      const fallbackMode = find('mode-fallback');
      const modeStatus = find('carousel-mode-status');
      const fallback = find('carousel-fallback');
      const carouselPrevious = find('carousel-prev');
      const carouselNext = find('carousel-next');
      if (!CSS.supports('selector(::scroll-button(right))')) {
        nativeMode.disabled = true;
        modeStatus.textContent = 'Native scroll buttons are not supported in this browser; the fallback is active.';
      }
      function setCarouselMode(native) {
        track.classList.toggle('native', native);
        fallback.hidden = native;
        nativeMode.setAttribute('aria-pressed', String(native));
        fallbackMode.setAttribute('aria-pressed', String(!native));
        modeStatus.textContent = native ? 'CSS-generated scroll buttons' : 'HTML buttons + JavaScript';
      }
      function updateCarouselNavigation() {
        carouselPrevious.disabled = track.scrollLeft <= 1;
        carouselNext.disabled = track.scrollLeft + track.clientWidth >= track.scrollWidth - 1;
      }
      nativeMode.addEventListener('click', () => setCarouselMode(true));
      fallbackMode.addEventListener('click', () => setCarouselMode(false));
      carouselPrevious.addEventListener('click', () => track.scrollBy({ left: -track.clientWidth, behavior: 'auto' }));
      carouselNext.addEventListener('click', () => track.scrollBy({ left: track.clientWidth, behavior: 'auto' }));
      track.addEventListener('scroll', updateCarouselNavigation, { passive: true });
      window.addEventListener('resize', updateCarouselNavigation);
      updateCarouselNavigation();
    })();
  </script>
