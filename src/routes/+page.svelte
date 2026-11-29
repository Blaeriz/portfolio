<script>
  import { onMount } from "svelte";

  const links = [
    { label: "GitHub", href: "https://github.com/Blaeriz" },
    { label: "LinkedIn", href: "https://www.linkedin.com/in/hppingle" },
    { label: "Email", href: "mailto:hppingle@yahoo.com" }
  ];

  const exchangeReadouts = [
    { value: "300K", unit: "orders/s", label: "with sub-millisecond p99, end to end" },
    { value: "150→80", unit: "µs p50", label: "after turning off NIC interrupt moderation" },
    { value: "<2", unit: "ms p50", label: "from match to market-data send" },
    { value: "1×", unit: "exactly once", label: "every order and payout, through leader kills and restarts" }
  ];

  const exchangeWork = [
    "Order management system and matching engine for a BTC prediction-market exchange, built as Raft-replicated state machines on Aeron Cluster, from prototype through public launch.",
    "The first prototype in Rust: raft-rs consensus, a durable write-ahead log, snapshot restore and authenticated ZeroMQ links between replicas.",
    "A real-time market-data WebSocket service in Rust, and the load and fault-injection harness that kills clusters, drops Kafka and flaps leaders before each release."
  ];

  const timingWork = [
    "Designed, installed and tested the NTP and White Rabbit time-synchronization architecture for India's second-largest public-sector bank.",
    "Measured picosecond-level standard deviation between grandmaster, master and White Rabbit nodes over fiber, on an oscilloscope.",
    "A cross-platform Rust tool for diagnosing whole fleets of GNSS and White Rabbit nodes, and a custom SNMP parser for NTP devices."
  ];

  const projects = [
    {
      name: "lob_sim",
      lang: "C",
      href: "https://github.com/Blaeriz/lob_sim",
      what: "Limit order book with price-time matching, red-black tree price levels and O(1) cancels.",
      metric: "15 ns match p50 · 258K ticks/s"
    },
    {
      name: "order_gen",
      lang: "C++",
      href: "https://github.com/Blaeriz/order_gen",
      what: "Lock-free, cache-line-aligned SPSC ring buffer with TSC-based latency histograms.",
      metric: "~60M orders/s"
    },
    {
      name: "arrow_engine",
      lang: "Rust",
      href: "https://github.com/Blaeriz/arrow_engine",
      what: "Equities trading engine: zero-copy binary feed parser, Arrow/Parquet history, one strategy trait for backtest, paper and live.",
      metric: "2.7K lines"
    }
  ];

  const stack = [
    { label: "Languages", items: ["Rust", "C++", "C"] },
    { label: "Messaging", items: ["Aeron", "ZeroMQ", "Kafka"] },
    { label: "Protocols", items: ["FIX", "SBE", "OUCH", "ITCH"] },
    { label: "Data", items: ["kdb+/q", "DuckDB", "MySQL", "Aurora"] },
    { label: "Profiling", items: ["Hyperfine", "DHAT", "Flamegraph", "Oha", "Tracing"] },
    { label: "Timing", items: ["NTP", "PTP", "White Rabbit"] }
  ];

  /** @type {HTMLElement} */
  let clockEl;
  /** @type {HTMLElement} */
  let ppsEl;

  const pad = (/** @type {number} */ n, w = 2) => String(n).padStart(w, "0");

  onMount(() => {
    const reduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    let lastSecond = -1;
    let frame = 0;
    let timer = 0;

    const render = () => {
      const now = new Date();
      const hms = `${pad(now.getUTCHours())}:${pad(now.getUTCMinutes())}:${pad(now.getUTCSeconds())}`;
      clockEl.textContent = reduced ? `${hms} UTC` : `${hms}.${pad(now.getUTCMilliseconds(), 3)} UTC`;
      const second = now.getUTCSeconds();
      if (!reduced && second !== lastSecond) {
        lastSecond = second;
        ppsEl.classList.remove("pulse");
        void ppsEl.offsetWidth;
        ppsEl.classList.add("pulse");
      }
    };

    if (reduced) {
      render();
      timer = window.setInterval(render, 1000);
    } else {
      const loop = () => {
        render();
        frame = requestAnimationFrame(loop);
      };
      loop();
    }

    return () => {
      cancelAnimationFrame(frame);
      clearInterval(timer);
    };
  });
</script>

<svelte:head>
  <title>Hrishikesh Pingle</title>
  <meta name="description" content="Hrishikesh Pingle builds low-latency exchanges and picosecond timing networks, in Rust and C++." />
  <meta name="color-scheme" content="light dark" />
  <meta property="og:title" content="Hrishikesh Pingle" />
  <meta property="og:description" content="I build exchanges and the clocks they run on." />
  <meta property="og:type" content="website" />
