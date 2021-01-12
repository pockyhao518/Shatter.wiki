```js
{
    entities: {

        users: {
            1: {
                id: 1,
                username: 'Buffon'
            },
            3: {
                id: 3,
                username: 'Maldini'
            },
            7: {
                id: 7,
                username: 'C.Ronaldo'
            },
            10: {
                id: 10,
                username: 'Messi'
            }
            13: {
                id: 13,
                username: 'Ballack'
            },
            21: {
                id: 21,
                username: 'Pirlo'
            }
        }

        bills: {
            1: {
                id: 1,
                amount: 54.29,
                description: 'lunch',
                owner_id: 1,
                split_number: 3,
            }
            2: {
                id: 2,
                amount: 39.99,
                owner_id: 13,
                split_number: 1
            }
            3: {
                id: 3,
                amount: 749.00,
                owner_id: 7,
                split_number: 2
            }
        },

        friends: {
            1: {
                id: 1,
                leader_id: 1,
                friend_id: 3
            },
            2: {
                id: 2,
                leader_id: 1,
                friend_id: 7
            },
            3: {
                id: 3,
                leader_id: 1,
                friend_id: 10
            },
            4: {
                id: 4,
                leader_id: 1,
                friend_id: 21
            },
            5: {
                id: 5,
                leader_id: 7,
                friend_id: 10
            },
            6: {
                id: 6,
                leader_id: 10,
                friend_id: 1
            }
            7: {
                id: 7,
                leader_id: 3,
                friend_id: 21
            }
            8: {
                id: 8,
                leader_id: 21,
                friend_id: 3
            }
            9: {
                id: 9,
                leader_id: 3,
                friend_id: 1
            }
            10: {
                id: 10,
                leader_id: 21,
                friend_id: 1
            }

        },

        groups: {
            1: {
                id: 1,
                creater_id: 1
            }
            2: {
                id: 2,
                creater_id: 7
            }
        }
        
        group_friend :{
            1: {
                id: 1,
                group_id: 1,
                friend_id: 3
            }
            2: {
                id: 2,
                group_id: 1,
                friend_id: 21
            }
            3: {
                id: 3,
                group_id: 2,
                friend_id: 10
            }
        }

        friend_paid: {
            1: {
                id: 1,
                bill_id: 1,
                friend_id: 3
            }
            2: {
                id: 2,
                bill_id: 1,
                friend_id: 21
            }
            3: {
                id: 3,
                bill_id: 3,
                friend_id: 10
            }
        }
        
    },
    
    ui: {
        loading: true / false,
        modal: true / false
    },

    errors: {
        login: ["Incorrect username/password combination"],
        signup: ["Invalid username/password"],
        chirpForm: ["Amount cannot be blank"],
    },

    session: { currentUserId: 1 }
}

```