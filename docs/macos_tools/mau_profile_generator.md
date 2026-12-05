---
title: AutoUpdate Profile Generator
aside: false
---
<div class="mofa-page">


<div class="mofa-page-hero">
  <MofaMark :size="90" />
  <h1><span class="mau-title">AutoUpdate <span class="gradient-title">profile generator</span><span class="mau-beta-badge" aria-label="Beta">Beta</span></span></h1>
  <p class="mofa-page-sub">Build a Microsoft AutoUpdate mobileconfig or plist, ready to upload to your MDM.</p>
  <p class="mau-beta-note">New and in beta. Test on a few Macs first, and <a href="/about_support/report_issue">report anything that looks wrong</a>.</p>
</div>

<p class="mofa-lead"><b>Microsoft AutoUpdate</b> (MAU) is Microsoft's update tool for its Mac apps, and it comes with most Microsoft app installers. It's how Mac admins should manage updates for most Microsoft apps. A profile lets you control how it behaves: how often it checks for updates, whether they install in the background or wait for the user, and whether a deadline forces them. It only updates apps that are already installed.</p>

<p class="mofa-lead"><b>Supported apps:</b> Word, Excel, PowerPoint, Outlook, OneNote, OneDrive, Teams, Defender, Company Portal, Windows App, Microsoft 365 Copilot, Quick Assist and Remote Help.</p>

<div class="mau-flow" role="img" aria-label="Step 1: apps installed with your MDM or Installomator. Step 2: deploy this profile. Step 3: AutoUpdate keeps them current.">
  <div class="mf-step">
    <i class="mf-ic c1"><svg viewBox="0 0 24 24"><path d="M12 4v11M7 10l5 5 5-5M4 19h16"/></svg></i>
    <b>Apps installed</b>
    <small>with your MDM or <a href="https://github.com/Installomator/Installomator" target="_blank" rel="noopener">Installomator</a></small>
  </div>
  <div class="mf-step on">
    <i class="mf-ic c2"><svg viewBox="0 0 24 24"><path d="M12 3l8 3v6c0 4.5-3.2 8.3-8 9.5C7.2 20.3 4 16.5 4 12V6z"/><path d="M9 12l2 2 4-4"/></svg></i>
    <b>Deploy this profile</b>
    <small>build it below</small>
  </div>
  <div class="mf-step">
    <i class="mf-ic c3"><svg viewBox="0 0 24 24"><path d="M20 12a8 8 0 0 1-14.3 4.9M4 12a8 8 0 0 1 14.3-4.9"/><path d="M18.5 3v4.2h-4.2M5.5 21v-4.2h4.2"/></svg></i>
    <b>AutoUpdate keeps them current</b>
    <small>on your schedule</small>
  </div>
</div>

