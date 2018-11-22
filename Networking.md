# Networking

## General setup
- Steam peer-to-peer networking using the Facepunch.Steamworks API
- Steam has to be running in the background for the networking to work
- One player runs the server scene and the client scene at the same time, all other players only run the client scene
- Server scene should do everything (movement, physics, ...), the client scene just automatically spawns all the objects and sends player input to the server
- All objects in the client scene have to be on the layer _Client_ and all objects in the server scene have to be on the layer _Server_
- Display1 shows the game from the client camera, Display2 shows the game from the server camera and the SceneView shows both perspectives
- You have to load the lobby scene first in order to initialize the networking and click ready to load the server and client scene. You can change the _LobbyManager_ attributes _string:serverSceneName_ and _string:clientSceneName_ to load your own scenes for testing purposes

## Functionality
- Synchronize transforms (position, rotation, scale, parent, instantiate, destroy)
- Send custom messages from a client to the server
- Handle custom messages from clients on the server
- Set different behaviour for the object when it is on the client and when it is on the server

## How to use
- **Synchronize the transform of an object:**
  - Save the object as a Prefab in the _Resources/ServerObjects/_ folder
  - Set the layer of the prefab to _Server_
  - Add _ServerObject_ script to that prefab and set the attribute _string:resourceName_ to its name
  - Create instances of this prefab only in the server scene
  - The prefab should be spawned and synchronized for all instances in the client scene
  - You should not have physics on the client object (e.g. don’t add Rigidbody to the prefab because only the server should determine all the movement)
- **Custom messages over script:**
  - Right click in a folder in the inspector and select _Create/C# Script NetworkBehaviour_
  - The template script should be created and opened
  - Look at the example from the script and change it accordingly
  - Add a new _NetworkMessageType_ for your messages in _NetworkMessages.cs_
  - Add the script to a synchronized object with a _ServerObject_ attached to it
  - Set the attribute _NetworkMessageType:networkMessageType_ on the object/prefab to your newly created type
- **Different behaviour for client / server:**
  - The NetworkBehaviour methods StartServer(), UpdateServer() and OnDestroyServer() are basically Start(), Update(), OnDestroy() methods of the MonoBehaviour when the object is on the server. Otherwise StartClient(), UpdateClient() and OnDestroyClient() will be called. If you want to add e.g. OnCollisionEnter(...) with different behaviour on the server/client you can check the bool:onServer attribute of the ServerObject in an if-statement.
