<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Player</title>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html, body {
    width: 100%; height: 100%;
    background: #000;
    overflow: hidden;
  }

  /* ── Shell fills the entire iframe window ── */
  #AO-player-shell {
    position: relative;
    width: 100%; height: 100%;
    background: #000;
    overflow: hidden;
  }

  #content-video {
    width: 100%; height: 100%;
    display: block; object-fit: contain; background: #000;
  }

  #ad-container { position: absolute; inset: 0; pointer-events: none; }

  /* ── Spinner ── */
  #spinner {
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center;
    background: rgba(0,0,0,.55); z-index: 20;
  }
  #spinner svg { width: 44px; height: 44px; animation: AO-spin 1s linear infinite; }
  @keyframes AO-spin { to { transform: rotate(360deg); } }
  #spinner.hidden { display: none; }

  /* ── Big play button ── */
  #big-play {
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center;
    background: rgba(0,0,0,.38); cursor: pointer; z-index: 21;
    transition: background .2s;
  }
  #big-play:hover { background: rgba(0,0,0,.52); }
  #big-play svg { width: 64px; height: 64px; }
  #big-play.hidden { display: none; }

  /* ── Controls bar ── */
  #controls {
    position: absolute; bottom: 0; left: 0; right: 0;
    display: flex; align-items: center; gap: 8px; padding: 8px 10px;
    background: linear-gradient(transparent, rgba(0,0,0,.78));
    opacity: 0; transition: opacity .25s; z-index: 30;
  }
  #AO-player-shell:hover #controls,
  #AO-player-shell:focus-within #controls { opacity: 1; }

  .AO-btn {
    background: none; border: none; color: #fff;
    cursor: pointer; padding: 4px;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
  }
  .AO-btn svg { width: 18px; height: 18px; fill: currentColor; }

  #progress-wrap {
    flex: 1; height: 4px; background: rgba(255,255,255,.3);
    border-radius: 2px; cursor: pointer; position: relative;
  }
  #progress-fill {
    height: 100%; background: #c8382a;
    border-radius: 2px; width: 0%; pointer-events: none;
  }
  #time-display {
    font-size: 11px; color: rgba(255,255,255,.85);
    font-family: 'Courier New', monospace;
    white-space: nowrap; min-width: 76px; text-align: right;
  }
  #vol-wrap { display: flex; align-items: center; gap: 4px; }
  #vol-range { width: 60px; accent-color: #c8382a; cursor: pointer; }

  /* ── Ad badge ── */
  #ad-badge {
    display: none; position: absolute; top: 10px; left: 10px;
    background: #b08840; color: #fff;
    font-size: 10px; font-family: Arial, sans-serif;
    font-weight: 700; letter-spacing: .1em; text-transform: uppercase;
    padding: 3px 8px; border-radius: 2px; z-index: 25; pointer-events: none;
  }

  /* ── Float-mode close button (shown when parent sends FLOAT mode) ── */
  #float-close {
    display: none; position: absolute; top: 6px; right: 6px;
    width: 28px; height: 28px;
    background: rgba(0,0,0,.75); border: none; border-radius: 50%;
    cursor: pointer; align-items: center; justify-content: center;
    color: #fff; font-size: 14px; line-height: 1; z-index: 40;
  }
  body.float-mode #float-close { display: flex; }

  /* ── Float-mode label ── */
  #float-label {
    display: none; position: absolute; bottom: 0; left: 0; right: 0;
    background: linear-gradient(transparent, rgba(0,0,0,.7));
    color: #fff; font-size: 10px; font-family: Arial, sans-serif;
    letter-spacing: .06em; padding: 14px 8px 5px;
    pointer-events: none; z-index: 29;
  }
  body.float-mode #float-label { display: block; }

  /* ── Unmute nudge ── */
  #unmute-nudge {
    position: absolute; bottom: 46px; left: 50%; transform: translateX(-50%);
    background: rgba(0,0,0,.76); color: #fff;
    font-size: 12px; font-family: Arial, sans-serif;
    padding: 6px 16px; border-radius: 20px;
    white-space: nowrap; cursor: pointer; z-index: 35;
    border: 1px solid rgba(255,255,255,.25);
    animation: AO-nudge .3s ease;
  }
  @keyframes AO-nudge {
    from { opacity:0; transform: translateX(-50%) scale(.85); }
    to   { opacity:1; transform: translateX(-50%) scale(1); }
  }
  #unmute-nudge.hidden { display: none; }

  #icon-pause { display: none; }
  #icon-vol   { display: none; }
