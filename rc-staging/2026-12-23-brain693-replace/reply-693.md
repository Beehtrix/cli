Fixed in 76f90d54. The namespace listing now asks for the replace namespace in the same for-each-ref call (`GIT_REPLACE_REF_BASE` when it names one, else `refs/replace/`). If any replace ref exists, no checkpoint gets an object id for that load, so every ref takes main's live per-ref listing and nothing is served from or written to the listing cache. A repository without replacements keeps the cached path.

`TestReplaceRefBypassesTheCachedListing` caches the listings, replaces one checkpoint's commit with `git replace`, and checks that the next load lists all three refs live and reads the replacement's session. It fails without the bypass.

The blob cache already on main is keyed the same way: a replaced blob keeps its id in the tree, so the cached bytes are served instead of the replacement. That predates this PR, so I've left it alone here.
