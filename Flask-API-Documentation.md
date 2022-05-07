The functions in the back end receive an authorization token from the frontend and make requests to the Spotify API through the python package [spotipy](https://spotipy.readthedocs.io/en/2.19.0/). 

### Endpoints

`GET /user_playlists/<token>`

Returns list of json objects containing the names and unique IDs for all playlists owned or followed by the user (user information determined by access token).

Example response: 

    [ {"id":"4prEPl61C8qZpeo3IkYSMl", "name":"IDEK"}
      {"id":"2oFdVKEARkPMeufsEPawbR", "name":"inspo"}
    ]

`GET /playlist_tracks/<playlistid>/<token>`

Returns list of objects containing the name, id, and artists for all tracks on the playlist `<playlistid>`.

Example response: 

    [ {"id":"0i4ggi1qGPbr8OqaKBm5iY", "name":"Shark Attack", "artist":"Grouplove"}
      {"id":"48KSlIKpiGGMiwmnTqumyg", "name":"Flip", "artist":"Glass Animals"}
    ]

`GET /audio_features/<token>`

Returns list of objects containing the id and audio feature values for all songs sent in the request.

Example response: 

    [{'danceability': 0.361, 'energy': 0.237, 'key': 5, 'loudness': -20.284, 'mode': 1, 
    'speechiness': 0.0354, 'acousticness': 0.833, 'instrumentalness': 0.945, 
    'liveness': 0.0868, 'valence': 0.12, 'tempo': 139.213, 'type': 'audio_features', 
    'id': '17Vyuiin8uY1eOR1imRtqS', 'uri': 'spotify:track:17Vyuiin8uY1eOR1imRtqS', 
    'track_href': 'https://api.spotify.com/v1/tracks/17Vyuiin8uY1eOR1imRtqS', 
    'analysis_url': 'https://api.spotify.com/v1/audio-analysis/17Vyuiin8uY1eOR1imRtqS', 
    'duration_ms': 338000, 'time_signature': 4}]

`GET /playlist_tracks_features/<playlistid>/<token>`

Returns list of objects containing the name, artist, id, and audio feature values for all songs sent in the request.

`GET /filter_tracks/`

Takes a list of track objects with audio feature information and filter parameters, returns a filtered list of the tracks according to the passed parameters. 

`POST /create_playlist/<user>/<token>`

Takes a track list and new playlist name, creates a new playlist on Spotify for the given user containing all the tracks. 



