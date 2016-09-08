<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Adding and editing wiki pages locally](#markdown-header-adding-and-editing-wiki-pages-locally)
        - [Cloning wikis locally to your computer](#markdown-header-cloning-wikis-locally-to-your-computer)
            - [Naming wiki files](#markdown-header-naming-wiki-files)
        - [Creating footers and sidebars locally](#markdown-header-creating-footers-and-sidebars-locally)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


[Source](https://help.github.com/articles/adding-and-editing-wiki-pages-locally/ "Permalink to Adding and editing wiki pages locally")

# Adding and editing wiki pages locally

Because wikis are just Git repositories, you can make changes locally and push them to your repository using a Git workflow.

###  Cloning wikis locally to your computer

Every wiki provides an easy way to clone its contents down to your computer:

![The wiki clone URL][1]

If you're using GitHub Desktop, click **Clone in Desktop** to copy the wiki to your computer.

Otherwise, you can use the following command with the provided URL to clone the wiki repository to your computer.

    git clone https://github.com/_YOUR_USERNAME_/_YOUR_REPOSITORY_.wiki.git
    # Clones the wiki locally

Once you have cloned the wiki, you can add new files, edit existing ones, and commit your changes. You and your collaborators can create branches when working on wikis, but only changes pushed to the `master` branch will be made live and available to your readers.

####  Naming wiki files

The filename determines the title of your wiki page, and the file extension determines how your wiki content is rendered.

Wikis use [our open-source Markup library][2] to convert the markup, and it determines which converter to use by a file's extension. For example, if you name a file _foo.md_ or _foo.markdown_, wiki will use the Markdown converter, while a file named _foo.textile_ will use the Textile converter.

**Warnings**:

* Don't use the following characters in your wiki page's titles: ` / : * ? " &lt; &gt; |`. Users on certain operating systems won't be able to work with filenames containing these characters.
* Be sure to write your content using a markup language that matches the extension, or your content won't render properly.

###  Creating footers and sidebars locally

You can add a custom [sidebar][3] or [footer][4] to your wiki to provide readers with more contextual information. This is easy to do online, but you can create and edit these elements locally, too.

If you create a file named __Footer._ or __Sidebar._, we'll use them to populate the footer and sidebar of your wiki, respectively. Note that the underscore and the capitalization in the filename is very important.

Like every other wiki page, the extension you choose for these files determines how we render them.

[1]: https://help.github.com/assets/images/help/wiki/wiki_clone_url.png
[2]: https://github.com/github/markup
[3]: /articles/creating-a-sidebar
[4]: /articles/creating-a-footer
  