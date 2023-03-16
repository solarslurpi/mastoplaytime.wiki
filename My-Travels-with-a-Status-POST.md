I wanted to learn more about the technologies used to build Mastodon.  After all, I've vaguely heard of Ruby, Rails, webapps.  How hard can it be?  I like learning all sorts of different things. 

I decided to start by answering the question:
 _______
 
**What happens in the code when I send a REST Status POST command** (I'm talking about this API in the [Mastodon doc](https://docs.joinmastodon.org/methods/statuses/#create))?
________________

To answer this question, I'll  explore the flow of code in the Mastodon project for creating a new status.  I'll walk through the Status create as the bytes flow through the controllers and models, eventually making their way to the database.

My strategy is to follow bytes as they enter Mastodon and travel through.  I'll start with the bytes entering the web server.  Then I'll switch to looking at the database end.  After all, Mastodon is a microblogging web service, thus a database is at it's core.

I know very little about Ruby and Rails and all the over 100 gems that make up Mastodon.  So there is a lot to learn! I am familiar with the MVC coding pattern which is an important concept to know with Rails.
# Getting Started
The [main branch of mastoplaytime](https://github.com/solarslurpi/mastoplaytime) is set up for cloning into a Dev Container. This [YouTube video](https://www.youtube.com/watch?v=IWkNnPyQXZg) explains what I mean by cloning into a dev container.  Microsoft has provided content that makes it fairly simple to set up a Dev Container in VS Code.  

# Logging in
With the dev container started, I need to log in to send a Status (I'll use the term Status for Tweet/Toot/Post since this is the term used in the Mastodon code).  But with what account?  Bumbling about, I found `db/seeds/04_admin.rb`.  The contents provides an admin account that is created when the development envioronment is seeded.
```
if Rails.env.development?  
  domain = ENV['LOCAL_DOMAIN'] || Rails.configuration.x.local_domain  
  
  admin = Account.where(username: 'admin').first_or_initialize(username: 'admin')  
  admin.save(validate: false)  
  
  User.where(email: "admin@#{domain}").first_or_initialize(email: "admin@#{domain}", password: 'mastodonadmin', password_confirmation: 'mastodonadmin', confirmed_at: Time.now.utc, role: UserRole.find_by(name: 'Owner'), account: admin, agreement: true, approved: true).save!  
end
```
This account is also noted within the [Mastodon documentation](https://docs.joinmastodon.org/dev/overview/#environments).  I can log in with username `admin@localhost:3000` and password `mastodonadmin`.
## Status Update
After logging in, I send the following Status update:
![[Pasted image 20230314101137.png]]

## Into ActionPack
When a REST request is received by the web server, it is passed on to Rails's `ActionPack` middleware layer communicating with the `ActionPack` APIs by using `RACK` middleware. 