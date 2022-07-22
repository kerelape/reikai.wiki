# Networking

```kotlin
// Create TCP endpoint on "localhost:8080"
val endpoint = TcpEndpoint(
    Text("localhost"),
    Integer(8080)
)
// Connect to the endpoint
val connection = endpoint.open()
// Write text to the connection
connection.put(Text("Hello, Object Oriented Networking!"))
// Print the first byte received from the server.
// * Dataizing a connection reads the next byte received from the server, 
//  thus the returned ByteArray is always 1 byte long
println(connection.dataize())
```