# App architecture

## Database
Song model:
```json
Song: {
  title: string,
  createdAt: Date,
  createdBy: string,
  songText: string,
  presentationText: string[] // strings represent verses, lines being separated by an enter (\n)
}
```
Playlist model:
```json
Playlist {
  title: string,
  createdAt: Date,
  createdBy: string,
  songs: {
    id: string,
    title: string,
    position: number // position in the playlist
  }
}
```
## Server

### API 

### Main functionalities

## Frontend

### Main functionalities