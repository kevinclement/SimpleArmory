<script>
  import Item from "./Item.svelte";
  import Tooltip from "../Tooltip.svelte";
  import { getHideTooltipSetting, getShowSubCountersSetting } from '$util/utils'

  export let category;
  export let getItemPath = undefined;
  export let superCat = "";
  export let subCategoriesKey = "subCategories"
  export let itemsKey = "items"

  let totalItems = 0;
  let totalItemsCompleted = 0;
  let subCategoryCounts = {};

  let tooltipsHidden = getHideTooltipSetting();
  let showSubCounters = getShowSubCountersSetting();

  $: {
    totalItems = 0;
    totalItemsCompleted = 0;
    subCategoryCounts = {};

    category[subCategoriesKey].forEach((subCategory) => {
      let subItemsTotal = 0;
      let subItemsCompleted = 0;
      subCategory[itemsKey].forEach((item) => {
        totalItems += 1;
        subItemsTotal += 1;
        if (item.completed || item.collected) {
          totalItemsCompleted += 1;
          subItemsCompleted += 1;
        }
      });

      subCategoryCounts[subCategory.name] = {
        completed :subItemsCompleted,
        total: subItemsTotal
      }
    });
  }
</script>

<div class="categoryHeader">
  {#if totalItems > 0}
    <h3>
      {category.name !== superCat ? category.name : "General"}
      <small class="pbSmall">
        ({`${totalItemsCompleted}/${totalItems}`})
      </small>
    </h3>
  {/if}
</div>

{#each category[subCategoriesKey] as subCategory}
  <div class="sect">
    <div class="subCatHeader">
      {#if subCategory.info && tooltipsHidden != "true"}
        <Tooltip text={subCategory.info}><span class="info-underline">{subCategory.name}</span></Tooltip>
      {:else}
        {subCategory.name}
      {/if}
      {#if showSubCounters != "false"}
        <small class="pbSmall grey">({`${subCategoryCounts[subCategory.name].completed}/${subCategoryCounts[subCategory.name].total}`})</small>
      {/if}
    </div>
    {#each subCategory[itemsKey] as item}
      {#if $$slots.item}
        <slot name="item" {item} />
      {:else}
        <Item {item} {getItemPath}></Item>
      {/if}
    {/each}
  </div>
{/each}

<div class="clear" />
