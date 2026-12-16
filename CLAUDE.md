# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common Commands

```bash
rake dev           # Development server (Jekyll watcher + Sinatra on port 4567)
rake build         # Clean build to _site/
rake build_recipe_index  # Regenerate good-eats/recipes.md from ERB template
rake deploy        # Full deploy: build, archive, SCP to server, symlink release
```

The dev environment uses Foreman to run both Jekyll's `--watch` build and the Sinatra server (`server.rb`) simultaneously.

## Architecture

Personal portfolio/blog site built on Jekyll 3.8.1. Three main content areas:

**Blog** — Standard Jekyll `_posts/` collection, dating back to 2003.

**Good Eats** — The most actively developed section. Tracks progress cooking through all 16 seasons of Alton Brown's *Good Eats* TV show. Data lives in `_data/good_eats/season_XX.yml` files (one per season). Custom Jekyll plugins in `_plugins/good_eats.rb` and `_plugins/good_eats_index.rb` render Liquid tags like `{% good_eats_season_table %}` and `{% good_eats_progress %}` into the final HTML. The recipe index (`good-eats/recipes.md`) is auto-generated via `rake build_recipe_index` from an ERB template (`good-eats/_recipes.md.erb`) — edit the template, not the generated file.

**4000-Footers / Hiking** — Static pages tracking NH White Mountain summit completions.

**Resume** — Rendered dynamically by the Sinatra server (`server.rb`) from ERB templates; also exportable to PDF via headless Chrome.

## Good Eats YAML Format

Each season file entry looks like:
```yaml
- title: "Episode Title"
  season: 1
  number: 1
  recipes:
    - name: "Recipe Name"
      url: "https://www.foodnetwork.com/recipes/..."
      cooked_on: 2024-01-15   # null if not yet cooked
      crowd: 4                # 1–5 rating
      ease: 4                 # 1–5 rating
      is_bonus: false         # optional
      gluten_free: false      # optional
      notes:                  # optional
        - "Note text"
```

After editing season YAML files, run `rake build_recipe_index` to regenerate the recipe index.

## Custom Plugins

- `_plugins/good_eats.rb` — Liquid tags: `good_eats_season_table`, `good_eats_progress`, `good_eats_recipe_notes`, `good_eats_recipe_link`
- `_plugins/good_eats_index.rb` — Ruby module that loads and indexes all season YAML files
- `_plugins/progress_bar.rb`, `_plugins/stars.rb` — Rendering helpers
- `_plugins/summit_info.rb` — Hiking data processor

## Layout Conventions

Uses `jekyll-contentblocks` (a local gem by this author) for sidebar injection:
```liquid
{% contentfor sidebar %}
  ... sidebar content ...
{% endcontentfor %}
```