</style>
</head>
<body>

<div id="AO-player-shell">
  <video id="content-video" playsinline muted preload="auto"></video>
  <div id="ad-container"></div>

  <div id="spinner" class="hidden">
    <svg viewBox="0 0 44 44" fill="none">
      <circle cx="22" cy="22" r="18" stroke="rgba(255,255,255,.2)" stroke-width="4"/>
      <path d="M22 4a18 18 0 0 1 18 18" stroke="#fff" stroke-width="4" stroke-linecap="round"/>
    </svg>
  </div>

  <div id="big-play" class="hidden">
    <svg viewBox="0 0 80 80" fill="none">
      <circle cx="40" cy="40" r="40" fill="rgba(0,0,0,.5)"/>
      <polygon points="32,22 62,40 32,58" fill="#fff"/>
    </svg>
  </div>

  <div id="ad-badge">Ad</div>
  <div id="unmute-nudge" class="hidden">🔇 Click to unmute</div>

  <div id="controls">
    <button class="AO-btn" id="btn-play" title="Play / Pause">
      <svg id="icon-play"  viewBox="0 0 24 24"><polygon points="5,3 19,12 5,21"/></svg>
      <svg id="icon-pause" viewBox="0 0 24 24">
        <rect x="6" y="4" width="4" height="16"/><rect x="14" y="4" width="4" height="16"/>
      </svg>
    </button>

    <div id="progress-wrap">
      <div id="progress-fill"></div>
    </div>

    <span id="time-display">0:00 / 0:00</span>

    <div id="vol-wrap">
      <button class="AO-btn" id="btn-mute" title="Mute / Unmute">
        <svg id="icon-vol" viewBox="0 0 24 24">
          <polygon points="3,9 7,9 13,4 13,20 7,15 3,15"/>
          <path d="M16 8a5 5 0 0 1 0 8M19 5a9 9 0 0 1 0 14" stroke="currentColor" stroke-width="1.5" fill="none" stroke-linecap="round"/>
        </svg>
        <svg id="icon-mute" viewBox="0 0 24 24">
          <polygon points="3,9 7,9 13,4 13,20 7,15 3,15"/>
          <line x1="18" y1="9" x2="23" y2="14" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
          <line x1="23" y1="9" x2="18" y2="14" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
        </svg>
      </button>
      <input id="vol-range" type="range" min="0" max="1" step="0.05" value="0">
    </div>

    <button class="AO-btn" id="btn-fs" title="Fullscreen">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
        <polyline points="15,3 21,3 21,9"/>
        <polyline points="9,21 3,21 3,15"/>
        <line x1="21" y1="3" x2="14" y2="10"/>
        <line x1="3" y1="21" x2="10" y2="14"/>
      </svg>
    </button>
  </div>

  <button id="float-close" title="Close">✕</button>
  <div id="float-label">AdOmega</div>
</div>

