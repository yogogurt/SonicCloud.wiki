## SonicCloud State Shape

store = {
    session: {},
    songDetail: {
        songId: {
                songData,
                user: {userData of author},
                album: {
                    albumData,
                    user: {userData of author}
                }
                comments: {
                    commentId: {
                            commentData,
                            user: {userData of author}
                    },
                    
                }
        }
    },
    allAlbums: {
        albumId: {
            albumData,
            user: {userData of author}
        },
        
    }
}