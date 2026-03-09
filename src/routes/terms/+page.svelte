<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Kilometers ↔ Miles Converter</title>
  <meta name="description" content="Terms of use for the Kilometers to Miles Converter — a free, client-side, no-warranty distance conversion tool." />
  <meta property="og:title" content="Terms and Conditions | Kilometers ↔ Miles Converter" />
  <meta property="og:description" content="Terms of use for the Kilometers to Miles Converter — a free, client-side, no-warranty distance conversion tool." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Kilometers ↔ Miles Converter</strong> (the "Tool"), you agree to be bound by these Terms and Conditions. If you do not agree, please do not use the Tool. These terms may be updated; continued use after changes constitutes acceptance.</p>

    <h2>2. Description of Service</h2>
    <p>The Tool is a free, static, client-side web utility that performs instant bidirectional conversion between kilometers and miles using the standard factors 0.621371 and 1.609344, displaying results to five decimal places. All processing occurs in your browser. There is no account creation, login, or data submission required.</p>

    <h2>3. No Warranty / As-Is Basis</h2>
    <p>The Tool is provided <strong>"as is"</strong> and <strong>"as available"</strong> without any warranties of any kind, express or implied, including but not limited to accuracy, reliability, fitness for a particular purpose, or non-infringement. We do not guarantee that conversions will be error-free or suitable for navigation, legal, medical, engineering, or safety-critical decisions. <strong>Use at your own risk</strong>.</p>

    <h2>4. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any direct, indirect, incidental, consequential, special, or punitive damages arising from your use of or inability to use the Tool, even if advised of the possibility of such damages. This includes (but is not limited to) errors in conversion results, loss of data, or decisions made based on displayed values.</p>

    <h2>5. Prohibited Uses</h2>
    <p>You may not:</p>
    <ul>
      <li>Use the Tool for any unlawful purpose.</li>
      <li>Attempt to reverse-engineer, copy, or create derivative works of the Tool beyond fair use.</li>
      <li>Use automated systems to scrape or overload the static site.</li>
    </ul>

    <h2>6. Intellectual Property</h2>
    <p>The design, layout, and JavaScript logic are © 2026 [AxelBase]. You may link to, bookmark, or share the Tool freely. Reuse of substantial portions of the code or design requires explicit permission.</p>

    <h2>7. Third-Party Resources</h2>
    <p>The Tool loads Bootstrap from public CDNs. We are not responsible for CDN availability, security, or changes in those files. Your use of CDNs is subject to their respective terms.</p>

    <h2>8. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where you reside, without regard to conflict of law principles. Any disputes shall be resolved in the courts of your locality.</p>

    <h2>9. Changes to Terms</h2>
    <p>We may modify these Terms at any time. The updated version will be posted here with a revised effective date. Your continued use after changes indicates acceptance.</p>

    <h2>10. Contact</h2>
    <p>Questions about these Terms can be directed via an issue on the <a href="https://github.com/axelbase/inches-to-millimetres-converter" target="_blank" rel="noopener noreferrer">GitHub repository</a>.</p>

    <p class="italic-note"><strong>By using this converter you accept these terms and understand it is provided free of charge with no warranties or guarantees of accuracy for critical applications.</strong></p>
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