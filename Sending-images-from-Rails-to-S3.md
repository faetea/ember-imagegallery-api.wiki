I am using the Paperclip Gem to manage User image uploads from Rails to S3.  The steps for how I set up my Ember client are [here](https://github.com/faetea/ember-imagegallery/wiki/Set-up-image-upload-in-Ember).

```
Paperclip is now compatible with aws-sdk >= 2.0.0.
If you are using S3 storage, aws-sdk >= 2.0.0 requires you to make a few small changes:
- You must set the `s3_region`
- If setting permissions anywhere, such as in an initializer, the format for permissions changed from underscore to hyphen.  For example, `:public_read` needs to be changed to `public-read`.
```

Include the paperclip gem in your Gemfile.  I did it like this:
```
gem "paperclip", :git => "git://github.com/thoughtbot/paperclip.git"
gem 'aws-sdk', '>= 2.0.34'
```

Update App and install the gem using `bundle install`.

Create a new migration to add the cover(attachment) columns to the collection(model) table.  The Paperclip gem includes a handy migration helper to do just this, but you can do it manually if you want.  
Run:

`rails generate paperclip collection cover`

The migration will look something like:
db/migrate/20160415203327_add_attachment_cover_to_collections.rb

```
class AddAttachmentCoverToCollections < ActiveRecord::Migration
  def self.up
    change_table :collections do |t|
      t.attachment :cover
    end
  end

  def self.down
    remove_attachment :collections, :cover
  end
end
```

This migration will add four columns to the model table for each attachment, like this:

```
db/schema.rb

create_table "collections", force: :cascade do |t|
  t.string   "cover_file_name"
  t.string   "cover_content_type"
  t.integer  "cover_file_size"
  t.datetime "cover_updated_at"
end
```

Migrate the database by running:

`rake db:migrate`

## Model Attachment

After the database is setup, we need to tell Rails how to use Paperclip.  Rails can be told that the model has a Paperclip attachment by using Paperclip's built-in has_attached_file method.  Paperclip also includes some useful validation methods for handling these file attachments in your model.  There are individual methods for 'presence', 'filesize', and 'content type' as well as an all-in-one option. 
My model is using the following settings:

```
class Collection < ActiveRecord::Base
  has_attached_file :cover,
                    :styles => { :thumb => "100x100>", :small => "300x300>", :medium => "600x600>" },
                    :default_url => "/images/:style/missing.png"
  validates_attachment :cover, :presence => true, :size => { :in => 0..10.megabytes }, :content_type => { :content_type => /\Aimage\/.*\Z/ }

  # By default, every file uploaded will be named 'data'. 
  # This renames the file to a timestamp, preventing name collisions. 
  # This will also fix browser caching issues for updates.
  def rename_cover
    self.cover.instance_write :file_name, "#{Time.now.to_i.to_s}.png"
  end

  before_post_process :rename_cover
end
```



Referenced:
- [ga-wdi-boston rails-paperclip](https://github.com/ga-wdi-boston/rails-paperclip)
- [thoughtbot/paperclip](https://github.com/thoughtbot/paperclip)
- [imagemagick resize/fill](http://www.imagemagick.org/Usage/resize/#fill)
- [imagemagick crop/trim](http://www.imagemagick.org/Usage/crop/#trim)
- [Heroku paperclip-s3](https://devcenter.heroku.com/articles/paperclip-s3)
- [Rubydoc Paperclip S3](http://www.rubydoc.info/gems/paperclip/Paperclip/Storage/S3)
- [Github AWS SDK Ruby](https://github.com/aws/aws-sdk-ruby)
- [how-to-install-image-magick-and-setup-paperclip](http://robmclarty.com/blog/how-to-install-image-magick-and-setup-paperclip)


https://blog.engineyard.com/2015/active-model-serializers
http://www.sitepoint.com/active-model-serializers-rails-and-json-oh-my/
rails g serializer user