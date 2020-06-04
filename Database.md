# Overview
Google Firebase is used as the database for the app. The database stores "drawings", which are actually AR Nodes that contain drawings.

The database is organized into "tiles". A tile is associated with a latitude and longitude. Each tile contains drawings that were drawn in that tile. The app pulls down all drawings in the tiles that surround the phone.

The Database class is the interface between Firebase and the app. It handles saving to Firebase and retrieving and displaying drawings from Firebase.

## Saving drawings
When the app wants to save, it calls either `func saveDrawing(userRootNode : SecondTierRoot)` if there is no QR code that was scanned or `func saveQRNode(qrNode: QRNode)` if there is a QR code that scanned.

All the user has to do is supply the node to be saved to these functions, and the functions and internal values in these nodes will handle the rest.

## Loading drawings
When the app wants to load drawings, it calls either `func retrieveDrawing(location: CLLocation, drawFunction: @escaping (_ nodes: [SecondTierRoot])` if there is no QR code that was scanned or 'loadQRNode(qrNode : QRNode, placeQRNodes: @escaping(_ nodes: [QRNode])'  if there is a QR code that scanned.

Firebase supplies the app with a list of nodes. It is up to the caller to supply a callback function to either `drawFunction` or `placeQRNodes` to actually place these nodes into the scene.

## Code Overview
- Members

`degreeDecimalPlaces`: Number of decimal places for latitude and longitude to define tiles.

`db`: Firestore database.

`colRef`: Reference to the tile.

`docRef`: Reference to drawings contained within the tile.

`DICT_KEY_NODE`: Dictionary value for "node".

`DICT_KEY_LOCATION`: Dictionary value for "location".

`DICT_KEY_UID`: Dictionary value for "uid".

`DICT_KEY_TILENAME`: Dictionary value for "tileName".

`DICT_KEY_QRVALUE`: Dictionary value for "qrValue".

`drawingListeners`: Listens for changes to the tiles currently pulled.

`qrListeners`: Listens for changes to the QR node.

`currentlyPulledTiles`: Tiles that have their drawings currently displayed.

- `saveDrawing(userRootNode : SecondTierRoot)`: Saves the given SecondTierRoot.
- `saveQRNode(qrNode: QRNode)`: Saves the given QR node.
- `loadQRNode(qrNode : QRNode, placeQRNodes: @escaping (_ nodes: [QRNode]) -> Void)`: Load drawings into the given QR Node by using the closure defined in `placeQRNodes`. `placeQRNodes` takes the AR nodes returned by Firebase.
- `qrCallBack(querySnapshot : QuerySnapshot?, err : Error?, placeQRNodes: @escaping (_ nodes: [QRNode])`: Helper function to `loadQRNode`. Calls the closure defined in `placeQRNodes` using data given by Firebase in the `querySnapshot`.
- `retrieveDrawing(location: CLLocation, drawFunction: @escaping (_ nodes : [SecondTierRoot]) -> Void)`: Loads drawings. Takes in a location and a function that displays the AR nodes returned by Firebase.
- `_drawPoints3x3(location: CLLocation, drawFunction: @escaping (_ nodes : [SecondTierRoot]) -> Void)`: Draws 3x3 tiles in the area around the given location.
- `drawPoints(location: CLLocation, drawFunction: @escaping (_ nodes : [SecondTierRoot]) -> Void)`: Retrieves the tile at the given location.
- `dbCallback(querySnapshot: QuerySnapshot?, err : Error?, drawFunction: @escaping (_ nodes : [SecondTierRoot]) -> Void)`: Calls `drawFunction` with the data contained in `querySnapshot`.
- `getTile(location : CLLocation) -> String`: Returns the tile at the given location as a string.
- `doubleToString(number:Double, numberOfDecimalPlaces:Int) -> String`: Returns the given double as a string rounded to the given number of decimal places.