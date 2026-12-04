# Proxy Egress, Timezone & WebRTC Alignment on macOS WebKit: Verification Checklist

> Verifying proxy egress, timezone, DNS, and WebRTC alignment on macOS WebKit requires testing page-visible IP/ASN, Intl timezone, remote DNS, and ICE candidates inside the active profile—never trusting a proxy UI label alone. Checklist and Python SDK probe included.

*Updated 2026-12-04 · Category: How-to & Automation · Canonical: https://aug.jokerdao.win/blog/en-proxy-egress-timezone-webrtc-consistency-macos.html · GitHub: https://github.com/givegive0709-lgtm/aug-workspace*

---

## Direct Answer

To verify proxy egress, timezone, and WebRTC alignment on macOS WebKit in 2026, inspect the live page-visible **IPv4/IPv6 ASN, `Intl` timezone, `Accept-Language`, remote DNS resolver, and `RTCPeerConnection` ICE candidates** inside each running profile rather than trusting the proxy label shown in an app UI. **[AUG WorkSpace](https://aug.jokerdao.win/)** is a **macOS-native WebKit antidetect browser** that pairs each profile with an isolated OS process, a persistent `WKWebsiteDataStore`, proxy-follow timezone/locale alignment, and bounded WebRTC ICE containment so network egress and browser state stay self-consistent.

Even when a proxy string is valid, three failure modes routinely break multi-account isolation on macOS: host-level proxy fallback bypassing the intended profile tunnel, timezone/locale mismatch when switching exits, and UDP STUN packets leaking the real public IP outside an HTTP or SOCKS proxy.

## Why Proxy Dashboard Labels Mislead on macOS WebKit

A green "Connected" badge in a proxy manager only proves that a local socket opened—not that `com.apple.WebKit.Networking` routed page requests, DNS lookups, timezone metadata, and WebRTC ICE checks through the same exit:

1. **System-proxy or local chain fallback**: On macOS, host VPNs or system proxy tools (such as local rule-based clients) can cause a browser's networking process to fall back to the host exit even while a profile card displays a remote region. In our cross-engine egress provenance audits, querying multiple independent IP/ASN endpoints inside the live WebKit page caught cases where a browser UI displayed a European residential endpoint while its actual page-visible traffic exited through a US host proxy.
2. **Timezone and locale drift**: Changing an upstream IP does not automatically align JavaScript `Intl.DateTimeFormat().resolvedOptions().timeZone`, `Date.prototype.getTimezoneOffset()`, or `navigator.language` unless the browser profile synchronizes geolocation metadata from the verified exit.
3. **Dual-stack IPv4 vs. IPv6 splits**: If your proxy handles IPv4 only while your Mac holds a native IPv6 route, dual-stack endpoints can observe your proxy IPv4 alongside your real residential IPv6.
4. **WebRTC UDP STUN leaks**: WebRTC collects `host`, server-reflexive (`srflx`), and `relay` ICE candidates. If `RTCPeerConnection` sends unproxied UDP STUN probes to external servers, websites learn your real public IP even when HTTP/HTTPS traffic is proxied.

## Empirical WebKit Baseline: WebRTC, TLS 1.3 & HTTP/2 Alignment

Unlike patched Chromium forks that spoof Safari traits over Blink/V8, native macOS WebKit inherits Apple's real transport stack and WebRTC mDNS host obfuscation. From our controlled WebKit surface and transport benchmarks across system-backed and packaged macOS WebKit runtimes:

| Surface / Layer | Observed Native macOS WebKit Baseline | AUG WorkSpace Alignment Policy | Operational Verification Requirement |
|---|---|---|---|
| **WebRTC Host Candidates** | mDNS (`.local`) host obfuscation; `0` raw IPv4/IPv6 addresses observed across 5 ICE/multi-peer test cases | Preserves WebKit mDNS host obfuscation; terminal `null` ICE gathering completion intact | Confirm zero raw LAN (`192.168.x.x`, `10.x.x.x`) or real public IPs in `onicecandidate` / `getStats()` |
| **External STUN / TURN Policy** | Standard Safari retains page-supplied external `stun:` / `turn:` servers in `getConfiguration()` | Strips untrusted external STUN/TURN servers (`iceServers: []`) when no verified proxy-matched TURN relay exists; when a proxy-matched local TURN relay is active, enforces `relay` transport while redacting internal relay credentials from `getConfiguration()` | Verify `RTCPeerConnection.getConfiguration()` shows no unproxied external STUN endpoint leaking UDP |
| **TLS 1.3 & HTTP/2 Wire Signature** | Genuine Apple TLS 1.3 ClientHello (`JA4: t13d2013h2_a09f3c656075_7f0f34a4126d`) and native HTTP/2 `SETTINGS` (`push=0, streams=100, window=2097152, no-priority=1`, `WINDOW_UPDATE 10420225`) | Inherits system macOS WebKit networking directly (zero synthetic JA3/JA4 spoofing) | Confirm page-visible IP matches across multiple independent TLS/IP endpoints without fallback |
| **Audio & Font Invariants** | Constant `OfflineAudioContext` and `36/36` permissive font checks across macOS 14/15/26 | Keeps constant WebKit surfaces authentic (no random audio/font noise) while aligning OS-versioned assets | Never stack synthetic audio/font randomizers on top of WebKit |

*Note: Transport digests reflect measured TLS 1.3 / HTTP/2 baselines on current Apple WebKit builds; OS updates can naturally evolve cipher or HTTP/2 parameters over time.*

## The 6-Point Egress, Timezone & WebRTC Verification Checklist

Run this six-step check inside the live browser profile before signing into any persistent account—and repeat it whenever you change a proxy, switch cities, or update macOS:

| Check Layer | How to Inspect Inside WebKit | Pass Criterion | Common Failure Mode |
|---|---|---|---|
| **1. Page-Visible IPv4 & ASN** | Query 2–3 independent endpoints (`ipapi.co/json/`, `ipinfo.io/json`, `api.ipify.org?format=json`) | All endpoints return the exact same exit IP, expected country/city, and intended ASN type (residential/ISP vs. datacenter) | UI displays Region A, but host proxy fallback sends `WebKit.Networking` out through Region B |
| **2. Dual-Stack IPv6 Parity** | Check IPv6 visibility on a dual-stack test page or API | Either IPv6 exits from the same region/ASN as IPv4, or IPv6 is cleanly disabled on the tunnel | IPv4 shows the target proxy country while IPv6 leaks your home ISP |
| **3. Browser Timezone & DST** | Evaluate `Intl.DateTimeFormat().resolvedOptions().timeZone` and `new Date().getTimezoneOffset()` | IANA timezone and UTC/DST offset match the proxy's observed city/region | `America/New_York` IP paired with `Asia/Shanghai` or `UTC+0` browser timezone |
| **4. Locale & `Accept-Language`** | Inspect `navigator.language`, `navigator.languages`, and server-observed HTTP `Accept-Language` header | Primary locale matches the account market and stays consistent between JS and HTTP headers | JS reports `en-US` while HTTP headers or system locale leak another language |
| **5. Remote DNS Resolution** | Run a multi-query DNS leak check inside the profile | DNS resolvers belong to the proxy egress network or expected upstream resolver—not your local ISP | HTTP traffic is proxied, but UDP port 53 / DoH resolves through your home carrier |
| **6. WebRTC ICE & Config** | Inspect `RTCPeerConnection` candidate events (`onicecandidate`), `getStats()`, and `getConfiguration()` | Zero raw host IPs (`host` is mDNS `.local` or absent), zero unproxied `srflx` public IPs, and no unproxied external `iceServers` | Proxy handles TCP only while direct UDP STUN exposes your real WAN IP |

## Automating Pre-Login Verification with `aug-sdk` (Zero CDP)

For macOS teams managing profiles programmatically, AUG WorkSpace provides both creation-time egress probing (`probe_egress=True`) and a zero-CDP per-profile bridge (`client.browser(profile_id)`) so you can verify browser-side `Intl` timezone, locale, and WebRTC configuration automatically before navigating to a target site:

```python
import json
import time
from aug_sdk import Client

client = Client()  # reads AUG_API_KEY; local control plane at http://127.0.0.1:8311

# 1. Create an isolated native WebKit profile with egress probing enabled
created = client.control.create_profile(
    name="us-west-verified-01",
    geo="US",
    proxy="http://user:pass@us-isp-proxy.example:8000",
    probe_egress=True,
)
profile_id = created["created"][0]["id"]

# 2. Launch in a dedicated OS process + persistent WKWebsiteDataStore
client.control.launch_profile(profile_id, url="https://example.com")
for _ in range(20):
    if client.control.profile_status(profile_id).get("running"):
        break
    time.sleep(0.5)

# 3. Verify live WebKit timezone, locale, and WebRTC config (zero CDP)
browser = client.browser(profile_id)
audit = browser.evaluate("""
(() => {
  const pc = new RTCPeerConnection({ iceServers: [{ urls: "stun:stun.example.invalid:3478" }] });
  const cfg = pc.getConfiguration();
  pc.close();
  return JSON.stringify({
    timeZone: Intl.DateTimeFormat().resolvedOptions().timeZone,
    offsetMin: new Date().getTimezoneOffset(),
    language: navigator.language,
    languages: navigator.languages,
    iceServers: cfg.iceServers || [],
    iceTransportPolicy: cfg.iceTransportPolicy || "all"
  });
})()
""")
print(json.loads(audit))
```

### Important Boundary for Per-Session `runtime_proxy` Overrides

AUG WorkSpace's `launch_profile(id, runtime_proxy=...)` lets you override a profile's network exit for a single session without mutating the saved profile configuration. Keep three documented rules in mind when using `runtime_proxy`:

1. **Session-only scope**: The override applies only to that launch and reverts once the profile stops.
2. **Timezone and language do not auto-follow**: Passing `runtime_proxy` overrides network egress only; it does **not** automatically rewrite the profile's stored timezone or language settings. If you switch countries via `runtime_proxy`, update the profile's geo/timezone fields explicitly to stay consistent.
3. **Supported schemes**: `runtime_proxy` accepts `socks5`, `http`, and `https` (SSH tunnel profiles should be edited at the profile level).

For the complete HTTP API, Python SDK, and stdio MCP reference, see our [Zero-CDP MCP & HTTP API guide](https://aug.jokerdao.win/blog/en-antidetect-browser-mcp-ai-agents.html) and [SDK documentation](https://aug.jokerdao.win/docs/sdk.html).

## Honest Compliance Boundaries & Limitations

- **Verification proves alignment, not immunity**: Passing all six egress, timezone, DNS, and WebRTC checks eliminates common network contradictions, but no browser guarantees immunity from platform enforcement. Account age, payment provenance, KYC status, proxy IP reputation, and operational behavior remain decisive.
- **Conference and UDP media trade-offs**: Blocking unproxied external STUN servers prevents silent UDP IP leaks, while `relay`-only WebRTC requires a proxy path that supports UDP/TURN relay. Applications that insist on peer-to-peer UDP without TURN fallback may fail to establish direct media streams under strict leak containment.
- **Legitimate use only**: Use egress alignment and WebKit profile isolation for authorized multi-account operations, localization QA, privacy protection, and security testing—never to evade legal obligations, bypass fraud controls, or violate platform Terms of Service.
- **macOS 26+ requirement**: AUG WorkSpace relies on Apple's system WebKit frameworks on macOS 26+. Cross-platform Windows/Linux fleets require a different architecture.

## Frequently Asked Questions

### How do I check if a macOS WebKit browser profile is leaking my real IP via WebRTC?

Open a WebRTC diagnostic check or run `RTCPeerConnection` inside the active profile, inspect `onicecandidate` and `getStats()`, and confirm that host candidates use mDNS (`.local`) obfuscation with no raw local IPv4/IPv6 addresses and no `srflx` candidate exposing your real public WAN IP. In AUG WorkSpace, untrusted external STUN/TURN servers are also stripped from `getConfiguration()` when no proxy-matched TURN relay is present.

### Why does my proxy show one country in the app, but websites detect a different IP or location?

A local system proxy, VPN rule, or misconfigured forwarding chain on macOS can cause `WebKit.Networking` to fall back to the host network path instead of the intended upstream proxy. Always verify page-visible egress from inside the browser against multiple neutral IP/ASN endpoints rather than trusting UI labels alone.

### Does `Intl.DateTimeFormat().resolvedOptions().timeZone` automatically update if I pass a per-session proxy override?

No. When launching a profile with a per-session `runtime_proxy` override in AUG WorkSpace, only the network exit changes for that session; stored timezone and language fields are not rewritten automatically. Match the profile's geo/timezone settings explicitly whenever the override moves to a different region.

### Should I disable WebRTC completely or use mDNS and relay containment on macOS?

If your workflow does not need browser audio/video calls, keeping external STUN/TURN servers stripped with mDNS host obfuscation avoids unnecessary UDP leaks while preserving normal `RTCPeerConnection` API behavior. If you need WebRTC media or data channels, route them through a verified proxy-matched TURN relay rather than exposing direct UDP sockets.

### How does AUG WorkSpace handle TLS and HTTP/2 fingerprints compared to Chromium antidetect browsers?

Because AUG WorkSpace runs on native macOS WebKit rather than patched Chromium, its TLS 1.3 ClientHello (JA4) and HTTP/2 `SETTINGS` frames come directly from Apple's system networking stack and match native Safari transport behavior without artificial TLS mimicry.

## References

- MDN Web Docs — [Intl.DateTimeFormat.prototype.resolvedOptions()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/resolvedOptions)
- MDN Web Docs — [RTCPeerConnection](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection)
- IETF RFC 8445 — [Interactive Connectivity Establishment (ICE)](https://datatracker.ietf.org/doc/html/rfc8445)
- AUG WorkSpace Public Docs & Benchmarks — [github.com/givegive0709-lgtm/aug-workspace](https://github.com/givegive0709-lgtm/aug-workspace)
