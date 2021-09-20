```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'sheep_mc_sheepface'
            },
            2: {
                id: 2,
                username: 'definitelynotawolf'
            }
        },
        videos: {
            1: {
                id: 1,
                title: 'silence of the lamb',
                description: 'just a lamb studying in a library',
                uploaderId: 1,
                likes: 1
            },
            2: {
                id: 2,
                title: 'Into the Baaaaaland',
                description: 'in a world without gun, victory is decided by Kung-Hoof',
                uploaderId: 1,
                likes: 1
            },
            3: {
                id: 3,
                title: '24hr Sheepness commerical',
                description: 'do you want to lose weight? Well come on down to our gym! We promise to take a few pounds off of you...',
                uploaderId: 2,
                likes: 1
            }
        },
        comments: {
            1: {
                id: 1,
                commenterId: 1,
                videoId: 1,
                body: 'thanks everyone for watching, dont forget to likes and subscribe!'
            },
            2: {
                id: 2,
                commenterId: 2,
                videoId: 1,
                body: 'love your video, you should stop by our gym, first visit is free!'
            }
        },
        videoLikes: {
            1: {
                id: 1,
                likerId: 1,
                videoId: 3
            },
            2: {
                id: 2,
                likerId: 2,
                videoId: 1
            },
            3: {
                id: 3,
                likerId: 2,
                videoId: 2
            }
        },
    },
    session: {
        currentUser: 2
    },
    ui: {
        loadingIcon: true
    },
    errors: {
        userErrors: ['Incorrect username/password'],
        sessionErrors: ['session expired'],
        commentErrors: ['body cannot be blank'],
        videoErrors: ['title cannot be blank']
    }
}
```