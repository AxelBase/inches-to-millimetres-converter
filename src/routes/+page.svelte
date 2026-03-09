<script lang="ts">
    import { fly } from 'svelte/transition';
        import { base } from '$app/paths';

    let inches = '';
    let millimeters = '';

    function updateFromInches() {
        if (inches === '' || isNaN(Number(inches))) {
            millimeters = '';
        } else {
            const value = Number(inches) * 25.4;
            millimeters = Number(value.toFixed(5)).toString();
        }
    }

    function updateFromMillimeters() {
        if (millimeters === '' || isNaN(Number(millimeters))) {
            inches = '';
        } else {
            const value = Number(millimeters) / 25.4;
            inches = Number(value.toFixed(5)).toString();
        }
    }
</script>

<svelte:head>
  <title>Kilometers to Miles Converter – Instant, Precise, Bidirectional</title>
  <meta name="description" content="Free real-time kilometers ↔ miles converter with 5 decimal places precision. Fully browser-based, no ads, no tracking, works offline. Accurate conversion using standard factors." />
  <meta name="keywords" content="kilometers to miles, miles to kilometers, km to mi converter, distance converter, precise conversion, free converter, offline converter" />
  <meta name="robots" content="index, follow" />
  
  <!-- Open Graph / Facebook -->
  <meta property="og:title" content="Kilometers ↔ Miles Converter – Live & Precise" />
  <meta property="og:description" content="Instant bidirectional conversion between km and mi with five decimal places. 100% client-side, private, and free. No sign-up, no data collection." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="{base}/" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- add a real 1200×630 image later -->
  <meta property="og:site_name" content="AxelBase Converters" />

  <!-- Twitter / X -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Kilometers ↔ Miles Converter – Instant & Accurate" />
  <meta name="twitter:description" content="Convert km to miles or miles to km live in your browser with 5-decimal precision. Private, offline-capable, no tracking." />
  <meta name="twitter:image" content="{base}/AxelLab-Logo1.jpg" />
</svelte:head>

<section id="home" class="d-flex align-items-center justify-content-center min-vh-100">
    <div class="container" in:fly={{ y: 30, duration: 800 }}>
        <div class="text-center mb-5">
            <h1 class="display-3 fw-bold mb-3" style="color: var(--brand-ivory); letter-spacing: -2px;">
                Inches to Millimeters
            </h1>
            <p class="text-muted fs-5 mx-auto" style="max-width: 600px;">
                Precise, live conversion with a smooth touch.
            </p>
        </div>

        <div class="row justify-content-center">
            <div class="col-12 col-md-8 col-lg-5">
                <div class="card p-4 p-md-5">
                    <div class="mb-4">
                        <label for="inch-input" class="form-label fw-bold text-uppercase small opacity-50 ms-2">Inches (in)</label>
                        <input
                            id="inch-input"
                            type="number"
                            class="form-control form-control-lg text-center"
                            placeholder="0.00"
                            bind:value={inches}
                            on:input={updateFromInches}
                        />
                    </div>

                    <div class="text-center my-3">
                        <div class="swap-bubbly">⇅</div>
                    </div>

                    <div class="mb-4">
                        <label for="mm-input" class="form-label fw-bold text-uppercase small opacity-50 ms-2">Millimeters (mm)</label>
                        <input
                            id="mm-input"
                            type="number"
                            class="form-control form-control-lg text-center"
                            placeholder="0.00"
                            bind:value={millimeters}
                            on:input={updateFromMillimeters}
                        />
                    </div>

                    <div class="info-tag text-center">
                        1 inch = 25.4 mm
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="about" class="bg-white py-5">
  <div class="container">
    <div class="text-center mb-5">
      <h2 class="fw-bold display-5">About AxelBase Converters</h2>
      <p class="lead text-muted mx-auto" style="max-width: 720px;">
        We create minimalist, high-precision, privacy-first web tools that help people bridge metric and imperial units effortlessly.
      </p>
    </div>

    <div class="row justify-content-center">
      <div class="col-lg-10">
        <p class="fs-5 lh-lg">
          AxelBase is dedicated to building small, focused utilities that solve everyday unit-conversion problems with maximum accuracy and zero compromise on privacy. Our Kilometers ↔ Miles Converter is the first in a series of tools designed for anyone who regularly needs to switch between metric and imperial distance measurements — runners, cyclists, travelers, students, engineers, fitness enthusiasts, and curious minds alike.
        </p>

        <p class="fs-5 lh-lg">
          Unlike bloated apps or ad-filled websites, this converter runs <strong>entirely inside your browser</strong>. No account, no sign-up, no data sent anywhere. Every calculation happens locally using JavaScript, so your entered values never leave your device. Once the page loads, the tool continues to work offline — perfect for airplanes, remote areas, or simply when you want speed without tracking.
        </p>

        <p class="fs-5 lh-lg">
          We chose five decimal places for every result because precision matters. A difference of 0.00001 miles might seem tiny, but over long distances (marathons, road trips, trail hikes) those decimals add up and can affect planning, pacing, or comparisons. The tool always uses the internationally accepted exact factors: <strong>1 kilometer = 0.621371 miles</strong> and <strong>1 mile = 1.609344 kilometers</strong>. No approximations, no rounded shortcuts.
        </p>

        <p class="fs-5 lh-lg">
          The interface is deliberately simple: two large input fields, instant bidirectional updates, clear labels, and a central arrow showing the connection between units. Type in kilometers → miles update. Type in miles → kilometers update. Delete or enter invalid characters → the opposite field clears gracefully. That’s it. No buttons, no forms, no distractions.
        </p>

        <p class="fs-5 lh-lg">
          We believe conversion tools should be boringly reliable — fast, accurate, private, and beautiful in their simplicity. AxelBase exists to fill that gap for people who want trustworthy results without handing over personal information or tolerating advertisements.
        </p>

        <p class="fs-5 lh-lg text-center mt-5 fw-semibold">
          Use it daily. Bookmark it. Share it. It’s yours — completely free, forever.
        </p>
      </div>
    </div>
  </div>
