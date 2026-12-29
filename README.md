# Map catalog

The list of custom maps that players can download inside the game. `maps.json` is the list. The map files are attached to this repository's releases.

**Made a map?** [Share it here](https://github.com/Luminooth/holdout-maps/issues/new?template=share-a-map.yml). **Problem with a map, or yours should not be here?** [Report it here](https://github.com/Luminooth/holdout-maps/issues/new?template=report-a-map.yml) and it will be taken down while it is checked.

No map is listed without its maker's agreement. This project is not affiliated with Activision or Treyarch.

## For whoever runs the catalog
1. Check that the person who opened the issue made the map: the map's own page should link back to the issue, or they reply from the account that published it.
2. Download their .zip, scan it for viruses, and try the map in the game.
3. Attach the .zip to a release. GitHub's limit is under 2 GiB a file, so split a larger map into several .zip files.
4. Run the tool, with the issue as the permission link:
   `godot --headless --path <game> -s res://modules/map-library/tools/catalog.gd -- add list=maps.json slug=my-map title="My Map" author="Name" permission=<issue link> made_with=own zip=my-map.zip url=<release download link>`
5. Commit `maps.json`. Players see it the next time they open Get maps.

To update a map, run `add` again with the same `slug`. To take one down, delete its entry and its release file. Players who already have it keep their copy.
