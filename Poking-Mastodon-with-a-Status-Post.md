I wanted to learn more about the technologies used to build Mastodon.  After all, I've vaguely heard of Ruby, Rails, webapps.  How hard can it be?  I like learning all sorts of different things. 

I decided to start by answering the question:
 _______
 
**What happens in the code when I send a REST Status POST command** (I'm talking about this API in the [Mastodon doc](https://docs.joinmastodon.org/methods/statuses/#create))?
________________
By following the flow of the code as it processes a status post request, I figure I'll get a mental model of the Mastodon code base and its structure.

Rails was introduced 20 years ago.  Ruby is older than that.  So where have I been? I know very little about Ruby and Rails and all the over 100 gems that make up Mastodon.  So there is a lot to learn! 
Here's what I think I know starting out...this may or may not be an accurate diagram 😺 :
```mermaid
%%{
  init: {
    'theme': 'neurtral',
  }
}%%
flowchart TD
    A(Client) -->|POST api/vi/statuses| B(Web Server) 
    B -.- C(Controllers)
    C -.- D(Views) 
    C -.-E(Models)
    E -.- F[(Database)]
```
It's my starting (and oh so lacking) mental model.
# Tools
The tools that I will be using include:
- VS Code Dev Containers
- [AppMap](https://appmap.io/docs/appmap-overview.html) billed by the company as the Google Maps of code.
- ChatGPT
- [Entity Relation Diagram](https://github.com/solarslurpi/mastoplaytime/blob/main/myStuff/erd.pdf) created with the `rails-erd` gem.

# Getting Started
The [main branch of mastoplaytime](https://github.com/solarslurpi/mastoplaytime) is set up for cloning into a Dev Container or running within a Codespace. 
1. `git clone https://github.com/solarslurpi/mastoplaytime`    

**Either**: run in codespace ?  
    a. Open an Edge or Chrome browser to the cloned github URL.  
    b. Type '.'  (just type the period key). i.e.: run VS Code in the browser.  
    c. Click on the green Code button and start one up.  

**OR**: run locally in dev container ?  
    - This [YouTube video](https://www.youtube.com/watch?v=IWkNnPyQXZg) explains what I mean by cloning into a dev container.  Microsoft has provided content that makes it fairly simple to set up a Dev Container in VS Code.  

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
## Follow Along with AppMap
I had a wonderful time exploring the code flow with AppMap.  To explore the `POST Statuses` flow, open up the `Mastodon_post_localhost_3000_api_v1_statuses.appmap.json` in the codespace or Dev Container.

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
**I am here** 😺 :
```mermaid
%%{
  init: {
    'theme': 'neurtral',
  }
}%%
flowchart TD
    A(Client) -->|POST api/vi/statuses| B(Web Server) 
    B --> |RACK API| C(actionpack)
    C -->  D("->Controllers<-"<br>Statuses) 
    D -.- E(Views)
    D -.-F(Models)
    F -.- G[(Database)]
```

## Over To The Mastodon Controllers
![actionpack to activesupport](https://github.com/solarslurpi/mastoplaytime/blob/66ab3f0500ec1681d7150e1ebfb37064a8781bb5/myStuff/Mastodon_actionpack_activesupport.png)

The code now flows to the Mastodon Controllers.  The Statuses API path is `/api/v1/statuses`.  This corresponds to `app/controllers/api/v1/statuses_controller.rb` which is a Russian doll filled with smaller controllers.  Gaining a solid grasp of the inheritance of these controllers is crucial in determining the sequence in which directives like `include`, `before_action`, or `skip_action` are executed.

### StatusesController

Here is the start of the `StatusesController` class from  `statuses_controller.rb`
```
class Api::V1::StatusesController < Api::BaseController
  include Authorization
  
  before_action -> { authorize_if_got_token! :read, :'read:statuses' }, except: [:create, :update, :destroy]
  before_action -> { doorkeeper_authorize! :write, :'write:statuses' }, only:   [:create, :update, :destroy]
  before_action :require_user!, except:  [:show, :context]
  before_action :set_status, only:       [:show, :context]
  before_action :set_thread, only:       [:create]
```
### BaseController
The `StatusesController` inherits from the `BaseController` class.  Here is the start of `app/controllers/api/base_controller.rb`:
```
class Api::BaseController < ApplicationController
  DEFAULT_STATUSES_LIMIT = 20
  DEFAULT_ACCOUNTS_LIMIT = 40
  include RateLimitHeaders
  include AccessTokenTrackingConcern

  skip_before_action :store_current_location
  skip_before_action :require_functional!, unless: :whitelist_mode?

  before_action :require_authenticated_user!, if: :disallow_unauthenticated_api_access?
  before_action :require_not_suspended!
  before_action :set_cache_headers

  protect_from_forgery with: :null_session
```
## ApplicationController
`BaseController` inherits from `ApplicationController`.  Here is the start of `app/controllers/application_controller.rb`:
```
class ApplicationController < ActionController::Base
  # Prevent CSRF attacks by raising an exception.
  # For APIs, you may want to use :null_session instead.
  protect_from_forgery with: :exception

  include Localized
  include UserTrackingConcern
  include SessionTrackingConcern
  include CacheConcern
  include DomainControlHelper
```

The code is going to be executed first at the `ApplicationController` and then work it's way up.  That means I need to unravel concerns and callbacks.

**I am here** 😺 

```mermaid
%%{
  init: {
    'theme': 'neurtral',
  }
}%%
flowchart TD
    A(Client) -->|POST api/vi/statuses| B(Web Server) 
    B --> |RACK API| C(actionpack)
    C -->  D("->Controllers<-"<br>Application<br>Base<br>Statuses) 
    D -.- E(Views)
    D -.-F(Models)
    F -.- G[(Database)]
```
### Concerns
What's with the files in `app/controllers/concerns`  and `app/models/concerns`? the `concerns/authorization.rb` code?

Rails has the concept of [concerns](https://signalvnoise.com/posts/3372-put-chubby-models-on-a-diet-with-concerns?ref=akshays-blog) As in, "*I'm the expert in Authorization, and here are my concerns coded up so you can use them within the modules that use Authorization*. " It is code refactoring/sharing design concept.  Interesting.

For example, `StatusesController` has the `include Authorize` concern.

`apps/controllers/concerns/Authorize.rb` includes:
```
module Authorization

  extend ActiveSupport::Concern
  include Pundit::Authorization
```

shows the `Pundit` gem handles authorization.  There seems to be a Gem for just about everything.  

### Callbacks
Rails implements what I think is an elegant way to handle callbacks.  T[he Rails documentation calls them Filters](https://guides.rubyonrails.org/action_controller_overview.html#filters).  
The `StatusesController` class shows five callbacks registered to run prior to executing `create`:
- `authorize_if_not_got_token!`
- `doorkeeper_authorize!`
- `require_user!`
- `set_status`
- `set_thread`

And YIPEE!! I've found another Gem, the `doorkeeper` gem.


## Code before the create Action
The code sequence then is:
1. concerns and callbacks executed from the `application_controller.rb` file.
2. concerns and callbacks executed from the `base_controller.rb` file.
3. concerns and callbacks executed from the `statuses_controller.rb` file.
4. The `create()` action/method code in the `statuses_controller.rb` file.

The challenge figuring this out is the execution will go from the basest class (`application_controller.rb`) up.  And within each, the callbacks within the includes (concern files) get executed first.  

Here's my take:

#1 Code Execution in `application_controller.rb`

1.  `set_locale` from the `Localized` concern will be executed as an around_action, meaning it will wrap the other callbacks and action.
    
2.  `update_user_sign_in` from the `UserTrackingConcern` will be executed as a before_action. If the conditions inside `user_needs_sign_in_update?` are met, it will call `current_user.update_sign_in!`.
    
3.  `set_session_activity` from the `SessionTrackingConcern` will be executed as a before_action. If the conditions inside `session_needs_update?` are met, it will call `current_session.touch`.

#2 Code Execution in `base_controller.rb`

1.  `set_rate_limit_headers` from the `RateLimitHeaders` concern will be executed as a before_action. It sets rate limit headers for the API response based on the rate limiter's settings for the current account.
    
2.  `update_access_token_last_used` from the `AccessTokenTrackingConcern` will be executed as a before_action. If the conditions inside `access_token_needs_update?` are met, it will call `doorkeeper_token.update_last_used(request)`.
    
3.  `require_authenticated_user!` from `Api::BaseController` will be executed as a before_action. It checks if the current user is authenticated and if the current user is required to be authenticated. If the user is not authenticated and is required, it renders a JSON error message with a 422 status.
    
4.  `require_not_suspended!` from `Api::BaseController` will be executed as a before_action. It checks if the current user's account is suspended. If the account is suspended, it renders a JSON error message with a 403 status.
    
5.  `set_cache_headers` from `Api::BaseController` will be executed as a before_action. However, it will be overwritten by the `set_cache_headers` from the `CacheConcern` in `ApplicationController`. The `CacheConcern`'s `set_cache_headers` sets appropriate cache-control headers for the response to prevent caching of sensitive information.

#3 Code Execution in `statuses_controller.rb`

1.  `authorize_if_got_token!` from the `Authorization` concern will be executed as a before_action for all actions except `:create`, `:update`, and `:destroy`. It checks if the current user has the required permissions (`:read` and `:'read:statuses'`) to perform the action.
    
2.  `doorkeeper_authorize!` will be executed as a before_action only for the `:create`, `:update`, and `:destroy` actions. It checks if the current user has the required OAuth2 scope permissions (`:write` and `:'write:statuses'`) to perform the action.
    
3.  `require_user!` from the `Api::BaseController` will be executed as a before_action for all actions except `:show` and `:context`. It checks if the current user is present, confirmed, approved, and functional. If any of these checks fail, it renders a JSON error message with an appropriate status code (422 or 403).
    
4.  `set_status` will be executed as a before_action only for the `:show` and `:context` actions. It sets the `@status` instance variable to the status specified by the `id` parameter in the request.
    
5.  `set_thread` will be executed as a before_action only for the `:create` action. It sets the `@thread` instance variable to the status specified by the `in_reply_to_id` parameter in the request.

### A Baker's Dozen of Callbacks

- That's 13 different callbacks to execute before the `create` action is executed. - The code primarily handles user authentication, access control, and session management. It sets the appropriate locale for the user, updates user sign-in, session activity, and access token timestamps when needed, and enforces authorization rules for different API endpoints. Additionally, it manages rate-limiting headers and ensures that proper cache headers are set for the responses.
- Two popular Gems are used for authorization (Pundit) and OAuth 2 support (Doorkeeper).
- Some of the before actions make queries to the database for account information.  

For example,

![Mastodon callbacks](https://github.com/solarslurpi/mastoplaytime/blob/00a24640caec001a290c34e2e2fc0703e7c813dc/myStuff/Mastodon_callbacks.png)
the code:
```
  def current_resource_owner  
    @current_user ||= User.find(doorkeeper_token.resource_owner_id) if doorkeeper_token  
  end
```
in `base_controller.rb` is executed when the `require_authenticated_user!` before action:
```
  def require_authenticated_user!
    render json: { error: 'This method requires an authenticated user' }, status: 401 unless current_user
  end
```
then executes:
```
  def current_user
    current_resource_owner || super
  rescue ActiveRecord::RecordNotFound
    nil
  end
```
which then calls the `current_resource_owner` method.

Looking closer at the `current_resource_owner` method: 

1.  Check if there is a `doorkeeper_token`. This is [a method of the doorkeeper gem](https://github.com/doorkeeper-gem/doorkeeper/blob/master/lib/doorkeeper/rails/helpers.rb).  It does a `SQL Select` (aka CRUD Read) on the `oauth_access_tokens` table. If there is no token, return `nil`. That’s the end of our travels.
2.  To retrieve user data based on the `resource_owner_id` attribute of the token, the method calls `User.find`, which does a SQL Select on the `users` table. The `User` class, located in `app/models/user.rb`, inherits from `ApplicationRecord`. The retrieved user data is cached in the `@current_user` instance variable. `ApplicationRecord` inherits from `ActiveRecord::Base`, which provides a set of core methods for interacting with the database, including the `find` method.
The `db/schema.rb` file holds the definition for all the tables used in the Mastodon Instance. I added the `rails-erd` gem and installed `Graphviz` to[ create an Entity-Relationship Diagram of the Mastodon database.](https://github.com/solarslurpi/mastoplaytime/blob/e993ad16d042bcf1d889b8a20f44cf85af8a3034/myStuff/erd.pdf)

### Between activesupport and the Controllers
The interactions with the callbacks happen between the activesupport module and the controllers.  The callbacks registered above are executed in a loop within the activesupport module.   Many of the callbacks have to do with user account and authorization (including OAuth2).
![mastodon_activesupport_controllers](https://github.com/solarslurpi/mastoplaytime/blob/bcafda912df36f9b10864cfdb409693071fd03bd/myStuff/Mastodon_activesupport_controllers.png)

## Between Controllers and Models
I finally feel the code is about to get to the core of the Statuses POST REST request....

### Post the Status
Yureeka! I've found the `create` method in the flow of code.
![Mastodon status post](https://github.com/solarslurpi/mastoplaytime/blob/f0cc3a293a3df47a0014e253d5d139afe55637ff/myStuff/Mastodon_post_status.png)
Now the conversation switches to be between the code in the `create` action within `statuses_controller.rb` and the model files that represent the tables in the Database.  The model files interact with the database providing the code logic for CRUD operations.

Here's the `create` action:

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


### Service Objects
`create` relies on code that holds the `PostStatusService` code.  It is here that I got introduced to Rails's Service Object design pattern. It is another refactoring pattern to let folks know that modules in the `apps/services` directory contain the logic complexity for specific tasks, like those required when adding a Status to the database.

For example, in `app/services/post_status_service.rb`, the `call` method has a line of code that calls:
```
preprocess_attributes!
```
The beginning of the `preprocess_attributes` function:
```
  def preprocess_attributes!
    @sensitive    = (@options[:sensitive].nil? ? @account.user&.setting_default_sensitive : @options
```
is complex logic for setting the `@sensitive` variable.  `@sensitive` is set based on whether the `:sensitive` option is provided in the `@options` dictionary. If the `:sensitive` option is not provided, it checks the `setting_default_sensitive` attribute of the associated `@account.user` object. If that attribute is also `nil`, it sets the `@sensitive` attribute to `@options[:spoiler_text].present?`.

### Functions that end with !
Wow! There must be conventions where conventions are set. Maybe they haven't started up post Covid.  The ! signifies after this method is executed, the instance object will have something changed about it...probably an attribute.  My guess is I'm supposed to pay closer attention to these methods like my eyes might when I write OH! or better yet... OOOOOHHHHHHHHH!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

### Creating a Status Record
Finally `PostStatusServer.call()` gets around to executing `process_status!`. 
```
  def process_status!
    @status = @account.statuses.new(status_attributes)
    process_mentions_service.call(@status, save_records: false)
    safeguard_mentions!(@status)

    # The following transaction block is needed to wrap the UPDATEs to
    # the media attachments when the status is created
    ApplicationRecord.transaction do
      @status.save!
    end
  end
```
`@account.statuses.new(status_attributes)` creates a new instance of a `Status` record associated with an `Account` instance.  The `Status` model (`status.rb`) includes the line `belongs_to :account, inverse_of: :statuses` .

`belongs_to :account` means one or more records in the statuses table belong to an account.  As I understand it, `inverse_of: :statuses` preloads the statuses for the account instance to enhance performance.

At the beginning of `app/models/account.rb`:
```
class Account < ApplicationRecord
  self.ignored_columns = %w(
    subscription_expires_at
    secret
    remote_url
    salmon_url
    hub_url
    trust_level
  )

  USERNAME_RE   = /[a-z0-9_]+([a-z0-9_\.-]+[a-z0-9_]+)?/i
  MENTION_RE    = /(?<=^|[^\/[:word:]])@((#{USERNAME_RE})(?:@[[:word:]\.\-]+[[:word:]]+)?)/i
  URL_PREFIX_RE = /\Ahttp(s?):\/\/[^\/]+/
  USERNAME_ONLY_RE = /\A#{USERNAME_RE}\z/i

  include Attachmentable
  include AccountAssociations
  include AccountAvatar
  include AccountFinderConcern
  include AccountHeader
  include AccountInteractions
  include Paginable
  include AccountCounters
  include DomainNormalizable
  include DomainMaterializable
  include AccountMerging
```
A LOT of concerns are included.  The one I'm interested in is `apps/models/concerns/account_associations.rb`.

```
module AccountAssociations
  extend ActiveSupport::Concern

  included do
    # Local users
    has_one :user, inverse_of: :account, dependent: :destroy

    # E2EE
    has_many :devices, dependent: :destroy, inverse_of: :account

    # Timelines
    has_many :statuses, inverse_of: :account, dependent: :destroy
```
here it lets me know an account has many statuses.

Finally, I'm ready for the big moment!
```
    ApplicationRecord.transaction do
      @status.save!
    end
```
![Mastodon insert record](https://github.com/solarslurpi/mastoplaytime/blob/1885ba2fe34a621bc08b33ac5971c7efb5a0d85f/myStuff/Mastodon_insert_record.png)
Here are the fields with values that will be updated after the `insert` is executed:
| Key                          | Value                  |
|------------------------------|------------------------|
| text                         | Hello world!           |
| created_at                   | 2023-03-09 17:56:55 UTC|
| updated_at                   | 2023-03-09 17:56:55 UTC|
| language                     | en                     |
| conversation_id              | 3                      |
| local                        | true                   |
| account_id                   | 109989544842756680     |
| application_id               | 1                      |
| ordered_media_attachment_ids | []                     |


```
INSERT INTO "statuses" ("text", "created_at", "updated_at", "language", "conversation_id", "local", "account_id", "application_id", "ordered_media_attachment_ids") VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9) RETURNING "id"
```
**I am here** 😺 
```mermaid
%%{
  init: {
    'theme': 'neurtral',
  }
}%%
flowchart TD
    A(Client) -->|POST api/vi/statuses| B(Web Server) 
    B --> |RACK API| C(actionpack)
    C -->  D("->Controllers<-"<br>Application<br>Base<br>Statuses) 
    D -.- E(Views)
    D --> F("->Models<-"<br>Status<br>account<br>doorkeeper's<br>...)
    F --> G[(Database)]
```
# That's It.
My biggest takeaway is I can't help thinking Rails is as important of an invention as the Betty Crocker cake mix.  Instead of flour, sugar, baking powder, etc. Rails provides the basic building blocks for a web application, such as routing, database integration, and view templates, so developers don't have to start from scratch.

Given Ruby and Rails, [a website can "famously" be built in 15 minutes or less](https://www.youtube.com/watch?v=Gzj723LkRJY). That means the Mastodon team has more time to focus on the mountains of complex logic that needs to be figured out, database schemas that must be written, security to figure out...  With Gems available to help with a lot of the burdens of writing the underlying code.  Like the Gem to show [Mastodon's Entity Relationship Diagram](https://github.com/solarslurpi/mastoplaytime/blob/main/myStuff/erd.pdf).

This code flow did not touch the Views part of MVC. Of course, this makes sense given the POST Statuses is an API for a database operation. There were a lot of other technologies such as ActivityPub that weren't touched.  I hope to learn about the other aspects of Mastodon's code in the near future.

Please find many things to smile about.
