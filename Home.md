# Installation & setting up

```bash
$ cd slate

# either run this to run locally
# NOTE(luka): executing middleman server doesn't work for me locally.
$ bundle install --path vendor/bundle
$ bundle exec middleman server

# OR run this to run with Vagrant
vagrant up
```
You can now see the docs at http://localhost:4567. Refer to https://github.com/lord/slate/wiki/Installing-Slate for additional information.

# Structure

Main file is `source/index.html.md`. Each section belongs to a separate file living in `source/includes/`. Simply edit the files and check the results in real-time. When ready, then commit and build static files by running:
```bash
$ bundle exec middleman build --clean
```
Slate spits out a bunch of static HTML, Javascript, and CSS in `build/` directory and you can copy those static HTML files to the main repo and replace them with existing API templates (you still need to manually edit the HTML file to properly reference other static assets through templating engine).



