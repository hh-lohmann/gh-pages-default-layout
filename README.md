# Minimal layout for GitHub Pages 

This is a fork of [Primer](https://github.com/pages-themes/primer), GitHub's default layout for GitHub Pages.

Primer itself is already rather minimal, but inherits from the history of [Jekyll](https://jekyllrb.com/) (its underlying machinery) some assumptions about specific structures for connecting single pages to something like a blog.

While real blogs would presumably use other, more elaborated layout *themes* or define own layouts by Jekyll's rich possibilites for this, Primer de facto is the design you get for Pages that are connected to software repos that are often single page instances (just a README.md) where Primer, without further ado, would connect the only page with itself.

The only goal here is to give "flat" / "README only" repos a Primer layout that does not assume a complex site structure. Of course, as with most "single page" paradigms, that does not mean that could not have more than one page, as always "single entry point" would be more accurate. 

See https://pages-themes.github.io/primer for the original Primer in action and compare it with https://hh-lohmann.github.io/gh-pages-minimal-layout for the version here.


## Installation

Add the following line to the [_config.yml file](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll#configuring-jekyll-in-your-github-pages-site) in the root of your repo or overwrite an existing `remote_theme` line:

```
  remote_theme: hh-lohmann/gh-pages-minimal-layout
```

If you do not have _config.yml yet, just create one with the line above.
 