<!-- IMA SDK + HLS + Player logic -->
<script src="https://imasdk.googleapis.com/js/sdkloader/ima3.js"></script>
<script src="https://cdn.jsdelivr.net/npm/hls.js@1.5.13/dist/hls.min.js"></script>
<script>
(function () {
  'use strict';

  /* ════ DOMAIN → LANGUAGE MAP ════════════════════════════════ */
  var DOMAIN_MAP = {
    'tv9hindi.com'   : 'Hindi',
    'tv9telugu.com'  : 'Telugu',
    'tv9marathi.com' : 'Marathi',
    'tv9bangla.com'  : 'Bangla',
    'tv9kannada.com' : 'Kannada'
  };

  /* ════ DOMAIN → CONTENT SOURCE MAP ══════════════════════════ */
  var CONTENT_MAP = {
    'tv9hindi.com'   : 'https://cdn.jwplayer.com/manifests/YCW7npTy.m3u8',
    'tv9telugu.com'  : 'https://cdn.jwplayer.com/manifests/YCW7npTy.m3u8',
    'tv9marathi.com' : 'https://cdn.jwplayer.com/manifests/YCW7npTy.m3u8',
    'tv9bangla.com'  : 'https://cdn.jwplayer.com/manifests/YCW7npTy.m3u8',
    'tv9kannada.com' : 'https://cdn.jwplayer.com/manifests/YCW7npTy.m3u8'
  };
  var DEFAULT_CONTENT_SRC = 'https://cdn.jwplayer.com/manifests/YCW7npTy.m3u8';

  /* ════ AD UNIT CONFIG ════════════════════════════════════════ */
  var NETWORK_CODE  = '23278934576';
  var BASE_IU       = 'TV9_OSV';
  var AD_UNIT_COUNT = 2;

  /* ════ MIDROLL CUE POINTS ════════════════════════════════════ */
  var MIDROLL_PODS = [5, 10, 15, 20, 25, 30, 40];

  /* ════ LANGUAGE / CONTENT DETECTION ════════════════════════
     When running inside an iframe the hostname is the embed
     server's domain. The AMP parent passes the real publisher
     hostname via ?parentHost= query param so domain/lang
     detection still works correctly.
  ═══════════════════════════════════════════════════════════ */
  var params     = new URLSearchParams(window.location.search);
  var parentHost = (params.get('parentHost') || window.location.hostname).replace('www.', '');
  var LANG        = DOMAIN_MAP[parentHost]  || 'Hindi';
  var CONTENT_SRC = CONTENT_MAP[parentHost] || DEFAULT_CONTENT_SRC;
  /* Page URL for ad targeting — use the value passed by the parent */
  var PAGE_URL    = encodeURIComponent(params.get('pageUrl') || window.location.href);

  /* ════ DYNAMIC VAST BUILDER ══════════════════════════════════ */
  function buildIU(type, index) {
    return '/' + NETWORK_CODE + '/' + BASE_IU + '/TV9_AMP_' + LANG + '_' + type + '_' + index;
  }
  function buildBaseVastUrl(type, index) {
    var iu       = buildIU(type, index);
    var position = type.toLowerCase();
    return 'https://pubads.g.doubleclick.net/gampad/ads'
      + '?iu='  + encodeURIComponent(iu)
      + '&tfcd=0&npa=0'
      + '&sz=400x300%7C640x360%7C640x480%7C800x450%7C300x250%7C1x1%7C635x357%7C444x250%7C419x236%7C333x250'
      + '&gdfp_req=1&unviewed_position_start=1&output=vast'
      + '&env=instream&vpos=' + position
      + '&impl=s&plcmt=2'
      + '&vad_type=linear&ad_type=audio_video'
      + '&vpw=640&vph=360'
      + '&min_ad_duration=5000&max_ad_duration=60000';
  }
  function buildWaterfall(type) {
    var arr = [];
    for (var i = 1; i <= AD_UNIT_COUNT; i++) arr.push(buildBaseVastUrl(type, i));
    return arr;
  }
  var VAST = { preroll: buildWaterfall('Preroll'), midroll: buildWaterfall('Midroll') };

  /* ── DOM ── */
  var shell        = document.getElementById('AO-player-shell');
  var video        = document.getElementById('content-video');
  var adContainer  = document.getElementById('ad-container');
  var spinner      = document.getElementById('spinner');
  var bigPlay      = document.getElementById('big-play');
  var adBadge      = document.getElementById('ad-badge');
  var unmuteNudge  = document.getElementById('unmute-nudge');
  var floatClose   = document.getElementById('float-close');
  var btnPlay      = document.getElementById('btn-play');
  var iconPlay     = document.getElementById('icon-play');
  var iconPause    = document.getElementById('icon-pause');
  var progressWrap = document.getElementById('progress-wrap');
  var progressFill = document.getElementById('progress-fill');
  var timeDisp     = document.getElementById('time-display');
  var btnMute      = document.getElementById('btn-mute');
  var iconVol      = document.getElementById('icon-vol');
  var iconMuteIco  = document.getElementById('icon-mute');
  var volRange     = document.getElementById('vol-range');
  var btnFs        = document.getElementById('btn-fs');

  if (!shell || !video) return;

  /* ── State ── */
  var adDC, adsManager;
  var adPlaying      = false;
  var midrollFired   = {};
  var nudgeTimer     = null;
  var firstPlay      = true;
  var userMuted      = true;
  var hasStarted     = false;
  var isFloatMode    = false; // true when this instance is the floating iframe
  var floatDismissed = false;

  /* ── Mode detection via query param ──
     ?mode=float  → this iframe is the fixed PiP slot (starts hidden/paused)
     ?mode=inline → this iframe is the inline article player (default)
  ── */
  var MODE = params.get('mode') || 'inline'; // 'inline' | 'float'

  /* ── Helpers ── */
  function fmt(s) {
    if (!isFinite(s)) return '0:00';
    var m = Math.floor(s / 60), sec = Math.floor(s % 60);
    return m + ':' + (sec < 10 ? '0' : '') + sec;
  }
  function shellW() { return shell.offsetWidth  || 640; }
  function shellH() { return shell.offsetHeight || 360; }
  function getVPMute() { return video.muted ? 1 : 0; }

  var DEFAULT_VIDEO_DURATION = 900;
  function getVideoDurationForAds() {
    return Number.isFinite(video.duration) && video.duration > 0
      ? Math.floor(video.duration) : DEFAULT_VIDEO_DURATION;
  }
  function buildAdParams() {
    return '&description_url=' + PAGE_URL
      + '&vid_t=' + encodeURIComponent(document.title)
      + '&vid_kw=' + encodeURIComponent('stock market, investing, finance, crude oil price, gold price, rupees, news, share market')
      + '&vid_d=' + getVideoDurationForAds()
      + '&vpmute=' + getVPMute()
      + '&cust_params=' + encodeURIComponent('category=news&section=india&format=video&lang=en&ptype=outstream&plcmt=sticky')
      + '&correlator=' + Date.now();
  }

  /* ══════════════════════════════════════════════════════════
     WATERFALL AD POD
  ══════════════════════════════════════════════════════════ */
  function fireAdPod(vastList, onPodComplete) {
    var queue  = vastList.slice();
    var podIdx = 0;

    function _fireNext() {
      if (podIdx >= queue.length) {
        hideAdUI(); adPlaying = false; onPodComplete(); return;
      }
      var tagUrl = queue[podIdx++] + buildAdParams();
      if (adsManager) { try { adsManager.destroy(); } catch(x){} adsManager = null; }

      var ldr = new google.ima.AdsLoader(adDC);
      ldr.addEventListener(google.ima.AdsManagerLoadedEvent.Type.ADS_MANAGER_LOADED, function (e) {
        var s = new google.ima.AdsRenderingSettings();
        s.restoreCustomPlaybackStateOnAdBreakComplete = true;
        s.enablePreloading = true;
        adsManager = e.getAdsManager(video, s);
        _bindPodEvents(adsManager, _fireNext);
        try {
          adsManager.init(shellW(), shellH(), google.ima.ViewMode.NORMAL);
          adsManager.start();
        } catch (ex) { console.warn('[IMA] pod start() failed:', ex); _fireNext(); }
      });
      ldr.addEventListener(google.ima.AdErrorEvent.Type.AD_ERROR, function (e) {
        console.warn('[IMA pod request error]', e.getError ? e.getError() : e);
        _fireNext();
      });
      var req = new google.ima.AdsRequest();
      req.adTagUrl              = tagUrl;
      req.linearAdSlotWidth     = shellW();
      req.linearAdSlotHeight    = shellH();
      req.nonLinearAdSlotWidth  = shellW();
      req.nonLinearAdSlotHeight = Math.floor(shellH() / 3);
      ldr.requestAds(req);
    }
    _fireNext();
  }

  function _bindPodEvents(mgr, advanceFn) {
    mgr.addEventListener(google.ima.AdErrorEvent.Type.AD_ERROR, function (e) {
      console.warn('[IMA ad error]', e.getError ? e.getError() : e);
      hideAdUI(); adPlaying = false; advanceFn();
    });
    mgr.addEventListener(google.ima.AdEvent.Type.CONTENT_PAUSE_REQUESTED,  onContentPause);
    mgr.addEventListener(google.ima.AdEvent.Type.CONTENT_RESUME_REQUESTED, function () {
      adContainer.style.pointerEvents = 'none';
      hideAdUI();
      video.style.visibility = 'hidden';
    });
    mgr.addEventListener(google.ima.AdEvent.Type.STARTED,                  onAdStarted);
    mgr.addEventListener(google.ima.AdEvent.Type.COMPLETE,                 onAdEnded);
    mgr.addEventListener(google.ima.AdEvent.Type.SKIPPED,                  onAdEnded);
    mgr.addEventListener(google.ima.AdEvent.Type.ALL_ADS_COMPLETED,        function () {
      hideAdUI(); advanceFn();
    });
  }

  /* ── HLS ── */
  function setupHLS() {
    if (video.canPlayType('application/vnd.apple.mpegurl')) {
      video.src = CONTENT_SRC; setupIMA();
    } else if (window.Hls && Hls.isSupported()) {
      var hls = new Hls({ autoStartLoad: true, startLevel: -1 });
      hls.loadSource(CONTENT_SRC);
      hls.attachMedia(video);
      hls.on(Hls.Events.MANIFEST_PARSED, setupIMA);
      hls.on(Hls.Events.ERROR, function (ev, d) { if (d.fatal) console.error('[HLS fatal]', d.type, d.details); });
    } else { video.src = CONTENT_SRC; setupIMA(); }
  }

  /* ── IMA bootstrap ── */
  function setupIMA() {
    adDC = new google.ima.AdDisplayContainer(adContainer, video);
    adDC.initialize();
    /* Float iframe: don't run preroll — it will receive a SEEK+PLAY message
       with the timestamp from the inline iframe and resume mid-content.
       Inline iframe: fire the full preroll waterfall as normal.          */
    if (MODE === 'float') {
      playContent(); // stand by; actual seek+play comes via postMessage
    } else {
      fireAdPod(VAST.preroll, playContent);
    }
  }

  /* ── Ad UI events ── */
  function onContentPause() {
    adPlaying = true;
    video.style.visibility = 'hidden';
    adContainer.style.pointerEvents = 'auto';
    adBadge.style.display = 'block';
    spinner.classList.add('hidden');
  }
  function onAdStarted() {
    hasStarted = true;
    adBadge.style.display = 'block';
    try { adsManager.resize(shellW(), shellH(), google.ima.ViewMode.NORMAL); } catch(x){}
  }
  function onAdEnded() { hideAdUI(); }
  function hideAdUI() {
    adBadge.style.display = 'none';
    adContainer.style.pointerEvents = 'none';
  }

  /* ── Content playback ── */
  function playContent() {
    adPlaying = false;
    video.style.visibility = 'visible';
    video.muted = userMuted;
    if (!userMuted) video.volume = Math.max(video.volume || 0.8, 0.5);
    syncMuteIcon();
    var p = video.play();
    if (p && p.catch) p.catch(function (err) {
      console.warn('[Autoplay blocked]', err);
      spinner.classList.add('hidden');
      bigPlay.classList.remove('hidden');
    });
  }

  /* ── Mid-rolls ── */
  function fireMidroll(cue) {
    midrollFired[cue] = true;
    fireAdPod(VAST.midroll, playContent);
  }

  /* ── Video events ── */
  video.addEventListener('playing', function () {
    hasStarted = true;
    spinner.classList.add('hidden');
    bigPlay.classList.add('hidden');
    iconPlay.style.display  = 'none';
    iconPause.style.display = 'block';
    if (firstPlay && video.muted) {
      firstPlay = false;
      nudgeTimer = setTimeout(function () {
        unmuteNudge.classList.remove('hidden');
        nudgeTimer = setTimeout(function () { unmuteNudge.classList.add('hidden'); }, 5000);
      }, 1500);
    }
    /* Broadcast current time to parent so it can keep the float iframe in sync */
    notifyParent({ type: 'AO_PLAYING', currentTime: video.currentTime, muted: video.muted, volume: video.volume });
  });
  video.addEventListener('pause', function () {
    if (!adPlaying) { iconPlay.style.display = 'block'; iconPause.style.display = 'none'; }
  });
  video.addEventListener('waiting', function () { if (!adPlaying) spinner.classList.remove('hidden'); });
  video.addEventListener('canplay',  function () { spinner.classList.add('hidden'); });

  var markersRendered = false;
  video.addEventListener('timeupdate', function () {
    if (adPlaying || !isFinite(video.duration)) return;
    progressFill.style.width = (video.currentTime / video.duration * 100) + '%';
    timeDisp.textContent = fmt(video.currentTime) + ' / ' + fmt(video.duration);

    if (!markersRendered) {
      markersRendered = true;
      MIDROLL_PODS.forEach(function (cue) {
        if (cue >= video.duration) return;
        var pip = document.createElement('div');
        pip.style.cssText = 'position:absolute;top:-2px;height:8px;width:3px;background:#b08840;border-radius:1px;left:' + (cue / video.duration * 100) + '%';
        progressWrap.appendChild(pip);
      });
    }
    for (var i = 0; i < MIDROLL_PODS.length; i++) {
      var cue = MIDROLL_PODS[i];
      if (!midrollFired[cue] && video.currentTime >= cue) { fireMidroll(cue); break; }
    }
  });

  /* ── Controls ── */
  btnPlay.addEventListener('click', function () {
    if (adPlaying && adsManager) {
      try { video.paused ? adsManager.resume() : adsManager.pause(); } catch(x){}
      return;
    }
    video.paused ? video.play() : video.pause();
  });
  bigPlay.addEventListener('click', function () {
    bigPlay.classList.add('hidden');
    spinner.classList.remove('hidden');
    playContent();
  });

  function unmute() {
    userMuted = false; video.muted = false;
    video.volume = Math.max(video.volume || 0.8, 0.5);
    volRange.value = video.volume;
    if (adPlaying && adsManager) { try { adsManager.setVolume(video.volume); } catch(x){} }
    syncMuteIcon();
    clearTimeout(nudgeTimer);
    unmuteNudge.classList.add('hidden');
  }
  btnMute.addEventListener('click', function () {
    if (video.muted) { unmute(); }
    else {
      userMuted = true; video.muted = true; volRange.value = 0;
      if (adPlaying && adsManager) { try { adsManager.setVolume(0); } catch(x){} }
      syncMuteIcon();
    }
  });
  unmuteNudge.addEventListener('click', unmute);
  volRange.addEventListener('input', function () {
    var vol = parseFloat(volRange.value);
    video.volume = vol; video.muted = (vol === 0); userMuted = video.muted;
    if (adPlaying && adsManager) { try { adsManager.setVolume(vol); } catch(x){} }
    syncMuteIcon();
  });
  progressWrap.addEventListener('click', function (e) {
    if (adPlaying || !isFinite(video.duration)) return;
    var r = progressWrap.getBoundingClientRect();
    video.currentTime = ((e.clientX - r.left) / r.width) * video.duration;
  });
  btnFs.addEventListener('click', function () {
    if (document.fullscreenElement) { document.exitFullscreen(); }
    else {
      var fn = shell.requestFullscreen || shell.webkitRequestFullscreen || shell.mozRequestFullScreen;
      if (fn) fn.call(shell);
    }
  });
  document.addEventListener('fullscreenchange', function () {
    if (!adsManager) return;
    var mode = document.fullscreenElement ? google.ima.ViewMode.FULLSCREEN : google.ima.ViewMode.NORMAL;
    try { adsManager.resize(shellW(), shellH(), mode); } catch(x){}
  });

  function syncMuteIcon() {
    var m = video.muted || video.volume === 0;
    iconVol.style.display     = m ? 'none'  : 'block';
    iconMuteIco.style.display = m ? 'block' : 'none';
  }

  /* ── Tab visibility ── */
  document.addEventListener('visibilitychange', function () {
    if (document.hidden) {
      if (!video.paused) {
        video.pause();
        if (adsManager && adPlaying) { try { adsManager.pause(); } catch(x){} }
      }
    } else {
      if (hasStarted && video.paused && !floatDismissed) {
        if (adPlaying && adsManager) { try { adsManager.resume(); } catch(x){} }
        else { video.play(); }
      }
    }
  });

  /* ── Float close button (only relevant in float iframe) ── */
  floatClose.addEventListener('click', function (e) {
    e.stopPropagation();
    floatDismissed = true;
    video.pause();
    /* Tell the AMP parent that the float was dismissed */
    notifyParent({ type: 'AO_FLOAT_DISMISSED' });
  });

  /* ══════════════════════════════════════════════════════════
     postMessage BRIDGE
     ──────────────────────────────────────────────────────────
     Messages sent TO this iframe from the AMP parent:

       AO_HANDOFF   { currentTime, muted, volume }
         → Float iframe: seek to time, mirror mute/volume, play.
           Called by the AMP parent when the inline player scrolls
           out of view and the float slot needs to take over.

       AO_RETURN    {}
         → Float iframe: pause. Inline player is back in view.

       AO_PAUSE     {}
         → Inline iframe: pause (float is now the active player).

       AO_RESUME    {}
         → Inline iframe: resume (float dismissed / returned to view).

       AO_SYNC_TIME { currentTime }
         → Float iframe: periodic seek-sync while floating, so
           if the user seeks inside the float the inline stays in sync.
  ══════════════════════════════════════════════════════════ */
  window.addEventListener('message', function (e) {
    /* Accept messages from any origin — the AMP cache rewrites origins.
       Validate by message shape instead. */
    var d = e.data;
    if (!d || typeof d.type !== 'string' || d.type.indexOf('AO_') !== 0) return;

    switch (d.type) {

      /* ── Float iframe receives handoff: seek + play ── */
      case 'AO_HANDOFF':
        if (MODE !== 'float') return;
        document.body.classList.add('float-mode');
        isFloatMode = true;
        floatDismissed = false;
        userMuted = !!d.muted;
        video.muted  = userMuted;
        video.volume = d.volume || 0;
        volRange.value = video.volume;
        syncMuteIcon();
        video.style.visibility = 'visible';
        if (isFinite(video.duration) && d.currentTime) {
          video.currentTime = d.currentTime;
        } else {
          /* duration not known yet — seek once metadata loaded */
          video.addEventListener('loadedmetadata', function onMeta() {
            video.removeEventListener('loadedmetadata', onMeta);
            if (d.currentTime) video.currentTime = d.currentTime;
          });
        }
        video.play().catch(function(){});
        break;

      /* ── Float iframe: inline player is back in view, hand back ── */
      case 'AO_RETURN':
        if (MODE !== 'float') return;
        document.body.classList.remove('float-mode');
        isFloatMode = false;
        /* Report current time so inline can seek to the right spot */
        notifyParent({ type: 'AO_FLOAT_TIME', currentTime: video.currentTime });
        video.pause();
        break;

      /* ── Inline iframe: float is active, pause inline ── */
      case 'AO_PAUSE':
        if (MODE !== 'inline') return;
        video.pause();
        if (adsManager && adPlaying) { try { adsManager.pause(); } catch(x){} }
        break;

      /* ── Inline iframe: float gone, resume inline ── */
      case 'AO_RESUME':
        if (MODE !== 'inline') return;
        if (d.currentTime && isFinite(video.duration)) video.currentTime = d.currentTime;
        if (adPlaying && adsManager) { try { adsManager.resume(); } catch(x){} }
        else { video.play().catch(function(){}); }
        break;

      /* ── Float iframe: periodic sync from inline ── */
      case 'AO_SYNC_TIME':
        if (MODE !== 'float' || !isFloatMode) return;
        /* Only sync if delta > 1s to avoid jitter */
        if (isFinite(video.duration) && Math.abs(video.currentTime - d.currentTime) > 1) {
          video.currentTime = d.currentTime;
        }
        break;
    }
  });

  /* ── Helper: post to parent AMP page ── */
  function notifyParent(msg) {
    try { window.parent.postMessage(msg, '*'); } catch(x){}
  }

  /* ── Boot ── */
  video.muted    = true;
  video.volume   = 0;
  volRange.value = 0;
  syncMuteIcon();

  if (MODE === 'float') {
    /* Float iframe boots silently — setupHLS is called but playback
       only starts when AO_HANDOFF is received from the parent.     */
    spinner.classList.add('hidden');
    setupHLS();
  } else {
    /* Inline iframe: lazy-boot when near viewport (saves bandwidth) */
    var bootObserver = new IntersectionObserver(function (entries) {
      if (entries[0].isIntersecting) {
        bootObserver.disconnect();
        spinner.classList.remove('hidden');
        setupHLS();
      }
    }, { rootMargin: '400px 0px 400px 0px', threshold: 0 });
    bootObserver.observe(document.body);
  }

}());
</script>
</body>
</html>
