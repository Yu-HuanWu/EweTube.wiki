```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'sheep_mc_sheepface',
                uploadedVideoIds: [1, 2],
                likedVideoIds: [3],
                commentIds: [1]
            },
            2: {
                id: 2,
                username: 'definitelynotawolf',
                uploadedVideoIds: [3],
                likedVideoIds: [1, 2],
                commentIds: [2]
            }
        },
        videos: {
            1: {
                id: 1,
                title: 'silence of the lamb',
                description: 'just a lamb studying in a library',
                uploaderId: 1,
                likes: 1,
                commentIds: [1, 2]
            },
            2: {
                id: 2,
                title: 'Into the Baaaaaland',
                description: 'in a world without gun, victory is decided by Kung-Hoof',
                uploaderId: 1,
                likes: 1,
                commentIds: []
            },
            3: {
                id: 3,
                title: '24hr Sheepness commerical',
                description: 'do you want to lose weight? Well come on down to our gym! We promise to take a few pounds off of you...',
                uploaderId: 2,
                likes: 1,
                commentIds: []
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
        }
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