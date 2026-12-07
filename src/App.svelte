<script>
  import { onMount } from 'svelte';
  import Slime from './lib/Slime.svelte';
  import CatPet from './lib/CatPet.svelte';

  // --- 1. Core Toy Registry ---
  const toys = [
    { id: 'slime', label: 'Slime' },
    { id: 'cat', label: 'Cat' }
  ];

  let currentTab = $state('slime');

  // --- 2. Tab Switching & URL Hash Sync ---
  function changeTab(tabId) {
    modalStack = [];
    if (currentTab === tabId) return;

    currentTab = tabId;

    if (tabId !== 'slime') {
      history.replaceState(null, '', `#${tabId}`);
    } else {
      history.replaceState(null, '', window.location.pathname);
    }
  }

  // --- 3. Single-Layer Modal Stack ---
  let modalStack = $state([]);
  let anyModalOpen = $derived(modalStack.length > 0);

  function openModal(modalName) {
    modalStack = [modalName];
  }

  function closeModal() {
    modalStack = [];
  }

  // --- 4. Lightweight Built-in Toast ---
  let toastMessage = $state('');
  let toastTimer = null;

  function showToast(msg, duration = 2000) {
    toastMessage = msg;
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => {
      toastMessage = '';
    }, duration);
  }

  // --- 5. Mobile Back Button Routing Shield ---
  let isChangingHash = false;
  let backPressedOnce = false;
  let exitTimer = null;

  $effect(() => {
    if (typeof window === 'undefined') return;

    if (anyModalOpen && !location.hash.includes('modal')) {
      isChangingHash = true;
      location.hash = currentTab !== 'slime' ? `${currentTab}-modal` : 'modal';
    } else if (!anyModalOpen && location.hash.includes('modal')) {
      isChangingHash = true;
      history.back();
    }
  });

  onMount(() => {
    if (location.hash) {
      history.replaceState(null, '', window.location.pathname);
    }
    history.pushState(null, '', location.href);

    const handlePopState = () => {
      if (isChangingHash) {
        isChangingHash = false;
        return;
      }

      if (modalStack.length > 0) {
        modalStack = [];
        return;
      }

      const isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(
        navigator.userAgent
      );

      if (!isMobile) {
        history.back();
        return;
      }

      if (!backPressedOnce) {
        backPressedOnce = true;
        showToast('Press back again to exit.', 2000);
        history.pushState(
          null,
          '',
          currentTab !== 'slime' ? `#${currentTab}` : window.location.pathname
        );

        clearTimeout(exitTimer);
        exitTimer = setTimeout(() => {
          backPressedOnce = false;
        }, 2000);
      } else {
        history.back();
      }
    };

    window.addEventListener('popstate', handlePopState);
    return () => {
      window.removeEventListener('popstate', handlePopState);
      clearTimeout(exitTimer);
      clearTimeout(toastTimer);
    };
  });
</script>

<div class="app-container">
  <header class="app-header">
    <div class="brand-group">
      <span class="logo">Elegancesaurus</span>
      <span class="badge">TOYBOX</span>
    </div>
    <button type="button" class="icon-btn" onclick={() => openModal('info')} aria-label="Open info">
      ☰
    </button>
  </header>

  <main class="main-content">
    {#if currentTab === 'slime'}
      <Slime onNotify={showToast} />
    {:else if currentTab === 'cat'}
      <CatPet onNotify={showToast} />
    {/if}
  </main>

  <nav class="bottom-nav">
    {#each toys as toy}
      <button
        type="button"
        class:active={currentTab === toy.id}
        onclick={() => changeTab(toy.id)}
      >
        {toy.label}
      </button>
    {/each}
  </nav>

  {#if modalStack.includes('info')}
    <!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions -->
    <div class="modal-backdrop" onclick={(e) => e.target === e.currentTarget && closeModal()}>
      <div class="modal-card">
        <div class="modal-header">
          <span class="toy-code">OPEN SOURCE</span>
          <h3>Elegancesaurus Toybox</h3>
        </div>
        <p class="modal-desc">
          Zero-dependency SVG gooey physics & 1px wireframe fidget toys built with Vite + Svelte.
        </p>
        <div class="modal-actions">
          <a
            href="https://github.com/heyblooming1700/elegancesaurus-toybox"
            target="_blank"
            rel="noopener noreferrer"
            class="outline-link"
          >
            GitHub Repository ↗
          </a>
          <button type="button" class="close-btn" onclick={closeModal}>Close</button>
        </div>
      </div>
    </div>
  {/if}

  {#if toastMessage}
    <div class="simple-toast">{toastMessage}</div>
  {/if}
</div>

<style>
  .app-container {
    width: 100%;
    max-width: 480px;
    height: 100%;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    background-color: var(--bg-card);
    border-left: 1px solid var(--point-blue);
    border-right: 1px solid var(--point-blue);
    position: relative;
    overflow: hidden;
  }

  .app-header {
    height: 56px;
    padding: 0 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid var(--point-blue);
    flex-shrink: 0;
    z-index: 10;
  }

  .brand-group {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .logo {
    font-weight: 800;
    font-size: 1.1rem;
    color: var(--point-blue);
  }

  .badge {
    font-size: 0.65rem;
    font-weight: 800;
    padding: 2px 6px;
    border: 1px solid var(--point-blue);
    color: var(--point-blue);
    letter-spacing: 0.05em;
  }

  .icon-btn {
    background: none;
    border: none;
    color: var(--text-main);
    font-size: 1.25rem;
    cursor: pointer;
    padding: 4px 8px;
  }

  .main-content {
    flex-grow: 1;
    overflow: hidden;
    padding: 20px;
    display: flex;
    flex-direction: column;
    z-index: 5;
  }

  .bottom-nav {
    height: 60px;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    border-top: 1px solid var(--point-blue);
    background-color: var(--bg-card);
    flex-shrink: 0;
    z-index: 10;
  }

  .bottom-nav button {
    background: none;
    border: none;
    color: var(--text-main);
    font-weight: 600;
    cursor: pointer;
  }

  .bottom-nav button.active {
    background-color: var(--point-blue);
    color: var(--bg-main);
    font-weight: 800;
  }

  .modal-backdrop {
    position: absolute;
    inset: 0;
    background: rgba(0, 0, 0, 0.82);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    z-index: 100;
  }

  .modal-card {
    width: 100%;
    max-width: 340px;
    background: var(--bg-card);
    border: 1px solid var(--point-blue);
    padding: 20px;
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .toy-code {
    font-size: 0.72rem;
    font-weight: 800;
    color: var(--point-blue);
    letter-spacing: 0.08em;
  }

  .modal-header h3 {
    margin: 4px 0 0;
    color: var(--text-main);
  }

  .modal-desc {
    margin: 0;
    font-size: 0.85rem;
    line-height: 1.5;
    opacity: 0.85;
  }

  .modal-actions {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .outline-link {
    display: block;
    text-align: center;
    border: 1px solid var(--point-blue);
    color: var(--point-blue);
    text-decoration: none;
    padding: 9px 14px;
    font-size: 0.85rem;
    font-weight: 700;
  }

  .close-btn {
    background: var(--point-blue);
    color: var(--bg-main);
    border: none;
    padding: 9px 14px;
    font-weight: 800;
    cursor: pointer;
  }

  .simple-toast {
    position: absolute;
    bottom: 136px;
    left: 50%;
    transform: translateX(-50%);
    background: var(--point-blue);
    color: var(--bg-main);
    padding: 10px 18px;
    font-size: 0.85rem;
    font-weight: 800;
    white-space: nowrap;
    z-index: 999;
    pointer-events: none;
  }
</style>