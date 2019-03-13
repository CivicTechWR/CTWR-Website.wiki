## GitHub

1. Sign up, etc: [GitHub Help](https://help.github.com/)
2. Fork a repository: [https://github.com/CivicTechWR/WRvotes/fork](https://github.com/CivicTechWR/WRvotes/fork)

## Git

[Pro Git](https://git-scm.com/book) is the official guide to Git. To get started:

1. [Install Git](https://git-scm.com/downloads)
2. [Set your user name and email address](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup#_your_identity)

### Resources

- [Using Git Cheat Sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet/)

### Working locally

```
# clone the forked repository
git clone https://github.com/<your-username>/WRvotes.git

# set up remotes
git remote rename origin todd
git remote add origin https://github.com/CivicTechWR/WRvotes.git

# update your local repository
git pull origin master

# update your GitHub repository
git push todd master
```

### References

* https://philna.sh/blog/2018/08/21/git-commands-to-keep-a-fork-up-to-date/

## Jekyll and Github Pages

* https://blog.github.com/2016-12-09-publishing-with-github-pages-now-as-easy-as-1-2-3/
* https://jekyllrb.com/docs/github-pages/
* https://help.github.com/categories/customizing-github-pages/

### Plugins

* https://help.github.com/articles/adding-jekyll-plugins-to-a-github-pages-site/
* https://help.github.com/articles/configuring-jekyll-plugins/
* https://help.github.com/articles/configuring-jekyll-plugins/#default-plugins

## Install Github Pages

```
gem install bundle github-pages
```

## Cloud 9

https://community.c9.io/t/setting-up-jekyll/1707

```
jekyll serve --host $IP --port $PORT --baseurl ''
```
## Issues

* Gemfile entries/Travis
* style overrides
* YAML front matter
* add CNAME to .gitignore
* https://github.com/pages-themes/slate
