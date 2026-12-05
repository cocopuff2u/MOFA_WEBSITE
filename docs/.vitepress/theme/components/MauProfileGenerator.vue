<script setup lang="ts">
// Microsoft AutoUpdate (com.microsoft.autoupdate2) profile generator.
// Builds a .mobileconfig or a bare .plist entirely in the browser. Key list follows
// Microsoft's MAU preference reference and the ProfileManifests MAU manifest.
import { ref, reactive, computed, watch, onMounted, onBeforeUnmount } from 'vue'

type KeyType = 'string' | 'bool' | 'int' | 'date'
type KeyDef = {
  key: string; type: KeyType; group: string; desc: string
  options?: string[]; min?: number; max?: number
  def?: string | number | boolean   // Microsoft's documented default
  start?: string | number | boolean // value pre-filled when added, if different
  deprecated?: string; url?: boolean; since?: string
}
type Pref = { key: string; type: KeyType; value: any; custom?: boolean }
type App = { name: string; path: string; appId: string; enabled: boolean; channel: string; deadline: number | ''; hide: boolean; custom?: boolean }
type Sched = { path: string; appId: string; date: string; version: string }
type Format = 'mobileconfig' | 'plist' | 'keys' | 'payload'
type Defer = { appId: string; mode: 'days' | 'version'; days: number | ''; version: string }

const CHANNELS = ['Current', 'CurrentThrottle', 'Preview', 'Beta', 'Custom']

const KEYS: KeyDef[] = [
  // Update behavior
  { key: 'ChannelName', type: 'string', group: 'Update behavior', options: CHANNELS, def: 'Current', desc: 'Update channel. Missing or invalid values fall back to Current. Production, External and InsiderFast are deprecated names for Current, Preview and Beta.' },
  { key: 'HowToCheck', type: 'string', group: 'Update behavior', options: ['AutomaticDownload', 'AutomaticCheck', 'Manual'], def: 'AutomaticDownload', desc: 'AutomaticDownload installs updates in the background. AutomaticCheck finds updates and opens the MAU window. Manual only updates MAU itself.' },
  { key: 'UpdateCheckInterval', type: 'int', group: 'Update behavior', min: 60, max: 4320, def: 780, desc: 'Minutes between update checks. Default 780 (13 hours). Use multiples of 60, no more than 4320.' },
  { key: 'EnableFallbackChannel', type: 'bool', group: 'Update behavior', def: true, desc: 'When the chosen channel (Beta, Preview, Custom) has no manifest for an app, look in Current instead.' },
  { key: 'UpdaterOptimization', type: 'string', group: 'Update behavior', options: ['Size', 'Network', 'CPU', 'None'], def: 'Size', desc: 'Size favors small binary deltas. CPU uses file-based deltas, useful when a security agent makes updates beachball. None downloads full updaters.' },
  { key: 'GuardAgainstAppModification', type: 'bool', group: 'Update behavior', def: false, desc: 'Keep a cached clone of each app. For when a security tool modifies installed apps and breaks delta updates.' },
  { key: 'ManifestServer', type: 'string', group: 'Update behavior', url: true, since: '4.79 (MDM profile only)', desc: 'URL of self-hosted manifests. Only used when ChannelName is Custom. Must come from an MDM profile (MAU 4.79+). Needs a trailing slash.' },
  { key: 'UpdateCache', type: 'string', group: 'Update behavior', url: true, desc: 'URL of a server hosting the update packages, to save internet bandwidth. Needs a trailing slash.' },
  // Deadlines
  { key: 'UpdateDeadline.DaysBeforeForcedQuit', type: 'int', group: 'Deadlines', min: 1, start: 7, desc: 'Force quit and update apps this many days after MAU first sees an update. Can also be set per app.' },
  { key: 'UpdateDeadline.StartAutomaticUpdates', type: 'int', group: 'Deadlines', min: 0, def: 3, desc: 'Days before the deadline when MAU switches to AutomaticDownload. Values under 3 count as 3; 0 turns deadline behavior off. Cannot exceed DaysBeforeForcedQuit.' },
  { key: 'UpdateDeadline.FinalCountDown', type: 'int', group: 'Deadlines', min: 10, max: 720, def: 60, desc: 'Minutes of countdown shown once the deadline is reached. Apps close when it ends.' },
  { key: 'UpdateDeadline.ShowRemainingDaysAndHours', type: 'bool', group: 'Deadlines', since: '4.78', def: false, desc: 'Show the time remaining instead of the target date in deadline dialogs (MAU 4.78+).' },
  { key: 'UpdateDeadline.DialogTitle', type: 'string', group: 'Deadlines', def: 'Your admin has setup a deadline for the updates.', desc: 'Custom title for the forced-update dialogs.' },
  // Deferrals
  { key: 'OptionalUpdatesDeferralsDays', type: 'int', group: 'Deferrals', since: '4.68.1', min: 1, max: 28, start: 7, desc: 'Hold back updates for this many days after release, for every app. Per-app values below take precedence. Critical updates are never deferred.' },
  // User experience
  { key: 'AcknowledgedDataCollectionPolicy', type: 'string', group: 'User experience', since: '4.12', options: ['RequiredDataOnly'], start: 'RequiredDataOnly', desc: 'Pre-accepts the required data notice. If missing, users are prompted and updates may not be offered.' },
  { key: 'EnableCheckForUpdatesButton', type: 'bool', group: 'User experience', def: true, desc: 'Set false to remove the Check for Updates and Update All buttons.' },
  { key: 'DisableInsiderCheckbox', type: 'bool', group: 'User experience', def: false, desc: 'Stop users picking the Beta or Preview channel in MAU.' },
  { key: 'DisableOptInNotification', type: 'bool', group: 'User experience', def: false, desc: 'Hide the "Turn On Automatic Updates" prompt when HowToCheck is AutomaticCheck.' },
  { key: 'IgnoreUIOpenAfterInstall', type: 'bool', group: 'User experience', def: false, desc: 'Do not open the MAU window after MAU is installed or updated.' },
  { key: 'DisableEndOfSupportNotifications', type: 'bool', group: 'User experience', def: false, desc: 'Turn off end-of-support notifications for the Office suite.' },
  { key: 'UpdateReadyReminderIntervalInHours', type: 'int', group: 'User experience', min: 12, max: 168, start: 24, desc: 'Hours between "update ready" message bars inside Microsoft 365 apps (12 to 168).' },
  // Troubleshooting
  { key: 'ExtendedLogging', type: 'bool', group: 'Troubleshooting', def: false, desc: 'Verbose logging to /Library/Logs/Microsoft/autoupdate.log. The log keeps the last 1 MB.' },
  // Legacy
  { key: 'UpdateCheckFrequency', type: 'int', group: 'Legacy', def: 720, deprecated: 'Replaced by UpdateCheckInterval.', desc: 'Old, misnamed check interval in minutes.' },
  { key: 'SendAllTelemetryEnabled', type: 'bool', group: 'Legacy', def: false, deprecated: 'Replaced by AcknowledgedDataCollectionPolicy in MAU 4.12.', desc: 'Send only minimal heartbeat data when false.' },
  { key: 'StartDaemonOnAppLaunch', type: 'bool', group: 'Legacy', def: true, deprecated: 'Not in the current Microsoft reference.', desc: 'Start the MAU daemon when an Office app launches.' },
  { key: 'DisableVoiceOverAccessibility', type: 'bool', group: 'Legacy', def: false, deprecated: 'Deprecated in MAU 4.70.', desc: 'Disabled VoiceOver features in MAU.' },
]
const GROUPS = ['Update behavior', 'Deadlines', 'Deferrals', 'User experience', 'Troubleshooting', 'Legacy']
const keyDef = (k: string) => KEYS.find(d => d.key === k)

// Microsoft Learn references
const MS = 'https://learn.microsoft.com/en-us/microsoft-365-apps/mac/'
const DOCS = {
  prefs: MS + 'mau-preferences',
  deadline: MS + 'mau-deadline',
  deferral: MS + 'mau-deferred-updates',
  appIds: MS + 'update-office-for-mac-using-msupdate',
  deploy: MS + 'deploy-preferences-for-office-for-mac',
}
const CHANNEL_HINT: Record<string, string> = {
  Current: 'The released builds everyone gets. Use this for most Macs.',
  Preview: 'Builds shortly before they reach Current. Good for a small test group.',
  Beta: 'Early Insider builds. Can be unstable; testers only.',
  CurrentThrottle: 'Current builds, released to your Macs gradually.',
  Custom: 'Pulls the update list from a server you host. Enter its address below.',
}
const INSTALL_HINT: Record<string, string> = {
  AutomaticDownload: 'Downloads and installs in the background with no user action.',
  AutomaticCheck: 'Finds updates and opens AutoUpdate so the user can install them.',
  Manual: 'Never installs app updates on its own. Only AutoUpdate updates itself.',
}
type Info = { value: string; title: string; tag?: string; body: string; old?: string }
const CHANNEL_INFO: Info[] = [
  { value: 'Current', title: 'Current', tag: 'Recommended', body: 'The fully released builds that every Microsoft 365 user gets. Supported for production. Pick this for nearly every Mac.', old: 'Formerly "Production".' },
  { value: 'Preview', title: 'Preview', tag: 'Pilot group', body: 'Builds that reach you shortly before they ship to Current. Supported, and a good way for IT or a pilot group to spot problems before everyone else gets the update.', old: 'Formerly "External" or Insider Slow.' },
  { value: 'Beta', title: 'Beta', tag: 'Testers only', body: 'The earliest Insider builds with the newest features. Expect bugs and frequent updates. Not meant for production Macs.', old: 'Formerly "InsiderFast".' },
  { value: 'CurrentThrottle', title: 'Current (throttled)', body: 'Current builds, released as a staged rollout instead of all at once. Rarely needed; most fleets should use Current.' },
  { value: 'Custom', title: 'Custom server', tag: 'Advanced', body: 'AutoUpdate reads its update list from a server you host, so you control exactly which versions are offered. You enter the server address right under the channel setting.' },
]
const INSTALL_INFO: Info[] = [
  { value: 'AutomaticDownload', title: 'Automatically', tag: 'Recommended', body: 'AutoUpdate checks on schedule, then downloads and installs updates in the background. Apps that are closed update silently. If an app is open, AutoUpdate waits or asks the user to close it.' },
  { value: 'AutomaticCheck', title: 'Notify the user', body: 'AutoUpdate checks on schedule and, when it finds updates, opens its window so the user can choose to install them. Nothing installs until the user clicks Update.', old: 'Formerly "Automatic".' },
  { value: 'Manual', title: 'Manually', body: 'AutoUpdate does not install app updates on its own. Users have to open it and check (Help → Check for Updates in any Office app). AutoUpdate still keeps itself up to date.' },
]
const adv = ref(false)
const showPreview = ref(false)
watch(adv, v => { showPreview.value = v })
// Simple mode shows the three everyday channels; Advanced shows all of them.
// A channel set elsewhere (import, Advanced) stays visible so the selection is never hidden.
const channelOptions = computed(() => CHANNEL_INFO.filter(o => adv.value || ['Current', 'Preview', 'Beta'].includes(o.value) || o.value === quick.channel))
function togglePop(k: 'channel' | 'install') {
  const open = !more[k]; more.channel = false; more.install = false; more[k] = open
}
function closePops() { more.channel = false; more.install = false }
function onKey(e: KeyboardEvent) { if (e.key === 'Escape') closePops() }
onMounted(() => { document.addEventListener('click', closePops); document.addEventListener('keydown', onKey) })
onBeforeUnmount(() => { document.removeEventListener('click', closePops); document.removeEventListener('keydown', onKey) })
const more = reactive({ channel: false, install: false, deadline: false })
const timeline = computed(() => {
  const d = Number(quick.forceDays) || 0
  const autoDay = Math.max(0, d - 3)
  return [
    { day: 'Day 0', text: ({
      AutomaticDownload: 'AutoUpdate finds the update and downloads it. Apps that are closed update right away in the background. Apps that are open wait until the user quits them, or the user can update from AutoUpdate.',
      AutomaticCheck: 'AutoUpdate finds the update and opens its window. Nothing installs until the user clicks Update.',
      Manual: 'AutoUpdate does not install the update on its own. Users can still open AutoUpdate and update whenever they like.',
    } as Record<string, string>)[quick.install] },
    ...(d > 3 ? [{ day: `Day ${autoDay}`, text: quick.install === 'AutomaticDownload'
      ? 'Install updates is already set to Automatically, so nothing changes here. AutoUpdate keeps installing in the background.'
      : 'AutoUpdate now installs this update automatically, no matter what Install updates is set to. The user no longer has to approve it.' }] : []),
    { day: `Day ${d}`, text: `Deadline. A ${Number(quick.countdown) || 60} minute countdown appears on any app still waiting to update.` },
    { day: 'Countdown ends', text: 'AutoUpdate quits the app, installs the update and the user can reopen it.' },
  ]
})
function docUrl(k: string) {
  const g = keyDef(k)?.group
  return g === 'Deadlines' ? DOCS.deadline : g === 'Deferrals' ? DOCS.deferral : DOCS.prefs
}

