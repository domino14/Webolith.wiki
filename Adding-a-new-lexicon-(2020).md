- `kubectl cp` the dawg and .db files into the word_db_server pod, under the `/lexica` dir (this will copy it to the shared volume)
- `kubectl cp` the letterdistribution into the word_db_server pod, under `/lexica/letterdistributions`, if this lexicon does not have a letter distribution already there
- ~~restart `word_db_server` deployment with kubectl~~
- see recent PR for adding OSPS41 to see what else to change (https://github.com/domino14/Webolith/pull/335/files)
- run `loaddata test/lexica.yaml`, `migrate_default_lexica` and `migrate_list_lexica` management scripts; run these, as well as the `genNamedLists` management script (not before rewriting it to be much less memory inefficient)

- NOTE: Polish lexicon seems to be Windows-1250 encoded. Can convert within VSCode.