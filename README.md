# Data Dunkers Website

[datadunkers.ca](https://datadunkers.ca)

The website source lives in [`docs/`](docs/). GitHub Pages builds that folder
through the workflow in [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

## Render locally

### macOS

The site is a Jekyll site whose source directory is `docs/`. On macOS, use a
user-managed Ruby instead of the protected system Ruby:

```sh
brew install ruby
export PATH="$(brew --prefix ruby)/bin:$PATH"
export PATH="$(ruby -e 'print Gem.bindir'):$PATH"
gem install jekyll jekyll-remote-theme jekyll-seo-tag
rehash
```

Verify that the Homebrew Ruby is active before continuing:

```sh
ruby --version
which ruby
```

`which ruby` should point to Homebrew, commonly under `/opt/homebrew/` on
Apple Silicon Macs. If you see an `iStats` extension warning or a permission
error for `/Library/Ruby/Gems/2.6.0`, the system Ruby is still active; repeat
the `PATH` exports above. If `gem install` succeeds but `jekyll` is not found,
the second `PATH` export is required because RubyGems may place executables in
a separate directory. To make both paths persistent in new terminal windows,
add them to `~/.zshrc` and reload the shell:

```sh
echo 'export PATH="$(brew --prefix ruby)/bin:$PATH"' >> ~/.zshrc
echo 'export PATH="$(ruby -e '\''print Gem.bindir'\''):$PATH"' >> ~/.zshrc
source ~/.zshrc
rehash
```

Do not use `sudo` to install these gems.

From the repository root, start the local server:

```sh
jekyll serve --source docs --destination /tmp/data-dunkers-site --livereload
```

Open [http://localhost:4000](http://localhost:4000) in a browser. Jekyll will
rebuild the site when files in `docs/` change. To build without starting a
server, run:

```sh
jekyll build --source docs --destination /tmp/data-dunkers-site
```

### Windows

Install [Ruby+Devkit from RubyInstaller](https://rubyinstaller.org/downloads/).
Choose the recommended installer for your PC, and allow the installer to run
the MSYS2/DevKit setup. Then open PowerShell from the repository root and run:

```powershell
ruby --version
gem install jekyll jekyll-remote-theme jekyll-seo-tag
jekyll serve `
  --source docs `
  --destination "${env:TEMP}\data-dunkers-site" `
  --livereload
```

Open [http://localhost:4000](http://localhost:4000). For a one-time Windows
build, use:

```powershell
jekyll build --source docs --destination "${env:TEMP}\data-dunkers-site"
```

## Website contents

The folders below are all located in [`docs/`](docs/). Their purposes are based
on the pages and assets currently stored in each folder; some sections contain
older or event-specific material.

| Folder | Purpose |
| --- | --- |
| `_layouts` | Jekyll page layouts used when rendering Markdown content. |
| `assets` | Source stylesheets and other build-time web assets. |
| `SD43` | Student links, demos, and activities for School District 43. |
| `celebration` | Data Dunkers celebration leaderboard and standings. |
| `coach17` | Buffalo Public Schools student technology leader resources. |
| `coding` | Interactive basketball data analysis pages for shots and player traits. |
| `css` | Site stylesheets, Foundation styles, and theme styles. |
| `demo` | Data visualization demonstrations and student activity prototypes. |
| `dfp` | DFP program data collection, analysis, Data Labyrinth, and AI resources. |
| `eips` | EIPS program data collection, analysis, Data Labyrinth, and AI resources. |
| `events` | Event-specific interactive pages, session tools, and program guides. |
| `fonts` | Webfont files used by the site styles. |
| `fr` | French-language Data Dunkers activities and resources. |
| `images` | Site logos, banners, photographs, and other image assets. |
| `ips` | IPS program student links and Data Dunkers resources. |
| `js` | Shared JavaScript libraries and site interaction scripts. |
| `mfnss` | Magic School and classroom learning resources for educators and students. |
| `nb` | New Brunswick program activities, forms, and analysis notebooks. |
| `nctca` | North Central Teachers Convention Association activities and resources. |
| `shad` | Shad program data, Data Labyrinth, and Data and AI resources. |
| `socialicons` | Social-media and profile icon image assets. |
| `spring25` | Spring 2025 student links and Callysto Hub resources. |
| `students` | Student-facing shot data, AI projects, and career exploration activities. |
| `toktwd` | Data Dunkers dashboard and basketball data visualizations. |
| `wagner` | W. P. Wagner program activities and basketball data resources. |
