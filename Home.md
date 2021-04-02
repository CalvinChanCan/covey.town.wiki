Welcome to the covey.town wiki!
# **Issues**
- (Med) If a user creates a new town, changes the town's friendly name, the chat channel friendly name does not update accordingly.
- (High) Need to find better way to logging into chat upon joining a covey town room. 
  - Resolved by adding a "login" button. Ideally logging into to chat would happen simultaneously on the TownSelection when clicking "connect". 
  - 3/25: Might have a working fix. Create the client in App.tsx and set up the listeners and pass down into ChannelWrapper.
- (Med) Pass username as identity to token, then when people send messages to that person, it sends it across towns but we want to limit it.

- Solved: Sending/Receiving messages crashes the entire application.
- Solved: Input box does not clear after sending.
- Solved: Messages disappearing when new message is added.
- Solved: (High) Each room needs own instance of chat. 
- Solved: (High) Spacebar issue. Raised with Prof Bell. 
- Solved: Adding New messages does not cause chat window to scroll down to the bottom. 

# **Week of 3/28 to 4/3**
- Documentation
- Testing
- Issues
  - Leak: Just useEffect that not cleaned up on unmounting. Should be easy fix.
  - UseEffect that handles login on main channel's callback method is getting called more than once. Want it called exactly once on joining. Might be due to dependencies to channel.
  - Scrollbar issue. 
  - Button and Button issue.

- **Update on 4/1/2021**:
  - Worked on creating tests for backend.
  - Issue with getting the client to shutdown which causes issues on github actions to never complete.
  - Other testing issues with testing creating private channels. Issue seems to come from race conditions? Twilio chat clients listeners on invite: one listener joins, then expects, other listener joins. Expect fails as a result of async run order.
  - Next steps: 
    - Documentations to figure out what other tests are needed. 



## Next Steps
- Fix issues
- Polish UI
  

# **Week of 3/21 to 3/27**

## Summary of major issues
- Twilio Chat REST API for backend stuff like creating channels  
- Getting the Chat screen to load upon joining covey town.
- Channels with username and ID  

Put things in channel wrapper to backend. 
- npm install twilio-chat 



## Frontend
- Private communication menu to private message nearby users.
  - Players that share same name will get message across rooms
  - Private messages do not close when nearby (could be a feature)
  - Need button to close them but depends on token identity. Could use a delete button
  - Both users must be logged into chat otherwise could cause a bug if not logged into chat. Can handle that by auto-login to chat which we are looking into. 
  - Can delete start new chat button. 
- Separate message methods and channel message into two files so that channel wrapper manages channel with the client. The ChatScreen manages its own messages. 

## Backend
- Merged the starter backend with the covey town backend.  The starter backend only generates a chat token to be sent to the frontend.
- Updated tests to also test for the chat token.
- Deleted Twilio Starter backend from repository.




# **Week of 3/14 to 3/20**
## Frontend
* Implemented basic chat functionality on the frontend. 
  * Can send/receive messages to chat.
  * Displays username and user's message
  * When a user logs into the chat, a message is sent to alert other users that a new user has joined.

## Backend
- (Low) Looking into merging Twilio Tutorial Backend into Covey.Town.
  * Official tutorial handles new channel input keypress/ making new channels. 

## Moving Forward to next week.
### Long Term Goals:
- Look at Private Channels and how to do that and implement that (User Story).
- Room Instance Chat. 
- Long Term is the chat box and dependent Private Channels and Room Instance Chat.
Frontend
- Tab Channels (for Private and Bot)
 * Generate new channels inside each covey town. 
 * Button to generate a new channel to direct message. 
### Goals for next week
- Private Chat since downloading chat log might depend on how private chat is implemented.
- Meet on Tuesday after class.
- Zhi/David - Research channels, attempt to implement channels into tutorial chat, integrate into Covey.Town.
- Calvin - Add comments into ChatScreen.tsx. Documentation. 
- Osman - Work on merging backend, and chat scroll down issues. 

## Todo:
- Include twilio example backend into the repo.
- https://www.twilio.com/blog/generate-access-token-twilio-chat-video-voice-using-twilio-functions
- https://www.twilio.com/docs/chat/tutorials/chat-application-node-express?code-sample=code-initialize-the-chat-client&code-language=Node.js&code-sdk-version=default
- https://github.com/TwilioDevEd/twiliochat-node/blob/a1c4dabe5995805c31ef808eafefa508dd1ca95c/public/js/twiliochat.js#L127