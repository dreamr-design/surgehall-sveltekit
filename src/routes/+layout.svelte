<script>
  import { asset, resolve } from '$app/paths';
  import { page } from '$app/state';
  import { site } from '#lib/site.js';

  let { children } = $props();
</script>

<svelte:head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{page.data.title}</title>
<meta name="description" content="{page.data.description}">
<link rel="icon" href="{asset('assets/img/favicon.svg')}" type="image/svg+xml">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@700;800;900&family=JetBrains+Mono:wght@500;700&family=Schibsted+Grotesk:wght@400;500;700&display=swap" rel="stylesheet">

<link rel="stylesheet" href="{asset('assets/css/styles.css')}">
<script src="{asset('assets/js/main.js')}" defer></script>
</svelte:head>

<a class="skip-link" href="#main">Skip to content</a>

  <header class="site-header">
    <div class="wrap header-inner">
      <a class="logo" href="{resolve('/')}" aria-label="Surgehall Athletic Club home">
        <svg viewBox="0 0 52 34" aria-hidden="true"><path class="logo-plate" d="M9 0h43l-9 34H0z"/><path class="logo-beat" d="M5 19h11l4-9 5 16 5-12 3 5h12"/></svg>
        <span>Surgehall</span>
      </a>
      <button class="nav-toggle" type="button" aria-expanded="false" aria-controls="site-nav" aria-label="Open menu"><span></span></button>
      <nav class="site-nav" id="site-nav" aria-label="Main">
        <ul>
          <li><a href="{resolve('/')}" aria-current={page.route.id === '/' ? 'page' : undefined}>Home</a></li>
          <li><a href="{resolve('/')}#schedule">Schedule</a></li>
          <li><a href="{resolve('/pricing/')}" aria-current={page.route.id === '/pricing' ? 'page' : undefined}>Pricing</a></li>
          <li><a href="{resolve('/about/')}" aria-current={page.route.id === '/about' ? 'page' : undefined}>About</a></li>
          <li><a href="{resolve('/blog/')}" aria-current={['/blog', '/blog/page/[number]'].includes(page.route.id) ? 'page' : undefined}>Blog</a></li>
          <li><a href="{resolve('/contact/')}" aria-current={page.route.id === '/contact' ? 'page' : undefined}>Contact</a></li>
        </ul>
      </nav>
      <div class="header-actions">
        <a class="btn btn--sm" href="{resolve('/contact/')}">Free class</a>
      </div>
    </div>
  </header>
{@render children()}
<footer class="site-footer dark">
    <div class="wrap">
      <div class="footer-grid">
        <div>
          <a class="logo" href="{resolve('/')}" aria-label="Surgehall Athletic Club home">
            <svg viewBox="0 0 52 34" aria-hidden="true"><path class="logo-plate" d="M9 0h43l-9 34H0z"/><path class="logo-beat" d="M5 19h11l4-9 5 16 5-12 3 5h12"/></svg>
            <span>Surgehall</span>
          </a>
          <p>A heart-rate coded training club in Denver's RiNo district. Five zones, one floor, no coasting.</p>
        </div>
        <div>
          <h2>Explore</h2>
          <ul><li><a href="{resolve('/')}">Home</a></li><li><a href="{resolve('/')}#schedule">Schedule</a></li><li><a href="{resolve('/pricing/')}">Pricing</a></li><li><a href="{resolve('/about/')}">About</a></li><li><a href="{resolve('/blog/')}">Blog</a></li><li><a href="{resolve('/contact/')}">Contact</a></li></ul>
        </div>
        <div>
          <h2>Classes</h2>
          <ul><li><a href="{resolve('/')}#classes">Ignite</a></li><li><a href="{resolve('/')}#classes">Iron</a></li><li><a href="{resolve('/')}#classes">Ride</a></li><li><a href="{resolve('/')}#classes">Row</a></li><li><a href="{resolve('/')}#classes">Flow</a></li></ul>
        </div>
        <div>
          <h2>Visit</h2>
          <ul><li>1180 Foundry Lane</li><li>Denver, CO 80216</li><li><a href="tel:+17205550147">720 555 0147</a></li><li><a href="mailto:support@dreamrdesign.com">support@dreamrdesign.com</a></li></ul>
        </div>
      </div>
      <div class="legal"><span>&copy; {new Date().getFullYear()} Surgehall Athletic Club</span><span>Train in every zone</span></div>
      <p class="theme-credit">Free theme by <a href="https://dreamrdesign.com" rel="noopener">Dreamr</a>. Built with <a href="https://chatsy.ai" rel="noopener">Chatsy AI chat</a> and <a href="https://slapform.com" rel="noopener">Slapform forms</a>.</p>
    </div>
    <div class="zonebar"></div>
  </footer>
{#if site.chatsy_agent_id}
<script src="https://cdn.jsdelivr.net/npm/chatsy@latest/dist/chatsy.min.js" data-agent-id="{site.chatsy_agent_id}" data-button-background-color="#ff3b30" data-button-text-color="#000000"></script>
{/if}
{#if site.slapform_form_id}
<script src="https://cdn.jsdelivr.net/npm/slapform@latest/dist/slapform.min.js" defer></script>
{/if}
