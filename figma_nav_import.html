<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', sans-serif; }
  body { background: #F1EFE8; padding: 40px; display: flex; flex-direction: column; gap: 40px; }

  /* ── 共用 ── */
  .section-label {
    font-size: 13px; font-weight: 500; color: #707070;
    margin-bottom: 16px; padding-bottom: 8px;
    border-bottom: 1px solid #D3D1C7;
  }
  .frames-row { display: flex; gap: 24px; align-items: flex-start; flex-wrap: wrap; }

  /* ── 桌機 Frame ── */
  .desk-frame {
    width: 960px; height: 600px;
    background: #F1EFE8; border-radius: 12px;
    border: 1px solid #D3D1C7;
    display: flex; overflow: hidden; flex-shrink: 0;
  }
  .sidebar {
    width: 200px; flex-shrink: 0;
    background: #fff; border-right: 1px solid #E8E6DF;
    display: flex; flex-direction: column;
  }
  .sb-topbar {
    height: 48px; display: flex; align-items: center;
    padding: 0 12px; gap: 8px; border-bottom: 1px solid #E8E6DF;
  }
  .sb-logo {
    width: 28px; height: 28px; border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    font-size: 11px; font-weight: 600; flex-shrink: 0;
  }
  .sb-site-name { font-size: 11px; font-weight: 600; color: #292929; }
  .sb-back { font-size: 10px; color: #707070; }

  .mode-pill {
    display: flex; margin: 8px 10px 4px;
    border-radius: 8px; overflow: hidden;
    border: 1px solid #E8E6DF; flex-shrink: 0;
  }
  .mode-btn {
    flex: 1; padding: 5px 0; font-size: 9px; font-weight: 600;
    text-align: center; color: #707070; background: #F6F6F6;
  }
  .mode-btn.active { color: #fff; }

  .sb-user {
    padding: 10px 12px; border-bottom: 1px solid #E8E6DF;
  }
  .sb-avatar {
    width: 30px; height: 30px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 10px; font-weight: 600; margin-bottom: 5px;
  }
  .sb-name { font-size: 11px; font-weight: 600; color: #292929; margin-bottom: 3px; }
  .sb-badge {
    display: inline-block; font-size: 8px; font-weight: 600;
    padding: 2px 7px; border-radius: 100px;
  }

  .sg-label {
    padding: 7px 12px 2px; font-size: 9px; font-weight: 600;
    color: #A1A099; letter-spacing: .05em; text-transform: uppercase;
  }
  .si {
    display: flex; align-items: center; gap: 8px;
    padding: 7px 12px; font-size: 11px; color: #707070;
    position: relative;
  }
  .si.active { background: #F6F6F6; color: #292929; font-weight: 600; }
  .si.active::before {
    content: ''; position: absolute; left: 0; top: 6px; bottom: 6px;
    width: 3px; border-radius: 0 2px 2px 0;
  }
  .si-icon {
    width: 14px; height: 14px; border-radius: 3px;
    background: currentColor; opacity: .4; flex-shrink: 0;
  }
  .si.active .si-icon { opacity: 1; }
  .si-badge {
    margin-left: auto; font-size: 8px; font-weight: 600;
    padding: 1px 5px; border-radius: 5px;
  }
  .sdiv { height: 1px; background: #E8E6DF; margin: 3px 12px; }
  .cta-btn {
    margin: 4px 10px; padding: 7px; border-radius: 8px;
    font-size: 9px; font-weight: 600; text-align: center;
  }

  .main-area { flex: 1; display: flex; flex-direction: column; min-width: 0; }
  .main-topbar {
    height: 48px; display: flex; align-items: center;
    padding: 0 20px; gap: 8px; background: #fff;
    border-bottom: 1px solid #E8E6DF; flex-shrink: 0;
  }
  .main-title { font-size: 12px; font-weight: 600; color: #292929; }
  .chip {
    font-size: 9px; font-weight: 600; padding: 3px 8px; border-radius: 10px;
  }
  .spacer { flex: 1; }
  .bell { width: 18px; height: 18px; border-radius: 50%; background: #A1A099; }

  .main-body { flex: 1; padding: 20px 24px; display: flex; flex-direction: column; gap: 12px; }
  .chat-area {
    flex: 1; background: #fff; border-radius: 10px;
    border: 1px solid #E8E6DF; padding: 16px;
    display: flex; flex-direction: column; gap: 10px;
  }
  .bubble {
    background: #F6F6F6; border-radius: 10px 10px 10px 3px;
    padding: 10px 12px; font-size: 10px; color: #707070;
    max-width: 75%; line-height: 1.5;
  }
  .chat-spacer { flex: 1; }
  .input-bar {
    border: 1px solid #D3D1C7; border-radius: 100px;
    height: 34px; display: flex; align-items: center;
    padding: 0 12px; gap: 8px;
  }
  .input-ph { flex: 1; font-size: 10px; color: #A1A099; }
  .send-btn { width: 22px; height: 22px; border-radius: 50%; background: #378ADD; flex-shrink: 0; }

  .dash-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: 10px; }
  .dash-card {
    background: #fff; border-radius: 10px; border: 1px solid #E8E6DF;
    padding: 12px 14px;
  }
  .dash-card-label { font-size: 9px; color: #A1A099; margin-bottom: 4px; }
  .dash-card-val { font-size: 20px; font-weight: 600; color: #292929; }
  .dash-card-val.alert { color: #A32D2D; }
  .chart-area {
    background: #fff; border-radius: 10px; border: 1px solid #E8E6DF;
    padding: 12px 14px;
  }
  .chart-label { font-size: 9px; color: #A1A099; margin-bottom: 8px; }
  .bars { display: flex; align-items: flex-end; gap: 6px; height: 60px; }
  .bar { flex: 1; border-radius: 3px 3px 0 0; background: #B5D4F4; }

  /* ── 手機 Frame ── */
  .mob-frame {
    width: 220px; flex-shrink: 0;
    border: 2px solid #D3D1C7; border-radius: 28px;
    overflow: hidden; background: #fff;
  }
  .mob-screen { display: flex; flex-direction: column; height: 440px; }
  .mob-topbar {
    height: 40px; display: flex; align-items: center;
    padding: 0 10px; gap: 6px; border-bottom: 1px solid #E8E6DF; flex-shrink: 0;
  }
  .mob-logo { width: 20px; height: 20px; border-radius: 5px; flex-shrink: 0; }
  .mob-title { flex: 1; font-size: 9px; font-weight: 600; color: #292929; }
  .mob-chip { font-size: 7px; font-weight: 600; padding: 2px 5px; border-radius: 8px; }
  .mob-bell { width: 15px; height: 15px; border-radius: 50%; background: #A1A099; }
  .mob-body { flex: 1; padding: 10px; background: #F1EFE8; display: flex; flex-direction: column; gap: 8px; }
  .mob-bubble {
    background: #fff; border-radius: 8px 8px 8px 3px;
    padding: 8px 10px; font-size: 8px; color: #707070;
    line-height: 1.4; max-width: 80%;
  }
  .mob-input {
    border: 1px solid #D3D1C7; border-radius: 14px;
    height: 26px; display: flex; align-items: center;
    padding: 0 8px; margin-top: auto; background: #fff;
  }
  .mob-input-ph { flex: 1; font-size: 8px; color: #A1A099; }
  .mob-send { width: 16px; height: 16px; border-radius: 50%; background: #378ADD; }
  .mob-btmnav {
    height: 44px; border-top: 1px solid #E8E6DF;
    display: flex; flex-shrink: 0; background: #fff;
  }
  .mob-nav-item {
    flex: 1; display: flex; flex-direction: column;
    align-items: center; justify-content: center; gap: 2px;
  }
  .mob-nav-ico { width: 16px; height: 16px; border-radius: 3px; background: #A1A099; }
  .mob-nav-ico.active { background: #378ADD; }
  .mob-nav-lbl { font-size: 7px; color: #A1A099; }
  .mob-nav-lbl.active { color: #378ADD; }

  /* Drawer overlay */
  .mob-drawer-wrap { position: relative; flex: 1; overflow: hidden; background: #F1EFE8; }
  .mob-overlay { position: absolute; inset: 0; background: rgba(0,0,0,.22); }
  .mob-drawer {
    position: absolute; right: 0; top: 0; bottom: 0;
    width: 130px; background: #fff;
    display: flex; flex-direction: column; overflow-y: auto;
  }
  .md-head { padding: 9px; border-bottom: 1px solid #E8E6DF; }
  .md-avatar {
    width: 26px; height: 26px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 9px; font-weight: 600; margin-bottom: 4px;
  }
  .md-name { font-size: 9px; font-weight: 600; color: #292929; margin-bottom: 3px; }
  .md-badge { display: inline-block; font-size: 7px; font-weight: 600; padding: 2px 5px; border-radius: 6px; }
  .md-mode { display: flex; margin: 5px 8px 2px; border-radius: 7px; overflow: hidden; border: 1px solid #E8E6DF; }
  .md-mode-btn { flex: 1; padding: 4px 0; font-size: 8px; font-weight: 600; text-align: center; color: #707070; background: #F6F6F6; }
  .md-mode-btn.active { color: #fff; }
  .md-sec { padding: 5px 9px 2px; font-size: 7px; font-weight: 600; color: #A1A099; letter-spacing: .04em; text-transform: uppercase; }
  .md-item { display: flex; align-items: center; gap: 5px; padding: 5px 9px; }
  .md-item-ico { width: 10px; height: 10px; border-radius: 2px; background: #A1A099; flex-shrink: 0; }
  .md-item-lbl { font-size: 8px; color: #292929; }
  .md-item-badge { margin-left: auto; font-size: 7px; font-weight: 600; padding: 1px 4px; border-radius: 4px; }
  .md-div { height: 1px; background: #E8E6DF; margin: 2px 9px; }
  .md-upgrade { margin: 5px 7px; padding: 5px; border-radius: 6px; font-size: 7px; font-weight: 600; text-align: center; }

  /* version colors */
  .teal-bg { background: #E1F5EE; } .teal-ic { color: #0F6E56; }
  .teal-bd { background: #E1F5EE; color: #0F6E56; }
  .blue-bg { background: #E6F1FB; } .blue-ic { color: #185FA5; }
  .blue-bd { background: #E6F1FB; color: #185FA5; }
  .purp-bg { background: #EEEDFE; } .purp-ic { color: #534AB7; }
  .purp-bd { background: #EEEDFE; color: #534AB7; }
  .red-bd  { background: #FCEBEB; color: #A32D2D; }
</style>
</head>
<body>

<!-- ══════════════════════════════════════
  1. 行銷版 管理員 — 前台（桌機）
══════════════════════════════════════ -->
<div>
  <div class="section-label">行銷版 管理員 — 前台</div>
  <div class="frames-row">
    <div class="desk-frame">
      <div class="sidebar">
        <div class="sb-topbar">
          <div class="sb-logo blue-bg"><span class="blue-ic">M</span></div>
          <span class="sb-site-name">企業 AI 行銷</span>
        </div>
        <div class="mode-pill">
          <div class="mode-btn active" style="background:#185FA5">前台</div>
          <div class="mode-btn">後台管理</div>
        </div>
        <div class="sb-user">
          <div class="sb-avatar blue-bg blue-ic">金小</div>
          <div class="sb-name">金小豐</div>
          <span class="sb-badge blue-bd">行銷管理員</span>
        </div>
        <div class="sg-label">主要</div>
        <div class="si active" style="color:#185FA5"><div class="si-icon" style="background:#185FA5"></div>AI 諮詢<div class="si-badge blue-bd" style="display:none"></div></div>
        <div class="si"><div class="si-icon"></div>諮詢紀錄</div>
        <div class="si"><div class="si-icon"></div>推薦分享</div>
        <div class="si"><div class="si-icon"></div>關於我們</div>
        <div class="sdiv"></div>
        <div class="sg-label">我的</div>
        <div class="si"><div class="si-icon"></div>算力狀態<span class="si-badge blue-bd">10次</span></div>
        <div class="si"><div class="si-icon"></div>個人資料</div>
        <div class="si"><div class="si-icon"></div>登出</div>
        <div class="sdiv"></div>
        <div class="cta-btn purp-bd">升級智庫會員</div>
      </div>
      <div class="main-area">
        <div class="main-topbar">
          <span class="main-title">AI 諮詢</span>
          <span class="chip blue-bd">算力 10次</span>
          <span class="chip blue-bd">池 8000</span>
          <div class="spacer"></div>
          <div class="bell"></div>
        </div>
        <div class="main-body">
          <div class="chat-area">
            <div class="bubble">勞工的權利、雇主的責任！發展和諧穩定的新型勞動關係，創造勞資雙贏！</div>
            <div class="chat-spacer"></div>
            <div class="input-bar">
              <span class="input-ph">輸入問題…</span>
              <div class="send-btn"></div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 手機 前台 -->
    <div class="mob-frame">
      <div class="mob-screen">
        <div class="mob-topbar">
          <div class="mob-logo blue-bg"></div>
          <span class="mob-title">企業 AI 行銷</span>
          <span class="mob-chip blue-bd">算力 10</span>
          <div class="mob-bell"></div>
        </div>
        <div class="mob-body">
          <div class="mob-bubble">企業版 AI 諮詢，使用企業算力池…</div>
          <div class="mob-input"><span class="mob-input-ph">輸入問題…</span><div class="mob-send"></div></div>
        </div>
        <div class="mob-btmnav">
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">諮詢</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">紀錄</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">分享</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">關於</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">我的</span></div>
        </div>
      </div>
    </div>

    <!-- 手機 Drawer 前台 -->
    <div class="mob-frame">
      <div class="mob-screen">
        <div class="mob-topbar">
          <div class="mob-logo blue-bg"></div>
          <span class="mob-title">企業 AI 行銷</span>
          <div class="mob-bell"></div>
        </div>
        <div class="mob-drawer-wrap">
          <div class="mob-overlay"></div>
          <div class="mob-drawer">
            <div class="md-head">
              <div class="md-avatar blue-bg blue-ic">金小</div>
              <div class="md-name">金小豐</div>
              <span class="md-badge blue-bd">行銷管理員</span>
            </div>
            <div class="md-mode">
              <div class="md-mode-btn active" style="background:#185FA5">前台</div>
              <div class="md-mode-btn">後台</div>
            </div>
            <div class="md-sec">主要</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">AI 諮詢</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">諮詢紀錄</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">推薦分享</span></div>
            <div class="md-sec">我的</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">算力</span><span class="md-item-badge blue-bd">10次</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">個人資料</span></div>
            <div class="md-div"></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">登出</span></div>
            <div class="md-upgrade purp-bd">升級智庫</div>
          </div>
        </div>
        <div class="mob-btmnav">
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">諮詢</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">紀錄</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">分享</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">關於</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">我的</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════
  2. 行銷版 管理員 — 後台
══════════════════════════════════════ -->
<div>
  <div class="section-label">行銷版 管理員 — 後台</div>
  <div class="frames-row">
    <div class="desk-frame">
      <div class="sidebar">
        <div class="sb-topbar">
          <span class="sb-back">← 回前台</span>
        </div>
        <div class="sb-user" style="padding:8px 12px">
          <div style="display:flex;align-items:center;gap:6px">
            <div class="sb-avatar blue-bg blue-ic" style="width:24px;height:24px;font-size:9px;margin-bottom:0">金小</div>
            <div><div class="sb-name" style="font-size:10px">金小豐</div><span class="sb-badge blue-bd">行銷管理員</span></div>
          </div>
        </div>
        <div class="sg-label">網站管理</div>
        <div class="si active" style="color:#185FA5"><div class="si-icon" style="background:#185FA5"></div>後台首頁</div>
        <div class="si"><div class="si-icon"></div>AI 網站設定</div>
        <div class="si"><div class="si-icon"></div>網站成員</div>
        <div class="si"><div class="si-icon"></div>申請審核<span class="si-badge red-bd">2</span></div>
        <div class="si"><div class="si-icon"></div>最新消息</div>
        <div class="si"><div class="si-icon"></div>相關連結</div>
        <div class="sdiv"></div>
        <div class="sg-label">行銷工具</div>
        <div class="si"><div class="si-icon"></div>優惠 / 點數券</div>
        <div class="si"><div class="si-icon"></div>佣金報表</div>
        <div class="sdiv"></div>
        <div class="sg-label">資源</div>
        <div class="si"><div class="si-icon"></div>算力購買<span class="si-badge blue-bd">10</span></div>
        <div class="si"><div class="si-icon"></div>算力提供<span class="si-badge blue-bd">8000</span></div>
      </div>
      <div class="main-area">
        <div class="main-topbar">
          <span class="main-title">後台管理</span>
          <span class="chip blue-bd">行銷管理員</span>
          <div class="spacer"></div>
          <div class="bell" style="background:#E24B4A"></div>
        </div>
        <div class="main-body">
          <div class="dash-grid">
            <div class="dash-card"><div class="dash-card-label">網站成員</div><div class="dash-card-val">142</div></div>
            <div class="dash-card"><div class="dash-card-label">待審核</div><div class="dash-card-val alert">2</div></div>
            <div class="dash-card"><div class="dash-card-label">算力剩餘</div><div class="dash-card-val">10</div></div>
            <div class="dash-card"><div class="dash-card-label">算力提供池</div><div class="dash-card-val">8,000</div></div>
          </div>
          <div class="chart-area">
            <div class="chart-label">新增成員 — 近 6 月</div>
            <div class="bars">
              <div class="bar" style="height:30%"></div>
              <div class="bar" style="height:45%"></div>
              <div class="bar" style="height:38%"></div>
              <div class="bar" style="height:60%"></div>
              <div class="bar" style="height:75%"></div>
              <div class="bar" style="height:90%;background:#185FA5"></div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 手機 Drawer 後台 -->
    <div class="mob-frame">
      <div class="mob-screen">
        <div class="mob-topbar">
          <div class="mob-logo blue-bg"></div>
          <span class="mob-title">企業 AI 行銷</span>
          <div class="mob-bell" style="background:#E24B4A"></div>
        </div>
        <div class="mob-drawer-wrap">
          <div class="mob-overlay"></div>
          <div class="mob-drawer">
            <div class="md-head">
              <div class="md-avatar blue-bg blue-ic">金小</div>
              <div class="md-name">金小豐</div>
              <span class="md-badge blue-bd">行銷管理員</span>
            </div>
            <div class="md-mode">
              <div class="md-mode-btn">前台</div>
              <div class="md-mode-btn active" style="background:#185FA5">後台</div>
            </div>
            <div class="md-sec">網站管理</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">後台首頁</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">AI 網站設定</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">成員 / 審核</span><span class="md-item-badge red-bd">2</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">最新消息</span></div>
            <div class="md-sec">行銷工具</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">優惠 / 點數券</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">佣金報表</span></div>
            <div class="md-sec">資源</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">算力購買</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">算力提供</span></div>
          </div>
        </div>
        <div class="mob-btmnav">
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">諮詢</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">紀錄</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">分享</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">關於</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">我的</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════
  3. 行銷版 一般會員
══════════════════════════════════════ -->
<div>
  <div class="section-label">行銷版 一般會員</div>
  <div class="frames-row">
    <div class="desk-frame">
      <div class="sidebar">
        <div class="sb-topbar">
          <div class="sb-logo blue-bg"><span class="blue-ic">M</span></div>
          <span class="sb-site-name">企業 AI 行銷</span>
        </div>
        <div class="sb-user">
          <div class="sb-avatar blue-bg blue-ic">王小</div>
          <div class="sb-name">王小明</div>
          <span class="sb-badge blue-bd">行銷會員</span>
        </div>
        <div class="sg-label">主要</div>
        <div class="si active" style="color:#185FA5"><div class="si-icon" style="background:#185FA5"></div>AI 諮詢</div>
        <div class="si"><div class="si-icon"></div>諮詢紀錄</div>
        <div class="si"><div class="si-icon"></div>推薦分享</div>
        <div class="si"><div class="si-icon"></div>關於我們</div>
        <div class="sdiv"></div>
        <div class="sg-label">我的會員</div>
        <div class="si"><div class="si-icon"></div>最新消息</div>
        <div class="si"><div class="si-icon"></div>我的優惠券</div>
        <div class="si"><div class="si-icon"></div>我的積分</div>
        <div class="si"><div class="si-icon"></div>問與答</div>
        <div class="sdiv"></div>
        <div class="sg-label">資源</div>
        <div class="si"><div class="si-icon"></div>算力狀態<span class="si-badge blue-bd">5次</span></div>
        <div class="si"><div class="si-icon"></div>個人資料</div>
        <div class="si"><div class="si-icon"></div>登出</div>
      </div>
      <div class="main-area">
        <div class="main-topbar">
          <span class="main-title">AI 諮詢</span>
          <span class="chip blue-bd">免費算力 5次</span>
          <div class="spacer"></div>
          <div class="bell"></div>
        </div>
        <div class="main-body">
          <div class="chat-area">
            <div class="bubble">您好，歡迎使用企業 AI 行銷諮詢系統…</div>
            <div class="chat-spacer"></div>
            <div class="input-bar"><span class="input-ph">輸入問題…</span><div class="send-btn"></div></div>
          </div>
        </div>
      </div>
    </div>
    <div class="mob-frame">
      <div class="mob-screen">
        <div class="mob-topbar">
          <div class="mob-logo blue-bg"></div>
          <span class="mob-title">企業 AI 行銷</span>
          <span class="mob-chip blue-bd">5次</span>
          <div class="mob-bell"></div>
        </div>
        <div class="mob-drawer-wrap">
          <div class="mob-overlay"></div>
          <div class="mob-drawer">
            <div class="md-head">
              <div class="md-avatar blue-bg blue-ic">王小</div>
              <div class="md-name">王小明</div>
              <span class="md-badge blue-bd">行銷會員</span>
            </div>
            <div class="md-sec">主要</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">AI 諮詢</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">諮詢紀錄</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">推薦分享</span></div>
            <div class="md-sec">我的會員</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">我的優惠券</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">我的積分</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">問與答</span></div>
            <div class="md-sec">資源</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">算力</span><span class="md-item-badge blue-bd">5次</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">個人資料</span></div>
            <div class="md-div"></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">登出</span></div>
          </div>
        </div>
        <div class="mob-btmnav">
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">諮詢</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">紀錄</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">分享</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">關於</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">我的</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════
  4. 智庫版 管理員 — 後台
══════════════════════════════════════ -->
<div>
  <div class="section-label">智庫版 管理員 — 後台</div>
  <div class="frames-row">
    <div class="desk-frame">
      <div class="sidebar">
        <div class="sb-topbar">
          <span class="sb-back">← 回前台</span>
        </div>
        <div class="sb-user" style="padding:8px 12px">
          <div style="display:flex;align-items:center;gap:6px">
            <div class="sb-avatar purp-bg purp-ic" style="width:24px;height:24px;font-size:9px;margin-bottom:0">金小</div>
            <div><div class="sb-name" style="font-size:10px">金小豐</div><span class="sb-badge purp-bd">智庫管理員</span></div>
          </div>
        </div>
        <div class="sg-label">網站管理</div>
        <div class="si active" style="color:#534AB7"><div class="si-icon" style="background:#534AB7"></div>後台首頁</div>
        <div class="si"><div class="si-icon"></div>AI 網站設定</div>
        <div class="si"><div class="si-icon"></div>網站成員</div>
        <div class="si"><div class="si-icon"></div>申請審核<span class="si-badge red-bd">1</span></div>
        <div class="si"><div class="si-icon"></div>最新消息</div>
        <div class="si"><div class="si-icon"></div>優惠 / 課程券</div>
        <div class="sdiv"></div>
        <div class="sg-label">智庫管理</div>
        <div class="si"><div class="si-icon"></div>智庫資料庫</div>
        <div class="si"><div class="si-icon"></div>會員角色設定</div>
        <div class="si"><div class="si-icon"></div>培訓課程管理</div>
        <div class="si"><div class="si-icon"></div>考試 / 閱卷</div>
        <div class="sdiv"></div>
        <div class="sg-label">資源</div>
        <div class="si"><div class="si-icon"></div>算力<span class="si-badge purp-bd">10</span></div>
        <div class="si"><div class="si-icon"></div>雲端空間<span class="si-badge purp-bd">200MB</span></div>
        <div class="si"><div class="si-icon"></div>佣金報表</div>
      </div>
      <div class="main-area">
        <div class="main-topbar">
          <span class="main-title">後台管理</span>
          <span class="chip purp-bd">智庫管理員</span>
          <div class="spacer"></div>
          <div class="bell" style="background:#E24B4A"></div>
        </div>
        <div class="main-body">
          <div class="dash-grid">
            <div class="dash-card"><div class="dash-card-label">網站成員</div><div class="dash-card-val">87</div></div>
            <div class="dash-card"><div class="dash-card-label">待審核</div><div class="dash-card-val alert">1</div></div>
            <div class="dash-card"><div class="dash-card-label">智庫使用量</div><div class="dash-card-val">68%</div></div>
            <div class="dash-card"><div class="dash-card-label">課程完成率</div><div class="dash-card-val">43%</div></div>
          </div>
          <div class="chart-area">
            <div class="chart-label">課程學習進度 — 近 6 月</div>
            <div class="bars">
              <div class="bar" style="height:20%;background:#CECBF6"></div>
              <div class="bar" style="height:35%;background:#CECBF6"></div>
              <div class="bar" style="height:50%;background:#CECBF6"></div>
              <div class="bar" style="height:55%;background:#CECBF6"></div>
              <div class="bar" style="height:70%;background:#CECBF6"></div>
              <div class="bar" style="height:85%;background:#534AB7"></div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="mob-frame">
      <div class="mob-screen">
        <div class="mob-topbar">
          <div class="mob-logo purp-bg"></div>
          <span class="mob-title">企業 AI 智庫</span>
          <div class="mob-bell" style="background:#E24B4A"></div>
        </div>
        <div class="mob-drawer-wrap">
          <div class="mob-overlay"></div>
          <div class="mob-drawer">
            <div class="md-head">
              <div class="md-avatar purp-bg purp-ic">金小</div>
              <div class="md-name">金小豐</div>
              <span class="md-badge purp-bd">智庫管理員</span>
            </div>
            <div class="md-mode">
              <div class="md-mode-btn">前台</div>
              <div class="md-mode-btn active" style="background:#534AB7">後台</div>
            </div>
            <div class="md-sec">網站管理</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">後台首頁</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">AI 網站設定</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">成員 / 審核</span><span class="md-item-badge red-bd">1</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">優惠 / 課程券</span></div>
            <div class="md-sec">智庫管理</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">智庫資料庫</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">角色設定</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">課程管理</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">考試 / 閱卷</span></div>
            <div class="md-sec">資源</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">算力 / 空間</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">佣金報表</span></div>
          </div>
        </div>
        <div class="mob-btmnav">
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">諮詢</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">紀錄</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">分享</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">關於</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">我的</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════
  5. 智庫版 一般會員
══════════════════════════════════════ -->
<div>
  <div class="section-label">智庫版 一般會員</div>
  <div class="frames-row">
    <div class="desk-frame">
      <div class="sidebar">
        <div class="sb-topbar">
          <div class="sb-logo purp-bg"><span class="purp-ic">K</span></div>
          <span class="sb-site-name">企業 AI 智庫</span>
        </div>
        <div class="sb-user">
          <div class="sb-avatar purp-bg purp-ic">李小</div>
          <div class="sb-name">李小華</div>
          <span class="sb-badge purp-bd">智庫會員</span>
        </div>
        <div class="sg-label">主要</div>
        <div class="si active" style="color:#534AB7"><div class="si-icon" style="background:#534AB7"></div>AI 諮詢</div>
        <div class="si"><div class="si-icon"></div>諮詢紀錄</div>
        <div class="si"><div class="si-icon"></div>推薦分享</div>
        <div class="si"><div class="si-icon"></div>關於我們</div>
        <div class="sdiv"></div>
        <div class="sg-label">學習中心</div>
        <div class="si"><div class="si-icon"></div>我的課程</div>
        <div class="si"><div class="si-icon"></div>學習紀錄</div>
        <div class="si"><div class="si-icon"></div>我的證書</div>
        <div class="sdiv"></div>
        <div class="sg-label">我的會員</div>
        <div class="si"><div class="si-icon"></div>最新消息</div>
        <div class="si"><div class="si-icon"></div>我的優惠券</div>
        <div class="si"><div class="si-icon"></div>我的積分</div>
        <div class="si"><div class="si-icon"></div>問與答</div>
        <div class="sdiv"></div>
        <div class="sg-label">資源</div>
        <div class="si"><div class="si-icon"></div>算力狀態<span class="si-badge purp-bd">5次</span></div>
        <div class="si"><div class="si-icon"></div>個人資料</div>
        <div class="si"><div class="si-icon"></div>登出</div>
      </div>
      <div class="main-area">
        <div class="main-topbar">
          <span class="main-title">AI 諮詢</span>
          <span class="chip purp-bd">免費算力 5次</span>
          <div class="spacer"></div>
          <div class="bell"></div>
        </div>
        <div class="main-body">
          <div class="chat-area">
            <div class="bubble">智庫版 — 可使用企業智庫知識庫進行諮詢…</div>
            <div class="chat-spacer"></div>
            <div class="input-bar"><span class="input-ph">輸入問題…</span><div class="send-btn" style="background:#534AB7"></div></div>
          </div>
        </div>
      </div>
    </div>
    <div class="mob-frame">
      <div class="mob-screen">
        <div class="mob-topbar">
          <div class="mob-logo purp-bg"></div>
          <span class="mob-title">企業 AI 智庫</span>
          <span class="mob-chip purp-bd">5次</span>
          <div class="mob-bell"></div>
        </div>
        <div class="mob-drawer-wrap">
          <div class="mob-overlay"></div>
          <div class="mob-drawer">
            <div class="md-head">
              <div class="md-avatar purp-bg purp-ic">李小</div>
              <div class="md-name">李小華</div>
              <span class="md-badge purp-bd">智庫會員</span>
            </div>
            <div class="md-sec">主要</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">AI 諮詢</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">諮詢紀錄</span></div>
            <div class="md-sec">學習中心</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">我的課程</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">學習紀錄</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">我的證書</span></div>
            <div class="md-sec">我的會員</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">我的優惠券</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">我的積分</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">問與答</span></div>
            <div class="md-sec">資源</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">算力</span><span class="md-item-badge purp-bd">5次</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">個人資料</span></div>
            <div class="md-div"></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">登出</span></div>
          </div>
        </div>
        <div class="mob-btmnav">
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">諮詢</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">紀錄</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico" style="background:#534AB7"></div><span class="mob-nav-lbl" style="color:#534AB7">課程</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">關於</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">我的</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════
  6. 公版
══════════════════════════════════════ -->
<div>
  <div class="section-label">公版（免費會員）</div>
  <div class="frames-row">
    <div class="desk-frame">
      <div class="sidebar">
        <div class="sb-topbar">
          <div class="sb-logo teal-bg"><span class="teal-ic">A</span></div>
          <span class="sb-site-name">金豐 AI 諮詢</span>
        </div>
        <div class="sb-user">
          <div class="sb-avatar teal-bg teal-ic">金小</div>
          <div class="sb-name">金小豐</div>
          <span class="sb-badge teal-bd">公版會員</span>
        </div>
        <div class="sg-label">主要</div>
        <div class="si active" style="color:#0F6E56"><div class="si-icon" style="background:#0F6E56"></div>AI 諮詢</div>
        <div class="si"><div class="si-icon"></div>諮詢紀錄</div>
        <div class="si"><div class="si-icon"></div>推薦分享</div>
        <div class="si"><div class="si-icon"></div>關於我們</div>
        <div class="sdiv"></div>
        <div class="sg-label">帳號</div>
        <div class="si"><div class="si-icon"></div>算力狀態<span class="si-badge teal-bd">8次</span></div>
        <div class="si"><div class="si-icon"></div>牛肉飼料<span class="si-badge teal-bd">0</span></div>
        <div class="si"><div class="si-icon"></div>個人資料</div>
        <div class="si"><div class="si-icon"></div>成為代理商</div>
        <div class="si"><div class="si-icon"></div>商城</div>
        <div class="si"><div class="si-icon"></div>登出</div>
        <div class="sdiv"></div>
        <div class="cta-btn blue-bd">升級行銷會員</div>
        <div class="cta-btn purp-bd" style="margin-top:4px">升級智庫會員</div>
      </div>
      <div class="main-area">
        <div class="main-topbar">
          <span class="main-title">AI 諮詢</span>
          <span class="chip teal-bd">免費算力 8次 / 月</span>
          <div class="spacer"></div>
          <div class="bell"></div>
        </div>
        <div class="main-body">
          <div class="chat-area">
            <div class="bubble">勞工的權利、雇主的責任！發展和諧穩定的新型勞動關係，創造勞資雙贏！</div>
            <div class="chat-spacer"></div>
            <div class="input-bar"><span class="input-ph">輸入問題…</span><div class="send-btn" style="background:#0F6E56"></div></div>
          </div>
        </div>
      </div>
    </div>
    <div class="mob-frame">
      <div class="mob-screen">
        <div class="mob-topbar">
          <div class="mob-logo teal-bg"></div>
          <span class="mob-title">金豐 AI 諮詢</span>
          <span class="mob-chip teal-bd">8次</span>
          <div class="mob-bell"></div>
        </div>
        <div class="mob-drawer-wrap">
          <div class="mob-overlay"></div>
          <div class="mob-drawer">
            <div class="md-head">
              <div class="md-avatar teal-bg teal-ic">金小</div>
              <div class="md-name">金小豐</div>
              <span class="md-badge teal-bd">公版會員</span>
            </div>
            <div class="md-sec">主要</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">AI 諮詢</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">諮詢紀錄</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">推薦分享</span></div>
            <div class="md-sec">帳號</div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">算力</span><span class="md-item-badge teal-bd">8次</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">牛肉飼料</span><span class="md-item-badge teal-bd">0</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">個人資料</span></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">成為代理商</span></div>
            <div class="md-div"></div>
            <div class="md-item"><div class="md-item-ico"></div><span class="md-item-lbl">登出</span></div>
            <div class="md-upgrade blue-bd">升級行銷</div>
            <div class="md-upgrade purp-bd" style="margin-top:0">升級智庫</div>
          </div>
        </div>
        <div class="mob-btmnav">
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">諮詢</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">紀錄</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">分享</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico"></div><span class="mob-nav-lbl">關於</span></div>
          <div class="mob-nav-item"><div class="mob-nav-ico active"></div><span class="mob-nav-lbl active">我的</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

</body>
</html>
