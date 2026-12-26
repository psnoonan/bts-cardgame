<script>
  import { game } from '#lib/game.svelte.ts';
  import SetupForm from '#lib/components/SetupForm.svelte';
  import GameBoard from '#lib/components/GameBoard.svelte';
  import AutoPassDialog from '#lib/components/AutoPassDialog.svelte';
  import ResultDialog from '#lib/components/ResultDialog.svelte';
  import RebuyPrompt from '#lib/components/RebuyPrompt.svelte';
  import GameOver from '#lib/components/GameOver.svelte';
</script>

{#if game.phase === 'setup'}
  <SetupForm />
{:else if game.phase === 'gameover'}
  <GameOver />
{:else}
  <GameBoard />
  {#if game.phase === 'auto-pass'}
    <AutoPassDialog />
  {/if}
  {#if game.phase === 'result' && game.hand.length === 3}
    <ResultDialog />
  {/if}
  {#if game.phase === 'rebuy'}
    <RebuyPrompt />
  {/if}
{/if}
