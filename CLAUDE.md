# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack

Rails 6.1 app on Ruby 3.0.1 (`.ruby-version`), with Webpacker 5 for JS, Sprockets/Sass for CSS, Turbolinks and rails-ujs. SQLite in development and test.

## Commands

```sh
bundle install && yarn install     # dependencies
bin/setup                          # install deps, prepare DB, clear logs/tmp
bin/rails db:prepare               # create DB and load db/schema.rb
bin/rails server                   # http://localhost:3000
bin/webpack-dev-server             # optional live JS recompiling

bin/rails test                                       # unit + integration tests
bin/rails test test/controllers/pages_controller_test.rb      # one file
bin/rails test path/to/some_test.rb:LINE                      # one test by line
bin/rails test:system                                # Capybara + Selenium (needs Chrome)
```

There is no linter configured, and the test suite is effectively empty (only a placeholder `PagesControllerTest`).

## Architecture

A single-resource CRUD app.

- `config/routes.rb`: `root 'pages#home'` plus `resources :students`.
- `PagesController#home` is a static landing page with links to the students listing and the new-student form.
- `StudentsController` is standard REST. `set_student` loads the record for show/edit/update/destroy, and `student_params` permits only `:name` and `:email`. Create and update set `flash[:notice]` and redirect to the student; on validation failure they re-render `new`/`edit`.
- `Student` (`app/models/student.rb`) validates presence and a 50-character max on `name` and `email`. There is no email format check and no uniqueness constraint in the model or the DB.
- Views: `new` and `edit` share `app/views/students/_form.html.erb`, which renders the validation errors. Delete in `index` uses rails-ujs (`method: :delete`, `data: { confirm: ... }`), so it depends on `@rails/ujs` being started in `app/javascript/packs/application.js`.
- Schema: one `students` table (`name`, `email`, timestamps). Change it with a migration; `db/schema.rb` is generated.

## Gotchas

- Production config is inconsistent: the Gemfile puts `pg` in the `:production` group and `sqlite3` only in `:development, :test`, but `config/database.yml` sets production to the sqlite3 adapter. Production needs a Postgres `database.yml` entry (for example from `DATABASE_URL`) before it will boot.
- `jruby-getting-started` is a gitlink (submodule pointer) with no `.gitmodules` entry. It is unrelated to the app and its directory is empty.
- The README says students can be added and listed on the home page. In the code, the home page only links to `/students` and `/students/new`.
