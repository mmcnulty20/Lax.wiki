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
        - ` LocationDetails ` (renders things like name/number of members/topic if a channel, for example - basic ` LocationDetails ` component is the same for these, though sub-components vary)
    - ` Sidebar `
        - ` ChannelIndex `
        - ` DirectMessageIndex `
    - ` Details ` (checks state and is rendered conditionally, renders things like user profiles or dm or channel details - basic ` Details ` component is the same for these, though sub-components vary)

- **` / `** (exact)
    - Redirects to a user's main channel
- **` /c/:channelId `** (ie ` /c40213 ` )
    - ` ChannelShow `
        - ` MessageIndex `
            - ` MessageIndexItem ` or  ` MessageForm ` (if editing a message)
    - ` MessageForm ` (new message)
- **` /d/:directMessageId `** (ie ` /d523 ` )
    - ` DirectMessageShow `
        - ` MessageIndex `
            - ` MessageIndexItem ` or  ` MessageForm ` (if editing a message)
    - ` MessageForm ` (new message)

Creating new channels and dms is done with a modal