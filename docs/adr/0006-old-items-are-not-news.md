# A new Item dated before the Seen items' horizon is recorded, not posted

A Seen item is forgotten 30 days after its source stops listing it, so that a Feed's records do not grow forever. Some sources rebuild their listing from scratch, and an Item they dropped can come back months later. One did: a scraped feed went from about 280 Items to 85, and three of the dropped Items, from 2023 and 2025, were forgotten and then listed again. The bot took them for new Items and posted them.

An Item can only have been forgotten if its source last listed it more than 30 days ago, so its date is older than that too. So a new Item dated more than 30 days before the Check is recorded as a Seen item and not posted. It is not a Skipped item: nothing went wrong with it.

## Consequences

An Item that really is new to its source but is dated more than 30 days back is never posted. A late post of month-old news is worth less than reposting old Items into a channel, so we accept that loss (as in docs/adr/0003). An Item with no date cannot be judged this way and is still posted when its source lists it again after it was forgotten.
