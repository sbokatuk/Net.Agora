## Whiteboard platform updates

Net.Agora.Whiteboard and Net.Agora.Whiteboard.Maui 2.16.153.1 consume Net.Agora.Whiteboard.Android 2.16.140.1 and Net.Agora.Whiteboard.iOS 2.16.153.1. On Android the room listener now implements the three upload-queue callbacks that the native SDK can invoke during drawing or leaving a room. Rejoining on Android now clears released or collected board owners from the native SDK’s weak-reference map while preserving active boards. Existing room events and the shared client API keep their signatures.

[Android changes](https://github.com/sbokatuk/Net.Agora.Android/releases/tag/whiteboard-v2.16.140.1) · [iOS changes](https://github.com/sbokatuk/Net.Agora.iOS/releases/tag/whiteboard-v2.16.153.1)
