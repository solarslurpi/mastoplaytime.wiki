I started using Mastodon.  I wanted to learn more about the technologies used since I am not a web app developer.  O  

**So what happens when I send a REST Status POST command** (as in the [Mastodon doc](https://docs.joinmastodon.org/methods/statuses/#create))?

My strategy is to follow bytes as they enter Mastodon and travel through.  I'll start with the bytes entering the web server.  Then I'll switch to looking at the database end.  After all, Mastodon is a microblogging web service, thus a database is at it's core.

The tools I use include:
- VS Code Dev Container to provide a Mastodon Dev Playground where I can observe and poke at the code.
- The VS Code AppMap extension - which builds itself as the Google Maps for code - to get a good feel to the flow of the code.

My approach is to track the flow of bytes as they enter Mastodon and travel through the system. I begin by monitoring the bytes entering the web server, then I shift my focus to examining the database end. Since Mastodon is a microblogging web service, the database lies at its core.

To facilitate my analysis, I utilize several tools, including the VS Code Dev Container. This enables me to create a Mastodon Dev Playground, where I can closely observe and interact with the code. Additionally, I employ the VS Code AppMap extension, which is akin to Google Maps for code. This extension allows me to gain a better understanding of the code flow and the overall structure of the system.

I know very little about Ruby and Rails and all the over 100 gems that make up Mastodon.  So there is a lot to learn! 

# Getting Started
The [main branch of mastoplaytime](https://github.com/solarslurpi/mastoplaytime) is set up for cloning into a Dev Container. This [YouTube video](https://www.youtube.com/watch?v=IWkNnPyQXZg) explains what I mean.  Microsoft has provided content that makes it fairly simple to set up a Dev Container in VS Code.  
# Logging in
With the dev container started, we need to log in to send a Status (I'll use the term Status for Tweet/Toot/Post since this is the term used in the Mastodon code).  But with what account? 

