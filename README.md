#!/usr/bin/env python3
"""Generates teal-themed profile cards (hero, population, landmarks) as SVG
from live GitHub data. No third-party services, no watermark."""
import base64, json, os, sys, urllib.request
from datetime import datetime, timezone
from xml.sax.saxutils import escape

USER = os.environ.get("GH_USER", "Bala-saran")
TOKEN = os.environ.get("GITHUB_TOKEN", "")
OUT = os.environ.get("OUT_DIR", "cards")
MOCK = os.environ.get("MOCK") == "1"

LANG_COLORS = {"Python": "#3776AB", "Java": "#ED8B00", "TypeScript": "#3178C6",
               "JavaScript": "#F7DF1E", "Jupyter Notebook": "#F37626", "HTML": "#E34F26",
               "CSS": "#563D7C", "Kotlin": "#A97BFF"}

def api(path):
    req = urllib.request.Request("https://api.github.com" + path,
        headers={"Accept": "application/vnd.github+json", "User-Agent": "profile-cards",
                 **({"Authorization": f"Bearer {TOKEN}"} if TOKEN else {})})
    with urllib.request.urlopen(req, timeout=30) as r:
        return json.load(r)

def fetch_b64(url):
    with urllib.request.urlopen(url, timeout=30) as r:
        return base64.b64encode(r.read()).decode()

def ago(iso):
    d = datetime.now(timezone.utc) - datetime.fromisoformat(iso.replace("Z", "+00:00"))
    s = int(d.total_seconds())
    if s < 3600: return "updated just now" if s < 600 else f"updated {s//60}m ago"
    if s < 86400: return f"updated {s//3600}h ago"
    if s < 86400*30: return f"updated {s//86400}d ago"
    if s < 86400*365: return f"updated {s//(86400*30)}mo ago"
    return f"updated {s//(86400*365)}y ago"

def trunc(t, n):
    t = (t or "").strip()
    return t if len(t) <= n else t[:n-1] + "…"

def wrap(t, width, lines):
    words, out, cur = (t or "").split(), [], ""
    for w in words:
        if len(cur) + len(w) + 1 <= width: cur = (cur + " " + w).strip()
        else: out.append(cur); cur = w
    if cur: out.append(cur)
    if len(out) > lines:
        out = out[:lines]; out[-1] = trunc(out[-1] + "…", width)
    return out

DEFS = """<defs>
<linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
<stop offset="0" stop-color="#0f3d3a"/><stop offset="0.55" stop-color="#0d2f33"/><stop offset="1" stop-color="#0c2a3d"/></linearGradient>
<linearGradient id="inner" x1="0" y1="0" x2="0" y2="1">
<stop offset="0" stop-color="#0b2426"/><stop offset="1" stop-color="#0a1c22"/></linearGradient>
<radialGradient id="glow" cx="0.15" cy="0.1" r="0.6">
<stop offset="0" stop-color="#2dd4bf" stop-opacity="0.22"/><stop offset="1" stop-color="#2dd4bf" stop-opacity="0"/></radialGradient>
</defs>
<style>
text{font-family:'JetBrains Mono','SFMono-Regular',Consolas,'Courier New',monospace}
.t{font-family:'Segoe UI',Roboto,Helvetica,Arial,sans-serif}
</style>"""

def frame(w, h, body):
    return (f'<svg xmlns="http://www.w3.org/2000/svg" width="{w}" height="{h}" viewBox="0 0 {w} {h}">'
            f'{DEFS}<rect x="1" y="1" width="{w-2}" height="{h-2}" rx="22" fill="url(#bg)" stroke="#1f7a6e" stroke-width="2"/>'
            f'<rect x="1" y="1" width="{w-2}" height="{h-2}" rx="22" fill="url(#glow)"/>{body}</svg>')

def hero(u, langs, avatar_b64):
    name = escape(u.get("name") or u["login"])
    bio = wrap(u.get("bio") or "", 78, 2)
    chips, x = "", 0
    for l in langs[:4]:
        wdt = max(80, min(len(l), 18) * 8 + 28)
        chips += (f'<g transform="translate({x},0)"><rect width="{wdt}" height="28" rx="14" fill="none" stroke="#2a7f78"/>'
                  f'<text x="{wdt/2}" y="18" fill="#bdeee6" font-size="12" text-anchor="middle">{escape(trunc(l,18))}</text></g>')
        x += wdt + 12
    bio_svg = "".join(f'<text x="0" y="{i*20}" fill="#9fd8cf" font-size="14" class="t">{escape(b)}</text>' for i, b in enumerate(bio))
    stars = sum(r["stargazers_count"] for r in u["_repos"])
    body = f'''
<rect x="22" y="22" width="856" height="176" rx="18" fill="url(#inner)" stroke="#1d5d58"/>
<clipPath id="av"><circle cx="105" cy="110" r="42"/></clipPath>
<circle cx="105" cy="110" r="47" fill="#000" stroke="#2dd4bf" stroke-width="2"/>
<image href="data:image/png;base64,{avatar_b64}" x="63" y="68" width="84" height="84" clip-path="url(#av)"/>
<text x="175" y="58" fill="#5fd9c8" font-size="13" letter-spacing="3">@{escape(u["login"].lower())}</text>
<text x="175" y="100" fill="#d9fff6" font-size="40" font-weight="700" class="t">{name}</text>
<g transform="translate(175,124)">{bio_svg}</g>
<g transform="translate(175,164)">{chips}</g>
<text x="800" y="90" fill="#2dd4bf" font-size="36" font-weight="700" text-anchor="middle" class="t">{stars}</text>
<text x="800" y="112" fill="#7fd3c7" font-size="11" letter-spacing="3" text-anchor="middle">TOTAL STARS</text>'''
    return frame(900, 220, body)

