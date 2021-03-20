Welcome to the covey.town wiki!

# **Week of 3/14**
## Frontend
* Implemented basic chat functionality on the frontend. 
  * Can send/receive messages to chat.
  * Displays username and user's message
  * When a user logs into the chat, a message is sent to alert other users that a new user has joined.

## Issues 
- Solved: Sending/Receiving messages crashes the entire application.
- Solved: Constant state refresh causes constant connections to chat. Resolved by adding a "login" button. Ideally logging into to chat would happen simultaneously on the TownSelection when clicking "connect". This may require some additional work to join both backends to use the same token to create a video instance and to join the chat room immediately. For now, this seems to work.
- Solved: Input box does not clear after sending.
- Solved: Messages disappearing when new message is added.
- (High) Each room needs own instance of chat. 
- (High) Spacebar issue. Raised with Prof Bell. 
- (Low) Adding New messages does not cause chat window to scroll down to the bottom. 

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