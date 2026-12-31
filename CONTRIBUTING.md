# Contributing

Send one pull request per link. That keeps reviews short.

## What belongs here

An entry has to meet all three rules. They also apply to the entries that are already in the list. Only the community section is about Databricks in general.

1. **It is about Databricks Apps**: building, deploying or operating them. General pages on Unity Catalog, MLflow, Genie or model serving do not belong here.
2. **It can be used today.** The link works. A project has a README that says how to run it as a Databricks App, or how it helps to build one.
3. **Code has a clear license**, as a file or in the README.

Meeting the rules does not guarantee a place: the maintainer picks what is most useful. Projects without a change for two years may be removed. The list is reviewed about every three months.

If you add your own project, or your company's, say so in the pull request. Entries by the maintainer are marked as such and follow the same rules.

## Format

```md
- [Name](https://example.com) - One sentence that says what it is or does.
```

- The description starts with a capital letter and ends with a period. No advertising and no emojis.
- Link to the repository or the original page, without tracking parameters.
- Put the entry where a reader would look for it. The order within a section is up to the maintainer.
- Name what a reader should know first, such as "beta" or "not yet at version 1.0".

Check your change before you open the pull request:

```sh
npx awesome-lint
```

By contributing, you release your text under [CC0 1.0](LICENSE).