</section>

<section id="how-to-use" class="py-5">
  <div class="container text-center">
    <h2 class="fw-bold display-5 mb-5">How to Use the Converter</h2>

    <div class="row g-4 justify-content-center">
      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="mb-3">
            <span class="badge bg-primary rounded-pill fs-6 px-3 py-2">Step 1</span>
          </div>
          <h4 class="fw-bold">Enter Your Distance</h4>
          <p class="text-muted">
            Click or tap into either the <strong>Kilometers</strong> or <strong>Miles</strong> field and start typing your value. You can begin with whole numbers, decimals, or even negative values (useful for direction or elevation differences). No need to select a “from” unit — the tool treats both fields as equal starting points.
          </p>
          <p class="text-muted small mt-3">
            Tip: Use the Tab key to jump quickly between fields on desktop, or tap directly on mobile.
          </p>
        </div>
      </div>

      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="mb-3">
            <span class="badge bg-primary rounded-pill fs-6 px-3 py-2">Step 2</span>
          </div>
          <h4 class="fw-bold">Watch It Convert Live</h4>
          <p class="text-muted">
            As soon as you type or change a digit, the opposite field updates instantly — no “Convert” button required. If you enter 42 in kilometers, the miles field shows 26.09882 within milliseconds. Switch to miles and type 100 — kilometers immediately become 160.93440. The conversion is bidirectional and continuous.
          </p>
          <p class="text-muted small mt-3">
            Everything happens in your browser with zero delay from servers.
          </p>
        </div>
      </div>

      <div class="col-md-4">
        <div class="p-4 bg-white rounded-4 shadow-sm h-100">
          <div class="mb-3">
            <span class="badge bg-primary rounded-pill fs-6 px-3 py-2">Step 3</span>
          </div>
          <h4 class="fw-bold">Read Precise Results</h4>
          <p class="text-muted">
            Every output is formatted to <strong>exactly five decimal places</strong>, even if that means showing trailing zeros (e.g., 5 km = 3.10686 mi). This consistency helps when comparing close values or tracking small changes over time. Negative numbers convert normally, and zero displays as 0.00000.
          </p>
          <p class="text-muted small mt-3">
            Invalid input (letters, symbols) clears the opposite field automatically — keeping results trustworthy.
          </p>
        </div>
      </div>
    </div>

    <div class="mt-5 pt-4">
      <p class="lead fw-medium">
        That’s literally all there is to it. No registration, no ads, no complicated settings. Just type and read.
      </p>
      <p class="text-muted">
        Pro tip: Add the page to your phone’s home screen for one-tap access during runs, trips, or study sessions. Because it’s static and client-side, it loads quickly and works offline after the first visit.
      </p>
    </div>
  </div>
