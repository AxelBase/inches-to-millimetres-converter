<script lang="ts">
    import "../app.css";
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';
    
    const currentYear = new Date().getFullYear();
    let isDropdownOpen = false;
    
    function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
    function closeDropdown() { isDropdownOpen = false; }
    
    function clickOutside(node: HTMLElement) {
        const handleClick = (event: MouseEvent) => {
            if (node && !node.contains(event.target as Node)) {
                node.dispatchEvent(new CustomEvent('click_outside'));
            }
        };
        document.addEventListener('click', handleClick, true);
        return {
            destroy() { document.removeEventListener('click', handleClick, true); }
        };
    }
</script>

<header class="custom-navbar sticky-top bg-white shadow-sm py-2">
    <nav class="container d-flex justify-content-between align-items-center">
        
        <div class="d-flex align-items-center gap-3">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" style="height: 40px;" class="me-2" />
                <span class="brand-name fw-bold fs-4">AxelBase</span>
            </a>

            <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
                <button 
                    class="bmac-button d-flex align-items-center gap-2 border-0 px-3 py-2 rounded-pill shadow-sm"
                    on:click={toggleDropdown}
                >
                    <span class="d-none d-md-inline fw-semibold">Buy me a Coffee</span>
                </button>

                {#if isDropdownOpen}
                    <div class="bmac-dropdown mt-2" transition:fly={{ y: -10, duration: 300 }}>
                        <a href="https://buymeacoffee.com/axelbase/3" target="_blank" on:click={closeDropdown}>
                            <span class="amount">$3</span> <span>Espresso</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase/5" target="_blank" on:click={closeDropdown}>
                            <span class="amount">$5</span> <span>Latte</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase/10" target="_blank" on:click={closeDropdown}>
                            <span class="amount">$10</span> <span>Breakfast</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-amount">
                            Custom Amount
                        </a>

                           <a
              href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
              on:click={closeDropdown}
              class="custom-amount"
            >
              Bitcoin
            </a>

                    </div>
                {/if}
            </div>
        </div>

        <ul class="d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
            <li><a class="nav-link-custom" href="{base}/">Home</a></li>
            <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
            <li><a class="nav-link-custom" href="{base}/#how-to-use">How to Use</a></li>
            <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
            <li><a class="nav-link-custom" href="{base}/blog">Blog</a></li>
        </ul>
    </nav>
</header>

<main>
    <slot />
</main>

<footer class="relative border-top py-3">
    <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center small">
        <p class="m-0 fw-medium">© {currentYear} AxelBase Inches to Millimeters Converter</p>
        <div class="d-flex gap-4 mt-2 mt-md-0">
            <a href="{base}/privacy" class="footer-link">Privacy Policy</a>
            <a href="{base}/terms" class="footer-link">Terms & Conditions</a>
        </div>
    </div>
</footer>

<style>
    .brand-name {
        color: var(--text-dark);
        letter-spacing: -1px;
    }

    .nav-link-custom {
        color: #666;
        font-weight: 600;
        text-decoration: none;
        transition: var(--transition-smooth);
        position: relative;
    }

    .nav-link-custom:hover {
        color: var(--brand-ivory);
        transform: translateY(-2px);
    }

    .bmac-button {
        background: var(--brand-ivory);
        color: white;
        transition: var(--transition-smooth);
    }

    .bmac-button:hover {
        background: var(--brand-ivory-hover);
        transform: scale(1.05);
    }

    .bmac-dropdown {
        position: absolute;
        top: 100%;
        left: 0;
        width: 220px;
        background: white;
        border-radius: 20px;
        box-shadow: 0 15px 35px rgba(0,0,0,0.1);
        padding: 10px;
        z-index: 1000;
    }

    .bmac-dropdown a {
        display: flex;
        justify-content: space-between;
        padding: 10px 15px;
        color: var(--text-dark);
        text-decoration: none;
        border-radius: 12px;
        transition: background 0.2s;
        font-weight: 500;
    }

    .bmac-dropdown a:hover {
        background: #fffdf0;
        color: var(--brand-ivory-hover);
    }

    .amount {
        color: var(--brand-ivory);
        font-weight: 700;
    }

    .footer-link {
        text-decoration: none;
        color: #888;
        transition: color 0.3s;
    }

    .footer-link:hover {
        color: var(--brand-ivory);
    }
</style>