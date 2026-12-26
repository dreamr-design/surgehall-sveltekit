<script>
  import { asset, resolve } from '$app/paths';

  let { data } = $props();
</script>

<main id="main">
    <section class="page-hero dark">
      <span class="reg reg--tr" aria-hidden="true">+</span>
      <div class="wrap">
        <p class="kicker">The Zone Report</p>
        <h1>Notes from the <span class="slant">floor.</span></h1>
        <p class="lead">The Surgehall coaches write down what they teach: heart-rate training, strength blocks, playlists, mobility, and how to survive your first month. A new post every six weeks or so, on a Tuesday.</p>
      </div>
    </section>
    <div class="zonebar"></div>

    <section class="section" aria-label="Latest posts">
      <div class="wrap">
        <div class="posts">
          {#each data.posts as post}
            <article class="post-card">
              <a class="post-card__media" href="{resolve(post.url)}" tabindex="-1"><img src="{asset('assets/' + post.cover)}" alt="{post.alt}" width="800" height="500" loading="lazy"></a>
              <div class="post-card__body">
                <div class="meta"><span>Zone Report</span><span>{post.date}</span></div>
                <h2><a href="{resolve(post.url)}">{post.title}</a></h2>
                <p>{post.description}</p>
                <p class="post-card__by">From the Surgehall coaches</p>
              </div>
            </article>
          {/each}
        </div>

        <nav class="pagination" aria-label="Blog pages">
          {#if data.paginator.prev}<a class="pagination__step" href="{resolve(data.paginator.prev)}">&larr; Newer</a>{/if}
          {#if data.paginator.next}<a class="pagination__step" href="{resolve(data.paginator.next)}">Older &rarr;</a>{/if}
        </nav>
      </div>
    </section>
  </main>