<style>
.mau-flow { position: relative; display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; max-width: 620px; margin: 26px auto 6px; }
.mau-flow::before { content: ''; position: absolute; top: 27px; left: 16.66%; right: 16.66%; height: 3px; border-radius: 3px; background: linear-gradient(90deg, #037F8C, #046672, #55700A); opacity: .45; }
.mau-flow .mf-step { position: relative; display: flex; flex-direction: column; align-items: center; text-align: center; gap: 2px; }
.mau-flow .mf-ic { display: grid; place-items: center; width: 56px; height: 56px; margin-bottom: 8px; border-radius: 16px; color: #fff; box-shadow: inset 0 -3px 0 rgba(0,0,0,.12), 0 6px 16px rgba(0,0,0,.10); }
.mau-flow .mf-ic svg { width: 26px; height: 26px; fill: none; stroke: currentColor; stroke-width: 1.9; stroke-linecap: round; stroke-linejoin: round; }
.mau-flow .c1 { background: #037F8C; }
.mau-flow .c2 { background: #046672; }
.mau-flow .c3 { background: #55700A; }
.mau-flow .on .mf-ic { outline: 3px solid var(--vp-c-brand-1); outline-offset: 4px; }
.mau-flow b { font-family: var(--vp-font-family-base); font-size: 15px; font-weight: 700; line-height: 1.3; color: var(--vp-c-text-1); }
.mau-flow .on b { color: var(--vp-c-brand-1); }
.mau-flow small { font-size: 13px; line-height: 1.45; color: var(--vp-c-text-2); }
.mau-flow small a { color: var(--vp-c-brand-1); font-weight: 600; text-decoration: underline; text-underline-offset: 2px; }
@media (max-width: 560px) {
  .mau-flow { grid-template-columns: 1fr; gap: 20px; max-width: 280px; }
  .mau-flow::before { display: none; }
}
.mofa-rows.mau-docs { display: flex; flex-wrap: wrap; justify-content: center; }
.mofa-rows.mau-docs .mofa-row { flex: 0 1 calc((100% - 32px) / 3); min-width: 220px; }
@media (max-width: 640px) { .mofa-rows.mau-docs .mofa-row { flex-basis: 100%; } }
.mau-title { position: relative; display: inline-block; }
.mau-beta-badge { position: absolute; top: -14px; right: -34px; transform: rotate(12deg); padding: 3px 10px; border-radius: 8px; background: var(--vp-c-warning-2); color: #1b1b1f; font-family: var(--vp-font-family-base); font-size: 11px; font-weight: 800; letter-spacing: .08em; line-height: 1.3; text-transform: uppercase; box-shadow: 0 4px 12px rgba(0,0,0,.18); }
.mau-beta-note { margin: 8px 0 0; font-size: 13px; font-weight: 500; color: #B45309; }
.dark .mau-beta-note { color: #FBBF24; }
.mau-beta-note a { color: inherit; font-weight: 700; text-decoration: underline; }
@media (max-width: 640px) { .mau-beta-badge { top: -18px; right: 0; } }
</style>

<ClientOnly>
  <MauProfileGenerator />
</ClientOnly>

## Microsoft documentation {.mofa-h2}

<div class="mofa-rows rows-left mau-docs">
  <a class="mofa-row" href="https://learn.microsoft.com/en-us/microsoft-365-apps/mac/mau-preferences" target="_blank" rel="noopener"><i class="ic-fork"><svg viewBox="0 0 24 24"><path d="M4 6h10M4 12h10M4 18h6M15 17l2.5 2.5L22 15"/></svg></i><div><b>AutoUpdate preferences</b><span>Every key AutoUpdate reads, with types, defaults and allowed values.</span></div></a>
  <a class="mofa-row" href="https://learn.microsoft.com/en-us/microsoft-365-apps/mac/mau-deadline" target="_blank" rel="noopener"><i class="ic-globe"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg></i><div><b>Update deadlines</b><span>Forced updates by days or by date, and the countdown users see.</span></div></a>
  <a class="mofa-row" href="https://learn.microsoft.com/en-us/microsoft-365-apps/mac/mau-deferred-updates" target="_blank" rel="noopener"><i class="ic-refine"><svg viewBox="0 0 24 24"><path d="M12 4v11M7 10l5 5 5-5M4 19h16"/></svg></i><div><b>Deferred updates</b><span>Hold back updates per app by days or by version.</span></div></a>
  <a class="mofa-row" href="https://learn.microsoft.com/en-us/microsoft-365-apps/mac/update-office-for-mac-using-msupdate" target="_blank" rel="noopener"><i class="ic-bug"><svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="13" rx="2"/><path d="M8 21h8M12 17v4"/></svg></i><div><b>msupdate and app IDs</b><span>The Application ID for every app AutoUpdate manages.</span></div></a>
  <a class="mofa-row" href="https://learn.microsoft.com/en-us/microsoft-365-apps/mac/deploy-preferences-for-office-for-mac" target="_blank" rel="noopener"><i class="ic-chat"><svg viewBox="0 0 24 24"><path d="M12 3l8 3v6c0 4.5-3.2 8.3-8 9.5C7.2 20.3 4 16.5 4 12V6z"/><path d="M9 12l2 2 4-4"/></svg></i><div><b>Deploy preferences</b><span>How plist-based preferences are delivered through an MDM.</span></div></a>
</div>

<div class="mofa-related"><span>Related</span><a class="mofa-chip outline" href="/macos_tools/preconfigured_profiles">Preconfigured profiles</a><a class="mofa-chip outline" href="/macos_tools/profile_breakdown">Profile breakdown</a></div>

</div>