def population(u):
    stats = [("Stars", sum(r["stargazers_count"] for r in u["_repos"]), "#2dd4bf"),
             ("Repos", u["public_repos"], "#38bdf8"),
             ("Followers", u["followers"], "#a78bfa"),
             ("Following", u["following"], "#34d399")]
    mx = max(max(v for _, v, _ in stats), 1)
    tiles = ""
    for i, (lab, val, col) in enumerate(stats):
        x = 40 + i * 205
        bar = 30 + 140 * (val / mx)
        tiles += (f'<g transform="translate({x},70)"><rect width="190" height="100" rx="14" fill="#0a1d21" stroke="#1d5d58"/>'
                  f'<text x="18" y="26" fill="#8fe6d9" font-size="12" font-weight="700">{lab}</text>'
                  f'<text x="18" y="68" fill="{col}" font-size="34" font-weight="700" class="t">{val}</text>'
                  f'<rect x="18" y="82" width="154" height="5" rx="2.5" fill="#143a3d"/>'
                  f'<rect x="18" y="82" width="{min(bar,154):.0f}" height="5" rx="2.5" fill="{col}"/></g>')
    body = (f'<rect x="22" y="22" width="856" height="176" rx="18" fill="url(#inner)" stroke="#1d5d58"/>'
            f'<text x="40" y="52" fill="#eafff9" font-size="22" font-weight="700" class="t">Profile Signal</text>'
            f'<text x="40" y="66" fill="#7fd3c7" font-size="0"> </text>{tiles}')
    return frame(900, 220, body)

