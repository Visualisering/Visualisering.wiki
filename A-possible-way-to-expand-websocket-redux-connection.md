### Current functionality

As it stands now the server sends the whole redux state to all clients connected to the exposed websocket whenever one of these things happen:

* A new client connects to the websocket. See [line 55-59 in app.js](https://github.com/Visualisering/Visualisering-backend/blob/master/app.js#L55-L59), where the server receives an action from the connected client and then dispatches this action. The reducer does not have a case to handle this action and therefore just returns the current state.
* Any change is made to the server redux state tree. See [line 28-40 in app.js](https://github.com/Visualisering/Visualisering-backend/blob/master/app.js#L28-L40), where the server on any change to the redux state broadcasts the state to all connected client applications.

### Possible expansion

While the current functionality works right now in the way that data is sent from server to client it is in many ways a very crude and unsofisticated implementation. It would be nice to have some functionality where the client could request specific parts of the state and the server could respond with the requested data and send it out only to the client that requested it. 

Time did unfortunately not allow us to implement this functionality during the project but these are some ideas and pointers on how to go forth:
