<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Introducing the Kilometers ↔ Miles Converter', 
      description: 'A simple, privacy-first, browser-based tool that instantly converts distances between kilometers and miles with five-decimal precision.' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'How Real-Time Conversion Works', 
      description: 'Explore the mechanics of live updates: instant recalculation on every keystroke and why results appear without any page reload.' 
    },
    { 
      href: '/blog/posts/post3', 
      title: 'Getting Started Guide', 
      description: 'Quick guide to using the tool — just start typing a value in either field and watch the opposite unit update immediately.' 
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Understanding Precision Rules', 
      description: 'Why every result shows exactly five decimal places and how negative values or zeros are handled by our engine.' 
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Handling Invalid Input', 
      description: 'The tool gracefully clears the opposite field when symbols or letters are typed to prevent misleading results.' 
    },
    { 
      href: '/blog/posts/post6', 
      title: 'The Exact Conversion Factors', 
      description: 'Details on the standard factors (1 mi = 1.609344 km) and why they ensure high-accuracy results for engineering.' 
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Practical Everyday Use Cases', 
      description: 'Real-world examples: converting running distances, road trip planning, and comparing speed limits instantly.' 
    }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="Learn how to get the most from the AxelBase live converter — tips, precision details, and practical usage scenarios." />
</svelte:head>

<div class="container py-5 mt-4">
  <header class="text-center mb-5" in:fly={{ y: -20, duration: 800 }}>
    <span class="badge rounded-pill px-3 py-2 mb-3 shadow-sm" style="background: #fffdf0; color: var(--brand-ivory); border: 1px solid var(--brand-ivory);">
      Latest Updates
    </span>
    <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-ivory); letter-spacing: -1.5px;">
      AxelBase Insights
    </h1>
    <p class="text-muted mx-auto fs-5" style="max-width: 750px; line-height: 1.6;">
      Practical guides and tips for our browser-based conversion tools. 
      Everything happens locally in your browser for <strong>maximum privacy</strong>.
    </p>
    <div class="mt-3">
        <a href="https://github.com/yourusername/km-mi-converter" target="_blank" class="github-link">
            View on GitHub <i class="bi bi-github"></i>
        </a>
    </div>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card h-100 p-4">
          <div class="card-body p-0 d-flex flex-column">
            <h2 class="post-title mb-3">{post.title}</h2>
            <p class="post-description text-muted small flex-grow-1">{post.description}</p>
            <div class="read-more mt-3">
              <span>Read Article</span>
              <span class="arrow">→</span>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
  }

  .post-card {
    text-decoration: none;
    transition: var(--transition-smooth);
    border: 1px solid rgba(225, 204, 79, 0.05);
  }

  .post-card:hover {
    border-color: var(--brand-ivory);
    background: #fffdf0;
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    color: var(--text-dark);
    line-height: 1.3;
    transition: color 0.3s ease;
  }

  .post-card:hover .post-title {
    color: var(--brand-ivory-hover);
  }

  .post-description {
    line-height: 1.6;
  }

  .read-more {
    font-weight: 700;
    font-size: 0.9rem;
    color: var(--brand-ivory);
    text-transform: uppercase;
    letter-spacing: 0.5px;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .arrow {
    transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .post-card:hover .arrow {
    transform: translateX(8px);
  }

  .github-link {
    color: #888;
    text-decoration: none;
    font-weight: 500;
    font-size: 0.9rem;
    transition: color 0.3s;
  }

  .github-link:hover {
    color: var(--text-dark);
  }

  /* Responsive Adjustments */
  @media (max-width: 768px) {
    .display-4 {
      font-size: 2.5rem;
    }
    .posts-grid {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }
  }
</style>