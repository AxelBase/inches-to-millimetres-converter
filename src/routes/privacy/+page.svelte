<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Kilometers ↔ Miles Converter</title>
  <meta name="description" content="Our privacy policy for the Kilometers to Miles Converter — a fully client-side tool that collects no personal data and processes everything in your browser." />
  <meta property="og:title" content="Privacy Policy | Kilometers ↔ Miles Converter" />
  <meta property="og:description" content="Our privacy policy for the Kilometers to Miles Converter — a fully client-side tool that collects no personal data and processes everything in your browser." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Kilometers ↔ Miles Converter</strong>, a simple, free, browser-based utility for instant and precise distance conversion between kilometers and miles. We are deeply committed to user privacy. This tool operates <strong>entirely client-side</strong> — meaning all calculations happen in your web browser and <strong>no data is ever sent to us or any third party</strong>. This Privacy Policy explains our zero-data-collection approach in clear detail.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>Because the converter runs 100% locally, we do not collect, store, log, or transmit any of the following:</p>
    <ul>
      <li><strong>Personal information</strong> — no names, emails, phone numbers, or any identifiers.</li>
      <li><strong>Input values</strong> — the numbers you type (kilometers or miles) stay only in your browser memory during your session.</li>
      <li><strong>Technical data</strong> — no IP addresses, browser fingerprints, device details, geolocation, or usage timestamps.</li>
      <li><strong>Analytics or tracking</strong> — we use no Google Analytics, Matomo, Plausible, cookies, pixels, or any telemetry service.</li>
    </ul>
    <p>Your entered distances never leave your device. There are no servers involved in processing or storing anything.</p>

    <h2>3. How the Tool Operates</h2>
    <p>When you use the converter:</p>
    <ul>
      <li>All multiplication (using the factors 0.621371 and 1.609344) and formatting to five decimal places happens via JavaScript in your browser.</li>
      <li>Input is bound to reactive variables that update instantly on every keystroke — no form submission occurs.</li>
      <li>Any temporary data (your current input) exists only in browser memory and is discarded when you close or refresh the tab.</li>
      <li>No localStorage, sessionStorage, IndexedDB, or other persistent mechanisms are used.</li>
    </ul>
    <p>This architecture guarantees <strong>maximum privacy</strong> and works offline after the initial page load.</p>

    <h2>4. Third-Party Content & CDNs</h2>
    <p>The site loads Bootstrap CSS and JS from public CDNs (jsDelivr). These requests may send your IP address to the CDN provider — this is standard web behavior outside our control and does not involve us collecting or receiving any data about your usage of the converter.</p>

    <h2>5. Cookies and Similar Technologies</h2>
    <p>We <strong>do not use cookies</strong>, web beacons, local storage for tracking, or any other persistent identifier. Your visit remains completely <strong>stateless</strong>.</p>

    <h2>6. Security & Your Responsibility</h2>
    <p>While we collect nothing, security of your device is your responsibility. We recommend:</p>
    <ul>
      <li>Using an up-to-date browser with a good security posture.</li>
      <li>Avoiding public or shared computers for sensitive conversions.</li>
    </ul>

    <h2>7. Children’s Privacy</h2>
    <p>The tool is not directed to children under 13. We do not knowingly process data from children.</p>

    <h2>8. Changes to This Policy</h2>
    <p>We may revise this policy occasionally. Updates will appear here with a new effective date. Continued use constitutes acceptance of changes.</p>

    <h2>9. Contact</h2>
    <p>For questions about privacy, please open an issue on the <a href="https://github.com/axelbase/inches-to-millimetres-converter" target="_blank" rel="noopener noreferrer">GitHub repository</a>.</p>

    <p class="italic-note"><strong>By using this converter you acknowledge and agree that no personal data is collected, stored, or shared.</strong></p>
  </article>
</div>

<style>
  /* Paste the exact same <style> block from your blog posts here */
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-secondary);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-secondary);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-primary);
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-primary);
  }
  .prose ul li::marker {
    color: var(--accent-primary);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>