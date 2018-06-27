Client-side prediction + Server Reconciliation: http://www.gabrielgambetta.com/client-side-prediction-server-reconciliation.html

Client-side prediction: apply your own inputs, don’t wait for server confirmation
(You see yourself in the future (or present), and the rest in the past)
(No turns needed)

Server reconciliation: when getting state from server, reapply your own inputs, so that your position doesn’t visually get reset when sending bursts of inputs.
(Server sends ack for last received input. Therefore, inputs come with a sequence number)(sequence number loops using modulo)

Clock syncing using Cristian’s algorithm: when calculating ping, client gets timestamp from server

Extrapolation / dead-reckoning: project entities into the present by extrapolating their last known data, or simulating the time passed since the last update. (Ping)

Lockstep: deterministic simulation that is run on all clients, synced by broadcasting user input only (no need for sending state). Only advances when has turn action for all players. (anti-cheat: commits)
- Needs reliability. But by default, the other wait if your turn action hasn’t been received

Asynchronous lockstep (deterministic simulation with rollback): doesn’t wait to receive turn actions, goes on. When receives turn action for past turn, goes back to that turn, saves action, resimulates til present.
- Sending turn actions to the the server needs reliability
- Only needs reliability from server-> client in case we are synced through turn actions; if using states, no need for reliability, since we can afford to lose them

Client-side authority movement: player directly tells server the position of their character. 0 latency player movement.
Lots of cheating. Server can limit the scope of the actions.
PUBG car collision: https://tenor.com/view/pubg-physics-car-collision-funny-gif-8969471

Agreed input delay

http://dasilvacont.in/multiplayer-online-game-development-course/