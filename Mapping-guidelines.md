### Reference size for player:  
[According to Anton on Discord](https://cdn.discordapp.com/attachments/507728191948062730/723300821327937566/unknown.png), the _minimum_ size for door frames should be 2.1m tall and 1.2m wide

### Mesh colliders & Terrain
Using mesh colliders isn't an issue in of itself, however using _large_ mesh colliders will cause issues. Most notably, Unity's Terrain will cause massive frame drops. The solution to this is to cut up your terrain and larger meshes into smaller pieces. [Source from Anton in the H3VR discord](https://discordapp.com/channels/332262044550037516/332262634260791296/744455942866993202)