const MAU_PATH = '/Library/Application Support/Microsoft/MAU2.0/Microsoft AutoUpdate.app'
const CATALOG: { name: string; path: string; appId: string; core?: boolean }[] = [
  { name: 'Microsoft AutoUpdate', path: MAU_PATH, appId: 'MSau04', core: true },
  { name: 'Word', path: '/Applications/Microsoft Word.app', appId: 'MSWD2019', core: true },
  { name: 'Excel', path: '/Applications/Microsoft Excel.app', appId: 'XCEL2019', core: true },
  { name: 'PowerPoint', path: '/Applications/Microsoft PowerPoint.app', appId: 'PPT32019', core: true },
  { name: 'Outlook', path: '/Applications/Microsoft Outlook.app', appId: 'OPIM2019', core: true },
  { name: 'OneNote', path: '/Applications/Microsoft OneNote.app', appId: 'ONMC2019', core: true },
  { name: 'OneDrive', path: '/Applications/OneDrive.app', appId: 'ONDR18', core: true },
  { name: 'Teams', path: '/Applications/Microsoft Teams.app', appId: 'TEAMS21', core: true },
  { name: 'Defender for Endpoint', path: '/Applications/Microsoft Defender.app', appId: 'WDAV00' },
  { name: 'Company Portal', path: '/Applications/Company Portal.app', appId: 'IMCP01' },
  { name: 'Windows App', path: '/Applications/Windows App.app', appId: 'MSRD10' },
  { name: 'Microsoft 365 Copilot', path: '/Applications/Microsoft 365 Copilot.app', appId: 'MSCP10' },
  { name: 'Quick Assist', path: '/Applications/Microsoft Quick Assist.app', appId: 'MSQA01' },
  { name: 'Remote Help', path: '/Applications/Microsoft Remote Help.app', appId: 'MSRH01' },
  { name: 'Skype for Business (legacy)', path: '/Applications/Skype for Business.app', appId: 'MSFB16' },
]
const APP_IDS: [string, string][] = [
  ['MSau04', 'Microsoft AutoUpdate'], ['MSWD2019', 'Word'], ['XCEL2019', 'Excel'], ['PPT32019', 'PowerPoint'],
  ['OPIM2019', 'Outlook'], ['ONMC2019', 'OneNote'], ['ONDR18', 'OneDrive'], ['TEAMS21', 'Teams'],
  ['TEAMS10', 'Teams classic'], ['WDAV00', 'Defender for Endpoint'], ['WDAVCONSUMER', 'Defender for consumers'],
  ['WDAVSHIM', 'Defender shim'], ['IMCP01', 'Company Portal'], ['MSRD10', 'Windows App'], ['MSCP10', 'Microsoft 365 Copilot'],
  ['MSQA01', 'Quick Assist'], ['MSRH01', 'Remote Help'], ['OLIC02', 'Licensing helper'], ['MSFB16', 'Skype for Business'],
]
const appIdLabel = (id: string) => APP_IDS.find(a => a[0] === id)?.[1] || id

// ---------- Output formats ----------
// Generic formats that cover how MDMs accept custom settings.
const FORMATS: { id: Format; title: string; ext: string; when: string; domain?: boolean; tag?: string }[] = [
  { id: 'mobileconfig', title: 'Configuration profile', ext: '.mobileconfig', tag: 'Works everywhere', when: 'A complete, ready-to-upload profile. Every MDM accepts this.' },
  { id: 'plist', title: 'Preference file', ext: '.plist', domain: true, when: 'For MDMs that ask for a preference file and a domain.' },
  { id: 'keys', title: 'Keys only', ext: '.xml', domain: true, when: 'Just the keys and values, without the plist wrapper. For MDMs that reject a full plist.' },
  { id: 'payload', title: 'Payload to paste', ext: 'XML', when: 'A single payload dictionary, for MDMs with a box to paste custom settings into.' },
]
const fmt = computed(() => FORMATS.find(f => f.id === profile.format)!)
const FORMAT_LABEL: Record<Format, string> = { mobileconfig: '.mobileconfig', plist: '.plist', keys: '.xml (keys only)', payload: 'XML payload' }

// ---------- UUIDs ----------
function uuid(): string {
  const c = (globalThis as any).crypto
  if (c?.randomUUID) return c.randomUUID().toUpperCase()
  const b = new Uint8Array(16)
  if (c?.getRandomValues) c.getRandomValues(b); else for (let i = 0; i < 16; i++) b[i] = Math.floor(Math.random() * 256)
  b[6] = (b[6] & 0x0f) | 0x40; b[8] = (b[8] & 0x3f) | 0x80
  const h = Array.from(b, x => x.toString(16).padStart(2, '0')).join('')
  return `${h.slice(0, 8)}-${h.slice(8, 12)}-${h.slice(12, 16)}-${h.slice(16, 20)}-${h.slice(20)}`.toUpperCase()
}
const ids = reactive({ profile: uuid(), prefs: uuid(), login: uuid(), notif: uuid(), extras: uuid() })
function regenerate() { ids.profile = uuid(); ids.prefs = uuid(); ids.login = uuid(); ids.notif = uuid(); ids.extras = uuid() }

// ---------- State ----------
const profile = reactive({
  format: 'mobileconfig' as Format,
  style: 'native' as 'native' | 'custom',
  name: 'Microsoft AutoUpdate',
  org: '',
  description: 'Configures Microsoft AutoUpdate',
  identifier: '',
  scope: 'System',
  removalDisallowed: true,
  loginItems: true,
  notifications: true,
})
const prefs = ref<Pref[]>([])
const apps = ref<App[]>([])
const schedule = ref<Sched[]>([])
const defers = ref<Defer[]>([])

function blankApps(): App[] {
  return CATALOG.map(c => ({ name: c.name, path: c.path, appId: c.appId, enabled: false, channel: '', deadline: '', hide: false }))
}
function addPref(key: string, value?: any) {
  const d = keyDef(key)
  if (!d || prefs.value.some(p => p.key === key)) return
  prefs.value.push({ key, type: d.type, value: value ?? d.start ?? d.def ?? (d.type === 'bool' ? false : d.type === 'int' ? '' : '') })
}
// The simple screen: plain-language controls for the keys almost everyone sets.
const QUICK_KEYS = ['ManifestServer', 'ChannelName', 'HowToCheck', 'UpdateCheckInterval', 'UpdateDeadline.DaysBeforeForcedQuit', 'UpdateDeadline.FinalCountDown', 'AcknowledgedDataCollectionPolicy']
const quick = reactive({
  channel: 'Current',
  install: 'AutomaticDownload',
  forceOn: true,
  forceDays: 7 as number | '',
  countdown: 60 as number | '',
  checkHours: 4 as number | '',
  skipNotice: true,
  manifestServer: '',
})
function resetQuick() {
  Object.assign(quick, { channel: 'Current', install: 'AutomaticDownload', forceOn: true, forceDays: 7, countdown: 60, checkHours: 4, skipNotice: true, manifestServer: '' })
}

function loadPreset(kind: 'recommended' | 'blank') {
  prefs.value = []; schedule.value = []; defers.value = []
  apps.value = blankApps()
  resetQuick()
  if (kind === 'recommended') apps.value.forEach(a => { a.enabled = !!CATALOG.find(c => c.path === a.path)?.core })
}
loadPreset('recommended')

const newKey = ref('')
const availableByGroup = computed(() => GROUPS.map(g => ({
  group: g, keys: KEYS.filter(k => k.group === g && !QUICK_KEYS.includes(k.key) && !prefs.value.some(p => p.key === k.key)),
})).filter(g => g.keys.length))
function addSelected() { if (newKey.value) { addPref(newKey.value); newKey.value = '' } }
function addAllInGroup(g: string) { KEYS.filter(k => k.group === g && !k.deprecated).forEach(k => addPref(k.key)) }
function removePref(i: number) { prefs.value.splice(i, 1) }
function addAllKeys(legacy: boolean) { KEYS.filter(k => !QUICK_KEYS.includes(k.key) && (legacy || !k.deprecated)).forEach(k => addPref(k.key)) }

// Display helpers for the Advanced key list
const typeLabel = (t: KeyType) => ({ string: 'Text', int: 'Number', bool: 'On/off', date: 'Date' } as Record<KeyType, string>)[t]
function defLabel(k: string) {
  const d = keyDef(k)?.def
  if (d === undefined) return 'not set'
  if (typeof d === 'boolean') return d ? 'On' : 'Off'
  return String(d) + (unitLabel(k) ? ' ' + unitLabel(k).trim() : '')
}
function unitLabel(k: string) {
  if (k === 'UpdateCheckInterval' || k === 'UpdateCheckFrequency' || k === 'UpdateDeadline.FinalCountDown') return ' minutes'
  if (k === 'UpdateReadyReminderIntervalInHours') return ' hours'
  if (k.includes('Days') || k === 'UpdateDeadline.StartAutomaticUpdates') return ' days'
  return ''
}
function rangeLabel(k: string) {
  const d = keyDef(k)
  if (!d || (d.min === undefined && d.max === undefined)) return ''
  if (d.min !== undefined && d.max !== undefined) return `Range ${d.min} to ${d.max}`
  return d.min !== undefined ? `At least ${d.min}` : `At most ${d.max}`
}
const isWide = (p: Pref) => (p.type === 'string' && !keyDef(p.key)?.options) || (keyDef(p.key)?.options?.length ?? 0) > 4

