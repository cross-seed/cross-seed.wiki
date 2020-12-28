# How do I clear the cache?
`cross-seed clear-cache`

# How do I find a tracker id?
If you go into the Jackett UI, and click the `Copy Torznab Feed` button on a tracker, your clipboard will look something like this: 
```
http://localhost:9117/api/v2.0/indexers/<tracker id>/results/torznab/
```
The tracker id is the part in between `indexers/` and `/results`.

# What can I do about `error parsing torrent at http://…`?
This means that the jacket download link didn't resolve to a torrent file. It's possible you got rate-limited so you might want to try again in a day or more. Otherwise, just ignore it. There's nothing cross-seed will be able to do to fix it.