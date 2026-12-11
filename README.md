<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NOGIZAKA46 LIVE HUB | ARENA COUNTDOWN</title>
  <style>
    :root {
      --arena-bg: #070511;
      --arena-panel: rgba(20, 12, 40, 0.88);
      --ink-main: #fbf9ff;
      --ink-sub: #d2c2f5;
      --nogi-purple: #8a2be2;
      --nogi-deep: #5a189a;
      --nogi-light: #c77dff;
      --nogi-soft: #e0aaff;
      --border: rgba(199, 125, 255, 0.28);
      --radius-xl: 26px;
      --radius-lg: 18px;
      --radius-md: 12px;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", "Meiryo", sans-serif;
      color: var(--ink-main);
      line-height: 1.65;
      background-color: var(--arena-bg);
      background-image:
        radial-gradient(circle at 22% 6%, rgba(138, 43, 226, 0.42), transparent 44%),
        radial-gradient(circle at 78% 10%, rgba(199, 125, 255, 0.26), transparent 42%),
        radial-gradient(circle at 50% 96%, rgba(90, 24, 154, 0.34), transparent 58%),
        linear-gradient(180deg, #070511 0%, #0e0720 55%, #06040e 100%);
      overflow-x: hidden;
    }

    .stage-beams {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      opacity: 0.6;
      background:
        conic-gradient(from 165deg at 18% -8%, transparent 0deg, rgba(138, 43, 226, 0.26) 18deg, transparent 36deg),
        conic-gradient(from 195deg at 50% -10%, transparent 0deg, rgba(224, 170, 255, 0.14) 14deg, transparent 28deg),
        conic-gradient(from 225deg at 82% -8%, transparent 0deg, rgba(199, 125, 255, 0.24) 18deg, transparent 36deg);
    }

    .topbar {
      position: sticky;
      top: 0;
      z-index: 60;
      backdrop-filter: blur(16px);
      background: rgba(7, 5, 17, 0.86);
      border-bottom: 1px solid var(--border);
    }
    .topbar-inner {
      max-width: 1040px;
      margin: 0 auto;
      padding: 12px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
    }
    .brand {
      font-weight: 900;
      letter-spacing: 0.14em;
      font-size: 0.94rem;
      display: flex;
      align-items: center;
      gap: 9px;
      text-shadow: 0 0 18px rgba(199, 125, 255, 0.7);
    }
    .brand-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--nogi-soft), var(--nogi-purple));
      box-shadow: 0 0 14px var(--nogi-light);
    }
    .nav { display: flex; gap: 4px; flex-wrap: wrap; }
    .nav a {
      color: var(--ink-sub);
      text-decoration: none;
      font-size: 0.84rem;
      padding: 6px 12px;
      border-radius: 999px;
      transition: 0.18s ease;
    }
    .nav a:hover {
      color: #fff;
      background: rgba(138, 43, 226, 0.3);
    }

    .stage-wrap {
      position: relative;
      z-index: 1;
      max-width: 1040px;
      margin: 26px auto 80px;
      padding: 0 20px;
      display: grid;
      gap: 22px;
    }

    .hero {
      position: relative;
      overflow: hidden;
      border-radius: var(--radius-xl);
      padding: 38px 28px 30px;
      border: 1px solid rgba(199, 125, 255, 0.42);
      background:
        radial-gradient(circle at 50% 0%, rgba(138, 43, 226, 0.36), transparent 56%),
        linear-gradient(160deg, rgba(33, 14, 68, 0.96), rgba(11, 7, 26, 0.98));
      box-shadow:
        0 0 0 1px rgba(224, 170, 255, 0.18) inset,
        0 28px 80px rgba(0, 0, 0, 0.68),
        0 0 54px rgba(138, 43, 226, 0.28);
    }

    .hero-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 16px;
    }
    .pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 800;
      letter-spacing: 0.12em;
      background: rgba(138, 43, 226, 0.18);
      border: 1px solid rgba(224, 170, 255, 0.32);
    }
    .pill-live::before {
      content: "";
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--nogi-soft);
      box-shadow: 0 0 12px var(--nogi-light);
      animation: pulse 1.6s infinite ease-in-out;
    }
    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(0.75); }
    }

    .hero h1 {
      margin: 0;
      font-size: clamp(1.85rem, 4.5vw, 3rem);
      line-height: 1.15;
      text-shadow: 0 0 28px rgba(199, 125, 255, 0.45);
    }
    .hero-lead {
      margin: 10px 0 20px;
      color: var(--ink-sub);
      font-size: 0.96rem;
    }
    .tag-venue { color: #e9c4ff; font-weight: 700; }
    .tag-stream { color: #ffffff; font-weight: 700; }

    .selector-row {
      display: grid;
      grid-template-columns: minmax(200px, 280px) minmax(220px, 1fr) auto;
      gap: 12px;
      margin-bottom: 22px;
      align-items: center;
    }
    select, input[type="text"], input[type="search"], input[type="datetime-local"] {
      width: 100%;
      padding: 12px 14px;
      border-radius: var(--radius-md);
      border: 1px solid rgba(199, 125, 255, 0.55);
      background: rgba(8, 5, 18, 0.92);
      color: #fff;
      font-size: 0.94rem;
    }
    .status-chip {
      padding: 11px 16px;
      border-radius: var(--radius-md);
      background: rgba(138, 43, 226, 0.22);
      border: 1px solid var(--border);
      font-size: 0.86rem;
      color: #f8f0ff;
      white-space: nowrap;
    }

    .countdown-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px;
    }
    .time-box {
      position: relative;
      overflow: hidden;
      border-radius: var(--radius-lg);
      padding: 20px 12px 16px;
      text-align: center;
      background:
        repeating-linear-gradient(
          0deg,
          rgba(224, 170, 255, 0.035) 0px,
          rgba(224, 170, 255, 0.035) 1px,
          transparent 1px,
          transparent 4px
        ),
        rgba(7, 4, 18, 0.9);
      border: 1px solid rgba(199, 125, 255, 0.42);
      box-shadow: 0 0 26px rgba(138, 43, 226, 0.25) inset;
    }
    .time-box::before {
      content: "";
      position: absolute;
      inset: 0 0 auto 0;
      height: 3px;
      background: linear-gradient(90deg, var(--nogi-deep), var(--nogi-purple), var(--nogi-soft));
    }
    .time-num {
      font-size: clamp(2.1rem, 5.2vw, 3.3rem);
      font-weight: 900;
      line-height: 1.05;
      font-variant-numeric: tabular-nums;
      color: #fff;
      text-shadow: 0 0 18px rgba(199, 125, 255, 0.55), 0 0 36px rgba(138, 43, 226, 0.42);
    }
    .time-unit {
      margin-top: 7px;
      font-size: 0.74rem;
      letter-spacing: 0.2em;
      color: var(--ink-sub);
      font-weight: 800;
    }

    .arena-banner {
      position: relative;
      margin-top: 24px;
      height: 152px;
      border-radius: var(--radius-lg);
      overflow: hidden;
      border: 1px solid var(--border);
      background:
        radial-gradient(circle at 50% 120%, rgba(138, 43, 226, 0.75), rgba(199, 125, 255, 0.24) 45%, #070511 78%);
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      padding: 18px 20px;
      gap: 12px;
      flex-wrap: wrap;
    }
    .penlight-sea {
      position: absolute;
      inset: auto 0 0 0;
      height: 62px;
      background-image:
        radial-gradient(2.2px 2.2px at 8% 70%, #f3d9ff 99%, transparent),
        radial-gradient(2.6px 2.6px at 16% 45%, #c77dff 99%, transparent),
        radial-gradient(2px 2px at 24% 80%, #ffffff 99%, transparent),
        radial-gradient(2.6px 2.6px at 33% 52%, #9d4edd 99%, transparent),
        radial-gradient(2.2px 2.2px at 42% 72%, #e0aaff 99%, transparent),
        radial-gradient(2.6px 2.6px at 51% 40%, #c77dff 99%, transparent),
        radial-gradient(2.2px 2.2px at 60% 78%, #8a2be2 99%, transparent),
        radial-gradient(2.5px 2.5px at 69% 50%, #ffffff 99%, transparent),
        radial-gradient(2.2px 2.2px at 78% 74%, #d8b4fe 99%, transparent),
        radial-gradient(2.6px 2.6px at 87% 46%, #a855f7 99%, transparent),
        radial-gradient(2px 2px at 94% 76%, #e0aaff 99%, transparent);
      background-size: 240px 62px;
      background-repeat: repeat-x;
      opacity: 0.95;
      pointer-events: none;
    }
    .banner-title {
      position: relative;
      z-index: 1;
      font-size: clamp(1.15rem, 2.8vw, 1.75rem);
      font-weight: 900;
      letter-spacing: 0.14em;
    }
    .banner-sub {
      position: relative;
      z-index: 1;
      font-size: 0.82rem;
      color: var(--ink-sub);
      margin-top: 2px;
    }
    .banner-clock {
      position: relative;
      z-index: 1;
      font-size: 0.82rem;
      padding: 7px 13px;
      border-radius: 999px;
      background: rgba(7, 5, 17, 0.76);
      border: 1px solid var(--border);
    }

    .section {
      background: var(--arena-panel);
      border: 1px solid var(--border);
      border-radius: var(--radius-xl);
      padding: 26px;
      backdrop-filter: blur(12px);
      box-shadow: 0 18px 46px rgba(0, 0, 0, 0.45);
    }
    .section-head {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 16px;
    }
    .section h2 {
      margin: 0;
      font-size: 1.24rem;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .section h2::before {
      content: "";
      width: 6px;
      height: 22px;
      border-radius: 999px;
      background: linear-gradient(180deg, var(--nogi-soft), var(--nogi-purple));
    }
    .note { font-size: 0.84rem; color: var(--ink-sub); }

    .search-bar {
      display: grid;
      grid-template-columns: 1fr 1fr minmax(160px, 190px) auto auto;
      gap: 10px;
      margin-bottom: 10px;
      align-items: center;
    }
    .vote-search-bar {
      display: grid;
      grid-template-columns: 1fr auto auto;
      gap: 10px;
      margin-bottom: 14px;
      align-items: center;
    }
    .venue-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 14px;
    }
    .chip-btn {
      padding: 5px 11px;
      font-size: 0.78rem;
      border-radius: 999px;
      background: rgba(138, 43, 226, 0.16);
      color: var(--ink-sub);
      border: 1px solid rgba(224, 170, 255, 0.25);
    }
    .chip-btn:hover, .chip-btn.active {
      color: #fff;
      background: rgba(138, 43, 226, 0.48);
      border-color: var(--nogi-soft);
    }

    .add-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)) auto;
      gap: 10px;
      margin-bottom: 16px;
      align-items: center;
    }

    .table-wrap { overflow-x: auto; max-height: 480px; overflow-y: auto; }
    .vote-wrap { overflow-x: auto; max-height: 520px; overflow-y: auto; }
    table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 0.94rem; }
    th, td { padding: 12px 14px; border-bottom: 1px solid rgba(224, 170, 255, 0.12); text-align: left; }
    th {
      position: sticky;
      top: 0;
      background: #1d103b;
      color: #f6ecff;
      font-size: 0.83rem;
      letter-spacing: 0.05em;
      z-index: 2;
    }
    tbody tr:hover td { background: rgba(199, 125, 255, 0.07); }
    .venue-badge {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      background: rgba(199, 125, 255, 0.16);
      border: 1px solid rgba(224, 170, 255, 0.3);
      color: #f4e6ff;
    }
    .status-tag {
      display: inline-block;
      margin-left: 8px;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
    }
    .status-tag.past { background: rgba(255, 255, 255, 0.1); color: #b8a8dc; }
    .status-tag.upcoming { background: rgba(138, 43, 226, 0.32); color: #f5e6ff; border: 1px solid rgba(224, 170, 255, 0.35); }
    .btn-del {
      padding: 5px 10px;
      font-size: 0.78rem;
      background: rgba(255, 255, 255, 0.05);
      color: #d2c2f5;
      border: 1px solid rgba(224, 170, 255, 0.24);
      border-radius: 8px;
    }
    .btn-del:hover { color: #fff; border-color: var(--nogi-soft); }

    .swatch {
      display: inline-block;
      width: 16px;
      height: 16px;
      border-radius: 5px;
      vertical-align: -3px;
      margin-right: 8px;
      border: 1px solid rgba(255, 255, 255, 0.5);
      box-shadow: 0 0 10px rgba(199, 125, 255, 0.32);
    }

    button { font: inherit; cursor: pointer; border-radius: var(--radius-md); transition: transform 0.12s ease; }
    button:active { transform: scale(0.97); }
    .btn-vote {
      border: 1px solid rgba(224, 170, 255, 0.35);
      color: #fff;
      font-weight: 700;
      padding: 10px 16px;
      background: linear-gradient(135deg, var(--nogi-deep), var(--nogi-purple), var(--nogi-light));
      box-shadow: 0 6px 20px rgba(138, 43, 226, 0.34);
    }
    .btn-ghost {
      background: rgba(255, 255, 255, 0.06);
      color: var(--ink-sub);
      border: 1px solid var(--border);
      padding: 10px 14px;
      font-weight: 600;
    }
    .bar-row { margin-bottom: 10px; }
    .bar-meta { display: flex; justify-content: space-between; font-size: 0.92rem; font-weight: 600; margin-bottom: 5px; }
    .bar-track { height: 11px; border-radius: 999px; background: rgba(255, 255, 255, 0.1); overflow: hidden; }
    .bar-fill {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      background: linear-gradient(90deg, var(--nogi-deep), var(--nogi-purple), var(--nogi-soft));
      transition: width 0.28s ease;
    }

    .progress-head { display: flex; justify-content: space-between; margin-bottom: 8px; font-size: 0.92rem; font-weight: 700; }
    .checklist {
      list-style: none;
      padding: 0;
      margin: 16px 0 0;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 10px;
    }
    .checklist li {
      border: 1px solid rgba(224, 170, 255, 0.16);
      border-radius: var(--radius-md);
      padding: 12px 14px;
      display: flex;
      align-items: center;
      gap: 10px;
      background: rgba(138, 43, 226, 0.08);
    }
    .checklist label.done { text-decoration: line-through; color: #9a88c4; }

    .link-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 12px;
    }
    .link-card {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 18px;
      border-radius: var(--radius-lg);
      border: 1px solid var(--border);
      text-decoration: none;
      color: var(--ink-main);
      font-weight: 700;
      background: rgba(138, 43, 226, 0.1);
      transition: transform 0.15s ease, border-color 0.15s ease;
    }
    .link-card:hover { transform: translateY(-2px); border-color: var(--nogi-soft); }

    @media (max-width: 860px) {
      .search-bar, .vote-search-bar { grid-template-columns: 1fr; }
    }
    @media (max-width: 780px) {
      .selector-row, .add-grid { grid-template-columns: 1fr; }
    }
    @media (max-width: 680px) {
      .countdown-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .hero { padding: 28px 18px 22px; }
      .section { padding: 20px 16px; }
    }
    @media (prefers-reduced-motion: reduce) {
      .pill-live::before, .bar-fill, .link-card, button { animation: none; transition: none; }
    }
  </style>
</head>
<body>
  <div class="stage-beams" aria-hidden="true"></div>

  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand"><span class="brand-dot"></span>NOGIZAKA46</div>
      <nav class="nav">
        <a href="#sec-countdown">COUNTDOWN</a>
        <a href="#sec-schedule">SCHEDLE</a>
        <a href="#sec-penlight">PENLIGHT</a>
        <a href="#sec-vote">VOTE</a>
        <a href="#sec-check">ITEMS</a>
        <a href="#sec-links">LINKS</a>
      </nav>
    </div>
  </header>

  <div class="stage-wrap">
    <section class="hero" id="sec-countdown">
      <div class="hero-top">
        <span class="pill" id="venuePill">ALL VENUES · ARENA STAGE</span>
        <span class="pill pill-live" id="liveBadge">AUTO SYNC</span>
      </div>
      <h1>NEXT LIVE</h1>
      <p class="hero-lead">
        歴代ライブ会場から絞り込み＆次公演へ自動更新中（<span class="tag-venue">現地参戦</span> / <span class="tag-stream">配信視聴</span>）
      </p>

      <div class="selector-row">
        <select id="venueFilter" aria-label="会場フィルター"></select>
        <select id="targetSelect" aria-label="対象公演"></select>
        <div class="status-chip" id="statusText">同期中...</div>
      </div>

      <div class="countdown-grid" aria-live="polite">
        <div class="time-box"><div class="time-num" id="cdDays">00</div><div class="time-unit">DAYS</div></div>
        <div class="time-box"><div class="time-num" id="cdHours">00</div><div class="time-unit">HOURS</div></div>
        <div class="time-box"><div class="time-num" id="cdMins">00</div><div class="time-unit">MINUTES</div></div>
        <div class="time-box"><div class="time-num" id="cdSecs">00</div><div class="time-unit">SECONDS</div></div>
      </div>

      <div class="arena-banner">
        <div>
          <div class="banner-title" id="bannerTitle">MAIN STAGE &amp; PENLIGHT SEA</div>
          <div class="banner-sub" id="bannerSub">MULTI-VENUE COUNTDOWN · UNDER VOTE · PACKING CHECKLIST</div>
        </div>
        <div class="banner-clock" id="targetClock">目標時刻: --</div>
        <div class="penlight-sea" aria-hidden="true"></div>
      </div>
    </section>

    <section class="section" id="sec-schedule">
      <div class="section-head">
        <h2>会場検索・歴代ライブアーカイブ</h2>
        <span class="note" id="venueCountNote">集計中...</span>
      </div>

      <div class="search-bar">
        <input type="search" id="venueSearchInput" placeholder="会場名で検索（例：武道館、神宮、ドーム、幕張）" aria-label="会場名で検索" />
        <input type="search" id="liveSearchInput" placeholder="公演名・年・メモで検索（例：BIRTHDAY、アンダー、2026）" aria-label="公演キーワード検索" />
        <select id="timeFilter" aria-label="期間フィルター">
          <option value="ALL">すべて（予定＋過去）</option>
          <option value="UPCOMING">今後の予定のみ</option>
          <option value="PAST">過去のライブのみ</option>
        </select>
        <button type="button" class="btn-ghost" id="restoreDefaultsBtn">初期予定を補完</button>
        <button type="button" class="btn-ghost" id="clearSearchBtn">検索クリア</button>
      </div>

      <div class="venue-chips" id="venueChips" aria-label="よく使う会場クイック検索"></div>

      <form class="add-grid" id="addEventForm">
        <input type="text" id="newTitle" placeholder="公演名（例：全国ツアー初日）" required />
        <input type="text" id="newVenue" list="venueSuggestions" placeholder="会場名（候補から選択可）" required />
        <datalist id="venueSuggestions"></datalist>
        <input type="datetime-local" id="newTime" required />
        <input type="text" id="newMemo" placeholder="メモ（任意）" />
        <button type="submit" class="btn-vote">公演を追加</button>
      </form>

      <div class="table-wrap">
        <table>
          <thead><tr><th>日程</th><th>公演名</th><th>会場</th><th>メモ</th><th>操作</th></tr></thead>
          <tbody id="scheduleBody"></tbody>
        </table>
      </div>
    </section>

    <section class="section" id="sec-penlight">
      <div class="section-head">
        <h2>ペンライトカラー早見表</h2>
      </div>
      <div class="vote-search-bar" style="grid-template-columns:1fr minmax(170px,210px);margin-bottom:14px;">
        <input type="search" id="memberSearchInput" placeholder="メンバー名・期生・色で検索（例：長嶋凛桜、5期、ピンク、ターコイズ）" aria-label="メンバーペンライトカラー検索" />
        <select id="genFilter" aria-label="期生フィルター">
          <option value="ALL">現役すべて（3〜6期）</option>
          <option value="6期生">6期生</option>
          <option value="5期生">5期生</option>
          <option value="4期生">4期生</option>
          <option value="3期生">3期生</option>
        </select>
      </div>

      <div class="table-wrap" style="max-height:520px;">
        <table>
          <thead><tr><th>期生</th><th>メンバー</th><th>左×右（メンカラ）</th><th>カラー表示</th></tr></thead>
          <tbody id="memberColorBody"></tbody>
        </table>
      </div>
    </section>

    <section class="section" id="sec-vote">
      <div class="section-head">
        <h2>アンダー楽曲 投票（歴代順）</h2>
        <span class="note" id="voteSummaryNote">ブラウザに自動保存</span>
      </div>
      <div class="vote-search-bar">
        <input type="search" id="songSearchInput" placeholder="曲名・番号で絞り込み（例：日常、滑走路、錆びたコンパス、編集）" aria-label="アンダー楽曲検索" />
        <button type="button" class="btn-ghost" id="toggleVoteSortBtn">並び順：曲順</button>
        <button type="button" class="btn-ghost" id="resetVoteBtn">投票リセット</button>
      </div>
      <div class="vote-wrap">
        <div id="voteResults"></div>
      </div>
    </section>

    <section class="section" id="sec-check">
      <div class="section-head">
        <h2>持ち物チェックリスト</h2>
        <div style="display:flex;gap:8px;flex-wrap:wrap;">
          <input type="text" id="newItemInput" placeholder="持ち物を追加..." style="width:180px;padding:8px 12px;" />
          <button type="button" class="btn-vote" id="addItemBtn" style="padding:8px 14px;">追加</button>
          <button type="button" class="btn-ghost" id="resetChecks">リセット</button>
        </div>
      </div>
      <div class="progress-head"><span id="checkCount">達成率: 0%</span></div>
      <div class="bar-track"><div class="bar-fill" id="checkBar"></div></div>
      <ul class="checklist" id="checklist"></ul>
    </section>

    <section class="section" id="sec-links">
      <div class="section-head">
        <h2>外部リンク</h2>
        <span class="note">公式情報</span>
      </div>
      <div class="link-grid">
        <a class="link-card" href="https://www.nogizaka46.com/" target="_blank" rel="noopener">
          <span>乃木坂46 公式サイト</span><span>↗</span>
        </a>
        <a class="link-card" href="https://www.nipponbudokan.or.jp/" target="_blank" rel="noopener">
          <span>日本武道館 公式サイト</span><span>↗</span>
        </a>
        <a class="link-card" href="https://www.softbankhawks.co.jp/stadium/" target="_blank" rel="noopener">
          <span>みずほPayPayドーム福岡</span><span>↗</span>
        </a>
      </div>
    </section>
  </div>

  <script>
    window.addEventListener("DOMContentLoaded", () => {
      const QUICK_VENUES = [
        "日本武道館", "明治神宮野球場", "東京ドーム", "みずほPayPayドーム福岡",
        "さいたまスーパーアリーナ", "大阪城ホール", "幕張メッセ 幕張イベントホール"
      ];

      const ALL_KNOWN_VENUES = [
        ...QUICK_VENUES,
        "秩父宮ラグビー場", "日産スタジアム", "味の素スタジアム", "ベルーナドーム",
        "福岡ヤフオク!ドーム", "福岡国際センター", "マリンメッセ福岡", "Zepp Fukuoka",
        "京セラドーム大阪", "ヤンマースタジアム長居", "Asueアリーナ大阪", "グランキューブ大阪", "Zepp Namba", "Zepp Osaka Bayside",
        "バンテリンドームナゴヤ", "ナゴヤドーム", "日本ガイシホール", "名古屋国際会議場 センチュリーホール", "Zepp Nagoya",
        "横浜アリーナ", "ぴあアリーナMM", "KT Zepp Yokohama", "有明アリーナ", "東京ガーデンシアター", "TOKYO DOME CITY HALL",
        "国立代々木競技場第一体育館", "東京体育館", "武蔵野の森総合スポーツプラザ メインアリーナ",
        "セキスイハイムスーパーアリーナ", "ゼビオアリーナ仙台", "真駒内セキスイハイムアイスアリーナ", "Zepp Sapporo",
        "広島グリーンアリーナ", "静岡エコパアリーナ", "サンドーム福井", "あなぶきアリーナ香川", "沖縄アリーナ",
        "朱鷺メッセ 新潟コンベンションセンター", "神戸国際会館 こくさいホール",
        "Hong Kong Convention and Exhibition Centre"
      ];

      const DEFAULT_EVENTS = [
        { id: "p0", title: "16人のプリンシパル / 初期ライブ枠", venue: "東京ドーム", start: "2014-08-30T17:00:00+09:00", memo: "歴代代表例" },
        { id: "p1", title: "10th YEAR BIRTHDAY LIVE", venue: "日産スタジアム", start: "2022-05-14T16:30:00+09:00", memo: "過去アーカイブ" },
        { id: "p2", title: "真夏の全国ツアー2023 FINAL!", venue: "明治神宮野球場", start: "2023-08-28T17:30:00+09:00", memo: "過去アーカイブ" },
        { id: "p3", title: "12th YEAR BIRTHDAY LIVE", venue: "さいたまスーパーアリーナ", start: "2024-03-07T18:00:00+09:00", memo: "過去アーカイブ" },
        { id: "p4", title: "36thSGアンダーライブ", venue: "幕張メッセ 幕張イベントホール", start: "2024-10-08T18:30:00+09:00", memo: "過去アーカイブ" },
        { id: "p5", title: "真夏の全国ツアー2024 大阪公演", venue: "京セラドーム大阪", start: "2024-07-20T17:00:00+09:00", memo: "過去アーカイブ" },
        { id: "p6", title: "13th YEAR BIRTHDAY LIVE", venue: "味の素スタジアム", start: "2025-05-17T17:00:00+09:00", memo: "過去アーカイブ" },
        { id: "p7", title: "真夏の全国ツアー2025 福岡公演", venue: "みずほPayPayドーム福岡", start: "2025-07-26T17:00:00+09:00", memo: "過去アーカイブ" },
        { id: "p8", title: "大感謝祭 / 年末スペシャル枠", venue: "大阪城ホール", start: "2025-12-20T18:00:00+09:00", memo: "過去アーカイブ" },
        { id: "b1", title: "6期生全国ツアー2026 FINAL!", venue: "日本武道館", start: "2026-12-16T18:00:00+09:00", memo: "ツアー千秋楽" },
        { id: "b2", title: "43rdSGアンダーライブ DAY1", venue: "日本武道館", start: "2026-12-17T18:30:00+09:00", memo: "18:30開演目安" },
        { id: "b3", title: "43rdSGアンダーライブ DAY2", venue: "日本武道館", start: "2026-12-18T18:30:00+09:00", memo: "卒業セレモニー予定" },
        { id: "b4", title: "乃木坂46 大感謝祭2026", venue: "日本武道館", start: "2026-12-19T18:00:00+09:00", memo: "年末スペシャル" },
        { id: "f1", title: "FUKUOKA MUSIC FES. 2027", venue: "みずほPayPayドーム福岡", start: "2027-01-24T12:00:00+09:00", memo: "福岡遠征枠" },
        { id: "t1", title: "BIRTHDAY LIVE 参照枠", venue: "東京ドーム", start: "2027-02-22T17:00:00+09:00", memo: "歴代開催会場" },
        { id: "o1", title: "大阪城ホール 参照枠", venue: "大阪城ホール", start: "2027-07-15T18:00:00+09:00", memo: "歴代開催会場" },
        { id: "n1", title: "バンテリンドーム ナゴヤ 参照枠", venue: "バンテリンドームナゴヤ", start: "2027-08-24T17:00:00+09:00", memo: "歴代開催会場" }
      ];

      const EKEY = "nogi_events_v3";
      const LEGACY_EKEYS = ["nogi_events_v2", "nogi_events_v1"];

      function loadEvents(includeMissingDefaults = true) {
        let current = null;
        try { current = JSON.parse(localStorage.getItem(EKEY)); } catch (_) {}
        const base = Array.isArray(current) && current.length > 0
          ? current.slice()
          : DEFAULT_EVENTS.slice();

        const knownIds = new Set(base.map(e => e.id));
        const defaultIds = new Set(DEFAULT_EVENTS.map(e => e.id));

        for (const key of LEGACY_EKEYS) {
          try {
            const raw = JSON.parse(localStorage.getItem(key) || "[]");
            if (!Array.isArray(raw)) continue;
            for (const ev of raw) {
              if (!ev || !ev.id || knownIds.has(ev.id)) continue;
              if (String(ev.id).startsWith("ev_") || !defaultIds.has(ev.id)) {
                base.push(ev);
                knownIds.add(ev.id);
              }
            }
          } catch (_) {}
        }

        if (includeMissingDefaults) {
          for (const defEv of DEFAULT_EVENTS) {
            if (!knownIds.has(defEv.id)) {
              base.push(defEv);
              knownIds.add(defEv.id);
            }
          }
        }
        return base;
      }

      let events = loadEvents(true);
      function saveEvents() {
        try { localStorage.setItem(EKEY, JSON.stringify(events)); } catch (_) {}
      }
      saveEvents();

      const venueFilter = document.getElementById("venueFilter");
      const venueSuggestions = document.getElementById("venueSuggestions");
      const venueCountNote = document.getElementById("venueCountNote");
      const targetSelect = document.getElementById("targetSelect");
      const venueSearchInput = document.getElementById("venueSearchInput");
      const searchInput = document.getElementById("liveSearchInput");
      const timeFilter = document.getElementById("timeFilter");
      const venueChips = document.getElementById("venueChips");
      const scheduleBody = document.getElementById("scheduleBody");
      const venuePill = document.getElementById("venuePill");
      const bannerTitle = document.getElementById("bannerTitle");
      const bannerSub = document.getElementById("bannerSub");
      const clockEl = document.getElementById("targetClock");
      const dEl = document.getElementById("cdDays");
      const hEl = document.getElementById("cdHours");
      const mEl = document.getElementById("cdMins");
      const sEl = document.getElementById("cdSecs");
      const statusEl = document.getElementById("statusText");
      const badgeEl = document.getElementById("liveBadge");

      let manual = false;

      function getAllVenues() {
        return Array.from(new Set([
          ...ALL_KNOWN_VENUES,
          ...DEFAULT_EVENTS.map(e => e.venue),
          ...events.map(e => e.venue)
        ]));
      }

      function renderVenueChips() {
        const activeVenue = (venueSearchInput.value || "").trim();
        venueChips.innerHTML = QUICK_VENUES.map(v => {
          const active = activeVenue === v ? " active" : "";
          return `<button type="button" class="chip-btn${active}" data-venue="${v}">${v}</button>`;
        }).join("");
      }

      function syncVenueOptions() {
        const current = venueFilter.value;
        const venues = getAllVenues();
        venueFilter.innerHTML =
          `<option value="ALL">すべての会場（${venues.length}会場登録）</option>` +
          venues.map(v => `<option value="${v}">${v}</option>`).join("");
        venueFilter.value = (current && (current === "ALL" || venues.includes(current))) ? current : "ALL";
        venueSuggestions.innerHTML = venues.map(v => `<option value="${v}"></option>`).join("");
        renderVenueChips();
      }

      function queryEvents() {
        const v = venueFilter.value;
        const vq = (venueSearchInput.value || "").trim().toLowerCase();
        const q = (searchInput.value || "").trim().toLowerCase();
        const tf = timeFilter.value;
        const now = Date.now();

        return events
          .filter(ev => {
            if (v !== "ALL" && ev.venue !== v) return false;
            if (vq && !String(ev.venue || "").toLowerCase().includes(vq)) return false;
            const t = Date.parse(ev.start);
            if (tf === "UPCOMING" && !(t > now)) return false;
            if (tf === "PAST" && !(t <= now)) return false;
            if (q) {
              const hay = `${ev.title} ${ev.start} ${ev.memo || ""}`.toLowerCase();
              if (!hay.includes(q)) return false;
            }
            return true;
          })
          .sort((a, b) => Date.parse(a.start) - Date.parse(b.start));
      }

      function renderSchedule() {
        const list = queryEvents();
        const venues = getAllVenues();
        venueCountNote.textContent = `表示: ${list.length}件 / 全${events.length}公演（${venues.length}会場）`;
        if (list.length === 0) {
          scheduleBody.innerHTML = `<tr><td colspan="5">条件に一致する公演がありません。検索をクリアするか、上のフォームから追加してください。</td></tr>`;
          return;
        }
        const now = Date.now();
        scheduleBody.innerHTML = list.map(ev => {
          const dt = new Date(ev.start);
          const isPast = Date.parse(ev.start) <= now;
          const label = Number.isNaN(dt.getTime())
            ? ev.start
            : dt.toLocaleString("ja-JP", { year: "numeric", month: "numeric", day: "numeric", weekday: "short", hour: "2-digit", minute: "2-digit" });
          const badge = isPast
            ? `<span class="status-tag past">過去</span>`
            : `<span class="status-tag upcoming">予定</span>`;
          return `<tr>
            <td>${label}</td>
            <td>${ev.title}${badge}</td>
            <td><span class="venue-badge">${ev.venue}</span></td>
            <td>${ev.memo || "-"}</td>
            <td><button type="button" class="btn-del" data-id="${ev.id}">削除</button></td>
          </tr>`;
        }).join("");
      }

      venueChips.addEventListener("click", (e) => {
        const btn = e.target.closest(".chip-btn");
        if (!btn) return;
        const v = btn.dataset.venue;
        venueSearchInput.value = venueSearchInput.value === v ? "" : v;
        renderVenueChips();
        renderSchedule();
      });

      scheduleBody.addEventListener("click", (e) => {
        const btn = e.target.closest(".btn-del");
        if (!btn) return;
        const id = btn.dataset.id;
        events = events.filter(ev => ev.id !== id);
        saveEvents();
        syncVenueOptions();
        rebuildTargetSelect();
        renderSchedule();
        tick();
      });

      function rebuildTargetSelect(preserveId) {
        const venueList = events
          .filter(e => venueFilter.value === "ALL" || e.venue === venueFilter.value)
          .sort((a, b) => Date.parse(a.start) - Date.parse(b.start));

        if (venueList.length === 0) {
          targetSelect.innerHTML = `<option value="">（この会場の公演なし・追加可能）</option>`;
          return;
        }
        targetSelect.innerHTML = venueList.map(ev => `<option value="${ev.id}">${ev.title} [${ev.venue}]</option>`).join("");
        if (preserveId && venueList.some(e => e.id === preserveId)) {
          targetSelect.value = preserveId;
        } else {
          const now = Date.now();
          const next = venueList.find(e => Date.parse(e.start) > now) || venueList[venueList.length - 1];
          targetSelect.value = next.id;
        }
      }

      function tick() {
        const v = venueFilter.value;
        venuePill.textContent = (v === "ALL" ? "ALL VENUES" : v) + " · ARENA STAGE";
        const venueList = events
          .filter(e => v === "ALL" || e.venue === v)
          .sort((a, b) => Date.parse(a.start) - Date.parse(b.start));
        const now = Date.now();

        if (!manual && venueList.length > 0) {
          const next = venueList.find(e => Date.parse(e.start) > now);
          if (next && targetSelect.value !== next.id) targetSelect.value = next.id;
        }

        const current = events.find(e => e.id === targetSelect.value) || venueList[0];
        if (!current) {
          dEl.textContent = hEl.textContent = mEl.textContent = sEl.textContent = "00";
          bannerTitle.textContent = (v === "ALL" ? "MAIN STAGE" : v.toUpperCase());
          bannerSub.textContent = "公演を追加するとカウントダウンが開始します";
          clockEl.textContent = "目標時刻: --";
          statusEl.textContent = "公演未登録";
          return;
        }

        bannerTitle.textContent = current.venue.toUpperCase();
        bannerSub.textContent = `${current.title} · ${current.memo || "LIVE HUB"}`;

        const target = Date.parse(current.start);
        clockEl.textContent = "目標時刻: " + new Date(target).toLocaleString("ja-JP");
        const diff = target - now;

        if (diff <= 0) {
          dEl.textContent = hEl.textContent = mEl.textContent = sEl.textContent = "00";
          badgeEl.textContent = "ARCHIVE";
          statusEl.textContent = "過去公演: " + current.title;
          return;
        }
        const sec = Math.floor(diff / 1000);
        dEl.textContent = String(Math.floor(sec / 86400)).padStart(2, "0");
        hEl.textContent = String(Math.floor((sec % 86400) / 3600)).padStart(2, "0");
        mEl.textContent = String(Math.floor((sec % 3600) / 60)).padStart(2, "0");
        sEl.textContent = String(sec % 60).padStart(2, "0");
        badgeEl.textContent = manual ? "MANUAL" : "AUTO SYNC";
        statusEl.textContent = (manual ? "手動: " : "自動: ") + current.title;
      }

      venueFilter.addEventListener("change", () => {
        manual = false;
        rebuildTargetSelect();
        renderSchedule();
        tick();
      });
      targetSelect.addEventListener("change", () => { manual = true; tick(); });
      venueSearchInput.addEventListener("input", () => { renderVenueChips(); renderSchedule(); });
      searchInput.addEventListener("input", renderSchedule);
      timeFilter.addEventListener("change", renderSchedule);
      document.getElementById("restoreDefaultsBtn").addEventListener("click", () => {
        const knownIds = new Set(events.map(e => e.id));
        for (const defEv of DEFAULT_EVENTS) {
          if (!knownIds.has(defEv.id)) {
            events.push(defEv);
            knownIds.add(defEv.id);
          }
        }
        saveEvents();
        syncVenueOptions();
        rebuildTargetSelect();
        renderSchedule();
        tick();
      });
      document.getElementById("clearSearchBtn").addEventListener("click", () => {
        venueSearchInput.value = "";
        searchInput.value = "";
        timeFilter.value = "ALL";
        venueFilter.value = "ALL";
        renderVenueChips();
        rebuildTargetSelect();
        renderSchedule();
        tick();
      });

      document.getElementById("addEventForm").addEventListener("submit", (e) => {
        e.preventDefault();
        const title = document.getElementById("newTitle").value.trim();
        const venue = document.getElementById("newVenue").value.trim();
        const rawTime = document.getElementById("newTime").value;
        const memo = document.getElementById("newMemo").value.trim();
        if (!title || !venue || !rawTime) return;
        const iso = rawTime.length === 16 ? `${rawTime}:00+09:00` : rawTime;
        const newEv = { id: "ev_" + Date.now(), title, venue, start: iso, memo };
        events.push(newEv);
        saveEvents();
        syncVenueOptions();
        venueFilter.value = venue;
        manual = true;
        rebuildTargetSelect(newEv.id);
        renderSchedule();
        tick();
        e.target.reset();
      });

      syncVenueOptions();
      rebuildTargetSelect();
      renderSchedule();
      tick();
      setInterval(tick, 250);

      const COLOR_HEX = {
        "ピンク": "#f472b6",
        "青": "#3b82f6",
        "白": "#f8fafc",
        "黄色": "#facc15",
        "紫": "#8a2be2",
        "ターコイズ": "#2dd4bf",
        "緑": "#22c55e",
        "水色": "#38bdf8",
        "オレンジ": "#fb923c",
        "赤": "#ef4444",
        "黄緑": "#a3e635"
      };

      const MEMBER_COLORS = [
        { gen: "6期生", name: "愛宕 心響", left: "ピンク", right: "青" },
        { gen: "6期生", name: "大越 ひなの", left: "白", right: "黄色" },
        { gen: "6期生", name: "小津 玲奈", left: "紫", right: "ターコイズ" },
        { gen: "6期生", name: "海邉 朱莉", left: "青", right: "赤" },
        { gen: "6期生", name: "川端 晃菜", left: "緑", right: "水色" },
        { gen: "6期生", name: "鈴木 佑捺", left: "白", right: "水色" },
        { gen: "6期生", name: "瀬戸口 心月", left: "青", right: "黄色" },
        { gen: "6期生", name: "長嶋 凛桜", left: "ピンク", right: "オレンジ" },
        { gen: "6期生", name: "増田 三莉音", left: "青", right: "青" },
        { gen: "6期生", name: "森平 麗心", left: "黄色", right: "黄色" },
        { gen: "6期生", name: "矢田 萌華", left: "白", right: "紫" },
        { gen: "5期生", name: "五百城 茉央", left: "ターコイズ", right: "青" },
        { gen: "5期生", name: "池田 瑛紗", left: "白", right: "緑" },
        { gen: "5期生", name: "一ノ瀬 美空", left: "水色", right: "水色" },
        { gen: "5期生", name: "井上 和", left: "白", right: "赤" },
        { gen: "5期生", name: "岡本 姫奈", left: "紫", right: "青" },
        { gen: "5期生", name: "小川 彩", left: "白", right: "白" },
        { gen: "5期生", name: "奥田 いろは", left: "ピンク", right: "黄緑" },
        { gen: "5期生", name: "川﨑 桜", left: "ピンク", right: "緑" },
        { gen: "5期生", name: "菅原 咲月", left: "ピンク", right: "水色" },
        { gen: "5期生", name: "冨里 奈央", left: "ターコイズ", right: "ターコイズ" },
        { gen: "5期生", name: "中西 アルノ", left: "ターコイズ", right: "水色" },
        { gen: "4期生", name: "遠藤 さくら", left: "白", right: "ピンク" },
        { gen: "4期生", name: "賀喜 遥香", left: "オレンジ", right: "緑" },
        { gen: "4期生", name: "金川 紗耶", left: "赤", right: "水色" },
        { gen: "4期生", name: "黒見 明香", left: "紫", right: "緑" },
        { gen: "4期生", name: "柴田 柚菜", left: "青", right: "黄緑" },
        { gen: "4期生", name: "田村 真佑", left: "紫", right: "水色" },
        { gen: "4期生", name: "筒井 あやめ", left: "紫", right: "紫" },
        { gen: "4期生", name: "林 瑠奈", left: "ピンク", right: "ピンク" },
        { gen: "4期生", name: "弓木 奈於", left: "赤", right: "黄緑" },
        { gen: "3期生", name: "伊藤 理々杏", left: "紫", right: "赤" },
        { gen: "3期生", name: "岩本 蓮加", left: "ピンク", right: "赤" }
      ];

      const memberColorBody = document.getElementById("memberColorBody");
      const memberSearchInput = document.getElementById("memberSearchInput");
      const genFilter = document.getElementById("genFilter");
      const penlightCountNote = document.getElementById("penlightCountNote");

      function renderMemberColors() {
        const q = (memberSearchInput.value || "").trim().toLowerCase();
        const gf = genFilter.value;
        const rows = MEMBER_COLORS.filter((m) => {
          if (gf !== "ALL" && m.gen !== gf) return false;
          if (!q) return true;
          return `${m.gen} ${m.name} ${m.left} ${m.right}`.toLowerCase().includes(q);
        });

        penlightCountNote.textContent = `表示: ${rows.length}名 / 現役${MEMBER_COLORS.length}名`;

        if (rows.length === 0) {
          memberColorBody.innerHTML = `<tr><td colspan="4">該当するメンバーが見つかりません。</td></tr>`;
          return;
        }

        memberColorBody.innerHTML = rows.map((m) => {
          const c1 = COLOR_HEX[m.left] || "#c77dff";
          const c2 = COLOR_HEX[m.right] || "#c77dff";
          return `<tr>
            <td><span class="venue-badge">${m.gen}</span></td>
            <td>${m.name}</td>
            <td>${m.left} × ${m.right}</td>
            <td><span class="swatch" style="background:${c1};"></span><span class="swatch" style="background:${c2};"></span></td>
          </tr>`;
        }).join("");
      }

      memberSearchInput.addEventListener("input", renderMemberColors);
      genFilter.addEventListener("change", renderMemberColors);
      renderMemberColors();

      const UNDER_SONGS = [
        "左胸の勇気", "狼に口笛を", "涙がまだ悲しみだった頃", "春のメロディー", "13日の金曜日",
        "扇風機", "初恋の人を今でも", "生まれたままで", "ここにいる理由", "あの日 僕は咄嗟に嘘をついた",
        "自由の彼方", "君は僕と会わない方がよかったのかな", "別れ際、もっと好きになる", "嫉妬の権利",
        "不等号", "欲望のリインカーネーション", "シークレットグラフィティー", "ブランコ", "風船は生きている",
        "君が扇いでくれた", "アンダー", "My rule", "自惚れビーチ", "その女", "誰よりそばにいたい",
        "新しい世界", "三角の空き地", "日常", "滑走路", "〜Do my best〜じゃ意味はない",
        "口ほどにもないKISS", "錆びたコンパス", "マシンガンレイン", "Hard to say", "届かなくたって…",
        "Under's Love", "悪い成分", "さざ波は戻らない", "踏んでしまった", "思い出が止まらなくなる",
        "車道側", "落とし物", "それまでの猶予", "交感神経優位", "不道徳な夏", "純粋とは何か？",
        "愛って羨ましい", "フォルテシモ", "編集"
      ];

      const VKEY = "nogi_v_under_all_v1";
      let votes = null;
      try { votes = JSON.parse(localStorage.getItem(VKEY)); } catch (_) {}
      if (!votes || typeof votes !== "object") votes = {};
      UNDER_SONGS.forEach((s) => { if (typeof votes[s] !== "number") votes[s] = 0; });

      const vr = document.getElementById("voteResults");
      const songSearchInput = document.getElementById("songSearchInput");
      const toggleVoteSortBtn = document.getElementById("toggleVoteSortBtn");
      const voteSummaryNote = document.getElementById("voteSummaryNote");
      let sortByVotes = false;

      function saveVotes() {
        try { localStorage.setItem(VKEY, JSON.stringify(votes)); } catch (_) {}
      }

      function renderVotes() {
        const q = (songSearchInput.value || "").trim().toLowerCase();
        const total = UNDER_SONGS.reduce((sum, s) => sum + (votes[s] || 0), 0);
        const indexed = UNDER_SONGS
          .map((song, idx) => ({ song, idx, count: votes[song] || 0 }))
          .filter((item) => !q || item.song.toLowerCase().includes(q) || String(item.idx + 1).includes(q));

        if (sortByVotes) {
          indexed.sort((a, b) => (b.count - a.count) || (a.idx - b.idx));
        }

        voteSummaryNote.textContent = `全${UNDER_SONGS.length}曲 / 合計${total}票（ブラウザ保存）`;

        if (indexed.length === 0) {
          vr.innerHTML = `<p class="note">該当するアンダー楽曲がありません。</p>`;
          return;
        }

        vr.innerHTML = indexed.map(({ song, idx, count }) => {
          const pct = total ? Math.round((count / total) * 100) : 0;
          return `
            <div class="bar-row" style="padding:10px 12px;border:1px solid rgba(224,170,255,0.14);border-radius:12px;background:rgba(138,43,226,0.06);">
              <div class="bar-meta" style="gap:10px;align-items:center;">
                <span><strong style="color:#e0aaff;margin-right:8px;">#${String(idx + 1).padStart(2, "0")}</strong>${song}</span>
                <span style="display:flex;align-items:center;gap:10px;">
                  <span>${count}票 (${pct}%)</span>
                  <button type="button" class="btn-vote" data-song="${song}" style="padding:5px 12px;font-size:0.82rem;">+1</button>
                </span>
              </div>
              <div class="bar-track"><div class="bar-fill" style="width:${pct}%"></div></div>
            </div>
          `;
        }).join("");
      }

      vr.addEventListener("click", (e) => {
        const btn = e.target.closest(".btn-vote");
        if (!btn) return;
        const song = btn.dataset.song;
        votes[song] = (votes[song] || 0) + 1;
        saveVotes();
        renderVotes();
      });

      songSearchInput.addEventListener("input", renderVotes);
      toggleVoteSortBtn.addEventListener("click", () => {
        sortByVotes = !sortByVotes;
        toggleVoteSortBtn.textContent = sortByVotes ? "並び順：得票順" : "並び順：曲順";
        renderVotes();
      });
      document.getElementById("resetVoteBtn").addEventListener("click", () => {
        votes = Object.fromEntries(UNDER_SONGS.map((s) => [s, 0]));
        saveVotes();
        renderVotes();
      });
      renderVotes();

      const DEFAULT_ITEMS = ["チケット・電子端末のログイン確認", "身分証明書", "ペンライト＆予備電池", "モバイルバッテリー＆ケーブル", "双眼鏡", "防寒具・カイロ・タオル"];
      const IKEY = "nogi_items_v3";
      const CKEY = "nogi_checks_v3";
      let items = null;
      try { items = JSON.parse(localStorage.getItem(IKEY)); } catch (_) {}
      if (!Array.isArray(items) || items.length === 0) items = DEFAULT_ITEMS.slice();
      let checks = [];
      try { checks = JSON.parse(localStorage.getItem(CKEY) || "[]"); } catch (_) {}
      const ul = document.getElementById("checklist");
      const cnt = document.getElementById("checkCount");
      const bar = document.getElementById("checkBar");

      function renderChecks() {
        ul.innerHTML = "";
        items.forEach((item, i) => {
          const done = checks.includes(i);
          const li = document.createElement("li");
          const cb = document.createElement("input"); cb.type = "checkbox"; cb.id = "c" + i; cb.checked = done;
          const lb = document.createElement("label"); lb.htmlFor = "c" + i; lb.textContent = item; if (done) lb.className = "done";
          cb.onchange = () => {
            checks = cb.checked ? [...new Set([...checks, i])] : checks.filter((x) => x !== i);
            try { localStorage.setItem(CKEY, JSON.stringify(checks)); } catch (_) {}
            renderChecks();
          };
          li.append(cb, lb); ul.appendChild(li);
        });
        const p = items.length ? Math.round((checks.length / items.length) * 100) : 0;
        cnt.textContent = `達成率: ${p}%`;
        bar.style.width = p + "%";
      }

      document.getElementById("addItemBtn").onclick = () => {
        const inp = document.getElementById("newItemInput");
        const val = inp.value.trim();
        if (!val) return;
        items.push(val);
        try { localStorage.setItem(IKEY, JSON.stringify(items)); } catch (_) {}
        inp.value = "";
        renderChecks();
      };
      document.getElementById("resetChecks").onclick = () => {
        checks = [];
        try { localStorage.setItem(CKEY, "[]"); } catch (_) {}
        renderChecks();
      };
      renderChecks();
    });
  </script>
</body>
</html>
