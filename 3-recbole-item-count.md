Title: FIX: leave the padding item out of the item count for ItemCoverage and GiniIndex
Repository: RUCAIBox/RecBole, into master
Branch: fix/item-count-padding

---

`ItemCoverage` and `GiniIndex` divide by the number of items, which `Collector.data_collect` takes from `dataset.num(item_id)`. That number includes the `[PAD]` item with id 0. The padding item is never recommended, so:

- `ItemCoverage` cannot reach 1. With 3 items that are all recommended it gives 0.75.
- `GiniIndex` counts one more item that nobody gets, so it is too high. If all items are recommended equally often, it is above 0.

The effect is largest for small catalogs and small for large ones: ml-100k has 1682 items, and the collector counts 1683.

The collector now leaves the padding item out. Reported values of both metrics change slightly: `ItemCoverage` goes up and `GiniIndex` goes down.

`test_collected_data_based_metrics` has 4 item ids including the padding and expected the values for 4 items. I changed it to the values for 3 items, worked out by hand from the formulas in the docstrings. It fails without the fix. I ran `tests/metrics`.

Assisted by Claude Code