</section>

<section id="faq" class="bg-white py-5">
  <div class="container" style="max-width: 860px;">
    <h2 class="fw-bold display-5 text-center mb-5">Frequently Asked Questions</h2>

    <div class="accordion accordion-flush" id="faqAccordion">
      
      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
            Is the converter completely free?
          </button>
        </h2>
        <div id="faq1" class="accordion-collapse collapse show">
          <div class="accordion-body">
            Yes — 100% free, no ads, no subscriptions, no hidden limits. You can use it as often as you want, forever.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
            Does it collect any of my data?
          </button>
        </h2>
        <div id="faq2" class="accordion-collapse collapse">
          <div class="accordion-body">
            No. The tool is fully client-side. Nothing you type is sent to any server, logged, or stored. Your entered distances stay only in your browser memory during the session.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
            What are the exact conversion factors used?
          </button>
        </h2>
        <div id="faq3" class="accordion-collapse collapse">
          <div class="accordion-body">
            We use the internationally standardized factors: 1 kilometer = 0.621371 miles and 1 mile = 1.609344 kilometers. These are exact values derived from official definitions (meter, inch, yard).
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
            Why always five decimal places — even trailing zeros?
          </button>
        </h2>
        <div id="faq4" class="accordion-collapse collapse">
          <div class="accordion-body">
            Five decimals provide enough detail for most practical needs (running paces, trip planning, comparisons) while keeping the display consistent and readable. Trailing zeros ensure you always see the full promised precision.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
            Can I use negative numbers or very large/small values?
          </button>
        </h2>
        <div id="faq5" class="accordion-collapse collapse">
          <div class="accordion-body">
            Yes — negative values convert normally (useful for direction or offsets). Very large or tiny numbers work within normal JavaScript number limits and still show five decimals.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
            What happens if I type letters or invalid characters?
          </button>
        </h2>
        <div id="faq6" class="accordion-collapse collapse">
          <div class="accordion-body">
            The opposite field clears immediately. This prevents misleading results and gives clear feedback that the input needs to be a valid number.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq7">
            Does it work offline?
          </button>
        </h2>
        <div id="faq7" class="accordion-collapse collapse">
          <div class="accordion-body">
            Yes — after the first load, the page is fully functional offline. Ideal for travel, flights, or areas with poor internet.
          </div>
        </div>
      </div>

      <div class="accordion-item">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq8">
            Can I add this to my phone’s home screen?
          </button>
        </h2>
        <div id="faq8" class="accordion-collapse collapse">
          <div class="accordion-body">
            Absolutely. On iOS tap Share → Add to Home Screen; on Android tap the menu → Add to home screen. It behaves like a lightweight app.
          </div>
        </div>
      </div>

    </div>

    <p class="text-center mt-5 text-muted fst-italic">
      Still have questions? Feel free to reach out via the GitHub repository.
    </p>
  </div>
</section>

<style>
    .swap-bubbly {
        width: 50px;
        height: 50px;
        background: #fffdf0;
        color: var(--brand-ivory);
        border: 2px solid var(--brand-ivory);
        border-radius: 50%;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        font-weight: bold;
        font-size: 1.4rem;
        transition: var(--transition-smooth);
    }

    .swap-bubbly:hover {
        background: var(--brand-ivory);
        color: white;
        transform: rotate(180deg);
    }

    .info-tag {
        background: #f8f9fa;
        padding: 8px 20px;
        border-radius: 50px;
        font-size: 0.85rem;
        font-weight: 600;
        color: #888;
        display: inline-block;
        margin: 0 auto;
    }
</style>