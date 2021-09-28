# Prerequisites
You will need Git, Ruby, Node.js, and Postgres installed. [RVM](https://rvm.io) is a good bet for Ruby installation, since Ruby versions update a few times per year. You would think that a geo application would use PostGIS but HF does not. The required Postgres extensions are fuzzystrmatch and pg_trgm.

## Clone the repo:
```
git clone git@github.com:historyforge/historyforge.git
```

## Install packages:
```
bundle install
yarn
```

Both of those may want you to install correct versions of Ruby and Node.js.

## Environment Variables
HistoryForge depends upon a handful of environment variables that are loaded via the `dotenv-rails` gem. Start with the sample configuration:
```
cp .exampleenv .env
```

You can quickly generate the secret keys by running `rake secret` and copying the output.

## Prepare the Database
First copy the database.yml file into place:
```
cp config/database.yml.example config/database.yml
```

It will create two databases, a development database named "historyforge", and a test database named "historyforge_test". Let's go ahead and do that:
```
rails db:create
```

Now load the schema and seed data into the new database:
```
rails schema:load db:seed
```

And run the script that creates your admin user:
```
rails init
```

## Run the Server
To run the Rails server, type:
```
rails server
```

When you go to `https://localhost:3000` in your browser, it will most likely look busted. Now it's time to compile the assets. In a new terminal tab, type:
```
bin/webpack-dev-server
```

When you refresh the page, it should look normal.



# Running the Test Suite
## Setup for testing
```
rails db:test:prepare
rails db:seed RAILS_ENV=test
```

## Run the tests
```
rspec
```
