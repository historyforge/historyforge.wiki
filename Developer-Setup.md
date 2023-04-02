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
cp config/database.example.yml config/database.yml
```

It will create two databases, a development database named "historyforge", and a test database named "historyforge_test". Let's go ahead and do that:
```
rails db:create
```

Now load the schema and seed data into the new database:
```
rails db:schema:load db:seed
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

## Import Census Data
Chances are you would rather start with some census data rather than inputting your own. There is a mechanism designed just for this purpose, and only this purpose.

### Export some data
First go to an existing HistoryForge installation, click on "Data" in the top bar, and choose a census year. Then click on "Fields", "Check All", and "Submit". Then click "CSV". 

### Load the data
You will now import the downloaded file. Make sure you've run the seed and init commands, otherwise it won't import any records because of failed validations. Fill in the following command with the correct year and file path:
```
rails import:census YEAR=1910 FILE=/path/to/Downloads/historyforge-census-records-1910.csv
```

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
If a bunch of tests fail for no apparent reason, it is likely that database migrations have caused the seed data to be expunged from the test database. Just run the db:seed command again.