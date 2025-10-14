<script lang="ts">
  import type { GameStats } from "../../types.ts";
  import GameCardS from "../components/GameCardS.svelte";

  interface GameListProps {
    gameStats: GameStats[];
  }

  let sortOrder = $state("offensive");
  let year = $state(2025);
  const { gameStats } = $props() as GameListProps;

  let gameStatsSorted = $derived(() =>
    [...gameStats].sort((a, b) =>
      sortOrder === "offensive"
        ? b.offensiveRating - a.offensiveRating
        : sortOrder === "defensive"
          ? b.defensiveBigPlays - a.defensiveBigPlays
          : sortOrder === "scenario"
            ? b.scenarioRating - a.scenarioRating
            : b.totalRating - a.totalRating,
    ),
  );
</script>

<div>
  <!-- <div class="flex gap-2 w-full">
    <p class="flex-grow-1 font-bold text-xl">
      Year {year}
    </p>
    <button
      class="px-2 py-1 border(gray-100 2) hover:bg-gray-200"
      onClick={() => setYear(2021)}
    >
      2021
    </button>
    <button
      class="px-2 py-1 border(gray-100 2) hover:bg-gray-200"
      onClick={() => setYear(2022)}
    >
      2022
    </button>
    <button
      class="px-2 py-1 border(gray-100 2) hover:bg-gray-200"
      onClick={() => setYear(2023)}
    >
      2023
    </button>
    <button
      class="px-2 py-1 border(gray-100 2) hover:bg-gray-200"
      onClick={() => setYear(2024)}
    >
      2024
    </button>
    <button
      class="px-2 py-1 border(gray-100 2) hover:bg-gray-200"
      onClick={() => setYear(2025)}
    >
      2025
    </button>
  </div> -->
  <br />
  <div class="flex gap-2 w-full">
    <p class="flex-grow-1 font-bold text-xl">
      Sorted by {sortOrder} rating ⬇
    </p>
    <button
      class="px-2 py-1 border(gray-100 2) hover:bg-gray-200"
      onclick={() => (sortOrder = "total")}
    >
      Total rating ⬇
    </button>
    <button
      class="px-2 py-1 border(gray-100 2) hover:bg-gray-200"
      onclick={() => (sortOrder = "offensive")}
    >
      Offensive rating ⬇
    </button>
    <button
      class="px-2 py-1 border(gray-100 2) hover:bg-gray-200"
      onclick={() => (sortOrder = "scenario")}
    >
      Scenario rating ⬇
    </button>
    <button
      class="px-2 py-1 border(gray-100 2) hover:bg-gray-200"
      onclick={() => (sortOrder = "defensive")}
    >
      Defensive rating ⬇
    </button>
  </div>
  <br />

  <div
    class="grid grid-cols-1 gap-8 sm:!gap-x-10 sm:!grid-cols-2 lg:!grid-cols-3 lg:!gap-x-12 lg:!gap-y-10"
  >
    {#each gameStatsSorted() as item}
      <GameCardS gameStats={item} />
    {/each}
  </div>
</div>
