## Organization for Frontend Components:

- **` Root `**
    - **` App `**
        - **` NavBar `**
        - [Main Component Here]

The following ` Routes ` will be defined in the ` App ` Component, and will render their following components following the ` NavBar `

### If not logged in:

- **` /welcome `**
    - ` Splash `
- **` /login `**
    - ` SessionForm ` (login)
- **` /signup `**
    - ` SessionForm ` (signup)

### If logged in:

- **` / `**
    - ` SubHeader `
        - ` UserOptions `
            - ` Dropdown `
        - ` LocationDetails ` (renders things like name/number of members/topic if a channel, for example)
    - ` Sidebar `
        - ` ChannelIndex `
        - ` DirectMessageIndex `

- **` / `** (exact)
    - Redirects to a user's main channel
- **` /c:channelId `** (ie ` /c40213 ` )
    - ` Details ` (checks state and is rendered conditionally)
    - ` ChannelShow `
        - ` MessageIndex `
            - ` MessageIndexItem ` or  ` MessageForm ` (if editing a message)
    - ` MessageForm ` (new message)
- **` /d:directMessageId `** (ie ` /d523 ` )
    - ` Details ` (checks state and is rendered conditionally)
    - ` DirectMessageShow `
        - ` MessageIndex `
            - ` MessageIndexItem ` or  ` MessageForm ` (if editing a message)
    - ` MessageForm ` (new message)

Creating new channels and dms is done with a modal