# UNICORN Racing

The official site of UNICORN Racing, the autonomous racing team at UNIST’s High-assurance Mobility Control Lab. We publish race results, team news, and engineering notes from our 1/10-scale RoboRacer program.

- [Team website](https://unicorn-racing.github.io/)
- [Competition results](https://unicorn-racing.github.io/results/)
- [Technical documentation](https://unicorn-racing.github.io/wiki/)
- [Team LinkedIn](https://www.linkedin.com/company/unicorn-racing/)

## Updating the site

News posts live in `_posts/` and use the `news` category. Give Korean and English versions the same `lang_ref` and set `lang` to `ko` or `en`. Keep post images under `assets/img/posts/`. Competition cards are maintained in `_data/competition_history.yml`.

Run `bundle install` and `bundle exec jekyll serve` from the repository root to preview locally. GitHub Actions builds and deploys the site to Pages.

Built with [Jekyll](https://jekyllrb.com/) and the [Chirpy theme](https://github.com/cotes2020/jekyll-theme-chirpy).