const custom = reactive({ key: '', type: 'string' as KeyType })
function addCustom() {
  const k = custom.key.trim()
  if (!k || prefs.value.some(p => p.key === k) || ['Applications', 'UpdateDeadline.ApplicationsForcedUpdateSchedule', 'OptionalUpdatesDeferrals'].includes(k)) return
  prefs.value.push({ key: k, type: custom.type, value: custom.type === 'bool' ? false : '', custom: true })
  custom.key = ''
}

function addCustomApp() { apps.value.push({ name: 'Custom app', path: '/Applications/', appId: '', enabled: true, channel: '', deadline: '', hide: false, custom: true }) }
function removeApp(i: number) { apps.value.splice(i, 1) }
function setAllApps(on: boolean) { apps.value.forEach(a => { a.enabled = on }) }
const enabledCount = computed(() => apps.value.filter(a => a.enabled).length)
const allOn = computed(() => apps.value.length > 0 && enabledCount.value === apps.value.length)
function setAllDeadlines(v: number | '') { apps.value.filter(a => a.enabled).forEach(a => { a.deadline = v }) }
const bulkDeadline = ref<number | ''>(14)

function addSchedule() { schedule.value.push({ path: '/Applications/Microsoft Word.app', appId: 'MSWD2019', date: '', version: '' }) }
function schedPick(s: Sched, path: string) { s.path = path; const c = CATALOG.find(x => x.path === path); if (c) s.appId = c.appId }

function addDefer() {
  const used = new Set(defers.value.map(d => d.appId))
  const next = APP_IDS.find(a => !used.has(a[0]))
  if (next) defers.value.push({ appId: next[0], mode: 'days', days: 7, version: '' })
}

// ---------- Build the preference dictionary ----------
type PDate = { __date: string }
function prefDict(): Record<string, any> {
  const out: Record<string, any> = {}
  const num = (v: any) => (v === '' || v === null || isNaN(Number(v)) ? null : Math.trunc(Number(v)))
  if (quick.skipNotice) out.AcknowledgedDataCollectionPolicy = 'RequiredDataOnly'
  out.ChannelName = quick.channel
  if (quick.channel === 'Custom' && quick.manifestServer.trim()) out.ManifestServer = quick.manifestServer.trim()
  out.HowToCheck = quick.install
  if (num(quick.checkHours)) out.UpdateCheckInterval = num(quick.checkHours)! * 60
  if (quick.forceOn) {
    if (num(quick.forceDays)) out['UpdateDeadline.DaysBeforeForcedQuit'] = num(quick.forceDays)
    if (num(quick.countdown)) out['UpdateDeadline.FinalCountDown'] = num(quick.countdown)
  }
  for (const p of prefs.value) {
    if (QUICK_KEYS.includes(p.key)) continue
    if (p.type === 'int') { if (p.value === '' || p.value === null || isNaN(Number(p.value))) continue; out[p.key] = Math.trunc(Number(p.value)) }
    else if (p.type === 'bool') out[p.key] = !!p.value
    else if (p.type === 'date') { if (p.value) out[p.key] = { __date: toUtc(p.value) } as PDate }
    else out[p.key] = String(p.value ?? '')
  }
  const enabled = apps.value.filter(a => a.enabled && a.path.trim())
  if (enabled.length) {
    const a: Record<string, any> = {}
    for (const x of enabled) {
      const d: Record<string, any> = { 'Application ID': x.appId.trim() }
      if (x.channel) d.ChannelName = x.channel
      if (x.deadline !== '' && x.deadline !== null && !isNaN(Number(x.deadline))) d['UpdateDeadline.DaysBeforeForcedQuit'] = Math.trunc(Number(x.deadline))
      if (x.hide) d.HideOnGUI = true
      a[x.path.trim()] = d
    }
    out.Applications = a
  }
  const sch = schedule.value.filter(s => s.path.trim() && s.appId.trim())
  if (sch.length) {
    const s: Record<string, any> = {}
    for (const x of sch) {
      const d: Record<string, any> = { 'Application ID': x.appId.trim() }
      if (x.date) d.ForcedUpdateDate = { __date: toUtc(x.date) } as PDate
      if (x.version.trim()) d.ForcedUpdateVersion = x.version.trim()
      s[x.path.trim()] = d
    }
    out['UpdateDeadline.ApplicationsForcedUpdateSchedule'] = s
  }
  const dd = defers.value.filter(d => d.mode === 'days' && d.appId && d.days !== '' && !isNaN(Number(d.days))).map(d => ({ appId: d.appId, value: d.days }))
  const dv = defers.value.filter(d => d.mode === 'version' && d.appId && d.version.trim()).map(d => ({ appId: d.appId, value: d.version }))
  if (dd.length || dv.length) {
    const o: Record<string, any> = {}
    if (dd.length) o.DeferralDays = Object.fromEntries(dd.map(d => [d.appId, Math.trunc(Number(d.value))]))
    if (dv.length) o.DeferralVersions = Object.fromEntries(dv.map(d => [d.appId, String(d.value).trim()]))
    out.OptionalUpdatesDeferrals = o
  }
  return out
}
function toUtc(local: string): string {
  // datetime-local value "YYYY-MM-DDTHH:MM" is treated as UTC, as MAU expects
  if (/Z$/.test(local)) return local
  return (local.length === 16 ? local + ':00' : local) + 'Z'
}

// ---------- Plist serializer ----------
const esc = (s: string) => s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
function ser(v: any, ind: string): string {
  const n = ind + '\t'
  if (typeof v === 'boolean') return `${ind}<${v}/>`
  if (typeof v === 'number') return `${ind}<integer>${v}</integer>`
  if (typeof v === 'string') return `${ind}<string>${esc(v)}</string>`
  if (Array.isArray(v)) return v.length ? `${ind}<array>\n${v.map(x => ser(x, n)).join('\n')}\n${ind}</array>` : `${ind}<array/>`
  if (v && typeof v === 'object' && '__date' in v) return `${ind}<date>${esc(v.__date)}</date>`
  const ks = Object.keys(v)
  if (!ks.length) return `${ind}<dict/>`
  return `${ind}<dict>\n${ks.map(k => `${n}<key>${esc(k)}</key>\n${ser(v[k], n)}`).join('\n')}\n${ind}</dict>`
}
const HEAD = '<?xml version="1.0" encoding="UTF-8"?>\n<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">\n<plist version="1.0">\n'
const wrap = (root: any) => HEAD + ser(root, '') + '\n</plist>\n'

const profId = computed(() => profile.identifier.trim() || ids.profile)
function meta(type: string, name: string, id: string) {
  const org = profile.org.trim()
  return {
    PayloadDisplayName: name, PayloadIdentifier: `${profId.value}.${id}`,
    ...(org ? { PayloadOrganization: org } : {}),
    PayloadType: type, PayloadUUID: id, PayloadVersion: 1,
  }
}
// Login Items and notifications are Apple MDM payloads, not app preferences.
function extraPayloads(): any[] {
  const out: any[] = []
  if (profile.loginItems) out.push({
    ...meta('com.apple.servicemanagement', 'Managed Login Items', ids.login),
    Rules: [
      { RuleType: 'LabelPrefix', RuleValue: 'com.microsoft.update' },
      { RuleType: 'Label', RuleValue: 'com.microsoft.office.licensingV2.helper' },
    ],
  })
  if (profile.notifications) out.push({
    ...meta('com.apple.notificationsettings', 'Notifications', ids.notif),
    NotificationSettings: [{
      AlertType: 1, BadgesEnabled: true, BundleIdentifier: 'com.microsoft.autoupdate2', CriticalAlertEnabled: true,
      NotificationsEnabled: true, ShowInLockScreen: true, ShowInNotificationCenter: true, SoundsEnabled: true,
    }],
  })
  return out
}
function profileWrap(content: any[], name: string, identifier: string, uuidv: string, description: string) {
  const org = profile.org.trim()
  return wrap({
    PayloadContent: content,
    PayloadDescription: description,
    PayloadDisplayName: name,
    PayloadEnabled: true,
    PayloadIdentifier: identifier,
    ...(org ? { PayloadOrganization: org } : {}),
    PayloadRemovalDisallowed: profile.removalDisallowed,
    PayloadScope: profile.scope,
    PayloadType: 'Configuration',
    PayloadUUID: uuidv,
    PayloadVersion: 1,
  })
}

const output = computed(() => {
  const dict = prefDict()
  if (profile.format === 'plist') return wrap(dict)
  if (profile.format === 'keys') return Object.keys(dict).map(k => `<key>${esc(k)}</key>\n${ser(dict[k], '')}`).join('\n') + '\n'
  if (profile.format === 'payload') return ser({ ...meta('com.microsoft.autoupdate2', 'Microsoft AutoUpdate', ids.prefs), ...dict }, '') + '\n'
  const content: any[] = []
  if (profile.style === 'native') {
    content.push({ ...meta('com.microsoft.autoupdate2', 'Microsoft AutoUpdate', ids.prefs), ...dict })
  } else {
    content.push({
      ...meta('com.apple.ManagedClient.preferences', 'Custom Settings', ids.prefs),
      PayloadContent: { 'com.microsoft.autoupdate2': { Forced: [{ mcx_preference_settings: dict }] } },
    })
  }
  content.push(...extraPayloads())
  return profileWrap(content, profile.name || 'Microsoft AutoUpdate', profId.value, ids.profile, profile.description)
})

// Companion profile for formats that cannot carry Apple payloads
const needsExtras = computed(() => profile.format !== 'mobileconfig' && (profile.loginItems || profile.notifications))
const extrasName = computed(() => `${profile.name || 'Microsoft AutoUpdate'} - Login Items and Notifications`)
const extrasOutput = computed(() => profileWrap(extraPayloads(), extrasName.value, `${profId.value}.extras`, ids.extras, 'Keeps the Microsoft AutoUpdate helper running and allows its notifications.'))
const extrasFileName = computed(() => extrasName.value.replace(/[^\w.-]+/g, '_').replace(/^_+|_+$/g, '') + '.mobileconfig')
function saveFile(text: string, name: string, type: string) {
  const blob = new Blob([text], { type })
  const a = document.createElement('a')
  a.href = URL.createObjectURL(blob); a.download = name
  document.body.appendChild(a); a.click(); a.remove()
  setTimeout(() => URL.revokeObjectURL(a.href), 1000)
}
function downloadExtras() { saveFile(extrasOutput.value, extrasFileName.value, 'application/x-apple-aspen-config') }

