## Login

```
$ heroku login
Updating Heroku v4 CLI to 4.99.0-e5f5ef4 (master)... done
heroku-cli: Updating to 5.1.7-0de2607... done
Enter your Heroku credentials.
Email: saphron.scul@gmail.com
Password (typing will be hidden): 
Logged in as saphron.scul@gmail.com
```

## Create New Heroku App

In the directory that contains your Rails app, create an app on Heroku:

```
$ heroku create
Creating app... done, ⬢ shielded-bayou-70737
https://shielded-bayou-70737.herokuapp.com/ | https://git.heroku.com/shielded-bayou-70737.git
```

You can verify that the remote was added to your project by running:

```
$ git config --list | grep heroku
remote.heroku.url=https://git.heroku.com/shielded-bayou-70737.git
remote.heroku.fetch=+refs/heads/*:refs/remotes/heroku/*
```

## Deploy code into Heroku App

`git push heroku master`

The output will look something like this:
```
Counting objects: 317, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (301/301), done.
Writing objects: 100% (317/317), 58.38 KiB | 0 bytes/s, done.
Total 317 (delta 163), reused 62 (delta 6)
remote: Compressing source files... done.
remote: Building source:
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rails
remote: -----> Using Ruby version: ruby-2.2.4
remote: -----> Installing dependencies using bundler 1.11.2
remote:        Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
remote:        Fetching ...etc
remote:        Installing ...etc
remote:        Bundle complete! 19 Gemfile dependencies, 53 gems now installed.
remote:        Gems in the groups development and test were not installed.
remote:        Bundled gems are installed into ./vendor/bundle.
remote:        Bundle completed (27.84s)
remote:        Cleaning up the bundler cache.
remote: -----> Discovering process types
remote:        Default types for buildpack -> console, rake, web, worker
remote: -----> Compressing...
remote:        Done: 26.8M
remote: -----> Launching...
remote:        Released v5
remote:        https://shielded-bayou-70737.herokuapp.com/ deployed to Heroku
remote: Verifying deploy.... done.
To https://git.heroku.com/shielded-bayou-70737.git
 * [new branch]      master -> master
```

If you are using the database in your application you need to manually migrate the database by running:

