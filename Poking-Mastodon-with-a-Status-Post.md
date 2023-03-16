I wanted to learn more about the technologies used to build Mastodon.  After all, I've vaguely heard of Ruby, Rails, webapps.  How hard can it be?  I like learning all sorts of different things. 

I decided to start by answering the question:
 _______
 
**What happens in the code when I send a REST Status POST command** (I'm talking about this API in the [Mastodon doc](https://docs.joinmastodon.org/methods/statuses/#create))?
________________
By following the flow of the code as it processes a status post request, I gain a better understanding of the overall architecture of the Mastodon codebase, and how different parts of the application interact with each other. This approach gives me a mental model of the application and its structure.

In addition to this code flow, there are other learning opportunities within the Mastodon project that might be of interest for future code follows. For example, 
- Customizing the user interface.  By doing so, I can gain an understanding of how the user interface is built and how I can customize it to my needs.
- How to extend functionality with plugins and bots.
- How Mastodon interacts with other decentralized social networks by learning about the Fediverse and ActivityPub.
- How Sidekiq is used for background job processing and how it processes tasks asynchronously. 

Rails was introduced 20 years ago.  Ruby is older than that.  So where have I been? I know very little about Ruby and Rails and all the over 100 gems that make up Mastodon.  So there is a lot to learn! 

The tools that I will be using include:
- VS Code Dev Containers
- AppMap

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
![Mastodon Status](https://github.com/solarslurpi/mastoplaytime/blob/a7d703461c76bd918bf0ffd855ecd4e4912ccb0d/myStuff/Mastodon_UI_Status_Post.png)

## Into ActionPack
When a REST request is received by the web server, it is passed on to Rails's `ActionPack` middleware layer communicating with the `ActionPack` APIs by using `RACK` middleware. 
![AppMap from webserver to actionpack](https://github.com/solarslurpi/mastoplaytime/blob/27b331b6898f8074994818f0496afac1758f2eec/myStuff/Mastodon_AppMapp_POST_WebServer_actionpack.png)

`RACK` provides a common API for different web servers to communicate with Rails. I am using the Puma web server. But there are several others.  `ActionPack` is a module in Rails that provides a set of tools for handling HTTP requests and responses, including routing requests to the appropriate controller, parsing request parameters, and rendering views.  The routes for a Rails app are stored in `config/routes.rb`.  The [Mastodon documentation shows how the URI to controller mapping](https://docs.joinmastodon.org/dev/routes/#router) is constructed.  The most important part in the file for a `POST /api/v1/statuses` call is:
```
namespace :v1 do 
	resources :statuses, only: [:create, :show, :update, :destroy]
```
this tells me the controller file is `statuses_controller.rb`.  This file includes a `create` action....and indeed it does:

Create Method
```
def create
    @status = PostStatusService.new.call(
      current_user.account,
      text: status_params[:status],
      thread: @thread,
      media_ids: status_params[:media_ids],
      sensitive: status_params[:sensitive],
      spoiler_text: status_params[:spoiler_text],
      visibility: status_params[:visibility],
      language: status_params[:language],
      scheduled_at: status_params[:scheduled_at],
      application: doorkeeper_token.application,
      poll: status_params[:poll],
      allowed_mentions: status_params[:allowed_mentions],
      idempotency: request.headers['Idempotency-Key'],
      with_rate_limit: true
    )

    render json: @status, serializer: @status.is_a?(ScheduledStatus) ? 
       REST::ScheduledStatusSerializer : REST::StatusSerializer

    rescue PostStatusService::UnexpectedMentionsError => e

    unexpected_accounts = ActiveModel::Serializer::CollectionSerializer.new(
      e.accounts,
      serializer: REST::AccountSerializer
    )
    render json: { error: e.message, unexpected_accounts: unexpected_accounts }, 
       status: 422
  end
```

But...I don't see this code getting executed any time soon.  I need a closer look at the Controllers code.

## Over To The Mastodon Controllers