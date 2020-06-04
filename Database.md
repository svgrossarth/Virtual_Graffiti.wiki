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