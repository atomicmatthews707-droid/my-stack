# Tektomic Inc. — Hardware, Software & Audit Plan

Last verified: 2026-12-15

## 1. Verified Workstation Hardware
- **Primary Host — Lenovo ThinkCentre M75q Gen 2:**
  - CPU: `AMD Ryzen 7 PRO 4750GE` (8C/16T)
  - RAM: 32 GB DDR4 (`16 GB @ 3200 MHz` + `16 GB @ 2400 MHz`, running at 2400 MHz)
  - Storage: `238.5 GB` SK hynix SC401 SATA + `476.9 GB` Samsung MZVLB512HAJQ NVMe (715.4 GB total)
- **Secondary Node — Dell Latitude 7390 (~4 GB RAM):**
  - Recommended role: headless **Ubuntu Server 24.04 LTS** wired via Ethernet for lightweight 24/7 `cloudflared` tunnel, SSH/Tailscale jump host, and cron jobs (not Windows + Docker).

### Low-Budget Hardware Upgrades
- **Under $100 (Priority):**
  1. 2x Cat6 Ethernet patch cables (~$10–$15) — wire both machines to router/switch.
  2. Used 5-port Gigabit switch (~$12–$18, if router lacks free ports).
  3. Used 350VA–550VA UPS Battery Backup (~$30–$45) — keeps router + host alive during brief power blips.
- **$100–$200 (Optional):**
  4. Used 22"–24" 1080p IPS monitor (~$35–$50).
  5. 500 GB–1 TB USB 3.0 backup drive (~$35–$50) or $5–$6/mo Cloud VPS for 24/7 webhook reception.

## 2. Installed Runtimes & Tools (ThinkCentre)
- **Windows:** `Python 3.14.6`, `Node.js v26.13.0`, `cloudflared 2026.10.1`, `git 2.55.0`, `gh 2.106.1`
- **WSL2 (Debian, `systemd=true`):** `Docker 29.6.2` + `Docker Compose v5.3.1` installed and running (`AdamDebian` in `docker` group); `ai-receptionist/docker-compose.yml` validated cleanly.
- **`ai-receptionist/.venv`:** Present and working; `pytest --basetemp=.pytest_tmp -q` passes **121/122** tests (`test_demo_is_off_by_default` failed due to local `.env` setting).

## 3. Tektomic Inc. Diaguide Audit Summary
Master Diaguide built at `C:\Users\atomi\AntiGrav\Projects\Tektomic.Inc\diaguide\index.html` (7 stages + 2 foundations, 23 nodes):
1. **Business Formation:** Register CA entity (LLC vs. Corp vs. Sole Prop + DBA), IRS EIN, business bank, Stripe & Twilio A2P 10DLC.
2. **Offer & GTM Plan (`restuarant suite`):** Sonoma County independent restaurants; 4-rung offer ladder.
3. **AI Receptionist (`ai-receptionist`):** FastAPI + Twilio + Claude + Stripe (`trytektomic.com`), `.venv` present.
4. **Agent Crucible QA (`agentcrucible`):** 49 red-team/happy-path scenarios (`-Fake` smoke test: 33/44 pass, Grade D without LLM).
5. **Reviews2You (`Reviews2You Master`):** Parked (`LIVE_SWITCH=OFF`), open key-rotation & path fixes.
6. **Audit & Rate Engines (`deterministic-auditor`, `rate-optimizer`):** `rate-optimizer` passed 4/4 cross-checks; `deterministic-auditor` 39 passed / 5 `PermissionError` on Windows temp paths.
7. **Legacy & Samples (`atomicaudits`, `Upwork-Samples`):** Reference/dormant.
