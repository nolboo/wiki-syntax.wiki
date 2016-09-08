<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Adding links to wikis - User Documentation](#markdown-header-adding-links-to-wikis-user-documentation)
        - [Using regular markup syntax to make links](#markdown-header-using-regular-markup-syntax-to-make-links)
        - [Using a wiki markup syntax to make links](#markdown-header-using-a-wiki-markup-syntax-to-make-links)
        - [Further reading](#markdown-header-further-reading)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


[Source](https://help.github.com/articles/adding-links-to-wikis/ "Permalink to Adding links to wikis - User Documentation")

# Adding links to wikis - User Documentation

You can create links in wikis using the standard markup or MediaWiki syntax.

###  Using regular markup syntax to make links

You can use the normal markup syntax supported by your page to create links. For example:

* If your pages are rendered with Markdown, the link syntax is [`Link Text](URL_to_wiki)`.
* If your pages are rendered with AsciiDoc, the link syntax is `link:URL_to_wiki[Link Text]`.

Here, `URL_to_wiki` is the full URL to your wiki page. This creates a link to your wiki page, using the link text as the hyperlink.

###  Using a wiki markup syntax to make links

You can also create links with the wiki format of [`[Link Text|WikiLink]]`. In this case, `WikiLink` is the _name_ of your wiki page, not the full URL. Please note that support for WikiLinks in Asciidoc [has been removed][1].

This link style has the advantage of being colored red if the link is broken.

![Wiki link styles][2]

###  Further reading

[1]: https://github.com/gollum/gollum/commit/d1cf698b456cd6a35a54c6a8e7b41d3068acec3b
[2]: https://help.github.com/assets/images/help/wiki/wiki_link_styles.png
  