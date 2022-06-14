# Components

## [the app bars](https://github.com/fyusuf-a/ft_transcendence/wiki/Application-wide-components#the-app-bars)

## channels list
- tab: joined channels
- tab: private messages
- tab: add channel
  - list: public and protected channels
    - icon: for protected channels
  - button: create new channel
- tab: message friend
  - list: friends

## message window / channel view
- title: selected channel/friend
- list: messages
- input: message text box
- button: send
- admin/mod options (if user is admin/mod)
  - mute user
  - add user
  - make user a mod
  - delete message (optional)

# Routes Needed
## Http
- `GET` `/channels`: all public/protected/private channels which the User can see
- `GET` `/memberships`: all channels to which the User belongs
- `GET` `/messages/?channelId=<channelId: number>`: messages in a given channel (paginated)
- `GET` `/relationships (TBD)`: all friends of the user
- `POST` `/channels`: create new channel
## Ws
### Emit
- `chat-send, ChatSendDto { channel: <channelId: number>, message: <message: string>}`: to send a message to a channel
- `chat-auth, { authorization: <JWT: string> }`: authenticate the socket using valid JWT
- `chat-join, { channel: <channelId: number> }` listen for messages on a given channel
### Listen
- `chat-message` (to receive messages)
