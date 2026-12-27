# anon chat

a chat app where you make up a room name, share it, and talk. messages older than an hour get deleted. made with react and firebase.

you can sign in with google or just pick a username.

## good to know

- rooms don't have passwords. anyone who types the same name is in the same room
- messages aren't end to end encrypted
- old messages only get deleted when someone opens a room or sends a message

## running it

1. make a firebase project with firestore, and turn on google and anonymous sign in
2. put your config in `src/firebase-config.js`
3. `npm install`
4. `npm start`