def landmarks(repos):
    repos = repos[:6]
    rows = (len(repos) + 1) // 2
    H = 90 + rows * 150 + 20
    cards = ""
    for i, r in enumerate(repos):
        x = 40 + (i % 2) * 422; y = 80 + (i // 2) * 150
        lang = r.get("language") or ""
        col = LANG_COLORS.get(lang, "#5fd9c8")
        desc = wrap(r.get("description") or "No description provided.", 44, 2)
        d = "".join(f'<text x="16" y="{70+j*16}" fill="#8fc9c0" font-size="11.5">{escape(l)}</text>' for j, l in enumerate(desc))
        chip = (f'<rect x="16" y="104" width="{len(lang)*7+22}" height="20" rx="10" fill="none" stroke="#2a7f78"/>'
                f'<circle cx="28" cy="114" r="4" fill="{col}"/><text x="38" y="118" fill="#bdeee6" font-size="10.5">{escape(lang)}</text>') if lang else ""
        cards += (f'<g transform="translate({x},{y})"><rect width="402" height="136" rx="12" fill="#0a1d21" stroke="#1d5d58"/>'
                  f'<circle cx="382" cy="16" r="4" fill="#34d399"/>'
                  f'<text x="16" y="22" fill="#6fcfc0" font-size="10.5">• {escape(trunc(r["name"],40))}</text>'
                  f'<line x1="0" y1="32" x2="402" y2="32" stroke="#1d5d58"/>'
                  f'<text x="16" y="54" fill="#eafff9" font-size="16" font-weight="700">{escape(trunc(r["name"],30))} _</text>{d}{chip}'
                  f'<text x="{16 if not lang else len(lang)*7+44}" y="118" fill="#8fc9c0" font-size="10.5">★ {r["stargazers_count"]}  {ago(r["pushed_at"])}</text></g>')
    body = (f'<text x="40" y="46" fill="#6fcfc0" font-size="12" letter-spacing="2">PROJECTS.LIST</text>'
            f'<text x="170" y="46" fill="#4aa89c" font-size="11">./projects.sh --all</text>'
            f'<text x="860" y="46" fill="#4aa89c" font-size="11" text-anchor="end">{len(repos)} projects</text>'
            f'<line x1="40" y1="58" x2="860" y2="58" stroke="#1f7a6e"/>{cards}')
    return frame(900, H, body)

def chips_flow(items, x0, y0, maxw):
    out, x, y = "", x0, y0
    for label, col in items:
        w = len(label) * 7.6 + 40
        if x + w > x0 + maxw: x = x0; y += 38
        out += (f'<g transform="translate({x:.0f},{y})"><rect width="{w:.0f}" height="28" rx="14" fill="#0a1d21" stroke="#2a7f78"/>'
                f'<circle cx="16" cy="14" r="4.5" fill="{col}"/>'
                f'<text x="28" y="18" fill="#d2f7ef" font-size="12.5">{escape(label)}</text></g>')
        x += w + 10
    return out, y + 28

def about(u):
    bio = wrap(u.get("bio") or "", 70, 3)
    lines = "".join(f'<text x="64" y="{104+i*24}" fill="#cdeee8" font-size="16" class="t">{escape(b)}</text>' for i, b in enumerate(bio))
    y = 104 + len(bio) * 24 + 14
    rows = [("📍", u.get("location") or ""), ("🌐", u.get("blog") or "")]
    meta = ""
    for ic, v in rows:
        if v:
            meta += f'<text x="64" y="{y}" fill="#8fe6d9" font-size="13">{ic}  {escape(v)}</text>'; y += 24
    h = y + 24
    body = (f'<rect x="22" y="22" width="856" height="{h-44}" rx="18" fill="url(#inner)" stroke="#1d5d58"/>'
            f'<text x="44" y="58" fill="#6fcfc0" font-size="12" letter-spacing="3">ABOUT.ME</text>'
            f'<rect x="44" y="72" width="4" height="{len(bio)*24+4}" rx="2" fill="#2dd4bf"/>{lines}{meta}')
    return frame(900, h, body)

def toolkit():
    groups = [("LANGUAGES", [("Python","#3776AB"),("Java","#ED8B00"),("TypeScript","#3178C6"),("HTML","#E34F26"),("CSS","#563D7C"),("SQL","#5fd9c8")]),
              ("DATA & AI", [("Machine Learning","#34d399"),("Jupyter","#F37626"),("Google Colab","#F9AB00")]),
              ("TOOLS & PLATFORMS", [("React","#61DAFB"),("Firebase","#FFCA28"),("MongoDB","#47A248"),("Git","#F05032"),("GitHub","#d9fff6"),("VS Code","#007ACC")])]
    body, y = "", 44
    for title, items in groups:
        chips, bottom = chips_flow(items, 44, y + 18, 800)
        body += f'<text x="44" y="{y+4}" fill="#6fcfc0" font-size="11.5" letter-spacing="3">{escape(title)}</text>{chips}'
        y = bottom + 22
    h = y + 10
    inner = f'<rect x="22" y="22" width="856" height="{h-44}" rx="18" fill="url(#inner)" stroke="#1d5d58"/>'
    return frame(900, h, inner + body)

def main():
    os.makedirs(OUT, exist_ok=True)
    if MOCK:
        now = datetime.now(timezone.utc).isoformat()
        u = {"login": USER, "name": "Balasaran.V", "bio": "Developer passionate about AI and full-stack systems. I build, break, and learn — mostly open-source.",
             "location": "Salem, Tamil Nadu", "blog": "https://balasarans-portfolio.netlify.app/", "public_repos": 14, "followers": 5, "following": 5,
             "_repos": [{"name": n, "description": d, "language": l, "stargazers_count": s, "pushed_at": now, "fork": False}
                        for n, d, l, s in [("researchpilot-ai", "An automated research discovery platform with seven modular agents, daily literature collection, research gap analysis, and a GitHub-powered dashboard.", "Python", 1),
                                           ("AI-ML", "This repository showcases my hands-on work and learnings from an AI & Machine Learning internship.", "Jupyter Notebook", 1),
                                           ("Hospital-appointment-system", "", "Java", 1), ("Hospital-appointment-backend", "", "Java", 0)]]}
        avatar = base64.b64encode(b"").decode()
    else:
        u = api(f"/users/{USER}")
        repos = [r for r in api(f"/users/{USER}/repos?per_page=100&sort=pushed") if not r["fork"] and r["name"].lower() != USER.lower()]
        u["_repos"] = repos
        avatar = fetch_b64(u["avatar_url"] + "&s=200")
    repos = u["_repos"]
    seen = []
    for r in repos:
        if r.get("language") and r["language"] not in seen: seen.append(r["language"])
    for name, svg in {"hero": hero(u, seen, avatar), "population": population(u), "landmarks": landmarks(repos), "about": about(u), "toolkit": toolkit()}.items():
        with open(f"{OUT}/{name}.svg", "w", encoding="utf-8") as f: f.write(svg)
    print("generated", os.listdir(OUT))

if __name__ == "__main__":
    main()
