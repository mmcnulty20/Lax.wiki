    {
        entities: {
            users: {
                13: {
                    id: 13,
                    username: "reLAXed",
                    email: "laxbot@gmail.com",
                    avatarImg: "/images/avatars/13.png",
                    memberChannelIds: [2,3,6],
                    memberDirectMessageIds: [2,4],
                    messageIds: [4,7,8,10,12],
                },
                25: {
                    id: 25,
                    username: "laxidaisical",
                    email: "laxi@yahoo.com",
                    avatarImg: "/images/avatars/25.png",
                    memberChannelIds: [3,6]
                    memberDirectMessageIds: [2],
                    messageIds: [5,6,9],
                },
                27: {
                    id: 27,
                    username: "John Smith",
                    email: "jsmith123@gmail.com",
                    avatarImg: "/images/avatars/27.png",
                    memberChannelIds: [3,6]
                    memberDirectMessageIds: [2,4],
                    messageIds: [11],
                },
            },
            channels: {
                2: {
                    id: 2,
                    name: "#welcome",
                    topic: "Welcome to the workspace! Introduce yourself here."
                    memberIds: [13,25,27],
                    private: false,
                    adminId: 13,
                    messageIds: [4,5,9],
                },
                3: {
                    id: 3,
                    name: "#random-chat",
                    topic: "Add a topic",
                    memberIds: [13,25,27],
                    private: false,
                    adminId: 13,
                    messageIds: [6],
                },
                6: {
                    id: 6,
                    name: "#secret-serious-project",
                    topic: "You know what this is",
                    memberIds: [13,25],
                    private: true,
                    adminId: 25,
                    messageIds: [7,8],
                },
            },
            messages: {
                4: {
                    id: 4,
                    body: "Hey! I hope we all get along",
                    created_at: "2020-05-23T15:13:50.170Z",
                    messageableId: 2,
                    messageableType: "channel",
                    authorId: 13,
                },
                5: {
                    id: 5,
                    body: "Nice to see you here."
                    created_at: "2020-05-23T18:30:04.070Z",
                    messageableId: 2,
                    messageableType: "channel",
                    authorId: 25
                },
                6: {
                    id: 6,
                    body: "Should we start a channel for that project?",
                    created_at: "2020-05-24T18:28:14.723Z",
                    messageableId: 4,
                    messageableType: "directMessage",
                    authorId: 25,
                },
                7: {
                    id: 7,
                    body: "Probably I guess.",
                    created_at: "2020-05-25T02:08:14.723Z",
                    messageableId: 4,
                    messageableType: "directMessage",
                    authorId: 13,
                },
                8: {
                    id: 8,
                    body: "Anyone know how to get gifs on here?",
                    created_at: "2020-05-26T12:08:15.513Z",
                    messageableId: 3,
                    messageableType: "channel",
                    authorId: 13,
                },
                9: {
                    id: 9,
                    body: "Do you have those files yet?",
                    created_at: "2020-05-26T12:14:30.313Z",
                    messageableId: 6,
                    messageableType: "channel",
                    authorId: 25,
                },
                10: {
                    id: 10,
                    body: "Waiting on a response from the customer.",
                    created_at: "2020-05-26T13:00:03.103Z",
                    messageableId: 6,
                    messageableType: "channel",
                    authorId: 13,
                },
                11: {
                    id: 11,
                    body: "Glad to be involved!",
                    created_at: "2020-05-28T10:34:53.903Z",
                    messageableId: 2,
                    messageableType: "channel",
                    authorId: 27,
                },
                12: {
                    id: 12,
                    body: "I'm bored who wants to hang out this weekend?",
                    created_at: "2020-05-28T10:34:53.903Z",
                    messageableId: 2,
                    messageableType: "directMessage",
                    authorId: 13,
                },
            },
            directMessages: {
                2: {
                    id: 2,
                    memberIds: [13,25,27],
                    messageIds: [12],
                },
                4: {
                    id: 4,
                    memberIds: [13,25],
                    messageIds: [6,7],
                },

            },
        },
        ui: {
            loading: true/false,
            modals: true/false,
        },
        errors: {
            login: ["Sorry, you entered an incorrect email address or password."],
            invite: ["Sorry, but that email is invalid."],
        },
        session: { currentUserId: 13 },
    }