</svelte:head>

<div class="page">
  <header class="bar">
    <span class="name">Hrishikesh Pingle</span>
    <span class="clock" aria-hidden="true">
      <span class="pps" bind:this={ppsEl}></span>
      <span class="readout" bind:this={clockEl}>--:--:--.--- UTC</span>
    </span>
  </header>

  <main>
    <section class="hero">
      <h1>I build exchanges and the clocks they run on.</h1>
      <p class="lede">
        Founding engineer at Omnibook. Picosecond Latency Engineer at Safran Navigation &amp; Timing
        (WINspect). Most of that work is confidential; the public side projects are in C, C++ and Rust.
      </p>
      <nav class="actions" aria-label="Contact and resume">
        <a class="button" href="/Hrishikesh_Pingle.pdf" download>Resume (PDF)</a>
        {#each links as link}
          <a href={link.href} target={link.href.startsWith("http") ? "_blank" : undefined} rel="noopener noreferrer">{link.label}</a>
        {/each}
      </nav>
    </section>

    <section aria-labelledby="exchange">
      <h2 id="exchange" class="channel"><span class="num">01</span> Exchange</h2>
      <div class="role">
        <h3>Founding Engineer · Omnibook</h3>
        <span class="when">Sep 2026 – now</span>
      </div>
      <p>Building an RFQ exchange from the very first line of code for any and all financial instruments.</p>
      <dl class="readouts">
        {#each exchangeReadouts as r}
          <div class="cell">
            <dt><span class="value">{r.value}</span> <span class="unit">{r.unit}</span></dt>
            <dd>{r.label}</dd>
          </div>
        {/each}
      </dl>
      <ul class="work">
        {#each exchangeWork as item}<li>{item}</li>{/each}
      </ul>
    </section>

    <section aria-labelledby="timing">
      <h2 id="timing" class="channel"><span class="num">02</span> Timing</h2>
      <div class="role">
        <h3>Picosecond Latency Engineer · Safran Navigation &amp; Timing (WINspect)</h3>
        <span class="when">Jan 2026 – now</span>
      </div>
      <p>NTP, PTP and White Rabbit synchronization networks, from the fiber to the fleet tooling.</p>
      <ul class="work">
        {#each timingWork as item}<li>{item}</li>{/each}
      </ul>
    </section>

    <section aria-labelledby="public">
      <h2 id="public" class="channel"><span class="num">03</span> Public work</h2>
      <ul class="projects">
        {#each projects as p}
          <li>
            <div class="project-head">
              <a href={p.href} target="_blank" rel="noopener noreferrer">{p.name}</a>
              <span class="lang">{p.lang}</span>
            </div>
            <p>{p.what}</p>
            <span class="metric">{p.metric}</span>
          </li>
        {/each}
      </ul>
    </section>

    <section aria-labelledby="stack">
      <h2 id="stack" class="channel"><span class="num">04</span> Stack</h2>
      <dl class="stack">
        {#each stack as row}
          <div class="stack-row">
            <dt>{row.label}</dt>
            <dd>{#each row.items as item}<code>{item}</code>{/each}</dd>
          </div>
        {/each}
      </dl>
    </section>
  </main>

  <footer class="foot">
    <span>Clock is your browser's, not GPS-disciplined.</span>
    <span>
      {#each links as link, i}{#if i} · {/if}<a href={link.href} target={link.href.startsWith("http") ? "_blank" : undefined} rel="noopener noreferrer">{link.label}</a>{/each}
    </span>
  </footer>
</div>

<style>
  .page {
    max-width: 780px;
    margin: 0 auto;
    padding: 0 16px;
  }

  @media (min-width: 640px) {
    .page {
      padding: 0 32px;
    }
  }

  /* header bar */
  .bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    padding: 20px 0;
    border-bottom: 1px solid var(--line);
    font-family: var(--mono);
    font-size: 12.5px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  .name {
    font-weight: 500;
  }

  @media (max-width: 420px) {
    .bar {
      flex-wrap: wrap;
      font-size: 11.5px;
      letter-spacing: 0.05em;
    }
  }

  .clock {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    color: var(--muted);
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
  }

  .pps {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--accent);
    opacity: 0.35;
  }

  .pps:global(.pulse) {
    animation: pps 600ms ease-out;
  }

  @keyframes pps {
    0% {
      opacity: 1;
      box-shadow: 0 0 0 0 var(--accent);
    }
    100% {
      opacity: 0.35;
      box-shadow: 0 0 0 6px transparent;
    }
  }

  /* hero with a faint graticule */
  .hero {
    position: relative;
    padding: 72px 0 56px;
    border-top: 0;
  }

  .hero::before {
    content: "";
    position: absolute;
    inset: 0 -16px;
    z-index: -1;
    background-image:
      linear-gradient(var(--grid) 1px, transparent 1px),
      linear-gradient(90deg, var(--grid) 1px, transparent 1px);
    background-size: 40px 40px;
    -webkit-mask-image: radial-gradient(ellipse 70% 80% at 30% 40%, #000 30%, transparent 75%);
    mask-image: radial-gradient(ellipse 70% 80% at 30% 40%, #000 30%, transparent 75%);
  }

  h1 {
    margin: 0;
    max-width: 20ch;
    font-size: clamp(2.1rem, 7vw, 3.6rem);
    text-wrap: balance;
    font-weight: 500;
    line-height: 1.08;
    letter-spacing: -0.025em;
  }

  .lede {
    max-width: 60ch;
    margin: 24px 0 0;
    color: var(--muted);
  }

  .actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 12px 22px;
    margin-top: 32px;
    font-family: var(--mono);
    font-size: 14px;
  }

  .button {
    padding: 9px 16px;
    border: 1px solid var(--text);
    border-radius: 2px;
    text-decoration: none;
  }

  .button:hover,
  .button:focus-visible {
    border-color: var(--accent);
  }

  /* sections */
  section {
    padding: 40px 0;
    border-top: 1px solid var(--line);
  }

  .channel {
    display: flex;
    align-items: center;
    gap: 12px;
    margin: 0 0 24px;
    font-family: var(--mono);
    font-size: 12.5px;
    font-weight: 500;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--muted);
  }

  .num {
    color: var(--accent);
  }

  .role {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: baseline;
    gap: 4px 16px;
  }

  h3 {
    margin: 0;
    font-size: 1.15rem;
    font-weight: 600;
    letter-spacing: -0.01em;
  }

  .when {
    font-family: var(--mono);
    font-size: 13px;
    color: var(--muted);
    white-space: nowrap;
  }

  section > p {
    margin: 10px 0 0;
  }

  .work {
    margin: 20px 0 0;
    padding: 0;
    list-style: none;
  }

  .work li {
    position: relative;
    padding-left: 20px;
    margin-top: 10px;
    color: var(--muted);
  }

  .work li::before {
    content: "";
    position: absolute;
    left: 0;
    top: 0.8em;
    width: 8px;
    height: 1px;
    background: var(--accent);
  }

  /* readouts */
  .readouts {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1px;
    margin: 24px 0 0;
    background: var(--line);
    border: 1px solid var(--line);
  }

  @media (min-width: 560px) {
    .readouts {
      grid-template-columns: 1fr 1fr;
    }
  }

  .cell {
    padding: 16px 18px;
    background: var(--panel);
  }

  .cell dt {
    font-family: var(--mono);
    font-variant-numeric: tabular-nums;
  }

  .value {
    font-size: 1.6rem;
    font-weight: 500;
    letter-spacing: -0.02em;
  }

  .unit {
    font-size: 13px;
    color: var(--accent);
  }

  .cell dd {
    margin: 4px 0 0;
    font-size: 14px;
    line-height: 1.45;
    color: var(--muted);
  }

  /* projects */
  .projects {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .projects li + li {
    margin-top: 22px;
  }

  .project-head {
    display: flex;
    align-items: baseline;
    gap: 10px;
    font-family: var(--mono);
    font-weight: 500;
  }

  .lang {
    font-size: 12px;
    color: var(--muted);
  }

  .projects p {
    margin: 4px 0 0;
    color: var(--muted);
  }

  .metric {
    display: inline-block;
    margin-top: 6px;
    font-family: var(--mono);
    font-size: 13px;
    color: var(--accent);
  }

  /* stack */
  .stack {
    margin: 0;
  }

  .stack-row {
    display: grid;
    grid-template-columns: 1fr;
    gap: 6px;
    padding: 10px 0;
  }

  @media (min-width: 560px) {
    .stack-row {
      grid-template-columns: 120px 1fr;
      align-items: baseline;
    }
  }

  .stack dt {
    font-family: var(--mono);
    font-size: 12.5px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--muted);
  }

  .stack dd {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin: 0;
  }

  code {
    padding: 2px 8px;
    border: 1px solid var(--line);
    border-radius: 2px;
    background: var(--panel);
    font-family: var(--mono);
    font-size: 13.5px;
  }

  /* footer */
  .foot {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 8px 24px;
    padding: 28px 0 40px;
    border-top: 1px solid var(--line);
    font-family: var(--mono);
    font-size: 12.5px;
    color: var(--muted);
  }
</style>
