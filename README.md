const T = { cf: { cacheTtl: 300, cacheEverything: true } };
const fa = (n, d = 0) =>
  n == null ? "—" : Number(n).toLocaleString("fa-IR", { maximumFractionDigits: d });
const esc = (s) =>
  String(s).replace(/[&<>"]/g, (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" }[c]));

async function getPrices() {
  const o = { usd: null, eur: null, gbp: null, try: null, gold: null };
  try {
    const j = await (await fetch("https://open.er-api.com/v6/latest/USD", T)).json();
    o.usd = j.rates?.IRR ?? null;
    o.eur = j.rates?.EUR ? 1 / j.rates.EUR : null;
    o.gbp = j.rates?.GBP ? 1 / j.rates.GBP : null;
    o.try = j.rates?.TRY ?? null;
  } catch {}
  try {
    const j = await (await fetch("https://api.gold-api.com/price/XAU", T)).json();
    o.gold = j.price ?? null;
  } catch {}
  return o;
}

async function getNews(limit = 10) {
  try {
    const xml = await (await fetch("https://feeds.bbci.co.uk/persian/rss.xml", T)).text();
    const pick = (s, t) => {
      const m = s.match(new RegExp(`<${t}>(?:<!\\[CDATA\\[)?([\\s\\S]*?)(?:\\]\\]>)?</${t}>`));
      return m ? m[1].trim() : "";
    };
    return [...xml.matchAll(/<item>([\s\S]*?)<\/item>/g)].slice(0, limit).map(([, it]) => ({
      title: pick(it, "title"),
      link: pick(it, "link"),
      desc: pick(it, "description"),
    }));
  } catch {
    return [];
  }
}

const CSS = `:root{--bg:#f6f7f9;--card:#fff;--text:#16181d;--muted:#6b7280;--accent:#0f766e;--border:#e5e7eb}
@media(prefers-color-scheme:dark){:root{--bg:#0e1116;--card:#171b22;--text:#e8eaed;--muted:#9aa3af;--accent:#2dd4bf;--border:#262c36}}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font-family:Tahoma,sans-serif;line-height:1.8}
header{padding:20px;text-align:center;border-bottom:1px solid var(--border);background:var(--card)}
header h1{margin:0;font-size:1.4rem;color:var(--accent)}
main{max-width:960px;margin:0 auto;padding:16px}h2{font-size:1.1rem;margin:24px 0 10px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px}
.card{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:14px;margin-bottom:10px}
.grid .card{margin:0}.label{color:var(--muted);font-size:.8rem}.value{font-size:1.3rem;font-weight:700}
a{color:inherit;text-decoration:none}a:hover h3{color:var(--accent)}
h3{margin:0 0 4px;font-size:1rem}p{margin:0;color:var(--muted);font-size:.9rem}
footer{text-align:center;color:var(--muted);font-size:.8rem;padding:20px}`;

export default {
  async fetch(req) {
    const { pathname } = new URL(req.url);

    if (pathname === "/api/prices") return Response.json(await getPrices());
    if (pathname === "/api/news") return Response.json(await getNews());
    if (pathname !== "/") return new Response("Not found", { status: 404 });

    const [p, news] = await Promise.all([getPrices(), getNews()]);
    const cards = [
      ["دلار آمریکا (نرخ رسمی - ریال)", fa(p.usd)],
      ["یورو (به دلار)", fa(p.eur, 3)],
      ["پوند (به دلار)", fa(p.gbp, 3)],
      ["لیر ترکیه (به ازای ۱ دلار)", fa(p.try, 2)],
      ["اونس جهانی طلا (دلار)", fa(p.gold, 2)],
    ]
      .map(([l, v]) => `<div class="card"><div class="label">${l}</div><div class="value">${v}</div></div>`)
      .join("");

    const newsHtml = news.length
      ? news
          .filter((n) => n.link.startsWith("https://"))
          .map(
            (n) =>
              `<div class="card"><a href="${esc(n.link)}" target="_blank" rel="noopener noreferrer"><h3>${esc(
                n.title
              )}</h3><p>${esc(n.desc)}</p></a></div>`
          )
          .join("")
      : "<p>خبری دریافت نشد.</p>";

    const html = `<!doctype html><html lang="fa" dir="rtl"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>بازار روز | قیمت ارز، طلا و اخبار</title><style>${CSS}</style></head>
<body><header><h1>بازار روز</h1></header><main>
<h2>قیمت‌ها</h2><div class="grid">${cards}</div>
<h2>آخرین اخبار</h2>${newsHtml}</main>
<footer>داده‌ها هر ۵ دقیقه به‌روز می‌شوند</footer></body></html>`;

    return new Response(html, { headers: { "content-type": "text/html; charset=utf-8" } });
  },
};
