# Public Documentation Deployment

This repository contains a GitHub Pages-compatible Jekyll site. Configure GitHub Pages to build from the repository root on the publishing branch. The public site base path is configured as `/helixa-docs` in `_config.yml`, matching the requested public URL. If publication instead uses `/helixa`, update `baseurl` and `links.documentation` together before publishing.

The Jekyll exclusion list prevents bot code, tests, local configuration, runtime artifacts, and internal development documentation from being published. Run `bundle exec jekyll build` locally after installing the Gemfile dependencies.