// ---------- Warnings ----------
const warnings = computed(() => {
  const w: string[] = []
  const get = (k: string) => prefs.value.find(p => p.key === k)
  const ch = quick.channel
  const ms = quick.manifestServer.trim()
  if (ch === 'Custom' && !ms) w.push('Custom server is picked but no server URL is set.')
  if (ch === 'Custom' && ms && !/^https?:\/\//i.test(ms)) w.push('The custom server URL should start with https://.')
  if (ch === 'Custom' && ms && !ms.endsWith('/')) w.push('The custom server URL needs a trailing slash.')
  for (const p of prefs.value) {
    const d = keyDef(p.key)
    if (!d) continue
    if (d.url && p.value && !String(p.value).endsWith('/')) w.push(`${p.key} should end with a trailing slash.`)
    if (d.type === 'int' && p.value !== '') {
      const n = Number(p.value)
      if (d.min !== undefined && n < d.min) w.push(`${p.key} is below the minimum of ${d.min}.`)
      if (d.max !== undefined && n > d.max) w.push(`${p.key} is above the maximum of ${d.max}.`)
    }
    if (d.deprecated) w.push(`${p.key} is legacy: ${d.deprecated}`)
  }
  const start = Number(get('UpdateDeadline.StartAutomaticUpdates')?.value)
  const days = quick.forceOn ? Number(quick.forceDays) : 0
  if (start && days && start > days) w.push('StartAutomaticUpdates cannot be larger than the forced update days.')
  if (quick.forceOn && quick.countdown !== '' && (Number(quick.countdown) < 10 || Number(quick.countdown) > 720)) w.push('The countdown must be between 10 and 720 minutes.')
  if (quick.checkHours !== '' && Number(quick.checkHours) * 60 > 4320) w.push('Checking less often than every 72 hours is not recommended.')
  const en = apps.value.filter(a => a.enabled)
  if (en.some(a => !a.appId.trim())) w.push('Every registered app needs an Application ID.')
  const paths = en.map(a => a.path.trim())
  if (new Set(paths).size !== paths.length) w.push('Two registered apps share the same path; only the last one is kept.')
  if (!en.length) w.push('No apps are registered. MAU may not update apps a user has never opened.')
  if (schedule.value.some(s => !s.date || !s.version.trim())) w.push('Each forced update schedule entry needs a date and a version.')
  return w
})

// ---------- Output actions ----------
const fileName = computed(() => {
  const base = (profile.name || 'Microsoft AutoUpdate').replace(/[^\w.-]+/g, '_').replace(/^_+|_+$/g, '') || 'mau'
  return ({ plist: 'com.microsoft.autoupdate2.plist', keys: 'com.microsoft.autoupdate2.xml', payload: 'com.microsoft.autoupdate2-payload.xml', mobileconfig: `${base}.mobileconfig` } as Record<Format, string>)[profile.format]
})
function download() {
  const blob = new Blob([output.value], { type: profile.format === 'mobileconfig' ? 'application/x-apple-aspen-config' : profile.format === 'plist' ? 'application/x-plist' : 'application/xml' })
  const a = document.createElement('a')
  a.href = URL.createObjectURL(blob); a.download = fileName.value
  document.body.appendChild(a); a.click(); a.remove()
  setTimeout(() => URL.revokeObjectURL(a.href), 1000)
}
const copied = ref(false)
async function copy() {
  try { await navigator.clipboard.writeText(output.value); copied.value = true; setTimeout(() => (copied.value = false), 1500) } catch { /* ignore */ }
}

// ---------- Import ----------
const importMsg = ref('')
function parseNode(el: Element): any {
  switch (el.tagName) {
    case 'dict': {
      const o: Record<string, any> = {}
      const kids = Array.from(el.children)
      for (let i = 0; i < kids.length; i += 2) if (kids[i].tagName === 'key' && kids[i + 1]) o[kids[i].textContent || ''] = parseNode(kids[i + 1])
      return o
    }
    case 'array': return Array.from(el.children).map(parseNode)
    case 'integer': return parseInt(el.textContent || '0', 10)
    case 'real': return parseFloat(el.textContent || '0')
    case 'true': return true
    case 'false': return false
    case 'date': return { __date: (el.textContent || '').trim() }
    default: return el.textContent || ''
  }
}
function findPrefs(root: any): any {
  if (!root || typeof root !== 'object') return null
  if (Array.isArray(root.PayloadContent)) {
    for (const p of root.PayloadContent) {
      if (p.PayloadType === 'com.microsoft.autoupdate2') return p
      const mcx = p.PayloadContent?.['com.microsoft.autoupdate2']
      if (mcx) return (mcx.Forced?.[0] || mcx['Set-Once']?.[0] || mcx.Often?.[0])?.mcx_preference_settings || null
    }
    return null
  }
  return root
}
function dateToLocal(d: any): string { const s = d?.__date || ''; return s.replace(/Z$/, '').slice(0, 16) }
async function onImport(e: Event) {
  const f = (e.target as HTMLInputElement).files?.[0]
  if (!f) return
  try {
    const doc = new DOMParser().parseFromString(await f.text(), 'application/xml')
    const top = doc.querySelector('plist > *')
    if (!top || doc.querySelector('parsererror')) throw new Error('Not an XML plist. Signed or binary files cannot be read.')
    const root = parseNode(top)
    const p = findPrefs(root)
    if (!p) throw new Error('No com.microsoft.autoupdate2 settings found.')
    loadPreset('blank')
    Object.assign(quick, {
      channel: p.ChannelName || 'Current',
      install: p.HowToCheck || 'AutomaticDownload',
      checkHours: typeof p.UpdateCheckInterval === 'number' ? Math.max(1, Math.round(p.UpdateCheckInterval / 60)) : '',
      forceOn: typeof p['UpdateDeadline.DaysBeforeForcedQuit'] === 'number',
      forceDays: p['UpdateDeadline.DaysBeforeForcedQuit'] ?? 7,
      countdown: p['UpdateDeadline.FinalCountDown'] ?? 60,
      skipNotice: p.AcknowledgedDataCollectionPolicy === 'RequiredDataOnly',
      manifestServer: p.ManifestServer || '',
    })
    if (Array.isArray(root.PayloadContent)) {
      profile.name = root.PayloadDisplayName || profile.name
      profile.org = root.PayloadOrganization || ''
      profile.description = root.PayloadDescription || ''
      profile.scope = root.PayloadScope || 'System'
      profile.removalDisallowed = !!root.PayloadRemovalDisallowed
      profile.style = root.PayloadContent.some((x: any) => x.PayloadType === 'com.microsoft.autoupdate2') ? 'native' : 'custom'
      profile.loginItems = root.PayloadContent.some((x: any) => x.PayloadType === 'com.apple.servicemanagement')
      profile.notifications = root.PayloadContent.some((x: any) => x.PayloadType === 'com.apple.notificationsettings')
    }
    for (const [k, v] of Object.entries<any>(p)) {
      if (k.startsWith('Payload') || QUICK_KEYS.includes(k)) continue
      if (k === 'Applications') {
        for (const [path, d] of Object.entries<any>(v)) {
          let a = apps.value.find(x => x.path === path)
          if (!a) { a = { name: path.split('/').pop()?.replace(/\.app$/, '') || 'App', path, appId: '', enabled: true, channel: '', deadline: '', hide: false, custom: true }; apps.value.push(a) }
          a.enabled = true; a.appId = d['Application ID'] || a.appId
          a.channel = d.ChannelName || ''; a.hide = !!d.HideOnGUI
          a.deadline = typeof d['UpdateDeadline.DaysBeforeForcedQuit'] === 'number' ? d['UpdateDeadline.DaysBeforeForcedQuit'] : ''
        }
      } else if (k === 'UpdateDeadline.ApplicationsForcedUpdateSchedule') {
        for (const [path, d] of Object.entries<any>(v)) schedule.value.push({ path, appId: d['Application ID'] || '', date: dateToLocal(d.ForcedUpdateDate), version: d.ForcedUpdateVersion || '' })
      } else if (k === 'OptionalUpdatesDeferrals') {
        for (const [id, n] of Object.entries<any>(v.DeferralDays || {})) defers.value.push({ appId: id, mode: 'days', days: n, version: '' })
        for (const [id, s] of Object.entries<any>(v.DeferralVersions || {})) defers.value.push({ appId: id, mode: 'version', days: '', version: String(s) })
      } else {
        const d = keyDef(k)
        const type: KeyType = d?.type || (typeof v === 'boolean' ? 'bool' : typeof v === 'number' ? 'int' : v?.__date ? 'date' : 'string')
        prefs.value.push({ key: k, type, value: type === 'date' ? dateToLocal(v) : v, custom: !d })
      }
    }
    importMsg.value = `Imported ${f.name}. New UUIDs were generated.`
    regenerate()
  } catch (err: any) {
    importMsg.value = err?.message || 'Could not read that file.'
  } finally { (e.target as HTMLInputElement).value = '' }
}

watch(() => profile.format, f => { if (f !== 'mobileconfig') profile.style = 'native' })
</script>

<template>
  <div class="mau-gen">
    <div class="mg-mode" role="tablist" aria-label="Mode">
      <button role="tab" :aria-selected="!adv" :class="{ on: !adv }" @click="adv = false">Simple<small>The settings most people need</small></button>
      <button role="tab" :aria-selected="adv" :class="{ on: adv }" @click="adv = true">Advanced<small>Every key, per-app options, import</small></button>
    </div>
    <!-- Step 1: name -->
    <section class="mg-card">
      <h3><span class="mg-num">1</span> Name it</h3>
      <div class="mg-grid">
        <label>Profile name<input v-model="profile.name" /></label>
        <label>Organization<input v-model="profile.org" placeholder="Optional" /></label>
      </div>
      <p class="mg-hint">Shown in System Settings → Device Management and in your MDM. Used as the file name too.</p>
      <div v-if="adv" class="mg-adv-sec">
        <div class="mg-toolbar">
          <label class="mg-btn small">Import existing profile<input type="file" accept=".mobileconfig,.plist,.xml" hidden @change="onImport" /></label>
          <button class="mg-btn small" @click="loadPreset('recommended')">Reset everything</button>
          <span v-if="importMsg" class="mg-note">{{ importMsg }}</span>
        </div>
        <div class="mg-grid">
          <label class="span2">Description<input v-model="profile.description" /></label>
          <label>Identifier<input v-model="profile.identifier" :placeholder="ids.profile" /></label>
          <label>Scope<select v-model="profile.scope"><option>System</option><option>User</option></select></label>
          <label v-if="profile.format === 'mobileconfig'">Payload style
            <select v-model="profile.style">
              <option value="native">Native: com.microsoft.autoupdate2</option>
              <option value="custom">Custom Settings: ManagedClient.preferences</option>
            </select>
          </label>
        </div>
        <div v-if="profile.format === 'mobileconfig'" class="mg-checks">
          <label><input type="checkbox" v-model="profile.removalDisallowed" /> Prevent removal</label>
        </div>
        <div class="mg-uuids">
          <span><b>Profile UUID</b> <code>{{ ids.profile }}</code></span>
          <span><b>Payload UUID</b> <code>{{ ids.prefs }}</code></span>
          <button class="mg-btn small" @click="regenerate">New UUIDs</button>
        </div>
      </div>
    </section>

    <!-- Step 2: the settings most people need -->
    <section class="mg-card">
      <h3><span class="mg-num">2</span> Choose how updates work <a class="mg-doc" :href="DOCS.prefs" target="_blank" rel="noopener">Microsoft docs ↗</a></h3>
      <p class="mg-group">Updates</p>
      <div class="mg-list">
        <div class="mg-set">
          <div class="mg-set-label">
            <b>Update channel</b>
            <p>{{ CHANNEL_HINT[quick.channel] }}</p>
            <span class="mg-set-meta"><code>ChannelName</code><span class="mg-default">Microsoft default: Current</span><span class="mg-pop-wrap"><button class="mg-more" :aria-expanded="more.channel" @click.stop="togglePop('channel')">Compare options</button>
              <div v-if="more.channel" class="mg-pop" role="dialog" aria-label="Update channels" @click.stop>
                <div class="mg-pop-head"><b>Update channels</b><button class="mg-x" aria-label="Close" @click="more.channel = false">×</button></div>
                <button v-for="o in channelOptions" :key="o.value" class="mg-pop-opt" :class="{ on: quick.channel === o.value }" @click="quick.channel = o.value; more.channel = false">
                  <b>{{ o.title }} <em v-if="o.tag">{{ o.tag }}</em></b>
                  <span>{{ o.body }}</span>
                </button>
                <p v-if="!adv" class="mg-pop-foot">Current (throttled) and Custom server are in Advanced mode.</p>
              </div></span></span>
          </div>
          <div class="mg-pills" role="radiogroup" aria-label="Update channel">
            <button v-for="o in channelOptions" :key="o.value" role="radio" :aria-checked="quick.channel === o.value" :class="{ on: quick.channel === o.value }" @click="quick.channel = o.value">{{ o.title }}</button>
          </div>
        </div>

        <div v-if="quick.channel === 'Custom'" class="mg-set sub">
          <div class="mg-set-label">
            <b>Custom server URL</b>
            <p>Where your manifests are hosted. Must start with https:// and end with a slash. Works only from an MDM profile.</p>
            <span class="mg-set-meta"><code>ManifestServer</code><span class="mg-default">Needs MAU 4.79 or later</span></span>
          </div>
          <input class="mg-url" v-model="quick.manifestServer" placeholder="https://updates.example.com/mau/" aria-label="Custom server URL" />
        </div>
        <div class="mg-set">
          <div class="mg-set-label">
            <b>Install updates</b>
            <p>{{ INSTALL_HINT[quick.install] }}</p>
            <span class="mg-set-meta"><code>HowToCheck</code><span class="mg-default">Microsoft default: Automatically</span><span class="mg-pop-wrap"><button class="mg-more" :aria-expanded="more.install" @click.stop="togglePop('install')">Compare options</button>
              <div v-if="more.install" class="mg-pop" role="dialog" aria-label="Install options" @click.stop>
                <div class="mg-pop-head"><b>Install options</b><button class="mg-x" aria-label="Close" @click="more.install = false">×</button></div>
                <button v-for="o in INSTALL_INFO" :key="o.value" class="mg-pop-opt" :class="{ on: quick.install === o.value }" @click="quick.install = o.value; more.install = false">
                  <b>{{ o.title }} <em v-if="o.tag">{{ o.tag }}</em></b>
                  <span>{{ o.body }}</span>
                </button>
                <p class="mg-pop-foot">With a deadline on, the update installs automatically in the last 3 days before it, no matter which option is picked here.</p>
              </div></span></span>
          </div>
          <div class="mg-pills" role="radiogroup" aria-label="Install updates">
            <button v-for="o in INSTALL_INFO" :key="o.value" role="radio" :aria-checked="quick.install === o.value" :class="{ on: quick.install === o.value }" @click="quick.install = o.value">{{ o.title }}</button>
          </div>
        </div>

        <div class="mg-set">
          <div class="mg-set-label">
            <b>Check for updates every</b>
            <p>How often AutoUpdate looks for new versions. 4 hours is a common choice.</p>
            <span class="mg-set-meta"><code>UpdateCheckInterval</code><span class="mg-default">Microsoft default: 13 hours</span></span>
          </div>
          <span class="mg-unit"><input type="number" min="1" max="72" v-model.number="quick.checkHours" aria-label="Hours between checks" /> hours</span>
        </div>
      </div>

      <p class="mg-group">Mac settings <span class="mg-group-note">Apple payloads, not AutoUpdate keys</span></p>
      <div class="mg-list">
        <div class="mg-set">
          <div class="mg-set-label">
            <b>Keep AutoUpdate running</b>
            <p>Manages AutoUpdate's background helper in Login Items, so users can't turn it off and stop updates.</p>
            <span class="mg-set-meta"><code>com.apple.servicemanagement</code><span class="mg-default">macOS 13 or later</span></span>
          </div>
          <label class="mg-sw"><input type="checkbox" v-model="profile.loginItems" aria-label="Keep AutoUpdate running" /><span></span></label>
        </div>
        <div class="mg-set">
          <div class="mg-set-label">
            <b>Allow AutoUpdate notifications</b>
            <p>Turns on AutoUpdate's alerts, so users see update and deadline messages without being asked to allow them.</p>
            <span class="mg-set-meta"><code>com.apple.notificationsettings</code></span>
          </div>
          <label class="mg-sw"><input type="checkbox" v-model="profile.notifications" aria-label="Allow AutoUpdate notifications" /><span></span></label>
        </div>
      </div>

      <p class="mg-group">Deadline <a class="mg-doc" :href="DOCS.deadline" target="_blank" rel="noopener">How deadlines work ↗</a></p>
      <div class="mg-list">
        <div class="mg-set">
          <div class="mg-set-label">
            <b>Force updates after a deadline</b>
            <p>Users get time to update on their own. After the deadline, AutoUpdate quits the app and installs the update.</p>
            <span class="mg-set-meta"><span class="mg-default">Microsoft default: off, no deadline</span><button v-if="quick.forceOn" class="mg-more" :aria-expanded="more.deadline" @click="more.deadline = !more.deadline">{{ more.deadline ? 'Hide timeline' : 'Show the timeline' }}</button></span>
          </div>
          <label class="mg-sw"><input type="checkbox" v-model="quick.forceOn" aria-label="Force updates after a deadline" /><span></span></label>
        </div>
        <div v-if="quick.forceOn && more.deadline" class="mg-explain">
          <ol class="mg-timeline">
            <li v-for="t in timeline" :key="t.day"><b>{{ t.day }}</b><span>{{ t.text }}</span></li>
          </ol>
        </div>
        <template v-if="quick.forceOn">
          <div class="mg-set sub">
            <div class="mg-set-label">
              <b>Force after</b>
              <p>Days after AutoUpdate first sees an update.</p>
              <span class="mg-set-meta"><code>UpdateDeadline.DaysBeforeForcedQuit</code><span class="mg-default">Microsoft default: none</span></span>
            </div>
            <span class="mg-unit"><input type="number" min="1" v-model.number="quick.forceDays" aria-label="Days before forced update" /> days</span>
          </div>
          <div class="mg-set sub">
            <div class="mg-set-label">
              <b>Countdown before quitting apps</b>
              <p>Warning shown when the deadline arrives (10 to 720 minutes).</p>
              <span class="mg-set-meta"><code>UpdateDeadline.FinalCountDown</code><span class="mg-default">Microsoft default: 60 minutes</span></span>
            </div>
            <span class="mg-unit"><input type="number" min="10" max="720" v-model.number="quick.countdown" aria-label="Countdown minutes" /> minutes</span>
          </div>
        </template>
      </div>

      <p class="mg-group">Privacy</p>
      <div class="mg-list">
        <div class="mg-set">
          <div class="mg-set-label">
            <b>Skip the data collection notice</b>
            <p>Accepts the required data notice for users, so they aren't prompted and updates aren't held up.</p>
            <span class="mg-set-meta"><code>AcknowledgedDataCollectionPolicy</code><span class="mg-default">Microsoft default: not set, users are prompted</span></span>
          </div>
          <label class="mg-sw"><input type="checkbox" v-model="quick.skipNotice" aria-label="Skip the data collection notice" /><span></span></label>
        </div>
      </div>
      <div v-if="adv" class="mg-adv-sec">
        <h4>More AutoUpdate settings</h4>
        <p class="mg-help">Add any other <code>com.microsoft.autoupdate2</code> key. Each one shows what it does and Microsoft's default.</p>
        <div class="mg-add-row">
        <select class="mg-add-key" v-model="newKey" @change="addSelected" aria-label="Add a setting">
          <option value="">+ Add a setting…</option>
          <optgroup v-for="g in availableByGroup" :key="g.group" :label="g.group">
            <option v-for="k in g.keys" :key="k.key" :value="k.key">{{ k.key }}{{ k.deprecated ? ' (legacy)' : '' }}</option>
          </optgroup>
        </select>
        <button class="mg-btn small" @click="addAllKeys(false)">Add all</button>
        <button class="mg-btn small" @click="addAllKeys(true)">Add all + legacy</button>
        <button v-if="prefs.length" class="mg-btn small" @click="prefs = []">Remove all</button>
        </div>

        <div v-if="prefs.length" class="mg-list mg-keys">
          <div v-for="(p, i) in prefs" :key="p.key" class="mg-set" :class="{ wide: isWide(p), legacy: keyDef(p.key)?.deprecated }">
            <div class="mg-set-label">
              <b class="mg-keyname">{{ p.key }}<span v-if="keyDef(p.key)?.deprecated" class="mg-badge">Legacy</span><span v-if="p.custom" class="mg-badge">Custom</span></b>
              <p>{{ keyDef(p.key)?.desc || 'Custom key, written exactly as entered.' }}</p>
              <p v-if="keyDef(p.key)?.deprecated" class="mg-legacy-note">{{ keyDef(p.key)?.deprecated }}</p>
              <span class="mg-set-meta">
                <span class="mg-default">{{ typeLabel(p.type) }}</span>
                <span v-if="!p.custom" class="mg-default">Microsoft default: {{ defLabel(p.key) }}</span>
                <span v-if="rangeLabel(p.key)" class="mg-default">{{ rangeLabel(p.key) }}</span>
                <span v-if="keyDef(p.key)?.since" class="mg-default">Needs MAU {{ keyDef(p.key)?.since }}</span>
                <a v-if="!p.custom" class="mg-doc" :href="docUrl(p.key)" target="_blank" rel="noopener">Docs ↗</a>
              </span>
            </div>
            <div class="mg-set-ctrl">
              <div v-if="keyDef(p.key)?.options && keyDef(p.key)!.options!.length <= 4" class="mg-pills" role="radiogroup" :aria-label="p.key">
                <button v-for="o in keyDef(p.key)!.options" :key="o" role="radio" :aria-checked="p.value === o" :class="{ on: p.value === o }" @click="p.value = o">{{ o }}</button>
              </div>
              <select v-else-if="keyDef(p.key)?.options" v-model="p.value" :aria-label="p.key">
                <option v-for="o in keyDef(p.key)!.options" :key="o">{{ o }}</option>
              </select>
              <span v-else-if="p.type === 'bool'" class="mg-sw-wrap">
                <span class="mg-sw-text">{{ p.value ? 'On' : 'Off' }}</span>
                <label class="mg-sw"><input type="checkbox" v-model="p.value" :aria-label="p.key" /><span></span></label>
              </span>
              <span v-else-if="p.type === 'int'" class="mg-unit"><input type="number" v-model.number="p.value" :min="keyDef(p.key)?.min" :max="keyDef(p.key)?.max" :aria-label="p.key" />{{ unitLabel(p.key) }}</span>
              <input v-else-if="p.type === 'date'" type="datetime-local" v-model="p.value" :aria-label="p.key" />
              <input v-else class="mg-text" v-model="p.value" :placeholder="keyDef(p.key)?.url ? 'https://server.example.com/path/' : 'Value'" :aria-label="p.key" />
              <button class="mg-x" title="Remove" :aria-label="'Remove ' + p.key" @click="removePref(i)">×</button>
            </div>
          </div>
        </div>
        <p v-else class="mg-empty">Nothing added yet. Pick a setting from the list above.</p>

        <div class="mg-custom">
          <span>Need a key that isn't listed?</span>
          <input v-model="custom.key" placeholder="KeyName" aria-label="Custom key name" @keyup.enter="addCustom" />
          <select v-model="custom.type" aria-label="Custom key type"><option value="string">Text</option><option value="int">Number</option><option value="bool">On/off</option><option value="date">Date</option></select>
          <button class="mg-btn small" @click="addCustom">Add</button>
        </div>
      </div>
    </section>

    <!-- Step 3: apps -->
    <section class="mg-card">
      <h3><span class="mg-num">3</span> Pick the apps to keep updated <code class="mg-h-key">Applications</code><a class="mg-doc" :href="DOCS.appIds" target="_blank" rel="noopener">App IDs ↗</a></h3>
      <div class="mg-apps-bar">
        <span>{{ enabledCount }} of {{ apps.length }} selected</span>
        <button class="mg-btn small" @click="setAllApps(!allOn)">{{ allOn ? 'Clear all' : 'Select all' }}</button>
      </div>
      <div v-if="!adv">
      <div class="mg-chips">
        <button v-for="a in apps" :key="a.path" class="mg-chip" :class="{ on: a.enabled }" @click="a.enabled = !a.enabled">
          <span class="mg-tick">{{ a.enabled ? '✓' : '+' }}</span>{{ a.name }}
        </button>
      </div>
      <div class="mg-note-box">
        <p class="mg-note-title">Good to know</p>
        <ul>
          <li><b>Only installed apps are updated.</b> Selecting an app that isn't on a Mac won't install it, so it's safe to select every app your fleet might have.</li>
          <li><b>Selected apps update even if never opened.</b> AutoUpdate otherwise only learns about an app once the user launches it.</li>
          <li><b>Installing apps?</b> Use your MDM or <a href="https://github.com/Installomator/Installomator" target="_blank" rel="noopener">Installomator</a>, then let this profile keep them up to date.</li>
        </ul>
      </div>
      </div>
      <div v-else>
        <p class="mg-help">Tick the apps to register. Leave per-app fields blank to use the settings above. Hide removes the app from the MAU window. Only apps already installed are updated.</p>
        <div class="mg-table-wrap">
          <table class="mg-table">
            <thead><tr><th><input type="checkbox" :checked="allOn" :indeterminate.prop="enabledCount > 0 && !allOn" title="Select all" aria-label="Select all apps" @change="setAllApps(!allOn)" /></th><th>App</th><th>Application ID</th><th>Channel</th><th>Force after (days)</th><th>Hide</th><th></th></tr></thead>
            <tbody>
              <tr v-for="(a, i) in apps" :key="i" :class="{ off: !a.enabled }">
                <td><input type="checkbox" v-model="a.enabled" /></td>
                <td>
                  <input v-if="a.custom" v-model="a.path" class="path" />
                  <template v-else><b>{{ a.name }}</b><div class="mg-path">{{ a.path }}</div></template>
                </td>
                <td><input v-model="a.appId" class="id" /></td>
                <td><select v-model="a.channel"><option value="">default</option><option v-for="c in CHANNELS" :key="c">{{ c }}</option></select></td>
                <td><input type="number" min="1" v-model.number="a.deadline" class="tiny" placeholder="default" /></td>
                <td><input type="checkbox" v-model="a.hide" title="HideOnGUI" /></td>
                <td><button v-if="a.custom" class="mg-x" @click="removeApp(i)">×</button></td>
              </tr>
            </tbody>
          </table>
        </div>
        <button class="mg-btn small" @click="addCustomApp">+ Custom app</button>
      </div>
      <div v-if="adv" class="mg-adv-sec">
        <h4>Force a version by a date <a class="mg-doc" :href="DOCS.deadline" target="_blank" rel="noopener">Docs ↗</a></h4>
        <p class="mg-help">Require at least this version by a fixed date and time (UTC).</p>
        <div v-for="(s, i) in schedule" :key="i" class="mg-sched">
          <label>App
            <select :value="s.path" @change="schedPick(s, ($event.target as HTMLSelectElement).value)">
              <option v-for="c in CATALOG" :key="c.path" :value="c.path">{{ c.name }}</option>
            </select>
          </label>
          <label>Deadline (UTC)
            <input type="datetime-local" v-model="s.date" />
          </label>
          <label>Minimum version
            <input v-model="s.version" placeholder="16.104.26010000" />
          </label>
          <button class="mg-x" :aria-label="'Remove ' + s.path" @click="schedule.splice(i, 1)">×</button>
        </div>
        <button class="mg-btn small" @click="addSchedule">+ Add</button>
      </div>
      <div v-if="adv" class="mg-adv-sec">
        <h4>Delay updates per app <a class="mg-doc" :href="DOCS.deferral" target="_blank" rel="noopener">Docs ↗</a></h4>
        <p class="mg-help">Hold back optional updates for specific apps. Critical security updates are never held back. Needs MAU 4.68.1 or later.</p>
        <div v-for="(d, i) in defers" :key="i" class="mg-defer">
          <label>App
            <select v-model="d.appId"><option v-for="a in APP_IDS" :key="a[0]" :value="a[0]">{{ a[1] }}</option></select>
          </label>
          <div class="mg-defer-mode">
            <span>How</span>
            <div class="mg-pills" role="radiogroup" aria-label="Delay type">
              <button role="radio" :aria-checked="d.mode === 'days'" :class="{ on: d.mode === 'days' }" @click="d.mode = 'days'">Delay by days</button>
              <button role="radio" :aria-checked="d.mode === 'version'" :class="{ on: d.mode === 'version' }" @click="d.mode = 'version'">Hold at version</button>
            </div>
          </div>
          <label v-if="d.mode === 'days'">Days (1 to 28)
            <input type="number" min="1" max="28" v-model.number="d.days" class="tiny" />
          </label>
          <label v-else>Highest version allowed
            <input v-model="d.version" class="tiny" placeholder="16.104" />
          </label>
          <button class="mg-x" aria-label="Remove" @click="defers.splice(i, 1)">×</button>
          <p class="mg-defer-say">{{ d.mode === 'days'
            ? `${appIdLabel(d.appId)} updates are offered ${d.days || '…'} days after Microsoft releases them.`
            : `${appIdLabel(d.appId)} won't update past version ${d.version || '…'} until you change this. Microsoft limits a hold to 90 days.` }}</p>
        </div>
        <button class="mg-btn small" @click="addDefer">+ Delay an app</button>
      </div>
    </section>

    <!-- Step 4: download -->
    <section class="mg-card mg-out">
      <h3><span class="mg-num">4</span> Download</h3>
      <div class="mg-formats" role="radiogroup" aria-label="Output format">
        <button v-for="f in FORMATS" :key="f.id" role="radio" :aria-checked="profile.format === f.id" :class="{ on: profile.format === f.id }" @click="profile.format = f.id">
          <b>{{ f.title }} <code>{{ f.ext }}</code><em v-if="f.tag">{{ f.tag }}</em></b>
          <span>{{ f.when }}</span>
        </button>
      </div>
      <div v-if="fmt.domain || needsExtras" class="mg-fmt-note">
        <template v-if="fmt.domain">Domain: <code>com.microsoft.autoupdate2</code>. </template>
        <template v-if="needsExtras">Login Items and notifications can't go in this format, so they come as a second small profile below.</template>
      </div>

      <ul v-if="warnings.length" class="mg-warn">
        <li v-for="w in warnings" :key="w">{{ w }}</li>
      </ul>

      <div class="mg-actions">
        <button class="mg-btn primary big" @click="download">Download {{ fileName }}</button>
        <button class="mg-btn big" @click="copy">{{ copied ? 'Copied ✓' : 'Copy' }}</button>
      </div>
      <div v-if="needsExtras" class="mg-extras">
        <span><b>Plus:</b> Login Items and notifications profile, for any MDM</span>
        <button class="mg-btn small" @click="downloadExtras">Download .mobileconfig</button>
        <small>These only work as a profile, not as a plist. Or use your MDM's built-in Login Items and Notifications settings instead.</small>
      </div>
      <p class="mg-out-foot">
        <button class="mg-link" :aria-expanded="showPreview" @click="showPreview = !showPreview">{{ showPreview ? 'Hide preview' : 'Preview file' }}</button>
        <span>·</span>
        <span>Made in your browser, nothing is uploaded</span>
      </p>
      <pre v-if="showPreview" class="mg-pre"><code>{{ output }}</code></pre>
    </section>
  </div>
</template>

<style scoped>
.mau-gen { --mg-accent: #046672; --mg-on-accent: #ffffff; }
:global(.dark) .mau-gen { --mg-accent: #5FC4CF; --mg-on-accent: #0B2226; }
.mg-card h3 { display: flex; align-items: center; flex-wrap: wrap; gap: 0 10px; }
.mg-card h3 .mg-doc { margin-left: 0; }
.mg-num {
  display: inline-flex; align-items: center; justify-content: center; flex: none;
  width: 26px; height: 26px; border-radius: 50%;
  background: var(--mg-accent); color: var(--mg-on-accent);
  font-family: var(--vp-font-family-base); font-size: 14px; font-weight: 700; line-height: 1;
  font-variant-numeric: tabular-nums;
}
.mau-gen { margin-top: 24px; display: flex; flex-direction: column; gap: 18px; font-size: 14px; }
.mg-toolbar { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
.mg-card { border: 1px solid var(--vp-c-divider); border-radius: 14px; padding: 18px 18px 16px; background: var(--vp-c-bg); }
.mg-card h3 { margin: 0 0 12px; font-family: var(--mofa-display-font); font-size: 18px; font-weight: 700; border: 0; padding: 0; }
.mg-card h3 small { font-family: var(--vp-font-family-mono); font-size: 12px; font-weight: 400; color: var(--vp-c-text-2); margin-left: 6px; }
.mg-card h4 { margin: 4px 0 8px; font-size: 13px; color: var(--vp-c-text-2); }
.mg-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px 14px; margin-bottom: 10px; }
.mg-grid label { display: flex; flex-direction: column; gap: 4px; font-size: 12.5px; font-weight: 600; color: var(--vp-c-text-2); }
.mg-grid .span2 { grid-column: span 2; }
.mau-gen input:not([type=checkbox]), .mau-gen select {
  font: inherit; font-size: 13.5px; color: var(--vp-c-text-1); background: var(--vp-c-bg-soft);
  border: 1px solid var(--vp-c-divider); border-radius: 8px; padding: 6px 9px; min-width: 0;
}
.mau-gen input:focus, .mau-gen select:focus { outline: 2px solid var(--vp-c-brand-1); outline-offset: -1px; }
.mg-checks { display: flex; flex-direction: column; gap: 6px; margin: 6px 0 10px; font-size: 13.5px; }
.mg-checks label { display: flex; gap: 8px; align-items: center; }
.mg-uuids { display: flex; flex-wrap: wrap; gap: 8px 18px; align-items: center; padding-top: 10px; border-top: 1px dashed var(--vp-c-divider); font-size: 12.5px; }
.mg-uuids code { font-size: 12px; }
.mg-btn {
  display: inline-flex; align-items: center; gap: 6px; cursor: pointer; font: inherit; font-size: 13px; font-weight: 600;
  padding: 7px 14px; border-radius: 9px; border: 1px solid var(--vp-c-divider); background: var(--vp-c-bg-soft); color: var(--vp-c-text-1);
  transition: background .15s, transform .15s;
}
.mg-btn:hover { background: var(--vp-c-default-soft); transform: translateY(-1px); }
.mg-btn.small { padding: 4px 10px; font-size: 12.5px; }
.mg-btn.primary { background: var(--mg-accent); border-color: var(--mg-accent); color: var(--mg-on-accent); }
.mg-btn.primary:hover { background: var(--vp-c-brand-2); }
.mg-note { font-size: 12.5px; color: var(--vp-c-text-2); }
.mg-help { margin: 0 0 12px; font-size: 13px; line-height: 1.55; color: var(--vp-c-text-2); }
.mg-add { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin-bottom: 12px; }
.mg-add select { min-width: 240px; }
.mg-empty { color: var(--vp-c-text-2); font-style: italic; }
.mg-row { border: 1px solid var(--vp-c-divider); border-radius: 10px; padding: 10px 12px; margin-bottom: 8px; background: var(--vp-c-bg-soft); }
.mg-row.legacy { border-style: dashed; opacity: .85; }
.mg-row-head { display: flex; align-items: center; gap: 8px; margin-bottom: 6px; }
.mg-key { font-size: 13px; font-weight: 600; }
.mg-type { font-size: 11px; text-transform: uppercase; letter-spacing: .05em; color: var(--vp-c-text-2); }
.mg-row-body { display: grid; grid-template-columns: minmax(160px, 260px) 1fr; gap: 12px; align-items: start; }
.mg-desc { margin: 0; font-size: 12.5px; line-height: 1.5; color: var(--vp-c-text-2); }
.mg-switch { display: flex; gap: 8px; align-items: center; font-family: var(--vp-font-family-mono); font-size: 13px; }
.mg-x { margin-left: auto; border: 0; background: none; cursor: pointer; font-size: 20px; line-height: 1; color: var(--vp-c-text-2); padding: 0 4px; }
.mg-x:hover { color: var(--mofa-apple); }
.mg-details summary { cursor: pointer; font-size: 13px; color: var(--vp-c-brand-1); margin: 6px 0 10px; }
.mg-table-wrap { overflow-x: auto; margin-bottom: 10px; }
.mg-table { width: 100%; border-collapse: collapse; display: table !important; margin: 0 !important; font-size: 13px; }
.mg-table th, .mg-table td { padding: 6px 8px !important; border: 0 !important; border-bottom: 1px solid var(--vp-c-divider) !important; background: none !important; text-align: left; vertical-align: middle; }
.mg-table th { font-size: 11.5px; color: var(--vp-c-text-2); white-space: nowrap; }
.mg-table tr.off td { opacity: .5; }
.mg-path { font-family: var(--vp-font-family-mono); font-size: 11px; color: var(--vp-c-text-2); word-break: break-all; }
.mau-gen input.id { width: 110px; font-family: var(--vp-font-family-mono); font-size: 12.5px; }
.mau-gen input.tiny { width: 84px; }
.mau-gen input.path { width: 100%; min-width: 220px; font-family: var(--vp-font-family-mono); font-size: 12px; }
.mg-inline { display: inline-flex; flex-wrap: wrap; gap: 6px; align-items: center; font-size: 12.5px; color: var(--vp-c-text-2); }
.mg-line { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin-bottom: 8px; }
.mg-two { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
.mg-out-head { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; margin-bottom: 10px; }
.mg-out-head h3 { margin: 0; }
.mg-out-head > div { display: flex; gap: 8px; }
.mg-warn { margin: 0 0 12px; padding: 10px 14px 10px 30px; border-radius: 10px; background: var(--vp-c-warning-soft); font-size: 13px; line-height: 1.6; }
.mg-pre { margin: 0 0 10px; max-height: 560px; overflow: auto; padding: 14px 16px; border-radius: 10px; background: var(--vp-code-block-bg); font-size: 12.5px; line-height: 1.55; tab-size: 4; }
.mg-pre code { font-family: var(--vp-font-family-mono); color: var(--vp-c-text-1); background: none; padding: 0; }
@media (max-width: 720px) {
  .mg-grid, .mg-two, .mg-row-body { grid-template-columns: 1fr; }
  .mg-grid .span2 { grid-column: auto; }
}
.mg-simple { display: grid; grid-template-columns: 1fr 1fr; gap: 14px 18px; }
.mg-simple > label { display: flex; flex-direction: column; gap: 5px; font-size: 13px; font-weight: 600; color: var(--vp-c-text-2); }
.mg-simple > label.mg-toggle { grid-column: span 2; flex-direction: row; align-items: center; gap: 8px; font-size: 14px; color: var(--vp-c-text-1); }
.mg-unit { display: flex; align-items: center; gap: 8px; font-weight: 400; color: var(--vp-c-text-2); }
.mg-unit input { width: 90px; }
.mg-chips { display: flex; flex-wrap: wrap; gap: 8px; }
.mg-chip { display: inline-flex; align-items: center; gap: 6px; cursor: pointer; font: inherit; font-size: 13.5px; padding: 7px 13px; border-radius: 999px; border: 1px solid var(--vp-c-divider); background: var(--vp-c-bg-soft); color: var(--vp-c-text-2); transition: all .15s; }
.mg-chip.on { background: var(--vp-c-brand-soft); border-color: var(--vp-c-brand-1); color: var(--vp-c-text-1); font-weight: 600; }
.mg-tick { font-size: 12px; width: 12px; color: var(--vp-c-brand-1); }
.mg-links { display: flex; gap: 14px; margin-top: 10px; }
.mg-link { border: 0; background: none; padding: 0; cursor: pointer; font: inherit; font-size: 13px; color: var(--vp-c-brand-1); }
.mg-seg { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px; }
.mg-seg button { cursor: pointer; font: inherit; font-weight: 700; font-size: 15px; padding: 12px; border-radius: 12px; border: 2px solid var(--vp-c-divider); background: var(--vp-c-bg-soft); color: var(--vp-c-text-1); display: flex; flex-direction: column; gap: 2px; }
.mg-seg button small { font-weight: 400; font-size: 12px; color: var(--vp-c-text-2); }
.mg-seg button.on { border-color: var(--vp-c-brand-1); background: var(--vp-c-brand-soft); }
.mg-actions { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin: 16px 0 12px; }
.mg-btn.big { padding: 11px 20px; font-size: 14.5px; }
.mg-help.small { font-size: 12px; margin: 10px 0 0; }
.mg-adv-sec { padding: 14px 0 6px; border-top: 1px solid var(--vp-c-divider); margin-top: 10px; }
.mg-adv-sec .mg-toolbar { margin-bottom: 12px; }
@media (max-width: 720px) {
  .mg-simple, .mg-seg { grid-template-columns: 1fr; }
  .mg-simple > label.mg-toggle { grid-column: auto; }
}
.mg-doc { margin-left: 8px; font-family: var(--vp-font-family-base); font-size: 12px; font-weight: 500; color: var(--vp-c-brand-1); text-decoration: none; white-space: nowrap; }
.mg-doc:hover { text-decoration: underline; }
.mg-row-head .mg-doc { margin-left: 4px; }
.mg-field { display: flex; flex-direction: column; gap: 5px; min-width: 0; }
.mg-field.span2 { grid-column: span 2; }
.mg-field > label:not(.mg-toggle) { font-size: 13px; font-weight: 600; color: var(--vp-c-text-2); }
.mg-field > .mg-toggle { display: flex; align-items: center; gap: 8px; font-size: 14px; font-weight: 600; color: var(--vp-c-text-1); }
.mg-hint { margin: 2px 0 0; font-size: 12.5px; line-height: 1.5; color: var(--vp-c-text-2); }
.mg-hint code { font-size: 11px; padding: 1px 5px; }
.mg-hint .mg-doc { margin-left: 4px; }
@media (max-width: 720px) { .mg-field.span2 { grid-column: auto; } }
.mg-more { align-self: flex-start; margin-top: 2px; border: 0; background: none; padding: 0; cursor: pointer; font: inherit; font-size: 12.5px; font-weight: 600; color: var(--vp-c-brand-1); }
.mg-more::before { content: 'ⓘ '; }
.mg-more:hover { text-decoration: underline; }
.mg-explain { grid-column: span 2; display: flex; flex-direction: column; gap: 8px; padding: 14px; border-radius: 12px; background: var(--vp-c-bg-soft); border: 1px solid var(--vp-c-divider); }
.mg-explain-title { margin: 0 0 2px; font-size: 13px; font-weight: 700; }
.mg-explain-title span { font-weight: 400; color: var(--vp-c-text-2); margin-left: 6px; }
.mg-opt { display: flex; flex-direction: column; gap: 3px; text-align: left; cursor: pointer; font: inherit; padding: 10px 12px; border-radius: 10px; border: 1.5px solid var(--vp-c-divider); background: var(--vp-c-bg); color: var(--vp-c-text-1); transition: border-color .15s, background .15s; }
.mg-opt:hover { border-color: var(--vp-c-brand-2); }
.mg-opt.on { border-color: var(--vp-c-brand-1); background: var(--vp-c-brand-soft); }
.mg-opt b { font-size: 14px; }
.mg-opt em { font-style: normal; font-size: 11px; font-weight: 600; margin-left: 6px; padding: 1px 7px; border-radius: 999px; background: var(--mg-accent); color: var(--mg-on-accent); vertical-align: 1px; }
.mg-opt span { font-size: 13px; line-height: 1.5; color: var(--vp-c-text-2); }
.mg-opt small { font-size: 11.5px; color: var(--vp-c-text-2); }
.mg-opt small code { font-size: 11px; }
.mg-timeline { list-style: none; margin: 8px 0 0; padding: 0 0 0 14px; border-left: 2px solid var(--vp-c-brand-1); display: flex; flex-direction: column; gap: 8px; }
.mg-timeline li { position: relative; margin: 0; font-size: 13px; line-height: 1.5; }
.mg-timeline li::before { content: ''; position: absolute; left: -20px; top: 6px; width: 10px; height: 10px; border-radius: 50%; background: var(--vp-c-brand-1); }
.mg-timeline b { display: block; font-size: 12.5px; }
.mg-timeline span { color: var(--vp-c-text-2); }
@media (max-width: 720px) { .mg-explain { grid-column: auto; } }
.mg-note-box { margin: 10px 0 0; padding: 9px 12px; border-radius: 10px; background: var(--vp-c-tip-soft); font-size: 13px; line-height: 1.5; color: var(--vp-c-text-1); }
.mg-mode { display: grid; grid-template-columns: 1fr 1fr; gap: 4px; padding: 4px; border-radius: 14px; background: var(--vp-c-bg-soft); border: 1px solid var(--vp-c-divider); }
.mg-mode button { cursor: pointer; font: inherit; font-family: var(--mofa-display-font); font-weight: 700; font-size: 16px; padding: 10px; border: 0; border-radius: 10px; background: none; color: var(--vp-c-text-2); display: flex; flex-direction: column; align-items: center; gap: 1px; transition: background .15s, color .15s; }
.mg-mode button small { font-family: var(--vp-font-family-base); font-weight: 400; font-size: 12px; color: var(--vp-c-text-2); }
.mg-mode button.on { background: var(--vp-c-bg); color: var(--vp-c-brand-1); box-shadow: 0 2px 8px rgba(0,0,0,.08); }
.mg-adv-sec:first-of-type { margin-top: 14px; }
.mg-group { margin: 16px 0 6px; font-size: 11.5px; font-weight: 700; letter-spacing: .06em; text-transform: uppercase; color: var(--vp-c-text-2); }
.mg-group:first-of-type { margin-top: 4px; }
.mg-group .mg-doc { text-transform: none; letter-spacing: 0; }
.mg-list { border: 1px solid var(--vp-c-divider); border-radius: 12px; overflow: hidden; background: var(--vp-c-bg-soft); }
.mg-list > * + * { border-top: 1px solid var(--vp-c-divider); }
.mg-set { display: grid; grid-template-columns: 1fr auto; gap: 16px; align-items: center; padding: 14px 16px; }
.mg-set.sub { padding-left: 34px; background: var(--vp-c-bg); }
.mg-set-label b { display: block; font-size: 14.5px; color: var(--vp-c-text-1); }
.mg-set-label p { margin: 2px 0 0; font-size: 13px; line-height: 1.45; color: var(--vp-c-text-2); }
.mg-set-meta { display: flex; flex-wrap: wrap; align-items: center; gap: 10px; margin-top: 5px; }
.mg-set-meta code { font-size: 11px; padding: 1px 6px; color: var(--vp-c-text-2); }
.mg-set-meta .mg-more { margin: 0; }
.mg-list .mg-explain { border-radius: 0; border: 0; background: var(--vp-c-bg); padding: 12px 16px 14px; }
.mg-pills { display: inline-flex; flex-wrap: wrap; justify-content: flex-end; gap: 4px; padding: 3px; border-radius: 10px; background: var(--vp-c-bg); border: 1px solid var(--vp-c-divider); }
.mg-pills button { cursor: pointer; font: inherit; font-size: 13px; font-weight: 600; padding: 6px 12px; border: 0; border-radius: 7px; background: none; color: var(--vp-c-text-2); white-space: nowrap; }
.mg-pills button:hover { color: var(--vp-c-text-1); }
.mg-pills button.on { background: var(--mg-accent); color: var(--mg-on-accent); }
.mg-sw { position: relative; display: inline-block; width: 44px; height: 26px; flex: none; cursor: pointer; }
.mg-sw input { position: absolute; opacity: 0; width: 100%; height: 100%; margin: 0; cursor: pointer; }
.mg-sw span { position: absolute; inset: 0; border-radius: 999px; background: var(--vp-c-default-3); transition: background .15s; pointer-events: none; }
.mg-sw span::after { content: ''; position: absolute; top: 3px; left: 3px; width: 20px; height: 20px; border-radius: 50%; background: #fff; box-shadow: 0 1px 3px rgba(0,0,0,.25); transition: transform .15s; }
.mg-sw input:checked + span { background: var(--vp-c-brand-1); }
.mg-sw input:checked + span::after { transform: translateX(18px); }
.mg-sw input:focus-visible + span { outline: 2px solid var(--vp-c-brand-1); outline-offset: 2px; }
.mg-set .mg-unit input { width: 72px; text-align: right; }
@media (max-width: 720px) {
  .mg-set { grid-template-columns: 1fr; gap: 10px; }
  .mg-pills { justify-content: flex-start; }
}
.mg-apps-bar { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-bottom: 12px; font-size: 13px; color: var(--vp-c-text-2); }
.mg-pop-wrap { position: relative; display: inline-block; }
.mg-pop { position: absolute; z-index: 30; top: calc(100% + 8px); left: 0; width: min(360px, 80vw); padding: 8px; border-radius: 12px; background: var(--vp-c-bg-elv); border: 1px solid var(--vp-c-divider); box-shadow: 0 12px 32px rgba(0,0,0,.18); display: flex; flex-direction: column; gap: 2px; }
.mg-pop-head { display: flex; align-items: center; padding: 2px 6px 6px; font-size: 13px; }
.mg-pop-opt { display: flex; flex-direction: column; gap: 1px; text-align: left; cursor: pointer; font: inherit; padding: 7px 8px; border: 0; border-radius: 8px; background: none; color: var(--vp-c-text-1); }
.mg-pop-opt:hover { background: var(--vp-c-default-soft); }
.mg-pop-opt.on { background: var(--vp-c-brand-soft); }
.mg-pop-opt b { font-size: 13px; }
.mg-pop-opt em { font-style: normal; font-size: 10.5px; font-weight: 600; margin-left: 5px; padding: 0 6px; border-radius: 999px; background: var(--mg-accent); color: var(--mg-on-accent); vertical-align: 1px; }
.mg-pop-opt span { font-size: 12px; line-height: 1.4; color: var(--vp-c-text-2); }
.mg-pop-foot { margin: 4px 8px 2px; font-size: 11.5px; line-height: 1.4; color: var(--vp-c-text-2); }
.mg-list { overflow: visible; }
.mg-list > :first-child { border-radius: 12px 12px 0 0; }
.mg-list > :last-child { border-radius: 0 0 12px 12px; }
.mg-list > :only-child { border-radius: 12px; }
.mg-default { font-size: 11.5px; color: var(--vp-c-text-2); }
.mg-default::before { content: '·'; margin-right: 8px; }
.mg-set-meta > .mg-default:first-child::before { content: none; margin: 0; }
.mg-note-box a { color: var(--vp-c-brand-1); font-weight: 600; }
.mg-note-box .mg-note-title { margin: 0 0 4px; font-size: 12px; font-weight: 700; letter-spacing: .05em; text-transform: uppercase; color: var(--vp-c-brand-1); }
.mg-note-box ul { margin: 0; padding-left: 18px; display: flex; flex-direction: column; gap: 4px; }
.mg-note-box li { margin: 0; }
.mg-h-key { font-family: var(--vp-font-family-mono); font-size: 11.5px; font-weight: 400; padding: 1px 6px; color: var(--vp-c-text-2); }
.mau-gen input.mg-url { width: 280px; max-width: 100%; font-family: var(--vp-font-family-mono); font-size: 12.5px; }
.mg-add-row { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; margin-bottom: 12px; }
.mau-gen select.mg-add-key { flex: 1; min-width: 220px; max-width: 420px; padding: 8px 10px; font-weight: 600; }
.mg-keys .mg-set { grid-template-columns: minmax(0, 1fr) auto; align-items: start; }
.mg-keys .mg-set.wide { grid-template-columns: 1fr; }
.mg-keys .mg-set.legacy { background: var(--vp-c-bg); }
.mg-keyname { font-family: var(--vp-font-family-mono); font-size: 13.5px !important; word-break: break-word; }
.mg-badge { display: inline-block; margin-left: 8px; padding: 0 7px; border-radius: 999px; font-family: var(--vp-font-family-base); font-size: 10.5px; font-weight: 700; letter-spacing: .03em; text-transform: uppercase; vertical-align: 2px; background: var(--vp-c-warning-soft); color: var(--vp-c-text-1); }
.mg-legacy-note { color: var(--vp-c-warning-1) !important; font-weight: 600; }
.mg-set-ctrl { display: flex; align-items: center; justify-content: flex-end; gap: 10px; }
.mg-keys .mg-set.wide .mg-set-ctrl { justify-content: flex-start; }
.mau-gen input.mg-text { flex: 1; min-width: 0; font-size: 13px; }
.mg-sw-wrap { display: inline-flex; align-items: center; gap: 8px; }
.mg-sw-text { font-size: 12.5px; font-weight: 600; color: var(--vp-c-text-2); min-width: 22px; text-align: right; }
.mg-keys .mg-x { margin-left: 2px; }
.mg-custom { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; margin-top: 14px; padding-top: 12px; border-top: 1px dashed var(--vp-c-divider); font-size: 13px; color: var(--vp-c-text-2); }
.mg-custom input { width: 200px; font-family: var(--vp-font-family-mono); }
@media (max-width: 720px) {
  .mg-keys .mg-set { grid-template-columns: 1fr; }
  .mg-set-ctrl { justify-content: flex-start; }
}
/* VitePress strips native select styling; give every dropdown a visible chevron */
.mau-gen select { appearance: none; -webkit-appearance: none; cursor: pointer; padding-right: 30px !important; background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%23888' stroke-width='2.5' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E"); background-repeat: no-repeat; background-position: right 10px center; background-size: 12px; }
.mg-sched { display: flex; flex-wrap: wrap; align-items: flex-end; gap: 10px; padding: 10px 12px; margin-bottom: 8px; border: 1px solid var(--vp-c-divider); border-radius: 10px; background: var(--vp-c-bg-soft); }
.mg-sched label { display: flex; flex-direction: column; gap: 4px; font-size: 12px; font-weight: 600; color: var(--vp-c-text-2); }
.mg-sched .mg-x { margin-left: auto; align-self: center; }
.mg-defer { display: flex; flex-wrap: wrap; align-items: flex-end; gap: 10px 14px; padding: 10px 12px; margin-bottom: 8px; border: 1px solid var(--vp-c-divider); border-radius: 10px; background: var(--vp-c-bg-soft); }
.mg-defer label, .mg-defer-mode { display: flex; flex-direction: column; gap: 4px; font-size: 12px; font-weight: 600; color: var(--vp-c-text-2); }
.mg-defer .mg-pills { justify-content: flex-start; }
.mg-defer .mg-x { margin-left: auto; align-self: center; }
.mg-defer-say { flex-basis: 100%; margin: 0; font-size: 12.5px; color: var(--vp-c-text-2); }
.mg-formats { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 12px; }
.mg-formats button { display: flex; flex-direction: column; gap: 3px; text-align: left; cursor: pointer; font: inherit; padding: 11px 13px; border-radius: 11px; border: 1.5px solid var(--vp-c-divider); background: var(--vp-c-bg-soft); color: var(--vp-c-text-1); transition: border-color .15s, background .15s; }
.mg-formats button:hover { border-color: var(--vp-c-brand-2); }
.mg-formats button.on { border-color: var(--mg-accent); background: var(--vp-c-brand-soft); }
.mg-formats b { font-size: 14px; }
.mg-formats b code { font-size: 11.5px; margin-left: 4px; }
.mg-formats em { font-style: normal; font-size: 10.5px; font-weight: 600; margin-left: 6px; padding: 1px 7px; border-radius: 999px; background: var(--mg-accent); color: var(--mg-on-accent); vertical-align: 1px; }
.mg-formats span { font-size: 12.5px; line-height: 1.45; color: var(--vp-c-text-2); }
@media (max-width: 720px) { .mg-formats { grid-template-columns: 1fr; } }
.mg-fmt-note { margin: 0 0 4px; font-size: 13px; line-height: 1.5; color: var(--vp-c-text-2); }
.mg-fmt-note code { font-size: 12px; }
.mg-out-foot { display: flex; justify-content: center; flex-wrap: wrap; gap: 8px; margin: 0 0 12px; font-size: 12.5px; color: var(--vp-c-text-2); }
.mg-out-foot .mg-link { font-size: 12.5px; font-weight: 600; }
.mg-group-note { margin-left: 8px; text-transform: none; letter-spacing: 0; font-weight: 400; }
.mg-extras { display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 8px 12px; margin: -2px auto 12px; padding: 8px 12px; max-width: 520px; border-radius: 10px; border: 1px dashed var(--vp-c-divider); font-size: 13px; color: var(--vp-c-text-2); }
.mg-extras small { flex-basis: 100%; text-align: center; font-size: 12px; color: var(--vp-c-text-2); }
</style>