```
$ heroku run rake db:migrate
Running rake db:migrate on shielded-bayou-70737... up, run.1384
   (8.1ms)  CREATE TABLE "schema_migrations" ("version" character varying NOT NULL) 
   (3.5ms)  CREATE UNIQUE INDEX  "unique_schema_migrations" ON "schema_migrations"  ("version")
  ActiveRecord::SchemaMigration Load (0.8ms)  SELECT "schema_migrations".* FROM "schema_migrations"
Migrating to CreateUsers (20150724141255)
   (0.6ms)  BEGIN
== 20150724141255 CreateUsers: migrating ======================================
-- create_table(:users)
   (6.4ms)  CREATE TABLE "users" ("id" serial primary key, "email" character varying NOT NULL, "token" character varying NOT NULL, "password_digest" character varying NOT NULL, "username" character varying, "first_name" character varying, "last_name" character varying, "bio" text, "created_at" timestamp NOT NULL, "updated_at" timestamp NOT NULL) 
   (2.4ms)  CREATE UNIQUE INDEX  "index_users_on_email" ON "users"  ("email")
   (2.6ms)  CREATE UNIQUE INDEX  "index_users_on_token" ON "users"  ("token")
   (2.5ms)  CREATE UNIQUE INDEX  "index_users_on_username" ON "users"  ("username")
   -> 0.0228s
== 20150724141255 CreateUsers: migrated (0.0229s) =============================

  SQL (0.7ms)  INSERT INTO "schema_migrations" ("version") VALUES ($1)  [["version", "20150724141255"]]
   (2.5ms)  COMMIT
Migrating to CreateCollections (20160405021514)
   (0.6ms)  BEGIN
== 20160405021514 CreateCollections: migrating ================================
-- create_table(:collections)
   (6.4ms)  CREATE TABLE "collections" ("id" serial primary key, "name" character varying, "desc" text, "user_id" integer, "created_at" timestamp NOT NULL, "updated_at" timestamp NOT NULL) 
   (2.7ms)  CREATE  INDEX  "index_collections_on_user_id" ON "collections"  ("user_id")
   (2.4ms)  ALTER TABLE "collections" ADD CONSTRAINT "fk_rails_9b33697360"
FOREIGN KEY ("user_id")
  REFERENCES "users" ("id")

   -> 0.0170s
== 20160405021514 CreateCollections: migrated (0.0173s) =======================

  SQL (0.5ms)  INSERT INTO "schema_migrations" ("version") VALUES ($1)  [["version", "20160405021514"]]
   (2.2ms)  COMMIT
Migrating to CreateArts (20160405023658)
   (0.6ms)  BEGIN
== 20160405023658 CreateArts: migrating =======================================
-- create_table(:arts)
   (5.6ms)  CREATE TABLE "arts" ("id" serial primary key, "title" character varying, "caption" text, "collection_id" integer, "created_at" timestamp NOT NULL, "updated_at" timestamp NOT NULL) 
   (2.5ms)  CREATE  INDEX  "index_arts_on_collection_id" ON "arts"  ("collection_id")
   (1.4ms)  ALTER TABLE "arts" ADD CONSTRAINT "fk_rails_0a520092ab"
FOREIGN KEY ("collection_id")
  REFERENCES "collections" ("id")

   -> 0.0143s
== 20160405023658 CreateArts: migrated (0.0144s) ==============================

  SQL (0.5ms)  INSERT INTO "schema_migrations" ("version") VALUES ($1)  [["version", "20160405023658"]]
   (2.4ms)  COMMIT
Migrating to AddAttachmentCoverToCollections (20160415203327)
   (0.6ms)  BEGIN
== 20160415203327 AddAttachmentCoverToCollections: migrating ==================
-- change_table(:collections)
   (0.9ms)  ALTER TABLE "collections" ADD "cover_file_name" character varying
   (0.7ms)  ALTER TABLE "collections" ADD "cover_content_type" character varying
   (0.7ms)  ALTER TABLE "collections" ADD "cover_file_size" integer
   (1.1ms)  ALTER TABLE "collections" ADD "cover_updated_at" timestamp
   -> 0.0058s
== 20160415203327 AddAttachmentCoverToCollections: migrated (0.0064s) =========

  SQL (0.6ms)  INSERT INTO "schema_migrations" ("version") VALUES ($1)  [["version", "20160415203327"]]
   (1.7ms)  COMMIT
Migrating to AddAttachmentImageToArts (20160416213736)
   (0.5ms)  BEGIN
== 20160416213736 AddAttachmentImageToArts: migrating =========================
-- change_table(:arts)
   (0.8ms)  ALTER TABLE "arts" ADD "image_file_name" character varying
   (0.8ms)  ALTER TABLE "arts" ADD "image_content_type" character varying
   (0.9ms)  ALTER TABLE "arts" ADD "image_file_size" integer
   (0.7ms)  ALTER TABLE "arts" ADD "image_updated_at" timestamp
   -> 0.0061s
== 20160416213736 AddAttachmentImageToArts: migrated (0.0062s) ================

  SQL (0.5ms)  INSERT INTO "schema_migrations" ("version") VALUES ($1)  [["version", "20160416213736"]]
   (1.4ms)  COMMIT
```

## Add Config Vars

Setting up config vars for a deployed application

```
$ heroku config:set GITHUB_USERNAME=joesmith
Adding config vars and restarting myapp... done, v12
GITHUB_USERNAME: joesmith
```

```
$ heroku config
GITHUB_USERNAME: joesmith
OTHER_VAR:    production
```

```
$ heroku config:get GITHUB_USERNAME
joesmith
```

```
$ heroku config:unset GITHUB_USERNAME
Unsetting GITHUB_USERNAME and restarting myapp... done, v13
```

Can also login to Heroku website and edit config vars on your app’s settings tab on Dashboard.

Content Summarized from these References:
- [Heroku Rails4](https://devcenter.heroku.com/articles/getting-started-with-rails4)
- [Heroku config-vars](https://devcenter.heroku.com/articles/config-vars)
- [GA-WDI-Boston Rails-Heroku](https://github.com/ga-wdi-boston/rails-deployment-heroku-study)