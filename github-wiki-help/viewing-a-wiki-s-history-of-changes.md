<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Viewing a wiki's history of changes](#markdown-header-viewing-a-wikis-history-of-changes)
        - [Viewing previous content](#markdown-header-viewing-previous-content)
        - [Comparing two revisions](#markdown-header-comparing-two-revisions)
        - [Reverting previous changes](#markdown-header-reverting-previous-changes)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


[Source](https://help.github.com/articles/viewing-a-wiki-s-history-of-changes/ "Permalink to Viewing a wiki's history of changes")

# Viewing a wiki's history of changes

Because wikis are Git repositories, every change you make is a commit that you can view.

1. On GitHub, navigate to the main page of the repository.

2. Under your repository name, click  **Wiki**. ![Wiki menu link][1]

3. Using the wiki sidebar, navigate to the page whose history you want to view.

4. At the top of the wiki, click the revision link. ![Wiki revision link][2]

![Wiki history table][3]

The wiki history table provides some useful information about changes made to a particular page:

* The user who made the change
* The commit message they provided
* When the change was made

###  Viewing previous content

On the wiki history table, you can click a [SHA-1 hash][4] (the sequence of letters and numbers to the far right) to see a wiki page as it existed at a particular point in time.

![Wiki SHA number][5]

###  Comparing two revisions

1. Select two rows that you want to compare.
2. At the top of the history table, click **Compare Revisions**. ![Wiki compare revisions button][6]
3. You'll see a diff of the changes showing which lines were added, removed, and modified.

###  Reverting previous changes

1. Select a row that you want to revert.
2. At the top of the history table, click **Compare Revisions**. ![Wiki compare revisions button][6]
3. You'll see a diff of the changes showing which lines were added, removed, and modified. ![Wiki revision diff][7]
4. To revert the newer changes, click **Revert Changes**. ![Wiki revert changes button][8]

[1]: https://help.github.com/assets/images/help/wiki/wiki_menu_link.png
[2]: https://help.github.com/assets/images/help/wiki/wiki_revision_link.png
[3]: https://help.github.com/assets/images/help/wiki/wiki_history_table.png
[4]: http://en.wikipedia.org/wiki/SHA-1
[5]: https://help.github.com/assets/images/help/wiki/wiki_sha_number.png
[6]: https://help.github.com/assets/images/help/wiki/wiki_compare_revisions.png
[7]: https://help.github.com/assets/images/help/wiki/wiki_revision_diff.png
[8]: https://help.github.com/assets/images/help/wiki/wiki_revert_changes.png
  